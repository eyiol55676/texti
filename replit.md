# Giorgianego - Italian E-Commerce Checkout Application

## Overview
This project is a full-stack e-commerce checkout application designed for the Italian market, offering a Shopify/WooCommerce-like experience. It features a React frontend with shadcn/ui and an Express backend with PostgreSQL (via Drizzle ORM). The application manages the entire order lifecycle, supports Italian-specific shipping and payment methods, and includes a CMS for static content and an admin panel for order/product management, pixel tracking, and SMS notifications. The goal is to provide a modern, localized e-commerce solution with advanced conversion tracking and customer communication capabilities.

## User Preferences
Preferred communication style: Simple, everyday language.
Target deployment environment: Ubuntu 24.04 VPS with CloudPanel.

## System Architecture

### Build System
- **Development**: Vite dev server with HMR for fast development iteration
- **Production**: esbuild-based server compilation with tree-shaking and dead-code elimination
- **Build Separation**: Dev-only code (`server/vite-dev.ts`) is separated from production code and marked as external in esbuild, ensuring Vite dependencies never get bundled into production builds
- **Build Validation**: Automated `scripts/validate-build.js` scans production bundles for unwanted development dependencies (Vite, dev plugins)
- **Bundle Size**: Production server bundle is ~154KB (clean, no dev dependencies)
- **ESM Compatibility**: Full Node 22.x support with createRequire() shim for CJS dependencies, proper TypeScript config (target: ES2020), and idempotent seeding

### UI/UX Decisions
The frontend uses React 18, TypeScript, and Vite, with `shadcn/ui` (Radix UI-based) and Tailwind CSS for a consistent, responsive design. It employs a custom color system and the Inter font, following e-commerce patterns with a two-column desktop and single-column mobile layout.

