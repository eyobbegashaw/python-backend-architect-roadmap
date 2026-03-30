**Objective (The 'Why')**

Your business logic (Use Cases) should not care *how* data is stored. It should only care *that* data can be fetched and saved.

The **Repository Pattern** is a middleman that:
- Looks like an in-memory collection to the business logic
- Actually talks to the database, cache, or external API behind the scenes

This solves the problem of **database coupling**. Without the pattern, SQLAlchemy queries leak into your Use Cases. When you switch from Postgres to MongoDB, you rewrite everything. With the pattern, you only rewrite the Repository implementation.

**Core Concept (The 'How')**

- **Basic Version:** A class with methods like `get(id)`, `save(entity)`, `delete(id)`. The Use Case calls these methods.
- **Senior-Level Advanced Version:**
    1. **Specification Pattern:** Complex queries as objects. `users = repo.find(UserSpecification.with_minimum_age(18).and_email_verified())`
    2. **Caching Strategy:** Repository checks Redis before hitting the database. `get(id)` → check cache → miss → database → store in cache.
    3. **Unit of Work:** Repository works with a Unit of Work to track changes and commit multiple repositories together (transaction boundary).
    4. **Read Models vs Write Models:** CQRS-lite. Repository for writes (full entities), separate Query objects for complex reads (optimized DTOs).

**Minimalist Implementation**

