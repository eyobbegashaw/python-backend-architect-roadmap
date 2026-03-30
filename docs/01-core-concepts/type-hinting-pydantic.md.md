**Objective (The 'Why')**
Python is a dynamically typed language. By default, you can say `age = "caterpillar"`. The code will run, hit the database, and then crash with a strange error.
This file solves the problem of **Data Corruption** and **Developer Confusion**.
- **Pydantic:** It is a bouncer at the club. It checks the ID (data) *before* the data enters your system. "You said this field is an `int`, but you sent a `str`. Get out."
- **Type Hints (`: int`):** They are the architectural blueprint. They don't stop the code at runtime, but they let your IDE (VS Code/PyCharm) tell you *before* you run the code: "Hey, you are passing a string to a function that requires an int."

**Core Concept (The 'How')**

- **Basic Version:**
    - **Type Hints:** `def process_user(name: str, age: int) -> bool:` (Documentation only).
    - **Pydantic:** `class User(BaseModel): name: str; age: int`. When you do `User(name=123, age="five")`, Pydantic tries to convert `123` to `"123"` (str) and `"five"` to `???` (Error).
- **Senior-Level Advanced Version:**
    1.  **Strict vs Lax Mode:** By default, Pydantic is *lax* (`"123"` -> `123`). Seniors use `strict=True` on critical financial fields to reject `"123"` because an API should be exact.
    2.  **Validation Decorators:** `@field_validator` or `@model_validator`. Seniors use these for *complex* rules (e.g., `start_date < end_date`).
    3.  **Type Narrowing with `TypeGuard`:** Seniors write functions that tell the type checker "If this function returns True, the variable is now definitely a `str`, not `Optional[str]`."

**Minimalist Implementation**
*Production standard for a REST API input.*

```python
from pydantic import BaseModel, Field, field_validator
from datetime import datetime
from typing import Optional

# 1. Schema definition (The Contract)
class UserSignupRequest(BaseModel):
    # Field adds validation constraints
    email: str = Field(..., pattern=r"^\S+@\S+\.\S+$")
    age: int = Field(ge=18, le=120, description="User must be adult")
    
    # Optional field with default
    referrer_id: Optional[int] = None

    # 2. Custom validator for complex logic
    @field_validator("email")
    @classmethod
    def validate_domain(cls, v: str):
        if "tempmail.com" in v:
            raise ValueError("Temporary email domains not allowed")
        return v.lower()  # Normalize to lowercase

# 3. Using it in a function (with Type Hints)
def create_user(data: UserSignupRequest) -> dict:
    # At this point, `data.age` is GUARANTEED to be int >= 18.
    # No need for `if not isinstance(data.age, int):` checks.
    print(f"Saving adult user: {data.email}")
    return data.model_dump() # Convert back to dict for DB

# --- Runtime demonstration ---
# This will raise pydantic.ValidationError BEFORE hitting the DB
# bad_user = UserSignupRequest(email="not-an-email", age=15) 

# This passes
good_user = UserSignupRequest(email="JOHN@doe.com", age=25)
print(create_user(good_user))
# Output: {'email': 'john@doe.com', 'age': 25, 'referrer_id': None}
```

**Architectural Context**
- **The Router/Controller** receives the raw JSON.
- **The Schema (Pydantic)** immediately validates the JSON.
- **The Service** receives the *validated* Pydantic object.
- **The Repository** receives a `dict` (using `model_dump()`) or the object itself.
- *Crucially:* The Database layer (SQLAlchemy) has its *own* models. The Pydantic schema is the translation layer between "HTTP wire format" and "Database table format."

**Critical Notes**
- **⚠️ Junior Mistake:** Using Pydantic for *everything*. Validating a 1MB JSON file with Pydantic uses a lot of CPU. For large files, use streaming validation (`iter` over chunks).
- **Security:** Never use `model_dump(exclude_unset=True)` to generate SQL queries directly (SQL Injection risk). Use it only for safe data.
- **Performance:** Pydantic v2 is written in Rust. It is incredibly fast. However, complex `@field_validator` functions that call the database will kill performance. Keep validators pure (no I/O).
- **Type Hints lie:** `def foo(x: int) -> str:` will happily `return 123` (an int). Python ignores the return type at runtime. You need `mypy` or `pyright` (static checkers) to enforce this.

---

 