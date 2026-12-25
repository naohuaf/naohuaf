## tonjunli

**QA & Test Automation Intern** · 软件测试 / 测试开发实习生  
API & UI Automation · Python · Pytest · Playwright

Building hands-on test automation projects across API, UI, and database layers while learning engineering practices in test stability and CI/CD.  
目前专注于接口、UI 与数据库自动化测试实践，持续学习测试稳定性优化与 CI/CD 工程化落地。

---

### What I Practice · 实践方向

- **API + UI + DB Testing · 混合自动化测试**  
  Combining REST APIs, Playwright UI automation, and MySQL assertions to verify end-to-end business flows and data consistency.  
  结合接口、Playwright UI 与数据库断言，验证核心业务链路与数据一致性。
- **Parallel Execution & Isolation · 并发执行与会话隔离**  
  Practicing parallel test runs with `pytest-xdist` and per-worker `storage_state` isolation to reduce test flakiness.  
  基于 `pytest-xdist` 与按 Worker 隔离的 `storage_state` 会话机制，减少并发执行时的用例串扰。
- **Network Interception & Edge Cases · 异常与边界场景测试**  
  Using Playwright `page.route()` to simulate API errors and latency for frontend/backend resilience checks.  
  使用 Playwright 网络拦截模拟接口异常与延迟，覆盖常见异常与边界场景。
- **CI/CD & Test Reporting · 持续集成与测试报告**  
  Running containerized test suites with Docker Compose, GitHub Actions, and Allure reports.  
  结合 Docker Compose、GitHub Actions 与 Allure，实现测试环境的快速复现与报告自动生成。

---

### Tech Stack · 技术栈

| Domain · 领域 | Tools & Technologies · 技术栈 |
| :--- | :--- |
| **Languages · 编程语言** | Python, SQL, Shell |
| **Test Frameworks · 测试框架** | Pytest, Playwright, pytest-xdist, Allure |
| **API & Data · 接口与数据** | REST API, OAuth2, Requests, MySQL (PyMySQL) |
| **Tools & CI/CD · 工具与流水线** | Docker, Docker Compose, GitHub Actions, Git, Linux |

---

### Featured Project · 实践项目

#### [`openemr-hybrid-test-framework`](https://github.com/naohuaf/openemr-hybrid-test-framework)
Hybrid automation test framework practice targeting OpenEMR / 面向 OpenEMR 的混合自动化测试框架实践：
- **3-Way Verification · 三端联合校验**：打通 OAuth2/REST API、Playwright UI 与 PyMySQL 数据库状态核对。
- **Parallel Isolation · 并发隔离**：`pytest-xdist` 下按 Worker 隔离 `storage_state`，提升多进程运行稳定性。
- **Fault Simulation · 异常场景模拟**：通过 `page.route()` 注入接口错误与延迟，验证异常分支处理。
- **CI/CD Workflow · 自动化流水线**：集成 Docker Compose 环境编排、GitHub Actions 自动运行与 Allure 报告输出。
