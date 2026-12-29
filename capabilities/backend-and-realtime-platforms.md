# Backend & Real-Time Platforms

[← All Capabilities](./README.md) · [← Back to Profile](../README.md)

## Overview

I design and deliver production backend systems ranging from multi-tenant enterprise B2B platforms and operational APIs to real-time event-driven services. My focus is on clear domain boundaries, predictable performance under load, strict security defaults, and maintainable operations.

```mermaid
flowchart TD
    Clients["Web Portals & Partner API Clients"] --> Proxy["Nginx / ALB Reverse Proxy"]
    Proxy --> API["REST & WebSocket APIs\nLaravel · Django · FastAPI · Node.js"]

    subgraph DataLayer["Data & Messaging"]
        direction LR
        DB[("PostgreSQL · MySQL\nMongoDB")]
        Cache[("Valkey / Redis Cache\n& Pub/Sub")]
        Queue["Task Broker\nSQS · Redis · RabbitMQ"]
    end

    API --> DB
    API --> Cache
    API --> Queue

    Queue --> Workers["Async Workers & Schedulers\nCelery · Laravel Queue · Beat"]
    Workers --> Outputs["PDF / Excel Exports &\nReal-Time Notifications"]
```

---

## What I Can Build

- **Multi-Tenant SaaS & Operations Backends:** Tenant-aware data isolation, modular domain apps, fine-grained RBAC, and clean REST API contracts documented via OpenAPI/Swagger.
- **Distributed Background Processing:** Reliable asynchronous job execution, periodic task scheduling, retries, dead-letter handling, and worker observability.
- **Real-Time Communication Layers:** Bidirectional WebSockets, server-push event streams, and pub/sub fan-out for live dashboards, notifications, and device updates.
- **Authentication & Security Hardening:** Stateless JWT auth with refresh rotation, TOTP-based 2FA, OAuth/social identity integration, brute-force lockouts, and field-level payload encryption.
- **Business Reporting & Data Workflows:** High-throughput document generation (PDF, Excel/XLSX), complex query filtering, and structured JSON logging for auditability.

---

## Core Technologies & Patterns

| Layer | Technologies |
| :--- | :--- |
| **Frameworks** | PHP (Laravel), Python (Django, Django REST Framework, FastAPI, Channels), Node.js (Express) |
| **Async & Real-Time** | Celery, Celery Beat, Flower, AWS SQS (DLQ), Daphne / WebSockets, Valkey / Redis Pub/Sub, RabbitMQ |
| **Data & Caching** | PostgreSQL (`FORCE RLS`, `schema-per-tenant`), MySQL, MongoDB, Valkey / Redis |
| **API & Security** | OpenAPI (`drf-spectacular`), SimpleJWT, OAuth2, TOTP (`pyotp`), `cryptography` |
| **Static Quality & Runtimes** | Deptrac, PHPStan, PHPUnit, Gunicorn, Gevent, Daphne |

---

## Engineering Standards

- **Contract-First APIs:** Auto-generated OpenAPI schemas and contract validation between backend and frontend teams.
- **Production Observability:** Structured JSON logs, health/readiness endpoints, and clean environment configuration isolation.
- **Automated Quality Gates:** Unit & integration test suites, static boundary checks, and reproducible containerized development stacks.

---

[← All Capabilities](./README.md) · [← Back to Profile](../README.md)
