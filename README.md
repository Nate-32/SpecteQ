# SpecteQ 2027 — Student Login, Participant Portal & Admin Panel Developer Specification

A complete, implementation-ready developer handoff guide to build a **pixel-accurate, functionally identical copy** of the **Authentication**, **Student / Participant Portal**, and **Admin Panel** sections of **SpecteQ 2027**.

> **Scope:** This specification intentionally covers **only**:
> 1. Student Login (`/login`) & Admin Sign-In Gate (`/admin`)
> 2. Student / Participant Portal (`/dashboard`, `/portal/*`, plus short route aliases)
> 3. Admin Panel (`/admin/*`)
> 4. Shared state, types, business logic, Supabase schema, RLS policies, and recommended production security hardening.
>
> Public marketing pages (`/`, `/about`, `/missions`, `/arena`, `/gallery`, `/leaderboard`, `/rules`, `/contact`, `/register`) are **out of scope** except where Student/Admin screens link to them or share data (`schedule`, `leaderboard`, `gallery`, `siteConfig`, `stage3Event`).

---

## Table of Contents

1. [Tech Stack & Dependencies](#1-tech-stack--dependencies)
2. [Recommended Folder Structure](#2-recommended-folder-structure)
3. [Route Map & Auth Guards](#3-route-map--auth-guards)
4. [Visual Design System](#4-visual-design-system)
5. [Environment Variables & Supabase Client](#5-environment-variables--supabase-client)
6. [Authentication Flows & Rules](#6-authentication-flows--rules)
7. [Student / Participant Portal Spec](#7-student--participant-portal-spec)
8. [Admin Panel Spec](#8-admin-panel-spec)
9. [State Store, Actions & Exact Business Logic](#9-state-store-actions--exact-business-logic)
10. [Complete TypeScript Data Models](#10-complete-typescript-data-models)
11. [Supabase PostgreSQL Schema & RLS Policies](#11-supabase-postgresql-schema--rls-policies)
12. [Current Implementation Notes & Known Gaps](#12-current-implementation-notes--known-gaps)
13. [Production Security Hardening Checklist](#13-production-security-hardening-checklist)
14. [Local Setup, Build & Deployment](#14-local-setup-build--deployment)

---

## 1. Tech Stack & Dependencies

| Layer | Package / Version | Purpose |
|---|---|---|
| UI Library | `react` `^19.0.1`, `react-dom` `^19.0.1` | Component rendering (functional components + hooks) |
| Routing | `react-router-dom` `^7.18.5` | `BrowserRouter` with `basename={import.meta.env.BASE_URL}` + lazy-loaded route chunks |
| Styling | `tailwindcss` `^4.3.3`, `@tailwindcss/vite` `^4.3.3` | Utility CSS imported via `@import "tailwindcss";` |
| Icons | `lucide-react` `^0.546.0` | All UI icons |
| Backend SDK | `@supabase/supabase-js` `^2.119.1` | Auth & PostgreSQL client |
| Language | `typescript` `^7.0.2` | Strict static typing (`tsc --noEmit`) |
| Bundler | `vite` `^8.3.0`, `@vitejs/plugin-react` `^6.1.1` | Dev server on port `3000`, production build with manual vendor chunks (`supabase`, `motion`, `vendor`) |
| Animations (optional) | `motion` `^12.23.24` | Used elsewhere in app; Auth/Portal/Admin work with pure Tailwind transitions |

### Google Fonts (`index.html`)

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link
  href="https://fonts.googleapis.com/css2?family=Chakra+Petch:ital,wght@0,600;0,700;1,600;1,700&family=JetBrains+Mono:wght@400;500;600&family=Orbitron:wght@600;700;800;900&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap"
  rel="stylesheet"
/>
```

### Document `<body>` Classes

```html
<body class="bg-[#06070d] text-zinc-100 antialiased selection:bg-indigo-500/35 selection:text-indigo-100">
```

---

## 2. Recommended Folder Structure

```text
├── .env.example
├── index.html
├── package.json
├── vite.config.ts
├── supabase/
│   └── schema.sql                          # Full PostgreSQL schema, RLS policies & grants
└── src/
    ├── index.css                           # Tailwind v4 import, font variables & HUD classes
    ├── main.tsx                            # React root mount
    ├── App.tsx                             # BrowserRouter, SpecteQProvider, ToastContainer, lazy routes
    ├── types/
    │   └── specteq.ts                      # All shared TypeScript interfaces & union types
    ├── data/
    │   └── specteqData.ts                  # Category metadata, FAQ items, empty initial arrays & 2 test teams
    ├── lib/
    │   ├── supabase.ts                     # Supabase client singleton + env sanitization
    │   ├── supabaseApi.ts                  # Public read helpers (stages, schedule, site_config, missions)
    │   └── store.tsx                       # SpecteQProvider context, auth, CRUD mutations, grading, toasts
    ├── components/
    │   ├── StudentLayout.tsx               # Light portal shell + #1E1B4B sidebar + bell + popup alert modal
    │   ├── AdminLayout.tsx                 # Dark obsidian admin shell + Budget modal + auth guard
    │   └── ToastContainer.tsx              # Bottom-right auto-dismissing toast stack
    └── pages/
        ├── auth/
        │   └── AuthPages.tsx               # LoginPage (/login), AdminGatePage (/admin)
        ├── student/
        │   ├── StudentDashboard.tsx        # /dashboard
        │   ├── StudentStagePage.tsx        # /portal/stages/:stageId (guidelines, materials, quiz runner, assignment)
        │   └── StudentPortalPages.tsx      # Team, Materials, Schedule, Announcements, Settings, Support
        └── admin/
            ├── AdminDashboard.tsx          # /admin/dashboard
            ├── AdminTeamsPage.tsx          # /admin/teams (?tab=register), /admin/teams/:teamId
            ├── AdminScheduleLeaderboard.tsx# /admin/schedule, /admin/leaderboard
            ├── AdminQuizPage.tsx           # /admin/quiz (3 tabs + attempt inspector modal)
            ├── AdminContentSessions.tsx    # /admin/content (5 tabs), /admin/live-sessions
            └── AdminNotificationsSettings.tsx # /admin/notifications (3 tabs), /admin/settings
```

---

## 3. Route Map & Auth Guards

All routes below are lazy-loaded inside `<Suspense fallback={<RouteFallback />}>` where `RouteFallback` renders centered `Loading SpecteQ Module...` in `font-mono text-xs text-indigo-300 bg-[#06070d] min-h-[60vh]`.

### Authentication Routes

| Path | Component | Redirect Behavior |
|---|---|---|
| `/login` | `LoginPage` | If `session?.role === 'team'`, `<Navigate to="/dashboard" replace />` |
| `/admin` | `AdminGatePage` | If `session?.role === 'admin'`, `<Navigate to="/admin/dashboard" replace />` |

> **Important:** The admin login route is `/admin` (not `/admin-gate`). There are **no** `/forgot-password`, `/reset-password`, or public `/signup` routes.

### Student / Participant Portal Routes

Wrapped in `<StudentLayout>`. Guard: if `!session || session.role !== 'team' || !currentTeam`, redirect via `<Navigate to="/login" replace />`.

| Path | Alias | Component | Header Title |
|---|---|---|---|
| `/dashboard` | — | `StudentDashboard` | `Participant Dashboard` |
| `/portal/stages/:stageId` | — | `StudentStagePage` | `Stage ${stage.stageNumber} · ${stage.taskTitle}` (or `Stage Not Found` / `Stage ${stage.stageNumber}` when locked) |
| `/portal/team` | `/team` | `StudentTeamPage` | `Team Members` |
| `/portal/materials` | `/materials` | `StudentMaterialsPage` | `Task Materials Library` |
| `/portal/schedule` | `/schedule` | `StudentSchedulePage` | `Competition Schedule` |
| `/portal/announcements` | `/announcements` | `StudentAnnouncementsPage` | `Announcements` |
| `/portal/settings` | `/settings` | `StudentSettingsPage` | `Team Profile & Settings` |
| `/portal/support` | `/support` | `StudentSupportPage` | `Contact Support` |

### Admin Panel Routes

Wrapped in `<AdminLayout>`. Guard: if `!session || session.role !== 'admin'`, redirect via `<Navigate to="/admin" replace />`.

| Path | Component | Header Title | Query Params |
|---|---|---|---|
| `/admin/dashboard` | `AdminDashboard` | `Admin Dashboard` | — |
| `/admin/teams` | `AdminTeamsPage` | `Team Management` | `?tab=register` opens Register tab directly |
| `/admin/teams/:teamId` | `AdminTeamDetailPage` | `Team · ${team.teamName}` (or `Team Not Found`) | — |
| `/admin/schedule` | `AdminSchedulePage` | `Schedule Management` | — |
| `/admin/leaderboard` | `AdminLeaderboardPage` | `Leaderboard Management` | — |
| `/admin/quiz` | `AdminQuizPage` | `Quiz Management` | — |
| `/admin/content` | `AdminContentPage` | `Content & Stage Management` | — |
| `/admin/live-sessions` | `AdminLiveSessionsPage` | `Live Sessions (Google Meet)` | — |
| `/admin/notifications` | `AdminNotificationsPage` | `Notifications & Announcements` | — |
| `/admin/settings` | `AdminSettingsPage` | `Settings & Audit Log` | — |

---

## 4. Visual Design System

The app deliberately uses **two distinct themes** with **zero cyan colors** anywhere:

1. **Auth Screens (`/login`, `/admin`) & Admin Panel (`/admin/*`):** Dark obsidian cybernetic palette with **indigo** and **fuchsia** accents.
2. **Student Portal (`/dashboard`, `/portal/*`):** High-readability **light workspace** paired with a **deep indigo sidebar (`#1E1B4B`)** and **violet (`violet-700`/`600`)** primary actions.

### Typography (`src/index.css`)

```css
@import "tailwindcss";

@layer base {
  :root {
    --font-hero: 'Orbitron', 'Chakra Petch', system-ui, sans-serif;
    --font-display: 'Chakra Petch', system-ui, -apple-system, sans-serif;
    --font-sans: 'Plus Jakarta Sans', system-ui, -apple-system, sans-serif;
    --font-mono: 'JetBrains Mono', ui-monospace, SFMono-Regular, monospace;
  }

  html {
    scroll-behavior: smooth;
    font-family: var(--font-sans);
  }

  h1, h2, h3, .font-display {
    font-family: var(--font-display);
  }

  .font-mono, .tabular-nums {
    font-variant-numeric: tabular-nums;
  }
}
```

### Custom CSS Utility Classes (`src/index.css`)

Used on `/login` and `/admin`:

```css
/* Chamfered card for Student Login */
.hud-panel {
  background: rgba(12, 14, 24, 0.88);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(129, 140, 248, 0.2);
  clip-path: polygon(
    0 12px, 12px 0, calc(100% - 12px) 0, 100% 12px,
    100% calc(100% - 12px), calc(100% - 12px) 100%, 12px 100%, 0 calc(100% - 12px)
  );
}

/* Chamfered card for Admin Sign-In Gate */
.hud-panel-magenta {
  background: rgba(14, 12, 26, 0.9);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(217, 70, 239, 0.26);
  clip-path: polygon(
    0 12px, 12px 0, calc(100% - 12px) 0, 100% 12px,
    100% calc(100% - 12px), calc(100% - 12px) 100%, 12px 100%, 0 calc(100% - 12px)
  );
}

/* Chamfered submit button on auth screens */
.hud-btn-primary {
  clip-path: polygon(9px 0, 100% 0, 100% calc(100% - 9px), calc(100% - 9px) 100%, 0 100%, 0 9px);
}

/* Subtle indigo grid background on auth screens */
.arena-grid-bg {
  background-image:
    linear-gradient(to right, rgba(99, 102, 241, 0.055) 1px, transparent 1px),
    linear-gradient(to bottom, rgba(99, 102, 241, 0.055) 1px, transparent 1px);
  background-size: 48px 48px;
}
```

Include a `@media (prefers-reduced-motion: reduce)` rule that sets `scroll-behavior: auto` and forces animations/transitions to `0.01ms`.

### Color Tokens Reference

| Surface / Role | Auth & Admin Panel | Student Portal |
|---|---|---|
| Page background | `#06070d` | `bg-slate-50` |
| Sidebar background | `#080c17` (`border-r border-slate-800`) | `#1E1B4B` (`border-indigo-900/70`) |
| Sticky top header | `#080a13/90 backdrop-blur-md border-b border-zinc-800` | `bg-white border-b border-slate-200` |
| Card surface | `#0b0d17` (`border-zinc-800 rounded-xl`) | `bg-white border border-slate-200 rounded-xl` |
| Input surface | `#070810` (admin forms), `#090b14` (auth forms), `#06070d` (nested member rows) | `bg-white border-slate-300` / `border-slate-200` |
| Active nav item | `bg-fuchsia-500/20 text-fuchsia-200 border border-fuchsia-500/35` | `bg-violet-600 text-white shadow-sm` |
| Primary CTA | `bg-white text-zinc-950 hover:bg-indigo-50` | `bg-violet-700 text-white hover:bg-violet-600` |
| Secondary / Accent CTA | `bg-fuchsia-600 text-white hover:bg-fuchsia-500` | `border border-slate-200 text-slate-700 hover:bg-slate-100` |
| Active / Success / Passed | `emerald-400` / `emerald-500` / `emerald-950/30` | `emerald-700` / `emerald-50` / `border-emerald-200` |
| Pending / Warning / Urgent | `amber-400` / `amber-300` / `amber-950/30` | `amber-800` / `amber-50` / `border-amber-300` |
| Submitted / Info | `indigo-300` / `indigo-400` | `blue-800` / `blue-50` / `border-blue-200` |
| Error / Disabled / Delete | `rose-400` / `rose-500/40` / `rose-950/40` | `rose-200` (logout hover `bg-rose-950/60`) |

### Layout Sizing & Spacing

- Both `StudentLayout` and `AdminLayout` share the same shell geometry:
  - Collapsible desktop sidebar: `w-64` expanded ↔ `w-[72px]` collapsed (`sticky top-0 h-screen`, `hidden lg:block`).
  - Mobile drawer: `w-64` slide-over (`fixed inset-0 z-[70] lg:hidden flex`) with backdrop click-to-close.
  - Sticky header: `h-16`, `z-40`.
  - Main content container: `flex-1 p-4 sm:p-6 lg:p-8 max-w-7xl w-full mx-auto`.
- Modal z-indexes: Popups / Budget modal `z-[85]`, confirm / attempt inspector / toast `z-[90]`.
- Accessibility: Minimum tap height `40–44px` on buttons/nav items, `role="dialog" aria-modal="true"` on modals, `aria-live="polite"` on toast container, `tabular-nums` on all scores, counts, timers, codes, and pagination.

### Toast Notifications (`src/components/ToastContainer.tsx`)

- Fixed `bottom-4 right-4 z-[90] max-w-sm w-full`, auto-dismisses after **`3600ms`**.
- Dark frosted pill (`rounded-lg border px-4 py-3 text-sm shadow-xl backdrop-blur-md bg-[#080a13]/95`) with Lucide icon + dismiss `X`:
  - `success`: `border-emerald-500/40 text-emerald-100` (`CheckCircle2`)
  - `info`: `border-indigo-400/40 text-indigo-100` (`Info`)
  - `error`: `border-rose-500/40 text-rose-100` (`AlertCircle`)

---

## 5. Environment Variables & Supabase Client

### `.env.example`

```env
# Supabase Public Client Credentials (Required for live auth & DB)
VITE_SUPABASE_URL="https://your-project-ref.supabase.co"
VITE_SUPABASE_ANON_KEY="your-public-anon-key"

# Deployment Base Path ("/" for Cloudflare Pages / custom domain, "/<repo-name>/" for GitHub Pages)
VITE_BASE_PATH="/"

# Optional Competition Config Defaults
VITE_GOOGLE_FORM_URL=""
VITE_COMMITTEE_EMAIL="committee@specteq2027.example"
```

> Never commit real keys or a Supabase `service_role` key to client code or `.env.example`.

### `src/lib/supabase.ts` Rules

- Trim whitespace and strip accidental surrounding single/double quotes from `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`:
  ```ts
  const supabaseUrl = rawSupabaseUrl?.trim().replace(/^["']|["']$/g, '');
  const supabaseAnonKey = rawSupabaseAnonKey?.trim().replace(/^["']|["']$/g, '');
  ```
- Export `isSupabaseConfigured`: true only when both values are non-empty, `supabaseUrl` matches `/^https?:\/\//i`, and neither contains the placeholder substrings `your-project-ref` or `your-public-anon-key`.
- Singleton `getSupabaseClient()` returns `SupabaseClient | null`.
- Current auth options in code:
  ```ts
  auth: {
    persistSession: true,
    autoRefreshToken: true,
    detectSessionInUrl: true,
  }
  ```
  *(See [Section 13](#13-production-security-hardening-checklist) if you want sessions to expire when the browser tab closes.)*

---

## 6. Authentication Flows & Rules

Both pages share a centered full-screen layout: `min-h-screen bg-[#06070d] arena-grid-bg flex items-center justify-center px-4 py-12`, inner container `w-full max-w-md space-y-6`.

### 6.1 Student / Participant Login (`/login`)

- Back link: `<ArrowLeft /> Back to SpecteQ 2027` → `/`
- Card: `.hud-panel p-7 sm:p-8 space-y-6 shadow-2xl`
- Header:
  - Eyebrow: `PARTICIPANT ACCESS` (`font-mono text-xs text-indigo-300 uppercase`)
  - Heading: `Team Portal Sign In` (`font-display text-2xl sm:text-3xl font-extrabold text-white`)
  - Subtext: `Sign in with the team username or email issued by the SpecteQ Organizing Committee.`
- Error box (when set): rose border/bg banner with `AlertCircle` icon.
- Form fields:
  - **Team Username or Email** (`id="team-id"`, `type="text"`, `required`, `autoComplete="username"`, placeholder `test1`)
  - **Password** (`id="team-pw"`, `type="password"`, `required`, `autoComplete="current-password"`, placeholder `••••••••`)
  - Submit button: `.hud-btn-primary bg-white text-zinc-950 font-bold min-h-[44px]` with `LogIn` icon — label `Sign In to Portal` (`Authenticating...` while loading).
- Footer notice (NO Forgot Password link, NO self-signup):
  > `Team credentials are provisioned and managed exclusively by the SpecteQ Organizing Committee. Contact organizers if your team requires credential assistance.`
- **Disconnected-mode helper (`!supabaseConnected` only):**
  Renders a bordered box (`bg-[#090b14] border-zinc-800`) showing:
  - Label: `Test User Access` (`font-mono text-amber-300`)
  - Button: `Fill Test User 1` (fills `test1` / `Test@1234`)
  - Copy: `Test Users: test1 / test2 · Password: Test@1234`

#### `loginTeam(identifier, password)` Logic
1. Trim & lowercase `identifier`. Require both `identifier` and `password`.
2. If Supabase client exists **and** `cleanId.includes('@')`:
   - Call `sb.auth.signInWithPassword({ email: cleanId, password })`.
   - On success, match `state.teams` by `loginEmail` or any member's `email`; set `session` with `role: 'team'`, `teamId: matched?.id || state.teams[0]?.id`, `isSupabaseAuth: true`, and return `{ ok: true }`.
   - On error, capture `supabaseAuthError = error.message` and fall through to step 3.
3. Match local `state.teams` where `loginUsername`, `loginEmail`, or `teamCode` equals `cleanId` (case-insensitive):
   - If not found → return `{ ok: false, error: supabaseAuthError || 'No team account found matching that username or email.' }`.
   - If `status === 'disabled'` → return `{ ok: false, error: 'This team account has been disabled by the administrator.' }`.
   - If `passwordHashOrPreview !== password` → return `{ ok: false, error: 'Invalid credentials. Please verify your team password.' }`.
   - Set `session` with `role: 'team'`, `teamId: matchedTeam.id`, `isSupabaseAuth: false`, return `{ ok: true }`.
4. Navigate to `/dashboard` (`{ replace: true }`).

### 6.2 Admin Sign-In Gate (`/admin`)

- Back link: `<ArrowLeft /> Return to Main Website` → `/`
- Card: `.hud-panel-magenta p-7 sm:p-8 space-y-6 shadow-2xl`
- Header with `ShieldCheck` (`h-7 w-7 text-fuchsia-400`):
  - Eyebrow: `RESTRICTED AREA` (`font-mono text-xs text-fuchsia-300 uppercase`)
  - Heading: `SpecteQ Admin Sign In`
- Form fields:
  - **Administrator Email** (`id="admin-email"`, `type="email"`, `required`, placeholder `admin@specteq2027.com`, focus border `fuchsia-400`)
  - **Password** (`id="admin-pw"`, `type="password"`, `required`, placeholder `••••••••`)
  - Submit button: `.hud-btn-primary bg-fuchsia-600 text-white hover:bg-fuchsia-500 min-h-[44px]` — label `Sign In to Admin Console` (`Verifying Access...` while loading).
- **NO demo backdoor, NO Preview Admin box.**

#### `loginAdmin(email, password)` Logic
1. Trim & lowercase `email`. Require both fields.
2. If `!sb`, immediately return `{ ok: false, error: 'Supabase authentication is not configured for this build.' }`.
3. Call `sb.auth.signInWithPassword({ email: cleanEmail, password })`.
4. Verify authorization in `public.admins`:
   ```ts
   const { data: adminRow, error: adminError } = await sb
     .from('admins')
     .select('id, display_name')
     .eq('id', data.user.id)
     .maybeSingle();
   ```
5. If `adminError`: call `await sb.auth.signOut()` and return an error instructing the admin to verify `supabase/schema.sql` was run.
6. If `!adminRow`: call `await sb.auth.signOut()` and return `Access denied: ${cleanEmail} is signed in (Auth UID: ${data.user.id}), but is not listed in the public.admins table yet.`
7. Set `session` with `role: 'admin'`, `email: cleanEmail`, `displayName: adminRow.display_name || 'SpecteQ Admin'`, `isSupabaseAuth: true`.
8. Navigate to `/admin/dashboard` (`{ replace: true }`).

### 6.3 Auth State Sync & Logout

- On mount, `SpecteQProvider` subscribes to `sb.auth.onAuthStateChange`. If an authenticated Supabase user has a matching row in `public.admins`, it automatically sets the admin session.
- `logout()` calls `await sb.auth.signOut()` (if Supabase client exists) and clears `session` to `null`. Student logout redirects to `/login`; Admin logout redirects to `/admin`.

---

## 7. Student / Participant Portal Spec

### 7.1 Shell (`StudentLayout.tsx`)

- **Sidebar (`#1E1B4B`):**
  - Brand wordmark: `SpecteQ Portal` (`italic font-display font-bold`, `Q` in `text-indigo-300`) linking to `/dashboard`. Hidden when collapsed.
  - Primary nav links (exact order):
    1. `Dashboard` → `/dashboard` (`LayoutDashboard`)
    2. `Team Members` → `/portal/team` (`Users`)
    3. `Task Materials` → `/portal/materials` (`BookOpen`)
    4. `Schedule` → `/portal/schedule` (`Calendar`)
    5. `Announcements` → `/portal/announcements` (`Megaphone`)
    6. `Team Settings` → `/portal/settings` (`Settings`)
    7. `Contact Support` → `/portal/support` (`HelpCircle`)
  - **Dynamic `Active Stages` section** (`border-t border-indigo-900/70 pt-4`):
    - Lists all stages where `isPublished === true`, sorted ascending by `stageNumber`.
    - Each item links to `/portal/stages/${stage.id}` showing `Layers` icon + `Open` when `isActive === true`, or `Lock` icon + `Locked` when `isActive === false`.
  - Footer: `Public SpecteQ Website` (`/`), `Logout` (`LogOut`, `text-rose-200`).
- **Top Header (`bg-white border-b border-slate-200`):**
  - Mobile menu button + dynamic page `title`.
  - Right cluster: Team Name & `teamCode` (`hidden sm:block`), **Notification Bell**, `Settings` link (`hidden md:inline-flex` → `/portal/settings`).
  - **Notification Bell Dropdown (`w-80`):**
    - Filters `notifications` where `isEnabled === true` AND (`targetScope !== 'category' || !targetValue || targetValue === currentTeam.category`).
    - Unread count badge (`bg-violet-600 text-white rounded-full`).
    - Header with `Mark all read` button; each unread item shows violet tint + `Read` button; empty state: `No notifications right now.`
- **Automatic One-Time Popup Notification Modal:**
  - Displays `activePopup = unreadNotifs[0] || null` inside a centered modal (`role="dialog"`), backdrop `bg-slate-950/60 backdrop-blur-sm`.
  - Eyebrow: `ORGANIZER NOTICE`. Buttons: `X` and `Got It` — both call `markNotificationRead(activePopup.id)`.

### 7.2 Participant Dashboard (`/dashboard`)

1. **Urgent Announcement Banner** (only if a published announcement has `priority === 'Urgent'`): amber bordered bar showing `URGENT ANNOUNCEMENT · {category}`, title, content, and `View All` link → `/portal/announcements`.
2. **Welcome Card:**
   - `{teamCode} · {categoryName}` (`font-mono text-xs text-violet-700`)
   - `Welcome back, {teamName}`
   - `Current Active Phase: {currentFocusStage?.title || 'Onboarding'}`
   - Right-side progress bar: `Overall Competition Progress` = `Math.round((completedStagesCount / publishedStages.length) * 100)%` (0 if none published).
   - `currentFocusStage` selection: first active published stage not marked `completed`, else first active stage, else first published stage.
3. **6 Stat Cards** (`grid-cols-1 sm:grid-cols-2 lg:grid-cols-3`):
   - **Registration**: `Completed` (`text-emerald-700`) or `Pending`
   - **Payment Verification**: capitalized `paymentStatus` (`verified` / `pending` / `waived`)
   - **Team Profiles**: `{completedMembers} / {members.length} Completed` + link `Verify member details →` (`/portal/team`)
   - **Current Stage**: `Stage {n}` or `TBD` (`text-blue-700`) + `taskTitle`
   - **Stages Completed**: `{completedStagesCount} / {publishedStages.length}`
   - **Latest Quiz Score**: `{score} / {totalPossible}` (`Passed` / `Needs Review`) or `No Attempts Yet`
4. **Competition Progression Tracker:** 4-col grid of all published stages linking to `/portal/stages/:id`. Card tone:
   - `Locked` (`!stage.isActive`): slate
   - `Completed`: emerald
   - `Submitted`: blue
   - `Active`: violet
5. **Continue Where You Left Off (7 cols) + Quick Actions (5 cols):**
   - Focus card: description, deadline, `Progress: {pct}%`, button `Continue Stage {n} →`. Empty text: `No active stages published yet.`
   - Quick Actions grid: `Current Stage`, `Task Materials`, `Team Members`, `Schedule`, full-width `Contact Support & Organizers`.
6. **Live Sessions (for team category) + Upcoming Milestones:**
   - Enabled `liveSessions` matching `currentTeam.category` with external `Join Live Session` button (`target="_blank" rel="noopener noreferrer"`).
   - First 4 items of `schedule` + `Full Schedule` link (`/portal/schedule`).

### 7.3 Dynamic Stage Page (`/portal/stages/:stageId`)

- **Guard states:**
  - Stage not found → card with `Return to Dashboard`.
  - `!stage.isPublished || !stage.isActive` → lock card (`Lock` icon, message that stage unlocks automatically once activated by the committee, `Back to Dashboard` button).
- **Sections when unlocked:**
  - **A. Stage Overview:** `Stage {n} · {progress.status || 'Active'}`, title, `Start` / `Deadline`, description, violet progress bar (`{progressPct}% Complete`).
  - **B. Live Session Banner** (if an enabled `liveSession` matches `stage.stageNumber` and `currentTeam.category`): violet-tinted banner with `Join Live Session` button.
  - **C. Guidelines & Instructions:** numbered `<ol>` of `stage.guidelines` + toggle button `Mark Guidelines Reviewed` → `Guidelines Reviewed` (emerald).
  - **D. Stage-Specific Materials:** enabled materials where `stageId` matches and `category === 'all' || category === currentTeam.category`. Each card has `resourceType`, title, description, `Open Resource` external link, and `Mark Read` / `Completed` toggle.
  - **E. Quiz System** (rendered when `stage.hasQuiz && stageQuiz`):
    - Summary stats (4 cards): `Questions` (`quizQuestions.length`), `Time Limit` (`durationMinutes min`), `Passing Score` (`passingScorePct%`), `Attempts Left` (`maxAttempts - teamAttempts.length / maxAttempts`).
    - `Start Quiz` button appears only when `!quizActive && stageQuiz.isEnabled && attemptsRemaining > 0 && quizQuestions.length > 0`.
    - Disabled notice when `!stageQuiz.isEnabled`.
    - **Attempt History** list: Attempt `#`, timestamp, `Score: X / Y (Passed / Not Passed)`.
    - **Interactive Quiz Runner:**
      - Header: `Question X of N` + live countdown timer (`mm:ss`).
      - **Auto-submits** automatically when timer hits `0`.
      - Question navigation pills: current = violet filled, flagged = amber, answered = emerald, unanswered = white/slate.
      - Question types: `short` renders `<input type="text">`; `mcq` and `true_false` render selectable option buttons.
      - Controls: `Previous`, `Next`, `Mark Review` (toggles amber flag), `Submit Quiz`.
      - **Submit Confirmation Modal:** `Submit Quiz Answers?`, shows answered count out of total, buttons `Review Answers` / `Confirm Submit`.
  - **F. Practical Assignment / Submission** (rendered when `stage.hasAssignment`):
    - Shows title, status badge (if submitted), instructions, `Accepted formats` & `Max size`.
    - Displays reviewer feedback box (violet-tinted) if `teamSubmission.adminFeedback` is non-empty.
    - Form (shown when `!teamSubmission || stage.allowResubmission`):
      - `Submission Type`: `Link` (Simulation / External URL), `GitHub`, `Drive`, `File` (File Reference), `Text`.
      - `Resource / Submission URL` input + `Technical Notes` textarea.
      - Button: `Submit Assignment` (or `Update Submission`).

### 7.4 Team Members (`/portal/team`, alias `/team`)

- Header card: `{teamCode} · {catName}`, team name, institution, badge `{completedCount} / {members.length} Members Completed Profiles`.
- 2-col member cards (leader card gets `border-violet-300`): initials avatar, full name, leader/member role label, completion status (`Profile Complete` emerald / `Incomplete` amber), email, institution, toggle button `Verify & Complete Profile` / `Mark Incomplete`.

### 7.5 Task Materials Library (`/portal/materials`, alias `/materials`)

- Search bar (`Search guides, links, starter code...`) + resource type dropdown (`all`, `PDF`, `Document`, `Video`, `Link`, `Code`).
- Collapsible accordion per published stage (default open for `stage-0` and `stage-1` or any stage via `?? true`).
- Filters enabled materials matching `category === 'all' || category === currentTeam.category`.
- Each card: `resourceType`, title, description, `Open Resource` link, `Mark Complete` / `Completed` toggle button.

### 7.6 Competition Schedule (`/portal/schedule`, alias `/schedule`)

- Category filter chips: `All`, `Registration`, `Learning Phase`, `Implementation`, `Final Phase`.
- View toggle: `List View` (single column) vs `Timeline View` (2-column grid).
- Card shows category, status, title, description, `Start`, `End`, `Duration`.

### 7.7 Announcements (`/portal/announcements`, alias `/announcements`)

- Lists all `isPublished === true` announcements. `Urgent` announcements get `border-amber-300 bg-amber-50/30`.
- Shows category, priority, date, title, content. Empty state: `No official announcements published yet.`

### 7.8 Team Settings (`/portal/settings`, alias `/settings`)

- Two side-by-side cards:
  1. **Team Account Information** (read-only): Team Name, Team ID & Login Username (`{teamCode} · {loginUsername}`), Institution, Primary Email.
  2. **Account Credentials** (`Shield` icon): **NO change password form.** Explains credentials are managed centrally by the Organizing Committee for auditability, with button `Open Support Desk` → `/portal/support`.

### 7.9 Contact Support (`/portal/support`, alias `/support`)

- 2-column layout (5 / 7 cols):
  - **Left:** `Submit Support Request` form showing `siteConfig.committeeEmail`, fields: `Subject`, `Category` (`Registration`, `Payment`, `Technical Issue`, `Quiz / Task`, `Schedule`, `General Query`), `Description`, button `Submit Ticket`.
  - **Right top:** `Your Support Requests` (filtered by `currentTeam.id`), showing category, status, subject, description, and emerald `Organizer Reply:` box when `adminReply` is present.
  - **Right bottom:** `Quick FAQ` displaying the first 4 entries from `FAQ_DATA`.

---

## 8. Admin Panel Spec

### 8.1 Shell (`AdminLayout.tsx`)

- **Sidebar (`#080c17`, `border-r border-slate-800`):**
  - Brand: `ShieldCheck` (`text-fuchsia-400`) + `SpecteQ Admin` → `/admin/dashboard`.
  - 9 Nav links (active match uses `location.pathname.startsWith(item.to)`):
    1. `Dashboard` → `/admin/dashboard`
    2. `Teams` → `/admin/teams`
    3. `Schedule` → `/admin/schedule`
    4. `Leaderboard` → `/admin/leaderboard`
    5. `Quiz` → `/admin/quiz`
    6. `Content` → `/admin/content`
    7. `Live Sessions` → `/admin/live-sessions`
    8. `Notifications` → `/admin/notifications`
    9. `Settings` → `/admin/settings`
  - Footer: `View Public Website` (`/`), `Logout` (`text-rose-300`).
- **Top Header:** page title, **`Budget` button** (`Wallet` icon), admin email (`hidden md:inline font-mono text-xs text-zinc-400`), `Profile` link → `/admin/settings`.
- **Budget Placeholder Modal:** Displays `Status: Unspecified / To Be Defined` in amber box explaining expense tracking is reserved per §10 until expense categories are finalized.

### 8.2 Admin Dashboard (`/admin/dashboard`)

1. **4 Stat Cards:**
   - `TOTAL TEAMS` (with `Manage Teams →` link)
   - `ACTIVE TEAMS` (`text-emerald-400`)
   - `PENDING TEAMS` (`text-amber-400`)
   - `QUIZ / SUBMISSIONS / TICKETS` (`{attempts} · {submissions} · {openTickets}`, `text-fuchsia-300`)
2. **4 Quick Navigation Tiles:** `Register New Team` (`/admin/teams?tab=register`), `Quiz Control` (`/admin/quiz`), `Update Leaderboard` (`/admin/leaderboard`), `Announcements & Alerts` (`/admin/notifications`).
3. **Bottom 2-Column Split (6 / 6 cols):**
   - **Stage Activation Controls:** lists every stage with `Active` (emerald) / `Inactive` (zinc) toggle button (`toggleStageActive`). Empty state prompts using `Configure Stages`.
   - **Recent Admin Activity:** latest 6 `activityLogs` entries with `Full Audit Log →` link (`/admin/settings`).

### 8.3 Team Management (`/admin/teams`) & Team Detail (`/admin/teams/:teamId`)

- **Tabs:** `All Teams ({teams.length})` and `Register Team` (`?tab=register`).
- **One-Time Credentials Banner** (emerald, appears after registering a team or resetting a password):
  - Displays `Username`, `Login Email`, `Temporary Password`.
  - `Copy Credentials` button copies formatted multi-line text to clipboard; `Dismiss` clears banner.
- **Register Team Tab (`Register New Team (Admin Only)`):**
  - Fields: `Team Name *`, `Robot Category *` (3 categories), `Institution`, `Number of Members` (`2`, `3`, `4`, or `5`).
  - Dynamic member rows (first member defaults to `Team Leader`): `Name *`, `Email *`, `Role`.
  - Button: `Create Team & Generate Credentials`.
- **All Teams Tab:**
  - Filter bar: Search (name or `teamCode`), Category filter (`all` + 3 categories), Status filter (`all`, `active`, `pending`, `disabled`), Sort (`date`, `name`, `category`).
  - Paginated table (`pageSize = 8`) with columns: `Team ID`, `Team Name` (links to detail + `@username`), `Category`, `Members`, `Status`, `Actions`.
  - Row actions: `View` link, `Reset Password` (`KeyRound`), `Disable` / `Activate` toggle, `Delete` (`Trash2` → opens **Confirm Team Deletion** modal).
- **Team Detail Page (`/admin/teams/:teamId`):**
  - Back link `Back to All Teams`.
  - Edit card: `Edit Team Name`, `Robot Category`, `Save Changes`, plus `Reset Credentials` button showing inline emerald password banner with `Copy`.
  - `Team Members ({count})` card listing all members with `(Leader)` marker.
  - Bottom 2-col summary: `Quiz Scores` and `Leaderboard Scores` for this team.

### 8.4 Schedule (`/admin/schedule`) & Leaderboard (`/admin/leaderboard`)

- **Schedule Management:**
  - Left (5 cols): Add/Edit form (`Task Title *`, `Category`, `Status`, `Start Date`, `End Date`, `Duration`, `Description`; defaults `TBD`).
  - Right (7 cols): List of schedule tasks with `Edit` (`Edit3`) and `Delete` (`Trash2`) buttons.
- **Leaderboard Management:**
  - Stage switcher tabs (hardcoded keys): `stage-0` (`Stage 0 · Onboarding`), `stage-1` (`Stage 1 · Training`), `stage-2` (`Stage 2 · Hardware`), `stage-3` (`Stage 3 · Final Arena`).
  - Upsert score form: `Select Team`, `Numeric Score` (`step="0.5"`), `Add / Update Score` button (`bg-fuchsia-600`).
  - Rankings table: `Calculated Rank` (`#{rank}`), `Team`, `Score`, `Remove` button.

### 8.5 Quiz Management (`/admin/quiz`)

- Top bar: 3 tab buttons (`1. Question Bank & Assignment`, `2. Stage Quiz Settings`, `3. Results ({quizAttempts.length})`) + Stage selector dropdown (shows `No stages created yet` when empty).
- **Tab 1 — Question Bank & Assignment:**
  - Left (5 cols): `Create Bank Question` form — prompt textarea, `Question Type` (`mcq` / `true_false` / `short`), `Topic`, `Difficulty` (`Beginner` / `Intermediate` / `Advanced`), 4 option inputs (`Option A–D`, only for `mcq`), `Exact Correct Answer text` input, `Add to Question Bank` button.
  - Right (7 cols): Count bar (`Assigned to selected stage: N questions`) + list of bank questions with `Assign`/`Assigned` toggle and `Delete`.
- **Tab 2 — Stage Quiz Settings:**
  - Header with `Quiz Enabled` (emerald) / `Quiz Disabled` toggle.
  - 2-col numeric/select form (auto-saves on change via `upsertStageQuiz`): `Mode` (`manual` / `scheduled`), `Question Limit`, `Points / Question`, `Duration (Minutes)`, `Max Attempts`, `Passing Percentage (%)`.
- **Tab 3 — Results:**
  - Table: `Team`, `Stage`, `Score`, `Correct`, `Status` (`Passed` / `Not Passed`), `Inspect` button.
  - **Attempt Breakdown Modal:** displays score, time taken (`s`), and each answered question with green/red highlight and expected `Correct Answer`.

### 8.6 Content & Stage Management (`/admin/content`)

5 tabs:
1. **Task Materials:** Form (`Stage`, `Category`, `Material Title`, `Resource Type` [`PDF`, `Document`, `Video`, `Link`, `Code`, `ZIP`], `URL`, `Description`, `Publish Material`) + list with `Enabled`/`Hidden` toggle and `Delete`.
2. **Dynamic Stages:** Form (`Stage Number`, `Stage Title`, `Task Title`, `Description`, `Create & Publish Stage` — creates stage with `isPublished: true`, `isActive: true`, `hasQuiz: true`, `hasAssignment: true`, default guidelines, `allowResubmission: true`, `completionRules: { requireGuidelines: true, requireQuizPass: false, requireAssignment: true }`) + list with `Published`/`Draft` and `Active`/`Locked` toggles.
3. **Stage 3 Event:** Live-editing inputs for `title`, `venue`, `startDateTime`, `endDateTime`, `description`, `instructions`.
4. **Submissions ({count}):** Lists team submissions with external link, notes, feedback input, and status review buttons: `Accepted`, `Revision Required`, `Rejected`. Empty state: `No team assignment submissions yet.`
5. **Gallery ({count}):** Form (`Photo Title`, `Category` [`Arena Finals`, `Hardware & Prototyping`, `Training Workshops`], `Image asset path or URL`, `Caption`, `Add to Gallery`) + 2-col list with `Delete`.

### 8.7 Live Sessions (`/admin/live-sessions`)

- Tabs: `Stage 0 Sessions`, `Stage 1 Sessions`, `Stage 2 Sessions`.
- Renders 3-col grid of existing `liveSessions` cards matching `stageNum`: category badge, `Enabled`/`Disabled` toggle, auto-saving inputs for `title`, `meetingLink` (`https://meet.google.com/...`), `date`, `time`, `description`, footer badge `Auto-synced with Student Portal`.
- Empty state: `No session cards configured for Stage {stageNum} yet.` *(See Section 12 — there is no "Create Live Session" form in the current UI.)*

### 8.8 Notifications & Announcements (`/admin/notifications`)

3 tabs:
1. **Popup Alerts ({count}):** Create form (`Title`, `Message content`, `Target Scope`: `all` or `category` with dropdown of the 3 categories) + list with `Enabled`/`Paused` toggle and `Delete`.
2. **Announcements ({count}):** Publish form (`Title`, `Category` [6 options], `Priority` [`Normal`, `Important`, `Urgent`], `Details`, `Publish`) + list with `Delete`.
3. **Support Tickets ({count}):** Ticket cards with team name, category, status, subject, description, reply input, and buttons `Mark In Progress` / `Mark Resolved`.

### 8.9 Settings & Audit Log (`/admin/settings`)

- Left (6 cols): `Competition & Public Site Config` showing backend mode (`Connected to Supabase` vs `Local Preview Persistence`) + admin email. Editable fields: `Official Registration Google Form URL`, `Committee Email`, `Arena Venue Display Text`, `Team Size Note (Public Registration)`, `Registration Fee Note`. Buttons: `Save Configuration` and `Reset Preview State` (calls `resetDemoDatabase()`).
- Right (6 cols): `Admin Activity Audit Log` (`max-h-[520px] overflow-y-auto`, up to 60 entries newest-first) showing `action`, `timestamp`, `target`, `details`, and `actor`.

---

## 9. State Store, Actions & Exact Business Logic

All state lives in `SpecteQProvider` (`src/lib/store.tsx`) and is accessed via `useSpecteQ()`.

### Storage Keys (`localStorage`)

| Key | Contents |
|---|---|
| `specteq_2027_state_v2` | Full `PersistedState` object |
| `specteq_2027_session_v2` | Current `AuthSession | null` |
| `specteq_2027_read_notifs_v2` | `string[]` of dismissed/read popup notification IDs |

### Default Seed Data (`src/data/specteqData.ts`)

All arrays start empty (`[]`) **except** `INITIAL_TEAMS`, which keeps exactly 2 test accounts for offline/preview login:
- `test1` (`test1@team.specteq.dev`, `SQ27-0001`, `line-follower`, password `Test@1234`)
- `test2` (`test2@team.specteq.dev`, `SQ27-0002`, `maze-solver`, password `Test@1234`)

### Exact Algorithms

1. **Username Slugification (`createTeam`):**
   ```ts
   const baseSlug = cleanName.toLowerCase().replace(/[^a-z0-9]/g, '') || 'team';
   let username = baseSlug;
   let suffix = 1;
   while (state.teams.some((t) => t.loginUsername === username)) {
     username = `${baseSlug}${suffix}`;
     suffix += 1;
   }
   ```
   - `loginEmail`: `${username}@team.specteq.dev`
   - `teamCode`: `SQ27-${String(state.teams.length + 101).padStart(4, '0')}`
   - Team name uniqueness is enforced case-insensitively.

2. **Temporary Password Generator (`generateTempPassword`):**
   ```ts
   const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZabcdefghjkmnpqrstuvwxyz23456789!@#';
   let out = 'SQ27-';
   for (let i = 0; i < 6; i += 1) {
     out += chars[Math.floor(Math.random() * chars.length)];
   }
   return out;
   ```
   *(Omits visually ambiguous chars `I`, `O`, `i`, `l`, `o`, `0`, `1`.)*

3. **Quiz Grading (`submitQuizAttempt`):**
   - Takes `assignedQuestionIds`, maps to `questions`, slices to `quizCfg.questionCount`.
   - Compares `(answers[q.id] || '').trim().toLowerCase() === q.correctAnswer.trim().toLowerCase()`.
   - Each correct answer awards `quizCfg.pointsPerQuestion`. `totalPossible = assignedQs.length * quizCfg.pointsPerQuestion`.
   - `pct = totalPossible > 0 ? Math.round((score / totalPossible) * 100) : 0`.
   - `passed = pct >= quizCfg.passingScorePct`.
   - Auto-completes stage (`progressPct: 100`, `status: 'completed'`) if `passed && (!stage?.hasAssignment || !stage.completionRules.requireAssignment)`; otherwise sets `progressPct = Math.max(prev, 70)`.

4. **Stage Progress Percentage Updates:**
   - `markGuidelinesReviewed`: `progressPct = Math.max(prev, 35)`, `guidelinesReviewed = true`.
   - `toggleMaterialCompleted`: existing record → `Math.min(100, Math.max(prev, 25 + nextIds.length * 15))`; new record → `25`.
   - `submitQuizAttempt`: `100` (if auto-complete) or `Math.max(prev, 70)`.
   - `submitAssignment`: `status = 'submitted'`, `progressPct = Math.max(prev, 90)`.
   - `reviewSubmission`: when `status === 'Accepted'`, sets `status = 'completed'`, `progressPct = 100`.

5. **Leaderboard Ranking (`getRankedLeaderboard`):**
   - Excludes teams where `team.status === 'disabled'`.
   - Optional `categoryFilter`.
   - Sort: `b.score - a.score || a.teamName.localeCompare(b.teamName)`.
   - **Standard competition ranking (ties share rank, skipping next):** `1, 2, 2, 4...`.

6. **Cascade Delete (`deleteTeam`):**
   - Removes the team and filters out its matching entries from `leaderboard`, `quizAttempts`, and `submissions`.

7. **Activity Audit Log (`appendLog`):**
   - Prepends newest entry with `actor = session?.email || 'admin'`, capped at the most recent **`60`** entries.

### Complete Context Action Signatures

```ts
// Auth
loginTeam(identifier: string, password: string): Promise<{ok: boolean; error?: string}>
loginAdmin(email: string, password: string): Promise<{ok: boolean; error?: string}>
logout(): Promise<void>

// Teams
createTeam(input: { teamName: string; category: CategorySlug; institution: string; members: Omit<TeamMember, 'id'>[] }): {team: Team; generatedPassword: string} | {error: string}
updateTeam(teamId: string, patch: Partial<Team>): void
setTeamStatus(teamId: string, status: TeamStatus): void
resetTeamCredentials(teamId: string): {username: string; password: string} | null
deleteTeam(teamId: string): void
updateTeamMemberProfile(teamId: string, memberId: string, patch: Partial<TeamMember>): void

// Stages & Progress
upsertStage(stage: CompetitionStage): void
deleteStage(stageId: string): void
toggleStageActive(stageId: string): void
markGuidelinesReviewed(stageId: string, teamId: string): void
toggleMaterialCompleted(stageId: string, teamId: string, materialId: string): void

// Schedule
upsertScheduleTask(task: ScheduleTask): void
deleteScheduleTask(taskId: string): void

// Quiz
upsertQuestion(q: QuizQuestion): void
deleteQuestion(qId: string): void
upsertStageQuiz(cfg: StageQuizConfig): void
submitQuizAttempt(params: { stageId: string; teamId: string; answers: Record<string, string>; timeTakenSeconds: number }): QuizAttempt | null

// Leaderboard
upsertLeaderboardScore(stageKey: string, teamId: string, score: number): void
removeLeaderboardScore(entryId: string): void
getRankedLeaderboard(stageKey: string, categoryFilter?: CategorySlug | 'all'): RankedLeaderboardEntry[]

// Materials & Submissions
upsertMaterial(mat: TaskMaterial): void
deleteMaterial(matId: string): void
submitAssignment(params: { stageId: string; teamId: string; submissionType: AssignmentSubmission['submissionType']; contentUrl: string; notes: string }): void
reviewSubmission(submissionId: string, status: SubmissionStatus, adminFeedback: string): void

// Live Sessions, Announcements, Notifications, Support, Gallery, Config
upsertLiveSession(session: LiveSession): void
upsertAnnouncement(ann: Announcement): void
deleteAnnouncement(annId: string): void
upsertNotification(notif: PopupNotification): void
deleteNotification(notifId: string): void
markNotificationRead(notifId: string): void
markAllNotificationsRead(): void
createSupportTicket(params: { teamId: string; subject: string; category: SupportTicket['category']; description: string }): void
updateSupportTicket(ticketId: string, status: SupportTicket['status'], adminReply?: string): void
upsertGalleryItem(item: GalleryItem): void
deleteGalleryItem(itemId: string): void
updateStage3Event(cfg: Stage3EventConfig): void
updateSiteConfig(cfg: SiteConfig): void
resetDemoDatabase(): void
pushToast(message: string, type?: 'success' | 'error' | 'info'): void
dismissToast(id: string): void
```

---

## 10. Complete TypeScript Data Models

Copy verbatim into `src/types/specteq.ts`:

```ts
export type CategorySlug = 'line-follower' | 'maze-solver' | 'self-balancing';

export type TeamStatus = 'active' | 'pending' | 'disabled';
export type PaymentStatus = 'pending' | 'verified' | 'waived';

export interface TeamMember {
  id: string;
  fullName: string;
  email: string;
  role: string;
  isLeader: boolean;
  institution: string;
  profileCompleted: boolean;
}

export interface Team {
  id: string;
  teamCode: string;
  teamName: string;
  loginUsername: string;
  loginEmail: string;
  passwordHashOrPreview: string;
  category: CategorySlug;
  institution: string;
  status: TeamStatus;
  registrationComplete: boolean;
  paymentStatus: PaymentStatus;
  members: TeamMember[];
  createdAt: string;
  updatedAt: string;
}

export type StageProgressStatus =
  | 'locked'
  | 'upcoming'
  | 'active'
  | 'submitted'
  | 'under_evaluation'
  | 'completed';

export interface StageCompletionRules {
  requireGuidelines: boolean;
  requireQuizPass: boolean;
  requireAssignment: boolean;
}

export interface CompetitionStage {
  id: string;
  stageNumber: number;
  slug: string;
  title: string;
  taskTitle: string;
  description: string;
  guidelines: string[];
  startDate: string;
  deadline: string;
  estimatedDuration: string;
  isPublished: boolean;
  isActive: boolean;
  hasQuiz: boolean;
  hasAssignment: boolean;
  assignmentTitle: string;
  assignmentInstructions: string;
  acceptedFormats: string;
  maxFileSizeMb: number;
  allowResubmission: boolean;
  completionRules: StageCompletionRules;
}

export interface StageTeamProgress {
  stageId: string;
  teamId: string;
  guidelinesReviewed: boolean;
  completedMaterialIds: string[];
  status: StageProgressStatus;
  progressPct: number;
  updatedAt: string;
}

export type ScheduleStatus = 'Upcoming' | 'Active' | 'Completed' | 'Deadline Passed' | 'Cancelled';
export type ScheduleCategory = 'Registration' | 'Learning Phase' | 'Implementation' | 'Final Phase';

export interface ScheduleTask {
  id: string;
  title: string;
  description: string;
  category: ScheduleCategory;
  duration: string;
  startDate: string;
  endDate: string;
  status: ScheduleStatus;
  sortOrder: number;
}

export type QuestionType = 'mcq' | 'true_false' | 'short';

export interface QuizQuestion {
  id: string;
  questionText: string;
  questionType: QuestionType;
  options: string[];
  correctAnswer: string;
  explanation: string;
  points: number;
  topic: string;
  difficulty: 'Beginner' | 'Intermediate' | 'Advanced';
}

export interface StageQuizConfig {
  id: string;
  stageId: string;
  title: string;
  description: string;
  mode: 'manual' | 'scheduled';
  isEnabled: boolean;
  startAt: string;
  endAt: string;
  questionCount: number;
  pointsPerQuestion: number;
  passingScorePct: number;
  durationMinutes: number;
  maxAttempts: number;
  randomizeQuestions: boolean;
  randomizeOptions: boolean;
  revealAnswers: boolean;
  assignedQuestionIds: string[];
}

export interface QuizAttempt {
  id: string;
  stageQuizId: string;
  stageId: string;
  teamId: string;
  attemptNumber: number;
  score: number;
  totalPossible: number;
  correctCount: number;
  passed: boolean;
  status: 'Completed' | 'Pending';
  timeTakenSeconds: number;
  answers: Record<string, string>;
  completedAt: string;
}

export interface LeaderboardScore {
  id: string;
  stageKey: string;
  teamId: string;
  score: number;
  updatedAt: string;
}

export type ResourceType = 'PDF' | 'Document' | 'Video' | 'Link' | 'Code' | 'ZIP' | 'Presentation';

export interface TaskMaterial {
  id: string;
  stageId: string;
  category: CategorySlug | 'all';
  title: string;
  description: string;
  resourceType: ResourceType;
  url: string;
  isEnabled: boolean;
  createdAt: string;
}

export type SubmissionStatus =
  | 'Not Started'
  | 'In Progress'
  | 'Submitted'
  | 'Late Submission'
  | 'Under Review'
  | 'Accepted'
  | 'Rejected'
  | 'Revision Required';

export interface AssignmentSubmission {
  id: string;
  stageId: string;
  teamId: string;
  submissionType: 'Link' | 'GitHub' | 'Drive' | 'Text' | 'File';
  contentUrl: string;
  notes: string;
  status: SubmissionStatus;
  adminFeedback: string;
  submittedAt: string;
  updatedAt: string;
}

export interface LiveSession {
  id: string;
  stageNumber: number;
  category: CategorySlug;
  isEnabled: boolean;
  title: string;
  meetingLink: string;
  description: string;
  date: string;
  time: string;
}

export type AnnouncementPriority = 'Normal' | 'Important' | 'Urgent';
export type AnnouncementCategory =
  | 'General'
  | 'Important'
  | 'Schedule Update'
  | 'Task Update'
  | 'Technical Notice'
  | 'Deadline Reminder';

export interface Announcement {
  id: string;
  title: string;
  content: string;
  category: AnnouncementCategory;
  priority: AnnouncementPriority;
  attachmentUrl?: string;
  isPublished: boolean;
  createdAt: string;
}

export interface PopupNotification {
  id: string;
  title: string;
  description: string;
  targetScope: 'all' | 'stage' | 'category';
  targetValue?: string;
  isEnabled: boolean;
  createdAt: string;
}

export interface SupportTicket {
  id: string;
  teamId: string;
  subject: string;
  category: 'Registration' | 'Payment' | 'Technical Issue' | 'Quiz / Task' | 'Schedule' | 'General Query';
  description: string;
  status: 'Submitted' | 'In Progress' | 'Resolved';
  adminReply?: string;
  createdAt: string;
  updatedAt: string;
}

export interface GalleryItem {
  id: string;
  title: string;
  caption: string;
  category: 'Arena Finals' | 'Hardware & Prototyping' | 'Training Workshops';
  imageUrl: string;
  year: string;
  isFeatured: boolean;
}

export interface ActivityLog {
  id: string;
  actor: string;
  action: string;
  target: string;
  details: string;
  timestamp: string;
}

export interface Stage3EventConfig {
  title: string;
  description: string;
  venue: string;
  startDateTime: string;
  endDateTime: string;
  instructions: string;
  isPublished: boolean;
}

export interface SiteConfig {
  eventTitle: string;
  registrationOpen: boolean;
  googleFormUrl: string;
  committeeEmail: string;
  committeePhone: string;
  venueText: string;
  teamSizeNote: string;
  registrationFeeNote: string;
  heroHudStatus: string;
  instagramUrl: string;
  linkedinUrl: string;
  youtubeUrl: string;
}

export interface AuthSession {
  role: 'admin' | 'team';
  email: string;
  displayName: string;
  teamId?: string;
  isSupabaseAuth: boolean;
}
```

---

## 11. Supabase PostgreSQL Schema & RLS Policies

Run `supabase/schema.sql` in the Supabase SQL Editor. All tables enable **Row Level Security (RLS)**.

### Core Tables Overview

| Table | Purpose | Public (`anon`) | Team (`authenticated`) | Admin (`public.is_admin()`) |
|---|---|---|---|---|
| `public.admins` | Maps `auth.users(id)` to admin role (`admin` / `super_admin`) | None | Self-read only (`id = auth.uid()`) | Full CRUD |
| `public.site_config` | Key-value JSONB (`main`, `stage3_event`) | `SELECT` | `SELECT` | Full CRUD |
| `public.teams` | Team accounts, linked via `auth_user_id` | None | `SELECT` own row | Full CRUD |
| `public.team_members` | Roster rows (`ON DELETE CASCADE`) | None | `SELECT` / `UPDATE` own team | Full CRUD |
| `public.stages` | Dynamic competition stages | `SELECT` published | `SELECT` published | Full CRUD |
| `public.stage_team_progress` | Per-team guidelines, read materials, % | None | `ALL` own team | Full CRUD |
| `public.schedule_tasks` | Event timeline tasks | `SELECT` | `SELECT` | Full CRUD |
| `public.quiz_questions` | Independent question bank | None | `SELECT` *(see §13!)* | Full CRUD |
| `public.stage_quizzes` | Per-stage quiz rules & window | None | `SELECT` | Full CRUD |
| `public.stage_quiz_questions` | Join table (quiz ↔ question) | None | `SELECT` | Full CRUD |
| `public.quiz_attempts` | Submitted attempts & scores | None | `ALL` own team | Full CRUD |
| `public.leaderboard_scores` | Numeric scores (`UNIQUE (stage_key, team_id)`) | `SELECT` | `SELECT` | Full CRUD |
| `public.materials` | Stage/category learning resources | None | `SELECT` enabled | Full CRUD |
| `public.submissions` | Practical assignment submissions | None | `ALL` own team | Full CRUD |
| `public.live_sessions` | Google Meet cards (`UNIQUE (stage_number, category)`) | None | `SELECT` enabled for own category | Full CRUD |
| `public.announcements` | Official announcements | `SELECT` published | `SELECT` published | Full CRUD |
| `public.notifications` | Login popup alerts | None | `SELECT` enabled | Full CRUD |
| `public.notification_reads` | Composite PK `(notification_id, team_id)` | None | `ALL` own team | Full CRUD |
| `public.support_tickets` | Team support desk tickets | None | `ALL` own team | Full CRUD |
| `public.gallery_items` | Event gallery metadata | `SELECT` | `SELECT` | Full CRUD |
| `public.activity_logs` | Admin audit trail | None | None | Full CRUD |
| `public.missions` | 3 competition tracks (`line-follower`, `maze-solver`, `self-balancing`) | `SELECT` | `SELECT` | Full CRUD |

### Key Helper Function

```sql
CREATE OR REPLACE FUNCTION public.is_admin()
RETURNS BOOLEAN
LANGUAGE sql STABLE SECURITY DEFINER SET search_path = public
AS $$
  SELECT EXISTS (SELECT 1 FROM public.admins WHERE id = auth.uid());
$$;
```

### Grants

```sql
GRANT USAGE ON SCHEMA public TO anon, authenticated;
GRANT SELECT ON public.site_config, public.schedule_tasks, public.gallery_items,
  public.leaderboard_scores, public.stages, public.announcements, public.missions TO anon;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO authenticated;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO authenticated;
GRANT EXECUTE ON FUNCTION public.is_admin() TO anon, authenticated;
```

### Adding an Admin User in Supabase

1. Go to **Authentication → Users → Add User** in Supabase Dashboard and create the admin email/password.
2. Copy the user's **UUID** (`auth.users.id`) and run:
   ```sql
   INSERT INTO public.admins (id, email, display_name, role)
   VALUES ('<AUTH_USER_UUID>', 'admin@yourdomain.com', 'SpecteQ Admin', 'super_admin');
   ```

---

## 12. Current Implementation Notes & Known Gaps

Be aware of these exact behaviors in the current reference build before deciding whether to replicate or upgrade them:

1. **Hybrid Persistence (Supabase vs `localStorage`):**
   - **Connected to Supabase today:** Admin login (`loginAdmin`), Student email login (`loginTeam` when identifier contains `@`), public hydration of `missions`, `site_config` (`main` + `stage3_event`), `schedule_tasks`, and published `stages` on mount, and Admin writes for `updateSiteConfig` / `updateStage3Event`.
   - **Currently `localStorage`-only:** All other CRUD mutations (`createTeam`, `upsertStage`, `upsertQuestion`, `submitQuizAttempt`, `upsertLeaderboardScore`, `submitAssignment`, `reviewSubmission`, `upsertMaterial`, `upsertLiveSession`, `upsertAnnouncement`, `upsertNotification`, `createSupportTicket`, `updateSupportTicket`, `upsertGalleryItem`). To run a real multi-device competition, wire each store action to its corresponding table in `supabase/schema.sql`.
2. **Team Login Fallback:** If `sb.auth.signInWithPassword` fails on `/login` with an email, `loginTeam` still checks local `state.teams` before returning the Supabase error. Remove that fallback in production.
3. **Live Sessions Creation:** `AdminLiveSessionsPage` currently edits existing session cards only — it has no "Create new session" form yet. Seed the 9 cards (`stages 0–2 × 3 categories`) or add a create form.
4. **Unused Schema/Type Fields (UI not yet rendered):**
   - `StageQuizConfig`: `startAt`, `endAt`, `randomizeQuestions`, `randomizeOptions`, `revealAnswers` exist in the type & SQL schema, but the Settings tab UI only renders `mode`, `questionCount`, `pointsPerQuestion`, `durationMinutes`, `maxAttempts`, `passingScorePct`, and `isEnabled`.
   - `PopupNotification.targetScope`: `'stage'` exists in the type, but the Admin dropdown only exposes `'all'` and `'category'`.
   - `StudentMaterialsPage` type filter omits `'ZIP'` and `'Presentation'` (Admin material form offers `'ZIP'`; type includes both).
   - `AdminContentPage` `Dynamic Stages` tab has create + publish/active toggles, but no edit/delete UI for existing stages.
5. **Budget Modal:** Clicking `Budget` in `AdminLayout` intentionally opens a reserved placeholder modal (`Status: Unspecified / To Be Defined`).

---

## 13. Production Security Hardening Checklist

Recommended upgrades when moving from prototype/UI crafting to live deployment (e.g., **Cloudflare Pages + Supabase**):

- [ ] **End session on tab close:** Switch Supabase Auth storage from `localStorage` to `sessionStorage` (or move auth behind `HttpOnly; Secure; SameSite=Strict` cookies via Cloudflare Pages Functions) so closing the tab requires re-login.
- [ ] **Hide database APIs from the browser:** Proxy authenticated/sensitive DB calls through server-side endpoints (e.g., Cloudflare Pages `/functions/api/*`) using the `service_role` key only on the server; remove direct client `supabase.from(...)` calls where hiding traffic is required.
- [ ] **Server-side quiz grading:** Never allow `authenticated` students to `SELECT quiz_questions.correct_answer`! Create a view/RPC excluding `correct_answer`, grade attempts server-side, and write `quiz_attempts` via a `SECURITY DEFINER` RPC or server route.
- [ ] **Strict team creation & password resets:** Use Supabase Admin API (`auth.admin.createUser` / `updateUserById`) strictly inside an admin-verified server route instead of storing plaintext `passwordHashOrPreview`.
- [ ] **Disable public Auth sign-ups** in Supabase Dashboard (`Authentication → Sign In / Providers`) since only admins create accounts.
- [ ] **Brute-force & abuse protection:** Put **Cloudflare Turnstile** on `/login` and `/admin`, enable **Cloudflare WAF rate-limiting rules** on auth endpoints, and verify Supabase Auth rate limits.
- [ ] **Restrict CORS / `allowed_origins` & RLS writes:** Tighten `GRANT` statements so `authenticated` only gets the exact verbs each table's RLS policy permits (e.g., students should never mutate `leaderboard_scores`, `stages`, `materials`, `quiz_questions`, or `activity_logs`).
- [ ] **Remove test accounts & local fallbacks** (`INITIAL_TEAMS` `test1`/`test2` and `Test User Access` UI block) before launch.

---

## 14. Local Setup, Build & Deployment

```bash
# 1. Install dependencies
npm ci --legacy-peer-deps

# 2. Configure environment
cp .env.example .env
# Fill in VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY

# 3. Start development server (http://localhost:3000)
npm run dev

# 4. Type-check
npm run lint

# 5. Production build
npm run build

# Subpath hosting (e.g. GitHub Pages):
VITE_BASE_PATH=/SpecteQ/ npm run build
```

### GitHub Pages / Cloudflare Pages SPA Routing Note

- **GitHub Pages:** Set repository variables/secrets `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`, build with `VITE_BASE_PATH=/<repo-name>/`, and keep the SPA query-string fallback script in `index.html`.
- **Cloudflare Pages:** Leave `VITE_BASE_PATH=/`, set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in project environment variables, output directory `dist`, build command `npm run build`.
