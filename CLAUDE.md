# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **boilerplate-turbostack** project - a Next.js 16 full-stack SaaS boilerplate optimized for freelance development. It uses modern technologies with generous free tiers, enabling rapid development and deployment of SaaS products with zero infrastructure costs during development.

## Tech Stack

| Component | Technology | Free Tier |
|-----------|-----------|-----------|
| Framework | Next.js 16 + TypeScript + Tailwind CSS v4 + shadcn/ui | ∞ |
| Database | Turso (Remote SQLite) | 9GB, unlimited projects |
| Authentication | Clerk (OAuth: Google, GitHub, Apple) | 10K MAU/month |
| Payments | Stripe | 2.9% + $0.30 per transaction |
| Validation | Zod + React Hook Form | ∞ |
| Emails | Resend | 3K emails/month |
| Linting | Biome (linting + formatting) | ∞ |
| CI/CD | GitHub Actions | ∞ |
| Hosting | Vercel | 100GB bandwidth/month |
| Package Manager | Bun | ∞ |

**Note**: MAU = Monthly Active Users (users who log in during the month, not total registered users)

## Development Commands

```bash
# Development
bun dev                 # Start dev server at http://localhost:3000
bun run build          # Build for production
bun run start          # Start production server

# Code Quality
bun run lint           # Run Biome checks
bun run format         # Format code with Biome (2-space indentation)

# Turso CLI
turso auth login       # Login to Turso
turso db list          # List databases
turso db create <name> # Create new database
turso db shell <name>  # Open SQL shell
turso db tokens create <name> # Generate auth token

# Stripe CLI
stripe login           # Login to Stripe
stripe listen --forward-to localhost:3000/api/webhooks/stripe # Test webhooks locally
```

## Architecture

### Backend Patterns

**Server Actions** (Primary for internal operations):
- Direct calls from components without fetch
- Type-safety between frontend and backend
- Less boilerplate code
- Use for: forms, CRUD operations, internal mutations

**API Routes REST** (For external integrations):
- Stripe webhooks (required for payment processing)
- Third-party integrations
- Public APIs for clients
- Use for: webhooks, public endpoints

### Component Strategy

**Server Components** (Default):
- Database queries
- Static pages
- SEO optimization
- No client-side JavaScript needed

**Client Components** (When needed):
- Add `"use client"` directive
- Interactive features (useState, useEffect)
- Real-time form validation
- shadcn/ui components with interactivity

### Framework: Next.js App Router
- Next.js 16 App Router (NOT Pages Router)
- All routes in `/app` directory
- Server Components by default
- File-based routing with `page.tsx`

### TypeScript Configuration
- Target: ES2017
- Module resolution: bundler
- Path alias: `@/*` maps to project root
- Strict mode enabled
- JSX mode: react-jsx (new JSX transform)

### Styling: Tailwind CSS v4
- Uses NEW Tailwind CSS v4 with `@tailwindcss/postcss` plugin
- Global styles in `app/globals.css`
- Theme via inline `@theme` directive with CSS variables
- Dark mode via `prefers-color-scheme`
- Color tokens: `--color-background`, `--color-foreground`
- Font tokens: `--font-sans` (Geist), `--font-mono` (Geist Mono)

### Linting & Formatting: Biome
- **Replaces ESLint AND Prettier**
- Configuration in `biome.json`
- Next.js and React-specific rules via `domains` feature
- Auto-organizes imports
- VCS integration with Git enabled

### Font Loading
- Uses `next/font/google` for optimization
- Geist Sans and Geist Mono loaded in root layout
- Exposed as CSS variables

## Project Structure

```
/app                          # Pages and routes (Next.js App Router)
  /api                        # API Routes REST
    /webhooks/stripe/route.ts # Stripe webhook handler
    /products/route.ts        # Product CRUD API
    /checkout/route.ts        # Create payment session
  /(auth)                     # Authentication routes
    /sign-in/page.tsx
    /sign-up/page.tsx
  /(dashboard)                # User dashboard
    /dashboard/page.tsx
    /settings/page.tsx
  /admin                      # Admin panel
    /products/page.tsx        # Product management
  /page.tsx                   # Landing page
  /layout.tsx                 # Root layout
  /globals.css                # Global styles + Tailwind config

/components                   # Reusable components
  /ui                         # shadcn/ui components (button, form, card, etc.)
  /forms                      # Form components (login, checkout, etc.)
  /layouts                    # Shared layouts (navbar, footer)

/lib                          # Business logic and utilities
  /db
    /client.ts                # Turso database client
    /schema.ts                # Database schema
    /queries.ts               # SQL queries
  /validations                # Zod validation schemas
  /utils                      # Helper functions
  /stripe.ts                  # Stripe client
  /resend.ts                  # Resend client

/types                        # TypeScript type definitions
  /index.ts                   # Shared types

/public                       # Static assets (images, fonts, etc.)

/next.config.ts               # Next.js configuration
/tsconfig.json                # TypeScript configuration
/biome.json                   # Biome configuration
/postcss.config.mjs           # PostCSS + Tailwind setup
```