```python
# ============================================
# REPOSITORY PATTERN - FULL IMPLEMENTATION
# ============================================

# ========== DOMAIN ENTITIES ==========
from dataclasses import dataclass, field
from typing import Optional, List, Dict, Any
from abc import ABC, abstractmethod
from enum import Enum

class OrderStatus(Enum):
    PENDING = "pending"
    PAID = "paid"
    SHIPPED = "shipped"
    CANCELLED = "cancelled"

@dataclass
class Order:
    id: Optional[int]
    user_id: int
    items: List[Dict[str, Any]] = field(default_factory=list)
    total_amount: float = 0.0
    status: OrderStatus = OrderStatus.PENDING
    created_at: Optional[datetime] = None
    
    def calculate_total(self):
        """Business logic inside entity"""
        self.total_amount = sum(item["price"] * item["quantity"] for item in self.items)
    
    def pay(self):
        if self.status != OrderStatus.PENDING:
            raise ValueError(f"Cannot pay order with status {self.status}")
        self.status = OrderStatus.PAID
    
    def ship(self):
        if self.status != OrderStatus.PAID:
            raise ValueError(f"Cannot ship unpaid order")
        self.status = OrderStatus.SHIPPED

# ========== REPOSITORY INTERFACE (Domain defines) ==========
class OrderRepository(ABC):
    """The contract - what the application layer expects"""
    
    @abstractmethod
    async def get_by_id(self, order_id: int) -> Optional[Order]:
        pass
    
    @abstractmethod
    async def get_by_user(self, user_id: int) -> List[Order]:
        pass
    
    @abstractmethod
    async def save(self, order: Order) -> Order:
        pass
    
    @abstractmethod
    async def delete(self, order_id: int) -> bool:
        pass
    
    @abstractmethod
    async def get_pending_orders(self, limit: int = 100) -> List[Order]:
        pass

# ========== SPECIFICATION PATTERN (Advanced Queries) ==========
class OrderSpecification(ABC):
    """Encapsulate query logic in reusable objects"""
    
    @abstractmethod
    async def to_sqlalchemy_query(self, model):
        pass

class OrdersByUserSpecification(OrderSpecification):
    def __init__(self, user_id: int):
        self.user_id = user_id
    
    async def to_sqlalchemy_query(self, model):
        return model.user_id == self.user_id

class OrdersInDateRangeSpecification(OrderSpecification):
    def __init__(self, start_date: datetime, end_date: datetime):
        self.start_date = start_date
        self.end_date = end_date
    
    async def to_sqlalchemy_query(self, model):
        return model.created_at.between(self.start_date, self.end_date)

class AndSpecification(OrderSpecification):
    def __init__(self, left: OrderSpecification, right: OrderSpecification):
        self.left = left
        self.right = right
    
    async def to_sqlalchemy_query(self, model):
        left_query = await self.left.to_sqlalchemy_query(model)
        right_query = await self.right.to_sqlalchemy_query(model)
        return left_query & right_query

# ========== CONCRETE REPOSITORY (PostgreSQL) ==========
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import select, delete

class PostgresOrderRepository(OrderRepository):
    """Implementation for PostgreSQL"""
    
    def __init__(self, session: AsyncSession):
        self.session = session
        self.model = OrderModel  # SQLAlchemy ORM model
    
    async def get_by_id(self, order_id: int) -> Optional[Order]:
        result = await self.session.execute(
            select(self.model).where(self.model.id == order_id)
        )
        db_order = result.scalar_one_or_none()
        
        if not db_order:
            return None
        
        # Map database row to domain entity
        return Order(
            id=db_order.id,
            user_id=db_order.user_id,
            items=db_order.items,  # JSON field
            total_amount=db_order.total_amount,
            status=OrderStatus(db_order.status),
            created_at=db_order.created_at
        )
    
    async def save(self, order: Order) -> Order:
        """Insert or update"""
        # Map domain entity to database model
        db_order = OrderModel(
            id=order.id,
            user_id=order.user_id,
            items=order.items,
            total_amount=order.total_amount,
            status=order.status.value,
            created_at=order.created_at or datetime.utcnow()
        )
        
        if order.id:
            # Update
            await self.session.merge(db_order)
        else:
            # Insert
            self.session.add(db_order)
            await self.session.flush()
            order.id = db_order.id  # Update entity with generated ID
        
        return order
    
    async def delete(self, order_id: int) -> bool:
        result = await self.session.execute(
            delete(self.model).where(self.model.id == order_id)
        )
        return result.rowcount > 0
    
    async def get_by_user(self, user_id: int) -> List[Order]:
        result = await self.session.execute(
            select(self.model).where(self.model.user_id == user_id)
        )
        return [self._to_entity(db) for db in result.scalars().all()]
    
    async def get_pending_orders(self, limit: int = 100) -> List[Order]:
        result = await self.session.execute(
            select(self.model)
            .where(self.model.status == OrderStatus.PENDING.value)
            .limit(limit)
        )
        return [self._to_entity(db) for db in result.scalars().all()]
    
    def _to_entity(self, db_order) -> Order:
        return Order(
            id=db_order.id,
            user_id=db_order.user_id,
            items=db_order.items,
            total_amount=db_order.total_amount,
            status=OrderStatus(db_order.status),
            created_at=db_order.created_at
        )

# ========== CACHING REPOSITORY DECORATOR (Senior Pattern) ==========
import json
from typing import Optional
import aioredis

class CachedOrderRepository(OrderRepository):
    """
    Decorator pattern: Adds caching without changing interface
    """
    def __init__(
        self, 
        wrapped: OrderRepository, 
        redis_client: aioredis.Redis,
        ttl_seconds: int = 300
    ):
        self.wrapped = wrapped
        self.redis = redis_client
        self.ttl = ttl_seconds
    
    async def get_by_id(self, order_id: int) -> Optional[Order]:
        # Check cache first
        cache_key = f"order:{order_id}"
        cached = await self.redis.get(cache_key)
        
        if cached:
            # Cache hit - deserialize and return
            data = json.loads(cached)
            return Order(**data)
        
        # Cache miss - go to database
        order = await self.wrapped.get_by_id(order_id)
        
        if order:
            # Store in cache
            await self.redis.setex(
                cache_key, 
                self.ttl, 
                json.dumps(order.__dict__, default=str)
            )
        
        return order
    
    async def save(self, order: Order) -> Order:
        # Save to database
        saved = await self.wrapped.save(order)
        
        # Invalidate cache
        await self.redis.delete(f"order:{saved.id}")
        
        return saved
    
    # Delegate other methods to wrapped repository
    async def get_by_user(self, user_id: int) -> List[Order]:
        return await self.wrapped.get_by_user(user_id)
    
    async def delete(self, order_id: int) -> bool:
        result = await self.wrapped.delete(order_id)
        await self.redis.delete(f"order:{order_id}")
        return result
    
    async def get_pending_orders(self, limit: int = 100) -> List[Order]:
        return await self.wrapped.get_pending_orders(limit)

# ========== UNIT OF WORK (Transaction Boundary) ==========
class UnitOfWork(ABC):
    """
    Groups multiple repository operations into a single transaction
    Either ALL succeed, or NONE are applied
    """
    
    @abstractmethod
    async def __aenter__(self):
        pass
    
    @abstractmethod
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        pass
    
    @abstractmethod
    async def commit(self):
        pass
    
    @abstractmethod
    async def rollback(self):
        pass

class SQLAlchemyUnitOfWork(UnitOfWork):
    def __init__(self, session_factory):
        self.session_factory = session_factory
        self.session: Optional[AsyncSession] = None
    
    async def __aenter__(self):
        self.session = self.session_factory()
        self.orders = PostgresOrderRepository(self.session)
        self.users = PostgresUserRepository(self.session)
        return self
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        if exc_type:
            await self.rollback()
        else:
            await self.commit()
        await self.session.close()
    
    async def commit(self):
        await self.session.commit()
    
    async def rollback(self):
        await self.session.rollback()

# ========== APPLICATION LAYER USING REPOSITORY ==========
class ProcessOrderPaymentUseCase:
    """
    Use case doesn't know about Postgres, Redis, or SQLAlchemy
    It only knows the OrderRepository interface
    """
    
    def __init__(self, order_repo: OrderRepository, payment_gateway):
        self.order_repo = order_repo
        self.payment_gateway = payment_gateway
    
    async def execute(self, order_id: int, payment_details: dict) -> Order:
        # Load order (could be from cache or DB - repository hides this)
        order = await self.order_repo.get_by_id(order_id)
        
        if not order:
            raise ValueError("Order not found")
        
        if order.status != OrderStatus.PENDING:
            raise ValueError(f"Order already {order.status}")
        
        # Process payment (external service)
        payment_result = await self.payment_gateway.charge(
            amount=order.total_amount,
            details=payment_details
        )
        
        if payment_result.success:
            # Business logic on entity
            order.pay()
            
            # Persist (repository hides storage mechanism)
            await self.order_repo.save(order)
            
            # Send email (another repository/interface)
            # await self.notification_repo.send_order_confirmation(order)
            
            return order
        else:
            raise ValueError(f"Payment failed: {payment_result.error}")

# ========== USAGE IN FASTAPI ==========
from fastapi import FastAPI, Depends

app = FastAPI()

async def get_order_repo(db_session=Depends(get_db)) -> OrderRepository:
    # Production: with caching
    base_repo = PostgresOrderRepository(db_session)
    cached_repo = CachedOrderRepository(base_repo, redis_client)
    return cached_repo

async def get_payment_use_case(
    order_repo: OrderRepository = Depends(get_order_repo)
) -> ProcessOrderPaymentUseCase:
    return ProcessOrderPaymentUseCase(order_repo, stripe_gateway)

@app.post("/orders/{order_id}/pay")
async def pay_order(
    order_id: int,
    payment_details: dict,
    use_case: ProcessOrderPaymentUseCase = Depends(get_payment_use_case)
):
    try:
        order = await use_case.execute(order_id, payment_details)
        return {"status": "success", "order_id": order.id, "status": order.status.value}
    except ValueError as e:
        raise HTTPException(400, str(e))

# ========== TESTING WITH IN-MEMORY REPOSITORY ==========
class InMemoryOrderRepository(OrderRepository):
    """For unit tests - no database needed"""
    
    def __init__(self):
        self._storage: Dict[int, Order] = {}
        self._next_id = 1
    
    async def get_by_id(self, order_id: int) -> Optional[Order]:
        return self._storage.get(order_id)
    
    async def save(self, order: Order) -> Order:
        if not order.id:
            order.id = self._next_id
            self._next_id += 1
        self._storage[order.id] = order
        return order
    
    async def delete(self, order_id: int) -> bool:
        if order_id in self._storage:
            del self._storage[order_id]
            return True
        return False
    
    async def get_by_user(self, user_id: int) -> List[Order]:
        return [o for o in self._storage.values() if o.user_id == user_id]
    
    async def get_pending_orders(self, limit: int = 100) -> List[Order]:
        pending = [o for o in self._storage.values() if o.status == OrderStatus.PENDING]
        return pending[:limit]

# Test uses InMemoryRepository - runs in milliseconds
async def test_payment_use_case():
    repo = InMemoryOrderRepository()
    order = Order(id=None, user_id=1, items=[{"price": 100, "quantity": 1}])
    order.calculate_total()
    await repo.save(order)
    
    mock_payment = Mock()
    mock_payment.charge.return_value = Mock(success=True)
    
    use_case = ProcessOrderPaymentUseCase(repo, mock_payment)
    result = await use_case.execute(order.id, {})
    
    assert result.status == OrderStatus.PAID
```

