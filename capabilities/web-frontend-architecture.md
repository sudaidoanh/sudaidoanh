# Frontend & Web Architecture

[← All Capabilities](./README.md) · [← Back to Profile](../README.md)

## Overview

I build maintainable, high-throughput web frontends — from multi-portal B2B Turborepo monorepos and high-density operational dashboards to SSR/SEO-ready Next.js applications backed by typed API contracts and predictable delivery infrastructure.

```mermaid
flowchart TD
    API["Typed Backend APIs & WebSocket Streams"]

    subgraph Monorepo["Turborepo Frontend Workspace"]
        direction LR
        Portals["React + Vite Portals\nPartner & Operator Apps"]
        NextApp["Next.js Apps\nApp Router · SSR"]
        Shared["Shared Packages\nUI · API Client · State"]
        Shared --> Portals
        Shared --> NextApp
    end

    API --> Shared

    Monorepo --> QA["TypeScript · Vitest\nBoundary & UI-Drift Checks"]
    QA --> Edge["CloudFront / Nginx\nImmutable Asset Delivery"]
```

---

## What I Can Build

- **Multi-Portal Frontend Monorepos:** Independent React + Vite applications inside a Turborepo workspace sharing reusable UI primitives, typed API clients, and clean authentication boundaries across customer and admin portals.
- **Modern Next.js Web Applications:** Fast, SEO-ready full-stack web apps built with Next.js App Router, accessible Tailwind CSS / Ant Design / Radix UI component systems, and type-safe forms.
- **Predictable State & Real-Time UIs:** Clean separation between server cache (**TanStack Query**), minimal client UI state (**Zustand**), and live WebSocket dashboard streams for operational visibility.
- **Frontend Delivery Infrastructure:** Immutable hashed builds behind **CloudFront** or **Nginx** with strict cache headers, environment-isolated configs, and automated CI quality gates.

---

## Core Technologies & Tooling

| Layer | Technologies |
| :--- | :--- |
| **Web Core** | TypeScript, React, Next.js, Vite, Turborepo |
| **UI Systems** | Tailwind CSS, Ant Design, Radix UI |
| **Data & State** | TanStack Query, Zustand, React Hook Form, Zod / OpenAPI typed clients |
| **Testing & Guardrails** | Vitest, ESLint, Prettier, Husky, `lint-staged`, feature-boundary checks |

---

## Engineering Standards

- **Strict State Separation:** Server cache lives in TanStack Query keyed by tenant/portal scope; global stores stay minimal for UI state only.
- **Performance Verification:** Bundle analysis and stress testing for data-heavy operational views before release.
- **End-to-End Type Safety:** Strict TypeScript compilation (`tsc --noEmit`) and Vitest suites wired directly into CI pipelines.

---

[← All Capabilities](./README.md) · [← Back to Profile](../README.md)
