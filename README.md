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

## What Venu Is

Venu is a small, self-contained event platform, currently built as an MVP. It gives independent hosts — a promoter running a warehouse party, a gallery opening a show, a community group filling a room — a place to publish an event, collect registrations, hand each guest a pass, and check those guests in at the door.

Most event tools are built for ticketing at scale: seat maps, payment processing, tiers, fees. Venu goes the other way. An event is a single page, registration is a name and an email, and the only thing the door needs is a QR code. A host can set it up in a few minutes and run it from a phone at the venue.

The project is a Next.js App Router application with a risograph-inspired editorial interface. Events, registrations, passes, and check-in records live in Supabase.

---

## The Problem It Solves

Running a small event usually means stitching together a sign-up form, a spreadsheet, a group chat, and a person at the door scrolling through names. That breaks down in predictable ways:

- **Guests don't know what to bring.** A confirmation email is easy to lose, and a name on a list is easy to misspell.
- **Hosts can't see the room.** Without a live count, it's hard to know how full the event is or who has already walked in.
- **Check-in is slow.** Searching a list at the door creates a queue at exactly the wrong moment.
- **Data is scattered.** The registration list, the pass, and the check-in record end up in different places.

Venu keeps all four in one flow: the guest registers on the event page, receives a pass with a QR code and a short backup code, and the host scans or types that code at the door. Everything is recorded against the same event.

---

## Who It Is For

- **Hosts** — promoters, galleries, community groups, and anyone running a small or invite-only event who wants a clean event page without ticketing overhead.
- **Guests** — attendees who want to register in one step and keep a pass they can reopen later, without creating an account.
- **Door staff** — people checking guests in on a phone or tablet at the venue, often on unreliable connectivity.

---

## How It Works

### For guests

1. **Discover.** Guests browse open events and preview one before committing. Each event page carries the details that matter: when, where, who, and what to expect.
2. **Register.** Registration asks for a name, an email, and any optional questions the host has added — a dietary note, a guest list, a session choice.
3. **Receive a pass.** On success, the guest immediately sees a digital pass with a QR code for scanning and a short backup code for when a camera or screen won't work.
4. **Keep it.** The same pass is emailed and lives at its own private link, so it can be reopened later without signing in.

### For hosts

1. **Sign in.** Hosts create an account and sign in with email and password; their events and guest data stay scoped to them.
2. **Build an event.** The essentials plus a handful of optional registration questions, with a live preview of the card guests will see.
3. **Manage guests.** Search, export, approve or decline pending registrations, and open or close registration.
4. **Run the door.** Scan a QR code or type a backup code; see a live headcount and recent arrivals; get a clear result for every scan.

---

## The Ideas Behind It

- **Zero setup, one step.** A host should publish without a wizard, and a guest should register without an account.
- **One link per guest.** Passes are addressed by unguessable tokens rather than sequential IDs, so they are shareable yet not guessable.
- **Two ways through the door.** QR first, backup code second. A scanner failure should never block a guest.
- **Hosts own their data.** Event and guest records are scoped to the signed-in host, and guest operations check ownership.
- **Registration can be gated.** Hosts can keep registration open, close it, or review registrations before approving them.
- **Designed, not templated.** The risograph-inspired editorial interface is part of the product, not a skin over it.
- **Venue-resilient.** Passes remain usable on poor connections, and check-in does not depend on a perfect camera.
- **Motion is optional.** Scroll-driven effects respect reduced-motion preferences and degrade gracefully.

---

## Scope

**In scope:** public event discovery and event pages, one-step registration with host-defined questions, tokenized passes with QR and backup codes, emailed passes, host authentication and event management, guest search and approval, and camera or manual check-in with live counts.

**Out of scope:** payments, tiers, seat maps, multi-step registration wizards, mandatory attendee accounts, and large-scale analytics.

---

## How It Is Shaped

Venu is organized around its three audiences rather than around technical layers.

- **The public site** — discovery, event pages, and registration.
- **The host console** — dashboard, event builder, guest list, and scanner entry.
- **The pass** — a standalone, token-addressed artifact built to be scanned or screenshotted.

Behind them is a small server layer for registration, check-in, event management, and guest lists. Shared components, domain helpers, and the type model are kept separate so views compose them instead of reimplementing logic, and business rules such as registration status live in tested helpers.

The stack is intentionally modest: Next.js, React and TypeScript, Tailwind CSS for the editorial design tokens, Supabase for the database and host authentication, Brevo for pass email, and a browser-side QR reader for check-in — all able to run on free-tier serverless infrastructure with no server to maintain.

---

## Design

### Creative North Star: '90s Risograph Editorial & Tactile Print

Tactile, nostalgic, and effortlessly clear. Venu blends the zero-friction speed of modern event pages with the warmth of unbleached paper, soft risograph lavender color-blocking, classic OS browser window framing, and hand-drawn ink ticket illustrations. The interface should feel like receiving a physical indie print pass — never cluttered, never corporate.

**Brand identity**

