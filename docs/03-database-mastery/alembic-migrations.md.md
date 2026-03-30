**Objective (The 'Why')**

Your database schema is a living thing. You start with a `users` table (name, email). Then you need a `password_hash` column. Then you rename `name` to `full_name`. Then you delete the `old_phone` column.

Doing this manually on production leads to:
- "Oops, I dropped the wrong column" (data loss)
- "Migration works on my machine but fails on production" (environment differences)
- "The team has 3 different versions of the schema" (collaboration hell)

**Alembic** is a version control system for your database schema. Every change is a migration file (like a Git commit). You can go "up" (add a column) or "down" (remove it). It solves the problem of **schema evolution** without downtime or data loss.

**Core Concept (The 'How')**

- **Basic Version:**
    1. `alembic init migrations` (creates a migration environment)
    2. `alembic revision --autogenerate -m "add email column"` (Alembic compares your SQLAlchemy models to the database and generates a migration script)
    3. `alembic upgrade head` (applies all pending migrations)
    4. `alembic downgrade -1` (reverts the last migration)

- **Senior-Level Advanced Version:**
    1. **Online Migrations (Zero Downtime):** Adding a `NOT NULL` column to a table with 10 million rows will lock the table for minutes (downtime!). Seniors break it into steps:
        - Migration 1: Add column as `NULLABLE`
        - Code deploy: Backfill the data in batches
        - Migration 2: Alter column to `NOT NULL`
    2. **Data Migrations:** Sometimes you need to transform data (e.g., split `full_name` into `first_name` and `last_name`). Alembic lets you write Python code inside migrations that runs *during* the deploy.
    3. **Conditional Migrations:** Check if a column exists before adding it (so the migration is idempotent—safe to run multiple times).
    4. **Postgres-specific Features:** Using `CONCURRENTLY` to add indexes without locking the table, or `IF NOT EXISTS` for safe repeated runs.

**Minimalist Implementation**

