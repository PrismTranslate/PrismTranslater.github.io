# Prism Translater

## Overview

Prism Translater is a premium AI-powered translation SaaS web application. It provides professional-grade translations between 112 world languages using GPT-4o, with deep cultural adaptation, formality/tone control, and linguistic insights. Features: text translation, Polyglot AI chat, Quiz Lab, Learning Lab, document translation (PDF/DOCX), video subtitle translation (SRT files via Whisper + GPT-4o), and PayPal billing.

## Pages & Routes
- `/` — Landing Page (public, unauthenticated) → Text Translator (authenticated + subscribed)
- `/account` — Account page (subscription info, gift code redemption, navigation shortcuts)
- `/chat` — Polyglot AI Chat
- `/lab` — Quiz Lab
- `/lessons` — Learning Lab
- `/docs` — Document Translator (yearly + lifetime only; supports PDF, DOCX, TXT)
- `/video` — Video Translator — subtitle SRT (yearly=3/day, lifetime=unlimited; monthly=blocked)
- `/pricing` — Pricing & PayPal subscription
- `/admin` — Admin panel (tabs: Users, Revenue, Gift Codes) — admin only
- `/terms` — Terms of Service (public, no login required)
- `/privacy` — Privacy Policy (public, no login required)
- `/reset-password` — Password reset page (public, token-gated)

## Plan Feature Matrix
| Feature | Monthly | Yearly | Lifetime |
|---|---|---|---|
| Text Translator | ✅ Unlimited | ✅ Unlimited | ✅ Unlimited |
| AI Chat, Quiz Lab, Learning Lab | ✅ | ✅ | ✅ |
| Document Translator (PDF/DOCX) | ❌ | ✅ | ✅ |
| Video Translator (SRT subtitles) | ❌ | ✅ 3/day | ✅ Unlimited |

## Daily Usage Tracking
Daily feature limits are tracked in the `feature_usage` PostgreSQL table:
- `user_id` (FK → users), `feature` ('video'), `used_at` (timestamp)
- Limits are per-day, resetting at local midnight (server time)
- GET `/api/feature-usage/:feature` returns `{ used, limit, remaining }` for the current user

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript, using Vite as the build tool
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: TanStack React Query for server state and caching
- **UI Components**: shadcn/ui component library built on Radix UI primitives
- **Styling**: Tailwind CSS with custom CSS variables for theming (Fraunces + Spline Sans typography)
- **Path Aliases**: `@/` maps to `client/src/`, `@shared/` maps to `shared/`

### Backend Architecture
- **Framework**: Express 5 with TypeScript
- **Runtime**: Node.js with tsx for development, esbuild for production bundling
- **API Design**: RESTful endpoints defined in `shared/routes.ts` with Zod validation
- **Security**: Helmet for HTTP headers, express-rate-limit for request throttling (100 requests per 15 minutes)

### Data Storage
- **Database**: PostgreSQL with Drizzle ORM
- **Schema Location**: `shared/schema.ts` contains all table definitions
- **Migrations**: Drizzle Kit manages migrations in `./migrations` directory
- **Connection**: Uses `DATABASE_URL` environment variable via pg Pool

### AI Integration
- **Translation**: OpenAI GPT models via Replit AI Integrations proxy
- **Text-to-Speech**: OpenAI TTS integration for audio playback
- **Configuration**: Uses `AI_INTEGRATIONS_OPENAI_API_KEY` and `AI_INTEGRATIONS_OPENAI_BASE_URL` environment variables

### Build System
- **Development**: Vite dev server with HMR, proxied through Express
- **Production**: Client built with Vite, server bundled with esbuild into `dist/`
- **Scripts**: `npm run dev` for development, `npm run build` + `npm start` for production

## Payment Processing

PayPal integration is implemented using `@paypal/react-paypal-js`. Three pricing plans are offered:
- **Monthly**: $3.99/month (PayPal subscription)
- **Yearly**: $50/year (PayPal subscription)
- **Lifetime**: $69.99 one-time (PayPal order)

The pricing page is at `/pricing`. PayPal credentials are stored as:
- `VITE_PAYPAL_CLIENT_ID` / `PAYPAL_CLIENT_ID` — environment variable (public, for frontend)
- `PAYPAL_CLIENT_SECRET` — secret (private, for backend)

