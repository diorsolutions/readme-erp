# Avtomaktab ERP Portal (`saas-dashboard`)

Full-stack **Enterprise Resource Planning (ERP), CRM, Finance & LMS** platform designed for multi-branch driving schools (*Avtomaktab*).

## Architecture Overview

| Service | Path | Stack |
|---|---|---|
| **Backend API** | [`/as-server`](https://github.com/diorsolutions/as-server.git) | Fastify 5, TypeScript, Prisma 6, PostgreSQL, Socket.IO, Zod 4, ExcelJS, Vitest |
| **Frontend Web & PWA** | [`/as-ui`](https://github.com/diorsolutions/as-ui.git) | React 19, TypeScript, Vite 7, Tailwind CSS 4, SWR, Recharts, Socket.IO Client |
| **Database** | PostgreSQL 16 | 45+ relational models, multi-branch tenant isolation, audit logging |

## Core Modules

- **Multi-Branch Tenant Isolation & RBAC:** 8+ roles (`SUPER_ADMIN`, `BOSH_MANAGER`, `MANAGER`, `AGENT`, `TEACHER`, `EXPRESS_TEACHER`, `INSTRUKTOR`, `UCHINCHI_SHAXS`, plus Student/Candidate portals) with strict cross-branch IDOR protection.
- **CRM & Lead Pipeline:** Instagram Webhook integration, candidate tracking, fuzzy deduplication (`fuzzball`), and conversion to study groups.
- **Financial & Accounting ERP:** Monthly invoicing, payment collection, agent commission tracking, cashbox loans & partial repayments, bank reconciliation (`/tasdiqlash`), expense deductions, Excel export/import, and immutable audit logs.
- **Academic & LMS:** Study groups, live lessons, internal exams with real-time Socket.IO lock, bilingual (UZ/RU) test templates, textbooks, and student discussion forum.
- **Fleet & Practical Driving:** Vehicle registry (YHXX status, fuel/gas receipts), instructor duty sessions, student practice queue & ratings, and automated *Putyovka* schedule generation & batch printing.
- **HR & Gamification:** Role-based KPI rules, penalties (*jarima*), bonuses, and Office QR work-hour tracking.
- **Kiosk & Mobile API:** Dedicated endpoints for mobile apps and desktop QR-authenticated exam stations.

---

## Quick Start (Local Development)

### 1. Prerequisites
- Node.js `>= 20` (recommended `22 LTS`)
- PostgreSQL `>= 15`

### 2. Install Dependencies
```bash
npm install
npm --prefix as-server install --legacy-peer-deps
npm --prefix as-ui install
```

### 3. Configure Environment Variables
Copy `.env.example` in both `as-server` and `as-ui`, and set at minimum:
- `DATABASE_URL` (PostgreSQL connection string)
- `JWT_SECRET` (strong random secret — server refuses to start without it)

### 4. Generate Prisma Client & Run Dev Servers
```bash
npm --prefix as-server exec prisma generate
npm run dev
```
- **Frontend:** `http://localhost:5173`
- **Backend API:** `http://localhost:3000`
- **Swagger / OpenAPI Docs:** `http://localhost:3000/docs`
- **Healthcheck:** `http://localhost:3000/api/health`

---

## Quick Start (Docker Compose)

```bash
export JWT_SECRET="replace-with-a-strong-64-char-random-secret"
docker compose up --build -d
```
- **Web UI (Nginx + API proxy):** `http://localhost:8080`
- **Backend API:** `http://localhost:3000`

---

## Testing & Verification

```bash
# Backend unit, financial & RBAC/IDOR security tests (Vitest)
npm --prefix as-server test

# Backend TypeScript check
npm --prefix as-server exec tsc --noEmit

# Frontend production build
npm --prefix as-ui run build
```

## Security Highlights
- Strict HS256 JWT verification + `HttpOnly` / `SameSite=Lax` cookies + server-side session tracking
- Fastify Helmet (CSP, HSTS, X-Frame-Options, Referrer-Policy)
- CSRF Origin Guard + tiered rate limiting + brute-force IP/device blocklist
- PCI-DSS card/PAN payload rejection + Tiyin integer ledger arithmetic + SHA-256 hash chaining
- Cross-branch IDOR enforcement with `securityAudit` logging
