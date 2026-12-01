<div align="center">

# 📦 SafeSpace

**Self-Storage Facility Rental & Management System**

A full-stack web platform for renting and operating self-storage units, from online booking and payment to QR door access, renewals, returns and refunds, across 12 facilities and 5 user roles.

![.NET](https://img.shields.io/badge/.NET_10-512BD4?logo=dotnet&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?logo=microsoftsqlserver&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI-GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

</div>

---

## 📖 About

SafeSpace was built as a **team project at FPT University** (Sep – Nov 2026) and presented to the school's evaluation council.
The original repository is [`ryocoding13/SSFRMS`](https://github.com/ryocoding13/SSFRMS), where the team's issues and pull requests live.
This repository is my copy with the full commit history. I maintain it and keep improving it after the course.

## ✨ Features

| Role | What they can do |
|---|---|
| **Customer** | Browse facilities on a map, check unit availability by start date, book a unit for 1–99 months, pay online (PayOS) or at the counter, open the door with a QR code / PIN, renew, book a return appointment, request support |
| **Facility Staff** | Daily task board for check-ins, returns and support; hand over units; inspect returned units; handle on-site incidents |
| **Facility Manager** | Manage units, prices and statuses; monitor contracts and overdue cases; confirm settlements and refunds in one click; view facility reports |
| **Operations Manager** | Manage all facilities; set deposit, renewal, cancellation, return and overdue policies; manage fees and discounts; system-wide revenue and usage reports |
| **System Admin** | Manage accounts and roles, facility-scoped permissions, login history and activity logs |

**Highlights**
- 🗺️ **Live unit map:** shows free, rented (with expected end date) and held units. A unit is held while another customer is paying, with a countdown.
- 🔐 **QR / PIN door access:** valid only during the rental period and locked automatically from the return appointment day.
- 💳 **PayOS payment integration** with webhook confirmation and timed holds (15 min online, 24 h at the counter).
- 📄 **Auto-generated contract PDF** (Vietnamese) sent to the customer by email.
- 🧾 **Return & refund flow:** rent is charged up to the return date, the unit is inspected, then the manager confirms the refund.

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 19, Vite, Leaflet (maps), qrcode / jsQR, jsPDF |
| **Backend** | ASP.NET Core (.NET 10) Minimal API, Entity Framework Core, JWT authentication, BCrypt, Swagger |
| **Database** | Microsoft SQL Server |
| **Integrations** | PayOS (payments), MailKit (email), QuestPDF (contracts) |
| **Testing** | xUnit + integration tests (backend), Node test runner + Playwright (frontend) |
| **DevOps** | Docker Compose, GitHub Actions CI, Caddy / Nginx |

## 🏗️ Architecture

```text
React 19 + Vite (Customer / Staff / Manager / Ops / Admin areas)
        │  REST + Bearer JWT
        ▼
StorageProject.Api             Minimal API endpoints, auth, Swagger
        ▼
StorageProject.Infrastructure  Business services, EF Core, migrations, seeder
        ▼
SQL Server

StorageProject.Core            Entities, DTOs, service interfaces
```

See [`docs/architecture.md`](docs/architecture.md) and [`docs/business-rules.md`](docs/business-rules.md) for details.

## 🚀 Getting Started

### Prerequisites
- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- [Node.js](https://nodejs.org/) ≥ 22.12
- [SQL Server](https://www.microsoft.com/sql-server/sql-server-downloads) (Express, Developer, LocalDB or Docker)

### 1. Database & backend
Set the connection string in `StorageProject.Api/appsettings.json` (default: `Server=.\SQLEXPRESS;Database=SSFRMS;...`), then run:

```bash
dotnet tool restore
dotnet ef database update --project StorageProject.Infrastructure --startup-project StorageProject.Api
dotnet run --project StorageProject.Api --launch-profile http
```

- API: `http://localhost:5151`
- Swagger: `http://localhost:5151/index.html`
- Health check: `http://localhost:5151/health`

Sample data (roles, 12 facilities, unit types, prices, accounts) is seeded on first run.

### 2. Frontend
```bash
cd SafeSpace-Customer-UI/SafeSpace-Customer-UI
npm install
cp .env.example .env.local   # VITE_USE_API=true, VITE_API_URL=http://localhost:5151
npm run dev
```
Open `http://127.0.0.1:5173`.

### Or run everything at once
From the repository root (backend + frontend + ngrok tunnel for PayOS webhooks):
```bash
npm ci
npm --prefix SafeSpace-Customer-UI/SafeSpace-Customer-UI ci
npm run dev
```

## 🔑 Demo Accounts

| Role | Username | Password |
|---|---|---|
| Customer | `customer01` | `Customer@123` |
| Operations Manager | `ops01` | `Ops@123` |
| System Admin | `admin` | `Admin@123` |
| Facility Staff / Manager | `Staff_NLB` / `Manager_NLB` | `Staff@123` / `Manager@123` |

> Each facility has its own staff and manager accounts. Replace `NLB` with the facility code: `HL`, `PX`, `TT`, `PMH`, `BTH`, `NB`, `BC`, `TD`, `GV`, `TB`, `BTA`.

## 📂 Project Structure

```text
SafeSpace/
├── StorageProject.Api/               # Minimal API endpoints & configuration
├── StorageProject.Core/              # Entities, DTOs, interfaces
├── StorageProject.Infrastructure/    # EF Core, services, migrations, seeder
├── StorageProject.Tests/             # Unit tests
├── StorageProject.IntegrationTests/  # API integration tests
├── SafeSpace-Customer-UI/            # React + Vite frontend
├── deploy/                           # Docker Compose, Caddy, Nginx
├── .github/workflows/                # CI / deployment pipelines
└── docs/                             # Architecture, business rules, API docs
```

## 👥 Team

| Member | GitHub |
|---|---|
| Thắng Nguyễn | [@VectorNguyen](https://github.com/VectorNguyen) |
| — | [@ryocoding13](https://github.com/ryocoding13) |
| — | [@maingocse](https://github.com/maingocse) |
| — | [@TienPhanSE](https://github.com/TienPhanSE) |

**My contributions:** most of the React frontend (customer, staff, manager, operations and admin screens), the UI design in Figma, backend services for the return, refund and renewal flows, and the business rules for unit holds, overdue handling and door access.

---

<div align="center">
Built at <b>FPT University</b> · 2026
</div>
