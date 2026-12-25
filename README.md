## tonjunli

**Software Development Engineer in Test (SDET)** · Quality Engineering & Test Infrastructure

Focused on building reliable, maintainable test automation systems across API, UI, and database layers, with an emphasis on deterministic execution, parallel isolation, and CI/CD quality gates.

---

### Core Focus

- **Hybrid Test Architecture** — End-to-end verification combining REST APIs, browser UI automation, and direct database state assertions.
- **Concurrency & Isolation** — Parallel test execution with `pytest-xdist`, per-worker session/auth isolation (`storage_state`), and deterministic fixtures.
- **Fault Injection & Resilience** — Network interception (`page.route()`) to validate error handling, degraded states, and edge cases.
- **CI/CD & Observability** — Containerized test environments with Docker Compose, automated GitHub Actions pipelines, and structured Allure reporting.

---

### Tech Stack

| Domain | Tools & Technologies |
| :--- | :--- |
| **Languages** | Python, SQL, Shell |
| **Test Frameworks** | Pytest, Playwright, pytest-xdist, Allure |
| **API & Data** | REST API, OAuth2, Requests, MySQL (PyMySQL) |
| **DevOps & CI/CD** | Docker, Docker Compose, GitHub Actions, Git, Linux |

---

### Featured Project

#### [`openemr-hybrid-test-framework`](https://github.com/naohuaf/openemr-hybrid-test-framework)
Production-oriented hybrid automation framework targeting OpenEMR:
- **3-Way Consistency Verification**: Validates business flows across OAuth2/REST API, Playwright UI, and PyMySQL database state.
- **Parallel-Safe Execution**: Per-worker `storage_state` isolation under `pytest-xdist` to eliminate cross-test flakiness.
- **Fault Injection**: Deterministic API error & latency simulation via Playwright `page.route()`.
- **Continuous Delivery**: Reproducible Docker Compose environment, GitHub Actions workflow, and Allure test reporting.