## Environment Variables

Required variables for `.env.local`:

```bash
# Turso Database
TURSO_URL=libsql://your-db.turso.io
TURSO_TOKEN=eyJhbGc...

# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...

# Stripe Payments (CLIENT provides these)
STRIPE_SECRET_KEY=sk_test_...
STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_WEBHOOK_SECRET=whsec_... # After deployment

# Resend Emails
RESEND_API_KEY=re_...

# Application
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

## Service Account Strategy

### YOU Create (Your Credentials):
- **Turso** - Project database
- **Clerk** - Authentication and user management
- **Resend** - Email sending
- **Vercel** - Hosting and deployment

### CLIENT Creates (Payment Processing):
- **Stripe** - Payment processing (money goes directly to client)

**Reason**: You control infrastructure (DB, auth, hosting) but client receives payments directly. Simplifies accounting and project delivery.

## Setup Guide

### 1. Local Project Setup (30 min)

```bash
# Create Next.js project
bunx create-next-app@latest project-name
# Select: TypeScript ✓, Tailwind ✓, App Router ✓, src/: ✗

# Install Biome
bun add -D @biomejs/biome
bunx @biomejs/biome init

# Install shadcn/ui
bunx shadcn@latest init
# Install components: button, form, input, card, table

# Create folder structure
mkdir -p app/api app/(auth) app/(dashboard) app/admin
mkdir -p components/ui components/forms components/layouts
mkdir -p lib/db lib/validations lib/utils
mkdir -p types
```

### 2. Install Dependencies (10 min)

```bash
bun add @libsql/client @clerk/nextjs stripe zod react-hook-form resend
bun add -D @hookform/resolvers @stripe/stripe-js
```

### 3. Configure External Services (1 hour)

#### Turso Setup
1. Go to turso.tech → Sign up with GitHub
2. Dashboard → Create Database
   - Name: `project-name-client`
   - Location: closest to client
3. Connection tab → Copy `libsql URL` and Create Token
4. Add to `.env.local` as `TURSO_URL` and `TURSO_TOKEN`

#### Clerk Setup
1. Go to clerk.com → Sign up with GitHub
2. Create Application
   - Name: project-name
   - Framework: Next.js
   - Auth methods: Email, Google, GitHub, Apple
3. Dashboard → API Keys
4. Copy Publishable and Secret keys to `.env.local`
5. Configure → Authentication → Social connections
   - Activate "Use Clerk's OAuth" for Google/GitHub

#### Stripe Setup (CLIENT does this)
**Client Instructions**:
1. Go to stripe.com → Sign up
2. Verify email and complete business info
3. Toggle "Test mode" ON (top right)
4. Developers → API keys
5. Share with developer:
   - Publishable key (pk_test_...)
   - Secret key (sk_test_...)

**Note**: Webhooks configured after first deployment

#### Resend Setup
1. Go to resend.com → Sign up
2. Dashboard → API Keys → Create API Key
   - Name: Production
   - Permission: Full access
3. Copy key to `.env.local`

**Dev Note**: Use `onboarding@resend.dev` as sender during development

### 4. GitHub & Vercel Setup (20 min)

```bash
# GitHub
git init
git add .
git commit -m "initial setup"
# Create private repo on GitHub
git remote add origin <URL>
git push -u origin main

# Vercel
# 1. Go to vercel.com
# 2. Connect GitHub account
# 3. Import project
# 4. Add environment variables (copy from .env.local)
# 5. Deploy
```

## Client Workflow

### 1. Discovery Call - Key Questions
- What problem does your product solve?
- Who are your users?
- What features do you need (MVP)?
- Business model? (subscription, one-time, freemium)
- Desired timeline?
- Available budget?
- Do you have a domain?

### 2. Proposal Structure
- **Project price**: $X (50% upfront, 50% on delivery)
- **Maintenance**: $Y/month (hosting, support, minor updates)
- **Timeline**: Z weeks
- **Includes**: Design, development, deploy, testing, documentation
- **Excludes**: Major changes after approval, additional features

### 3. Client Deliverables Needed
- Email for Clerk admin access
- Stripe account created with API keys (test mode)
- Domain (or DNS credentials)
- Logo and brand assets
- Content/copy (or additional cost for copywriting)

### 4. Development Flow
1. Development on `dev` branch
2. Auto-deploy to staging (Vercel subdomain)
3. Weekly client reviews on staging
4. Feedback and iterations
5. Full testing before production

### 5. Pre-Launch Checklist
- [ ] Client tests complete flows on staging
- [ ] Final adjustments approved
- [ ] Configure Stripe webhooks in production:
  - Stripe Dashboard → Developers → Webhooks
  - Add endpoint: `https://domain.com/api/webhooks/stripe`
  - Events: `checkout.session.completed`, `customer.subscription.*`
  - Copy Signing secret → `STRIPE_WEBHOOK_SECRET` in Vercel
