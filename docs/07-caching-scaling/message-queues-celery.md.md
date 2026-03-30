**Objective (The 'Why')**

Your web request should respond in <200ms. But some tasks take minutes:
- Sending 10,000 emails
- Generating a PDF report
- Resizing uploaded images
- Calling a slow external API

If you do this during the HTTP request, the user waits... and waits... and the browser times out.

**Message queues** solve this problem. You put the task on a queue ("process this video") and immediately return "Your request is being processed." A **worker** (separate process) picks up the task and processes it in the background.

**Celery** is the most popular task queue for Python. It supports Redis, RabbitMQ, and SQS as brokers.

**Core Concept (The 'How')**

- **Basic Version:** `@celery.task` decorator on a function. `send_welcome_email.delay(user_id)` puts it on the queue. Workers execute it.
- **Senior-Level Advanced Version:**
    1. **Task Routing:** Different queues for different priorities. High-priority tasks (password reset) go to `fast_queue`, low-priority (weekly reports) go to `slow_queue`.
    2. **Task Chaining:** `task1.s() | task2.s() | task3.s()` (execute in sequence, passing results).
    3. **Rate Limiting:** `@task(rate_limit="10/m")` (max 10 tasks per minute).
    4. **Retries:** Automatic retry on failure with exponential backoff.
    5. **Task Timeouts:** Kill tasks that run too long (memory leak protection).
    6. **Flower:** Web UI to monitor Celery workers, tasks, and queues.

**Minimalist Implementation**

