# MediCore

MediCore is a frontend-focused healthcare SaaS dashboard for clinical operations teams. It provides a secure sign-in experience, operational KPIs, patient management, analytics, and AI-assisted patient summaries — structured like a production app while running on simulated data for demo purposes.

**Live demo:** [medicore-bice.vercel.app/login](https://medicore-bice.vercel.app/login)

| Email | Password |
|-------|----------|
| `test@medicore.com` | `Test@1234` |

Google sign-in is also supported when Firebase is configured.

Demo login fields are **prefilled** on the sign-in page so recruiters can click **Sign in** immediately. To change or disable this, see [Demo login for recruiters](#demo-login-for-recruiters) below.

---

## What it does

MediCore simulates a care-team dashboard where authenticated users can:

- **Monitor operations** — view KPIs, recent activity, and quick actions on the dashboard
- **Analyze trends** — explore admissions, departmental health, and recovery metrics with interactive charts
- **Manage patients** — search, paginate, and switch between grid/list views; open a side panel for full records
- **Add patients** — create new records with validation and toast feedback
- **Generate AI summaries** — get Groq-powered clinical summaries from patient context inside the patient panel

The UI emphasizes realistic loading states, empty states, error handling, and responsive layouts — not just static screens.

---

## Features

### Authentication
- Firebase Authentication (email/password + Google)
- Session persistence and protected routes
- User-friendly error messages (no raw Firebase errors in the UI)

### Dashboard
- Animated KPI cards (patients, critical cases, appointments, recovery rate)
- Recent activity feed and quick actions
- Skeleton loaders that match final layout

### Analytics
- Line, bar, and pie charts (Recharts)
- Date range controls
- Curated datasets for stable demo behavior

### Patient module
- Grid and list view toggle
- Debounced search, pagination, rows-per-page control
- Side panel with full patient details
- Add-patient modal with form validation

### AI patient summary
- Groq (`llama-3.1-8b-instant`) summaries from patient data
- Streaming responses in local development
- Serverless JSON fallback in production (Vercel)
- Abort support and one-time generation guard

### Notifications
- In-app toast notifications for actions (success, error, cancellation)
- Browser notifications via service worker (e.g. welcome-back, AI summary complete)

---

## Tech stack

| Layer | Technologies |
|-------|--------------|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS 4, Framer Motion |
| Routing | React Router 7 |
| State | Zustand |
| Charts | Recharts |
| Auth | Firebase Authentication |
| AI | Groq SDK |
| Dev server | Express (local AI proxy only) |
| Deploy | Vercel |

---

## Project structure

```
medicore/
├── api/                  # Vercel serverless AI endpoint (production)
├── server/               # Local Express AI server (development)
├── public/               # Static assets, service worker
└── src/
    ├── components/       # UI, layout, patient components
    ├── hooks/            # Auth, patients, notifications, toasts
    ├── pages/            # Dashboard, Analytics, Patients, Login
    ├── services/         # Data layer, Firebase, AI, notifications
    ├── store/            # Zustand stores (auth, patients, theme, etc.)
    ├── types/            # Shared TypeScript types
    └── utils/            # Helpers and validation
```

---

## Getting started

### Prerequisites

- Node.js 18+
- npm
- A [Firebase](https://firebase.google.com/) project (for auth)
- A [Groq](https://groq.com/) API key (for AI summaries)

### Install

```bash
npm install
```

### Environment variables

Create a `.env` file in the project root:

```env
# Firebase (client — required for sign-in)
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_APP_ID=
VITE_FIREBASE_MESSAGING_SENDER_ID=

# Groq (server — required for AI summaries)
GROQ_API_KEY=

# Optional: local AI server port (default 8787)
AI_SERVER_PORT=8787

# Optional: demo login prefill for recruiters (enabled by default)
VITE_PREFILL_DEMO_CREDS=true
VITE_DEMO_EMAIL=test@medicore.com
VITE_DEMO_PASSWORD=Test@1234
```

### Run locally

Start both the Vite frontend and the local AI server (recommended):

```bash
npm run dev:full
```

Or run them separately:

```bash
npm run dev      # Frontend only (http://localhost:5173)
npm run server   # AI server only (http://localhost:8787)
```

In development, Vite proxies `/api` requests to the local Express server for streaming AI responses.

### Other scripts

```bash
npm run build    # Type-check and production build
npm run preview  # Preview production build
npm run lint     # ESLint
```

---

## Architecture

### Simulated API layer

Dashboard, analytics, and patient data are fetched through service modules (`src/services/`) rather than being read directly from mocks in components. This mirrors a real backend integration and keeps loading, caching, and error handling consistent.

The data layer includes in-memory caching and request deduplication to avoid redundant calls during navigation.

### State management

[Zustand](https://github.com/pmndrs/zustand) stores handle:

- Authentication session
- Patient list and filters
- Notifications and toasts
- UI preferences (sidebar, theme)

### AI summary flow

```
Client  →  POST /api/ai-summary  →  Groq API
                │
                ├─ Development: Express server (streaming text)
                └─ Production:  Vercel serverless function (JSON)
```

1. The client sends patient context to `/api/ai-summary`.
2. **Development:** Vite proxies to `server/ai-server.mjs`, which streams tokens from Groq.
3. **Production:** `api/ai-summary.ts` runs as a serverless function and returns a complete summary as JSON.
4. The frontend supports both streaming and non-streaming responses, with `AbortController` for cancellation.

---

## Demo login for recruiters

The login page prefills email and password so reviewers can sign in with one click. This is controlled in `src/pages/Login.tsx`:

```ts
const prefillDemoCreds = import.meta.env.VITE_PREFILL_DEMO_CREDS !== "false";

const initialFormState = prefillDemoCreds
  ? {
      email: import.meta.env.VITE_DEMO_EMAIL ?? "test@medicore.com",
      password: import.meta.env.VITE_DEMO_PASSWORD ?? "Test@1234",
    }
  : { email: "", password: "" };
```

| Variable | Default | Purpose |
|----------|---------|---------|
| `VITE_PREFILL_DEMO_CREDS` | enabled | Set to `false` to show empty login fields |
| `VITE_DEMO_EMAIL` | `test@medicore.com` | Prefilled email |
| `VITE_DEMO_PASSWORD` | `Test@1234` | Prefilled password |

**On Vercel:** add these under Project → Settings → Environment Variables if you want custom demo creds, or leave them unset to use the defaults above.

**Important:** The prefilled account must exist in your Firebase project (Authentication → Users). Create it with the same email/password if it is not there already.

---

The app is deployed on [Vercel](https://vercel.com/). Vercel does not run long-lived Node servers, so:

- The AI endpoint is implemented as a serverless function in `api/ai-summary.ts`
- The Express server in `server/` is used only for local development
- Set `GROQ_API_KEY` and all `VITE_FIREBASE_*` variables in the Vercel project settings

---

## License

Private project — not published to npm.
