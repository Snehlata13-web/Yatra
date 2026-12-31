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

## Application Flow

```text
Browser (React)
    │
    ├── Login / Register / Role Guard
    │
    ▼
REST API (Express at /api/v1)
    │
    ├── JWT and role authorization
    ├── Business workflow and validation
    │
    ▼
Supabase
    ├── PostgreSQL database
    ├── Authentication data
    └── Private notice media storage
```

### Typical workflows

1. A student registers and submits a hostel profile.
2. A warden reviews the pending student account and approves or rejects it.
3. The student logs in and submits an out-pass request.
4. The warden sees the pass queue and accepts or rejects the request.
5. The gate guard verifies the approved pass and records the student's OUT or IN movement.
6. Students manage complaints and meal reviews; wardens process them and publish notices.
7. Administrators approve wardens and guards and monitor hostel operations.

## Prerequisites

- Node.js 22 or newer
- npm
- A Supabase project
- Docker and Docker Compose for containerized deployment

## Frontend and Backend Setup

Run the backend and frontend in separate terminals. The frontend calls the backend through `VITE_API_BASE_URL`, and the backend allows browser requests only from `FRONTEND_ORIGIN`.

### 1. Clone the repository

```bash
git clone https://github.com/Snehlata13-web/Yatra.git
cd Yatra
```

### 2. Start the backend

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

Before starting the API, create the required Supabase database objects and configure Supabase authentication for your project. For warden notices, apply:

```bash
# Execute this migration in Supabase SQL Editor
supabase/migrations/20261028_create_notices.sql
```

The migration creates the notice and private media setup used by the notice APIs. `SUPABASE_SERVICE_ROLE_KEY` is used only by the backend to create secure signed upload and download URLs.

Use a separate Supabase project for local development and staging. Never use production data or real credentials in a local test environment.

### 3. Start the frontend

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

## Frontend Capabilities

The React application uses role guards and route-level navigation to give every account the correct workspace.

| Workspace | Main screens |
|---|---|
| Student | Dashboard, passes, pass request, complaints, attendance, meal reviews, notices, and profile |
| Warden | Dashboard, pass approvals, student approvals, attendance, complaint management, meal reviews, notices, and profile |
| Gate Guard | Gate desk and verified-pass history |
| Admin | Dashboard, staff approvals, student management, attendance, passes, complaints, meal reviews, and notices |

Frontend source layout:

```text
client/src/
├── api/            Shared HTTP client and backend service functions
├── components/     Reusable layout, form, dialog, and feedback UI
├── context/        Authentication and toast providers
├── pages/          Role-specific screens
├── routes/         Guest and role route protection
├── config/         API endpoints, roles, navigation, and workflow status values
└── styles/         Design tokens and plain-CSS layout, components, and pages
```

The frontend stores the JWT using its token storage module and adds it to protected API requests. A `401` response is handled by clearing the session and redirecting back to authentication.

## Backend Modules

The backend is an Express REST API organized by feature module. Each module contains routes, controllers, services, and model or data-access logic where needed.

| Module | Responsibility |
|---|---|
| `auth` | User registration, login, password handling, and account status checks |
| `users` | User lookup and profile updates |
| `students` | Student profile and student-specific operations |
| `wardens` | Warden operations and student approval queue |
| `admins` | Administrator operations and staff approval queue |
| `passes` | Student pass creation and pass queries |
| `approvals` | Warden approval and rejection decisions |
| `guards` | Approved-pass lookup and gate OUT/IN tracking |
| `attendance` | Hostel attendance operations |
| `complaints` | Complaint submission and role-based lifecycle updates |
| `food` | Meal review submission and filtering |
| `notices` | Warden notices and signed media upload/download URLs |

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

### Authentication and registration

- `POST /api/v1/auth/register` creates an account and, for student accounts, a linked student profile.
- `POST /api/v1/auth/login` returns a JWT for approved accounts.
- Student accounts remain pending until a warden approves them.
- Warden and guard accounts remain pending until an administrator approves them.
- All protected routes use a JWT bearer token and enforce role permissions.

### Pass workflow

1. A student sends `POST /api/v1/passes`.
2. The pass enters the pending state.
3. A warden reviews the pass through `/api/v1/approvals`.
4. An approved pass becomes available to gate guards.
5. A guard records the student's OUT and later IN movement.

### Complaint workflow

1. A student creates a complaint.
2. The warden accepts and starts work.
3. The warden marks work as awaiting confirmation.
4. The student confirms resolution or reopens the complaint.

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

Put Nginx in front of the API for public HTTP/HTTPS access. Keep port `3000` closed to public inbound traffic and configure TLS before production use.

## Production Checklist

1. Create and configure a dedicated production Supabase project.
2. Apply the required database migrations.
3. Create a strong JWT secret and keep it identical across API instances.
4. Store Supabase and New Relic credentials only in server-side environment configuration.
5. Set `FRONTEND_ORIGIN` to the exact HTTPS frontend origin.
6. Set `VITE_API_BASE_URL` to the public HTTPS API URL.
7. Build the frontend with `npm run build`.
8. Deploy the frontend through a CDN or static host.
9. Deploy the backend through Docker Compose behind Nginx.
10. Restrict security groups and database privileges.
11. Verify `/health`, login, account approval, pass, and complaint flows.
12. Replace HTTP and placeholder values before accepting real student data.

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
