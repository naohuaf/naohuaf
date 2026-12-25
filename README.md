## tonjunli

**Software Development Engineer in Test (SDET)** · 测试开发工程师  
Quality Engineering · Test Automation · CI/CD Infrastructure

Focused on building reliable, maintainable test automation systems across API, UI, and database layers, with an emphasis on deterministic execution, parallel isolation, and CI/CD quality gates.  
专注于构建高可靠、可维护的 API / UI / DB 全链路自动化测试体系，聚焦执行稳定性治理、多进程并发隔离与 CI/CD 质量门禁建设。

---

### Core Focus · 核心方向

- **Hybrid Test Architecture · 混合自动化架构**  
  End-to-end verification combining REST APIs, browser UI automation, and direct database state assertions.  
  融合接口、UI 与数据库三端断言，实现业务链路与数据一致性闭环校验。
- **Concurrency & Isolation · 并发执行与隔离**  
  Parallel test execution with `pytest-xdist`, per-worker session/auth isolation (`storage_state`), and deterministic fixtures.  
  基于 `pytest-xdist` 与按 Worker 隔离的 `storage_state` 会话机制，消除并发串扰与用例不稳定问题。
- **Fault Injection & Resilience · 故障注入与容错验证**  
  Network interception (`page.route()`) to validate error handling, degraded states, and edge cases.  
  利用 Playwright 网络拦截能力模拟异常响应与弱网场景，验证系统降级与容错表现。
- **CI/CD & Observability · 持续集成与可观测性**  
  Containerized test environments with Docker Compose, automated GitHub Actions pipelines, and structured Allure reporting.  
  基于 Docker Compose 构建可复现测试环境，结合 GitHub Actions 与 Allure 实现质量报告自动化输出。

---

### Tech Stack · 技术栈

| Domain · 领域 | Tools & Technologies · 技术栈 |
| :--- | :--- |
| **Languages · 编程语言** | Python, SQL, Shell |
| **Test Frameworks · 测试框架** | Pytest, Playwright, pytest-xdist, Allure |
| **API & Data · 接口与数据** | REST API, OAuth2, Requests, MySQL (PyMySQL) |
| **DevOps & CI/CD · 工程与流水线** | Docker, Docker Compose, GitHub Actions, Git, Linux |

---

### Featured Project · 代表项目

#### [`openemr-hybrid-test-framework`](https://github.com/naohuaf/openemr-hybrid-test-framework)
Production-oriented hybrid automation framework targeting OpenEMR / 面向 OpenEMR 的生产级混合自动化测试框架：
- **3-Way Consistency Verification · 三端一致性校验**：打通 OAuth2/REST API、Playwright UI 与 PyMySQL 数据库状态校验。
- **Parallel-Safe Execution · 并发安全执行**：`pytest-xdist` 下按 Worker 隔离 `storage_state`，保障多进程稳定运行。
- **Fault Injection · 确定性故障注入**：通过 `page.route()` 精准注入接口错误与延迟，覆盖关键异常分支。
- **Continuous Delivery · 持续交付闭环**：集成 Docker Compose 环境编排、GitHub Actions 流水线与 Allure 可视化报告。
