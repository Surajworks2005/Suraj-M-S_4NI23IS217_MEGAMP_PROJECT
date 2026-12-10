# MEGAMP — Battery Warranty Claims Dashboard

A self-contained, zero-dependency **Battery Warranty Operations Dashboard** built with **HTML5, CSS3, and vanilla JavaScript**, paired with a **one-page Backend Architecture Proposal** (`proposal.pdf`) and submission notes (`notes.txt`).

> **Note:** All 15 warranty claims and 4 demo staff accounts are fictional demonstration data. No backend server is implemented in the frontend demo; `proposal.pdf` outlines the proposed production backend.

---

## Repository Contents

| File | Description |
| --- | --- |
| `index.html` | Self-contained warranty claims dashboard (embedded CSS, JS, SVG icons, and 15 sample claims). Opens directly in any modern browser. |
| `proposal.pdf` | One-page backend architecture proposal (FastAPI, PostgreSQL, Azure hosting, relational schema, RBAC matrix, REST API, and security controls). |
| `notes.txt` | Setup guide, demo login credentials, design decisions, current limitations, future improvements, AI tool disclosures, and test coverage. |

---

## Running the Application

### Option 1: Direct Browser Open (No Server Required)
Download or clone the repository and open `index.html` directly in any modern browser (`file://`). No installation, `npm`, build step, or internet connection is required.

### Option 2: Static Hosting (GitHub Pages / Netlify)
- **GitHub Pages:** Enable **Settings → Pages → Deploy from a branch (`main` / `/ (root)`)**.
- **Netlify:** Connect this repository with **Build command** left empty and **Publish directory** set to `.` (root).

---

## Implemented Functionalities

### 1. Summary Dashboard & Operational Analytics
- **5 Interactive Summary Cards:** `Total Claims`, `New`, `Inspection`, `Approved`, and `Rejected` calculated dynamically from application state, acting as keyboard-accessible status filter shortcuts synchronized with the status dropdown.
- **Resolution Rate Metric:** Live calculation of `((Approved + Rejected) / Total) * 100` (initially `40% resolved — 6 of 15 claims`).
- **Segmented Status Distribution Bar:** CSS segmented bar derived from actual claim counts with interactive legend filter chips.

### 2. Claims Register, Search, Filtering & Sorting
- **15 Fictional Claims (`WC-1001`–`WC-1015`):** Immutable seed dataset (`INITIAL_CLAIMS`) covering Indian cities, battery models, unique serials, `YYYY-MM-DD` dates, and initial counts (`5 New`, `4 Inspection`, `4 Approved`, `2 Rejected`).
- **Real-Time Search:** Case-insensitive, whitespace-trimmed partial matching across **Claim Number** and **Battery Serial Number**.
- **Combined Status Filter & Sorting:** Filter by status (`All Statuses`, `New`, `Inspection`, `Approved`, `Rejected`) and sort (`Newest first` default, `Oldest first`, `Claim number ascending`, `Claim number descending`) with deterministic secondary sorting.
- **Clear Filters & Empty State:** `Clear Filters` disables automatically when no filters are active; helpful empty state appears when zero claims match.

### 3. Strict Warranty Lifecycle Enforcement
- Enforces **`New → Inspection → Approved | Rejected`** inside JavaScript business logic (`ALLOWED_TRANSITIONS`, `canTransition()`, `updateClaimStatus()`).
- Blocks invalid transitions (`New → Approved`, `New → Rejected`), reverse transitions, duplicate transitions, and edits to terminal (`Approved` / `Rejected`) claims.
- Native `<dialog>` confirmation flows prevent accidental changes and support `Escape`-key cancellation and focus restoration.

### 4. Staff Sign-In & Role-Based Access Control
- Opens in read-only **`Viewer`** mode so evaluators can browse all 15 claims immediately.
- Clicking **Staff Sign In** (or clicking a locked workflow button such as `Start Inspection` or `Review Claim`) opens the Sign-In modal with contextual instructions and a collapsible **Show Demo Credentials** quick-fill panel.
- **Validation & Security UX:** Work-email format validation, minimum 8-character password check with `Show`/`Hide` toggle, salted **SHA-256** verification, **3-attempt failed-login lockout** (30-second cooldown), `sessionStorage` session expiry (30 minutes), and **Sign Out**.
- **Pending-Action Continuation:** Signing in with a permitted role after clicking a locked row button automatically continues to the requested claim dialog.

#### Demo Login Credentials & Permissions

| Role | Email | Password | Permitted Actions |
| --- | --- | --- | --- |
| **Inspection Staff** | `inspector@megamp.in` | `Inspect@2026` | Move `New` claims to `Inspection`; view details |
| **Warranty Manager** | `manager@megamp.in` | `Manage@2026` | Approve or reject `Inspection` claims with remarks; view details |
| **Viewer** | `viewer@megamp.in` | `View@2026` | Read-only: view, search, sort, and export claims |
| **Administrator** | `admin@megamp.in` | `Admin@2026` | Audit view only; cannot bypass or execute claim lifecycle transitions |

### 5. Decision Remarks, Claim Details & Activity History
- **Inspection Review Remarks:** Optional remarks for `Approve Claim`; **required** non-whitespace remarks for `Reject Claim` (240-character limit with inline validation), followed by an explicit final confirmation step.
- **Claim Details Dialog:** Accessible via any **Claim Number** button or **View Details**, displaying **Claim Age**, a 3-stage **Warranty Lifecycle** indicator (never marking `Approved` complete for `Rejected` claims), a truthful baseline note for original sample records, and chronological **Recorded Activity History** (`YYYY-MM-DD HH:MM`, acting role, and plain-text remarks rendered safely via `textContent`).

### 6. Offline Persistence, Reset & CSV Export
- **LocalStorage Persistence (`megamp_warranty_state_v1`):** Persists claim statuses and activity history with strict schema/transition validation and graceful fallback to in-memory session state if storage is unavailable, full, or corrupted.
- **Reset Demo Data:** Confirmation dialog restoring the initial 15 claims, clearing activity history, resetting filters/sort, and removing only `megamp_warranty_state_v1`.
- **CSV Export:** Exports currently visible filtered and sorted claims via native `Blob` (`megamp-warranty-claims-YYYY-MM-DD.csv`) with RFC-4180 quoting, spreadsheet formula-injection neutralization (`'`), object URL cleanup, and disabled state when zero rows match.

---

## Proposed Backend Architecture (`proposal.pdf`)

The one-page proposal outlines the production backend design (**proposed, not implemented**):
- **Stack & Hosting:** **FastAPI** on **Azure App Service** + **PostgreSQL** on **Azure Database for PostgreSQL**.
- **Core Tables:** `Claims`, `Users`, and `Claim_Status_History` (`1:N` audit links, status `CHECK` constraints, indexes on `claim_no`, `serial`, and `status`, with non-unique `serial` support for lifetime repeat claims).
- **API & Security:** Token-based auth (`POST /auth/login`), parameterized SQL queries, `Argon2id`/`bcrypt` hashing, server-enforced RBAC & lifecycle rules, atomic transactions, and concurrency protection (`SELECT ... FOR UPDATE` or conditional status updates).

---

## Current Limitations

- Uses fictional demonstration data with no live backend API or multi-user sync.
- Client-side sign-in and hashing are for demonstration UX only; real enforcement requires the proposed backend server.
- LocalStorage persistence and history depend on browser storage support and are not a tamper-proof audit log.
