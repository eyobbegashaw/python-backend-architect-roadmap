**Objective (The 'Why')**

Opening a database connection takes time:
1. TCP handshake (3 round trips)
2. SSL negotiation (if using TLS)
3. Authentication (send password)
4. Session variables (SET timezone, etc.)

Total: ~100-300ms per connection.

If your web server handles 100 requests per second, and each request opens a new connection, you spend 30 seconds per second just opening connections (impossible). Your server crashes.

**Connection Pooling** keeps a cache of open connections. When a request needs the database, it borrows a connection from the pool, uses it, and returns it. Reusing a connection takes ~1ms. It solves the problem of **connection overhead** and **database overload** (opening 10,000 connections crashes the database).

**Core Concept (The 'How')**

- **Basic Version:**
    - A pool has `min_size` (e.g., 5) and `max_size` (e.g., 20).
    - When the app starts, it opens 5 connections.
    - If traffic spikes to 20 concurrent requests, the pool opens up to 20 connections.
    - If traffic drops, connections are closed back to `min_size`.

- **Senior-Level Advanced Version:**
    1. **Connection Lifetime:** Connections can become stale (firewall drops idle connections). Seniors set `pool_pre_ping=True` to verify the connection is alive before using it.
    2. **Queueing vs Overflow:** If all 20 connections are busy, the 21st request waits in a queue. Seniors set `pool_timeout=30` (wait 30 seconds then fail). Without a timeout, requests wait forever.
    3. **Separate Pools for Read/Write:** Seniors use two pools: one for read replicas (high concurrency) and one for write master (lower concurrency). Read replicas can have `max_size=50`, master `max_size=10`.
    4. **Connection Leaks:** A request that borrows a connection but never returns it (exception, bug) leaks the connection. Seniors use `with` statements or middleware to guarantee return.

**Minimalist Implementation**

