# AERVIS — AICTE Enrollment Verification & Risk Intelligence System

> **Smart India Hackathon 2026 Prototype — Team Phoeniix (`SIH26263`, Idea ID `225440`)**
> Interactive React 19 + TypeScript + Vite 8 dashboard prototype for APAAR ID-based student admission validation, intake-overrun detection, cross-institution duplicate flagging, explainable risk scoring, and audit-case management.
>
> **Demo Video:** https://youtu.be/8_OMO8CFnLA | **Pitch Deck:** `SIH2026-Team-Phoeniix-198833.pdf`

---

## 1. Project Overview

- **Problem Statement (`SIH26263`):** *Development of an APAAR ID-Based Student Data Management and Verification Platform for AICTE-Approved Institutions*
- **Solution:** **AERVIS** provides a centralized regulatory review interface where reviewers inspect institutions, synthetic student enrolment records (including Approved Intake, Supernumerary, NRI, OCI, FN categories), validation exceptions, deterministic risk profiles, submissions, audit cases, and reports.

> **Prototype Notice:** This repository implements a **client-side React prototype** backed by synthetic seed data (`src/data/seedData.ts`) and deterministic scoring logic (`src/utils/engine.ts`). There is **no live backend server, database, blockchain node, or authorized APAAR/AICTE API connection** in this repo (`express`, `dotenv`, and `@google/genai` are listed in `package.json`, though no Express server or Gemini call exists yet).

---

## 2. Implemented Features

Verified directly against `src/App.tsx`, `src/utils/engine.ts`, `src/components/views/`, and `src/components/ui/`:

- **8 Interactive Views (Hash Router via `useHashRouter.ts`):**
  1. **Overview (`OverviewView.tsx`):** KPI summary strip, institution triage entry points, and cross-view navigation.
  2. **Institutions Directory (`InstitutionsView.tsx`):** Searchable directory with slide-over `InstitutionDetailDrawer.tsx`.
  3. **Enrolment Records (`EnrolmentRecordsView.tsx`):** Filterable synthetic APAAR student records with `RecordDetailDrawer.tsx`.
  4. **Submissions (`SubmissionsView.tsx`):** Admission batch submission tracking view.
  5. **Validation Exceptions (`ExceptionsView.tsx`):** Blocking errors, warnings, and review-required flags.
  6. **Risk Intelligence (`RiskIntelligenceView.tsx`):** Explainable weighted institution risk breakdown computed by `calculateInstitutionRisk()`.
  7. **Audit Cases (`AuditCasesView.tsx`):** Review case management workflow.
  8. **Reports (`ReportsView.tsx`):** Regulatory reporting & summary view.
- **Deterministic Risk Scoring Engine (`src/utils/engine.ts`):**
  - Default weights: **Intake Overrun (30%)**, **Cross-Institution Duplicates (25%)**, **Exception Density (20%)**, **Late Submission (15%)**, **Corroboration Gap (10%)**.
  - Generates explainable indicator cards (`formula`, `threshold`, `rawValue`, `scoreContribution`, `severity`) and supports reviewer overrides without labeling institutions as fraudulent.
- **Power-User UX:**
  - Collapsible sidebar (`240px` ↔ `64px`), global **`Cmd+K` / `Ctrl+K` Command Palette** (`CommandPalette.tsx`), toast notifications, skeleton/empty states, confirmation dialogs, and dismissible prototype disclaimer banner (`DisclaimerBanner.tsx`, persisted in `localStorage`) + `AboutModal.tsx`.

---

## 3. Architecture & Data Flow

```mermaid
flowchart TD
    Browser["Reviewer Browser\n(React 19 + TypeScript + Vite 8 + Tailwind v4)"] --> App["src/App.tsx + AppContext\n(Hash Router + Cmd+K Palette)"]
    Seed["src/data/seedData.ts\n(Synthetic Institutions, Records, Exceptions)"] --> App
    App --> Engine["src/utils/engine.ts\n(Deterministic Risk Weights & Formulas)"]
    Engine --> Views["8 Views\n(Overview, Institutions, Enrolment Records,\nSubmissions, Exceptions, Risk Intelligence,\nAudit Cases, Reports)"]
    Views --> Drawers["Detail Drawers & Modals\n(Institution / Record / About / Command)"]
    App <--> LS[("localStorage\n(Disclaimer preference)")]
```

### Technology Stack

Verified from `package.json`:

| Layer | Technologies |
|---|---|
| **Frontend** | React `19.0.1`, TypeScript `7.0.2`, Vite `8.3.0` (`@vitejs/plugin-react`), Tailwind CSS `4.3.3` (`@tailwindcss/vite`), `lucide-react`, `motion` |
| **State & Routing** | React Context (`AppContext.tsx`), custom hash router (`useHashRouter.ts`) |
| **Installed (Not Yet Wired)** | `express` `^4.21.2`, `dotenv` `^17.2.3`, `@google/genai` `^2.4.0` |
| **Database / External APIs** | None implemented (synthetic seed dataset only) |

