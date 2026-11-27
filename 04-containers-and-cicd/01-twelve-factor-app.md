# The Twelve-Factor App Methodology

The **Twelve-Factor App** is a foundational methodology for building modern, portable, scalable, and resilient **SaaS / Cloud-Native** applications. For DevOps and Backend engineers, these principles bridge the gap between application code and automated infrastructure (Containers, CI/CD, and Kubernetes).

---

### 📋 Summary of the 12 Factors

| # | Factor | Core Principle | DevOps & Cloud-Native Practice |
| :--- | :--- | :--- | :--- |
| **I** | **Codebase** | One codebase tracked in revision control, many deploys. | Single Git repository per microservice/app; environment differences (dev, staging, prod) are handled via configuration, never separate branches. |
| **II** | **Dependencies** | Explicitly declare and isolate dependencies. | Never rely on implicit system-wide packages. Use manifest files (`pom.xml`, `requirements.txt`, `package.json`) and isolate runtime environments with Docker. |
| **III** | **Config** | Store config in the environment. | Keep credentials, DB URLs, and API keys out of source code. Inject them via **Environment Variables** (`ENV`), `.env` files, or Kubernetes ConfigMaps/Secrets. |
| **IV** | **Backing Services** | Treat backing services as attached resources. | Databases (`PostgreSQL`), message brokers (`RabbitMQ`), and caches (`Redis`) are accessed via URL/credentials and can be swapped without code changes. |
| **V** | **Build, Release, Run** | Strictly separate build and run stages. | **Build:** compile code/build Docker image -> **Release:** combine build + env config -> **Run:** execute the app in the target environment (immutable releases). |
| **VI** | **Processes** | Execute the app as one or more stateless processes. | Processes must be **stateless** and share-nothing. Any persistent state or session data must live in an external backing service (DB or Redis), not local disk/RAM. |
| **VII** | **Port Binding** | Export services via port binding. | The app is self-contained and exposes itself by binding to a port (e.g., Spring Boot embedded Tomcat on `:8080`), rather than relying on runtime injection into an external webserver. |
| **VIII** | **Concurrency** | Scale out via the process model. | Scale horizontally by running multiple lightweight process/container replicas across nodes rather than only scaling vertically on a single large server. |
| **IX** | **Disposability** | Maximize robustness with fast startup and graceful shutdown. | Containers/processes must start quickly and shut down cleanly upon receiving `SIGTERM` (finishing in-flight HTTP requests or returning queue messages). |
| **X** | **Dev/Prod Parity** | Keep development, staging, and production as similar as possible. | Minimize the gap in time, personnel, and tools. Run identical backing services locally using **Docker Compose** instead of substituting PostgreSQL with H2/SQLite. |
| **XI** | **Logs** | Treat logs as event streams. | Apps should never manage log file rotation on disk; write unbuffered event streams directly to `stdout` / `stderr` for log aggregators (ELK, Loki, CloudWatch). |
| **XII** | **Admin Processes** | Run admin/management tasks as one-off processes. | Database migrations, console inspections, and cleanup scripts must run as isolated one-off containers/jobs using the exact same release codebase and config. |

---

### 🔗 Quick Mental Grouping for Interviews & Architecture

* **Code & Dependencies (I, II, V):** Git single source of truth + explicit manifests + immutable CI/CD pipelines.
* **Configuration & State (III, IV, VI, X):** 100% stateless containers + externalized environment variables + identical backing services across environments.
* **Runtime & Operations (VII, VIII, IX, XI, XII):** Self-contained ports + horizontal scaling + `SIGTERM` graceful shutdown + `stdout` logging.
