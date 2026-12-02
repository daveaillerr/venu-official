<div align="center">

# Venu

**Show Up with Ease**
Event discovery, instant registration, digital QR passes, and door check-in for independent event hosts.

[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/docs)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/docs/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/docs)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/docs)

</div>

---

> A Next.js App Router application with a risograph-inspired editorial interface. Events, registrations, passes, and check-in records are stored in Supabase.

---

## Contents

| # | Category | Topics Covered | Files |
|---|----------|----------------|-------|
| 1 | [Public Pages](#public-pages) | Landing, event listing, registration, press kit | 15 |
| 2 | [Host Console](#host-console) | Sign-in, dashboard, event builder, guest management, scanner | 16 |
| 3 | [Tickets and Passes](#tickets-and-passes) | Digital pass, QR rendering, standalone pass route | 5 |
| 4 | [API Routes](#api-routes) | Registration, check-in, event management, guest list | 7 |
| 5 | [Component Library](#component-library) | Brand marks, illustrations, layout, UI primitives | 22 |
| 6 | [Domain Libraries](#domain-libraries) | Supabase clients, email, validation, formatting, tests | 16 |
| 7 | [Data and Types](#data-and-types) | Navigation configuration, domain types | 2 |
| 8 | [Assets and Brand](#assets-and-brand) | Extracted PNG asset library and placement | 7 |
| 9 | [Configuration](#configuration) | Build, lint, deployment, and design documentation | 9 |

---

## Public Pages

> Path: [`/src/app`](./src/app/) and [`/src/features`](./src/features/)

Publicly accessible routes and the feature views that compose them. The landing page uses a floating pill navigation with in-page anchors and scroll-driven sections; all other pages use the shared site header. Each public route declares its own metadata and Open Graph tags.

| File | Description |
|------|-------------|
| `app/page.tsx` | Landing page composition: hero, featured events, value strip, about, and newsletter |
| `app/events/page.tsx` | Public event listing route |
| `app/e/[slug]/page.tsx` | Event registration route with metadata derived from the event record |
| `app/press-kit/page.tsx` | Brand kit: color swatches, mark anatomy, boilerplates, and usage rules |
| `features/landing/Hero.tsx` | Sticky scroll-driven hero with reduced-motion fallback |
| `features/landing/HeroTickets.tsx` | Layered ticket illustration used in the hero composition |
| `features/landing/FeaturedEvents.tsx` | Lead poster plus secondary event cards with scroll transitions |
| `features/landing/EventCard.tsx` | Event card with cover art, status, date, location, and accessible link labels |
| `features/landing/EventPreviewDrawer.tsx` | Slide-over preview of an event before registration |
| `features/landing/CategoryFilter.tsx` | Category filter control for the event grid |
| `features/landing/ValueStrip.tsx` | "How it works" section covering registration and check-in |
| `features/landing/AboutUs.tsx` | Editorial about section |
| `features/landing/NewsletterCallout.tsx` | Newsletter prompt panel |
| `features/events/EventsListView.tsx` | Client view for browsing and filtering open events |
| `features/events/EventRegistrationView.tsx` | Split registration layout with fixed name and email fields, host-defined custom fields, duplicate detection, and instant pass reveal |

---

## Host Console

> Path: [`/src/app`](./src/app/) and [`/src/features/host`](./src/features/host/)

Authenticated host surfaces for creating events, managing guests, and operating door check-in. Sign-in uses Supabase email and password sessions; event management and guest data are scoped to the signed-in host.

| File | Description |
|------|-------------|
| `app/login/page.tsx` | Host sign-in and account creation route |
| `app/login/LoginForm.tsx` | Client sign-in and sign-up form with error states |
| `app/dashboard/page.tsx` | Host dashboard route |
| `app/create/page.tsx` | Event creation route |
| `app/manage/[event_id]/page.tsx` | Event management route |
| `app/manage/[event_id]/loading.tsx` | Route-level loading state for event management |
| `app/scan/[event_id]/page.tsx` | Door scanner route for a specific event |
| `app/scan/[event_id]/loading.tsx` | Route-level loading state for the scanner |
| `app/scanner/page.tsx` | Scanner event picker route |
| `features/host/DashboardView.tsx` | Summary metrics and event cards with links to public page, manage, and scanner |
| `features/host/CreateEventView.tsx` | Event builder with live card preview and up to six custom registration fields |
| `features/host/ManageEventView.tsx` | Guest search, CSV export, registration open/close toggle, inline editor, and stat cards |
| `features/host/ScannerView.tsx` | Live headcount, code entry, recent check-ins, and `VALID` / `ALREADY_CHECKED_IN` / `NOT_APPROVED` / `INVALID` states |
| `features/host/CameraScanner.tsx` | Camera-based QR decoding with `jsqr`; requires HTTPS or localhost |
| `features/host/ScannerPickerView.tsx` | Event selection list for the scanner entry point |
| `features/host/ThumbnailField.tsx` | Cover image field for uploaded or linked thumbnails |

---

## Tickets and Passes

> Path: [`/src/app/pass`](./src/app/pass/), [`/src/features/tickets`](./src/features/tickets/), and [`/src/components/tickets`](./src/components/tickets/)

Attendees receive a tokenized pass URL that renders independently of the event page. Each pass includes a QR code and a short backup code for manual check-in at the door.

| File | Description |
|------|-------------|
| `app/pass/[ticket_token]/page.tsx` | Standalone pass route resolved from its token |
| `app/pass/[ticket_token]/loading.tsx` | Route-level loading state for the pass |
| `features/tickets/StandalonePassView.tsx` | Client view that fetches and renders a pass from its token |
| `components/tickets/TicketPass.tsx` | Perforated ticket pass layout with semicircular notches and event details |
| `components/ui/QrCodeBlock.tsx` | QR renderer using `#141414` modules on a `#FFFFFF` quiet zone |

---

## API Routes

> Path: [`/src/app/api`](./src/app/api/)

Server-side endpoints backing registration, check-in, and host operations. Host endpoints require a signed-in session and restrict access to the events that account owns.

| File | Description |
|------|-------------|
| `api/register/route.ts` | Registers an attendee, generates the pass, and sends the pass email |
| `api/checkin/route.ts` | Validates a ticket token or backup code and records door check-in |
| `api/events/route.ts` | Lists open events and creates new events for authenticated hosts |
| `api/events/[id]/route.ts` | Fetches, updates, or deletes a single event for its owning host |
| `api/events/[id]/guests/route.ts` | Paginated guest list with search for the owning host |
| `api/events/[id]/guests/[token]/route.ts` | Approves or declines a pending registration |
| `api/health/route.ts` | Service health and database connectivity check |

---

## Component Library

> Path: [`/src/components`](./src/components/)

Shared presentational components. Brand marks, illustrations, layout chrome, and UI primitives are kept separate so feature views compose rather than duplicate them. Icons are drawn from `lucide-react`; no emoji are used in the interface.

| File | Description |
|------|-------------|
| `brand/VenuLogo.tsx` | Full wordmark component |
| `brand/VenuMark.tsx` | Standalone mark used in compact and 404 contexts |
| `illustrations/EventCover.tsx` | Generated fallback cover art for events without a thumbnail |
| `illustrations/HeroTickets.tsx` | Ticket stack illustration |
| `illustrations/PosterBackground.tsx` | Layered poster background for event cards |
| `illustrations/Sparkle.tsx` | Decorative sparkle element |
| `layout/SiteHeader.tsx` | Header used on all pages except the landing page |
| `layout/LandingNav.tsx` | Floating pill navigation with in-page anchors and scroll progress |
| `layout/AuthNav.tsx` | Session-aware sign-in or dashboard control |
| `layout/SiteFooter.tsx` | Site footer |
| `layout/MobileTabBar.tsx` | Bottom tab bar: Home, Events, Dashboard |
| `layout/WindowFrame.tsx` | Framed page container used across the site |
| `layout/RouteLoading.tsx` | Shared skeleton for route loading states |
| `ui/Button.tsx` | Button variants and sizes |
| `ui/Card.tsx` | Card surface with editorial borders |
| `ui/ConfirmDialog.tsx` | Accessible confirmation dialog |
| `ui/Drawer.tsx` | Slide-over drawer primitive |
| `ui/Pill.tsx` | Status and category pill |
| `ui/Reveal.tsx` | Scroll reveal wrapper respecting reduced motion |
| `ui/ScrollProgressBar.tsx` | Reading progress rule |
| `ui/Spinner.tsx` | Loading indicator |
| `ui/VisuallyHidden.tsx` | Screen-reader-only text utility |

---

## Domain Libraries

> Path: [`/src/lib`](./src/lib/)

Framework-independent helpers, Supabase client factories, and unit-tested business logic. Test files run directly with Node's type stripping.

| File | Description |
|------|-------------|
| `supabase.ts` | Supabase client factories for browser, user-session, and server contexts |
| `apiAuth.ts` | Host authentication, origin checks, token extraction, and query sanitization |
| `brevo.ts` | Transactional pass email delivery |
| `rateLimit.ts` | In-memory sliding-window rate limiter |
| `validators.ts` | Shared input validation for events and registrations |
| `eventRow.ts` | Mapping between database rows and domain events |
| `publicEvents.ts` | Public event queries and filtering |
| `registrationStatus.ts` | Registration status rules |
| `hostStore.ts` | CSV export, slug generation, and registration gate helpers |
| `format.ts` | Date, time, and label formatting |
| `cn.ts` | Class name merge utility |
| `useIsDesktop.ts` | Viewport hook used to gate scroll-driven sections |
| `useSignedIn.ts` | Session state hook for navigation |
| `hostStore.test.ts` | Unit tests for host helpers |
| `registrationStatus.test.ts` | Unit tests for status transitions |
| `security.test.ts` | Unit tests for authentication and sanitization helpers |

---

## Data and Types

> Path: [`/src/data`](./src/data/) and [`/src/types`](./src/types/)

Static navigation configuration and the shared domain model used by API routes, feature views, and tests.

| File | Description |
|------|-------------|
| `data/nav.ts` | Desktop, host, and mobile navigation items |
| `types/event.ts` | `VenuEvent`, `Registration`, `FormField`, and check-in result types |

---

## Assets and Brand

> Path: [`/public/assets/venu`](./public/assets/venu/)

Transparent PNGs extracted from the original asset sheets and organized by role. The source sheets must not be overwritten; see [`DESIGN.md`](./DESIGN.md) for layout usage and color tokens.

| Directory | Description |
|-----------|-------------|
| `textures/` | Halftone, checker, and diagonal-stripe paper textures |
| `shapes/` | Circles, starbursts, waves, and abstract cloud forms |
| `decorations/` | Stars, sparkles, arrows, and orbital linework |
| `illustrations/` | Megaphone, rock hand, and stage-light illustrations |
| `crowds/` | Crowd silhouettes in dark, purple, and heart variants |
| `tickets/` | Ticket artwork used in hero and callout compositions |
| `icons/` | Feature and social icons |

---

## Configuration

> Path: [repository root](./)

Build, lint, deployment, and continuous integration configuration. The workflow runs a dependency audit, typecheck, lint, unit tests, and a production build on every push and pull request.

| File | Description |
|------|-------------|
| `package.json` | Scripts, dependencies, and the Node `>=22` engine requirement |
| `next.config.ts` | Security headers and route-level caching rules |
| `tsconfig.json` | Strict TypeScript configuration with `allowImportingTsExtensions` |
| `eslint.config.mjs` | ESLint flat configuration for `src` |
| `postcss.config.mjs` | PostCSS configuration for Tailwind v4 |
| `vercel.json` | Scheduled health check |
| `.github/workflows/security.yml` | Continuous integration: audit, typecheck, lint, unit tests, and build |
| `DESIGN.md` | Visual system and design tokens |
| `PRODUCT.md` | Product scope and user flows |

---

## Tools and Requirements

| Tool | Version | Purpose |
|------|---------|---------|
| [Node.js](https://nodejs.org/) | >= 22 | Runtime and test execution with type stripping |
| [npm](https://docs.npmjs.com/) | Bundled with Node 22 | Dependency installation via `package-lock.json` |
| [Supabase](https://supabase.com/docs) | Hosted project or local stack | PostgreSQL database, authentication, and access policies |
| [Brevo](https://developers.brevo.com/) | Account with API access | Transactional pass emails |
| [Vercel](https://vercel.com/docs) | Optional | Hosting and scheduled health checks |
| A camera-equipped device | Optional | Door scanning, requires HTTPS or localhost |

> The camera scanner uses `getUserMedia`, which browsers restrict to secure contexts. Use `https://` or `http://localhost` when testing check-in.

---

## Getting Started

1. Install [Node.js](https://nodejs.org/) 22 or newer.
2. Clone the repository:

   ```bash
   git clone https://github.com/daveaillerr/venu.git
   cd venu
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Create a Supabase project, provision the database tables required by the application, and configure access policies so that host records remain scoped to their owner.

5. Create a `.env.local` file in the repository root with your own values for the variables listed below. No credentials are included in this repository.

   ```bash
   NEXT_PUBLIC_SUPABASE_URL=
   NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=
   SUPABASE_SECRET_KEY=
   BREVO_API_KEY=
   BREVO_FROM_EMAIL=
   BREVO_FROM_NAME=
   APP_URL=
   NEXT_PUBLIC_APP_URL=
   ```

   Never commit `.env.local` or any file containing credentials.

6. Start the development server:

   ```bash
   npm run dev
   ```

7. Open [http://localhost:3000](http://localhost:3000), then verify the project:

   ```bash
   npx tsc --noEmit
   npm run lint
   node --experimental-strip-types src/lib/hostStore.test.ts
   node --experimental-strip-types src/lib/registrationStatus.test.ts
   node --experimental-strip-types src/lib/security.test.ts
   npm run build
   ```

---

## Deployment

Deploy the application to any platform that supports Next.js. Configure the environment variables from the setup section in the hosting dashboard, keep the service key server-side only, and serve the site over HTTPS so the camera scanner can operate.

---

## License

No license file is currently included in this repository. All rights are reserved by the repository owner.

---

<div align="center">

Built with Next.js, TypeScript, Tailwind CSS, Supabase, and Framer Motion.

</div>
