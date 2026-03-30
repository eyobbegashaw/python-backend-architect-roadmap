**Objective (The 'Why')**

You understand the event loop. You know concurrency vs parallelism. But now you have a real problem: "I need to make 100 API calls, but if I do them all at once, the remote server will rate-limit me (block me). Also, if one fails, I don't want the whole operation to crash."

This file is the **cookbook of survival patterns**. It solves the real-world problems of:
- Rate limiting (don't overwhelm the database)
- Timeouts (don't wait forever for a dead API)
- Partial failures (one bad apple shouldn't spoil the bunch)
- Cancellation (user closed the browser, stop processing)

**Core Concept (The 'How')**

- **Basic Version:** `asyncio.gather()` runs everything at once. Fast, but dangerous.
- **Senior-Level Advanced Version (The Patterns):**
    1.  **Semaphore (Rate Limiting):** Like a nightclub with a max capacity of 10 people. `async with semaphore:` ensures you only have 10 concurrent requests, even if you have 1000 tasks.
    2.  **Timeout Shield:** `async with asyncio.timeout(5):` says "If this block takes longer than 5 seconds, raise an exception and cancel everything inside." Prevents slow APIs from killing your server.
    3.  **Fail Gracefully (gather vs wait):** `asyncio.gather(return_exceptions=True)` collects errors as results. Your loop doesn't crash. `asyncio.wait()` with `FIRST_COMPLETED` lets you race multiple APIs and take the fastest response.
    4.  **Task Groups (Python 3.11+):** Atomic operations. If *any* task in the group fails, all tasks in the group are automatically cancelled. Great for "either all of this succeeds, or none of it matters" (e.g., bank transfer: debit account AND credit account).
    5.  **Graceful Shutdown:** Capturing `SIGTERM` (kill signal) and waiting for current requests to finish before shutting down, so users don't see connection errors.

**Minimalist Implementation**
*Production-ready patterns for real APIs.*

```python
import asyncio
import random
from typing import List, Dict

# ============================================
# PATTERN 1: SEMAPHORE (Rate Limiting)
# ============================================
async def fetch_with_rate_limit(session, url: str, semaphore: asyncio.Semaphore):
    """Limits concurrent requests to protect external APIs"""
    async with semaphore:  # Only 5 of these can run at once
        await asyncio.sleep(random.uniform(0.1, 0.3))  # Simulate API call
        return f"Result from {url}"

async def rate_limited_batch(urls: List[str]):
    print("\n🚦 PATTERN 1: Rate Limiting (Max 5 concurrent)")
    semaphore = asyncio.Semaphore(5)
    tasks = [fetch_with_rate_limit(None, url, semaphore) for url in urls]
    results = await asyncio.gather(*tasks)
    print(f"   Fetched {len(results)} URLs with max 5 at a time")
    return results

# ============================================
# PATTERN 2: TIMEOUT SHIELD
# ============================================
async def flaky_api_call(name: str, delay: float):
    """Simulates an API that might be slow"""
    await asyncio.sleep(delay)
    return f"API {name} completed"

async def timeout_pattern():
    print("\n⏰ PATTERN 2: Timeout Shield (5 second limit)")
    try:
        # This entire block will raise TimeoutError if >5 seconds
        async with asyncio.timeout(5):
            slow_task = asyncio.create_task(flaky_api_call("slow", 6))
            fast_task = asyncio.create_task(flaky_api_call("fast", 1))
            
            # Wait for both (but timeout will cancel slow_task)
            results = await asyncio.gather(slow_task, fast_task)
            print(f"   Results: {results}")
    except asyncio.TimeoutError:
        print("   ⚠️ Operation timed out after 5 seconds (slow API cancelled)")

# ============================================
# PATTERN 3: FAIL GRACEFULLY (Return Exceptions)
# ============================================
async def risky_operation(task_id: int, should_fail: bool):
    await asyncio.sleep(0.1)
    if should_fail:
        raise ValueError(f"Task {task_id} failed")
    return f"Task {task_id} succeeded"

async def graceful_failure():
    print("\n🛡️ PATTERN 3: Graceful Failure (Partial success)")
    tasks = [
        risky_operation(1, False),
        risky_operation(2, True),   # This one fails
        risky_operation(3, False),
        risky_operation(4, True),   # This one fails
    ]
    
    # return_exceptions=True catches errors as results
    results = await asyncio.gather(*tasks, return_exceptions=True)
    
    successes = [r for r in results if not isinstance(r, Exception)]
    failures = [r for r in results if isinstance(r, Exception)]
    
    print(f"   ✅ Successes: {len(successes)}")
    print(f"   ❌ Failures: {len(failures)}")
    for result in results:
        if isinstance(result, Exception):
            print(f"      - Caught: {result}")

# ============================================
# PATTERN 4: TASK GROUP (Atomic Operations)
# ============================================
async def atomic_transaction():
    print("\n💎 PATTERN 4: Task Groups (All or nothing)")
    try:
        # Python 3.11+ feature
        async with asyncio.TaskGroup() as group:
            group.create_task(risky_operation(1, False))
            group.create_task(risky_operation(2, False))
            group.create_task(risky_operation(3, True))  # This kills ALL tasks
        print("   ✅ All succeeded")
    except Exception as e:
        print(f"   ❌ TaskGroup failed: {e} (all tasks were cancelled)")

# ============================================
# PATTERN 5: RACE MULTIPLE APIS (Fastest wins)
# ============================================
async def race_pattern():
    print("\n🏁 PATTERN 5: Race Multiple APIs (Fastest wins)")
    
    async def api_a():
        await asyncio.sleep(0.5)
        return "Result from API A (slow)"
    
    async def api_b():
        await asyncio.sleep(0.1)
        return "Result from API B (fast)"
    
    # Wait for first to complete, cancel others
    done, pending = await asyncio.wait(
        [api_a(), api_b()],
        return_when=asyncio.FIRST_COMPLETED
    )
    
    # Cancel the still-running tasks
    for task in pending:
        task.cancel()
    
    fastest_result = done.pop().result()
    print(f"   🚀 Fastest response: {fastest_result}")

# ============================================
# PATTERN 6: GRACEFUL SHUTDOWN
# ============================================
class GracefulServer:
    def __init__(self):
        self._shutdown_event = asyncio.Event()
        self._pending_tasks: List[asyncio.Task] = []
    
    async def handle_request(self, request_id: int):
        """Simulates a long-running request"""
        print(f"   📝 Request {request_id}: Started")
        await asyncio.sleep(2)  # Simulate work
        print(f"   ✅ Request {request_id}: Finished")
        return f"Processed {request_id}"
    
    async def shutdown(self):
        print("\n🛑 PATTERN 6: Graceful Shutdown")
        print("   Received shutdown signal. No new requests allowed.")
        self._shutdown_event.set()
        
        if self._pending_tasks:
            print(f"   Waiting for {len(self._pending_tasks)} pending requests...")
            await asyncio.gather(*self._pending_tasks, return_exceptions=True)
        print("   ✅ All requests finished. Shutting down.")
    
    async def run(self):
        # Simulate incoming requests
        for i in range(5):
            if self._shutdown_event.is_set():
                print(f"   🚫 Request {i}: Rejected (server shutting down)")
                continue
            
            task = asyncio.create_task(self.handle_request(i))
            self._pending_tasks.append(task)
            task.add_done_callback(lambda t: self._pending_tasks.remove(t))
            await asyncio.sleep(0.1)  # Simulate request arrival interval
        
        # Simulate receiving shutdown signal after 0.5 seconds
        await asyncio.sleep(0.5)
        await self.shutdown()

# ============================================
# MAIN DEMO
# ============================================
async def main():
    print("=" * 70)
    print("🐍 ASYNC PATTERNS: Production-Ready Cookbook")
    print("=" * 70)
    
    await rate_limited_batch([f"url_{i}" for i in range(20)])
    await timeout_pattern()
    await graceful_failure()
    await race_pattern()
    
    # Task group requires Python 3.11+
    try:
        await atomic_transaction()
    except AttributeError:
        print("\n⚠️ TaskGroup requires Python 3.11+ (skipping)")
    
    # Graceful shutdown demo
    server = GracefulServer()
    await server.run()

if __name__ == "__main__":
    asyncio.run(main())
```

**Architectural Context**

- **Web Framework Layer:** FastAPI uses these patterns internally. `asyncio.timeout()` protects each request from running forever.
- **Service Layer:** You use `Semaphore` when calling external APIs to respect their rate limits.
- **Background Tasks:** TaskGroups ensure atomic operations (e.g., updating two databases or neither).
- **Deployment (Kubernetes):** Graceful shutdown patterns are essential. When K8s sends `SIGTERM`, your app must stop accepting new traffic, finish current requests, then exit.

**Critical Notes**

- **⚠️ Junior Mistake:** Using `asyncio.gather()` without `return_exceptions=True` in production. One failed task crashes the entire batch.
- **⚠️ Junior Mistake:** Forgetting to cancel pending tasks in `asyncio.wait()`. Those tasks continue running in the background, wasting memory.
- **⚠️ Junior Mistake:** Setting `asyncio.timeout()` too low. Always add a buffer (e.g., DB query takes 1s average, set timeout to 3s for spikes).
- **Security:** Timeouts are a security feature. Without them, a slow client can hold open a connection forever (Slowloris attack).
- **Performance:** `asyncio.Semaphore` is fast, but `asyncio.Queue` with `maxsize` is better for producer-consumer patterns (e.g., 10 workers pulling from a queue of 1,000 URLs).

---
 