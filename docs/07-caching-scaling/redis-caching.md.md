**Objective (The 'Why')**

Your database is slow. A typical query takes 10-50ms. Your Python code takes 1ms. The network takes 1ms.

If you have 10,000 requests per second, your database handles 10,000 queries per second. Postgres can handle maybe 2,000-5,000 queries per second before it starts failing.

**Redis** is an in-memory database. Accessing Redis takes 0.5ms (10x faster than disk). It can handle 100,000+ operations per second.

Caching solves the problem of **database overload**. You store the *result* of expensive queries in Redis. The next request reads from Redis instead of hitting the database.

**Core Concept (The 'How')**

- **Basic Version:** Cache-aside pattern. Check Redis → If present, return it (cache hit) → If not, query database → Store result in Redis → Return result.
- **Senior-Level Advanced Version:**
    1. **Cache Invalidation:** The hardest problem in computer science. When data changes, you must delete or update the cache. Seniors use TTL (time-to-live) or explicit invalidation.
    2. **Cache Stampede:** 1000 requests all miss the cache simultaneously and all hit the database (database dies). Seniors use **mutex locks** or **probabilistic early expiration**.
    3. **Write-Through vs Write-Behind:** Write-through updates cache and database together (consistent but slower). Write-behind writes to cache, queues the database write (fast but may lose data).
    4. **Cache-as-a-Pattern:** Not just for database queries. Rate limiting, session storage, distributed locks, real-time leaderboards, pub/sub messaging.

**Minimalist Implementation**