- [ ] Configure domain in Vercel
- [ ] Client activates Stripe production mode

### 6. Production Deployment
1. Merge `dev` to `main`
2. Vercel auto-deploys
3. Verify domain resolution
4. SSL auto-activated

### 7. Client Delivery Package
- Production URL
- Admin credentials
- Basic usage documentation
- Product/user management guide
- Vercel dashboard access (optional, as collaborator)
- Source code (optional, per contract)

### 8. Post-Delivery Maintenance
**Included in monthly fee**:
- Hosting (Vercel, Turso, Clerk, Resend)
- Basic monitoring
- Technical support (24-48h response)
- Security updates
- Bug fixes
- Minor changes (max 2h/month)

**Major changes**: Billed separately based on hourly estimate

## Domain Configuration

### Primary Domain

**In Vercel**:
1. Project → Settings → Domains
2. Add Domain: `clientapp.com`

**DNS Records** (configure at domain provider):
```
Type    Name    Value
A       @       76.76.21.21
CNAME   www     cname.vercel-dns.com
```

**Propagation**: 5 min - 48 hours (typically 15-30 min)
**SSL**: Auto-activated after DNS verification

### Subdomains (Unlimited Free)

**Use cases**:
- `miguelaguiar.dev` → Personal landing
- `portfolio.miguelaguiar.dev` → Portfolio
- `app.miguelaguiar.dev` → Main app
- `client1.miguelaguiar.dev` → Client project 1
- `client2.miguelaguiar.dev` → Client project 2

**Setup**: Same as primary domain, add CNAME with subdomain name

**Advantage**: Perfect for freelancers managing multiple client projects

## Important Notes

### Tailwind CSS v4 Differences (IMPORTANT!)
- Import with `@import "tailwindcss"` NOT `@tailwind` directives
- Use `@theme inline` for custom design tokens
- NO separate `tailwind.config.js` file needed
- Configure via CSS variables in `globals.css`

### Biome Instead of ESLint/Prettier
- Run `bun run lint` to check (NOT `eslint`)
- Run `bun run format` to format (NOT `prettier`)
- Config in `biome.json` (NOT `.eslintrc` or `.prettierrc`)
- Includes Next.js and React domain-specific rules

### Next.js App Router Conventions
- `layout.tsx` - Shared UI between routes
- `page.tsx` - Unique page UI, makes route publicly accessible
- `loading.tsx` - Loading UI (create when needed)
- `error.tsx` - Error UI (create when needed)
- Server Components default; use `"use client"` for interactivity

### Path Aliases
- Use `@/` to import from project root
- Example: `import Foo from "@/components/ui/button"`

## Cost Overview

### Free Tier Limits

| Service | Free Tier | Paid Plan | Projects |
|---------|-----------|-----------|----------|
| Vercel | 100GB BW/month | $20/month | Unlimited |
| Turso | 9GB storage | $29/month | Unlimited |
| Clerk | 10K MAU/month | $25/month + $0.02/MAU | Unlimited |
| Stripe | $0/month | 2.9% + $0.30 | Per transaction |
| Resend | 3K emails/month | $20/month | Unlimited |

**Note**: Production costs transferred to client as part of monthly maintenance fee ($20-50/month)

## Documentation Resources

- **Next.js**: nextjs.org/docs
- **Turso**: docs.turso.tech
- **Clerk**: clerk.com/docs
- **Stripe**: stripe.com/docs
- **shadcn/ui**: ui.shadcn.com
- **Tailwind CSS**: tailwindcss.com/docs
- **Zod**: zod.dev
- **React Hook Form**: react-hook-form.com
- **Resend**: resend.com/docs
- **Vercel**: vercel.com/docs
- **Biome**: biomejs.dev

## Development Timeline Estimates

Typical MVP development timeline:
- Landing + Auth: 1-2 days
- Basic CRUD: 2-3 days
- Payment integration: 1 day
- Admin panel: 2-3 days
- Testing and polish: 1-2 days
- **Total MVP**: 1-2 weeks

## Stack Advantages

- 100% free for development and MVPs
- Unlimited projects
- Deploy in minutes
- Scalable when necessary
- Type-safe end-to-end
- Excellent documentation for all services
- Active community support
- Clear paid plans for scaling
- Costs transfer to client
- No extreme vendor lock-in (Next.js and Postgres are standards)
