**Objective (The 'Why')**

Your query: `SELECT * FROM orders WHERE user_id = 12345 AND created_at > '2024-01-01'`

Without an index: The database reads **every row** in the `orders` table (sequential scan). If you have 10 million orders, this query takes 5 seconds.

With an index: The database uses a **B-Tree** (like a phone book sorted by last name) to jump directly to `user_id = 12345`, then filter by date. This query takes 5 milliseconds.

Indexing solves the problem of **slow queries**. It is the single biggest performance lever you have. A missing index is responsible for 90% of production database slowdowns.

**Core Concept (The 'How')**

- **Basic Version:**
    - **Primary Key Index:** Automatically created on `id` column. Fastest lookup.
    - **Single-Column Index:** `CREATE INDEX idx_user_id ON orders(user_id)`. Speeds up `WHERE user_id = ?`.
    - **Composite Index:** `CREATE INDEX idx_user_date ON orders(user_id, created_at)`. Speeds up `WHERE user_id = ? AND created_at > ?`. Order of columns matters!

- **Senior-Level Advanced Version:**
    1. **Index Covering (Index-Only Scan):** If your index contains *all* the columns in your `SELECT`, the database never touches the main table. Example: `CREATE INDEX idx_covering ON orders(user_id, created_at, total_amount)`. Query `SELECT user_id, created_at, total_amount FROM orders WHERE user_id = 123` is 10x faster.
    2. **Partial Indexes:** Index only a subset of rows. `CREATE INDEX idx_active_users ON users(email) WHERE is_active = true`. Saves disk space and speeds up queries on active users.
    3. **Index Condition Pushdown (ICP):** The database filters rows inside the index before reading the table. Reduces I/O.
    4. **Monitoring Missing Indexes:** Postgres `pg_stat_statements` extension shows which queries are slow and missing indexes. Seniors run this weekly.
    5. **The Cost of Indexes:** Every index slows down `INSERT`, `UPDATE`, `DELETE` (the index must be updated). A table with 10 indexes on 10 columns will be slow for writes. Seniors trade read speed for write speed based on workload.

**Minimalist Implementation**