```python
# ============================================
# REDIS CACHING - PRODUCTION PATTERNS
# ============================================

# pip install redis
import redis.asyncio as redis
import json
import hashlib
from typing import Optional, Any, Callable
from functools import wraps
import time

# ========== CONNECTION SETUP ==========
class RedisClient:
    """Singleton Redis connection pool"""
    _instance = None
    
    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
            cls._instance.pool = redis.ConnectionPool(
                host="localhost",
                port=6379,
                db=0,
                max_connections=50,
                decode_responses=True
            )
        return cls._instance
    
    def get_client(self) -> redis.Redis:
        return redis.Redis(connection_pool=self.pool)

# Global Redis client
redis_client = RedisClient().get_client()

# ========== PATTERN 1: CACHE-ASIDE (Lazy Loading) ==========
class CacheAside:
    """
    Most common pattern: Check cache, then database, then store in cache
    """
    
    @staticmethod
    async def get_user(user_id: int):
        # 1. Try cache
        cache_key = f"user:{user_id}"
        cached = await redis_client.get(cache_key)
        
        if cached:
            print(f"✅ Cache hit for user {user_id}")
            return json.loads(cached)
        
        # 2. Cache miss - query database
        print(f"💾 Cache miss for user {user_id} - querying DB")
        user = await database.fetch_one(
            "SELECT * FROM users WHERE id = :id",
            {"id": user_id}
        )
        
        if not user:
            return None
        
        # 3. Store in cache (TTL 5 minutes)
        await redis_client.setex(
            cache_key,
            300,  # 5 minutes
            json.dumps(user, default=str)
        )
        
        return user

# ========== PATTERN 2: CACHE INVALIDATION ==========
class CacheInvalidation:
    """
    When data changes, delete the cache
    """
    
    @staticmethod
    async def update_user_email(user_id: int, new_email: str):
        # 1. Update database
        await database.execute(
            "UPDATE users SET email = :email WHERE id = :id",
            {"email": new_email, "id": user_id}
        )
        
        # 2. Invalidate cache (delete, not update)
        cache_key = f"user:{user_id}"
        await redis_client.delete(cache_key)
        
        # 3. Also invalidate any list caches that might contain this user
        await redis_client.delete("users:active")
        await redis_client.delete("users:recent")
        
        print(f"🗑️ Invalidated cache for user {user_id}")

# ========== PATTERN 3: CACHE STAMPEDE PREVENTION ==========
import asyncio
from contextlib import asynccontextmanager

class CacheStampedePrevention:
    """
    Prevents thousands of requests from hitting DB simultaneously
    """
    
    def __init__(self):
        self._locks = {}  # key -> asyncio.Lock
    
    @asynccontextmanager
    async def lock(self, key: str):
        """Mutex per cache key"""
        if key not in self._locks:
            self._locks[key] = asyncio.Lock()
        
        async with self._locks[key]:
            yield
        
        # Clean up lock after use
        if not self._locks[key].locked():
            del self._locks[key]
    
    async def get_user_safe(self, user_id: int):
        cache_key = f"user:{user_id}"
        
        # Try cache first
        cached = await redis_client.get(cache_key)
        if cached:
            return json.loads(cached)
        
        # Cache miss - acquire lock for this user
        async with self.lock(cache_key):
            # Double-check cache (another request might have filled it)
            cached = await redis_client.get(cache_key)
            if cached:
                return json.loads(cached)
            
            # Only ONE request hits the database
            print(f"🔒 Request {id(asyncio.current_task())} got lock - querying DB")
            user = await database.fetch_one(
                "SELECT * FROM users WHERE id = :id",
                {"id": user_id}
            )
            
            # Store in cache
            await redis_client.setex(cache_key, 300, json.dumps(user, default=str))
            
            return user

# ========== PATTERN 4: DECORATOR PATTERN (AOP) ==========
def cached(ttl_seconds: int = 300, prefix: str = "cache"):
    """
    Decorator to automatically cache function results
    """
    def decorator(func: Callable):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            # Create cache key from function name and arguments
            key_parts = [prefix, func.__name__]
            key_parts.extend(str(arg) for arg in args)
            key_parts.extend(f"{k}:{v}" for k, v in kwargs.items())
            cache_key = hashlib.md5(":".join(key_parts).encode()).hexdigest()
            cache_key = f"{prefix}:{cache_key}"
            
            # Try cache
            cached = await redis_client.get(cache_key)
            if cached:
                return json.loads(cached)
            
            # Call function
            result = await func(*args, **kwargs)
            
            # Cache result
            await redis_client.setex(cache_key, ttl_seconds, json.dumps(result, default=str))
            
            return result
        return wrapper
    return decorator

# Usage
@cached(ttl_seconds=600, prefix="user")
async def get_user_by_email(email: str):
    """This result will be cached automatically"""
    return await database.fetch_one(
        "SELECT * FROM users WHERE email = :email",
        {"email": email}
    )

# ========== PATTERN 5: WRITE-THROUGH CACHE ==========
class WriteThroughCache:
    """
    Update cache and database together
    """
    
    @staticmethod
    async def update_user(user_id: int, updates: dict):
        cache_key = f"user:{user_id}"
        
        # Update database
        set_clause = ", ".join([f"{k} = :{k}" for k in updates.keys()])
        query = f"UPDATE users SET {set_clause} WHERE id = :id"
        await database.execute(query, {**updates, "id": user_id})
        
        # Update cache (not delete)
        current_cache = await redis_client.get(cache_key)
        if current_cache:
            user_data = json.loads(current_cache)
            user_data.update(updates)
            await redis_client.setex(cache_key, 300, json.dumps(user_data, default=str))
    
    @staticmethod
    async def create_user(user_data: dict):
        # Insert into database
        user_id = await database.execute(
            "INSERT INTO users (name, email) VALUES (:name, :email)",
            user_data
        )
        
        # Immediately cache the new user
        user_data["id"] = user_id
        cache_key = f"user:{user_id}"
        await redis_client.setex(cache_key, 300, json.dumps(user_data, default=str))
        
        return user_id

# ========== PATTERN 6: RATE LIMITING WITH REDIS ==========
class RateLimiter:
    """
    Sliding window rate limiter using Redis
    """
    
    def __init__(self, max_requests: int, window_seconds: int):
        self.max_requests = max_requests
        self.window_seconds = window_seconds
    
    async def is_allowed(self, user_id: str) -> bool:
        key = f"rate_limit:{user_id}"
        now = time.time()
        window_start = now - self.window_seconds
        
        # Remove old entries
        await redis_client.zremrangebyscore(key, 0, window_start)
        
        # Count requests in current window
        request_count = await redis_client.zcard(key)
        
        if request_count >= self.max_requests:
            return False
        
        # Add current request
        await redis_client.zadd(key, {str(now): now})
        await redis_client.expire(key, self.window_seconds)
        
        return True

# Usage in FastAPI
rate_limiter = RateLimiter(max_requests=100, window_seconds=60)

@app.get("/api/search")
async def search(query: str, request: Request):
    client_ip = request.client.host
    
    if not await rate_limiter.is_allowed(client_ip):
        raise HTTPException(429, "Too many requests")
    
    return {"results": []}

# ========== PATTERN 7: DISTRIBUTED LOCK ==========
class DistributedLock:
    """
    Redis-based lock for distributed systems (multiple servers)
    """
    
    @staticmethod
    async def acquire(lock_key: str, timeout_seconds: int = 10) -> bool:
        """Try to acquire lock, returns True if successful"""
        result = await redis_client.set(
            f"lock:{lock_key}",
            "locked",
            nx=True,  # Only set if not exists
            ex=timeout_seconds  # Auto-expire (prevent deadlock)
        )
        return result is True
    
    @staticmethod
    async def release(lock_key: str):
        await redis_client.delete(f"lock:{lock_key}")
    
    @staticmethod
    @asynccontextmanager
    async def lock(lock_key: str, timeout: int = 10):
        """Context manager for distributed lock"""
        acquired = await DistributedLock.acquire(lock_key, timeout)
        if not acquired:
            raise Exception(f"Could not acquire lock: {lock_key}")
        try:
            yield
        finally:
            await DistributedLock.release(lock_key)

# Usage across multiple servers
async def process_order(order_id: int):
    """Only one server should process this order at a time"""
    async with DistributedLock.lock(f"order:{order_id}", timeout=30):
        # Critical section - only one server enters here
        order = await get_order(order_id)
        if order.status == "pending":
            await process_payment(order)
            await update_order_status(order_id, "processed")

# ========== PATTERN 8: REAL-TIME LEADERBOARD ==========
class Leaderboard:
    """
    Sorted sets for gaming/high-score leaderboards
    """
    
    @staticmethod
    async def add_score(user_id: int, score: int):
        """Add or update user's score"""
        await redis_client.zadd("leaderboard", {str(user_id): score})
    
    @staticmethod
    async def get_top_users(limit: int = 10) -> list:
        """Get top N users by score"""
        results = await redis_client.zrevrange(
            "leaderboard", 0, limit - 1, withscores=True
        )
        return [(int(user_id), score) for user_id, score in results]
    
    @staticmethod
    async def get_user_rank(user_id: int) -> int:
        """Get user's position (0-based)"""
        rank = await redis_client.zrevrank("leaderboard", str(user_id))
        return rank + 1 if rank is not None else None

# ========== PATTERN 9: SESSION STORAGE ==========
class SessionStore:
    """
    Store user sessions in Redis (instead of server memory)
    Allows multiple servers to share sessions
    """
    
    @staticmethod
    async def create_session(user_id: int) -> str:
        session_id = hashlib.md5(f"{user_id}{time.time()}".encode()).hexdigest()
        session_data = {
            "user_id": user_id,
            "created_at": time.time(),
            "last_accessed": time.time()
        }
        
        await redis_client.setex(
            f"session:{session_id}",
            86400,  # 24 hours
            json.dumps(session_data)
        )
        
        return session_id
    
    @staticmethod
    async def get_session(session_id: str) -> Optional[dict]:
        data = await redis_client.get(f"session:{session_id}")
        if data:
            # Update last accessed
            session_data = json.loads(data)
            session_data["last_accessed"] = time.time()
            await redis_client.setex(
                f"session:{session_id}",
                86400,
                json.dumps(session_data)
            )
            return session_data
        return None

# ========== PATTERN 10: CACHE WARMING (Preloading) ==========
class CacheWarmer:
    """
    Preload popular data into cache on application startup
    """
    
    @staticmethod
    async def warm_top_products():
        """Load top 100 products into cache before traffic arrives"""
        top_products = await database.fetch_all(
            """
            SELECT * FROM products 
            ORDER BY view_count DESC 
            LIMIT 100
            """
        )
        
        for product in top_products:
            cache_key = f"product:{product['id']}"
            await redis_client.setex(
                cache_key,
                3600,  # 1 hour
                json.dumps(product, default=str)
            )
        
        print(f"🔥 Warmed cache with {len(top_products)} products")

# ========== PRODUCTION MONITORING ==========
async def monitor_cache_health():
    """Log cache hit ratio and memory usage"""
    info = await redis_client.info("stats")
    hits = info.get("keyspace_hits", 0)
    misses = info.get("keyspace_misses", 1)
    hit_ratio = hits / (hits + misses) if (hits + misses) > 0 else 0
    
    memory_info = await redis_client.info("memory")
    used_memory_mb = memory_info.get("used_memory", 0) / 1024 / 1024
    
    print(f"📊 Cache hit ratio: {hit_ratio:.2%}")
    print(f"💾 Memory usage: {used_memory_mb:.2f} MB")
    
    # Alert if hit ratio drops below 80%
    if hit_ratio < 0.8:
        print("⚠️ WARNING: Low cache hit ratio!")

# ========== CACHE STRATEGY DECISION MATRIX ==========
def choose_cache_strategy(data_type: str, update_frequency: str) -> str:
    """
    Production decision guide
    """
    strategies = {
        ("static", "never"): "Cache forever (TTL = 1 year)",
        ("reference_data", "rarely"): "Cache-aside with long TTL (1 hour)",
        ("user_profile", "sometimes"): "Write-through with short TTL (5 min)",
        ("real_time", "always"): "Don't cache (or cache for 1 second)",
        ("session", "every_request"): "Write-through + TTL (24 hours)",
        ("leaderboard", "realtime"): "Redis sorted sets (no TTL)",
    }
    return strategies.get((data_type, update_frequency), "Cache-aside with 5 min TTL")
```

**Architectural Context**

- **Load Balancer (Nginx)** distributes traffic to multiple app servers.
- **App Servers (4x FastAPI)** each have their own Redis connection pool.
- **Redis Cluster** (master-replica or clustered) provides shared cache across all servers.
- **Database (Postgres)** is the source of truth, but receives far fewer queries due to caching.

**Critical Notes**

- **⚠️ Junior Mistake:** Caching everything. Don't cache frequently changing data (stock prices, live scores). Don't cache large objects (10MB videos).
- **⚠️ Junior Mistake:** No cache invalidation plan. Stale data is worse than slow data. Users will see old information and lose trust.
- **⚠️ Junior Mistake:** Using Redis as a primary database. Redis is in-memory; if it crashes, you lose data (unless you pay for Redis Enterprise with persistence). Always have a fallback to the real database.
- **Performance:** Redis is single-threaded (by design). One slow command (e.g., `KEYS *`) blocks all other requests. Never use `KEYS` in production—use `SCAN`.
- **Security:** Redis has no authentication by default. Always set `requirepass` and use TLS for production. Never expose Redis to the internet.

---