These are PayPal LIVE credentials (api-m.paypal.com — not sandbox).

**Note:** Stripe is NOT supported in the user's country — do not attempt Stripe integration.

### Payment Security (implemented)
- All PayPal endpoints (`create-order`, `capture-order`, `confirm-subscription`, `plan-id`, `subscription/:id`) require authentication via `requireAuth` middleware
- `confirm-subscription` validates `planType` strictly (only `"monthly"` or `"yearly"` accepted)
- Duplicate subscription prevention: checks `hasActiveSubscription` before saving new payment
- Stale pending orders are expired after 2 hours (runs on startup + every hour)
- `POST /api/paypal/webhook` handles subscription lifecycle events: CANCELLED, SUSPENDED, EXPIRED, ACTIVATED, RENEWED
- Webhook signature verification via `verifyWebhookSignature` (`PAYPAL_WEBHOOK_ID` is configured and active)
- Webhook verification is secure-by-default: missing `PAYPAL_WEBHOOK_ID` causes all webhook events to be **rejected** (not silently accepted)
- Admin panel at `/admin` shows a warning banner if `PAYPAL_WEBHOOK_ID` is ever missing (via `GET /api/admin/config-status`)

## Admin Account
- Admin email set via `ADMIN_EMAIL` env var; admin bypasses subscription AND plan checks
- `requirePlan` middleware grants full access to admins (`isAdmin=true` in session)
- Admin can use all features (chat, quiz lab, lessons, docs, video) without a paid plan

## External Dependencies

### Database
- PostgreSQL database (required, connection via `DATABASE_URL` environment variable)
- Drizzle ORM with `drizzle-kit` for schema management

### AI Services
- OpenAI API via Replit AI Integrations proxy for translations and TTS
- Requires `AI_INTEGRATIONS_OPENAI_API_KEY` and `AI_INTEGRATIONS_OPENAI_BASE_URL` environment variables

### Key NPM Packages
- **Frontend**: React, TanStack Query, Radix UI, Tailwind CSS, Wouter, date-fns
- **Backend**: Express, Drizzle ORM, Zod, Helmet, express-rate-limit, OpenAI SDK
- **Build**: Vite, esbuild, TypeScript, tsx

### Audio/Video Processing
- ffmpeg via `@ffmpeg-installer/ffmpeg` for audio extraction from uploaded videos
- Video translation pipeline: ffmpeg audio extract → Whisper transcription → GPT-4o segmentation + translation → SRT file
- Web Audio API with AudioWorklet for client-side playback

### Email
- Provider: Resend (`RESEND_API_KEY` secret)
- From address: configurable via `EMAIL_FROM` env var (e.g. `Prism Translater <noreply@prismlang.app>`)
- Default fallback: `Prism Translater <onboarding@resend.dev>` (works without domain verification)
- To use a custom domain: verify it in Resend dashboard, then set `EMAIL_FROM` secret — no code changes needed
- Email types: password reset + email verification on signup

### Email Verification
- All new accounts must verify their email before using the app
- On signup: 6-digit code sent via email; user is shown a 6-box OTP entry screen
- The email includes a "Yes, it's me" link that auto-fills and auto-submits the code
- The email includes a "No, cancel" link that deletes the unverified account
- If a user closes the browser before verifying, they are intercepted on next visit and shown the verify step
- `email_verification_tokens` table stores the 6-digit code + userId + expiresAt (24h)
- `POST /api/auth/verify-email` — consumes code, marks user as verified, deletes token
- `POST /api/auth/resend-verification` — generates + sends a fresh code (60s cooldown on frontend)
- `GET /api/auth/cancel-signup?code=&uid=` — deletes unverified account, returns branded HTML page
- `/api/auth/me` returns `requiresVerification: true` when user is logged in but email unverified
- All 14 existing users are email-verified; only new signups (post feature) need to verify
- Username (Display Name) is required at signup — blank or duplicate usernames are caught before DB insert

### Assets
- OG/social preview image: `client/public/og-image.png` (1024×585, prism with rainbow and multilingual bubbles)
- Fonts: Fraunces (display) + Spline Sans (body), loaded via `client/src/index.css` @import from Google Fonts