```python
# ============================================
# SQLALCHEMY CONNECTION POOL (Production)
# ============================================
from sqlalchemy import create_engine, text
from sqlalchemy.orm import sessionmaker
from sqlalchemy.pool import QueuePool
from contextlib import contextmanager
import time
import threading

# ========== PRODUCTION SETUP ==========
DATABASE_URL = "postgresql://user:pass@localhost/db"

engine = create_engine(
    DATABASE_URL,
    
    # Connection pool configuration
    poolclass=QueuePool,
    pool_size=20,           # Max connections in pool
    max_overflow=10,        # Extra connections if pool is full (total max = 30)
    pool_timeout=30,        # Seconds to wait for a connection before timeout
    pool_recycle=3600,      # Recycle connection every hour (prevents stale connections)
    pool_pre_ping=True,     # Test connection before using (detects dead connections)
    
    # Echo SQL for debugging (disable in production)
    echo=False,
)

# Session factory
SessionLocal = sessionmaker(bind=engine, autocommit=False, autoflush=False)

# ========== CONTEXT MANAGER (Auto cleanup) ==========
@contextmanager
def get_db_session():
    """
    Senior pattern: Ensures connection is always returned to pool
    Even if an exception occurs
    """
    session = SessionLocal()
    try:
        yield session
        session.commit()  # Commit if no exception
    except Exception:
        session.rollback()  # Rollback on error
        raise
    finally:
        session.close()  # ALWAYS returns connection to pool

# ========== USAGE IN FASTAPI ==========
from fastapi import FastAPI, Depends, HTTPException

app = FastAPI()

# Dependency for FastAPI endpoints
def get_db():
    with get_db_session() as session:
        yield session

@app.get("/users/{user_id}")
def get_user(user_id: int, db=Depends(get_db)):
    # db is a session borrowed from the pool
    result = db.execute(text("SELECT * FROM users WHERE id = :id"), {"id": user_id})
    user = result.fetchone()
    
    if not user:
        raise HTTPException(404)
    
    return user
    # After the request, the session is automatically closed
    # Connection returns to pool

# ========== MONITORING POOL STATUS ==========
def monitor_pool():
    """
    Senior pattern: Log pool health to detect leaks
    """
    pool = engine.pool
    print(f"Pool status:")
    print(f"  Size: {pool.size()}")
    print(f"  Checked out connections: {pool.checkedout()}")
    print(f"  Overflow: {pool.overflow()}")
    print(f"  Available: {pool.size() - pool.checkedout()}")
    
    if pool.checkedout() == pool.size() + pool.overflow():
        print("⚠️ WARNING: Pool exhausted! All connections are in use.")

# ========== SIMULATING CONCURRENT REQUESTS ==========
def simulate_concurrent_requests():
    """
    Demonstrates how the pool handles traffic spikes
    """
    import concurrent.futures
    
    def request_worker(worker_id: int):
        start = time.time()
        with get_db_session() as session:
            # Simulate database work
            time.sleep(0.5)
            result = session.execute(text("SELECT 1"))
            elapsed = time.time() - start
            print(f"Worker {worker_id}: Completed in {elapsed:.2f}s")
            return elapsed
    
    print("\n🚦 Simulating 50 concurrent requests with pool size 20...")
    with concurrent.futures.ThreadPoolExecutor(max_workers=50) as executor:
        futures = [executor.submit(request_worker, i) for i in range(50)]
        results = [f.result() for f in futures]
    
    # First 20 requests: ~0.5s (immediate connection)
    # Next 30 requests: ~1.0s (wait for connections to return)
    print(f"Average time: {sum(results)/len(results):.2f}s")
    print("(Requests queued when pool was exhausted)")

# ========== SENIOR PATTERN: READ/WRITE SPLIT ==========
class ReadWritePool:
    """
    Separate pools for read replicas vs write master
    """
    def __init__(self, master_url: str, replica_urls: list):
        # Master pool (writes) - smaller, careful
        self.master_engine = create_engine(
            master_url,
            pool_size=10,
            max_overflow=5,
        )
        
        # Replica pools (reads) - larger, many connections
        self.replica_engines = [
            create_engine(url, pool_size=30, max_overflow=10)
            for url in replica_urls
        ]
        self.replica_index = 0
    
    def get_session(self, write: bool = False):
        """Return session from appropriate pool"""
        if write:
            engine = self.master_engine
        else:
            # Round-robin load balancing across replicas
            engine = self.replica_engines[self.replica_index % len(self.replica_engines)]
            self.replica_index += 1
        
        session = sessionmaker(bind=engine)()
        return session

# ========== DETECTING CONNECTION LEAKS ==========
class LeakDetector:
    """
    Production debugging tool for connection leaks
    """
    def __init__(self):
        self.active_connections = {}
        self.lock = threading.Lock()
    
    @contextmanager
    def track_connection(self, request_id: str):
        with self.lock:
            self.active_connections[request_id] = time.time()
            print(f"🔌 Connection acquired: {request_id} (Total: {len(self.active_connections)})")
        
        try:
            yield
        finally:
            with self.lock:
                duration = time.time() - self.active_connections.pop(request_id)
                print(f"🔌 Connection released: {request_id} (Held for {duration:.2f}s)")
    
    def report_leaks(self):
        """Call this periodically to find connections held too long"""
        with self.lock:
            now = time.time()
            for request_id, start_time in self.active_connections.items():
                duration = now - start_time
                if duration > 60:  # Connection held for >60 seconds
                    print(f"⚠️ LEAK DETECTED: {request_id} held for {duration:.2f}s")

# ========== PRODUCTION BEST PRACTICES ==========
def production_checklist():
    """
    Connection pool configuration for different environments
    """
    configs = {
        "development": {
            "pool_size": 5,
            "max_overflow": 5,
            "pool_timeout": 10,
            "echo": True,
        },
        "production_low_traffic": {
            "pool_size": 10,
            "max_overflow": 5,
            "pool_timeout": 30,
            "echo": False,
        },
        "production_high_traffic": {
            "pool_size": 50,  # Depends on database max_connections
            "max_overflow": 20,
            "pool_timeout": 10,  # Fail fast rather than queue for minutes
            "pool_recycle": 1800,  # Recycle every 30 minutes
            "pool_pre_ping": True,
        },
        "serverless_aws_lambda": {
            # Lambda has cold starts - create pool per invocation
            "pool_size": 1,
            "max_overflow": 0,
            "pool_recycle": 300,
        }
    }
    return configs

# ========== CONNECTION STRING SECURITY ==========
def secure_connection_string():
    """
    Never hardcode credentials! Use environment variables.
    """
    import os
    
    # BAD (hardcoded)
    # DATABASE_URL = "postgresql://admin:password123@prod-db:5432/app"
    
    # GOOD (environment variables)
    DB_USER = os.environ.get("DB_USER")
    DB_PASSWORD = os.environ.get("DB_PASSWORD")
    DB_HOST = os.environ.get("DB_HOST", "localhost")
    DB_NAME = os.environ.get("DB_NAME", "app")
    
    DATABASE_URL = f"postgresql://{DB_USER}:{DB_PASSWORD}@{DB_HOST}/{DB_NAME}"
    
    # Better: Use URL object to avoid injection
    from sqlalchemy.engine.url import URL
    DATABASE_URL = URL.create(
        drivername="postgresql",
        username=DB_USER,
        password=DB_PASSWORD,
        host=DB_HOST,
        database=DB_NAME,
    )
```

**Architectural Context**

- **Database Server:** Has a `max_connections` setting (e.g., Postgres default 100). Your pool's `max_size` across all app instances must be less than this.
- **Application Server (Gunicorn):** If you run 4 workers × `pool_size=20` = 80 connections to the database. Leave room for maintenance connections.
- **Load Balancer:** Doesn't interact directly, but connection pooling prevents timeouts under load.
- **Middleware:** You can add a middleware that starts a database session at the beginning of the request and closes it at the end (FastAPI `Depends` pattern above).

**Critical Notes**

- **⚠️ Junior Mistake:** Creating a new `Session()` inside a loop without closing it. After 1000 iterations, you have 1000 open connections (database crash).
- **⚠️ Junior Mistake:** Setting `pool_size=1000` on the app side but the database `max_connections=100`. The database rejects connections once it hits 100.
- **⚠️ Junior Mistake:** Using connection pooling with serverless (AWS Lambda). Lambda functions are short-lived. The pool is created on every cold start, defeating the purpose. Use `pool_size=1`.
- **Security:** Connection strings contain passwords. Never commit them to Git. Use `.env` files or secret managers (AWS Secrets Manager, HashiCorp Vault).
- **Performance:** `pool_pre_ping=True` adds a tiny overhead (1ms per connection check). Worth it for stability. Without it, you might get "MySQL has gone away" errors on idle connections.

---
