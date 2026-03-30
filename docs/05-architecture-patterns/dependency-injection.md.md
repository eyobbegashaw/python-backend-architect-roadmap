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

 