- **Name:** Venu
- **Tagline:** *Show Up with Ease*
- **Logo mark:** solid deep-charcoal perforated movie-ticket silhouette with a crisp white editorial serif **V**, paired with the bold serif **Venu** wordmark

**Key characteristics**

- Warm off-white paper canvas paired with soft risograph lavender hero and callout blocks
- Crisp 1px–1.5px charcoal ink borders framing cards, inputs, and desktop window shells
- Split-column, Luma-inspired event pages that morph from a registration card to a scannable QR pass

### Colors

Warm paper neutrals anchored by deep charcoal ink and soft lavender accents, with high-contrast semantic colors reserved strictly for door check-in feedback.

| Token | Hex | Role |
|-------|-----|------|
| Charcoal Ink | `#141414` | Headings, structural borders, primary buttons, logo mark |
| Risograph Lavender | `#DCD3F2` | Hero banners, newsletter and CTA strips, featured highlights |
| Periwinkle Accent | `#9B8CE0` | Spot illustrations, ticket stubs, subtle interactive highlights |
| Warm Cream Ticket | `#F5EEDB` | Layered ticket graphics and pass highlights |
| Warm Paper Canvas | `#F8F6F0` | Main application background |
| Pure White Surface | `#FFFFFF` | Floating cards, form inputs, date badges, QR containers |
| Muted Slate | `#5C5B63` | Timestamps, venue metadata, subtitles, secondary labels |
| Subtle Divider | `#D6D3C9` | Soft internal dividers and inactive pill borders |
| Valid Check-In Mint | `#10B981` | Confirmed entry and active open-registration badges |
| Duplicate Scan Amber | `#F59E0B` | Warning state for an already-scanned ticket |
| Invalid Pass Crimson | `#EF4444` | Error state for unrecognized tokens or codes |

**The High-Contrast QR Rule.** QR code containers must always render pure `#141414` modules on a `#FFFFFF` background with generous quiet-zone padding — never tinted with lavender or cream — so venue scanners read passes instantaneously.

### Typography

| Role | Font | Weight |
|------|------|--------|
| Display | 'Fraunces', 'Newsreader', Georgia, serif | 700 |
| Body | 'Plus Jakarta Sans', 'Inter', system-ui, sans-serif | 400 |
| Monospace | 'JetBrains Mono', monospace | 600 |

High-contrast editorial serifs create bold, memorable headlines, while clean geometric sans-serifs keep forms, host controls, and mobile navigation effortless to scan. Display headlines run large with tight tracking; titles are used for section headers and modal titles; body text carries event descriptions and navigation; mono is reserved for backup codes, token snippets, and check-in timestamps.

### Layout

Desktop views sit inside a classic OS/browser window frame with top-left window control dots and clean horizontal section dividers. Event detail pages use a two-column split: event media and details on the left, a sticky registration or pass card on the right. Mobile views feature a persistent bottom tab bar and full-bleed camera framing on the scanner.

### Elevation and Shapes

Crisp ink outlines define hierarchy by default, with hard offset print shadows reserved for featured badges and interactive focal cards. Use clean 1px–1.5px charcoal borders to separate sections, inputs, and cards rather than blurry drop shadows.

Shapes are tactile and geometric: rounded rectangles for cards and inputs, full pills for category filters and circular arrow buttons, and notched perforated edges for digital ticket passes.

### Components

- **Buttons:** primary uses solid charcoal ink with white text; secondary is outlined or transparent; circular icon buttons use a solid charcoal fill with a white directional arrow.
- **Event cards:** charcoal border, rounded corners, cover thumbnail with a floating white date pill, title, category subtitle, and a circular arrow button.
- **Filter pills:** full pills; the active pill uses a solid charcoal fill with white text, inactive pills use a white fill with a charcoal border.
- **Registration form:** fixed name and email inputs plus host-configured fields, all styled with white fills, charcoal borders, and rounded corners.
- **Ticket pass:** vertical card with semicircular side notches, a dashed divider, a high-contrast QR block, and a monospace backup-code badge.
- **Scanner view:** high-contrast camera frame with corner brackets, a bottom drawer for manual backup-code entry, and full-width semantic result banners.

### Do and Don't

**Do**

- Keep QR code backgrounds pure white for reliable scanning in dark venues.
- Preserve the serif display and geometric sans pairing across public and host views.
- Keep custom registration forms compact and single-card.

**Don't**

- Add multi-step registration wizards or mandatory attendee logins.
- Use soft blurry shadows where crisp charcoal borders belong.
- Crowd the scanner screen with non-essential navigation or analytics.

---

## Status

Venu is an early-stage, MVP-only project. The product flow, brand identity, and design system are defined; the public site, host console, pass, and check-in flow are the core of the build. Anything beyond that core — payments, tiers, seat maps, and similar — is intentionally out of scope for now.

---

## License

No license file is currently included in this repository. All rights are reserved by the repository owner.

---

<div align="center">

Built with Next.js, TypeScript, Tailwind CSS, Supabase, and Framer Motion.

</div>
