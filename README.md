# AccreditaPass: Press Accreditation & Access Change Tracker

[![License: All Rights Reserved](https://img.shields.io/badge/License-All%20Rights%20Reserved-333333.svg)](LICENSE)
[![Release: v1.0.1](https://img.shields.io/badge/Release-v1.0.1-0E8A16.svg)](CHANGELOG.md)
[![Tests: 545 passing](https://img.shields.io/badge/Tests-545%20passing-1D76DB.svg)](.github/workflows/ci.yml)

**Live Demo:** [jdsaire.github.io/accreditapass](https://jdsaire.github.io/accreditapass/) · **Architecture Brief:** [jdsaire.com/work/accreditapass](https://jdsaire.com/work/accreditapass/) · **Portfolio Hub:** [jdsaire.com](https://jdsaire.com/)

---

## 1. Overview & Domain Problem

Press accreditation changes during major multi-venue tournaments often surface only when a credential fails at a venue gate. **AccreditaPass** is a Blazor WebAssembly (WASM) frontend and optional ASP.NET Core Web Application Programming Interface (API) that turns press-accreditation status into an append-only change log: every entitlement change carries a stated reason, a next action, and explicit conditions when an outcome depends on an unplayed fixture.

* **Who it serves:** Accredited tournament journalists, freelance reporters, and rights-holding broadcasters checking venue and match-level media access across English (EN), Spanish (ES), and Portuguese (PT), alongside engineering reviewers inspecting a testable .NET 10 full-stack reference build.
* **How it works:** The Blazor WASM client requests records through the `IAccessDataProvider` contract, defaulting to a zero-network in-memory provider (`MockAccessDataProvider`) over a 104-fixture tournament schedule Comma-Separated Values (CSV) dataset, while optionally switching via configuration to the ASP.NET Core API and SignalR hub in [`src/backend/`](src/backend/README.md).
* **Biggest technical challenge:** Enforcing fixture-withholding integrity and instant multilingual re-rendering without backend coupling. `MockAccessDataProvider` gates match team names against a simulated `AsOfUtc` clock so unplayed knockout fixtures never leak future pairings, while `LocaleService` loads three 308-key JavaScript Object Notation (JSON) dictionaries and custom calendar tables at startup so EN, ES, and PT switches re-render in place without losing tab session state.

| Desktop (`1440px`) | Mobile (`390px`) |
| :---: | :---: |
| ![AccreditaPass desktop landing view showing sidebar navigation, simulated portfolio disclosure, primary match-list action, and JD·SAIRE AI LAB colophon](docs/media/preview-desktop.webp) | ![AccreditaPass mobile landing view at 390px width with collapsed navigation header, simulated disclosure, primary action, and responsive lab colophon](docs/media/preview-mobile.webp) |

### Screen & Route Inventory (`8` Routed Pages)

| Screen | Route | Auth Gate | Purpose |
|---|---|---|---|
| **Landing** | `/` | Public | States what the application covers, discloses simulated data, and leads to `/matches` |
| **My Requests** | `/record` | Simulated Sign-In | Renders holder credential summary, staleness indicator, and expandable append-only change log |
| **Matches** | `/matches` | Public | Searchable, filterable 104-fixture tournament schedule with locale-aware round search |
| **Match Details** | `/events/{id}` | Public (status gated) | Displays fixture metadata and, when signed in, simulated gate check and withdrawal controls |
| **Request Access** | `/request/{id}` | Simulated Sign-In | Field-checked request form that appends a new change entry directly to `/record` |
| **Help** | `/help` | Public | Static offline-ready reference with 8 independent `<details>` sections and escalation boundaries |
| **Settings** | `/settings` | Public | Independent EN/ES/PT language selector, System/Light/Dark appearance control, and session status |
| **Not Found** | `*` | Public | Graceful fallback view for unmatched routes |

---

## 2. System Architecture (5 Functional Layers)

```mermaid
flowchart TB
  subgraph L1["1. UI & Presentation Layer (src/frontend/)"]
    Pages["8 Razor Pages (Landing, MyAccess, EventList, EventDetails, Registration, Help, Settings, NotFound)"]
    Components["12 Reusable Components (AccessCard, ChangeRow, StaleIndicator, AppearanceControl, LanguageSelect)"]
    Chrome["MainLayout + NavMenu + SessionBar + WCAG AA CSS Tokens + lab-colophon"]
  end

  subgraph L2["2. Domain Logic & State Services (src/frontend/Services/ & Models/)"]
    Contract["IAccessDataProvider Interface"]
    Mock["MockAccessDataProvider (AsOfUtc team withholding + 2 seeded holders)"]
    Query["FixtureImporter + FixtureQuery + FixtureLabels"]
    Locale["LocaleService (308 EN/ES/PT keys + custom date/month tables) + SimulatedSessionProvider"]
  end

  subgraph L3["3. Interop & Real-Time Layer (src/interop/ & SignalR)"]
    TS["TypeScript Strict Interop (theme.ts, locale.ts -> wwwroot/js/*.js)"]
    Hub["SignalR ChangeNotificationClient <-> ChangeNotificationHub (/hubs/changes)"]
  end

  subgraph L4["4. Storage, Seed Data & Optional Web API (src/backend/ & wwwroot/data/)"]
    CSV["2026_World_Cup_Schedule.csv (104 fixtures)"]
    API["ASP.NET Core Web API (8 endpoints, 3 middleware stages, InputValidator)"]
    Seed["In-Memory AccreditationStore + seed.json (2 demo holders, 8 seeded changes)"]
  end

  subgraph L5["5. CI, Quality & Static Delivery (.github/workflows/ & tests/)"]
    Tests["545 Automated Tests (512 Frontend xUnit/bUnit + 33 Backend xUnit/Mvc.Testing)"]
    CI["ci.yml (PR gate: test suites + Release publish)"]
    Pages["deploy-pages.yml (GitHub Pages WASM publish + SPA 404 fallback)"]
  end

  Pages --> Components --> Chrome
  Pages --> Contract
  Contract --> Mock
  Contract --> Hub
  Mock --> CSV
  L1 --> Locale
  Locale --> TS
  Hub --> API --> Seed
  Tests --> L1
  Tests --> L2
  Tests --> API
  CI --> Tests
  Pages --> L1
```

---

## 3. Architectural Decisions & Trade-Offs

| Decision | Alternative Considered | Rationale | Trade-Off |
|---|---|---|---|
| **Client-side `MockAccessDataProvider` as shipped default (`Api.BaseUrl` empty)** | Requiring a live hosted backend for the static demo | Keeps the GitHub Pages Single-Page Application (SPA) self-contained at zero hosting cost with zero cold-start latency | Real-time SignalR push and HTTP CRUD exercises require launching `src/backend` locally and opting in via `appsettings.Development.json` |
| **Committed TypeScript output (`src/interop/` -> `wwwroot/js/*.js`)** | Installing Node.js and compiling TypeScript during `.NET` publish and Pages CI | Eliminates Node build dependencies from `dotnet run` and `deploy-pages.yml` while keeping strict TypeScript checks | Requires running `npm run build` locally when `.ts` files change; mitigated by `InteropTests.cs` drift assertions |
| **Custom dictionary `LocaleService` instead of .NET `CultureInfo` satellite assemblies** | Standard `.resx` localization and browser `navigator.language` detection | Blazor WASM only downloads culture data for the startup locale; custom JSON dictionaries switch EN/ES/PT immediately without reloading or dropping session state | Every UI string and month/date pattern must stay synchronized across all three JSON files, enforced by `LocaleServiceTests.cs` |
| **Stage-1 mark hygiene in `v1.0.0`; internal `FifaPressApp` symbol rename deferred to Issue [#16](https://github.com/jdsaire/accreditapass/issues/16) (`v1.0.2`)** | Big-bang rename across 4 `.csproj` files, C#/Razor namespaces, and CSS isolation bundles during baseline release | Isolates user-visible copy, metadata, governance, and CI setup from invasive namespace churn and keeps all 545 existing tests green on first pass | Internal `.csproj` filenames (`FifaPressApp.csproj`) and `FifaPressApp.styles.css` remain until `v1.0.2` |

---

## 4. Disk-Verified Scope & Repository Structure

All counts below are verified directly against disk and test execution:

* **Automated tests:** `545` passing (`512` frontend xUnit + bUnit tests in [`tests/frontend/`](tests/frontend/README.md); `33` backend xUnit + `WebApplicationFactory` integration tests in [`tests/backend/`](tests/backend/README.md)).
* **Frontend source (`src/frontend/`):** `53` C#/Razor files (`8` routed pages, `12` reusable components, `3` layout views, `8` domain models, `13` service files).
* **Backend API (`src/backend/`):** `14` C# files (`8` HTTP routes, `3` ordered middleware layers: error handling, simulated token auth, request logging, plus SignalR hub and `seed.json`).
* **TypeScript interop (`src/interop/`):** `2` strict TypeScript modules (`theme.ts`, `locale.ts`) compiled to `wwwroot/js/`.
* **Data & localization:** `104` tournament fixtures in `2026_World_Cup_Schedule.csv`; `308` UI keys per locale across `en.json`, `es.json`, and `pt.json`; `2` seeded demo credential holders (`demo_staff1` and `demo_staff2`).

```text
accreditapass/
├── .github/                  # Issue/PR templates, INDEX.md, ci.yml, and deploy-pages.yml
├── docs/                     # Setup guides, flowchart, media previews, and backend/ docs
│   ├── backend/              # 8 plain-language backend architecture and operations docs
│   └── media/                # Desktop (1440px) and mobile (390px) WebP previews (<250 KB)
├── src/
│   ├── frontend/             # Blazor WebAssembly client (FifaPressApp.csproj, v1.0.0)
│   ├── backend/              # ASP.NET Core Web API + SignalR hub (FifaPressApp.Api.csproj)
│   └── interop/              # Strict TypeScript toolchain compiling theme.js and locale.js
├── tests/
│   ├── frontend/             # 512 xUnit + bUnit tests (FifaPressApp.Tests.csproj)
│   └── backend/              # 33 xUnit + Mvc.Testing integration tests (FifaPressApp.Api.Tests.csproj)
├── ux-ui/                    # 6 numbered UX research, ideation, spec, evaluation, and iteration dossiers
├── CHANGELOG.md              # SemVer release ledger (Pre-v1.0.0 through v1.0.1)
├── LICENSE                   # All Rights Reserved (evaluation-only notice; Copyright 2026 Juan Diego Saire)
└── README.md                 # Project architecture and verification overview
```

---

## 5. Environment Disclosure & Known Limits

> **SIMULATED DATA & SIMULATED AUTHENTICATION NOTICE:** AccreditaPass is an independent portfolio demonstration. It is not affiliated with, endorsed by, or connected to any tournament governing body. Only the match schedule CSV reflects published tournament dates and venues. All accreditation holders, credential IDs, change logs, sign-in passwords (`Demo#2026Staff1`, `Demo#2026Staff2`), and API bearer tokens (`demo-token-2026`) are simulated in-memory fixtures. Neither the client session nor the API token middleware provides real authentication or persistent storage.

* **In-memory backend storage:** Restarting `src/backend` resets all API state to `src/backend/Data/seed.json`.
* **Simulated schedule clock:** `MockAccessDataProvider` pins a simulated `AsOfUtc` date to demonstrate pre-kickoff team withholding deterministically.
* **Legacy internal project filenames:** `src/frontend/FifaPressApp.csproj`, `src/backend/FifaPressApp.Api.csproj`, and `FifaPressApp.styles.css` are preserved in `v1.0.0` for release stability and tracked for alignment in Issue [#16](https://github.com/jdsaire/accreditapass/issues/16) (`v1.0.2`).

---

## 6. Quick Start & Automated Verification

Requires the [.NET 10 SDK](https://dotnet.microsoft.com/download) (`10.0.x`). No database or Node.js runtime is required to build, run, or test the application.

```bash
# 1. Clone the repository
git clone https://github.com/jdsaire/accreditapass.git && cd accreditapass

# 2. Run all 545 automated tests (512 frontend + 33 backend)
dotnet test tests/frontend && dotnet test tests/backend

# 3. Verify the Release WebAssembly publish output
dotnet publish src/frontend -c Release -o publish --nologo

# 4. Run the standalone Blazor WebAssembly client (in-memory mock default)
dotnet run --project src/frontend

# 5. (Optional) Run the ASP.NET Core Web API alongside the frontend
dotnet run --project src/backend
```

Every pull request to `main` is gated by [`.github/workflows/ci.yml`](.github/workflows/ci.yml) (`ci` job), which executes both `dotnet test` suites and the `Release` publish build. See [`docs/how-to-run.md`](docs/how-to-run.md) and [`docs/backend/05_RUNNING-AND-DEPLOYING.md`](docs/backend/05_RUNNING-AND-DEPLOYING.md) for optional API wiring and SignalR curl walkthroughs.

---

## 7. Roadmap & UX Documentation

* **Issue [#16](https://github.com/jdsaire/accreditapass/issues/16) (`v1.0.2`, `[icebox, technical debt]`):** Align internal `.csproj` filenames, C#/Razor namespaces, and Blazor CSS-isolation bundle name with `AccreditaPass` while preserving 545/545 test parity.
* **Issue [#17](https://github.com/jdsaire/accreditapass/issues/17) (`v1.1.0`, `[icebox, enhancement]`):** Add client-side offline filter export (JSON/CSV) for accreditation change logs on `/record`.
* **Supporting dossiers:** [`docs/README.md`](docs/README.md), [`docs/backend/README.md`](docs/backend/README.md), and [`ux-ui/README.md`](ux-ui/README.md).

---

## 8. License & Authorship

* **License:** [All Rights Reserved](LICENSE) (`© 2026 Juan Diego Saire`). Source code, documentation, UX/UI dossiers, and design assets may be cloned and executed locally solely for portfolio review and technical evaluation; third-party bundled libraries (including Bootstrap under MIT) remain under their respective licenses.
* **Author:** **Juan Diego Saire, AI Product & Experience Engineer**, building in **JD·SAIRE AI LAB** (an independent product lab).
* **Related links:** [Architecture Brief 01 (jdsaire.com)](https://jdsaire.com/work/accreditapass/) · [Portfolio Hub (jdsaire.com)](https://jdsaire.com/)

---

## 9. Program Scope Notice

This repository originated from the **Microsoft Front-End Developer** Professional Certificate (Course 4, Blazor WebAssembly capstone) structure covering reusable components, two-way binding, routing, form checks, and independent session/attendance services. It has since evolved into an independent dual-project architecture featuring a full-stack `.NET 10` Web API, SignalR notifications, multilingual EN/ES/PT dictionaries, WCAG 2.2 AA theme tokens, and 545 automated tests.
