**Objective (The 'Why')**

Imagine you walk into a restaurant (your API) and want to order a meal (your data).

- **REST:** You have a fixed menu. To get a burger, fries, and a drink, you place 3 separate orders (3 API calls). The waiter brings each dish individually. Simple, but chatty.
- **GraphQL:** You write exactly what you want on a napkin: "1 burger with cheese, 1 large fries, 1 cola, and also tell me the chef's name." The kitchen sends back *exactly* that, in one response. No wasted food (data), one trip.

This file solves the problem of **over-fetching** (getting 50 fields when you need 2) and **under-fetching** (making 10 round trips to assemble a page). It helps you choose the right tool for your client (mobile app vs internal dashboard vs public API).

**Core Concept (The 'How')**

- **Basic Version:**
    - **REST:** Resources identified by URLs (`/users/123`, `/users/123/posts`). Uses HTTP verbs (GET, POST, PUT, DELETE). Stateless. Caching is easy.
    - **GraphQL:** Single endpoint (`/graphql`). Client sends a query string describing exactly what data it wants. Server returns JSON matching that shape.

- **Senior-Level Advanced Version:**
    1. **The N+1 Problem in GraphQL:** A naive GraphQL resolver might query the database once per requested field. If a client asks for `users { posts { comments { author } } }`, that could be thousands of queries. Seniors solve this with **DataLoaders** (batch and cache database requests).
    2. **Caching Strategies:** REST caches easily because each URL is a unique resource. GraphQL's single endpoint breaks HTTP caching. Seniors use **Apollo Client** normalization or **CDN caching** with `@cacheControl` directives.
    3. **Versioning:** REST versions via URL (`/v1/users`, `/v2/users`). GraphQL versions via schema evolution (add fields, never remove). Seniors use **deprecation** (`@deprecated`) for GraphQL.
    4. **File Uploads:** REST handles multipart forms easily. GraphQL requires custom spec (GraphQL Upload) or separate REST endpoint for files.
    5. **Public vs Internal:** REST for public APIs (predictable, cacheable). GraphQL for internal dashboards/SPAs (flexible, reduced network requests).

**Minimalist Implementation**