```python
# ============================================
# CELERY SETUP (tasks.py)
# ============================================

# pip install celery redis

from celery import Celery
from celery.result import AsyncResult
from celery.schedules import crontab
import time
import logging

# ========== CONFIGURATION ==========
app = Celery(
    'myapp',
    broker='redis://localhost:6379/0',  # Where tasks are queued
    backend='redis://localhost:6379/1'  # Where results are stored
)

# Configuration
app.conf.update(
    task_serializer='json',
    accept_content=['json'],
    result_serializer='json',
    timezone='UTC',
    enable_utc=True,
    
    # Task settings
    task_track_started=True,
    task_time_limit=30 * 60,  # Max runtime 30 minutes
    task_soft_time_limit=25 * 60,  # Warning before killing
    
    # Retry settings
    task_default_retry_delay=60,  # 1 minute
    task_max_retries=3,
    
    # Rate limiting
    task_acks_late=True,  # Acknowledge after task completes
    task_reject_on_worker_lost=True,
    
    # Queue routing
    task_queues={
        'high_priority': {
            'exchange': 'high',
            'routing_key': 'high',
        },
        'default': {
            'exchange': 'default',
            'routing_key': 'default',
        },
        'low_priority': {
            'exchange': 'low',
            'routing_key': 'low',
        },
    },
    task_default_queue='default',
    task_routes={
        'send_urgent_notification': {'queue': 'high_priority'},
        'generate_weekly_report': {'queue': 'low_priority'},
    },
)

# ========== BASIC TASKS ==========
@app.task(bind=True, name="tasks.send_welcome_email")
def send_welcome_email(self, user_email: str, user_name: str):
    """
    Send welcome email (can take 2-3 seconds)
    """
    try:
        # Simulate email sending
        time.sleep(2)
        print(f"📧 Sending welcome email to {user_name} <{user_email}>")
        
        # Log task progress
        self.update_state(
            state='PROGRESS',
            meta={'current': 50, 'total': 100, 'status': 'Sending email'}
        )
        
        return {"status": "sent", "email": user_email}
    
    except Exception as e:
        # Retry on failure (max 3 times)
        raise self.retry(exc=e, countdown=60)

# ========== TASK WITH PROGRESS TRACKING ==========
@app.task(bind=True)
def process_video(self, video_id: int, user_id: int):
    """
    Long-running task with progress updates
    """
    total_steps = 100
    
    for step in range(total_steps):
        # Simulate video processing
        time.sleep(0.1)
        
        # Update progress
        self.update_state(
            state='PROGRESS',
            meta={
                'current': step + 1,
                'total': total_steps,
                'status': f'Processing frame {step + 1}/{total_steps}'
            }
        )
    
    # Save result to database
    save_video_status(video_id, "completed")
    
    return {
        "video_id": video_id,
        "status": "completed",
        "duration": total_steps * 0.1
    }

# ========== TASK CHAINING ==========
@app.task
def download_image(url: str) -> str:
    """Step 1: Download image"""
    time.sleep(1)
    return f"/tmp/{hash(url)}.jpg"

@app.task
def resize_image(image_path: str, width: int, height: int) -> str:
    """Step 2: Resize image"""
    time.sleep(2)
    return f"{image_path}_resized.jpg"

@app.task
def upload_to_s3(image_path: str) -> str:
    """Step 3: Upload to cloud"""
    time.sleep(1)
    return f"https://s3.amazonaws.com/bucket/{image_path}"

# Chain execution: download -> resize -> upload
def process_image_pipeline(url: str, width: int, height: int):
    from celery import chain
    
    workflow = chain(
        download_image.s(url),
        resize_image.s(width, height),
        upload_to_s3.s()
    )
    
    result = workflow.apply_async()
    return result.id

# ========== PERIODIC TASKS (Celery Beat) ==========
app.conf.beat_schedule = {
    'cleanup-old-sessions': {
        'task': 'tasks.cleanup_sessions',
        'schedule': crontab(hour=2, minute=0),  # Every day at 2 AM
        'args': (30,),  # Delete sessions older than 30 days
    },
    'generate-daily-report': {
        'task': 'tasks.generate_daily_report',
        'schedule': crontab(hour=23, minute=55),  # 11:55 PM
    },
    'send-reminder-emails': {
        'task': 'tasks.send_reminder_emails',
        'schedule': crontab(hour=9, minute=0),  # 9 AM daily
    },
    'health-check-every-minute': {
        'task': 'tasks.health_check',
        'schedule': 60.0,  # Every 60 seconds
    },
}

@app.task
def cleanup_sessions(days_old: int):
    """Delete old user sessions"""
    print(f"🧹 Cleaning up sessions older than {days_old} days")
    # database.execute("DELETE FROM sessions WHERE last_access < NOW() - interval '%s days'", days_old)
    return {"deleted": 1234}

@app.task
def generate_daily_report():
    """Generate and email daily sales report"""
    print("📊 Generating daily report")
    # Complex aggregation query
    time.sleep(10)
    return {"report_url": "https://reports.example.com/daily_2024_01_15.pdf"}

# ========== TASK WITH RATE LIMITING ==========
@app.task(rate_limit='10/m')  # Max 10 tasks per minute
def call_external_api(api_endpoint: str, payload: dict):
    """
    Respect external API rate limits
    """
    import requests
    response = requests.post(api_endpoint, json=payload)
    return response.json()

# ========== TASK WITH CUSTOM RETRY ==========
@app.task(bind=True, max_retries=5)
def unstable_operation(self, data: dict):
    try:
        # Risky operation
        result = perform_risky_operation(data)
        return result
    
    except TransientError as e:
        # Exponential backoff: 60, 120, 240, 480, 960 seconds
        countdown = 60 * (2 ** self.request.retries)
        print(f"Retry {self.request.retries + 1}/5 in {countdown}s")
        raise self.retry(exc=e, countdown=countdown)
    
    except PermanentError:
        # Don't retry - log and fail
        logger.error(f"Permanent failure for {data}")
        return {"error": str(e)}

# ========== TASK GROUPS (Parallel execution) ==========
@app.task
def send_notification(user_id: int, message: str):
    print(f"🔔 Sending to user {user_id}: {message}")
    time.sleep(0.5)
    return {"user_id": user_id, "status": "sent"}

def broadcast_notification(user_ids: list, message: str):
    """
    Send notification to 10,000 users in parallel
    """
    from celery import group
    
    # Create 10,000 tasks
    jobs = [send_notification.s(user_id, message) for user_id in user_ids]
    
    # Execute in parallel (using many workers)
    parallel_jobs = group(jobs)
    result = parallel_jobs.apply_async()
    
    # Wait for all to complete
    results = result.get(timeout=300)
    
    successful = sum(1 for r in results if r.get("status") == "sent")
    return {"total": len(user_ids), "successful": successful}

# ========== CHECKING TASK STATUS (FastAPI endpoint) ==========
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()

class TaskStatus(BaseModel):
    task_id: str
    status: str
    result: Optional[Any] = None
    progress: Optional[dict] = None

@app.get("/tasks/{task_id}")
async def get_task_status(task_id: str):
    """
    Poll this endpoint to check background task progress
    """
    task = AsyncResult(task_id, app=app)
    
    if task.status == 'PENDING':
        return TaskStatus(task_id=task_id, status='PENDING', result=None)
    
    elif task.status == 'PROGRESS':
        return TaskStatus(
            task_id=task_id,
            status='PROGRESS',
            progress=task.info  # Contains 'current', 'total', 'status'
        )
    
    elif task.status == 'SUCCESS':
        return TaskStatus(
            task_id=task_id,
            status='SUCCESS',
            result=task.result
        )
    
    elif task.status == 'FAILURE':
        return TaskStatus(
            task_id=task_id,
            status='FAILURE',
            result=str(task.info)  # Exception info
        )
    
    elif task.status == 'RETRY':
        return TaskStatus(task_id=task_id, status='RETRY')

@app.post("/videos/process")
async def start_video_processing(video_id: int):
    """
    Start background task, return task ID immediately
    """
    task = process_video.delay(video_id, user_id=1)
    
    return {
        "task_id": task.id,
        "status": "processing",
        "check_status_url": f"/tasks/{task.id}"
    }

# ========== TASK CALLBACKS (After task completes) ==========
@app.task
def on_task_success(task_id: str, result: dict):
    """Called when a task succeeds"""
    print(f"✅ Task {task_id} succeeded with result {result}")
    # Could send webhook, update database, etc.

@app.task
def on_task_failure(task_id: str, exception: str):
    """Called when a task fails"""
    print(f"❌ Task {task_id} failed: {exception}")
    # Send alert to Slack/PagerDuty

# ========== PRODUCTION DEPLOYMENT ==========
"""
Start Celery worker:
celery -A tasks worker --loglevel=info --concurrency=4

Start Celery beat (for periodic tasks):
celery -A tasks beat --loglevel=info

Start Flower (monitoring UI):
celery -A tasks flower --port=5555

Run with multiple queues:
celery -A tasks worker -Q high_priority,default -c 2
celery -A tasks worker -Q low_priority -c 1

Docker deployment:
docker run --rm celery worker --loglevel=info
"""

# ========== SUPERVISOR CONFIGURATION (Production) ==========
"""
[program:celery-worker]
command=/venv/bin/celery -A tasks worker --loglevel=info --concurrency=4
directory=/app
user=www-data
numprocs=1
autostart=true
autorestart=true
redirect_stderr=true
stdout_logfile=/var/log/celery/worker.log

[program:celery-beat]
command=/venv/bin/celery -A tasks beat --loglevel=info
directory=/app
user=www-data
autostart=true
autorestart=true
"""

# ========== MONITORING (Prometheus metrics) ==========
from prometheus_client import Counter, Histogram, generate_latest

task_success = Counter('celery_tasks_success_total', 'Successful tasks')
task_failure = Counter('celery_tasks_failure_total', 'Failed tasks')
task_duration = Histogram('celery_task_duration_seconds', 'Task duration')

@app.task(bind=True)
def monitored_task(self, data: dict):
    start_time = time.time()
    try:
        result = actual_work(data)
        task_success.inc()
        task_duration.observe(time.time() - start_time)
        return result
    except Exception as e:
        task_failure.inc()
        raise
```

