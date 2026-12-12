<div align="center">
  <img src="./assets/profile-header.svg" alt="Semyon Komyagin — Principal Software Test Automation Engineer, focused on software development and business value" width="100%" />
</div>

## About

I'm a **Software Engineer and Principal Software Test Automation Engineer**. **Software development is my primary focus**, and quality engineering is the foundation I build on: I would rather prove a system works than assume it does.

At work, **business value always comes first**. I build test automation with Java 21, Spring, JUnit, Selenide, and Rest Assured. In my own projects I go past the test layer into the system itself — services, queues, databases, deployment — with Java 25, Spring Boot, Kafka, ClickHouse, Python, and Playwright.

## What I'm building

Three things, all public, each with the reasoning written down in the repository:

- **[simplepay-ledger](https://github.com/komyagin/simplepay-ledger)** — a small multi-service money-transfer system: idempotent transfers, optimistic locking on balances, an outbox relay, analytics through Kafka into ClickHouse. Every test was checked by deleting the thing it claims to protect.
- **[flaky-hound](https://github.com/komyagin/flaky-hound)** — a Python CLI that reads a history of JUnit and Allure reports and separates flaky tests from broken, regressed, and merely slow ones. Deterministic rules, a labelled eval set in CI, no model in the loop.
- **[TestJobs](https://github.com/komyagin/TestJobs)** — the teacher side of a QA automation bootcamp: students submit homework as pull requests, per-homework Maven profiles run the checks, and an Allure report is published per student.

## Home lab

Most of my personal engineering runs on a small cluster at home, because a project that only ever works on your laptop teaches you half of it.

| Piece | What it does |
| --- | --- |
| **GitLab CE** | CI for the private development fork: the same tests as on GitHub Actions, images to a local registry, deploy, wait for rollout, then Playwright against the live stack |
| **k3s — 1 master + 2 workers** | Where the services actually run: Traefik ingress, deployments, probes, resource limits |
| **ArgoCD** | GitOps — `k8s/` on `main` is the source of truth, and `kubectl apply` is only for the bootstrap |
| **Monitoring** | kube-prometheus-stack and Grafana; services expose `/actuator/prometheus` plus a `ServiceMonitor`, and dashboards arrive from a ConfigMap |

## What I bring

- **Business value first** — meaningful outcomes before tools, frameworks, and technical novelty.
- **Verification by default** — a test nobody has seen fail is a guess. I would rather have fewer checks and know exactly what each one protects.
- **Systems, not snippets** — the interesting failures live between services, in migrations, in what happens when the cache is down.
- **Teaching** — running a bootcamp's checking pipeline and training students is the best forcing function for explaining your own reasoning.

## Impact & leadership

- **EPAM Impact** — received the EPAM Impact award for my work at EPAM.
- **TOP-1000** — received a TOP-1000 award at my current workplace.
- **Tech Orda, Kazakhstan** — led test automation training for students at EPAM through the Tech Orda program in Kazakhstan.

## Technology

| Context | Tools and technologies |
| --- | --- |
| **At work** | Java 21, Spring, JUnit, Selenide, Rest Assured |
| **Personal projects** | Java 25, Spring Boot 4, Gradle, Kafka, ClickHouse, PostgreSQL, Redis, Python, Playwright |
| **Home lab** | k3s, GitLab CI, ArgoCD, Prometheus + Grafana, Docker, Traefik |
| **Quality engineering** | TestNG, Selenide, REST Assured, Playwright, Cucumber, Allure |

## Selected public projects

| Project | Description |
| --- | --- |
| [**simplepay-ledger**](https://github.com/komyagin/simplepay-ledger) | Multi-service money-transfer system (Spring Boot 4, Kafka, ClickHouse, k3s, ArgoCD) — the one deployed in my home lab. |
| [**flaky-hound**](https://github.com/komyagin/flaky-hound) | Tells a flaky test from a broken one, from a history of JUnit and Allure reports. |
| [**TestJobs**](https://github.com/komyagin/TestJobs) | The teacher side of that bootcamp: homework arrives as pull requests, checks and Allure reports run per student. |
| [**natours**](https://github.com/komyagin/natours) | Node.js/Express travel app — MongoDB, Stripe, JWT auth, covered by unit and end-to-end tests on CI. |
| [**webapp**](https://github.com/komyagin/webapp) | CRUD web application from the Java test-automation bootcamp, kept as a practice target for UI tests. |
| [**SemyonKomyagin**](https://github.com/komyagin/SemyonKomyagin) | My own homework from the same course, written as a student — nine assignments, from TestNG basics to a small framework with BDD and API layers. |
| [**kindleExport**](https://github.com/komyagin/kindleExport) | Java utility for exporting vocabulary from the Kindle Vocabulary Builder database. |

## Let's connect

I'm glad to discuss test automation, backend systems, running things on a small cluster, and teaching QA.

**[LinkedIn](https://linkedin.com/in/semyon-komyagin) · [Personal website](https://komyagin.github.io)**
