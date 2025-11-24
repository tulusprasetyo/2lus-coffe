# Tech Stack Document for 2lus-coffe

This document explains, in everyday language, the technology choices behind the “2lus-coffe” full-stack starter template. It’s designed so that anyone—technical or not—can understand why each tool or service was chosen and how they work together to build a solid, scalable web application.

---

## Frontend Technologies

Our frontend (what users see and interact with) uses modern tools to deliver a fast, responsive, and polished experience:

- **Next.js 13+ (App Router)**
  - A React-based framework that handles page routing, server-side rendering (SSR), and static site generation (SSG) automatically based on folder structure.
  - Helps pages load quickly and improves search engine visibility.

- **React**
  - A popular JavaScript library for building user interfaces in a modular way using components.
  - Encourages reusable pieces of UI (buttons, forms, cards, etc.).

- **shadcn/ui + Radix UI primitives**
  - A collection of pre-built, accessible components (dialogs, menus, tables) that come unstyled.
  - Radix UI ensures accessibility best practices; shadcn/ui applies Tailwind styling on top.

- **Tailwind CSS**
  - A utility-first CSS framework that provides small, composable classes (e.g., `bg-blue-500`, `p-4`) to style elements.
  - Speeds up design work and keeps styling consistent.

- **react-hook-form**
  - Manages form state, validation, and submission in an efficient, lightweight way.
  - Improves form performance by minimizing re-renders.

- **next-themes**
  - Handles light/dark mode toggling effortlessly.
  - Automatically persists user’s theme preference.

- **TypeScript**
  - A superset of JavaScript that adds types (e.g., string, number) to catch errors early.
  - Enhances developer confidence and reduces runtime bugs.

**How this enhances user experience:**
- **Speed**: Server-side rendering and pre-rendering with Next.js make pages load faster.
- **Consistency**: Tailwind and shadcn/ui ensure a unified look and feel.
- **Accessibility**: Radix UI components follow best practices for keyboard and screen-reader support.
- **Theming**: Built-in dark mode improves comfort for users in low-light settings.

---

## Backend Technologies

Our backend (the server side that handles data, logic, and security) combines reliable, type-safe tools:

- **Next.js API Routes**
  - Built-in endpoints where we write server-side logic (e.g., sign-in, sign-up).
  - Eliminates need for a separate server framework.

- **better-auth**
  - Manages user authentication, including password hashing, session creation, and cookie handling.
  - Integrates directly in Next.js API routes for a seamless developer experience.

- **PostgreSQL**
  - A powerful, open-source relational database to store user accounts, sessions, and future data (e.g., coffee orders).

- **Drizzle ORM + Drizzle Kit**
  - A type-safe Object-Relational Mapper (ORM) that lets us interact with PostgreSQL as if it were native TypeScript objects.
  - Drizzle Kit handles database schema migrations automatically, ensuring everyone’s database is in sync.

- **TypeScript** (also on the backend)
  - Ensures API logic, database queries, and authentication code are all type-checked.

**How these components work together:**
1. A user submits a sign-in form (frontend).
2. The form data is sent to a Next.js API route.
3. `better-auth` checks credentials against the PostgreSQL database via Drizzle ORM.
4. On success, a secure session is created and stored in a cookie.
5. Protected pages (like the dashboard) verify that session before rendering data.

---

## Infrastructure and Deployment

To keep development and deployment smooth and predictable, we rely on containers and standard tools:

- **Docker & docker-compose**
  - Encapsulate the application and its PostgreSQL database in containers.
  - Ensures that "it works on my machine" really means it works everywhere the containers run.
  - Simplifies onboarding: one command (`docker-compose up`) gets everything running locally.

- **Git & GitHub (Version Control)**
  - Tracks code changes, enables collaboration, and provides a history of who changed what and when.

- **CI/CD (Continuous Integration / Continuous Deployment)**
  - While the starter kit doesn’t include a specific pipeline, it’s designed to plug into services like GitHub Actions, GitLab CI, or Vercel.
  - Automates testing, building, and deploying so you can deliver updates safely and quickly.

- **ESLint & Prettier**
  - ESLint checks code for potential errors and enforces style rules.
  - Prettier automatically formats code, keeping style consistent across the team.

- **Environment Variables (.env)**
  - Sensitive data (database URL, authentication secrets) live in environment variables.
  - The `.env.example` file shows which variables are needed without exposing real values.

**Benefits to reliability and scalability:**
- **Consistency**: Docker ensures all environments (development, staging, production) match.
- **Quality**: Linters and formatters catch issues before they become bugs.
- **Speed**: CI/CD automates repetitive tasks, so deployments are fast and reliable.

---

## Third-Party Integrations

Currently, the starter kit focuses on core functionality without external services, but it’s structured to add them easily:

- **better-auth** (Authentication)
  - Already covers user sign-up/in, session management.

- **Potential future integrations:**
  - **Payment Processors** (e.g., Stripe) for online orders.
  - **Analytics Tools** (e.g., Google Analytics, Plausible) to track user behavior.
  - **Email Services** (e.g., SendGrid) for things like password resets.

**How they enhance functionality:**
- Payments let customers buy coffee online.
- Analytics help you understand and improve the user journey.
- Email services keep communication secure and reliable.

---

## Security and Performance Considerations

We’ve built in several safeguards and optimizations to protect users and keep things running smoothly:

- **Authentication Security**
  - Passwords are hashed before storage.
  - Sessions use secure, HTTP-only cookies to prevent JavaScript access.
  - Environment variables keep secrets out of version control.

- **Data Protection**
  - PostgreSQL is configured to require authentication.
  - Drizzle’s parameterized queries prevent SQL injection.

- **Access Control**
  - Protected routes (dashboard) check for a valid session before serving data.

- **Performance Optimizations**
  - Next.js SSR/SSG reduces time-to-first-byte (TTFB).
  - Docker container images can be built with multi-stage builds to keep them small.
  - Tailwind’s "purge" feature removes unused CSS in production bundles.
  - React-hook-form avoids excessive re-rendering on forms.

- **Future Enhancements**
  - **Caching**: Add Redis or in-memory caching for frequently read data.
  - **Rate Limiting**: Protect authentication endpoints from brute-force attacks.
  - **Monitoring & Logging**: Use tools like Sentry or Datadog for real-time error tracking and performance metrics.

---

## Conclusion and Overall Tech Stack Summary

**Recap of our core choices:**

- Frontend: Next.js 13+, React, shadcn/ui, Tailwind CSS, react-hook-form, next-themes, TypeScript
- Backend: Next.js API Routes, better-auth, PostgreSQL, Drizzle ORM & Drizzle Kit, TypeScript
- Infrastructure: Docker & docker-compose, Git & GitHub, ESLint & Prettier, environment variables
- Security & Performance: hashed passwords, secure cookies, parameterized queries, SSR/SSG, CSS purging

These technologies were chosen to:

- **Speed up development** with a ready-made boilerplate.
- **Ensure reliability** through type safety, containerization, and best practices.
- **Deliver a polished user experience** with responsive UI, theming, and accessibility.
- **Lay a solid foundation** that can grow with your coffee business—whether you add payments, advanced analytics, or more complex dashboards.

With this stack, "2lus-coffe" is more than just a template; it’s a springboard for a secure, scalable, and beautiful web application that can serve coffee lovers everywhere.