**Architectural Context**

- **Web Server (FastAPI):** Receives requests, queues tasks, returns `task_id` immediately.
- **Message Broker (Redis/RabbitMQ):** Stores pending tasks.
- **Celery Workers (multiple processes/machines):** Pick up tasks, execute them, store results.
- **Result Backend (Redis/Postgres):** Stores task results for polling.
- **Flower:** Web UI for monitoring workers, tasks, queues.

**Critical Notes**

- **⚠️ Junior Mistake:** Assuming tasks run immediately. They go into a queue. If all workers are busy, tasks wait. Monitor queue length.
- **⚠️ Junior Mistake:** Not handling task failures. Always use `retry` for transient errors (network timeouts). Use `on_failure` callbacks for alerts.
- **⚠️ Junior Mistake:** Passing large objects (1MB JSON) as task arguments. This bloats Redis/RabbitMQ. Pass IDs (user_id, order_id) and let the task fetch the data from the database.
- **Performance:** Too many workers can overwhelm the database. Start with `--concurrency=4` and monitor database connection usage.
- **Security:** Task arguments are visible in the broker (Redis/RabbitMQ). Don't pass secrets (passwords, API keys). Use a secure vault and pass references.
- **Idempotency:** Tasks may run twice (worker crashes after completing but before acknowledging). Make tasks idempotent (safe to run multiple times).

---

