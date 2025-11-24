# 2lus-coffe Backend Structure Document

This document outlines the backend setup for the 2lus-coffe starter kit. It is written in everyday language to ensure anyone—technical or not—can understand how the backend is organized, hosted, and maintained.

## 1. Backend Architecture

**Overall Design**
The backend lives inside the Next.js 13+ App Router. All server logic—authentication, database queries, sessions—runs in Next.js API routes. This keeps frontend and backend together in one codebase while still separating concerns.

**Key Patterns and Frameworks**
- File-based routing (Next.js App Router) for both pages and API endpoints
- Modular folder structure: `app/(auth)` for auth pages, `app/api` for server logic
- Type-safe database interactions via Drizzle ORM
- Authentication and session management by better-auth
- Containerization with Docker and `docker-compose` for consistency across environments

**Scalability, Maintainability, Performance**
- **Scalability:** You can run multiple container instances behind a load balancer. The database is separate (PostgreSQL), so you can scale the app servers independently.
- **Maintainability:** Code is organized by feature (auth, dashboard, database). TypeScript and ESLint/Prettier enforce consistency.
- **Performance:** Next.js Server Components reduce client bundle sizes. Drizzle ORM is lightweight and only runs necessary queries.

**Backend Tech Stack**
- Node.js (runtime)
- Next.js 13+ (App Router)
- TypeScript
- better-auth (authentication)
- Drizzle ORM & Drizzle Kit (database and migrations)
- PostgreSQL (relational database)
- Docker & docker-compose (containerization)
- ESLint & Prettier (code quality)

## 2. Database Management

**Database Type & System**
- Relational database (SQL)
- PostgreSQL

**How Data Is Structured & Stored**
- Users, sessions, and related tables are defined via Drizzle ORM schema files.
- Migrations (schema changes) are managed by Drizzle Kit, ensuring that local, staging, and production databases stay in sync.

**Data Access & Practices**
- All queries go through Drizzle ORM for type safety and protection against SQL injection.
- Connection pooling is handled by the underlying PostgreSQL client.
- Environment variables (`DATABASE_URL`) keep credentials out of code.

## 3. Database Schema

Below is an example of the main tables (in SQL). These are defined in `db/schema/auth.ts` via Drizzle, but shown here in plain SQL for clarity:

Users table:
```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

Sessions table:
```sql
CREATE TABLE sessions (
  id SERIAL PRIMARY KEY,
  user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  session_token VARCHAR(255) UNIQUE NOT NULL,
  expires_at TIMESTAMP WITH TIME ZONE NOT NULL
);
```

These tables store credentials and active sessions. You can extend them (e.g., add `email_verified`, `role`, or other business fields) by updating the Drizzle schema and running a new migration.

## 4. API Design and Endpoints

The project uses RESTful API routes provided by Next.js. Each endpoint lives under `app/api`.

**Key Endpoints**
- **Authentication:** `POST /api/auth/sign-up`
  - Creates a new user account (hashes password, stores user).
- **Authentication:** `POST /api/auth/sign-in`
  - Verifies credentials, creates a session cookie.
- **Protected Data (future):** `GET /api/dashboard/data`
  - Intended to fetch coffee-related metrics for the dashboard.

**How Communication Works**
1. Frontend form submits to an API route.
2. The API route uses better-auth (configured in `lib/auth.ts`) to handle logic.
3. Drizzle ORM reads/writes to PostgreSQL.
4. A session cookie is set on successful login, restricting access to `/dashboard` pages.

## 5. Hosting Solutions

**Local Development**
- Docker Compose spins up two containers: the Next.js app and PostgreSQL.
- A `.env` file provides database URL, authentication secrets.

**Production Options**
- **Vercel:** Deploys the Next.js app with zero-config, built-in CDN, auto-scaling.
- **Container Platforms:** AWS ECS / DigitalOcean App Platform / Google Cloud Run can run your Docker image directly.
- **Managed Database:** Use services like AWS RDS, Railway, or ElephantSQL for PostgreSQL.

**Benefits**
- **Reliability:** Managed services guarantee high uptime.
- **Scalability:** App servers and database instances can scale independently.
- **Cost-effectiveness:** Pay as you go with managed clouds, or run small VMs for low cost.

## 6. Infrastructure Components

- **Load Balancer:** (In production) Routes traffic to multiple container instances to distribute load.
- **Content Delivery Network (CDN):** Vercel’s built-in CDN or Cloudflare for static assets and images, reducing latency.
- **Caching:** Next.js built-in caching strategies; optional layer in front of API (e.g., Redis) for heavy queries.
- **Reverse Proxy (optional):** Nginx or Traefik in front of containers for SSL termination and path-based routing.

All pieces work together to yield fast responses, fault tolerance, and a consistent experience worldwide.

## 7. Security Measures

- **Authentication & Sessions:** better-auth handles password hashing (bcrypt) and secure, HTTP-Only cookies.
- **Data Encryption:** Use HTTPS in production; the database URL can include SSL options.
- **Environment Variables:** Secrets (JWT keys, DB credentials) live in `.env` or secret managers.
- **Input Validation:** Drizzle ORM’s parameterized queries prevent SQL injection; `react-hook-form` helps validate on the frontend.
- **Access Control:** Protected routes in Next.js verify session cookie before rendering.
- **Further Recommendations:**
  - Rate limit login endpoints.
  - Implement CSRF protection for state-changing requests.
  - Enforce strong password rules and optional two-factor authentication.

## 8. Monitoring and Maintenance

- **Logging:** Use a server-side logger (e.g., Pino or Winston) to capture request logs and errors.
- **Error Tracking:** Integrate Sentry or a similar service for real-time alerts on crashes.
- **Metrics & Health Checks:** Use Prometheus/Grafana or New Relic to monitor CPU, memory, database connections.
- **Automatic Backups:** Schedule nightly dumps of the PostgreSQL database.
- **Dependency Updates:** Use Dependabot or Renovate to stay on top of security patches.

## 9. Conclusion and Overall Backend Summary

The 2lus-coffe backend is a clean, modern setup that:
- Uses Next.js API routes for a unified full-stack experience
- Leverages better-auth and Drizzle ORM for secure, type-safe data handling
- Runs in containers for consistent development and easy deployment
- Can be hosted on Vercel or any container platform with a managed PostgreSQL database

This structure supports fast feature development, scales with your user base, and maintains high security and performance. It provides a solid foundation—simply add your business logic, expand tables, and connect real data to turn the starter kit into a full coffee-business application.