# Cloud Infrastructure, IaC & DevOps Automation

[← All Capabilities](./README.md) · [← Back to Profile](../README.md)

## Overview

I design reproducible cloud environments and automated delivery pipelines so engineering teams can ship from local development to production reliably — with infrastructure version-controlled alongside application code.

```mermaid
flowchart TD
    Code["Git Repository"] --> CI["CI/CD Pipelines\nGitHub Actions · Jenkins"]

    subgraph Pipeline["Build & Provision"]
        direction LR
        Quality["Lint · Typecheck\nUnit Tests"]
        Docker["Multi-Stage Docker &\nGPU Images"]
        TF["Terraform IaC\nAWS · Azure · GCP"]
    end

    CI --> Quality
    Quality --> Docker
    Quality --> TF

    Docker --> Runtime["Kubernetes & Compose Clusters\nNginx Reverse Proxy"]
    TF --> Runtime
    Runtime --> Apps["Web · APIs · Async Workers · GPU Services"]
```

---

## What I Can Build

- **Modular Multi-Cloud IaC (`terraform-sample v2.0.0`):** 24 reusable **Terraform (HCL)** modules (**15 AWS + 9 Azure**) structured across isolated `staging` and `production` state roots, backed by **10 native mock-provider `terraform test` suites**, **TFLint (AWS + Azure rulesets)**, and **Trivy** CI security gates.
- **Containerized Multi-Service Stacks:** Optimized multi-stage **Docker** images and composable **Docker Compose** setups covering local dev, mail/broker emulators, production services, and **GPU-accelerated** AI workloads.
- **Orchestration & Traffic Routing:** **Kubernetes** workload deployments, **Nginx** reverse-proxy/TLS configuration, static asset optimization, and shared database service setups.
- **CI/CD & Developer Experience:** End-to-end **GitHub Actions** workflows and **Jenkins** (`Jenkinsfile`) pipelines paired with clean `Makefile` targets and pre-commit hooks.

---

## Core Technologies & Tooling

| Domain | Technologies |
| :--- | :--- |
| **IaC & Cloud** | Terraform (HCL), AWS, Azure, Google Cloud Platform (GCP) |
| **Containers & Orchestration** | Docker, Docker Compose (including GPU profiles), Kubernetes |
| **CI/CD & Automation** | GitHub Actions, Jenkins, Bash, Make, `pre-commit` |
| **Networking & OS** | Nginx, Linux (Debian/Ubuntu), Git |

---

## Engineering Standards

- **Environment Parity:** Reproducible local stacks so bugs reproduce identically across developer laptops, CI runners, and staging.
- **Zero-Secret-in-Git Discipline:** Strict `.env.example` / `backend.example.hcl` templates and secret injection via CI/cloud vaults.
- **Composable Modules:** Small, single-responsibility IaC modules and Dockerfiles that teams can audit and evolve safely.

---

[← All Capabilities](./README.md) · [← Back to Profile](../README.md)
