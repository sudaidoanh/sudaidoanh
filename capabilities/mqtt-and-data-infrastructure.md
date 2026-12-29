# MQTT Broker & IoT Telemetry Infrastructure

[← All Capabilities](./README.md) · [← Back to Profile](../README.md)

## Overview

I provision and operate the cloud-side messaging and backend infrastructure that connects field IoT devices to web platforms — focusing on TLS/ACL-hardened MQTT brokers, multi-tenant topic isolation, resilient backend ingestion workers, and real-time WebSocket dashboard fan-out.

```mermaid
flowchart TD
    Devices["Field IoT Devices\n(Upstream Device Fleet)"] -->|"TLS · Per-Tenant ACL"| Broker["MQTT Broker Infrastructure\nMosquitto · Partitioned Topics · LWT"]

    subgraph Ingestion["Backend Ingestion & Processing"]
        direction LR
        Consumer["Telemetry Consumer Workers\nValidation & Deduplication"]
        Cache[("Valkey / Redis\nHot State & Pub/Sub")]
        DB[("PostgreSQL\nBatched Telemetry Store")]
        Consumer --> Cache
        Consumer --> DB
    end

    Broker --> Consumer

    subgraph Delivery["Live Web & Alerts"]
        direction LR
        WS["WebSocket Channels\nDjango Channels"]
        Async["Celery Alert &\nReport Workers"]
        UI["Next.js / React\nOperational Dashboards"]
        WS --> UI
    end

    Cache --> WS
    Consumer --> Async
```

---

## What I Can Build

- **Hardened MQTT Broker Infrastructure:** Containerized Mosquitto/MQTT broker deployments with TLS termination, per-tenant authentication, strict topic ACLs, and Last Will & Testament (LWT) presence tracking.
- **Multi-Tenant Topic Partitioning:** Clean namespace isolation (`tenants/<tenant_id>/devices/<device_id>/telemetry|status|commands`) preventing cross-tenant publish or subscribe leakage.
- **Decoupled Backend Telemetry Ingestion:** High-throughput consumer services performing payload schema validation, retry deduplication, hot-state caching in Redis, and batched persistence in PostgreSQL.
- **Real-Time Web Dashboard Fan-Out:** Publishing live device updates over Redis Pub/Sub and WebSockets into Next.js/React dashboards while offloading threshold alerts and reports to Celery workers.

---

## Core Technologies & Protocols

| Layer | Technologies |
| :--- | :--- |
| **Messaging Infrastructure** | MQTT Broker (Mosquitto), TLS, Topic ACLs, LWT |
| **Backend Ingestion** | Python (Django, Celery, Pydantic), `paho-mqtt`, WebSockets |
| **Storage & Streaming** | PostgreSQL, Valkey / Redis (Hot Cache & Pub/Sub) |
| **Deployment & Operations** | Docker, Nginx, AWS ECS/EC2, structured observability & health checks |

---

## Engineering Standards

- **Reconnect-Storm Safety:** Idempotent ingestion and decoupled queue buffering absorb sudden fleet reconnect bursts without overloading primary relational tables.
- **Zero Cross-Tenant Broker Leakage:** Every device credential is scoped strictly via broker ACLs to its own tenant namespace.
- **Repeatable Containerized Ops:** Broker configs, TLS renewal, and ingestion workers are version-controlled and packaged cleanly with Docker and Nginx.

---

[← All Capabilities](./README.md) · [← Back to Profile](../README.md)
