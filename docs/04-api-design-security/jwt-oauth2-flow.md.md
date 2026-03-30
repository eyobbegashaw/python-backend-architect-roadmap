**Objective (The 'Why')**

Your API needs to know: "Who is making this request? Are they allowed to do this?"

**JWT (JSON Web Token):** A stamped, signed card that says "I am Alice." The server signs it with a secret key. If Alice tries to change "Alice" to "Admin", the signature breaks. Stateless—the server doesn't need to remember Alice.

**OAuth2:** A protocol for "Login with Google/Facebook/GitHub." You don't want to store user passwords. OAuth2 delegates authentication to a trusted provider.

This file solves the problem of **secure, scalable authentication** without storing passwords or maintaining server-side sessions.

**Core Concept (The 'How')**

- **Basic Version:**
    - **JWT:** User logs in with password → Server verifies → Server returns a JWT (header.payload.signature) → Client sends JWT in `Authorization: Bearer <token>` header on every request → Server verifies signature → Server trusts the payload.
    - **OAuth2:** User clicks "Login with Google" → Your app redirects to Google → User approves → Google redirects back with an `authorization_code` → Your app exchanges code for an `access_token` → Your app uses token to fetch user info from Google.

- **Senior-Level Advanced Version:**
    1. **JWT Expiration & Refresh:** JWTs are short-lived (15 minutes). If stolen, damage is limited. A **refresh token** (long-lived, stored in database) allows obtaining new JWTs without re-login.
    2. **JWT vs Session:** JWT is stateless (good for microservices, no database lookup per request). Sessions are stateful (good for immediate revocation). Seniors use JWT + a small blacklist (Redis) for banned users.
    3. **OAuth2 Flows:** Different flows for different apps:
        - **Authorization Code Flow** (web apps, most secure)
        - **Implicit Flow** (deprecated, SPA apps)
        - **Client Credentials** (machine-to-machine, no user)
        - **Device Code** (TVs, smart displays)
    4. **PKCE (Proof Key for Code Exchange):** For mobile/SPA apps, prevents authorization code interception. Pronounced "pixie."

**Minimalist Implementation**

