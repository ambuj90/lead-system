<div align="center">

# Lead Capture & Distribution System

**A full-stack lead-generation system.** A multi-step loan-application form captures and validates leads, then an Express backend stores them in MySQL and sends them to partner lead-buyer APIs through a price-tier waterfall.

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000?logo=express&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)

![Multi-step application form](docs/screenshots/form.png)

</div>

## Features

**Frontend: a form built to convert**
- A four-step flow (Personal → Address → Financial → Additional) with a progress bar.
- Field-level validation, helper tooltips and field icons.
- **Auto-save:** progress is kept in `localStorage`, and a banner offers to restore an unfinished application.
- A mobile-optimised layout, accessibility helpers, loading states and a success animation.

**Backend: lead distribution**
- A `POST /api/lead` intake with `express-validator`, stored in MySQL.
- **Price-tier waterfall:** each lead is offered to partner buyer APIs at descending price tiers (`250 → 150 → 80 → … → 0.5`), with tiers adapted to each buyer's rules (for example integer-only prices or a price cap).
- Every vendor attempt is logged per lead (`/api/leads/:id/attempts`), and a summary endpoint reports stats.
- A test mode (`USE_TEST_MODE`) for working without sending live leads.
- Daily-rotating Winston logs, a request logger, a CORS allow-list and central error types.

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | React 18, Vite, Tailwind CSS, Axios |
| Backend | Node.js, Express, express-validator |
| Database | MySQL (`mysql2`) |
| Logging | Winston + winston-daily-rotate-file |

## Architecture

```mermaid
flowchart LR
  F[Multi-step form<br/>React + Vite] -->|POST /api/lead| A[Express API]
  A --> DB[(MySQL)]
  A --> T[Price-tier service]
  T -->|tier 1..n| V1[Lead buyer API A]
  T -->|tier 1..n| V2[Lead buyer API B]
  A --> L[Winston logs]
```

```
backend/
├── server.js              routes: /api/lead, /api/leads, /api/leads/:id, /api/leads/:id/attempts, /api/leads/stats/summary, /api/health
├── services/              priceTierService, two vendor services, loggingService
├── middleware/            cors, errorHandler, requestLogger
├── config/database.js     MySQL pool
└── tests/                 error-handling tests + TESTING_GUIDE.md
frontend/src/
├── components/            MultiStepLeadForm, LeadForm, FormInput, Tooltip, AutoSaveIndicator, RestoredDataBanner…
├── hooks/useFormAutoSave.js
└── utils/                 formHelpers, fieldIcons
```

## Getting started

Requirements: Node.js 18+ and a MySQL database.

```bash
# Backend
cd backend
cp .env.example .env     # DB_*, vendor API credentials, USE_TEST_MODE=true for local work
npm install
npm start

# Frontend (new terminal)
cd frontend
npm install
npm run dev              # set the API URL in src/config/api.js
```

| <img src="docs/screenshots/mobile.png" width="260" alt="Form on a phone"> | On a phone the form stacks into a single column, with large touch targets and the same four-step progress. |
| --- | --- |

> **Note:** `frontend/src/App.jsx` currently renders a test component. To show the form, switch it back to `<LeadForm />` (the import is already there, commented out).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

---

Built by [Ambuj Sharma](https://ambujsharma.com) · [LinkedIn](https://www.linkedin.com/in/ambuj-sharma-213a7663/)
