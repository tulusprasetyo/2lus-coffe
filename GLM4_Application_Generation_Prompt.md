# GLM4.6 Application Generation Prompt
## 2lus-coffe Fullstack Application Template

### 🎯 **CONTEXT AND PERSONA**
You are an expert full-stack developer specializing in modern web applications. Your task is to generate a complete, production-ready fullstack application that replicates the architecture and functionality of the 2lus-coffe repository template. Focus on clean code, modern best practices, and comprehensive functionality.

---

## 📋 **PROJECT OVERVIEW**
Generate a modern fullstack application with the following specifications:

**Application Type**: Coffee Shop Management System with User Authentication
**Framework**: Next.js 15 with App Router
**Target**: Production-ready application with authentication, dashboard, and UI components

---

## 🛠️ **TECHNOLOGY STACK (Exact Versions Required)**

### Core Dependencies:
```json
{
  "next": "15.5.0",
  "react": "19.1.0",
  "react-dom": "19.1.0",
  "typescript": "^5"
}
```

### Authentication & Database:
```json
{
  "better-auth": "^1.3.7",
  "drizzle-orm": "^0.44.5",
  "drizzle-kit": "^0.31.4",
  "pg": "^8.16.3",
  "@types/pg": "^8.15.5"
}
```

### UI Framework:
```json
{
  "tailwindcss": "^4",
  "@tailwindcss/postcss": "^4",
  "@radix-ui/react-slot": "^1.2.3",
  "@radix-ui/react-accordion": "^1.2.12",
  "@radix-ui/react-alert-dialog": "^1.1.15",
  "@radix-ui/react-avatar": "^1.1.10",
  "@radix-ui/react-button": "^1.1.7",
  "@radix-ui/react-card": "^1.1.7",
  "@radix-ui/react-dialog": "^1.1.15",
  "@radix-ui/react-dropdown-menu": "^2.1.16",
  "@radix-ui/react-label": "^2.1.7",
  "@radix-ui/react-navigation-menu": "^1.2.14",
  "@radix-ui/react-progress": "^1.1.7",
  "@radix-ui/react-select": "^2.2.6",
  "@radix-ui/react-separator": "^1.1.7",
  "@radix-ui/react-sidebar": "^1.1.15",
  "@radix-ui/react-switch": "^1.2.6",
  "@radix-ui/react-tabs": "^1.1.13",
  "@radix-ui/react-tooltip": "^1.2.8",
  "class-variance-authority": "^0.7.1",
  "clsx": "^2.1.1",
  "tailwind-merge": "^3.3.1",
  "lucide-react": "^0.541.0",
  "@tabler/icons-react": "^3.34.1"
}
```

### Additional Libraries:
```json
{
  "@hookform/resolvers": "^5.2.1",
  "@tanstack/react-table": "^8.21.3",
  "next-themes": "^0.4.6",
  "react-hook-form": "^7.62.0",
  "zod": "^4.1.3",
  "sonner": "^2.0.7",
  "recharts": "^2.15.4"
}
```

---

## 📁 **PROJECT STRUCTURE REQUIREMENTS**

Create the following exact directory structure:

```
project-root/
├── app/
│   ├── globals.css
│   ├── layout.tsx
│   ├── page.tsx
│   ├── sign-in/
│   │   └── page.tsx
│   ├── sign-up/
│   │   └── page.tsx
│   ├── dashboard/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   └── theme.css
│   └── api/
│       └── auth/
│           └── [...all]/
│               └── route.ts
├── components/
│   ├── ui/
│   │   ├── [40+ shadcn/ui components]
│   │   ├── accordion.tsx
│   │   ├── alert-dialog.tsx
│   │   ├── button.tsx
│   │   ├── card.tsx
│   │   ├── dialog.tsx
│   │   ├── dropdown-menu.tsx
│   │   ├── form.tsx
│   │   ├── input.tsx
│   │   ├── label.tsx
│   │   ├── sidebar.tsx
│   │   ├── tabs.tsx
│   │   └── [all other components]
│   ├── app-sidebar.tsx
│   ├── auth-buttons.tsx
│   ├── chart-area-interactive.tsx
│   ├── data-table.tsx
│   ├── nav-documents.tsx
│   ├── nav-main.tsx
│   ├── nav-secondary.tsx
│   ├── nav-user.tsx
│   ├── section-cards.tsx
│   ├── site-header.tsx
│   ├── theme-provider.tsx
│   └── theme-toggle.tsx
├── db/
│   ├── index.ts
│   └── schema/
│       └── auth.ts
├── lib/
│   ├── auth.ts
│   ├── auth-client.ts
│   └── utils.ts
├── hooks/
│   └── use-mobile.ts
├── docker/
│   └── postgres/
│       └── init.sql
├── public/
│   ├── codeguide-logo.png
│   ├── next.svg
│   └── vercel.svg
├── package.json
├── tsconfig.json
├── tailwind.config.ts
├── next.config.ts
├── drizzle.config.ts
├── components.json
├── docker-compose.yaml
├── Dockerfile
├── .env.example
└── README.md
```

---

## 🔐 **AUTHENTICATION IMPLEMENTATION**

### Better Auth Configuration:
1. **Server Configuration** (`lib/auth.ts`):
```typescript
import { betterAuth } from "better-auth";
import { drizzleAdapter } from "better-auth/adapters/drizzle";
import { db } from "@/db";
import { account, session, user, verification } from "@/db/schema/auth";

export const auth = betterAuth({
    database: drizzleAdapter(db, {
        provider: "pg",
        schema: {
            user: user,
            account: account,
            session: session,
            verification: verification,
        }
    }),
    emailAndPassword: {
        enabled: true,
    },
});
```

2. **Client Configuration** (`lib/auth-client.ts`):
```typescript
import { createAuthClient } from "better-auth/react";

export const { signIn, signUp, signOut, useSession } = createAuthClient({
    baseURL: process.env.NEXT_PUBLIC_BETTER_AUTH_URL || "http://localhost:3000",
});
```

3. **API Route** (`app/api/auth/[...all]/route.ts`):
```typescript
import { auth } from "@/lib/auth";

export const { GET, POST } = auth.handler;
```

### Database Schema (`db/schema/auth.ts`):
Create the following PostgreSQL tables using Drizzle ORM:
- `user`: id, name, email, emailVerified, image, createdAt, updatedAt
- `session`: id, expiresAt, token, createdAt, updatedAt, ipAddress, userAgent, userId
- `account`: id, accountId, providerId, userId, accessToken, refreshToken, etc.
- `verification`: id, identifier, value, expiresAt, createdAt, updatedAt

---

## 🎨 **UI COMPONENT ARCHITECTURE**

### shadcn/ui Integration:
1. **Configuration** (`components.json`):
```json
{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "new-york",
  "rsc": true,
  "tsx": true,
  "tailwind": {
    "config": "tailwind.config.ts",
    "css": "app/globals.css",
    "baseColor": "slate",
    "cssVariables": true,
    "prefix": ""
  },
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils"
  }
}
```

2. **Required Components (40+)**:
   - accordion, alert-dialog, avatar, badge, button, calendar, card
   - carousel, checkbox, command, context-menu, dialog, drawer
   - dropdown-menu, form, hover-card, input, input-otp, label
   - menubar, navigation-menu, pagination, popover, progress
   - radio-group, resizable, scroll-area, select, separator, sheet
   - sidebar, skeleton, slider, sonner, switch, table, tabs
   - textarea, toggle, toggle-group, tooltip

### Theme System:
1. **ThemeProvider** (`components/theme-provider.tsx`):
   - Use next-themes for dark mode support
   - Support system preference detection
   - Disable transition on theme change

