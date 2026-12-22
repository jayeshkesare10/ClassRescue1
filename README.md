# ClassRescue

**Unexpected Changes. Intelligent Solutions.**

AI-powered timetable recovery web app built for **AIgnite 2026**. A coordinator describes a disruption in plain English; ClassRescue extracts structured details, finds a clash-free recovery using a deterministic solver, applies changes atomically only after explicit confirmation, and drafts a copy-ready student notice.

---

## Architecture

- **Frontend (`frontend/`)**: React 19, Vite 6, TypeScript, Tailwind CSS v4, React Router v7, Lucide icons, Framer Motion.
- **Backend (`backend/`)**: Node.js, Express, TypeScript, REST API, Zod validation.
- **AI Parsing (`backend/src/ai/`)**: Google Gemini API (`@google/genai` with `interactions.create` + JSON Schema structured output, model configurable via `GEMINI_MODEL`). Transparently falls back to a deterministic rule-based parser labeled **`Fallback parser`** if Gemini is unavailable or rate-limited. **AI never validates schedules.**
- **Scheduling Engine (`backend/src/scheduling/`)**: Pure deterministic backtracking solver enforcing:
  - Half-open intervals `[start, end)` in `Asia/Kolkata`
  - Existing lectures keep their faculty & room unless hit by a disruption
  - New assignments require explicit free-period entries in `resource_availability`
  - Zero faculty, class, or room double-bookings; labs only move to compatible labs
  - No invented faculty qualifications — allows any free faculty and flags `"subject expertise not verified"` (automatically enforces qualifications once added)
  - Joint multi-lecture solving ranked by: keep time → keep room → keep faculty → fewest changes (deterministic tie-break)
- **Database (`database/`)**: Supabase PostgreSQL (`schema.sql`, `seed.sql`, `policies.sql`, `rpc.sql`) with:
  - Tables: `profiles`, `faculty`, `classes`, `subjects`, `rooms`, `timetable`, `resource_availability`, `disruptions`, `rescheduling_history`, `notifications`, `schedule_versions`, `timetable_overrides`
  - Atomic transactional apply (`apply_reschedule_batch`) with optimistic locking (`schedule_versions`) to reject stale proposals (`409 STALE_PROPOSAL`)
  - Atomic transactional undo (`undo_last_batch`) reversing only the latest batch
  - Automatic persistent Local Demo Mode when Supabase credentials are absent, plus isolated per-session judge demo sandboxes with **Reset demo**

---

## Quick Start

### 1. Environment Variables
Copy `.env.example` values into `backend/.env` and `frontend/.env`:

| Variable | Location | Purpose |
|---|---|---|
| `PORT` | Backend | API port (default `4000`) |
| `FRONTEND_ORIGIN` | Backend | Allowed CORS origin(s), comma-separated |
| `GEMINI_API_KEY` | Backend | Google Gemini API key (server-side only) |
| `GEMINI_MODEL` | Backend | Gemini model ID (default `gemini-3.8-flash`) |
| `SUPABASE_URL` | Backend | Supabase project URL (optional for local demo mode) |
| `SUPABASE_ANON_KEY` | Backend | Supabase anon key |
| `SUPABASE_SERVICE_ROLE_KEY` | Backend | Service-role key (**backend only**) |
| `DEMO_JWT_SECRET` | Backend | HMAC signing secret for judge demo sessions |
| `VITE_API_BASE_URL` | Frontend | Backend API URL (e.g. `http://localhost:4000/api`) |
| `VITE_SUPABASE_URL` | Frontend | Optional Supabase URL for email auth |
| `VITE_SUPABASE_ANON_KEY` | Frontend | Optional Supabase anon key for email auth |

### 2. Database Setup (Supabase PostgreSQL)
Run the SQL files in order inside the Supabase SQL Editor:
1. `database/schema.sql`
2. `database/policies.sql`
3. `database/rpc.sql`
4. `database/seed.sql`

> **Note:** `seed.sql` seeds the exact official AIgnite 2026 timetable and free periods with empty `qualified_subjects` arrays (no invented qualifications).

### 3. Run Locally
```bash
# Backend
cd backend
npm install
npm run dev

# Frontend (separate terminal)
cd frontend
npm install
npm run dev
```

Health check: `GET /api/health` → `{"status":"ok","service":"ClassRescue API",...}`

---

## Official Acceptance Tests (1–7)

Run the automated backend test suite:
```bash
cd backend
npm test
```

> **Windows path note:** If your workspace folder contains `&` (e.g., `Sp&IR project`), run directly via Node:
> ```bash
> node node_modules/tsx/dist/cli.mjs --test src/scheduling/__tests__/engine.test.ts
> ```

| # | Scenario | Expected Result | Status |
|---|---|---|---|
| 1 | `"Patil sir is on leave after 11."` | SY-B DSA 11–12 → Deshmukh, Room 302 (`subject expertise not verified`); SY-A DSA 10–11 unaffected | PASS |
| 2 | `"Room 302 is unavailable from 11 AM to 1 PM."` | SY-B DSA & Maths → Room 303, same times & faculty | PASS |
| 3 | `"Lab 2 computers are not working today."` | SY-A DBMS Lab → 12–13, Lab 1, Kulkarni | PASS |
| 4 | Apply test 1, then test 3 | Both changes persist clash-free across restarts; undo reverts only latest | PASS |
| 5 | `"Lab 1 and Lab 2 are both down today."` | Clear no-solution result for DBMS Lab; nothing changes | PASS |
| 6 | `"Sir is not coming."` | Clarification question; nothing changes | PASS |
| 7 | Confirm a stale proposal | Rejected with `StaleProposalError` / `409 STALE_PROPOSAL` & recalculate offer | PASS |

Additional verified tests: half-open `[start, end)` non-overlap, `Asia/Kolkata` ISO date conversion, conditional qualification enforcement (when data is explicitly added), and clash/room-type validator detection.

---

## Deployment Notes
- **Frontend (Vercel)**: `frontend/vercel.json` includes Vite SPA rewrites (`/(.*) -> /index.html`). Set `VITE_API_BASE_URL` to the deployed backend API URL.
- **Backend (Render)**: `backend/render.yaml` configures `buildCommand`, `startCommand`, `healthCheckPath: /api/health`, and `GEMINI_MODEL=gemini-3.8-flash`. Set `FRONTEND_ORIGIN`, `GEMINI_API_KEY`, Supabase keys, and `DEMO_JWT_SECRET` in Render.
- **Cold start UX**: The dashboard displays a `"Waking up server…"` banner automatically if any API call takes longer than 3.5 seconds.