```python
# ============================================
# JWT IMPLEMENTATION (PyJWT)
# ============================================
import jwt
from datetime import datetime, timedelta, timezone
from typing import Dict, Optional
from fastapi import HTTPException, Depends, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials

# Configuration
SECRET_KEY = "your-strong-secret-min-32-chars-long"  # From env var!
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 15
REFRESH_TOKEN_EXPIRE_DAYS = 7

class JWTManager:
    @staticmethod
    def create_access_token(data: Dict, expires_delta: Optional[timedelta] = None) -> str:
        """Create short-lived JWT"""
        to_encode = data.copy()
        
        if expires_delta:
            expire = datetime.now(timezone.utc) + expires_delta
        else:
            expire = datetime.now(timezone.utc) + timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
        
        to_encode.update({"exp": expire, "type": "access"})
        encoded_jwt = jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)
        return encoded_jwt
    
    @staticmethod
    def create_refresh_token(data: Dict) -> str:
        """Create long-lived refresh token (stored in DB)"""
        to_encode = data.copy()
        expire = datetime.now(timezone.utc) + timedelta(days=REFRESH_TOKEN_EXPIRE_DAYS)
        to_encode.update({"exp": expire, "type": "refresh"})
        return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)
    
    @staticmethod
    def verify_token(token: str, token_type: str = "access") -> Dict:
        """Verify and decode JWT"""
        try:
            payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
            
            # Verify token type matches
            if payload.get("type") != token_type:
                raise HTTPException(
                    status_code=status.HTTP_401_UNAUTHORIZED,
                    detail="Invalid token type"
                )
            
            return payload
        except jwt.ExpiredSignatureError:
            raise HTTPException(
                status_code=status.HTTP_401_UNAUTHORIZED,
                detail="Token expired"
            )
        except jwt.InvalidTokenError:
            raise HTTPException(
                status_code=status.HTTP_401_UNAUTHORIZED,
                detail="Invalid token"
            )
    
    @staticmethod
    def refresh_access_token(refresh_token: str) -> Dict:
        """Exchange refresh token for new access token"""
        payload = JWTManager.verify_token(refresh_token, token_type="refresh")
        
        # Optional: Check if refresh token is blacklisted (user logged out)
        # if redis.exists(f"blacklist:{refresh_token}"):
        #     raise HTTPException(401, "Token revoked")
        
        # Create new access token
        new_access_token = JWTManager.create_access_token(
            data={"sub": payload.get("sub")}
        )
        
        return {"access_token": new_access_token, "token_type": "bearer"}

# ========== FASTAPI DEPENDENCY ==========
security = HTTPBearer()

async def get_current_user(credentials: HTTPAuthorizationCredentials = Depends(security)):
    """Extract and validate JWT from Authorization header"""
    token = credentials.credentials
    payload = JWTManager.verify_token(token, token_type="access")
    
    # Get user from database (or cache)
    user_id = payload.get("sub")
    if not user_id:
        raise HTTPException(401, "Invalid token payload")
    
    # Return user object (will be injected into endpoint)
    return {"id": user_id, "name": "Alice"}

# ========== LOGIN ENDPOINT ==========
@app_rest.post("/login")
def login(username: str, password: str):
    """Verify credentials, return tokens"""
    # Check username/password against database
    # (Never store plaintext passwords! Use bcrypt)
    if username != "alice" or password != "secret":
        raise HTTPException(401, "Invalid credentials")
    
    # Create tokens
    access_token = JWTManager.create_access_token(data={"sub": "1", "username": username})
    refresh_token = JWTManager.create_refresh_token(data={"sub": "1"})
    
    # Store refresh token in database (for revocation)
    # db.save_refresh_token(user_id=1, token=refresh_token)
    
    return {
        "access_token": access_token,
        "refresh_token": refresh_token,
        "token_type": "bearer"
    }

@app_rest.post("/refresh")
def refresh(refresh_token: str):
    """Get new access token using refresh token"""
    return JWTManager.refresh_access_token(refresh_token)

@app_rest.get("/protected")
def protected_route(current_user: Dict = Depends(get_current_user)):
    """Only accessible with valid JWT"""
    return {"message": f"Hello {current_user['name']}", "user": current_user}

# ============================================
# OAUTH2 (Login with Google) - Simplified
# ============================================
import httpx
from fastapi import Request, RedirectResponse

class OAuth2Google:
    """
    Production OAuth2 flow with Google
    """
    CLIENT_ID = "your-google-client-id"
    CLIENT_SECRET = "your-google-secret"
    REDIRECT_URI = "https://yourapp.com/auth/google/callback"
    AUTHORIZATION_URL = "https://accounts.google.com/o/oauth2/v2/auth"
    TOKEN_URL = "https://oauth2.googleapis.com/token"
    USER_INFO_URL = "https://www.googleapis.com/oauth2/v2/userinfo"
    
    @staticmethod
    def get_login_url() -> str:
        """Redirect user to Google's consent screen"""
        params = {
            "client_id": OAuth2Google.CLIENT_ID,
            "redirect_uri": OAuth2Google.REDIRECT_URI,
            "response_type": "code",
            "scope": "email profile",
            "access_type": "offline",  # Get refresh token
            "prompt": "consent",       # Force consent screen
        }
        
        import urllib.parse
        return f"{OAuth2Google.AUTHORIZATION_URL}?{urllib.parse.urlencode(params)}"
    
    @staticmethod
    async def exchange_code_for_token(code: str) -> Dict:
        """Exchange authorization code for access_token"""
        async with httpx.AsyncClient() as client:
            response = await client.post(
                OAuth2Google.TOKEN_URL,
                data={
                    "code": code,
                    "client_id": OAuth2Google.CLIENT_ID,
                    "client_secret": OAuth2Google.CLIENT_SECRET,
                    "redirect_uri": OAuth2Google.REDIRECT_URI,
                    "grant_type": "authorization_code",
                }
            )
            return response.json()
    
    @staticmethod
    async def get_user_info(access_token: str) -> Dict:
        """Fetch user profile from Google"""
        async with httpx.AsyncClient() as client:
            response = await client.get(
                OAuth2Google.USER_INFO_URL,
                headers={"Authorization": f"Bearer {access_token}"}
            )
            return response.json()

@app_rest.get("/auth/google/login")
def google_login():
    """Step 1: Redirect to Google"""
    return RedirectResponse(OAuth2Google.get_login_url())

@app_rest.get("/auth/google/callback")
async def google_callback(code: str):
    """Step 2: Google redirects back with code"""
    # Exchange code for tokens
    token_data = await OAuth2Google.exchange_code_for_token(code)
    
    # Get user info from Google
    user_info = await OAuth2Google.get_user_info(token_data["access_token"])
    
    # Create or update user in your database
    # user = db.get_or_create_user(email=user_info["email"], name=user_info["name"])
    
    # Create your own JWT for your API
    access_token = JWTManager.create_access_token(data={"sub": user_info["id"], "email": user_info["email"]})
    
    return {"access_token": access_token, "user": user_info}

# ============================================
# SENIOR PATTERN: JWT Blacklist (Revocation)
# ============================================
import redis

class JWTRevocation:
    """
    Stateless JWT + centralized blacklist
    (Best of both worlds)
    """
    def __init__(self, redis_client: redis.Redis):
        self.redis = redis_client
    
    async def revoke_token(self, jti: str, expires_in_seconds: int):
        """Add token to blacklist until its natural expiration"""
        # jti = JWT ID (unique per token)
        await self.redis.setex(f"blacklist:{jti}", expires_in_seconds, "revoked")
    
    async def is_revoked(self, jti: str) -> bool:
        """Check if token is blacklisted"""
        return await self.redis.exists(f"blacklist:{jti}") > 0
    
    async def logout(self, user_id: str):
        """Revoke ALL tokens for a user (logout everywhere)"""
        # Store user's token version in Redis
        new_version = int(await self.redis.get(f"user_version:{user_id}") or 0) + 1
        await self.redis.set(f"user_version:{user_id}", new_version)
        
        # When verifying JWT, check: payload['version'] == current_version
        # If mismatch, token is old and revoked
```

