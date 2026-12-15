# ForgeIQ – Smart Manufacturing & Quality Control System (Group 3)

ForgeIQ is a manufacturing execution and quality management application built to track production orders, raw material inventory, machine activity, quality inspections, defects, and approved finished goods.

---

## 🛠 Technology Stack
* **Frontend:** React, TypeScript, Tailwind CSS
* **Backend:** NestJS, REST APIs, JWT Authentication
* **Database:** SQL Server, SSMS, Stored Procedures
* **DevOps & CI/CD:** Docker, Docker Compose, GitHub Actions
* **Analytics:** SQL Reporting, Power BI
* **ERP Integration:** SAP PP/QM Process Mapping & Prototype Adapter
* **QA & Testing:** Manual Testing, Postman (API), Jest / Supertest / Playwright

---

## 📁 Repository Folder Structure
Every team member must place their work inside the designated folder below:

| Folder / File | Owner(s) | What Belongs Inside |
| :--- | :--- | :--- |
| `docs/` | QA Lead, SAP Functional, Backend & DB Devs | SRS, System Architecture Diagram, ER Diagram, API Contract, Demo Guide |
| `frontend/` | Frontend & Full Stack Developers | React + TypeScript + Tailwind CSS UI components, pages, and tests |
| `backend/` | Backend & Full Stack Developers | NestJS modules, controllers, services, DTOs, JWT auth, and API tests |
| `database/` | Database Developer | SQL Server schemas, constraints, indexes, stored procedures, and seed scripts |
| `analytics/` | Data Analysts | KPI definitions, validated SQL reporting queries, and `.pbix` Power BI files |
| `sap-integration/` | SAP Functional & SAP Developer | SAP PP/QM process mapping, simulated adapter code, and sample logs |
| `testing/` | QA Lead, QA Team & Oracle SCM Tester | Test plans, test cases, Postman collections, automation scripts, and defect logs |
| `.github/workflows/` | DevOps & Cloud | GitHub Actions CI/CD workflow files |
| `docker-compose.yml` | DevOps & Cloud | Local multi-container setup for Frontend, Backend, and Database |

---

## 🌿 Branching & Collaboration Rules
1. **`main` (Protected):** Contains only tested, demo-ready release code. **Never push directly to `main`.**
2. **`develop` (Integration):** Main integration branch where all completed feature branches merge via Pull Request.
3. **`feature/*` (Department & Task Branches):** All daily work must happen in your assigned branch:
   * `feature/docs` — Documentation, SRS, ERD, Architecture, API Contracts
   * `feature/devops` — Docker, Compose, `.env.example`, GitHub Actions CI/CD
   * `feature/database` — SQL Server scripts, stored procedures, seed data
   * `feature/backend` — NestJS REST APIs, authentication, business logic
   * `feature/frontend` — React screens, TypeScript models, UI integration
   * `feature/sap` — SAP PP/QM mapping and prototype integration
   * `feature/powerbi` — SQL reporting queries and Power BI dashboards
   * `feature/qa-testing` — Test cases, Postman API tests, automation, bug tracking

### Daily Git Workflow for All Contributors
1. Pull the latest changes from `develop` before starting work:
   ```bash
   git checkout develop
   git pull origin develop
   ```
2. Switch to your feature branch and merge `develop` into it:
   ```bash
   git checkout feature/<your-branch>
   git merge develop
   ```
3. Commit small, focused changes with clear messages and push:
   ```bash
   git add .
   git commit -m "Describe your change clearly"
   git push origin feature/<your-branch>
   ```
4. Open a **Pull Request (PR)** on GitHub into `develop` for peer review before merging.

---

## 🔒 Project Guardrails
* **No Secrets in Git:** Never commit `.env` files, passwords, JWT secrets, API tokens, or database connection strings.
* **One Source of Truth:** All agreed field names, endpoints, and requirements live in `docs/`. Update `docs/` before changing shared contracts.
* **No Direct DB Access from UI:** The React frontend must only communicate with SQL Server through NestJS REST APIs.
* **Honest Integration Labeling:** Clearly label simulated SAP or sample machine data in the UI, code, and presentation.
