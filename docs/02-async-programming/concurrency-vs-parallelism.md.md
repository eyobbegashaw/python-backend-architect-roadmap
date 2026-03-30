**Objective (The 'Why')**

Your restaurant has 1 chef (CPU core). Concurrency is the chef juggling 10 orders, switching between them so quickly that customers think they are being cooked simultaneously.

Your restaurant has 10 chefs (10 CPU cores). Parallelism is each chef cooking 1 order at the same time—literally simultaneously.

This file addresses the common confusion: "If I use async, will my code run faster?" The answer: it depends. Async (concurrency) makes I/O-bound code faster (waiting for databases). Parallelism (multiple processes or threads) makes CPU-bound code faster (crunching numbers).

---

**Core Concept (The 'How')**

**Basic Version:**

* **Concurrency:** One core, many tasks. The core switches between tasks during waiting periods (I/O). It looks simultaneous, but isn’t.
  **Use for:** Web APIs, database queries, file uploads.

* **Parallelism:** Many cores, one task per core. Tasks run at the same time.
  **Use for:** Image processing, video encoding, scientific computing, data aggregation.

---

**Senior-Level Advanced Version:**

* **The GIL (Global Interpreter Lock):** Python has a “one thread at a time” lock. This means threads do NOT provide true parallelism for CPU-bound work. Only multiprocessing does.

* **The Trio:**

  * **Async (asyncio):** Best for handling 10,000+ concurrent network connections (e.g., WebSocket servers). Lowest overhead.
  * **Threading (`concurrent.futures.ThreadPoolExecutor`):** Best for integrating blocking/sync libraries (e.g., `requests`, Pillow image processing) into an async application. Handles blocking I/O.
  * **Multiprocessing (`concurrent.futures.ProcessPoolExecutor`):** Best for CPU-intensive tasks (e.g., `[x**2 for x in range(100_000_000)]`). Higher memory overhead.

* **The Hybrid Pattern (Senior Secret):** Use `asyncio` with `ProcessPoolExecutor`. The event loop handles thousands of requests, and CPU-heavy work is offloaded to a process pool so the loop stays responsive.

---

**Minimalist Implementation**
*Demonstrating all three models side-by-side.*

```python id="z1k8qp"
import asyncio
import time
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor
import math

# --- CPU-bound task (calculating primes) ---
def is_prime(n: int) -> bool:
    """Pure CPU work - no I/O, just math"""
    if n < 2:
        return False
    for i in range(2, int(math.sqrt(n)) + 1):
        if n % i == 0:
            return False
    return True

def count_primes_upto(limit: int) -> int:
    """Heavy CPU work"""
    return sum(1 for i in range(limit) if is_prime(i))

# --- I/O-bound task (simulated network calls) ---
async def fetch_api_data(endpoint: str) -> str:
    """I/O-bound - waiting for network"""
    await asyncio.sleep(0.1)  # Simulates network latency
    return f"Data from {endpoint}"

# --- Demonstration ---
async def demo_concurrency():
    """Async: single core, switching during I/O waits"""
    print("\n🔀 CONCURRENCY (asyncio): 100 I/O tasks")
    start = time.time()
    tasks = [fetch_api_data(f"api/{i}") for i in range(100)]
    results = await asyncio.gather(*tasks)
    elapsed = time.time() - start
    print(f"   Completed 100 I/O tasks in {elapsed:.2f}s")
    print("   (Would take ~10s if done synchronously)")

def demo_threading_parallelism():
    """Threads: limited by GIL, still involves context switching"""
    print("\n🧵 THREADING: CPU work on 4 threads")
    start = time.time()
    with ThreadPoolExecutor(max_workers=4) as executor:
        # Threads compete for the GIL - not true parallelism for CPU work
        results = list(executor.map(count_primes_upto, [5000, 5000, 5000, 5000]))
    elapsed = time.time() - start
    print(f"   Completed 4 CPU tasks in {elapsed:.2f}s (GIL limits performance)")

def demo_multiprocessing_parallelism():
    """Multiprocessing: true parallelism, separate memory space"""
    print("\n⚡ PARALLELISM (multiprocessing): CPU work on 4 processes")
    start = time.time()
    with ProcessPoolExecutor(max_workers=4) as executor:
        # Each process has its own Python interpreter and GIL
        results = list(executor.map(count_primes_upto, [5000, 5000, 5000, 5000]))
    elapsed = time.time() - start
    print(f"   Completed 4 CPU tasks in {elapsed:.2f}s (true parallel speedup)")

async def main():
    print("=" * 60)
    print("CONCURRENCY vs PARALLELISM")
    print("=" * 60)
    
    await demo_concurrency()
    demo_threading_parallelism()
    demo_multiprocessing_parallelism()
    
    print("\n💡 KEY TAKEAWAY:")
    print("   - Concurrency (async): best for waiting (APIs, DB, files)")
    print("   - Parallelism (multiprocessing): best for CPU work")
    print("   - Threading: useful for mixing sync libraries with async")

if __name__ == "__main__":
    asyncio.run(main())
```

---

**Architectural Context**

* **Your FastAPI App (Main Process):** Runs one event loop (concurrency).
* **Uvicorn Workers:** Running 4 workers = 4 separate processes (parallelism at the request level, not within a single request).
* **Database Connection Pool:** Often uses threading (since many DB drivers have synchronous internals).
* **Celery Workers:** Fully separate processes, often running on different machines.

---

**Critical Notes**

* **⚠️ Junior Mistake:** Thinking async makes CPU-bound code faster. It does not—it makes I/O non-blocking.

* **⚠️ Junior Mistake:** Using multiprocessing for everything. Each process can take ~50–100MB of RAM. 100 processes = ~10GB RAM.

* **Performance Rule of Thumb:**

  * I/O-bound (90% of web apps) → `asyncio` + workers ≈ 2× CPU cores
  * CPU-bound (data science, video processing) → multiprocessing or FastAPI + Celery

* **Debugging:** Multiprocessing is harder to debug (errors don’t propagate cleanly). Use `concurrent.futures.ProcessPoolExecutor` and check `future.exception()`.
