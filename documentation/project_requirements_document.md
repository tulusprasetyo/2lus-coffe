# Project Requirements Document (PRD) for 2lus-coffe

## 1. Project Overview

“2lus-coffe” is a full-stack web application starter template designed for coffee-related businesses. It leverages Next.js 13+ (App Router) for a modular front end, `better-auth` for secure user authentication, Drizzle ORM with PostgreSQL for type-safe data persistence, and a modern responsive UI built on `shadcn/ui` and Tailwind CSS. Dockerization is included out of the box to simplify local development and streamline deployment.

The template is built to accelerate feature development by providing a battle-tested foundation: user sign-up/sign-in flows, protected dashboards, theming with dark mode, and preconfigured linting/formatting tools. Success is measured by how quickly a development team can add dynamic business logic (e.g., coffee metrics, orders, user profiles) without worrying about basic setup or security gaps.

## 2. In-Scope vs. Out-of-Scope

**In-Scope (Version 1.0)**
- Next.js 13 App Router setup with file-system routing
- User authentication (sign-up, sign-in, session management) via `better-auth`
- Protected dashboard layout (header, sidebar, main content)
- Responsive UI components from `shadcn/ui` styled with Tailwind CSS
- Dark mode toggle using `next-themes`
- PostgreSQL integration via Drizzle ORM and Drizzle Kit migrations
- Docker and `docker-compose` configuration for app + database
- ESLint and Prettier configurations for code consistency
- Utility functions (`cn`, theme hooks) and TypeScript types

**Out-of-Scope (Later Phases)**
- Dynamic dashboard data fetched from the database (currently uses static JSON)
- Password reset / “Forgot Password” flow
- Email verification on sign-up
- OAuth or social login integrations
- Automated testing (unit, integration, E2E)
- CI/CD pipelines (e.g., GitHub Actions) and production deployment scripts beyond Docker
- Advanced performance optimizations (caching, image CDN)

## 3. User Flow

A new user lands on the application’s home page and clicks “Sign Up.” They are taken to `/sign-up`, where the form fields are built with `react-hook-form` and custom `shadcn/ui` inputs. After entering an email and password and submitting, the form calls the Next.js API route at `/api/auth/[...all]`, which uses `better-auth` to create a new user and session. Upon successful registration, the user is redirected to the protected `/dashboard` route.

Once authenticated, the dashboard layout renders a top header and a sidebar navigation component. In the main content area, the user sees cards and tables (currently powered by static `data.json`) summarizing coffee metrics. They can toggle dark mode via a switch, navigate between dashboard sections (e.g., Orders, Settings), and log out via a button that invalidates their session and redirects them back to the sign-in page.

## 4. Core Features

- **User Authentication**: Sign-up, sign-in, session cookies, secure password hashing via `better-auth`.  
- **Protected Routes**: Dashboard and any future pages behind authentication checks.  
- **Responsive UI & Theming**: `shadcn/ui` components with Tailwind CSS; light/dark mode toggler.  
- **Dashboard Layout**: Header, sidebar navigation, content area for business metrics.  
- **Form Handling**: Validation and state management with `react-hook-form`.  
- **Database Layer**: Drizzle ORM for type-safe queries; PostgreSQL for storage; Drizzle Kit migrations.  
- **API Routes**: Next.js API endpoints under `app/api` to handle auth and future data operations.  
- **Dockerization**: `Dockerfile` and `docker-compose.yaml` configure app and PostgreSQL services.  
- **Developer Tooling**: ESLint, Prettier, TypeScript, and environment variable management (`.env.example`).

## 5. Tech Stack & Tools

Frontend:
- Next.js 13+ (App Router)
- React 18
- TypeScript
- Tailwind CSS
- shadcn/ui (Radix UI primitives)
- react-hook-form
- next-themes

Backend:
- Next.js API Routes
- better-auth for authentication
- PostgreSQL
- Drizzle ORM & Drizzle Kit for migrations

Infrastructure & DevOps:
- Docker & docker-compose
- ESLint & Prettier
- `.env` for environment variables
- Node.js v16+ runtime

IDE & Plugins (suggested):
- VS Code with ESLint, Prettier, and Tailwind CSS IntelliSense extensions

## 6. Non-Functional Requirements

Performance:
- API response time under 200ms for auth endpoints
- Initial dashboard load under 2 seconds on a 4G connection

Security:
- HTTPS enforced in production
- Secure, HTTP-only cookies for sessions
- Validation on client and server to prevent XSS/SQL injection
- OWASP Top 10 compliance (basic measures)

Usability:
- Responsive design for mobile, tablet, desktop
- Accessible (ARIA roles, keyboard navigation)
- Clear error messages on form validation failures

Maintainability:
- Consistent code style via ESLint/Prettier
- TypeScript for type safety
- Modular directory structure for discoverability

## 7. Constraints & Assumptions

- Assumes Node.js v16+ and Docker installed on developer machines.
- Requires environment variables: `DATABASE_URL`, `AUTH_SECRET`, etc., provided via `.env`.
- Relies on Drizzle ORM, which assumes PostgreSQL 12+.
- Assumes users will customize static dashboard data into real queries in future phases.
- No external AI or third-party analytics integrations in V1.

## 8. Known Issues & Potential Pitfalls

- **Static Dashboard Data**: Currently uses `app/dashboard/data.json`. Developers must replace this with a real API route and database query to serve dynamic content.
- **Migration Conflicts**: Drizzle Kit migrations can fail if schema files are modified without generating new migration scripts. Always run `drizzle-kit generate` after schema updates.
- **Auth Rate Limiting**: `better-auth` does not include rate limiting out of the box. Consider adding middleware to throttle repeated login attempts.
- **Container Port Collisions**: Docker Compose uses default ports (3000, 5432). If in use locally, ports must be remapped.
- **Tailwind Purge**: Unused CSS may not be purged if component paths aren’t included in `tailwind.config.ts`. Ensure all JSX/TSX paths are specified.

**Mitigation Guidelines**:
- Replace static JSON early with `GET /api/dashboard/data` fetching real data.
- Add centralized error-handling middleware in API routes.
- Document migration and Docker port instructions in `README.md`.
- Incorporate rate-limiting libraries (e.g., `express-rate-limit`) into custom middleware for API routes.
- Update Tailwind config whenever new file paths are added.

---
This PRD provides a clear, unambiguous blueprint for the AI model to generate subsequent technical documents (Tech Stack Document, Frontend Guidelines, Backend Structure, etc.) without guesswork.