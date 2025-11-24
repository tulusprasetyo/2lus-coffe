# Frontend Guideline Document for 2lus-coffe

This document outlines the frontend architecture, design principles, and technologies used in the 2lus-coffe starter kit. It’s written in everyday language so that anyone on the team—technical or not—can understand how the frontend is set up and why.

## 1. Frontend Architecture

### Overview
- **Framework:** Next.js 13+ (App Router)
- **UI Library:** shadcn/ui (Radix UI primitives styled with Tailwind CSS)
- **Styling:** Tailwind CSS (utility-first approach)
- **Forms:** react-hook-form
- **Theming:** next-themes (light/dark mode)
- **Language:** TypeScript

### How It’s Organized
- **app/**: Contains page components, layouts, and API routes. Uses file-based routing and distinguishes server and client components automatically.
- **components/**: Houses reusable UI pieces. Subfolders separate generic UI (`components/ui`) from dashboard-specific parts (`components/dashboard`).
- **hooks/**: Custom React hooks (e.g., theme toggler).
- **lib/**: Helper functions and core setup (authentication logic, utility methods).
- **db/**: Drizzle ORM setup, schema definitions.
- **docker/**: Docker and Docker Compose files for local and production environments.

### Scalability, Maintainability & Performance
- **Scalability:** File-based routing and modular directories let you add new pages and features without complex config. Drizzle ORM keeps database code type-safe and predictable.
- **Maintainability:** Consistent code style (ESLint, Prettier) and TypeScript types catch errors early. shadcn/ui gives a library of accessible, headless components that you can style your way.
- **Performance:** Next.js server-side rendering (SSR) and static generation (SSG) out of the box. Tailwind’s JIT compilation keeps CSS small.

## 2. Design Principles

1. **Usability:** Intuitive interactions—sign-up, sign-in, and navigation follow familiar web patterns.
2. **Accessibility:** shadcn/ui builds on Radix UI, which enforces ARIA attributes and keyboard support. Color contrasts and focus outlines are carefully considered.
3. **Responsiveness:** Fluid layouts and utility classes in Tailwind ensure the UI adapts from mobile to desktop smoothly.
4. **Consistency:** A shared color palette, fonts, and component styles keep every part of the app feeling like it belongs.
5. **Simplicity:** Minimal, modern design that avoids clutter. Users find what they need quickly.

**Application in UI:**
- Forms show inline validation messages.
- Dark mode toggle persists across sessions.
- Dashboard layout uses a fixed sidebar + fluid content area.

## 3. Styling and Theming

### CSS Methodology
- **Tailwind CSS** (utility-first) removes the need for BEM or SMACSS. You style components by applying semantic utility classes.
- **Tailwind Config:** Central `tailwind.config.ts` defines breakpoints, colors, fonts, and dark mode strategy (`class`-based toggling).

### Theming
- **Library:** next-themes controls light/dark switching.
- **Implementation:** Wrap your app in a `<ThemeProvider>` and add `<ThemeToggle />` in the header.
- **Persistence:** User’s choice stored in localStorage and applied on page load.

### Visual Style
- **Overall Style:** Modern flat design with subtle glassmorphism accents on cards and modals for depth.
- **Glass Accent:** Semi-transparent backgrounds with backdrop blur on overlays and modals.

### Color Palette
- Primary (Coffee Brown): #6B4E16
- Secondary (Latte Beige): #D4A373
- Accent (Cream): #C29979
- Background Light: #F5F1EA
- Background Dark: #1A1A1A
- Text Dark: #333333
- Text Light: #FFFFFF
- Success: #4CAF50
- Error: #F44336
- Info: #2196F3

### Fonts
- **Primary Font:** Inter, a clean, highly legible sans-serif for body text.
- **Secondary Font (Headings):** Playfair Display or any serif for a touch of elegance (optional).
- **Fallbacks:** system-ui, sans-serif.

## 4. Component Structure

### Organization
- **Atomic to Composite:** Small building blocks (buttons, inputs) live in `components/ui/`; larger, feature-specific pieces (sidebar, dashboard cards) live in `components/dashboard/`.
- **File Naming:** Each component in its own folder with `index.tsx` and `styles.{ts,json}` if needed.

### Reusability & Maintenance
- **Headless First:** shadcn/ui gives unstyled components—apply Tailwind classes for your brand look.
- **Props & Slots:** Components accept props for styling overrides and slots for children content.
- **Storybook (Future):** Consider adding Storybook to document and visually test components in isolation.

## 5. State Management

### Current Approach
- **Local State:** React’s `useState` for simple UI toggles and form state under react-hook-form.
- **Context API:** next-themes uses Context to share theme state across the tree.

### When to Add More
- For complex cross-component state (e.g., real-time dashboard filters), consider lightweight libraries like **Zustand** or **Jotai**.
- For global business data, you can leverage server-side props and React Query (or SWR) for caching and synchronization.

## 6. Routing and Navigation

### Routing
- **File-Based (App Router):** `app/` directory dictates URL structure—folders become routes, `layout.tsx` wraps sub-routes.
- **Group Folders:** `(auth)` groups sign-in and sign-up under `/sign-in` and `/sign-up`. `dashboard` folder houses protected routes.

### Navigation
- **Dashboard Sidebar:** A vertical menu built with shadcn/ui’s `ScrollArea`, `Button`, and `Link` components.
- **Linking:** Use Next.js `<Link>` for client-side transitions.
- **Protected Routes:** Middleware (or client-side check) redirects unauthenticated users from `/dashboard` back to `/sign-in`.

## 7. Performance Optimization

- **Code Splitting & Lazy Loading:** Next.js automatically splits code by route. For large components, use `dynamic(() => import('...'), { ssr: false })`.
- **Image Optimization:** Use Next.js `<Image>` to serve properly sized, lazy-loaded images.
- **Font Optimization:** Load only necessary font weights via Google Fonts or a self-hosted font loader.
- **CSS Tree-Shaking:** Tailwind’s JIT removes unused classes in production builds.
- **Caching & CDN:** Serve static assets from a CDN (e.g., Vercel CDN) for faster global delivery.

## 8. Testing and Quality Assurance

### Unit & Integration Tests
- **Jest or Vitest + React Testing Library** for:
  - Form validation logic
  - Utility functions (e.g., `cn` from `lib/utils.ts`)
  - Individual components (buttons, inputs)

### End-to-End (E2E) Tests
- **Cypress or Playwright** for user flows:
  - Sign-up and sign-in
  - Dashboard data display
  - Theme toggling

### Linters & Formatters
- **ESLint** with TypeScript rules and Next.js plugin enforces best practices.
- **Prettier** for consistent code style.
- **Pre-commit Hooks:** Husky + lint-staged to run checks before commits.

## 9. Conclusion and Overall Frontend Summary

The 2lus-coffe frontend is built for clarity, speed, and growth. By leveraging Next.js App Router, Tailwind CSS, shadcn/ui, and TypeScript, it provides a solid, coherent foundation that’s both developer- and user-friendly. Key takeaways:

- **Modular Setup:** Easy to navigate and extend.
- **Modern UI:** Accessible, responsive, and themeable.
- **Solid Foundations:** Type safety, linting, containerization, and performance optimizations are in place from day one.
- **Future-Ready:** Clear paths for adding state management, testing, and dynamic data.

With these guidelines, any new team member or stakeholder can quickly grasp how the frontend works and contribute with confidence.