```python
# ============================================
# alembic/env.py (Configuration)
# ============================================
# This file tells Alembic how to connect to your DB and find your models

from logging.config import fileConfig
from sqlalchemy import engine_from_config, pool
from alembic import context
import sys
from pathlib import Path

# Add your project to Python path
sys.path.append(str(Path(__file__).parent.parent))

# Import your SQLAlchemy models (so Alembic can see them)
from app.models import Base  # Your declarative_base instance

config = context.config
fileConfig(config.config_file_name)

# This is the critical line: Alembic compares to your models
target_metadata = Base.metadata

def run_migrations_offline():
    """Generate SQL scripts without connecting to DB"""
    context.configure(
        url=config.get_main_option("sqlalchemy.url"),
        target_metadata=target_metadata,
        literal_binds=True,
        dialect_opts={"paramstyle": "named"},
    )
    with context.begin_transaction():
        context.run_migrations()

def run_migrations_online():
    """Connect to DB and apply migrations"""
    connectable = engine_from_config(
        config.get_section(config.config_ini_section),
        prefix="sqlalchemy.",
        poolclass=pool.NullPool,
    )
    with connectable.connect() as connection:
        context.configure(
            connection=connection, 
            target_metadata=target_metadata
        )
        with context.begin_transaction():
            context.run_migrations()

# ============================================
# EXAMPLE MIGRATION: Add user roles table
# ============================================
# File: migrations/versions/20240115_1234_add_user_roles.py

"""Add user roles table

Revision ID: 20240115_1234
Revises: previous_revision_id
Create Date: 2024-01-15 12:34:56.789012
"""
from alembic import op
import sqlalchemy as sa

# Revision identifiers
revision = '20240115_1234'
down_revision = 'previous_revision_id'
branch_labels = None
depends_on = None

def upgrade() -> None:
    """Apply the migration (moving forward)"""
    
    # 1. Create new table
    op.create_table(
        'user_roles',
        sa.Column('id', sa.Integer, primary_key=True),
        sa.Column('user_id', sa.Integer, sa.ForeignKey('users.id'), nullable=False),
        sa.Column('role_name', sa.String(50), nullable=False),
        sa.Column('created_at', sa.DateTime, server_default=sa.func.now()),
        sa.UniqueConstraint('user_id', 'role_name', name='uq_user_role')
    )
    
    # 2. Add index for performance
    op.create_index('idx_user_roles_user_id', 'user_roles', ['user_id'])
    
    # 3. Data migration: Give existing admins the 'admin' role
    connection = op.get_bind()
    connection.execute(
        sa.text("""
            INSERT INTO user_roles (user_id, role_name)
            SELECT id, 'admin' FROM users WHERE is_admin = true
            ON CONFLICT DO NOTHING
        """)
    )
    
    # 4. Remove old column (after data migration)
    op.drop_column('users', 'is_admin')

def downgrade() -> None:
    """Rollback the migration (moving backward)"""
    
    # Reverse order of upgrade
    op.add_column('users', sa.Column('is_admin', sa.Boolean, default=False))
    
    # Restore data from roles
    connection = op.get_bind()
    connection.execute(
        sa.text("""
            UPDATE users 
            SET is_admin = true 
            WHERE id IN (SELECT user_id FROM user_roles WHERE role_name = 'admin')
        """)
    )
    
    op.drop_index('idx_user_roles_user_id')
    op.drop_table('user_roles')

# ============================================
# SENIOR PATTERN: Zero-downtime migration
# ============================================
# Adding a NOT NULL column to a large table

def upgrade_zero_downtime() -> None:
    """Add NOT NULL column without locking table"""
    
    # Step 1: Add column as nullable (fast, no lock)
    op.add_column('orders', sa.Column('status', sa.String(20), nullable=True))
    
    # Step 2: Backfill in batches (outside migration, in application code)
    # This is done by a background job, not inside the migration
    
    # Step 3: After backfill completes, alter to NOT NULL
    # This is a SEPARATE migration deployed later
    op.alter_column('orders', 'status', nullable=False, server_default='pending')

def upgrade_postgres_concurrent_index() -> None:
    """Add index without locking table (Postgres only)"""
    
    # Standard CREATE INDEX locks the table for writes
    # op.create_index('idx_big_table', 'big_table', ['column'])
    
    # Postgres-specific: CONCURRENTLY (no lock, but takes longer)
    op.execute("""
        CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_big_table 
        ON big_table (column)
    """)
```

**Production Migration Script (Makefile/shell):**

```bash
#!/bin/bash
# deploy.sh - Safe migration deployment

echo "Starting zero-downtime deployment..."

# 1. Run migrations (Alembic is idempotent)
alembic upgrade head

# 2. If migration fails, abort deploy
if [ $? -ne 0 ]; then
    echo "Migration failed! Rolling back..."
    alembic downgrade -1
    exit 1
fi

# 3. Start new code version (with backward-compatible schema)
systemctl restart myapp

echo "Deployment complete"
```

**Architectural Context**

- **SQLAlchemy Models** define the *desired* schema.
- **Alembic** compares desired vs actual, generates migration scripts.
- **Migration scripts** are stored in Git (version controlled with your code).
- **CI/CD Pipeline** runs `alembic upgrade head` before starting new code.
- **Production Database** has an `alembic_version` table tracking which revision is applied.

**Critical Notes**

- **⚠️ Junior Mistake:** Running `alembic revision --autogenerate` on production. Autogenerate is for *development only*. It misses renames (thinks you dropped and added a column → data loss!). Always hand-edit production migrations.
- **⚠️ Junior Mistake:** Putting data migrations (large backfills) inside `upgrade()`. This locks the table for hours. Run data migrations as separate background jobs.
- **⚠️ Junior Mistake:** Forgetting the `downgrade()` script. Without it, you cannot rollback a failed deploy. Always write the downgrade.
- **Security:** Never put secrets (passwords) in migration files. Use environment variables in `alembic.ini`.
- **Performance:** For tables > 1 million rows, test migrations on a staging replica first. A missing index creation can lock your production database for 10 minutes.

---

 