2. **Layout Structure** (`app/layout.tsx`):
   - Geist Sans, Geist Mono, and Parkinsans fonts
   - ThemeProvider wrapper with system detection
   - Proper metadata configuration

---

## 🗄️ **DATABASE INTEGRATION**

### Drizzle ORM Setup:
1. **Configuration** (`drizzle.config.ts`):
```typescript
import 'dotenv/config';
import { defineConfig } from 'drizzle-kit';

export default defineConfig({
    out: './drizzle',
    schema: './db/schema/*',
    dialect: 'postgresql',
    dbCredentials: {
        url: process.env.DATABASE_URL!,
    },
});
```

2. **Database Connection** (`db/index.ts`):
```typescript
import { drizzle } from 'drizzle-orm/postgres-js';
import postgres from 'postgres';
import * as schema from './schema';

const connectionString = process.env.DATABASE_URL!;
const client = postgres(connectionString);
export const db = drizzle(client, { schema });
```

### Package.json Database Scripts:
```json
{
  "db:generate": "drizzle-kit generate",
  "db:push": "drizzle-kit push",
  "db:pull": "drizzle-kit pull",
  "db:migrate": "drizzle-kit migrate",
  "db:studio": "drizzle-kit studio",
  "db:up": "docker compose up postgres -d",
  "db:down": "docker compose down postgres",
  "db:dev": "docker compose --profile dev up postgres-dev -d",
  "db:reset": "drizzle-kit drop && drizzle-kit push"
}
```

---

## 🎯 **DASHBOARD APPLICATION**

### Protected Route Structure:
1. **Dashboard Layout** (`app/dashboard/layout.tsx`):
   - Authentication middleware
   - AppSidebar integration
   - Site header with user info

2. **Dashboard Page** (`app/dashboard/page.tsx`):
   - Section cards component
   - Interactive chart area (using recharts)
   - Data table with sample data

3. **Sidebar Navigation** (`components/app-sidebar.tsx`):
   - Main navigation: Dashboard, Lifecycle, Analytics, Projects, Team
   - Document sections: Data Library, Reports, Word Assistant
   - Secondary links: Settings, Help, Search
   - User profile section with session data

### Navigation Structure:
```typescript
const staticData = {
  navMain: [
    { title: "Dashboard", url: "#", icon: IconDashboard },
    { title: "Lifecycle", url: "#", icon: IconListDetails },
    { title: "Analytics", url: "#", icon: IconChartBar },
    { title: "Projects", url: "#", icon: IconFolder },
    { title: "Team", url: "#", icon: IconUsers },
  ],
  documents: [
    { name: "Data Library", url: "#", icon: IconDatabase },
    { name: "Reports", url: "#", icon: IconReport },
    { name: "Word Assistant", url: "#", icon: IconFileWord },
  ],
  navSecondary: [
    { title: "Settings", url: "#", icon: IconSettings },
    { title: "Get Help", url: "#", icon: IconHelp },
    { title: "Search", url: "#", icon: IconSearch },
  ],
}
```

---

## 🌙 **DARK MODE AND STYLING**

