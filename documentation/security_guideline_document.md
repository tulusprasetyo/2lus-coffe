# 2lus-coffe Security Guideline Document

This document outlines the security best practices and controls tailored to the `2lus-coffe` full-stack starter template. Adhering to these guidelines helps ensure a robust, maintainable, and secure application from development through production.

---

## 1. Authentication & Access Control

- **Secure Authentication with better-auth**
  - Verify that `better-auth` is initialized with a strong, securely-stored secret (avoid `process.env` in code; use a secrets manager).
  - Enforce strong password policies: minimum length (≥ 12 characters), complexity requirements, and periodic rotation if necessary.
  - Use Argon2 or bcrypt (configured in `better-auth`) with unique salts for hashing user passwords.

- **Session Management**
  - Configure cookies with `HttpOnly`, `Secure`, and `SameSite=Strict` attributes in production.
  - Enforce idle (e.g., 15 minutes) and absolute (e.g., 24 hours) session timeouts.
  - Implement logout endpoints that destroy server-side sessions and clear cookies.
  - Protect against session fixation by issuing new session IDs on privilege changes (e.g., after login).

- **Role-Based Access Control (RBAC)**
  - Define user roles (e.g., `admin`, `user`) early in your Drizzle ORM schema (`db/schema/auth.ts`).
  - Validate roles & permissions server-side in each protected API or page (e.g., in `app/dashboard/layout.tsx`).
  - Deny unauthorized requests by default (secure default deny). 

- **Multi-Factor Authentication (MFA)**
  - Plan to integrate an MFA option (TOTP or SMS) for high-privilege accounts.
  - Use libraries such as `otplib` for TOTP generation and verification.

---

## 2. Input Validation & Output Encoding

- **Server-Side Validation**
  - Validate all user inputs in API routes (`app/api/auth/[...all]/route.ts`, future `/api/dashboard/data`).
  - Use `zod` or `yup` schemas to define and enforce input contracts.

- **Prevent Injection Attacks**
  - Always use parameterized queries via Drizzle ORM to guard against SQL injection.
  - Sanitize any dynamic SQL fragments or raw queries.

- **Cross-Site Scripting (XSS) Mitigation**
  - Encode untrusted data in JSX templates using React’s built-in escaping mechanisms.
  - If rendering HTML, sanitize with a library like DOMPurify.

- **CSRF Protection**
  - Generate and validate anti-CSRF tokens for all state-changing POST/PUT/DELETE requests.
  - Leverage Next.js built-in `next/csrf` or custom middleware to enforce CSRF checks.

- **File Uploads (if applicable)**
  - Restrict allowed MIME types and file extensions.
  - Store uploads outside of the public webroot or on S3 with private ACLs.
  - Scan files for malware and disallow path traversal.

---

## 3. Data Protection & Privacy

- **Encryption in Transit**
  - Enforce HTTPS (TLS 1.2+) on all endpoints (frontend & API).
  - Redirect HTTP to HTTPS via `next.config.js` or reverse-proxy settings.

- **Encryption at Rest**
  - Ensure PostgreSQL disk encryption if supported by your hosting provider.
  - Use database-level encryption (e.g., pgcrypto) for sensitive fields beyond passwords.

- **Secrets Management**
  - Remove hardcoded secrets (DB credentials, JWT keys) from source code.
  - Use AWS Secrets Manager, HashiCorp Vault, or environment-specific CI/CD secret stores.

- **PII Handling**
  - Identify and mask or truncate PII before logging (e.g., email, full name).
  - Implement a data-retention policy: purge stale or test user data automatically.

---

## 4. API & Service Security

- **Rate Limiting & Throttling**
  - Protect authentication endpoints (`/api/auth/*`) with rate limits (e.g., 5 attempts per minute).
  - Use libraries like `express-rate-limit` (in a custom Next.js server) or Vercel Edge Middleware.

- **CORS Configuration**
  - In `next.config.js`, set `headers()` to allow only known origins for API routes.

- **Principle of Least Privilege**
  - Limit database user privileges (read/write only on necessary tables).
  - Grant minimal AWS/IaC roles required for deployments.

- **API Versioning**
  - Version your endpoints (e.g., `/api/v1/dashboard/data`) to manage breaking changes securely.

---

## 5. Web Application Security Hygiene

- **Security Headers**
  - Content-Security-Policy (CSP): restrict `script-src`, `style-src`, `connect-src` to trusted sources.
  - Strict-Transport-Security (HSTS): `max-age=63072000; includeSubDomains; preload`.
  - X-Content-Type-Options: `nosniff`; X-Frame-Options: `DENY` or CSP `frame-ancestors 'none'`.
  - Referrer-Policy: `no-referrer-when-downgrade` or stricter.

- **Cookie Security**
  - Set `Secure; HttpOnly; SameSite=Strict` on session cookies in `better-auth` config.

- **Subresource Integrity (SRI)**
  - For any third-party scripts/styles (e.g., CDN), include integrity hashes.

- **Disable Client-Side Debugging**
  - Ensure Next.js is built with `NODE_ENV=production`.
  - Remove source-map exposures in production builds.

---

## 6. Infrastructure & Configuration Management

- **Docker Security**
  - Use a minimal base image (e.g., `node:18-alpine`) and multi-stage builds.
  - Run the app as a non-root user inside the container.
  - Scan images with tools like Trivy or Clair.

- **Server Hardening**
  - Disable unnecessary services and close unused ports in your cloud VM or container host.
  - Keep the host OS, Docker Engine, and orchestration tools updated.

- **TLS Configuration**
  - Use Let’s Encrypt or a managed certificate with strong ciphers (AEAD, ECDHE).

---

## 7. Dependency Management

- **Lockfiles & Auditing**
  - Commit `package-lock.json` / `yarn.lock` for deterministic installs.
  - Integrate SCA tools (e.g., Dependabot, npm audit) in CI to detect CVEs.

- **Minimal Footprint**
  - Remove unused dependencies; review `dependencies` vs. `devDependencies`.

- **Regular Updates**
  - Schedule periodic dependency updates and test regressions in a staging environment.

---

## 8. CI/CD & DevOps Security

- **Automated Testing**
  - Unit tests (Jest/Vitest), integration tests, and E2E tests (Cypress/Playwright) guard against regressions.
  - Fail builds on security lint or audit errors.

- **Pipeline Secrets**
  - Store secrets in your CI/CD (GitHub Actions Secrets, GitLab CI variables) and never echo them in logs.

- **Change-Management**
  - Enforce branch protection, code reviews, and signed commits for critical branches.

- **Immutable Artifacts**
  - Build container images once and deploy the same artifact through all environments (dev → staging → prod).

---

## 9. Monitoring, Logging & Incident Response

- **Structured Logging**
  - Use a logger (e.g., Pino, Winston) with JSON output for easy ingestion by SIEMs.
  - Exclude PII and sensitive tokens from logs.

- **Health Checks & Alerts**
  - Implement readiness/liveness probes for containers.
  - Alert on high error rates, CPU/memory spikes, or rate-limit breaches.

- **Incident Response**
  - Define a playbook for compromised credentials, data breach, or DDoS attacks.
  - Practice regular security drills and tabletop exercises.

---

## Conclusion
This security guideline serves as a living document. Regularly review and update these controls as your `2lus-coffe` application evolves. Security is a continuous process—embed these practices into your development lifecycle to maintain a resilient, trustworthy platform.