---

## 4. Project Structure

```text
SIH2026-Phoeniix-SIH26263/
├── .env.example                     # Placeholder env variables template
├── .gitignore                       # Git ignore rules
├── README.md                        # Project documentation
├── SIH2026-Team-Phoeniix-198833.pdf # SIH 2026 presentation deck
├── index.html                       # HTML entry point
├── metadata.json                    # App metadata
├── package.json                     # Scripts & dependencies
├── tsconfig.json                    # TypeScript configuration
├── vite.config.ts                   # Vite 8 config (`@` alias, DISABLE_HMR)
└── src/
    ├── App.tsx                      # Shell, sidebar, navbar, Cmd+K, 8 views
    ├── main.tsx                     # React entry point
    ├── index.css                    # Tailwind CSS v4 entry
    ├── context/AppContext.tsx       # Shared client state
    ├── data/seedData.ts             # Synthetic demo dataset
    ├── types/index.ts               # Domain interfaces
    ├── utils/
    │   ├── engine.ts                # Explainable weighted risk engine
    │   └── useHashRouter.ts         # Client hash routing hook
    └── components/
        ├── layout/                  # Navbar, Sidebar, DisclaimerBanner
        ├── ui/                      # CommandPalette, DataTable, Drawer, KpiCard, Chips, etc.
        └── views/                   # 8 dashboard views + 2 detail drawers
```

---

## 5. Prerequisites & Installation

- **Node.js:** v18+ (v20/v22 LTS recommended)
- **npm:** v9+

```bash
# 1. Clone the repository
git clone https://github.com/Tejaswini-2006/SIH2026-Phoeniix-SIH26263.git
cd SIH2026-Phoeniix-SIH26263

# 2. Install dependencies
npm install

# 3. (Optional) Copy environment template
cp .env.example .env
```

---

## 6. Available Commands & Running Locally

Verified from `package.json`:

| Command | Script | Description |
|---|---|---|
| `npm run dev` | `vite --port=3000 --host=0.0.0.0` | Starts local dev server on `http://localhost:3000` |
| `npm run build` | `vite build` | Builds production static bundle into `dist/` |
| `npm run preview` | `vite preview` | Previews production bundle locally |
| `npm run lint` | `tsc --noEmit` | Runs TypeScript type-checking |

---

## 7. Environment Variables

Defined in `.env.example` (templates only — not currently read by client code):

| Variable | Purpose |
|---|---|
| `GEMINI_API_KEY` | Placeholder for optional server-side AI features (never expose via `VITE_*`) |
| `APP_URL` | Placeholder hosted URL |
| `DISABLE_HMR` | Optional dev flag in `vite.config.ts` (`"true"` disables HMR/watching) |

---

## 8. Security & Privacy Analysis

- **No Real Student PII:** Uses exclusively synthetic data (`seedData.ts`) and explicitly surfaces a dismissible disclaimer banner.
- **No Hardcoded Secrets:** Verified no API keys, tokens, or credentials exist in source files.
- **Production Requirements (Before Any Real Deployment):** Real APAAR/AICTE student data is sensitive PII — production requires OAuth2/OIDC SSO with strict RBAC (institution vs. regulator vs. verifier), TLS, encryption at rest, immutable audit logging, explicit student consent flows, rate limiting, and server-side validation APIs.

---

## 9. Feasibility & Scalability

- **Feasibility:** High as an interactive UX/risk-scoring prototype demonstrating regulatory workflows cleanly with zero backend dependency.
- **Scalability:** Static Vite build deploys cleanly on any CDN. Real national-scale AICTE deployment would require partitioned PostgreSQL storage, asynchronous CSV/XLSX ingestion queues, indexed APAAR deduplication services (Bloom filter / hash index), and horizontally scaled API gateways.

---

## 10. Future Scope

- Build the backend API (Node/Express or FastAPI) + PostgreSQL schema with real CSV/XLSX ingestion, APAAR format validation, and RBAC auth.
- Add immutable audit logs and consent-gated verifier endpoints.
- Add unit tests (Vitest) covering `calculateInstitutionRisk()` formulas, edge cases, and overrides.
- Remove unused dependencies or wire optional server-side `@google/genai` explanations behind a hardened API proxy.

---

## 11. Contributing

1. Fork the repository and create a branch (`git checkout -b feature/your-feature`).
2. Keep synthetic data clearly labeled; never commit real student IDs or PII.
3. Run `npm run lint` (`tsc --noEmit`) and `npm run build` before submitting a PR.

---

## 12. Team & License

- **Event:** Smart India Hackathon 2026 — **Team Phoeniix** (`SIH26263`, Idea ID `225440`)
- **Repository:** https://github.com/Tejaswini-2006/SIH2026-Phoeniix-SIH26263
- **License:** No `LICENSE` file is currently present in the repository.
