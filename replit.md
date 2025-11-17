# ExecutiveAI Pro - Replit Configuration

## Overview
ExecutiveAI Pro is a full-stack Business Management SaaS Platform designed to centralize and automate key business operations. Its core purpose is to provide businesses with an integrated suite of tools including an executive dashboard, advanced workspace features, and critical third-party integrations to streamline management and communication. Key capabilities include real-time metrics, WhatsApp Business integration, a Notion-style workspace, biometric authentication, Google Calendar synchronization, banking integration, and PWA support with push notifications. The platform is built with a multi-tenant architecture.

## Recent Changes (November 17, 2025)
1. **Fresh GitHub Import Setup Completed**: Repository imported and fully configured for Replit environment
   - Installed all dependencies with `npm install --legacy-peer-deps` (883 packages)
   - Created `.gitignore` file with proper exclusions for node_modules, cache, logs, etc.
   - Ran database migrations with `npm run db:push` - PostgreSQL schema synchronized successfully
   - Configured workflow `dev-server` running on port 5000 with webview output
   - Configured deployment for autoscale target with build step (`npm run build` → `npm start`)
   - Auto-generated JWT_SECRET via start.sh for secure authentication
   - Database initialized with 7 default WhatsApp labels automatically
   - Server running successfully on port 5000 (Express + Vite integrated)
   - Application tested and verified working (login screen loads correctly with "Nexus Intelligence" branding)
   - Vite config already properly configured with host 0.0.0.0 and allowedHosts for Replit proxy
   - All optional integrations (Supabase, Redis, Sentry, Resend) ready to configure via `/configuracoes` UI

## Project Status
- ✅ **Dependencies**: All installed successfully
- ✅ **Database**: PostgreSQL configured with complete schema (45 tables)
- ✅ **Workflow**: Running on port 5000 (frontend + backend integrated)
- ✅ **Deployment**: Configured for autoscale
- ⚠️ **Supabase**: Not configured (optional - configure via `/configuracoes`)
- ⚠️ **Redis**: Not configured (optional - using in-memory cache)
- ⚠️ **Evolution API**: Not configured (optional - for WhatsApp integration)

## User Preferences
- All configurations should be done through the web interface at `/configuracoes`
- Preserve 100% of Evolution API, Supabase, and Redis configurations
- No changes to integration configurations or data preservation systems

## System Architecture
The application features a full-stack architecture with a clear separation between frontend and backend.

**Frontend:**
-   **Frameworks:** React 18 with TypeScript and Vite.
-   **Styling:** Tailwind CSS, Radix UI, and Shadcn/ui for a modern and responsive user interface.
-   **State Management & Routing:** React Query (TanStack) for data fetching and caching, React Router DOM for main routing, Wouter for sub-application routing.
-   **UI/UX:** Professional appearance, biometric support, clean layout, PWA support, and push notifications. Automatically detects mobile vs desktop for appropriate UI rendering.
-   **Server Configuration:** Runs on port 5000 (0.0.0.0) with Vite dev server in development, served via Express in production.

**Routing Architecture:**
A dual-router system is used:
1.  **Main Router (React Router DOM):** Handles primary routes at `/` level.
2.  **Sub-Router (Wouter):** Handles routes within the Formulários Platform, with a base path of `/formulario`.

**Backend:**
-   **Framework:** Express.js with TypeScript.
-   **Database:** PostgreSQL, managed with Drizzle ORM.
-   **Authentication:** JWT and session-based authentication.
-   **Architecture:** Multi-tenant design.
-   **Server Configuration:** Runs on port 5000, configured for Replit.
-   **Core Features:** Robust authentication, database connectivity, background job queues, rate limiting, and file upload support.
-   **Integrated Server:** Uses Vite middleware in development mode to serve both frontend and backend from a single port.

**Forms/Formulários System:**
-   **Implementation:** Handled by `server/routes/formularios-complete.ts`, integrating with Supabase for forms and submissions.
-   **Supabase Integration:** Credentials stored in PostgreSQL `supabase_config` table. Supabase tables used include `forms`, `form_submissions`, `workspace_pages`, `workspace_databases`, and `workspace_boards`. Data flow prioritizes Supabase, falling back to local PostgreSQL if not configured. Configuration is available at `/configuracoes`.

**Deployment & Development:**
-   **Replit Environment:** Node.js 20, utilizing Replit's built-in PostgreSQL.
-   **Workflow:** `npm run dev` for development, `npm run build` for production build, `npm start` to run the production server.
-   **Database Management:** Drizzle ORM for schema synchronization (`npm run db:push`).
-   **Deployment:** Configured for autoscale deployment target with build step.

## External Dependencies
The project integrates with several third-party services and APIs, many of which are optional and configurable:

-   **Redis:** Recommended for performance, provides intelligent caching. Falls back to in-memory cache if not configured. Included in backup/restore system.
-   **Supabase (OPTIONAL):** For synchronizing and storing form data, workspace pages, and boards. Included in backup/restore system.
-   **Evolution API (OPTIONAL):** For WhatsApp Business integration. Included in backup/restore system.
-   **Google Calendar API (OPTIONAL):** For synchronizing calendar events.
-   **Pluggy Banking (OPTIONAL):** Integrates with over 200 Brazilian banks.
-   **Sentry (OPTIONAL):** For error monitoring.
-   **Resend (OPTIONAL):** For email delivery.
-   **JWT_SECRET (REQUIRED):** Essential for authentication, configured as a Replit Secret.
-   **SESSION_SECRET & DATABASE_URL:** Auto-configured by Replit.