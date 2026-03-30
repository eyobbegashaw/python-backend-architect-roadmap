**Objective (The 'Why')**

Imagine you need to build a house. You have two toolkits:

- **Django ORM:** A pre-fabricated home kit. Everything fits together perfectly. You can build a standard house very fast. But if you want a circular room or a floating staircase, the kit fights you.
- **SQLAlchemy:** A full hardware store with unlimited lumber, welding equipment, and power tools. It takes longer to build, but you can construct *anything*—from a doghouse to a skyscraper.

This file solves the **"Which tool do I use?"** dilemma. Both map Python objects to database tables (ORM = Object-Relational Mapping). But they make fundamentally different trade-offs between "convention" (easy to start) and "control" (flexibility).

**Core Concept (The 'How')**

- **Basic Version:**
    - **Django ORM:** Active Record pattern. The model *is* the database row. `user.save()` writes to SQL. Tightly coupled. Great for CRUD apps (blogs, e-commerce, content management).
    - **SQLAlchemy:** Data Mapper pattern. You define a `Table` (schema) and a separate `User` class. A "Session" tracks changes and flushes them. Loosely coupled. Great for complex business logic (financial systems, analytics, microservices).

- **Senior-Level Advanced Version:**
    1.  **The Query Generation:** Django generates SQL for you. 80% of the time it's fine. 20% of the time it generates `SELECT *` with 5 nested subqueries (N+1 problem). SQLAlchemy gives you explicit control: `select(User).where(User.name == "alice")`.
    2.  **The Session vs Auto-commit:** Django commits to the database immediately on `.save()`. SQLAlchemy has a "unit of work" pattern—you make many changes, then `session.commit()` once. This allows atomic transactions across multiple tables.
    3.  **The Migration Philosophy:** Django's migrations are automatic (`makemigrations`). Great for solo devs. SQLAlchemy uses Alembic (separate file)—manual but precise. Seniors prefer Alembic for production systems because you can hand-write complex migrations (adding indexes with `CONCURRENTLY` in Postgres).
    4.  **Async Support:** Django ORM is mostly synchronous (blocks the event loop). SQLAlchemy 1.4+ has `async` support (`select(User).where(...)` with `await session.execute()`). For FastAPI microservices, SQLAlchemy async is mandatory.

**Minimalist Implementation**

```python
# ============================================
# DJANGO ORM STYLE (Active Record)
# ============================================
# django/models.py
from django.db import models

class Product(models.Model):
    name = models.CharField(max_length=200)
    price = models.DecimalField(max_digits=10, decimal_places=2)
    is_active = models.BooleanField(default=True)
    
    class Meta:
        indexes = [
            models.Index(fields=['price']),  # Explicit index
        ]

    def __str__(self):
        return self.name

# Usage in Django view
def get_active_products():
    # Django generates: SELECT * FROM product WHERE is_active = True
    products = Product.objects.filter(is_active=True)
    
    # ⚠️ N+1 problem: Each product.price query hits DB again
    for product in products:
        print(f"{product.name}: {product.price}")
    
    # Fix with select_related or prefetch_related
    products = Product.objects.filter(is_active=True).select_related('category')
    return products

# ============================================
# SQLALCHEMY STYLE (Data Mapper)
# ============================================
# sqlalchemy/models.py
from sqlalchemy import Table, Column, Integer, String, Numeric, Boolean, ForeignKey
from sqlalchemy.orm import declarative_base, relationship, Session

Base = declarative_base()

# Explicit table definition (separate from class)
class Product(Base):
    __tablename__ = 'products'
    
    id = Column(Integer, primary_key=True)
    name = Column(String(200), nullable=False)
    price = Column(Numeric(10, 2), nullable=False)
    is_active = Column(Boolean, default=True)
    category_id = Column(Integer, ForeignKey('categories.id'))
    
    # Relationship is explicit
    category = relationship("Category", back_populates="products")

class Category(Base):
    __tablename__ = 'categories'
    id = Column(Integer, primary_key=True)
    name = Column(String(100))
    products = relationship("Product", back_populates="category")

# Usage in FastAPI
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import select

async def get_active_products_async(session: AsyncSession):
    # Explicit SELECT statement (not hidden magic)
    stmt = select(Product).where(Product.is_active == True)
    result = await session.execute(stmt)
    products = result.scalars().all()
    
    # Async prevents N+1 by explicit joins
    stmt = select(Product).options(joinedload(Product.category))
    result = await session.execute(stmt)
    return result.scalars().all()

# ============================================
# ADVANCED: Raw SQL when needed
# ============================================

# Django: Raw SQL is awkward
def django_raw_sql():
    from django.db import connection
    with connection.cursor() as cursor:
        cursor.execute("""
            SELECT p.name, COUNT(o.id) 
            FROM products p
            LEFT JOIN orders o ON p.id = o.product_id
            GROUP BY p.id
        """)
        return cursor.fetchall()

# SQLAlchemy: Raw SQL is first-class
def sqlalchemy_raw_sql(session: Session):
    from sqlalchemy import text
    result = session.execute(text("""
        SELECT p.name, COUNT(o.id) 
        FROM products p
        LEFT JOIN orders o ON p.id = o.product_id
        GROUP BY p.id
    """))
    return result.fetchall()

# ============================================
# DECISION MATRIX IN CODE
# ============================================
def choose_orm(project_requirements: dict) -> str:
    """
    Production decision logic
    """
    if project_requirements.get("framework") == "Django":
        return "Django ORM (Django without ORM is just a templating engine)"
    
    if project_requirements.get("needs_async"):
        return "SQLAlchemy 2.0+ (async support is production-ready)"
    
    if project_requirements.get("complex_queries", 0) > 10:
        return "SQLAlchemy (control over joins and subqueries)"
    
    if project_requirements.get("team_size") > 5:
        return "SQLAlchemy (explicit > implicit for team maintenance)"
    
    return "Django ORM (if you need to ship in 2 weeks)"
```

**Architectural Context**

- **Django Monolith:** Django ORM sits inside `models.py`. The View calls `Model.objects.filter()`. The Template renders it. Tight coupling is a feature here.
- **FastAPI Microservice:** SQLAlchemy Core (not ORM) or SQLAlchemy ORM with Repository Pattern. The `Repository` layer abstracts the database. The `Service` layer never touches SQLAlchemy directly.
- **Migration Tool:** Django has built-in migrations. SQLAlchemy requires Alembic (next file). In production, Alembic is more powerful but requires discipline.

**Critical Notes**

- **⚠️ Junior Mistake (Django):** Using `Product.objects.all()` in a template loop. Each iteration hits the database (N+1 queries). Use `select_related` (for ForeignKey) or `prefetch_related` (for ManyToMany).
- **⚠️ Junior Mistake (SQLAlchemy):** Forgetting `session.expunge_all()` or letting sessions live too long. A session keeps a cache of every object it loaded. After 10,000 objects, memory explodes.
- **⚠️ Junior Mistake (Both):** Using the ORM to load 100,000 rows and loop over them in Python. This kills your app. Use `values()` (Django) or `yield_per()` (SQLAlchemy) for streaming.
- **Performance:** Django ORM is slower than SQLAlchemy for complex queries because it does more type conversion. But for 95% of apps, the difference is irrelevant. The real bottleneck is always missing indexes or bad schema design.

---

 