**Architectural Context**

- **Client App** stores JWT in memory (SPA) or secure storage (mobile). Never localStorage (XSS vulnerable).
- **API Gateway** validates JWT on every request, forwards user ID to downstream services.
- **Authentication Service** issues JWTs, manages refresh tokens, handles OAuth2 callbacks.
- **Database** stores refresh tokens (hashed) and user records.
- **Redis** stores blacklisted JWTs (short-lived) and user version counters.

**Critical Notes**

- **⚠️ Junior Mistake:** Storing JWT in localStorage. Any XSS attack can steal it. Use `httpOnly` cookies (not accessible to JavaScript) for web apps.
- **⚠️ Junior Mistake:** Not setting short expiration times. A JWT that expires in 30 days cannot be revoked. Use 15 minutes + refresh tokens.
- **⚠️ Junior Mistake:** Storing passwords in plaintext. Use `bcrypt` or `argon2` (slow, salted hashes).
- **⚠️ Junior Mistake:** Not using HTTPS. JWTs are sent in headers. Without HTTPS, anyone on the network can read them.
- **Security:** JWT signature algorithm confusion (`alg: none` attack). Always validate algorithm and reject `none`.
- **Performance:** JWT decoding is fast (cryptographic signature verification ~1ms). Database lookup per request is slow (10ms). Use JWT for microservices.

---

 