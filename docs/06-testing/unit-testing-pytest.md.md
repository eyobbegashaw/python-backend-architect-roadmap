**Objective (The 'Why')**

Imagine you are building a Lego castle. A **unit test** is checking that a single red brick connects to a single yellow brick. It isolates that one connection. It does not care about the roof, the tower, or the drawbridge.

Unit testing solves the problem of **regression**—code that used to work but breaks after a change. By testing each function in isolation, you build confidence that your individual pieces are correct.

**Core Concept (The 'How')**

- **Basic Version:** Write functions that call your code and assert expected outcomes. Run them with `pytest`.
- **Senior-Level Advanced Version:**
    1. **Test Structure (AAA):** Arrange (set up data), Act (call the function), Assert (check the result).
    2. **Fixtures:** Reusable setup code (database connection, mock objects, test data). Pytest fixtures are injected via function arguments.
    3. **Parametrization:** Run the same test with 10 different inputs. One test function, 10 test cases.
    4. **Mocking:** Replace real dependencies (database, API, file system) with fake ones that return controlled values. This keeps tests fast and isolated.
    5. **Coverage:** Measure which lines of code are executed by tests. Aim for 80-90% (100% is often a waste of time).
    6. **Property-Based Testing:** Generate random inputs and verify properties hold (e.g., `sorted(list).reverse() == sorted(list, reverse=True)`).

**Minimalist Implementation**