```python
# ============================================
# SQLAlchemy Index Definitions
# ============================================
from sqlalchemy import Column, Integer, String, DateTime, Index, Text
from sqlalchemy.ext.declarative import declarative_base

Base = declarative_base()

class Order(Base):
    __tablename__ = 'orders'
    
    id = Column(Integer, primary_key=True)
    user_id = Column(Integer, nullable=False)
    product_id = Column(Integer, nullable=False)
    status = Column(String(20), nullable=False)  # pending, shipped, delivered
    created_at = Column(DateTime, nullable=False)
    total_amount = Column(Integer)
    notes = Column(Text)
    
    # ========== INDEX STRATEGIES ==========
    
    # 1. Simple index (speeds up WHERE user_id = ?)
    __table_args__ = (
        Index('idx_orders_user_id', 'user_id'),
        
        # 2. Composite index (speeds up user_id + created_at together)
        Index('idx_orders_user_created', 'user_id', 'created_at'),
        
        # 3. Covering index (includes extra columns to avoid table lookup)
        #    For queries that only need user_id, created_at, total_amount
        Index('idx_orders_covering', 'user_id', 'created_at', 'total_amount'),
        
        # 4. Partial index (only pending orders)
        Index('idx_orders_pending', 'created_at', 
              postgresql_where=(status == 'pending')),
        
        # 5. Descending index (for ORDER BY created_at DESC)
        Index('idx_orders_recent', created_at.desc()),
        
        # 6. Expression index (index on function result)
        #    Speeds up WHERE DATE(created_at) = '2024-01-01'
        Index('idx_orders_date_only', 
              func.date(created_at), 
              postgresql_using='btree'),
    )

# ============================================
# ANALYZING QUERIES (The EXPLAIN command)
# ============================================
from sqlalchemy import text
from sqlalchemy.orm import Session

def analyze_query(session: Session):
    """
    Senior pattern: EXPLAIN every slow query
    """
    
    # Bad query (no index on user_id)
    slow_query = text("""
        EXPLAIN (ANALYZE, BUFFERS) 
        SELECT * FROM orders WHERE user_id = 12345
    """)
    result = session.execute(slow_query)
    print("SLOW QUERY (Seq Scan - reads entire table):")
    for row in result:
        print(row)
    
    # After adding index idx_orders_user_id
    fast_query = text("""
        EXPLAIN (ANALYZE, BUFFERS) 
        SELECT * FROM orders WHERE user_id = 12345
    """)
    result = session.execute(fast_query)
    print("\nFAST QUERY (Index Scan):")
    for row in result:
        print(row)
    
    # Expected output difference:
    # Slow: "Seq Scan on orders (cost=0.00..458.00 rows=1 width=72)"
    # Fast: "Index Scan using idx_orders_user_id on orders (cost=0.29..8.31 rows=1 width=72)"

# ============================================
# REAL-WORLD OPTIMIZATION PATTERNS
# ============================================

class QueryOptimizer:
    """
    Production patterns for common scenarios
    """
    
    @staticmethod
    def pagination_optimization(session: Session, page: int, page_size: int):
        """
        Problem: OFFSET on large tables is slow (skips rows)
        Solution: Keyset pagination (use last ID)
        """
        # BAD: OFFSET 1000000 scans millions of rows
        bad_query = text("""
            SELECT * FROM orders 
            ORDER BY id 
            LIMIT :limit OFFSET :offset
        """)
        
        # GOOD: Use WHERE id > last_id
        last_id = page * page_size
        good_query = text("""
            SELECT * FROM orders 
            WHERE id > :last_id 
            ORDER BY id 
            LIMIT :limit
        """)
        return session.execute(good_query, {"last_id": last_id, "limit": page_size})
    
    @staticmethod
    def count_optimization(session: Session):
        """
        Problem: SELECT COUNT(*) on large table is slow
        Solution: Use estimated count from statistics
        """
        # Exact count (slow on 10M rows)
        slow_count = text("SELECT COUNT(*) FROM orders")
        
        # Estimated count (fast, ±10% accuracy)
        estimated_count = text("""
            SELECT reltuples::bigint AS estimate 
            FROM pg_class 
            WHERE relname = 'orders'
        """)
        result = session.execute(estimated_count)
        return result.scalar()
    
    @staticmethod
    def batch_update(session: Session):
        """
        Problem: Updating 1M rows one by one (hours)
        Solution: Bulk update in batches
        """
        batch_size = 1000
        while True:
            result = session.execute(text("""
                UPDATE orders 
                SET status = 'archived' 
                WHERE status = 'old' 
                AND id IN (
                    SELECT id FROM orders 
                    WHERE status = 'old' 
                    LIMIT :batch_size
                )
            """), {"batch_size": batch_size})
            
            session.commit()
            
            if result.rowcount < batch_size:
                break  # Done

# ============================================
# MONITORING: Find missing indexes
# ============================================
def find_missing_indexes(session: Session):
    """
    Postgres query to find queries that would benefit from indexes
    """
    query = text("""
        SELECT 
            schemaname,
            tablename,
            attname AS column_name,
            seq_scan,
            seq_tup_read,
            idx_scan,
            seq_tup_read / seq_scan AS avg_rows_per_scan
        FROM pg_stat_user_tables
        JOIN pg_stat_user_indexes USING (relid)
        WHERE seq_scan > 0 
        AND seq_tup_read / seq_scan > 1000  -- Scans reading >1000 rows
        ORDER BY seq_tup_read DESC
        LIMIT 10
    """)
    
    result = session.execute(query)
    print("🔍 Tables missing indexes (high sequential scan cost):")
    for row in result:
        print(f"   Table {row.tablename}.{row.column_name}: {row.seq_scan} scans, "
              f"avg {row.avg_rows_per_scan} rows each")

# ============================================
# THE GOLDEN RULES (Senior Checklist)
# ============================================
def senior_indexing_rules():
    """
    Print the immutable laws of indexing
    """
    rules = [
        "1. Index columns used in WHERE, JOIN, ORDER BY, GROUP BY",
        "2. For composite indexes: Put most selective column first (e.g., status='active' before created_at)",
        "3. Don't index low-cardinality columns (e.g., boolean with 50/50 split) - waste of space",
        "4. Monitor index usage: Remove unused indexes (they slow writes)",
        "5. Use partial indexes for filtering on common values (WHERE is_active=true)",
        "6. Consider GIN indexes for full-text search (LIKE '%term%' doesn't use B-Tree)",
        "7. Test with real data volume: Indexes that work on 1k rows fail on 1M rows",
    ]
    print("\n".join(rules))
```

**Architectural Context**

- **Database Layer:** Indexes are stored on disk alongside tables. They are separate structures.
- **ORM Layer:** SQLAlchemy indexes are defined in models, but the actual index exists only in the database.
- **Migration Layer:** Alembic creates indexes during migrations. For large tables, add indexes with `CONCURRENTLY` (separate migration).
- **Query Layer:** The query planner decides whether to use an index. `EXPLAIN` shows the decision.

**Critical Notes**

- **⚠️ Junior Mistake:** Indexing every column "just in case". Each index adds overhead to writes. A table with 20 indexes on 10M rows will have `INSERT` latency of seconds.
- **⚠️ Junior Mistake:** Not understanding index order. `INDEX(a, b)` helps `WHERE a = ? AND b = ?` AND `WHERE a = ?` but NOT `WHERE b = ?`. The leftmost column must be in the query.
- **⚠️ Junior Mistake:** Using `LIKE '%term%'` (leading wildcard). Standard B-Tree indexes cannot help this. Use PostgreSQL `pg_trgm` GIN index or Elasticsearch.
- **Performance:** An index scan is not always faster than a sequential scan. If your query reads >30% of the table, a sequential scan is faster (less random I/O).
- **Security:** Indexes on sensitive columns (SSN, credit card) are not encrypted. If someone steals your database backup, indexes expose the data.

---