### Technical Implementations
- **Frontend**: React Query for server state, React Hook Form with Zod for forms, and `wouter` for routing. Includes a responsive product catalog page with SEO.
- **Backend**: Express.js with TypeScript (ESM), RESTful API, storage abstraction, custom middleware for logging/error handling, and Zod for validation.
- **Admin Panel**: Protected interface (`/idara`) with session-based authentication (Passport.js, scrypt). Features CRUD for products and CMS pages, order management (search, bulk tracking via CSV, export, status, courier fields), SMS settings, dark/light themes, and an analytics dashboard with date filtering for order statistics and revenue.
- **Pixel Tracking**: Centralized system supporting Facebook, TikTok, Google Ads, and GA4. Unique pixel IDs per product. Server-side Facebook CAPI events for purchases; browser-side tracking for `ViewContent`, `InitiateCheckout`, `Purchase`. Google Ads enhanced conversions and GA4 e-commerce funnel tracking (`view_item`, `add_to_cart`, `begin_checkout`, `purchase`).
- **SMS Notifications**: Bulkgate integration for automated SMS on order creation/completion. Customizable templates via admin panel with variables.
- **Content Management System (CMS)**: CRUD for static pages at `/idara/pages`, accessible via `/:slug`.
- **Footer Management**: Structured editor for logo text, subtitle, WhatsApp widget, email widget, dynamic links, and copyright.
- **Default Footer Design**: All pages use a consistent footer with two contact cards: WhatsApp (with custom icon https://i.imgur.com/G1vC5O5.png and green "Contattaci" badge) and Email (with custom icon https://i.imgur.com/P7ydbhw.png). Responsive grid layout (2 columns on desktop, 1 column on mobile).
- **Header Logo Management**: Admins can toggle between text and image logos, with a custom image URL option and live preview.
- **Order Management Enhancements**: Orders table includes search, date/time display (GMT+1), inline courier editing, and enhanced CSV bulk import/export.
- **SEO Management**: Global SEO settings (`/idara/seo`) for title, meta description, favicon, keywords, Open Graph tags. Product-specific SEO fields override global settings.
- **Product Image Management**: Uploads via Replit's App Storage, multiple images per product with alt text, reordering, and deletion. Supports legacy URL strings and new {url, alt} objects.
- **Google Shopping Integration**: Admin fields for brand, GTIN, MPN, SKU, condition, availability. JSON-LD Product Schema markup for rich search results.
- **Product WhatsApp Integration**: Each product can have a custom WhatsApp link for the "Ordina su WhatsApp" button. If not set, a default link is generated using the global WhatsApp number from footer settings. Configurable via admin panel in Basic Info tab.
- **Shared Logo Component**: Centralized logo rendering (`client/src/components/Logo.tsx`) ensures consistent branding across all pages and loading states. Supports three variants: image logo, text logo, and fallback badge (orange "VS" + "Giorgianego"). Used in header navigation (home, product pages) and loading animations.
- **Animated Loading Logo**: Custom loading state displays the exact same logo as the header with smooth pulse animation (scale 1→1.1→1, opacity 1→0.7→1, 1.5s cycle). Replaces generic spinner in admin authentication flow. Implemented via `LoadingLogo.tsx` component with CSS keyframe animations.
- **Collapsible Order Summary**: Modern checkout experience with expandable/collapsible order details. Features smooth animations (max-height + opacity), accessible controls (aria-expanded, aria-label), dark mode support via CSS variables, blue badge for free gifts, orange low-stock alerts, and dashed separator before total. Supports large carts (3000px max-height) with responsive design (70px images desktop, 64px mobile).

### System Design Choices
- **Data Storage**: PostgreSQL with Drizzle ORM and connection pooling. Atomic order ID generation.
- **Database Seeding**: Fully idempotent seeding system that safely checks each table individually (users, products, orders, footer settings, SEO settings, order counter) before inserting data. Can be run multiple times without causing duplicate key errors - critical for VPS deployments with server restarts.
- **Authentication**: Session-based for admin routes (Passport.js, PostgreSQL session storage).
- **Security**: CSRF protection (session-based tokens), comprehensive security headers (Helmet.js with strict CSP in production), rate limiting on login, automatic CSRF token refresh on expiry.
- **Error Handling**: Centralized with structured JSON responses and Zod validation.
- **Development Environment**: Vite integration for HMR (development only).
- **Production Environment**: Static file serving from `dist/public`, compiled server from `dist/server`.
- **Localization**: Tailored for the Italian market.
- **Health Monitoring**: `/healthz` endpoint with database connectivity check.
- **Graceful Shutdown**: Proper cleanup of HTTP server, database connections, Redis, and Bull queues.

### Performance Optimizations (500+ Concurrent Users)
- **Backend**: Database indexes, connection pooling, response compression (Gzip/Brotli), aggressive caching headers, atomic operations, Redis caching for frequent data, Bull queues for background SMS/pixel tasks, API response caching with invalidation.
- **Frontend**: Code splitting for admin routes, lazy image loading with IntersectionObserver, resource preloading, optimized type system, BunnyCDN for image delivery.
- **Database Schema**: Dedicated order_counter, PostgreSQL session table, JSONB for complex data.
- **Scalability Architecture**: Redis for caching and queues, Bull queues for SMS/pixel tracking with retries, Sentry for monitoring (optional), comprehensive cache invalidation strategy.

## External Dependencies

### UI & Component Libraries
- `@radix-ui/*`
- `shadcn/ui`
- `Tailwind CSS`
- `class-variance-authority`
- `Lucide React`

### Data & Forms
- `React Hook Form`
- `Zod`
- `@hookform/resolvers`
- `drizzle-zod`

### Database & ORM
- `Drizzle ORM`
- `pg` (node-postgres) - PostgreSQL client with connection pooling
- `drizzle-kit`

### State Management & Data Fetching
- `@tanstack/react-query`

### Routing & Navigation
- `wouter`

### Build Tools & Development
- `Vite`
- `esbuild`
- `TypeScript`
- `tsx`
- `@replit/vite-plugin-*`

### Utilities
- `clsx`
- `tailwind-merge`
- `nanoid`
- `date-fns`
- `papaparse`
- `express-rate-limit`

### Scalability & Performance (500+ Concurrent Users)
- `ioredis` - Redis client for caching and queue backend
- `bull` - Background job queue system with Redis persistence
- `@sentry/node` - Error monitoring and performance tracking
- `@types/bull` - TypeScript types for Bull queues
- `@types/compression` - TypeScript types for compression middleware

### Third-Party Integrations
- `Bulkgate` - SMS notification service
- `Facebook Conversion API` - Server-side pixel tracking
- `TikTok Pixel` - Browser-side pixel tracking
- `Replit App Storage` - Object storage for uploaded product images
- `Redis` (external) - Caching and queue backend (Upstash, Redis Cloud, or self-hosted)
- `Sentry` (optional) - Error monitoring and performance tracking
- `BunnyCDN` - Global CDN for image delivery from 100+ edge locations

### File Upload & Object Storage
- `@uppy/core`
- `@uppy/aws-s3`
- `@uppy/dashboard`
- `@uppy/react`
- `@google-cloud/storage`
- `google-auth-library`

## Deployment Options

### VPS Deployment Options

The application is fully VPS-ready with comprehensive deployment guides for Ubuntu 22.04 and 24.04:

1. **Easypanel Guide** (`EASYPANEL_DEPLOYMENT.md`): **Recommended** - Modern UI with one-command install (Ubuntu 22.04)
   - PuTTY connection instructions for Windows users
   - One-command Easypanel installation
   - Beautiful web UI for service management
   - Automatic SSL certificate provisioning
   - PostgreSQL and Redis setup via dashboard
   - Node.js 22.x project deployment
   - Domain configuration and HTTPS
   - Comprehensive troubleshooting guide

2. **CloudPanel Guide** (`CLOUDPANEL_DEPLOYMENT.md`): Complete Ubuntu 24.04-specific deployment guide
   - CloudPanel installation from scratch
   - Node.js 22.x installation for Ubuntu 24.04
   - Redis 7.x setup (REQUIRED for SMS/pixel tracking)
   - PostgreSQL via CloudPanel UI
   - PM2 process management
   - SSL certificate automation
   - Ubuntu 24.04-specific troubleshooting

3. **Standard VPS Guide** (`DEPLOYMENT.md`): General Ubuntu/Debian deployment
   - Automated installation scripts
   - Manual Nginx/SSL configuration
   - Alternative to CloudPanel/Easypanel

4. **Scripts**:
   - `scripts/install.sh`: Automated provisioning (Node 22, PostgreSQL, Redis)
   - `scripts/pm2.sh`: PM2 setup for 24/7 uptime
   - `scripts/seed.js`: Idempotent database seeding (ESM)
   - `scripts/validate-build.js`: Build verification
   - `.env.example`: All required environment variables

5. **Production Commands**:
   - `npm run build`: Builds frontend (dist/public) and server (dist/server)
   - `npm run seed`: Idempotent database seeding
   - `npm run start:prod`: Starts production server (NODE_ENV=production)
   - `curl http://localhost:5000/healthz`: Health check endpoint

### Replit Deployment
Native Replit deployment with one-click publishing:

1. **Setup**: Use Replit Secrets tab for environment variables
2. **Publish**: Click "Publish" button → Choose Autoscale or Reserved VM
3. **Infrastructure**: Replit handles all infrastructure, scaling, and SSL
4. **Object Storage**: Native Replit App Storage integration for product images

### Deployment Comparison

| Feature | Easypanel (Recommended) | CloudPanel | Standard VPS | Replit |
|---------|------------------------|------------|--------------|--------|
| **OS Support** | Ubuntu 22.04 | Ubuntu 24.04 | Any Ubuntu/Debian | N/A (managed) |
| **Installation** | One command | One command | Manual scripts | One click |
| **UI** | Modern web dashboard | Web dashboard | Command line | Web interface |
| **SSL** | Automatic (Let's Encrypt) | Automatic | Manual | Automatic |
| **PostgreSQL** | Dashboard setup | Dashboard setup | Manual | Managed |
| **Redis** | Dashboard setup | Manual install | Manual | Optional add-on |
| **Process Manager** | Built-in | PM2 | PM2 | Managed |
| **Best For** | Beginners, quick setup | Ubuntu 24.04 users | Advanced users | Rapid prototyping |
| **Learning Curve** | Easy | Medium | Hard | Easiest |