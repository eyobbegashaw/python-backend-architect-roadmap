**Objective (The 'Why')**

Unit tests prove that your `UserService` works *when its dependencies are mocked*. But in production:
- The database might be down
- The email service might return a 500 error
- The repository might have a SQL syntax error

**Integration tests** test the *connections* between components. They use a real database (but a test database), a real API (but a test endpoint), and real files (but a temp directory).

Integration testing solves the problem of **"It works on my machine but not in production"** by testing the actual infrastructure your code depends on.

**Core Concept (The 'How')**

- **Basic Version:** Start a test database, insert test data, run your code, assert results, clean up.
- **Senior-Level Advanced Version:**
    1. **Test Containers:** Docker containers for databases, message queues, and APIs. Spin up a fresh Postgres container for each test run. No manual setup.
    2. **Database Transactions:** Each test runs in a database transaction that rolls back at the end. Tests are isolated and leave no residue.
    3. **Fixture Factories:** Instead of writing raw SQL to insert test data, use factories (Factory Boy) to generate realistic data.
    4. **Smoke Tests:** A single integration test that verifies the entire system works (e.g., "POST /users → GET /users/1 → DELETE /users/1").
    5. **Contract Testing:** Verify that your API matches the expected contract (using Pact or OpenAPI validator).

**Minimalist Implementation**