### TailwindCSS v4 Configuration:
```typescript
// tailwind.config.ts
import type { Config } from "tailwindcss";

export default {
  darkMode: ["class"],
  content: [
    "./pages/**/*.{ts,tsx}",
    "./components/**/*.{ts,tsx}",
    "./app/**/*.{ts,tsx}",
    "./src/**/*.{ts,tsx}",
  ],
  prefix: "",
  theme: {
    container: {
      center: true,
      padding: "2rem",
      screens: {
        "2xl": "1400px",
      },
    },
    extend: {
      colors: {
        border: "hsl(var(--border))",
        input: "hsl(var(--input))",
        ring: "hsl(var(--ring))",
        background: "hsl(var(--background))",
        foreground: "hsl(var(--foreground))",
        primary: {
          DEFAULT: "hsl(var(--primary))",
          foreground: "hsl(var(--primary-foreground))",
        },
        secondary: {
          DEFAULT: "hsl(var(--secondary))",
          foreground: "hsl(var(--secondary-foreground))",
        },
        destructive: {
          DEFAULT: "hsl(var(--destructive))",
          foreground: "hsl(var(--destructive-foreground))",
        },
        muted: {
          DEFAULT: "hsl(var(--muted))",
          foreground: "hsl(var(--muted-foreground))",
        },
        accent: {
          DEFAULT: "hsl(var(--accent))",
          foreground: "hsl(var(--accent-foreground))",
        },
        popover: {
          DEFAULT: "hsl(var(--popover))",
          foreground: "hsl(var(--popover-foreground))",
        },
        card: {
          DEFAULT: "hsl(var(--card))",
          foreground: "hsl(var(--card-foreground))",
        },
      },
      borderRadius: {
        lg: "var(--radius)",
        md: "calc(var(--radius) - 2px)",
        sm: "calc(var(--radius) - 4px)",
      },
      keyframes: {
        "accordion-down": {
          from: { height: "0" },
          to: { height: "var(--radix-accordion-content-height)" },
        },
        "accordion-up": {
          from: { height: "var(--radix-accordion-content-height)" },
          to: { height: "0" },
        },
      },
      animation: {
        "accordion-down": "accordion-down 0.2s ease-out",
        "accordion-up": "accordion-up 0.2s ease-out",
      },
      fontFamily: {
        sans: ["var(--font-geist-sans)", "system-ui", "sans-serif"],
        mono: ["var(--font-geist-mono)", "monospace"],
        parkinsans: ["var(--font-parkinsans)", "system-ui", "sans-serif"],
      },
    },
  },
  plugins: [require("tailwindcss-animate")],
} satisfies Config;
```

### CSS Variables (`app/globals.css`):
Include complete CSS variables for light/dark theme support matching shadcn/ui standards.

---

## 🐳 **DOCKER AND DEVELOPMENT ENVIRONMENT**

### Docker Compose Configuration:
```yaml
version: '3.8'

services:
  postgres:
    image: postgres:16-alpine
    container_name: project-postgres
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./docker/postgres/init.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - project-network

  postgres-dev:
    image: postgres:16-alpine
    container_name: project-postgres-dev
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${POSTGRES_DB:-postgres}
      POSTGRES_USER: ${POSTGRES_USER:-postgres}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-postgres}
    ports:
      - "5433:5432"
    volumes:
      - postgres_dev_data:/var/lib/postgresql/data
    networks:
      - project-network
    profiles:
      - dev

  app:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: project-app
    restart: unless-stopped
    environment:
      - NODE_ENV=production
      - DATABASE_URL=${DATABASE_URL}
      - BETTER_AUTH_SECRET=your-super-secret-key-change-in-production
      - BETTER_AUTH_URL=http://localhost:3000
    ports:
      - "3000:3000"
    depends_on:
      - postgres
    networks:
      - project-network

volumes:
  postgres_data:
  postgres_dev_data:

networks:
  project-network:
    driver: bridge
```

### Dockerfile:
```dockerfile
FROM node:18-alpine AS base

# Install dependencies only when needed
FROM base AS deps
RUN apk add --no-cache libc6-compat
WORKDIR /app

COPY package.json package-lock.json* ./
RUN npm ci

# Rebuild the source code only when needed
FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .

ENV NEXT_TELEMETRY_DISABLED 1

RUN npm run build

# Production image, copy all the files and run next
FROM base AS runner
WORKDIR /app

ENV NODE_ENV production
ENV NEXT_TELEMETRY_DISABLED 1

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public

RUN mkdir .next
RUN chown nextjs:nodejs .next

COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000

ENV PORT 3000
ENV HOSTNAME "0.0.0.0"

CMD ["node", "server.js"]
```

---

## ⚙️ **CONFIGURATION FILES**

