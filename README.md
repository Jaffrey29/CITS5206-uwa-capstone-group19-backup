# Workload Verification System

A role-based workload verification system for the UWA School of Physics,
Mathematics and Computing workload planning process.

The system replaces the previous spreadsheet-and-email workflow with a web
application where School Operations can import and distribute workload records,
Academic staff can confirm or query their own workload, Heads of Department can
review department requests, and the Head of School can review school-level
workload information and manage role permissions.

## Current Delivery Status

The delivered MVP supports:

- Role-based access for Academic, HoD, HoS, and School Operations users.
- Excel workload import from the PMC workload model.
- Workload distribution from School Operations to Academic staff.
- Academic workload confirmation and review-request submission.
- HoD department-level review and decision workflow.
- HoS review of HoD self-submitted workload requests.
- Staff directory, role assignment, analytics, export, and audit history.
- Password login, OTP login, JWT authentication, and Django RBAC permissions.
- Automated backend, smoke, browser E2E, regression, and security tests.

## Live Deployment

| Service | Link |
| --- | --- |
| Frontend | https://witty-bay-067e0b400.7.azurestaticapps.net |
| Backend | https://uwa-capstone-group19-be-hpbgh5eygzeufmh3.australiaeast-01.azurewebsites.net |
| Repository | https://github.com/hieunguyen0802/uwa-capstone-group19 |
| Closed pull requests | https://github.com/hieunguyen0802/uwa-capstone-group19/pulls?q=is%3Apr+is%3Aclosed |

## Main Roles

| Role | Main responsibilities |
| --- | --- |
| Academic | View personal workload, confirm it, submit review requests, view analytics, export own data. |
| HoD | Choose between department review and personal workload, review department requests, approve or reject requests, export department data. |
| School Operations | Import workload spreadsheets, distribute workloads, manage staff records, inspect failed distributions, export workload data. |
| HoS | Review HoD self-submissions, manage HoD/Admin permissions, view school-level analytics, export school-level data. |

## Frontend Routes

| Route | Purpose |
| --- | --- |
| `/login` | Password or OTP login. |
| `/role` | HoD role-choice page. |
| `/workload-platform` | Academic personal workload dashboard. |
| `/department-head` | HoD department review dashboard. |
| `/school-operations` | School Operations dashboard. |
| `/school-head` | Head of School dashboard. |

## Repository Layout

| Path | Purpose |
| --- | --- |
| `backend/api/` | Django models, permissions, services, API views, migrations, and backend tests. |
| `backend/api/view/` | Role-specific API views for Academic, HoD, HoS, School Operations, authentication, import, and profile endpoints. |
| `backend/api/services/` | Business logic for workload calculation, import, audit history, email, and OTP. |
| `frontend/src/` | React application, route guards, role pages, shared UI components, and spreadsheet helpers. |
| `e2e/` | Playwright browser workflow tests for MVP regression coverage. |
| `backend/tests_smoke/` | Live-stack smoke tests against the Docker test backend. |
| `docs/` | Project documentation intended to be published in the repository. |
| `docs/user-guides/UserGuides.en.md` | English user guide for team members, markers, and future maintainers. |
| `docker-compose.yml` | Local development stack. |
| `docker-compose.test.yml` | Isolated shared test stack. |

## User Guide

The English user guide is tracked under `docs/user-guides/`:

- [English User Guide](docs/user-guides/UserGuides.en.md)

It explains login, route mapping, Academic, HoD, School Operations, and HoS
workflows, workload import and distribution, role permission management, export,
audit history, common errors, and demo checks.

Additional developer-facing references:

- [HoD/HoS frontend API alignment](docs/hod-hos-frontend-api.zh-en.md)
- [Backend API tests](backend/api/tests.py)
- [Live-stack smoke tests](backend/tests_smoke/test_smoke_e2e.py)
- [Playwright E2E tests](e2e/test_workload_workflow.py)

## Prerequisites

Install these before running the project:

- Docker Desktop
- Git

Check installation:

```bash
docker --version
docker compose version
git --version
```

## Quick Start With Docker

From the repository root:

```bash
git pull
cp .env.example .env
docker compose up --build
```

The backend container runs migrations and RBAC setup automatically:

```bash
python manage.py migrate
python manage.py initialize_rbac --verbosity 0
python manage.py sync_staff_groups --verbosity 0
python manage.py runserver 0.0.0.0:8000
```

To run the stack in the background:

```bash
docker compose up --build -d
```

## Service URLs

| Service | URL |
| --- | --- |
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:8000 |
| Django admin | http://localhost:8000/admin/ |
| pgAdmin | http://localhost:5050 |
| PostgreSQL from host | localhost:5433 |

pgAdmin defaults come from `.env`.

When registering the database in pgAdmin:

- Host: `db`
- Port: `5432`
- Database: `POSTGRES_DB`
- Username: `POSTGRES_USER`
- Password: `POSTGRES_PASSWORD`

## Sample Users

After the containers are running, seed the sample data:

```bash
docker compose exec backend python manage.py seed_smoke
```

Default sample logins:

| Username | Password | Role |
| --- | --- | --- |
| `academic1` | `SmokePass123!` | `ACADEMIC` |
| `hod_csse` | `SmokePass123!` | `HOD` |
| `ops1` | `SmokePass123!` | `SCHOOL_OPS` |
| `hos1` | `SmokePass123!` | `HOS` |

## Testing And Quality Assurance

The project uses automated backend tests, live-stack smoke tests, Playwright
browser tests, manual acceptance checks, and security-focused guardrail tests.

### Backend API Tests