**Architectural Context**

- **Domain Layer** defines the `OrderRepository` interface (abstract).
- **Application Layer** uses the interface (doesn't know about Postgres).
- **Infrastructure Layer** implements the interface (`PostgresOrderRepository`, `CachedOrderRepository`).
- **Dependency Injection** wires the concrete implementation at runtime.
- **Testing Layer** uses `InMemoryOrderRepository` for fast unit tests.

**Critical Notes**

- **⚠️ Junior Mistake:** Putting query logic (e.g., `WHERE status = 'pending'`) inside Use Cases instead of Repository methods. Each query should be a named method on the repository.
- **⚠️ Junior Mistake:** Returning database objects (SQLAlchemy models) from repositories. Always map to Domain entities. This keeps the domain layer clean.
- **⚠️ Junior Mistake:** Using the same repository for reads and writes in high-performance systems. Consider CQRS: separate `OrderReadRepository` (optimized for queries, returns DTOs) and `OrderWriteRepository` (full entities).
- **Performance:** The repository pattern adds indirection (one extra function call). Worth it for testability and flexibility. For ultra-high performance (100k+ req/sec), you might bypass it in specific hot paths.
- **Security:** The repository pattern helps prevent SQL injection because queries are inside the repository, not scattered across Use Cases. Centralized query logic = easier to audit.

---

### File 3: `dependency-injection.md`

**Objective (The 'Why')**

Look at this code:

```python
class OrderService:
    def __init__(self):
        self.db = PostgresDatabase()  # Hardcoded dependency
        self.email = SendGridEmail()  # Hardcoded dependency
        self.logger = FileLogger()    # Hardcoded dependency
```

This is **tight coupling**. To test `OrderService`, you need a real Postgres database, a real SendGrid account, and real filesystem access. To change from SendGrid to Amazon SES, you edit the class (violating Open/Closed Principle).

**Dependency Injection (DI)** is the practice of *giving* an object its dependencies rather than having it create them:

```python
class OrderService:
    def __init__(self, db, email, logger):  # Dependencies injected
        self.db = db
        self.email = email
        self.logger = logger
```

Now you can inject a `MockDatabase` for testing, swap email providers without changing `OrderService`, and keep the class pure.

This solves the problem of **untestable, inflexible code**.

**Core Concept (The 'How')**

- **Basic Version:** Manual DI. You create dependencies and pass them to constructors.
- **Senior-Level Advanced Version:**
    1. **DI Container:** A registry that knows how to build dependencies. You ask the container for a `UserService`, and it automatically injects `UserRepository`, `EmailService`, `Logger`.
    2. **Lifecycle Management:** Singleton (one instance for the app), Transient (new instance every time), Scoped (one per HTTP request).
    3. **Factory Pattern:** For dependencies that need runtime parameters (e.g., `database session` needs the current request's transaction).
    4. **Circular Dependency Detection:** Container detects when `A` needs `B` and `B` needs `A` (deadlock).

**Minimalist Implementation**

```python
# ============================================
# DEPENDENCY INJECTION - FROM MANUAL TO CONTAINER
# ============================================

# ========== LEVEL 1: MANUAL DI (No framework) ==========
class EmailService:
    def send(self, to: str, subject: str, body: str):
        print(f"Sending email to {to}")

class Logger:
    def log(self, message: str):
        print(f"[LOG] {message}")

class UserRepository:
    def __init__(self, db_session):
        self.session = db_session
    
    def find_by_email(self, email: str):
        return {"id": 1, "email": email}

class UserService:
    # Dependencies are passed in (not created inside)
    def __init__(self, repo: UserRepository, email: EmailService, logger: Logger):
        self.repo = repo
        self.email = email
        self.logger = logger
    
    def register(self, email: str):
        self.logger.log(f"Registering {email}")
        user = self.repo.find_by_email(email)
        if user:
            raise ValueError("User exists")
        self.email.send(email, "Welcome", "Thanks for joining")

# Manual wiring (the "composition root")
def manual_di_example():
    # Create dependencies
    db_session = {"connection": "postgresql://..."}
    repo = UserRepository(db_session)
    email = EmailService()
    logger = Logger()
    
    # Inject dependencies
    service = UserService(repo, email, logger)
    
    # Use
    service.register("alice@example.com")

# ========== LEVEL 2: FASTAPI's Built-in DI ==========
from fastapi import FastAPI, Depends

app = FastAPI()

# Dependencies can be functions
def get_db_session():
    # Create session (maybe from pool)
    session = {"connection": "postgresql://..."}
    try:
        yield session  # Yield to the endpoint
    finally:
        # Cleanup
        print("Closing session")

def get_user_repo(session=Depends(get_db_session)):
    return UserRepository(session)

def get_email_service():
    return EmailService()

def get_logger():
    return Logger()

def get_user_service(
    repo: UserRepository = Depends(get_user_repo),
    email: EmailService = Depends(get_email_service),
    logger: Logger = Depends(get_logger),
) -> UserService:
    return UserService(repo, email, logger)

@app.post("/register")
def register_endpoint(
    email: str,
    user_service: UserService = Depends(get_user_service)  # DI happens here
):
    user_service.register(email)
    return {"status": "ok"}

# ========== LEVEL 3: DI CONTAINER (Advanced) ==========
"""
Production-grade DI container (similar to Spring for Java)
Using `dependency_injector` library
"""

# pip install dependency-injector

from dependency_injector import containers, providers
from dependency_injector.wiring import inject, Provide

# ========== Define container ==========
class Container(containers.DeclarativeContainer):
    """
    Single source of truth for how to build dependencies
    """
    
    # Configuration (from environment)
    config = providers.Configuration(yaml_files=["config.yml"])
    
    # Database
    db_session = providers.Singleton(
        create_db_session,
        db_url=config.db.url,
        pool_size=config.db.pool_size
    )
    
    # Repositories
    user_repository = providers.Factory(
        UserRepository,
        db_session=db_session
    )
    
    order_repository = providers.Factory(
        OrderRepository,
        db_session=db_session
    )
    
    # Services
    email_service = providers.Singleton(EmailService)
    logger = providers.Singleton(Logger)
    
    # Use case (transient - new instance each time)
    register_user_use_case = providers.Factory(
        RegisterUserUseCase,
        user_repo=user_repository,
        email_service=email_service,
        logger=logger
    )
    
    # External API clients
    stripe_client = providers.Singleton(
        StripeClient,
        api_key=config.stripe.api_key
    )

# ========== Create container once at startup ==========
container = Container()
container.config.db.url.from_env("DATABASE_URL")
container.config.stripe.api_key.from_env("STRIPE_KEY")
container.wire(modules=[__name__])  # Enable @inject decorator

# ========== Use @inject decorator ==========
class RegisterUserController:
    """No manual construction needed"""
    
    @inject
    async def register(
        self,
        email: str,
        use_case: RegisterUserUseCase = Provide[Container.register_user_use_case]
    ):
        """DI container provides the use_case automatically"""
        return await use_case.execute(email)

# ========== LEVEL 4: Scoped Dependencies (Request scope) ==========
class RequestScopedContainer(containers.DeclarativeContainer):
    """
    Different lifecycle management
    """
    
    # Singleton: One instance for the entire app lifetime
    config = providers.Configuration()
    
    # Scoped: One instance per HTTP request
    db_session = providers.Scoped(
        create_db_session,
        scope="request"
    )
    
    # Transient: New instance every time
    user_repository = providers.Factory(
        UserRepository,
        db_session=db_session
    )
    
    # Singleton for expensive resources
    redis_client = providers.Singleton(create_redis_client)

# ========== LEVEL 5: Factory Pattern with Runtime Parameters ==========
class PaymentService:
    def __init__(self, gateway, amount, currency):
        self.gateway = gateway
        self.amount = amount
        self.currency = currency

class ContainerWithFactory(containers.DeclarativeContainer):
    payment_gateway = providers.Singleton(StripeGateway)
    
    # Factory that accepts runtime parameters
    payment_service = providers.Factory(
        PaymentService,
        gateway=payment_gateway,
        amount=lambda: 100,  # Static default
        # currency is provided at call time
    )

# Usage with runtime parameters
container = ContainerWithFactory()

# Pass currency at creation time
payment = container.payment_service(currency="USD")
# payment.gateway = StripeGateway, amount=100, currency=USD

# ========== LEVEL 6: Circular Dependency Detection ==========
"""
The container detects circular dependencies at startup:
- ServiceA needs ServiceB
- ServiceB needs ServiceA

Dependency Injector raises an error instead of infinite recursion.
"""

# ========== PRODUCTION SETUP (Full Example) ==========
# containers.py
class ApplicationContainer(containers.DeclarativeContainer):
    """Complete application DI configuration"""
    
    # Configuration
    config = providers.Configuration()
    
    # Infrastructure
    db_engine = providers.Singleton(
        create_async_engine,
        url=config.db.url,
        pool_size=config.db.pool_size,
        echo=config.db.echo
    )
    
    db_session_factory = providers.Factory(
        async_sessionmaker,
        bind=db_engine
    )
    
    # Scoped session per request
    db_session = providers.Scoped(
        get_session,
        session_factory=db_session_factory,
        scope="request"
    )
    
    redis_client = providers.Singleton(
        create_redis_client,
        url=config.redis.url
    )
    
    # Repositories
    user_repo = providers.Factory(
        PostgresUserRepository,
        session=db_session
    )
    
    order_repo = providers.Factory(
        CachedOrderRepository,
        wrapped=providers.Factory(PostgresOrderRepository, session=db_session),
        redis_client=redis_client,
        ttl_seconds=300
    )
    
    # Services (Business logic)
    auth_service = providers.Factory(
        AuthService,
        user_repo=user_repo,
        jwt_secret=config.jwt.secret
    )
    
    # Use Cases
    register_user = providers.Factory(
        RegisterUserUseCase,
        user_repo=user_repo,
        email_service=providers.Singleton(SendGridService, api_key=config.sendgrid.key),
        logger=providers.Singleton(StructuredLogger)
    )
    
    create_order = providers.Factory(
        CreateOrderUseCase,
        order_repo=order_repo,
        payment_gateway=providers.Singleton(StripeGateway, api_key=config.stripe.key)
    )

# ========== MAIN APP INITIALIZATION ==========
# main.py
from fastapi import FastAPI, Depends
from dependency_injector.wiring import inject, Provide

app = FastAPI()

# Initialize container
container = ApplicationContainer()
container.config.db.url.from_env("DATABASE_URL")
container.config.redis.url.from_env("REDIS_URL")
container.wire(modules=[__name__])

# Middleware to handle request scoping
@app.middleware("http")
async def container_middleware(request: Request, call_next):
    # Start scoped lifecycle (for db_session)
    async with container.db_session.scope() as scope:
        request.state.scope = scope
        response = await call_next(request)
        return response

# Endpoints with automatic DI
@app.post("/users/register")
@inject
async def register_user(
    email: str,
    name: str,
    use_case: RegisterUserUseCase = Provide[Container.register_user]
):
    return await use_case.execute(email, name)

@app.post("/orders")
@inject
async def create_order(
    user_id: int,
    items: list,
    use_case: CreateOrderUseCase = Provide[Container.create_order],
    current_user: dict = Depends(get_current_user)  # Mix FastAPI Depends with DI
):
    return await use_case.execute(user_id, items)

# ========== TESTING WITH DI ==========
# tests/test_container.py
def test_user_registration():
    # Override container for testing
    container = ApplicationContainer()
    
    # Replace real email service with mock
    container.email_service.override(providers.Factory(MockEmailService))
    
    # Replace real database with test database
    container.db_engine.override(providers.Singleton(create_test_engine))
    
    # Now all dependencies use mocks
    use_case = container.register_user()
    result = use_case.execute("test@example.com", "Test")
    
    assert result.id is not None
```

**Architectural Context**

- **Composition Root:** The place where dependencies are wired (usually `main.py` or `containers.py`). Only one place in the app knows how to build everything.
- **FastAPI's `Depends`:** Simple DI for request-scoped dependencies (database sessions, current user). Good for 80% of cases.
- **DI Container (dependency-injector library):** For complex apps with many services, different lifecycles (singleton, scoped, transient), and configuration management.
- **Testing:** Override container providers to inject mocks. No need for `patch` decorators everywhere.

**Critical Notes**

- **⚠️ Junior Mistake:** Using `Depends` but still hardcoding dependencies inside the function. `Depends` is for *framework-level* DI. For business logic, inject via `__init__`.
- **⚠️ Junior Mistake:** Creating the DI container at the module level (global variable). This makes testing hard. Create it in `main()` and pass it around.
- **⚠️ Junior Mistake:** Injecting too many dependencies (10+). This is a sign your class is doing too much (violates Single Responsibility Principle). Split it.
- **Performance:** DI container adds a tiny overhead (dictionary lookups) at startup and dependency resolution. Runtime performance is identical to manual DI once objects are created.
- **Debugging:** DI containers can make stack traces harder to follow (magic). Use explicit `@inject` decorators and avoid "auto-magic" injection based on type hints only.
- **Security:** Never inject secrets directly into classes. Use the config provider, which reads from environment variables or secret managers.

---

 