### Package.json Scripts:
```json
{
  "scripts": {
    "dev": "next dev --turbopack",
    "build": "next build --turbopack",
    "start": "next start",
    "lint": "eslint",
    "db:generate": "drizzle-kit generate",
    "db:push": "drizzle-kit push",
    "db:pull": "drizzle-kit pull",
    "db:migrate": "drizzle-kit migrate",
    "db:studio": "drizzle-kit studio",
    "db:up": "docker compose up postgres -d",
    "db:down": "docker compose down postgres",
    "db:dev": "docker compose --profile dev up postgres-dev -d",
    "db:dev-down": "docker compose --profile dev down postgres-dev",
    "db:reset": "drizzle-kit drop && drizzle-kit push",
    "docker:build": "docker build -t project-name .",
    "docker:up": "docker compose up -d",
    "docker:down": "docker compose down",
    "docker:logs": "docker compose logs -f"
  }
}
```

### Environment Variables (.env.example):
```env
# Database Configuration
DATABASE_URL=postgresql://postgres:postgres@localhost:5433/postgres
POSTGRES_DB=postgres
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres

# Authentication
BETTER_AUTH_SECRET=your_secret_key_here
BETTER_AUTH_URL=http://localhost:3000
NEXT_PUBLIC_BETTER_AUTH_URL=http://localhost:3000
```

### TypeScript Configuration:
```json
{
  "compilerOptions": {
    "lib": ["dom", "dom.iterable", "es6"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [
      {
        "name": "next"
      }
    ],
    "baseUrl": ".",
    "paths": {
      "@/*": ["./*"]
    }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

---

## 🚀 **SETUP AND RUN INSTRUCTIONS**

### Development Setup:
1. **Clone and Install**:
   ```bash
   git clone <repository-url>
   cd project-name
   npm install
   ```

2. **Environment Setup**:
   ```bash
   cp .env.example .env
   # Edit .env with appropriate values
   ```

3. **Database Setup**:
   ```bash
   npm run db:up
   npm run db:push
   ```

4. **Development Server**:
   ```bash
   npm run dev
   ```

### Production Setup:
```bash
npm run docker:build
npm run docker:up
```

---

## ✅ **VERIFICATION AND TESTING REQUIREMENTS**

### Required Functionality Tests:
1. **Authentication Flow**:
   - User registration (sign-up page)
   - User login (sign-in page)
   - Session management and persistence
   - Logout functionality

2. **Dashboard Access**:
   - Protected route enforcement
   - Sidebar navigation functionality
   - User profile display
   - Theme switching (light/dark mode)

3. **UI Components**:
   - All 40+ shadcn/ui components render correctly
   - Responsive design on mobile/desktop
   - Dark mode styling consistency

4. **Database Integration**:
   - Database connectivity
   - User creation and authentication
   - Session storage and retrieval

### Quality Assurance:
- TypeScript compilation without errors
- ESLint validation passes
- All components follow accessibility guidelines
- Docker containers start successfully
- Production build completes without issues

---

## 📋 **DELIVERABLES REQUIREMENTS**

The generated application must include:

1. **Complete File Structure**: All files and directories as specified
2. **Configuration Files**: All config files with exact settings
3. **Docker Setup**: Complete docker-compose.yaml and Dockerfile
4. **Database Schema**: All authentication tables and relationships
5. **UI Components**: 40+ fully functional shadcn/ui components
6. **Authentication System**: Complete Better Auth integration
7. **Dashboard Application**: Full protected area with navigation
8. **Documentation**: Comprehensive README.md with setup instructions

### Success Criteria:
- Application starts without errors
- User registration and login work correctly
- Dashboard is accessible after authentication
- All UI components render properly
- Dark mode functions correctly
- Database integration is fully operational
- Docker deployment works as expected

---

**Note**: Generate all files with exact attention to detail, including proper imports, TypeScript types, and modern React patterns. Ensure the application is production-ready and follows all best practices for security, performance, and maintainability.