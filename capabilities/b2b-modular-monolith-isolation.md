# Multi-Tenant B2B Modular Monolith & 3-Layer PostgreSQL Isolation

[← All Capabilities](./README.md) · [← Back to Profile](../README.md)

## Overview

I build and maintain production modules in multi-portal B2B platforms where strict tenant isolation, transactional integrity, and high-volume asynchronous processing must coexist on a shared infrastructure footprint — without falling into premature microservices overhead.

```mermaid
flowchart TD
    Portals["Multi-Portal Frontend Monorepo\nReact · TypeScript · Turborepo · Vite"] --> Monolith["14-Module Laravel Modular Monolith\nPublic API · Query/Action Split · Fail-Closed Guard"]

    subgraph Data["3-Layer PostgreSQL Isolation"]
        direction LR
        Schema["Schema-per-Tenant"]
        Roles["Portal-Scoped\nDB Roles"]
        RLS["FORCE RLS &\nSession Verification"]
    end

    Monolith --> Data

    subgraph Async["Workload-Isolated Async Pipelines"]
        direction LR
        FastLane["Fast SQS Lane\nMail & Outbox Relay"]
        HeavyLane["High-Memory SQS Lane\nPDF Render / Merge + DLQ"]
    end

    Monolith --> FastLane
    Monolith --> HeavyLane
    FastLane --> Sync["Cross-Tenant Outbox / Inbox &\nRead Projections · Immutable S3 Docs"]
```

---

## Key Architectural Patterns

- **Risk-Tiered Modular Monolith:** Organized into **14 domain modules** with explicit **Query / Action** read-write separation and strict cross-module communication through Public APIs only. Pure domain models are applied selectively to high-invariant domains (contracts, billing) to avoid over-engineering.
- **3-Layer PostgreSQL Tenant Isolation:** Combines **schema-per-tenant**, DB roles separated by portal group, and **`FORCE RLS`**. Every HTTP and queued Job entrypoint runs a **fail-closed guard** verifying `search_path` and session variables (accepting connect-per-request until isolation test coverage proves safe pooling).
- **Safe Cross-Tenant B2B Synchronization:** Direct cross-schema writes are prohibited; partner data flows through an asynchronous **Outbox / Inbox** pipeline and read projections, with finalized electronic documents stored immutably in **Amazon S3**.
- **Load × Latency Queue Isolation:** A single Docker image runs API, Worker, and Scheduler processes on **AWS ECS Fargate** with **SQS, S3, RDS, Valkey/Redis, and WebSockets** — splitting queues into a fast lane (notifications/relays) and a dedicated high-memory lane (month-end PDF rendering/merging) backed by idempotent jobs and **DLQs**.
- **Frontend Monorepo:** Independent portals built in **Turborepo** sharing UI components, typed API clients, and state management (**React, TypeScript, Vite, TanStack Query, Zustand, Tailwind CSS, Vitest**).

---

## Core Technologies & Quality Guardrails

| Layer | Technologies |
| :--- | :--- |
| **Backend & Static Analysis** | PHP, Laravel, Deptrac (module boundary checks), PHPStan, PHPUnit |
| **Data, Cache & Messaging** | PostgreSQL (`FORCE RLS`), Valkey / Redis, Amazon SQS (+ DLQ), WebSockets |
| **Frontend Monorepo** | TypeScript, React, React Router, TanStack Query, Zustand, Ant Design, Tailwind CSS, Vite, Turborepo, Vitest |
| **Cloud & Runtime** | Docker, AWS ECS Fargate, Amazon RDS, Amazon S3, CloudFront |

---

## Engineering Impact

- Converts potential cross-tenant isolation bugs into immediate **fail-closed rejections**.
- Decouples heavy end-of-period PDF batch processing from interactive portal latency.
- Preserves long-term delivery velocity via CI-enforced module boundaries (**Deptrac / PHPStan**).

---

[← All Capabilities](./README.md) · [← Back to Profile](../README.md)