```python
# ============================================
# REST API (FastAPI Example)
# ============================================
from fastapi import FastAPI, Depends
from typing import List

app_rest = FastAPI()

# REST Endpoints - fixed structure
@app_rest.get("/users")
def get_users() -> List[dict]:
    """Returns ALL users with ALL fields"""
    return [
        {"id": 1, "name": "Alice", "email": "alice@example.com", "created_at": "2024-01-01"},
        {"id": 2, "name": "Bob", "email": "bob@example.com", "created_at": "2024-01-02"},
    ]

@app_rest.get("/users/{user_id}")
def get_user(user_id: int) -> dict:
    """Returns one user with ALL fields (over-fetching)"""
    return {"id": user_id, "name": "Alice", "email": "alice@example.com", "created_at": "2024-01-01"}

@app_rest.get("/users/{user_id}/posts")
def get_user_posts(user_id: int) -> List[dict]:
    """Client needs 3 trips: user + posts + comments"""
    return [{"id": 101, "title": "Hello", "body": "..."}]

# REST query pattern (mobile app needs 3 requests):
# 1. GET /users/1
# 2. GET /users/1/posts
# 3. GET /posts/101/comments
# Total: 3 HTTP round trips, over-fetched data (email when not needed)

# ============================================
# GRAPHQL API (Strawberry or Graphene)
# ============================================
import strawberry
from typing import Optional, List as GraphQLList
from strawberry.fastapi import GraphQLRouter

# Define types (schema)
@strawberry.type
class Comment:
    id: int
    text: str
    author_name: str

@strawberry.type
class Post:
    id: int
    title: str
    body: str
    comments: GraphQLList[Comment]  # Nested!

@strawberry.type
class User:
    id: int
    name: str
    email: str
    posts: GraphQLList[Post]  # Deep nesting possible

# Resolvers (how to fetch data)
@strawberry.type
class Query:
    @strawberry.field
    async def user(self, id: int) -> User:
        # Single resolver - client decides how deep to go
        return User(
            id=id,
            name="Alice",
            email="alice@example.com",
            posts=[],  # Would fetch from DB
        )
    
    @strawberry.field
    async def users(self) -> GraphQLList[User]:
        return [
            User(id=1, name="Alice", email="alice@example.com", posts=[]),
            User(id=2, name="Bob", email="bob@example.com", posts=[]),
        ]

# GraphQL endpoint
graphql_app = GraphQLRouter(strawberry.Schema(query=Query))

# Client query (mobile app asks EXACTLY for what it needs):
"""
query {
  user(id: 1) {
    name          # Only name, not email
    posts {
      title       # Only title, not body
      comments {
        text      # Only comment text, not author_name
      }
    }
  }
}
"""
# Response: ONE HTTP request, exactly the fields requested, no over-fetching

# ============================================
# SENIOR PATTERN: DataLoader for N+1 Problem
# ============================================
from dataloader import DataLoader
from collections import defaultdict

class PostLoader(DataLoader):
    """
    Batches post requests to avoid N+1 queries
    Without this: user(id=1) -> posts -> comments -> each query separately
    With this: collect all post IDs, make 1 batch query
    """
    async def batch_load_fn(self, user_ids: List[int]):
        # Instead of querying posts for EACH user individually...
        # SELECT * FROM posts WHERE user_id IN (1,2,3,4,5) (1 query)
        posts_by_user = defaultdict(list)
        
        # Simulate batch DB query
        for user_id in user_ids:
            posts_by_user[user_id] = [
                {"id": 101, "title": f"Post for user {user_id}"}
            ]
        
        return [posts_by_user[uid] for uid in user_ids]

# In GraphQL resolver:
@strawberry.type
class User:
    @strawberry.field
    async def posts(self, loader: PostLoader = Depends()) -> GraphQLList[Post]:
        # Single batch query for ALL users in this request
        return await loader.load(self.id)

# ============================================
# DECISION MATRIX
# ============================================
def choose_api_type(requirements: dict) -> str:
    """
    Production decision logic for REST vs GraphQL
    """
    if requirements.get("public_api_with_caching"):
        return "REST (CDN caching works out of the box)"
    
    if requirements.get("mobile_app_with_spotty_connection"):
        return "GraphQL (fewer round trips saves battery life)"
    
    if requirements.get("complex_dashboard_with_many_views"):
        return "GraphQL (frontend team can query what they need without backend changes)"
    
    if requirements.get("file_uploads_heavy"):
        return "REST (GraphQL uploads are hacky)"
    
    if requirements.get("simple_crud_operations"):
        return "REST (overkill to setup GraphQL)"
    
    if requirements.get("team_size_small") and requirements.get("need_to_move_fast"):
        return "REST (simpler mental model)"
    
    return "GraphQL (if you have >3 frontend clients with different data needs)"

# ============================================
# HYBRID APPROACH (Senior Secret)
# ============================================
class HybridAPI:
    """
    Many companies use BOTH:
    - REST for public, cacheable endpoints (/products, /prices)
    - GraphQL for authenticated, complex dashboards (/graphql)
    """
    
    @staticmethod
    def architecture():
        return """
        Load Balancer (Nginx)
               │
        ┌──────┴──────┐
        │             │
    REST API      GraphQL API
    (/api/v1)      (/graphql)
        │             │
        └──────┬──────┘
               │
         Database (Postgres)
        
        Mobile app uses REST (simple, cacheable)
        Web dashboard uses GraphQL (complex queries, many views)
        """
```

**Architectural Context**

- **Client Layer (Mobile/Web):** REST clients need to know multiple endpoints. GraphQL clients need a single endpoint but a complex query language.
- **API Gateway:** Can route REST to `/v1/*` and GraphQL to `/graphql`. Add rate limiting per endpoint.
- **Backend Services:** REST maps to service methods (`GET /users` → `user_service.list_all()`). GraphQL maps to resolvers (each field has a resolver function).
- **Database:** Both end up executing SQL. The difference is who controls the query shape (server controls REST, client controls GraphQL).

**Critical Notes**

- **⚠️ Junior Mistake:** Using GraphQL for everything without solving the N+1 problem. Your "simple" GraphQL query becomes 10,000 database queries and takes 30 seconds.
- **⚠️ Junior Mistake:** Exposing your entire database schema via GraphQL. That's a security nightmare. Resolvers should enforce authorization.
- **⚠️ Junior Mistake:** Not setting query complexity limits. A malicious client can send `{ user(id:1) { friends { friends { friends { name } } } } }` and crash your server.
- **Performance:** GraphQL has higher CPU overhead (parsing queries, validating). For simple APIs, REST is 2-3x faster.
- **Security:** Both need authentication. GraphQL's single endpoint is harder to rate-limit (all requests look the same). Use complexity scoring: `100 * number_of_fields` and reject queries above 1000 points.

---

 