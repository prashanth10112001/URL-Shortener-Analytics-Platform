# Linkly

Linkly is a full-stack URL shortener built with FastAPI and React. It supports account-based link management, short-link redirects, expiration dates, Redis-backed rate limiting, and click analytics.

## Features

- Shorten and redirect long URLs
- Optional account association for shortened links
- Register and log in with JWT authentication
- View, delete, and set expiration times for owned links
- Track total clicks, unique visitors, timestamps, IP addresses, user agents, and referrers
- Search and sort click records
- Redis token-bucket rate limiting
- Responsive light and dark interface
- PostgreSQL migrations with Alembic

## Tech Stack

**Frontend:** React 19, TypeScript, Vite, Tailwind CSS, React Router, React Hook Form, Zod, Axios

**Backend:** FastAPI, SQLModel/SQLAlchemy, PostgreSQL, Redis, Alembic, PyJWT

**Deployment:** Vercel for the frontend and Render or another Python host for the backend

## Architecture

```mermaid
flowchart LR
    Visitor[Visitor / browser] --> Web[React frontend]
    Web -->|HTTPS API requests| API[FastAPI]
    API --> Auth[Auth and URL API]
    Auth --> Services[Services and repositories]
    Services -->|users, URLs, clicks| DB[(PostgreSQL)]
    Services -->|URL cache| Cache[(Redis)]
    Auth -->|rate-limit checks| Cache
    Visitor -->|short-link request| API
    API -->|302 redirect| Destination[Original website]
    API -.->|record click in background| DB
```

The frontend handles the user interface and calls the API. FastAPI routes requests through services and repositories, keeping HTTP handling separate from application and data-access logic. PostgreSQL stores durable user, URL, and click records. Redis is used for both URL caching and shared rate-limit state.

## How a Short Link Works

```mermaid
flowchart TD
    A[Submit long URL] --> B[FastAPI checks Redis token bucket]
    B -->|Allowed| C[Save URL in PostgreSQL]
    C --> D[Encode database ID as Base62 short code]
    D --> E[Return short link]
    B -->|Limit exceeded| F[Return HTTP 429]

    G[Open short link] --> H{Short code in Redis cache?}
    H -->|Yes| I[Get original URL]
    H -->|No| J[Decode Base62 code to database ID]
    J --> K[Load URL from PostgreSQL]
    K --> L{URL exists and is not expired?}
    L -->|Yes| M[Cache URL until expiry, up to 1 hour]
    M --> I
    L -->|No| N[Return not-found or expired response]
    I --> O[Send HTTP 302 redirect]
    O -.-> P[Record click analytics in background]
```

### Why This Architecture

- **PostgreSQL** provides durable, relational storage for users, links, ownership, expirations, and analytics.
- **Redis** keeps frequently used redirects fast and holds shared token-bucket state so rate limiting works across backend instances.
- **Base62 IDs** produce compact short codes from database record IDs without a separate code-generation service.
- **FastAPI with service and repository layers** keeps API concerns, business rules, and persistence organized and testable.
- **A separate React frontend** can be deployed and scaled independently from the API.

## Project Structure

```text
backend/       FastAPI application, services, models, migrations, and tests
frontend/      React and TypeScript application
docker-compose.yml
               PostgreSQL and Redis development services
DEPLOYMENT.md  Production deployment guide
```

## Local Setup

### 1. Configure the environment

Create the backend environment file from the example:

```bash
Copy-Item .env.example .env
Copy-Item frontend/.env.example frontend/.env.local
```

Update `.env` with a database password and a strong `SECRET_KEY`. Generate a key with:

```bash
openssl rand -hex 32
```

At minimum, the backend needs `BASE_URL`, `FRONTEND_BASE_URL`, `CORS_ORIGINS`, `DATABASE_URL`, PostgreSQL settings, `REDIS_URL`, rate-limit settings, and `SECRET_KEY`.

### 2. Start PostgreSQL and Redis

From the repository root:

```bash
docker compose up -d
```

This starts PostgreSQL on port `5432` and Redis on port `6379`.

### 3. Start the backend

```bash
cd backend
python -m venv venv

# Windows
venv\Scripts\Activate.ps1

pip install -r requirements.txt
alembic upgrade head
uvicorn app.main:app --reload
```

The API will run at `http://localhost:8000`. Interactive API documentation is available at `http://localhost:8000/docs`.

### 4. Start the frontend

In another terminal:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. The Vite development server proxies `/api`, `/auth`, and `/health` to the backend.

## Running Tests

Backend tests:

```bash
cd backend
pytest -v
pytest --cov=app --cov-report=term-missing
```

Frontend checks:

```bash
cd frontend
npm run typecheck
npm run lint
npm run build
```

## Main API Routes

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/health` | Check PostgreSQL and Redis health |
| `POST` | `/auth/register` | Create an account |
| `POST` | `/auth/login` | Log in and receive a JWT |
| `GET` | `/auth/me` | Get the authenticated user |
| `POST` | `/api/shorten` | Create a short link |
| `GET` | `/{code}` | Redirect to the original URL |
| `GET` | `/api/my-urls` | List the user's links |
| `GET` | `/api/stats/{code}` | Get aggregate link statistics |
| `GET` | `/api/stats/{code}/clicks` | Get paginated click records |
| `PATCH` | `/api/urls/{code}/expiration` | Update or remove link expiration |
| `DELETE` | `/api/urls/{code}` | Delete a link |

## Deployment

Production setup for Vercel and Render is documented in [DEPLOYMENT.md](DEPLOYMENT.md).

Before deployment, set the frontend API origin and the backend database, Redis, CORS, base URL, frontend URL, JWT secret, and rate-limit values. Never commit real credentials or put secrets in `VITE_*` variables.
