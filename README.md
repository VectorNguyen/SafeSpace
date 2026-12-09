<div align="center">

# 📦 SafeSpace

### *Self-Storage Facility Rental & Management System (SSFRMS)*

**An enterprise-grade full-stack platform for renting and operating self-storage units end-to-end — from live interactive unit maps, timed payment holds, and PayOS webhooks to QR/PIN smart door access, Vietnamese PDF contracts, renewals, inspections, and deposit refunds across 12 facilities and 5 user roles.**

[![Live Demo](https://img.shields.io/badge/Try_Live_Demo-GitHub_Pages-0EA5E9?style=for-the-badge&logo=githubpages&logoColor=white)](https://vectornguyen.github.io/SafeSpace/)
[![.NET 10](https://img.shields.io/badge/.NET-10_Minimal_API-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com)
[![React 19](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)
[![Vite 8](https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev)
[![SQL Server](https://img.shields.io/badge/SQL_Server-25_Tables-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/sql-server)
[![Docker](https://img.shields.io/badge/Docker-Compose_+_Caddy-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com)
[![CI/CD](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)](.github/workflows/ci.yml)

[**Live Demo**](https://vectornguyen.github.io/SafeSpace/) · [The problem](#-the-problem) · [Screenshots](#-interface-preview) · [Features by role](#-features-by-role) · [My role](#-my-role-and-how-it-was-built) · [Engineering highlights](#-key-engineering-highlights) · [Architecture](#-system-architecture) · [Run it locally](#-getting-started) · [Demo accounts](#-demo-accounts)

</div>

---

## 💡 The problem

A self-storage business with many sites has to keep a lot of moving parts in step: which units are free on which dates, who has reserved what and for how long, whether a payment really arrived, who may open which door and until when, and what happens when a customer extends, returns late or moves out with damage. Done with spreadsheets, phone calls and paper contracts, units get double-booked, deposits are refunded inconsistently, and nobody can see the whole picture.

**SafeSpace puts the whole rental lifecycle in one system**, with a separate portal for each of the five people involved: the customer, facility staff, the facility manager, the operations manager and the system admin.

---

## 📖 About

**SafeSpace** was engineered as a capstone team project at **FPT University** (Sep – Nov 2026) and defended before the university's evaluation council.
- The original team repository (with full sprint issues & pull requests) lives at [`ryocoding13/SSFRMS`](https://github.com/ryocoding13/SSFRMS).
- This repository preserves the full commit history of the completed capstone project.

| Metric | Scope |
|---|---|
| **Facilities & Roles** | **12 facilities** across Ho Chi Minh City & neighboring areas · **5 strictly scoped roles** |
| **Domain Data Model** | **25 SQL Server tables** modeled via EF Core + idempotent `DbSeeder` |
| **Backend Automation** | **6 background workers** (PayOS reconciliation, cash hold & renewal expiry, overdue escalation, emails, workflows) |
| **Automated Verification** | **50 backend unit test files** + **8 API integration test files** (xUnit) + **30+ frontend test suites** & Playwright E2E |

---

## 🖼️ Interface Preview

> Try the interactive frontend directly at **[vectornguyen.github.io/SafeSpace](https://vectornguyen.github.io/SafeSpace/)** *(standalone browser demo with sample data — no backend or real payments required)*.

<table>
  <tr>
    <td width="33%" align="center">
      <b>Landing &amp; Quick Search</b><br/>
      <img src="docs/screenshots/home.png" width="100%" alt="SafeSpace Home & Quick Search" />
    </td>
    <td width="33%" align="center">
      <b>Interactive Leaflet Map (12 Facilities)</b><br/>
      <img src="docs/screenshots/leaflet-map.png" width="100%" alt="SafeSpace Interactive Leaflet Map" />
    </td>
    <td width="33%" align="center">
      <b>Live Unit Status Map (K01–K12)</b><br/>
      <img src="docs/screenshots/unit-status-map.png" width="100%" alt="SafeSpace Live Unit Status Map" />
    </td>
  </tr>
  <tr>
    <td width="33%" align="center">
      <b>12 Facilities Directory &amp; Filters</b><br/>
      <img src="docs/screenshots/facilities-map.png" width="100%" alt="SafeSpace Facilities Directory" />
    </td>
    <td width="33%" align="center">
      <b>Facility Detail &amp; Live Pricing</b><br/>
      <img src="docs/screenshots/unit-grid.png" width="100%" alt="SafeSpace Facility Detail & Booking" />
    </td>
    <td width="33%" align="center">
      <b>Customer Portal (Contracts &amp; QR Access)</b><br/>
      <img src="docs/screenshots/customer-portal.png" width="100%" alt="SafeSpace Customer Portal" />
    </td>
  </tr>
  <tr>
    <td width="33%" align="center">
      <b>Facility Staff Daily Task Board</b><br/>
      <img src="docs/screenshots/staff-portal.png" width="100%" alt="SafeSpace Staff Portal" />
    </td>
    <td width="33%" align="center">
      <b>Admin Demo Tools (Scanner, Pricing, Logs)</b><br/>
      <img src="docs/screenshots/admin-demo-tools.png" width="100%" alt="SafeSpace Admin Demo Tools" />
    </td>
    <td width="33%" align="center">
      <b>Smart Door QR / PIN Simulator</b><br/>
      <img src="docs/screenshots/door-demo.png" width="100%" alt="SafeSpace Smart Door Simulator" />
    </td>
  </tr>
</table>

---

## 🔄 End-to-End Rental Lifecycle

```mermaid
flowchart LR
  A["1. Browse 12 Facilities\n(Leaflet Map & Live Unit Grid)"] --> B["2. Reserve & Hold Unit\n(15m Online / 24h Counter)"]
  B --> C["3. PayOS QR Webhook\nor Counter Cash Collection"]
  C --> D["4. QuestPDF Contract\n+ MailKit Email Delivery"]
  D --> E["5. Staff Handover\n(Unit -> OCCUPIED, Contract -> ACTIVE)"]
  E --> F["6. QR / PIN Smart Door\n(Valid During Rental Window)"]
  F --> G{"End of Term?"}
  G -->|"Extend"| H["Renewal Approval\n& Optional Unit Move"]
  G -->|"Return"| I["Return Inspection\n+ Photo Evidence"]
  I --> J["Manager Settlement\n& Deposit Refund"]
```

---

## ✨ Features by Role

| Role | Portal Scope & Capabilities |
|---|---|
| **👤 Customer** | Explore all 12 facilities on an interactive **Leaflet** map; inspect live unit availability by start date; book units for **1–99 months**; pay online via **PayOS** or at the counter; unlock doors with time-bound **QR / PIN credentials**; download Vietnamese **PDF contracts**; request renewals, book return appointments, and submit contract-linked support tickets. |
| **🧑‍🔧 Facility Staff** | Dedicated daily task board for scheduled check-ins, returns, and support requests; collect counter payments; execute formal unit handovers; perform physical **return inspections with photo evidence**; log and resolve on-site facility incidents. |
| **🧑‍💼 Facility Manager** | Manage facility unit inventory, statuses, and pricing; allocate units and approve contract renewals (including unit moves); monitor overdue contracts & cases; confirm final **settlements and deposit refunds** in one click; review facility performance reports. |
| **📊 Operations Manager** | Cross-facility business governance across all 12 sites; author and version **deposit, renewal, cancellation, return, and overdue policies** (with tracked customer consent); configure fee schedules & discounts; monitor system-wide revenue and occupancy analytics. |
| **🛡️ System Admin** | Manage user accounts, roles, and facility-scoped active assignments (max 1 active facility per staff/manager); audit **login history** and **activity logs**; operate built-in **Smart Door QR Simulator** and demo/rate/contract diagnostic tools. |

---

## 🙋 My role and how it was built

SafeSpace was a four-person capstone team. My part ran from the first analysis of the brief to the finished interface:

| Stage | What I did |
|---|---|
| **1. Analyse the brief** | Broke the assignment down into actors, goals and the main rental flows, and listed the open questions to settle with the team and the lecturer. |
| **2. Software requirements** | Finalised the software requirements specification: 5 roles, 27 use cases and 7 business flows. |
| **3. Diagrams** | Drew the project's diagrams so the team agreed on the flows and the system structure before building. |
| **4. UI design** | Designed the full interface in Figma ("SafeSpace – Modern UI"): every portal, screen and state, used by the whole team as the reference for layout and behaviour. |
| **5. Front end** | Built the complete React front end for all five portals (Customer, Facility Staff, Facility Manager, Operations Manager, System Admin) and connected it to the team's API. |
| **6. Decisions and business rules** | Owned the decision log and the business rules (`BR01–BR30`): rental intervals, holds and payment deadlines, deposits and refunds, renewals and unit moves, returns, overdue handling and door access. When the requirements, the design and the code disagreed, I settled it with the team and recorded the decision. |
| **7. Fixing and polishing** | Found and fixed most of the smaller bugs across the app during integration and testing before the defence. |

The back-end services and infrastructure were built together with the rest of the team (see [Team](#-team--contributions)).

---

## 🧠 Key Engineering Highlights

- **🗺️ Live Interactive Unit Map & Timed Holds:** Displays `AVAILABLE`, `OCCUPIED` (with expected end date), `RETURN_PENDING`, `MAINTENANCE`, and actively held units with a live countdown timer — preventing double-bookings during checkout.
- **🔐 Time-Bound QR / PIN Door Access & Simulator:** Credentials are validated server-side against active contract windows and automatically locked starting from the return appointment date. Includes an interactive camera/image **QR Door Simulator** (`jsQR` + live door state scenes) for testing physical access flows without hardware.
- **💳 PayOS Gateway & Payment Integrity:** Supports real-time PayOS webhook confirmation plus a background **`PayOSReconcileWorker`** for resilience, paired with timed holds (**15 min** online, **24 h** at the counter) enforced by **`ExpiredCashHoldWorker`**.
- **📄 Automated Vietnamese Legal Contracts:** Generates structured Vietnamese rental contracts on the server with **QuestPDF** and dispatches them asynchronously via **MailKit** (`CustomerEmailWorker`).
- **🧾 Strict Domain Rules (`BR01–BR30`):**
  - Half-open rental intervals **`[start_date, end_date)`** (`s1 < e2 && s2 < e1` non-overlap guarantee — a unit is never double-allocated).
  - **Transactional & idempotent** critical workflows (reservation, allocation, payment, renewal, handover).
  - **Immutable price snapshots** locked on contracts and renewals so future rate edits never rewrite historical agreements.
  - **Decoupled physical inspection vs. financial settlement:** units return to `AVAILABLE` only after a completed inspection, and overdue contracts never silently free up occupied units.
  - **Server-side facility-scoped RBAC** and full **audit trail** on every role, pricing, policy, allocation, contract, and payment mutation.

---

## 🏗️ System Architecture

```mermaid
flowchart TB
  subgraph Client["React 19 + Vite 8 Multi-Portal SPA (SafeSpace-Customer-UI)"]
    CUST["Customer Portal\n(#/home, #/find, #/units, #/payments, #/support)"]
    OPS["Staff & Manager Portals\n(#/staff/*, #/manager/*)"]
    BIZ["Operations & Admin Portals\n(#/business/*, #/admin/*, QR Door Simulator)"]
  end

  subgraph Api["StorageProject.Api (.NET 10 Minimal API)"]
    EP["20+ Endpoint Modules\nJWT Auth · Rate Limits · Swagger · /health"]
    WK["6 Background Workers\nPayOSReconcile · ExpiredCashHold · ExpiredRenewal\nOverdue · FacilityWorkflow · CustomerEmail"]
  end

  subgraph Domain["Core & Infrastructure Layers"]
    CORE["StorageProject.Core\n25 Entities · DTOs · Service Interfaces"]
    INFRA["StorageProject.Infrastructure\n40+ Domain Services · EF Core · Migrations · DbSeeder"]
  end

  subgraph External["Data & External Integrations"]
    SQL[("Microsoft SQL Server\nDatabase: SSFRMS")]
    EXT["PayOS Payments · MailKit SMTP · QuestPDF"]
  end

  Client -->|"REST + Bearer JWT"| EP
  EP --> CORE
  WK --> INFRA
  CORE --> INFRA
  INFRA --> SQL
  INFRA --> EXT
```

### Background Workers (`StorageProject.Api/Workers/`)

| Worker | Responsibility |
|---|---|
| `PayOSReconcileWorker` | Reconciles pending PayOS checkouts against the payment gateway if webhooks are delayed or missed |
| `ExpiredCashHoldWorker` | Releases timed unpaid holds (15 min online / 24 h counter) back into live unit inventory |
| `ExpiredRenewalWorker` | Automatically expires unapproved or unpaid renewal requests past deadline |
| `OverdueWorker` | Transitions past-due contracts without return evidence into `OVERDUE` and creates unique `OverdueCase` records |
| `FacilityWorkflowWorker` | Drives scheduled unit start activations and facility operational state transitions |
| `CustomerEmailWorker` | Dispatches queued contract PDFs, receipts, and customer notifications asynchronously via SMTP |

---

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 19 · Vite 8 · Leaflet (interactive facility maps) · `qrcode` / `jsQR` · `jsPDF` + `html2canvas` · Manrope & Inter typography |
| **Backend** | ASP.NET Core (**.NET 10**) Minimal API · Entity Framework Core · JWT Bearer Auth · BCrypt · Swagger / OpenAPI |
| **Database** | Microsoft SQL Server (`DECIMAL(15,2)` VND precision, 25 normalized tables, EF Core migrations) |
| **Integrations** | **PayOS** (Vietnam QR payment gateway & webhooks) · **MailKit** (SMTP email) · **QuestPDF** (Vietnamese contract PDFs) |
| **Testing** | **xUnit** (50 unit + 8 integration test files) · **Node Test Runner** (30+ frontend test suites) · **Playwright** E2E |
| **DevOps & Infra** | Docker & Docker Compose (dev / staging / production + dedicated DB migrator image) · Caddy / Nginx · GitHub Actions CI/CD |

---

## 🚀 Getting Started

### Prerequisites
- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- [Node.js](https://nodejs.org/) `>= 22.12`
- [Microsoft SQL Server](https://www.microsoft.com/sql-server/sql-server-downloads) (Express, Developer, LocalDB, or Docker)

### 1. Database & Backend API

Configure your connection string in `StorageProject.Api/appsettings.json` (default: `Server=.\SQLEXPRESS;Database=SSFRMS;...`), then apply migrations and start the API:

```bash
dotnet tool restore
dotnet ef database update --project StorageProject.Infrastructure --startup-project StorageProject.Api
dotnet run --project StorageProject.Api --launch-profile http
```

- **API Base URL:** `http://localhost:5151`
- **Swagger UI:** `http://localhost:5151/index.html`
- **Health Check:** `http://localhost:5151/health`

> On first launch, `DbSeeder` idempotently seeds roles, permissions, all **12 facilities**, unit types, pricing tables, policies, and demo accounts.

### 2. Frontend Multi-Portal UI

```bash
cd SafeSpace-Customer-UI/SafeSpace-Customer-UI
npm install
cp .env.example .env.local   # Set VITE_USE_API=true, VITE_API_URL=http://localhost:5151
npm run dev
```

Open `http://127.0.0.1:5173`. *(Set `VITE_USE_API=false` or run `npm run dev:mock` to preview the UI standalone without a running backend.)*

### 3. One-Command Full-Stack Launch (with PayOS Webhook Tunnel)

From the repository root (starts Backend + Frontend + ngrok tunnel for PayOS webhooks):

```bash
npm ci
npm --prefix SafeSpace-Customer-UI/SafeSpace-Customer-UI ci
npm run dev
```

---

## 🧪 Testing & Quality Gates

```bash
# Backend: 50 unit test files + 8 API integration test files
dotnet test StorageProject.slnx

# Frontend: 30+ workflow, reducer, mapper, UI & QR tests
cd SafeSpace-Customer-UI/SafeSpace-Customer-UI
npm test
npm run test:render
npm run test:auth-support   # Playwright E2E
```

---

## 🧭 Known limits

- **The public demo is front end only.** The GitHub Pages version runs on sample data in the browser; real payments, emails and door access need the .NET API and SQL Server.
- **Payments and doors are simulated outside production.** PayOS runs in test mode locally, and door access is tried with the built-in QR door simulator rather than real hardware.
- **Built for a course.** The 12 facilities, prices and policies are realistic sample data, not a live business.

---

## 🔑 Demo Accounts

| Role | Username | Password | Scope |
|---|---|---|---|
| **Customer** | `customer01` | `Customer@123` | Self-service booking, payments, QR door, renewals & support |
| **Facility Staff** | `Staff_NLB` | `Staff@123` | Single assigned facility (`NLB`) |
| **Facility Manager** | `Manager_NLB` | `Manager@123` | Single assigned facility (`NLB`) |
| **Operations Manager** | `ops01` | `Ops@123` | System-wide policies, pricing & revenue across all 12 facilities |
| **System Admin** | `admin` | `Admin@123` | Accounts, roles, facility scopes, audit logs & Door Simulator |

> **12 Facility Codes:** Replace `NLB` with any of `HL`, `PX`, `TT`, `PMH`, `BTH`, `NB`, `BC`, `TD`, `GV`, `TB`, `BTA` to log in as that facility's Staff or Manager.

---

## 📂 Project Structure

```text
SafeSpace/
├── StorageProject.Api/                # .NET 10 Minimal API endpoints, JWT auth, rate limits & 6 background workers
├── StorageProject.Core/               # 25 domain entities, DTOs & service interfaces
├── StorageProject.Infrastructure/     # EF Core DbContext, 40+ domain services, migrations & idempotent seeder
├── StorageProject.Tests/              # 50 xUnit unit test suites
├── StorageProject.IntegrationTests/   # 8 end-to-end API integration test suites
├── SafeSpace-Customer-UI/             # React 19 + Vite 8 multi-portal UI (Customer, Staff, Manager, Ops, Admin)
├── deploy/                            # Docker Compose (dev/staging/prod), migrator Dockerfile, Caddyfile & Nginx
├── .github/workflows/                 # CI quality gate & production deployment pipelines
└── docs/                              # Architecture, business rules (BR01–BR30), CI/CD, deployment & rollback guides
```

### Key Documentation

- [System Architecture](docs/architecture.md)
- [Business Rules & State Transitions (`BR01–BR30`)](docs/business-rules.md)
- [Operations API Specification](docs/operations-api.md)
- [QR Door Access & Simulator Guide](README-QR-MO-CUA.md)
- [CI/CD Pipeline](docs/cicd.md) · [Production Deployment](docs/deployment.md) · [Rollback Runbook](docs/rollback.md)

---

## 👥 Team & Contributions

| Member | GitHub |
|---|---|
| **Thắng Nguyễn** | [@VectorNguyen](https://github.com/VectorNguyen) |
| **Đạt Huỳnh** | [@ryocoding13](https://github.com/ryocoding13) |
| **Ngọc Mai** | [@maingocse](https://github.com/maingocse) |
| **Phan Tiến** | [@TienPhanSE](https://github.com/TienPhanSE) |

**My contributions:** requirements analysis and the SRS, system diagrams, the full UI design in Figma, the complete React front end for all five portals, the decision log and business rules, and most of the smaller bug fixes. Details in [My role and how it was built](#-my-role-and-how-it-was-built).

---

<div align="center">
Built with care at <b>FPT University</b> · 2026
</div>
