# Yatra

<div align="center">

**A modern, role-based hostel management portal for students, wardens, gate guards, and administrators.**

[![CI](https://github.com/Snehlata13-web/Yatra/actions/workflows/ci.yml/badge.svg)](https://github.com/Snehlata13-web/Yatra/actions/workflows/ci.yml)
[![Node.js](https://img.shields.io/badge/Node.js-22-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=0b2533)](https://react.dev/)
[![Supabase](https://img.shields.io/badge/Supabase-Backend-3FCF8E?logo=supabase&logoColor=white)](https://supabase.com/)

</div>

Yatra brings hostel operations into one secure web application. It covers the complete out-pass lifecycle, account approvals, student attendance, maintenance complaints, meal feedback, profile management, and warden notices.

## Highlights

- Role-specific dashboards and navigation
- Student out-pass requests and approvals
- QR-based gate verification and IN/OUT tracking
- Student and staff account approval workflows
- Maintenance complaint lifecycle
- Daily meal feedback for breakfast, lunch, snacks, and dinner
- Private warden notices with media attachments
- JWT authentication, role authorization, and rate limiting
- React/Vite frontend with responsive plain-CSS UI
- Docker and Nginx deployment support

## Workspace

| Role | Key capabilities |
|---|---|
| **Student** | Request passes, track approvals, raise complaints, view attendance and notices, submit meal reviews, and manage profile |
| **Warden** | Approve students and passes, manage complaints and attendance, publish notices, and review food feedback |
| **Gate Guard** | View the gate desk, verify approved passes, and record OUT/IN gate movements |
| **Administrator** | Approve staff accounts, supervise students, passes, complaints, attendance, food reviews, and notices |

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite 5, React Router 6, Lucide React |
| Backend | Node.js 22, Express 5 |
| Database / Auth / Storage | Supabase |
| Security | JWT, bcryptjs, CORS, Express rate limiting |
| Observability | Winston, optional New Relic |
| Deployment | Docker, Docker Compose, Nginx |
| CI | GitHub Actions |

## Project Structure

```text
Yatra/
├── client/                 React and Vite web application
│   ├── src/
│   │   ├── api/            API client, services, and response normalization
│   │   ├── components/     Shared UI and layout components
│   │   ├── context/        Authentication and toast state
│   │   ├── pages/          Student, warden, guard, and admin screens
│   │   └── routes/         Role and guest route guards
│   └── vite.config.js
├── server/                 Express REST API
│   ├── src/modules/        Feature-based route, controller, service, and model files
│   ├── test/               Node test runner suites
│   ├── deploy/             Docker and Nginx configuration
│   └── Dockerfile
├── supabase/
│   └── migrations/         Database and Storage migrations
└── .github/workflows/ci.yml
```

## Prerequisites

- Node.js 22 or newer
- npm
- A Supabase project
- Docker and Docker Compose for containerized deployment

## Local Development

### 1. Clone the repository

```bash
git clone https://github.com/Snehlata13-web/Yatra.git
cd Yatra
```

### 2. Configure and start the backend

```bash
cd server
npm ci
cp .env.example .env
npm run dev
```

The API is available at `http://localhost:3000` by default.

Configure `server/.env`:

```dotenv
PORT=3000
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_PUBLISHABLE_KEY=your-supabase-publishable-key
SUPABASE_SERVICE_ROLE_KEY=server-only-service-role-key
JWT_SECRET=replace-with-a-long-random-secret
FRONTEND_ORIGIN=http://localhost:5173
LOG_LEVEL=info
NEW_RELIC_ENABLED=false
```

Use a separate Supabase project for local development and staging. Never use production data or real credentials in a local test environment.

### 3. Configure and start the frontend

Open another terminal:

```bash
cd client
npm ci
cp .env.example .env.local
npm run dev
```

The frontend is available at `http://localhost:5173`.

Set `VITE_API_BASE_URL` in `client/.env.local` for a custom backend:

```dotenv
VITE_API_BASE_URL=http://localhost:3000/api/v1
```

If `VITE_API_BASE_URL` is unset, the frontend uses the configured hosted API default.

## Supabase Setup

Create the required authentication and database objects in your Supabase project. For notice media, apply the bundled migration:

```bash
# Run in Supabase SQL Editor, or with your normal Supabase migration workflow
supabase/migrations/20261028_create_notices.sql
```

The notice migration creates the `notices` storage-backed records and the private `warden-notices` Storage bucket. The backend needs `SUPABASE_SERVICE_ROLE_KEY` to generate signed upload and download URLs.

> The service-role key must remain server-only. It must never be placed in `VITE_*` variables, browser code, logs, or Git.

## API Overview

Protected routes expect a bearer token:

```http
Authorization: Bearer <jwt>
```

Routes are grouped under `/api/v1`:

| Group | Purpose |
|---|---|
| `/auth` | Registration and login |
| `/users` / `/students` | Account and student profile operations |
| `/admin` / `/wardens` | Account and student approvals |
| `/passes` / `/approvals` | Pass requests and warden decisions |
| `/guards` | Gate verification and IN/OUT movements |
| `/attendance` | Attendance records |
| `/complaints` | Student and warden complaint workflows |
| `/food` | Meal review submission and filtering |
| `/notices` | Warden notice and private media management |

### Core health check

```bash
curl http://localhost:3000/health
```

The health endpoint confirms that the HTTP process is running; it does not test Supabase connectivity.

### Example student pass request

```bash
curl -X POST http://localhost:3000/api/v1/passes \
  -H "Authorization: Bearer <jwt>" \
  -H "Content-Type: application/json" \
  -d '{
    "destination": "Station",
    "reason": "Home visit",
    "out_time": "2026-12-31T18:00:00+05:30",
    "return_time": "2027-01-02T18:00:00+05:30"
  }'
```

Exact request fields may vary by route. The source route files under `server/src/modules/` are the API contract reference.

## Testing and Quality Checks

Run backend tests:

```bash
cd server
npm test
```

Run a production frontend build:

```bash
cd client
npm run build
```

GitHub Actions runs both checks for pushes to `main` and pull requests:

- Server test suite on Node.js 22
- Client production build on Node.js 22

## Docker Deployment

The backend deployment files bind the API only to `127.0.0.1:3000` on the host.

```bash
cd server
sudo docker compose up -d --build
sudo docker compose ps
curl --fail http://127.0.0.1:3000/health
```

Put Nginx in front of the API for public HTTP/HTTPS access. Keep port `3000` closed to public inbound traffic and configure TLS before production use. The included Nginx example and detailed deployment procedure are available in [server/README.md](server/README.md).

## Security

- Never commit `.env`, private keys, JWT secrets, New Relic licenses, logs, or credentials
- Use a strong, unique `JWT_SECRET` and keep it consistent across API instances
- Set `FRONTEND_ORIGIN` to the exact frontend origin
- Keep Supabase service-role credentials on the backend only
- Use separate Supabase projects for development, staging, and production
- Do not use real personal or student data in local or staging environments
- Configure HTTPS and restrict database/service permissions for production

## Contributing

1. Create a focused feature branch
2. Follow the existing module structure for backend changes
3. Keep role checks at the route and service boundaries
4. Add or update Node test-runner coverage for behavior changes
5. Run backend tests and the frontend build before opening a pull request

## Repository

- GitHub: [Snehlata13-web/Yatra](https://github.com/Snehlata13-web/Yatra)
- Backend guide: [server/README.md](server/README.md)
- Frontend guide: [client/README.md](client/README.md)
