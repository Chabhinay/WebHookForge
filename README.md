# WebHookForge

WebHookForge is a reliable, production-inspired webhook delivery platform that receives events from external services, securely verifies them, queues them, and delivers them to subscriber endpoints with automatic retries and full observability.

## Features

- Full subscription lifecycle (create, read, update, delete)  
- Secure ingestion endpoint with HMAC-SHA256 signature verification  
- Asynchronous delivery powered by background workers  
- Exponential backoff retries (configurable max attempts + jitter)  
- Complete delivery attempt history and detailed logs  
- Automatic log retention and cleanup  
- Queryable status endpoints and basic analytics  
- Event-type filtering per subscription  
- Idempotency support (upcoming)  
- Fully Dockerized for local development and deployment  

## Architecture

### Tech Stack
- FastAPI (Python) – high-performance API layer  
- PostgreSQL – persistent storage for subscriptions and delivery logs  
- Redis – caching + Celery message broker  
- Celery + Flower – task queue and worker monitoring  
- Docker & Docker Compose – reproducible environment  

### Core Components
- API Service – handles incoming webhooks, signature verification, and subscription management  
- Worker Service – picks jobs from the queue, performs HTTP delivery, manages retries  
- PostgreSQL – durable storage for subscriptions, delivery attempts, and metadata  
- Redis – fast access to subscription secrets and queue backend  

Simple, scalable, and built the way real webhook platforms (Stripe, GitHub, Svix, etc.) operate.  