```python
# ============================================
# INTEGRATION TESTING WITH REAL DATABASE
# ============================================

# tests/conftest.py (Shared fixtures)
import pytest
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, Session
from fastapi.testclient import TestClient
from app.main import app
from app.database import Base, get_db

# ---------- Database Integration ----------
@pytest.fixture(scope="session")
def test_engine():
    """
    Creates a test database (PostgreSQL or SQLite)
    Scope="session" = created once for all tests
    """
    # Use SQLite for simple tests (in-memory, fast)
    engine = create_engine("sqlite:///./test.db?check_same_thread=False")
    
    # Or use real Postgres (requires running container)
    # engine = create_engine("postgresql://postgres:password@localhost:5432/test_db")
    
    # Create all tables
    Base.metadata.create_all(bind=engine)
    
    yield engine
    
    # Cleanup after all tests
    Base.metadata.drop_all(bind=engine)

@pytest.fixture
def db_session(test_engine):
    """
    Creates a new database session for each test
    Uses transaction rollback for isolation
    """
    connection = test_engine.connect()
    transaction = connection.begin()
    session = Session(bind=connection)
    
    yield session
    
    session.close()
    transaction.rollback()
    connection.close()

@pytest.fixture
def client(db_session):
    """
    FastAPI test client with database session injection
    """
    def override_get_db():
        try:
            yield db_session
        finally:
            pass
    
    app.dependency_overrides[get_db] = override_get_db
    
    with TestClient(app) as test_client:
        yield test_client
    
    app.dependency_overrides.clear()

# ---------- Test Data Factories ----------
# pip install factory-boy
import factory
from app.models import User, Order

class UserFactory(factory.Factory):
    """Generates realistic user data"""
    class Meta:
        model = User
    
    id = factory.Sequence(lambda n: n)
    email = factory.Sequence(lambda n: f"user{n}@example.com")
    name = factory.Faker("name")
    is_active = True
    created_at = factory.Faker("date_time_this_year")

class OrderFactory(factory.Factory):
    class Meta:
        model = Order
    
    id = factory.Sequence(lambda n: n)
    user_id = factory.SubFactory(UserFactory)  # Creates associated user
    total_amount = factory.Faker("pyfloat", positive=True, min_value=10, max_value=1000)
    status = "pending"

# ============================================
# INTEGRATION TESTS
# ============================================

def test_create_user_in_database(db_session):
    """Tests that UserRepository actually writes to database"""
    from app.repositories import UserRepository
    
    repo = UserRepository(db_session)
    
    # Create user through repository
    user = repo.create(email="test@example.com", name="Integration Test")
    
    # Verify it exists in the REAL database
    saved_user = db_session.query(User).filter(User.id == user.id).first()
    assert saved_user is not None
    assert saved_user.email == "test@example.com"
    assert saved_user.name == "Integration Test"

def test_fastapi_create_user_endpoint(client):
    """Tests the full HTTP endpoint with real database"""
    response = client.post(
        "/users/register",
        json={
            "email": "api@example.com",
            "name": "API Test User",
            "password": "SecurePass123!"
        }
    )
    
    assert response.status_code == 201
    data = response.json()
    assert data["email"] == "api@example.com"
    assert "id" in data
    
    # Verify database has the user
    get_response = client.get(f"/users/{data['id']}")
    assert get_response.status_code == 200
    assert get_response.json()["email"] == "api@example.com"

def test_order_workflow(client, db_session):
    """Smoke test: Complete order lifecycle"""
    
    # 1. Create user
    user_response = client.post("/users/register", json={
        "email": "order@example.com",
        "name": "Order Tester",
        "password": "test123"
    })
    user_id = user_response.json()["id"]
    
    # 2. Create order
    order_response = client.post("/orders", json={
        "user_id": user_id,
        "items": [{"product_id": 1, "quantity": 2}]
    })
    assert order_response.status_code == 201
    order_id = order_response.json()["id"]
    
    # 3. Get order
    get_response = client.get(f"/orders/{order_id}")
    assert get_response.status_code == 200
    assert get_response.json()["status"] == "pending"
    
    # 4. Process payment
    payment_response = client.post(f"/orders/{order_id}/pay", json={
        "payment_method": "credit_card",
        "card_token": "tok_visa"
    })
    assert payment_response.status_code == 200
    
    # 5. Verify order status updated
    final_response = client.get(f"/orders/{order_id}")
    assert final_response.json()["status"] == "paid"

# ============================================
# TEST CONTAINERS (Real PostgreSQL)
# ============================================
# pip install pytest-docker
import pytest
from pytest_docker import docker_compose

@pytest.fixture(scope="session")
def postgres_container(docker_compose):
    """
    Spins up a real PostgreSQL container for testing
    Requires docker-compose.yml:
    
    version: '3.8'
    services:
      postgres_test:
        image: postgres:15
        environment:
          POSTGRES_DB: testdb
          POSTGRES_USER: testuser
          POSTGRES_PASSWORD: testpass
        ports:
          - "5433:5432"
    """
    import time
    import psycopg2
    
    # Wait for PostgreSQL to be ready
    for _ in range(30):
        try:
            conn = psycopg2.connect(
                host="localhost",
                port=5433,
                database="testdb",
                user="testuser",
                password="testpass"
            )
            conn.close()
            break
        except:
            time.sleep(1)
    
    yield "postgresql://testuser:testpass@localhost:5433/testdb"

def test_with_real_postgres(postgres_container):
    """Runs against a real PostgreSQL instance"""
    from sqlalchemy import create_engine, text
    
    engine = create_engine(postgres_container)
    
    with engine.connect() as conn:
        result = conn.execute(text("SELECT 1 + 1"))
        assert result.scalar() == 2

# ============================================
# EXTERNAL API INTEGRATION (With Mock Server)
# ============================================
# Using pytest-httpx for HTTP mocking

import httpx
import pytest

@pytest.mark.asyncio
async def test_external_api_integration(httpx_mock):
    """
    Tests code that calls external APIs
    without actually hitting the real API
    """
    from app.services import WeatherService
    
    # Mock the external API response
    httpx_mock.add_response(
        url="https://api.weather.com/v1/current",
        method="GET",
        json={"temperature": 22.5, "conditions": "sunny"},
        status_code=200
    )
    
    service = WeatherService()
    result = await service.get_temperature("London")
    
    assert result == 22.5
    
    # Verify the correct request was made
    assert httpx_mock.get_request(url="https://api.weather.com/v1/current") is not None

# ============================================
# LOAD TESTING (Integration)
# ============================================
# pip install locust

"""
# locustfile.py
from locust import HttpUser, task, between

class WebsiteUser(HttpUser):
    wait_time = between(1, 5)
    
    @task
    def get_users(self):
        self.client.get("/users")
    
    @task(3)
    def create_order(self):
        self.client.post("/orders", json={
            "user_id": 1,
            "items": [{"product_id": 1, "quantity": 1}]
        })

# Run: locust --host=http://localhost:8000
# Open http://localhost:8089
# Simulate 1000 concurrent users
"""

# ============================================
# CONTRACT TESTING (Pact)
# ============================================
"""
Ensures Provider (your API) matches Consumer (frontend app) expectations
"""

# Consumer test (frontend team writes)
"""
from pact import Consumer, Provider

def test_user_contract():
    pact = Consumer('FrontendApp').has_pact_with(Provider('UserAPI'))
    pact.given('user exists').upon_receiving('request for user').with_request(
        method='GET', path='/users/1'
    ).will_respond_with(
        status=200,
        body={'id': 1, 'name': 'Alice', 'email': 'alice@example.com'}
    )
    
    with pact:
        response = requests.get(pact.uri + '/users/1')
        assert response.json()['name'] == 'Alice'
"""

# ============================================
# DATABASE MIGRATION TESTING
# ============================================

def test_migrations_are_reversible(db_session):
    """
    Critical: Ensures alembic downgrade works
    """
    from alembic import command
    from alembic.config import Config
    
    alembic_cfg = Config("alembic.ini")
    
    # Get current revision
    command.current(alembic_cfg)
    
    # Downgrade one step
    command.downgrade(alembic_cfg, "-1")
    
    # Upgrade again
    command.upgrade(alembic_cfg, "head")
    
    # Verify tables still exist
    inspector = inspect(db_session.get_bind())
    tables = inspector.get_table_names()
    assert "users" in tables

# ============================================
# TESTING ASYNC CODE
# ============================================
import pytest_asyncio

@pytest_asyncio.fixture
async def async_db_session():
    """Async fixture for FastAPI with async SQLAlchemy"""
    from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession
    from sqlalchemy.orm import sessionmaker
    
    engine = create_async_engine("sqlite+aiosqlite:///./test.db")
    async_session = sessionmaker(engine, class_=AsyncSession, expire_on_commit=False)
    
    async with async_session() as session:
        yield session
        await session.rollback()

@pytest.mark.asyncio
async def test_async_repository(async_db_session):
    from app.repositories import AsyncUserRepository
    
    repo = AsyncUserRepository(async_db_session)
    user = await repo.create("async@example.com", "Async Tester")
    
    assert user.id is not None
    assert user.email == "async@example.com"

# ============================================
# SNAPSHOT TESTING (API Responses)
# ============================================
# pip install syrupy

def test_api_response_snapshot(client, snapshot):
    """
    Captures API response and compares future runs
    If response changes intentionally, run with --snapshot-update
    """
    response = client.get("/users/1")
    assert response.status_code == 200
    assert response.json() == snapshot

# ============================================
# PRODUCTION INTEGRATION TESTS
# ============================================
import os

@pytest.mark.integration
def test_production_health_check():
    """
    Runs against staging/production environment
    (Not in CI - runs separately)
    """
    import requests
    
    # Only run if STAGING_URL is set
    staging_url = os.environ.get("STAGING_URL")
    if not staging_url:
        pytest.skip("STAGING_URL not set")
    
    response = requests.get(f"{staging_url}/health")
    assert response.status_code == 200
    assert response.json()["status"] == "healthy"
    
    # Test database connectivity (via health endpoint)
    response = requests.get(f"{staging_url}/health/db")
    assert response.status_code == 200
```

**Architectural Context**

- **Local Development:** Run integration tests against SQLite or test containers before pushing.
- **CI/CD Pipeline:** Run integration tests against a dedicated test database (separate from production). Fail the build if tests fail.
- **Staging Environment:** Run full integration tests (including external APIs) against a staging environment before production deployment.
- **Monitoring:** After deployment, run smoke tests (a subset of integration tests) to verify production is healthy.

**Critical Notes**

- **⚠️ Junior Mistake:** Running integration tests against the production database. Use a separate test database that can be wiped.
- **⚠️ Junior Mistake:** Not cleaning up test data. Tests that create users should delete them. Use transaction rollback (as shown above).
- **⚠️ Junior Mistake:** Slow integration tests (minutes). Optimize by:
    - Using in-memory SQLite for simple tests
    - Running integration tests in parallel (`pytest -n auto`)
    - Separating fast unit tests from slow integration tests
- **Performance:** Integration tests are 10-100x slower than unit tests. Run unit tests on every commit, integration tests on pull requests or nightly.
- **Security:** Never commit `.env` files with test credentials. Use environment variables in CI/CD.

---

 