The main backend suite is in [backend/api/tests.py](backend/api/tests.py). It
currently contains 136 tests across 26 test classes.

Run it with:

```bash
docker compose exec backend python manage.py test api
```

Coverage includes:

- Authentication, password login, OTP persistence, and token behaviour.
- DRF permission declarations and public endpoint restrictions.
- Academic, HoD, HoS, and School Operations role boundaries.
- Department-scoped HoD data isolation.
- Academic confirmation, review submission, duplicate submission, and anomaly blocking.
- Import validation, oversized input rejection, malformed metric rejection, and failed distribution handling.
- Visualization, export, audit history, and report-history permissions.
- Staff import, staff profile update, and role-assignment replacement.
- Native Django RBAC permission contracts.

### MVP Automated Regression Testing

After each final workflow change, the team updated and reran automated MVP
regression coverage to protect the workload flow from breaking. The regression
focus is the end-to-end path:

```text
School Operations imports workload
-> School Operations distributes workload
-> Academic confirms or submits a review request
-> HoD or HoS reviews the request
-> audit, export, and analytics remain consistent
```

From 18 May 2026 to 21 May 2026, the final main-branch QA work was integrated
through two main PRs:

- [PR #65 fix-email-notifications](https://github.com/hieunguyen0802/uwa-capstone-group19/pull/65)
- [PR #66 fix-band-validation](https://github.com/hieunguyen0802/uwa-capstone-group19/pull/66)

### Live-Stack Smoke Tests

Smoke tests run against the isolated Docker test stack and verify that the
deployed backend, database, seeded users, login, and role APIs work together.
The suite is in [backend/tests_smoke/test_smoke_e2e.py](backend/tests_smoke/test_smoke_e2e.py)
and contains 13 tests.

Start and seed the test stack:

```bash
cp .env.test.example .env.test
docker compose --env-file .env.test -f docker-compose.test.yml -p workload-test up --build -d
docker compose --env-file .env.test -f docker-compose.test.yml -p workload-test exec backend python manage.py initialize_rbac
docker compose --env-file .env.test -f docker-compose.test.yml -p workload-test exec backend python manage.py sync_staff_groups
docker compose --env-file .env.test -f docker-compose.test.yml -p workload-test exec backend python manage.py seed_smoke
```

Run smoke tests:

```bash
cd backend
pytest tests_smoke/test_smoke_e2e.py -v
```

### Browser E2E Tests

Browser tests are in [e2e/test_workload_workflow.py](e2e/test_workload_workflow.py)
and contain 3 Playwright tests covering the main MVP workload workflow.

Run them from the repository root after the frontend and backend are available:

```bash
pytest e2e/ --headed --slowmo=800 -v
```

### Security And Access-Control Tests

Security test coverage is included in the backend automated suite. It verifies:

- All API views declare permissions.
- Only explicit login and OTP endpoints are public.
- Unauthenticated protected requests return `401`.
- Wrong-role protected requests return `403`.
- Inactive staff tokens cannot access protected endpoints.
- Password login, OTP request, OTP verification, and import endpoints are rate-limited.
- Oversized staff/workload imports and malformed payloads are rejected before persistence.
- Production-facing cookie and frame defaults are explicitly configured.
- Native Django group/permission checks do not fall back to stale staff role fields.

## Common Commands

```bash
# Start services
docker compose up --build

# Start services in the background
docker compose up --build -d

# Stop services but keep database data
docker compose down

# Stop services and delete local database data
docker compose down -v

# View backend logs
docker compose logs -f backend

# View frontend logs
docker compose logs -f frontend

# Run migrations manually
docker compose exec backend python manage.py migrate

# Rebuild RBAC groups and permissions
docker compose exec backend python manage.py initialize_rbac
docker compose exec backend python manage.py sync_staff_groups

# Open Django shell
docker compose exec backend python manage.py shell

# Run backend tests
docker compose exec backend python manage.py test api

# Seed smoke-test data
docker compose exec backend python manage.py seed_smoke
```

## Troubleshooting

### Local Database Is Out Of Sync

If migrations fail because an expected table such as `workload_reports` is
missing, the local Docker PostgreSQL volume is probably inconsistent. For local
development where the data does not need to be preserved:

```bash
docker compose down -v
docker compose up --build
docker compose exec backend python manage.py seed_smoke
```

If Docker keeps reusing old containers:

```bash
docker compose down -v --remove-orphans
docker compose up --build
```

### Port Already In Use

Default local ports:

- Frontend: `3000`
- Backend: `8000`
- PostgreSQL: `5433`
- pgAdmin: `5050`

If PostgreSQL or pgAdmin conflicts, edit `.env`:

```env
DB_PORT=5434
PGADMIN_PORT=5051
```

Then restart:

```bash
docker compose down
docker compose up --build
```

### OTP Email Does Not Send Locally

For local development, use the console email backend in `.env`:

```env
EMAIL_BACKEND=django.core.mail.backends.console.EmailBackend
EMAIL_HOST=localhost
EMAIL_PORT=25
EMAIL_USE_TLS=false
EMAIL_HOST_USER=
EMAIL_HOST_PASSWORD=
DEFAULT_FROM_EMAIL=noreply@workload.local
```

OTP messages will print in backend logs:

```bash
docker compose logs -f backend
```

## Git Workflow

```bash
git checkout main
git pull
git checkout -b feature/your-feature-name

# Make changes, test locally, then commit
git status
git add <files>
git commit -m "Describe the change"
git push origin feature/your-feature-name
```

Open a pull request into `main` after pushing the feature branch.
