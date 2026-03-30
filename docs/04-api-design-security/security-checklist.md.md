**Objective (The 'Why')**

You are not a security expert. Neither am I. But attackers are experts.

The **OWASP Top 10** is a list of the most critical web application security risks, updated every few years. This file is your checklist to avoid being hacked, sued, or fired.

It solves the problem of **unknown unknowns**—the vulnerabilities you don't know you have until you are in the news.

**Core Concept (The 'How')**

- **Basic Version:** Read the checklist, implement the fixes.
- **Senior-Level Advanced Version:** Automate the checklist.
    - **SAST (Static Analysis):** `bandit` or `semgrep` scans your code for SQL injection, hardcoded secrets.
    - **DAST (Dynamic Analysis):** `OWASP ZAP` crawls your running app, tries to hack it.
    - **Dependency Scanning:** `safety` or `Snyk` checks your `requirements.txt` for known vulnerabilities.
    - **Runtime Protection:** Add rate limiting, SQL injection detection middleware.

**Minimalist Implementation**

```python
# ============================================
# SECURITY CHECKLIST (Implement These!)
# ============================================

"""
OWASP TOP 10 for Backend Python APIs
"""

# ========== 1. INJECTION (SQL, NoSQL, OS) ==========
# BAD: String concatenation (SQL Injection)
@app_rest.get("/users/bad")
def get_user_bad(user_id: str):
    query = f"SELECT * FROM users WHERE id = {user_id}"  # DANGER!
    # Attacker: /users/1 OR 1=1; DROP TABLE users; --

# GOOD: Parameterized queries
@app_rest.get("/users/good")
def get_user_good(user_id: int):
    # SQLAlchemy auto-parameterizes
    user = session.execute(
        text("SELECT * FROM users WHERE id = :id"),
        {"id": user_id}
    )
    return user

# ========== 2. BROKEN AUTHENTICATION ==========
# BAD: Weak password policy
# GOOD: Enforce complexity, rate-limit login attempts
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address)

@app_rest.post("/login")
@limiter.limit("5 per minute")  # Prevent brute force
def login(password: str, request: Request):
    # Use bcrypt (slow hash) not MD5/SHA1
    import bcrypt
    hashed = bcrypt.hashpw(password.encode(), bcrypt.gensalt())
    
    # Verify
    if bcrypt.checkpw(password.encode(), hashed):
        return {"success": True}
    
    # Generic error message (don't say "user not found")
    raise HTTPException(401, "Invalid credentials")

# ========== 3. SENSITIVE DATA EXPOSURE ==========
# BAD: Logging passwords or tokens
# logging.info(f"User {user} logged in with password {password}")  # NO!

# GOOD: Redact sensitive data
import re
def sanitize_log(message: str) -> str:
    # Remove passwords, tokens, credit cards
    message = re.sub(r'password=[^&]*', 'password=REDACTED', message)
    message = re.sub(r'Authorization: Bearer [a-zA-Z0-9\-_]+', 'Bearer REDACTED', message)
    return message

# ========== 4. XML EXTERNAL ENTITIES (XXE) ==========
# If you parse XML, disable external entities
from defusedxml import ElementTree as ET
tree = ET.parse("bad.xml")  # defusedxml blocks XXE attacks

# ========== 5. BROKEN ACCESS CONTROL ==========
# BAD: User can see any order by changing ID
@app_rest.get("/orders/{order_id}")
def get_order_bad(order_id: int, current_user: dict = Depends(get_current_user)):
    # No check! User 1 can see User 2's orders
    return db.query(f"SELECT * FROM orders WHERE id = {order_id}")

# GOOD: Check ownership
@app_rest.get("/orders/{order_id}")
def get_order_good(order_id: int, current_user: dict = Depends(get_current_user)):
    order = db.query("SELECT * FROM orders WHERE id = :id AND user_id = :user_id",
                     {"id": order_id, "user_id": current_user["id"]})
    if not order:
        raise HTTPException(404, "Order not found")
    return order

# ========== 6. SECURITY MISCONFIGURATION ==========
# BAD: Debug mode in production
# app = FastAPI(debug=True)  # Exposes stack traces!

# GOOD: Environment-specific config
import os
DEBUG = os.getenv("DEBUG", "false").lower() == "true"
app = FastAPI(debug=DEBUG)

# Add security headers middleware
from fastapi.middleware.trustedhost import TrustedHostMiddleware
from fastapi.middleware.httpsredirect import HTTPSRedirectMiddleware

app.add_middleware(TrustedHostMiddleware, allowed_hosts=["example.com", "*.example.com"])
app.add_middleware(HTTPSRedirectMiddleware)  # Force HTTPS

@app.middleware("http")
async def add_security_headers(request: Request, call_next):
    response = await call_next(request)
    response.headers["X-Frame-Options"] = "DENY"
    response.headers["X-Content-Type-Options"] = "nosniff"
    response.headers["X-XSS-Protection"] = "1; mode=block"
    response.headers["Strict-Transport-Security"] = "max-age=31536000; includeSubDomains"
    return response

# ========== 7. CROSS-SITE SCRIPTING (XSS) ==========
# BAD: Returning unescaped user input
@app_rest.post("/comment")
def post_comment_bad(comment: str):
    return {"html": f"<div>{comment}</div>"}  # Attacker: <script>stealCookies()</script>

# GOOD: Escape output (or use auto-escaping template)
from html import escape
@app_rest.post("/comment")
def post_comment_good(comment: str):
    return {"html": f"<div>{escape(comment)}</div>"}

# ========== 8. INSECURE DESERIALIZATION ==========
# BAD: Pickle (executes arbitrary code)
import pickle
data = pickle.loads(user_input)  # NEVER DO THIS!

# GOOD: JSON with schema validation
from pydantic import BaseModel
class SafeData(BaseModel):
    name: str
    age: int

safe_data = SafeData.parse_raw(user_input)  # Validates structure

# ========== 9. USING COMPONENTS WITH KNOWN VULNERABILITIES ==========
# Run this in CI/CD:
"""
pip install safety
safety check -r requirements.txt
"""

# Example output:
# 45678: django < 3.2.15 - SQL injection vulnerability
# => Upgrade Django!

# ========== 10. INSUFFICIENT LOGGING & MONITORING ==========
# BAD: No logs, can't detect attacks
# GOOD: Centralized logging with alerts
import structlog

logger = structlog.get_logger()

@app.middleware("http")
async def log_all_requests(request: Request, call_next):
    start = time.time()
    response = await call_next(request)
    duration = time.time() - start
    
    # Log EVERY request (GDPR: don't log passwords)
    logger.info(
        "request",
        method=request.method,
        path=request.url.path,
        status=response.status_code,
        duration=duration,
        client_ip=request.client.host,
        user_agent=request.headers.get("user-agent"),
    )
    
    # Alert on suspicious patterns
    if response.status_code == 401 and "login" not in str(request.url):
        logger.warning("suspicious_auth_failure", path=request.url.path)
        # Send to Slack/PagerDuty
    
    return response

# ========== ADDITIONAL: RATE LIMITING ==========
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address)
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)

@app_rest.get("/api/search")
@limiter.limit("100/minute")  # Per IP
def search(query: str, request: Request):
    return {"results": []}

# ========== ADDITIONAL: CORS (Cross-Origin Resource Sharing) ==========
from fastapi.middleware.cors import CORSMiddleware

# BAD: Allows everyone
# app.add_middleware(CORSMiddleware, allow_origins=["*"])  # NO!

# GOOD: Specific origins
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://myapp.com", "https://admin.myapp.com"],
    allow_credentials=True,
    allow_methods=["GET", "POST"],  # Only needed methods
    allow_headers=["Authorization", "Content-Type"],
)

# ========== SENIOR: AUTOMATED SECURITY SCANNING ==========
def security_scan_ci_cd():
    """
    Run these in your CI/CD pipeline (GitHub Actions, GitLab CI)
    """
    checks = """
    # 1. Secret scanning
    trufflehog --files .env --json
    
    # 2. Dependency vulnerabilities
    safety check -r requirements.txt --json
    
    # 3. Static analysis (Python)
    bandit -r app/ -f json -o bandit_report.json
    
    # 4. SAST (Semgrep)
    semgrep --config auto --json
    
    # 5. Docker scan
    docker scan myapp:latest
    
    # 6. Outdated packages
    pip-audit --requirement requirements.txt
    """
    print(checks)

# ========== PRODUCTION DEPLOYMENT CHECKLIST ==========
def production_go_live_checklist():
    """
    Before going to production, verify these:
    """
    items = [
        "✅ HTTPS enabled (Let's Encrypt or commercial cert)",
        "✅ Database passwords not in code (env vars)",
        "✅ Debug mode OFF (DEBUG=False)",
        "✅ Logging configured (no passwords in logs)",
        "✅ Rate limiting enabled on login, signup, password reset",
        "✅ SQL injection impossible (parameterized queries only)",
        "✅ XSS protection (output escaping)",
        "✅ CSRF protection (if using cookies for auth)",
        "✅ JWT secret key strong (>32 chars, random)",
        "✅ API keys rotated quarterly",
        "✅ Backups encrypted and tested",
        "✅ GDPR compliance (right to delete user data)",
        "✅ Security.txt file (contact for researchers)",
    ]
    for item in items:
        print(item)
```

**Architectural Context**

- **CI/CD Pipeline** runs security scans before deployment.
- **API Gateway** enforces rate limiting, CORS, and HTTPS.
- **Middleware Layer** adds security headers, logs requests, sanitizes data.
- **Database Layer** uses parameterized queries (SQLAlchemy does this by default).
- **Monitoring (Prometheus/Grafana)** tracks failed logins, rate limit hits, suspicious patterns.

**Critical Notes**

- **⚠️ Junior Mistake:** Thinking "I'm a small app, nobody will attack me." Automated bots scan the entire internet constantly. You will be attacked within hours of deploying.
- **⚠️ Junior Mistake:** Hardcoding secrets. Use environment variables or secret managers (AWS Secrets Manager, HashiCorp Vault, Doppler).
- **⚠️ Junior Mistake:** Not updating dependencies. `pip list --outdated` monthly. Vulnerabilities are discovered daily.
- **Security:** Defense in depth. Don't rely on one layer (e.g., JWT). Add rate limiting, input validation, output escaping, HTTPS, and monitoring.
- **Compliance:** Depending on your users (EU, California, healthcare), you may need GDPR, CCPA, HIPAA compliance. Security is necessary but not sufficient.

---