```python
# ============================================
# UNIT TESTING WITH PYTEST
# ============================================

# First, the code we want to test (production code)
# app/calculator.py

class Calculator:
    """Simple calculator with business logic"""
    
    @staticmethod
    def add(a: int, b: int) -> int:
        return a + b
    
    @staticmethod
    def divide(a: int, b: int) -> float:
        if b == 0:
            raise ValueError("Cannot divide by zero")
        return a / b
    
    @staticmethod
    def is_even(number: int) -> bool:
        return number % 2 == 0

# app/user_service.py (with dependencies)
class UserRepository:
    def get_user(self, user_id: int):
        # Real implementation talks to database
        pass

class EmailService:
    def send_welcome(self, email: str):
        # Real implementation sends email via SMTP
        pass

class UserService:
    def __init__(self, repo: UserRepository, email: EmailService):
        self.repo = repo
        self.email = email
    
    def register_user(self, user_id: int) -> dict:
        user = self.repo.get_user(user_id)
        if not user:
            raise ValueError("User not found")
        
        if user.get("is_active"):
            raise ValueError("User already active")
        
        user["is_active"] = True
        self.repo.save(user)
        self.email.send_welcome(user["email"])
        
        return user

# ============================================
# TESTS (tests/test_calculator.py)
# ============================================

import pytest
from app.calculator import Calculator

# ---------- Basic Tests ----------
def test_add_positive_numbers():
    """Simple test - no fixtures, no mocks"""
    # Arrange
    calc = Calculator()
    
    # Act
    result = calc.add(2, 3)
    
    # Assert
    assert result == 5

def test_add_negative_numbers():
    assert Calculator.add(-1, -2) == -3

# ---------- Testing Exceptions ----------
def test_divide_by_zero_raises_error():
    with pytest.raises(ValueError, match="Cannot divide by zero"):
        Calculator.divide(10, 0)

# ---------- Parametrization (One test, many inputs) ----------
@pytest.mark.parametrize("input_value,expected", [
    (2, True),
    (4, True),
    (1, False),
    (7, False),
    (0, True),  # Zero is even
])
def test_is_even(input_value, expected):
    """Runs 5 times with different inputs"""
    assert Calculator.is_even(input_value) == expected

# ---------- Combining multiple parameters ----------
@pytest.mark.parametrize("a,b,expected", [
    (1, 1, 2),
    (0, 0, 0),
    (-5, 5, 0),
    (100, 200, 300),
])
def test_add_multiple_scenarios(a, b, expected):
    assert Calculator.add(a, b) == expected

# ============================================
# FIXTURES (Reusable setup)
# ============================================

import pytest
from unittest.mock import Mock

@pytest.fixture
def sample_user():
    """Returns a user dict for testing"""
    return {
        "id": 1,
        "name": "Alice",
        "email": "alice@example.com",
        "is_active": False
    }

@pytest.fixture
def mock_user_repo():
    """Returns a Mock repository (no real database)"""
    repo = Mock(spec=UserRepository)
    return repo

@pytest.fixture
def mock_email_service():
    """Returns a Mock email service"""
    return Mock(spec=EmailService)

@pytest.fixture
def user_service(mock_user_repo, mock_email_service):
    """Injects mocks into the service"""
    return UserService(mock_user_repo, mock_email_service)

# ============================================
# TESTS USING FIXTURES
# ============================================

def test_register_new_user(user_service, mock_user_repo, mock_email_service, sample_user):
    """Test successful registration"""
    # Arrange - Configure mock to return our sample user
    mock_user_repo.get_user.return_value = sample_user
    
    # Act
    result = user_service.register_user(1)
    
    # Assert - Check the result
    assert result["id"] == 1
    assert result["is_active"] == True
    
    # Assert - Check that dependencies were called correctly
    mock_user_repo.get_user.assert_called_once_with(1)
    mock_user_repo.save.assert_called_once()
    mock_email_service.send_welcome.assert_called_once_with("alice@example.com")

def test_register_user_not_found(user_service, mock_user_repo):
    """Test error when user doesn't exist"""
    # Arrange - Mock returns None (user not found)
    mock_user_repo.get_user.return_value = None
    
    # Act & Assert
    with pytest.raises(ValueError, match="User not found"):
        user_service.register_user(999)
    
    # Verify save and email were NOT called
    mock_user_repo.save.assert_not_called()
    mock_email_service.send_welcome.assert_not_called()

def test_register_already_active_user(user_service, mock_user_repo, sample_user):
    """Test error when user is already active"""
    # Arrange - User is already active
    sample_user["is_active"] = True
    mock_user_repo.get_user.return_value = sample_user
    
    # Act & Assert
    with pytest.raises(ValueError, match="User already active"):
        user_service.register_user(1)
    
    mock_user_repo.save.assert_not_called()

# ============================================
# ADVANCED: PROPERTY-BASED TESTING
# ============================================
from hypothesis import given, strategies as st

class MathUtils:
    @staticmethod
    def reverse_sort(items: list) -> list:
        """Sorts in reverse order"""
        return sorted(items, reverse=True)
    
    @staticmethod
    def double_all(items: list) -> list:
        return [x * 2 for x in items]

# Property-based test: For ALL lists, reversing a sorted list equals sorting in reverse
@given(st.lists(st.integers()))
def test_reverse_sort_property(items):
    result = MathUtils.reverse_sort(items)
    
    # Property 1: Result is sorted in descending order
    for i in range(len(result) - 1):
        assert result[i] >= result[i + 1]
    
    # Property 2: Result contains same elements as input
    assert sorted(result) == sorted(items)

@given(st.lists(st.integers()))
def test_double_all_property(items):
    result = MathUtils.double_all(items)
    
    # Length should be same
    assert len(result) == len(items)
    
    # Each element should be double the original
    for original, doubled in zip(items, result):
        assert doubled == original * 2

# ============================================
# ADVANCED: MOCKING COMPLEX BEHAVIOR
# ============================================
from unittest.mock import patch, MagicMock

class ExternalAPIClient:
    """Calls external payment API"""
    def charge(self, amount: float, card_token: str) -> dict:
        # Real implementation makes HTTP request
        pass

class PaymentProcessor:
    def __init__(self, api_client: ExternalAPIClient):
        self.api_client = api_client
    
    def process_payment(self, amount: float, card_token: str) -> bool:
        try:
            response = self.api_client.charge(amount, card_token)
            return response.get("success", False)
        except Exception:
            return False

def test_payment_success():
    mock_client = Mock()
    mock_client.charge.return_value = {"success": True, "transaction_id": "abc123"}
    
    processor = PaymentProcessor(mock_client)
    result = processor.process_payment(100.00, "tok_visa")
    
    assert result is True
    mock_client.charge.assert_called_once_with(100.00, "tok_visa")

def test_payment_failure():
    mock_client = Mock()
    mock_client.charge.return_value = {"success": False, "error": "insufficient_funds"}
    
    processor = PaymentProcessor(mock_client)
    result = processor.process_payment(100.00, "tok_visa")
    
    assert result is False

def test_payment_exception():
    mock_client = Mock()
    mock_client.charge.side_effect = ConnectionError("API timeout")
    
    processor = PaymentProcessor(mock_client)
    result = processor.process_payment(100.00, "tok_visa")
    
    assert result is False  # Exception caught, returns False

# ============================================
# FIXTURE SCOPES (Performance optimization)
# ============================================

@pytest.fixture(scope="session")
def database_connection():
    """Created once for ALL tests (fast)"""
    print("\n🔌 Creating database connection (once)")
    conn = {"connection": "postgresql://..."}
    yield conn
    print("\n🔌 Closing database connection (once)")

@pytest.fixture(scope="module")
def test_database(database_connection):
    """Created once per test file"""
    print("\n📁 Creating test database schema")
    yield {"schema": "test_schema"}

@pytest.fixture(scope="function")
def db_transaction(test_database):
    """Created for EACH test (isolated)"""
    print("  🧪 Starting transaction")
    yield
    print("  🧪 Rolling back transaction")

def test_with_transaction(db_transaction):
    print("    Running test...")
    assert True

# ============================================
# MARKERS (Grouping tests)
# ============================================

@pytest.mark.slow
def test_slow_calculation():
    import time
    time.sleep(2)
    assert Calculator.add(1, 2) == 3

@pytest.mark.skip(reason="Feature not implemented yet")
def test_not_implemented():
    pass

@pytest.mark.skipif(Calculator.__version__ < "2.0", reason="Requires v2.0")
def test_new_feature():
    pass

# Run with: pytest -m "not slow" (skip slow tests)
# Run with: pytest -m "slow" (only slow tests)

# ============================================
# COVERAGE REPORTING
# ============================================
"""
Run with:
pytest --cov=app --cov-report=html tests/

This generates an HTML report showing which lines are not tested.
Goal: 80-90% coverage. 100% is often overkill (testing getters/setters).
"""

# ============================================
# TEST ORGANIZATION BEST PRACTICES
# ============================================

"""
Project structure:
project/
├── app/
│   ├── __init__.py
│   ├── calculator.py
│   ├── user_service.py
│   └── ...
├── tests/
│   ├── __init__.py
│   ├── conftest.py          # Shared fixtures
│   ├── test_calculator.py
│   ├── test_user_service.py
│   ├── unit/                # Unit tests (fast)
│   └── integration/         # Integration tests (slower)
├── pytest.ini
└── .coveragerc
"""

# pytest.ini configuration
"""
[pytest]
testpaths = tests
python_files = test_*.py
python_classes = Test*
python_functions = test_*
addopts = 
    --strict-markers
    --tb=short
    --maxfail=1
markers =
    slow: marks tests as slow (deselect with '-m "not slow"')
    integration: requires external services
"""

# conftest.py (Shared fixtures across all test files)
@pytest.fixture(autouse=True)
def reset_globals():
    """Runs before EVERY test automatically"""
    import app.config
    app.config.DEBUG = False
    yield
    # Cleanup after test
```

**Architectural Context**

- **CI/CD Pipeline:** Runs all unit tests on every commit (GitHub Actions, GitLab CI, Jenkins). Failing tests block deployment.
- **Pre-commit Hooks:** Run fast tests before allowing commit (using `pre-commit` framework).
- **Development Workflow:** Write test → Run test → See it fail → Write code → Run test → See it pass → Refactor.

**Critical Notes**

- **⚠️ Junior Mistake:** Writing tests that depend on the order of execution (using global state). Each test should be independent.
- **⚠️ Junior Mistake:** Mocking too much. If you mock `datetime.now()` to return a fixed time, your test passes. But in production, the real `datetime.now()` might behave differently. Mock external dependencies (DB, API), not core language features.
- **⚠️ Junior Mistake:** Not testing edge cases. `divide(1, 0)`, `is_even(0)`, `add(-1, -1)`. Edge cases are where bugs hide.
- **Performance:** Unit tests should run in milliseconds. If your unit tests take minutes, you are testing integration (real database, real API). Use mocks.
- **Security:** Never put real credentials or production data in tests. Use fake data or anonymized snapshots.

---

