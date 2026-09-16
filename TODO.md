For Devpost hackathons, judges usually reward:
- **Clear fit to the category** (Category 2: automated scouting report generator using GRID data)
- **Real usefulness** (would a coach actually use this tomorrow?)
- **Data credibility + explainability** (can you trust the insights? can you verify them?)
- **Polish** (UX, speed, reliability, deployment, documentation)
- **Differentiation** (what’s novel vs “stats dashboard”?)

You already have strong foundations (typed monorepo, caching/backoff, rule-based “How to Win”, PDF export, mock fallback). Below is a comprehensive improvement list focused on maximizing judge appeal.

### 1) Category-2-specific feature upgrades (highest impact)
Category 2 explicitly calls for “common strategies, player tendencies, default site setups (VAL), recently played comps (LoL & VAL).” Make the report *obviously* hit those keywords.

#### A. “Comps & Draft” section (LoL + VAL)
**Status:** ✅ Implemented (2026-02-03)
- Added `CompositionStats` and extended `ScoutingReport` with optional `draftStats` + `compositions`.
- Implemented `normalizeCompositionStats()` + `normalizeDraftStats()` from GRID `draftActions`.
- Wired into report generation + rendered in UI + PDF.
- Added backend tests (`backend/test/normalizerDraft.test.js`) and verified `npm run build` + `npm run test`.
- **Recently played compositions** over last `N` matches/series:
  - LoL: top team comps + role picks, plus “comfort picks” per player.
  - VAL: agent comps per map; show “default comp” + variations.
- **Ban/pick tendencies** (if available in the GRID payload you’re already fetching; `draftActions` exists in your `GridSeriesState` model).
- **Counter suggestions**: “When they play comp X, they tend to… so draft Y / ban Z.”

#### B. “Default map plan” / “site tendencies” (VAL)
**Status:** ✅ Implemented (2026-02-03)
- “Default Map Plan (VAL)” now includes:
  - per-map win rate (from `games` outcomes)
  - per-map **default comp + variations** (best-effort)
  - **map veto/selection counts** (map picks/bans) when draft actions include MAP entries
- Improved comp attribution accuracy: if draft actions include MAP boundaries, agent picks are segmented per map; otherwise we fall back to series-level agent picks.
- `siteTendenciesAvailable` remains `false` unless round/site data is actually present in the feed (current query does not reliably include it), and UI/PDF keeps the explicit note about this limitation.
- If round-by-round/site data is available from GRID for VAL (even partial):
  - **Attack site preference** by map (A/B, split by half, split by win/loss).
  - **First-contact tendencies** (fast hits vs slow defaults).
  - **Retake vs hold preference** (proxy via timing + round outcomes if granular events exist).
- If it’s *not* available: be explicit in the UI (“based on map outcomes + scoring tempo; round-level site data not provided in this feed”), and focus on what you can support strongly (comps, map pool, tempo/aggression).

#### C. Player tendencies (make it feel like “real scouting”)
**Status:** ✅ Implemented (2026-02-03)
- Added initial “Player Tendencies” output:
  - per-player match count + win rate
  - per-player **performance split by map** (win rate proxy based on games where the player appears)
  - **roster stability** estimate with confidence (High/Medium/Low) and “matches considered”
- Best-effort per-player picks:
  - when `draftActions.drafter.id` maps to a player id (not always true), show “Top picks” per player.
- Added a conservative **clutch/high-impact** indicator:
  - computed from “close matches” where the player appears (based on score margin), showing close-match sample size and win rate.
- Per-player “tendency cards”:
  - **Most-picked champions/agents**
  - **Performance split by map**
  - **Clutch/high-impact indicator** (if stats exist; if not, use conservative proxies)
- **Roster stability**: highlight changes and confidence (“roster confidence: high/medium/low”). You already detect recent roster—add “how many matches contributed to roster detection.”

#### D. Matchup-aware recommendations
**Status:** ✅ Implemented (2026-02-03)
Right now the “How to Win” reads like opponent-only. Add a path for:
- **If user enters “Us” + “Opponent”** → generate *matchup* advice (“your best maps vs their worst”, “avoid their best tempo”).
- If only opponent is entered, at least provide “safe” neutral advice.

Implemented now:
- Added a dedicated “matchup mode” path (`POST /api/scout` + PDF endpoint) when `ourTeamName` is provided.
- Implemented `generateHowToWinMatchup()`:
  - map win-rate deltas (with sample-size confidence)
  - aggression/tempo mismatch heuristics
  - safe fallback guidance when there are **no shared maps** in the recent sample
- UI + PDF now clearly label matchup reports and clarify opponent-scoped snapshot stats.

### 2) Make insights more trustworthy (judges love “evidence”) 
Your report is already evidence-backed in concept—make it *visible and auditable*.

**Status:** ✅ Implemented (2026-02-03)
- Added `report.evidence` to every `ScoutingReport`:
  - time window (`startTime` → `endTime`)
  - sample size (`matchesAnalyzed`, `mapsPlayed`)
  - a copyable list of series IDs used
  - win-rate confidence (`High`/`Medium`/`Low`) + a simple win-rate trend signal (last 5 vs previous 5)
- Updated insight/evidence text to always include sample context + time window where relevant.
- Added a dedicated “Evidence & Sources” section to both the web UI and PDF output.
- Added a lightweight metric definition tooltip/definition for “Aggression Profile”.
- Note: “strength-of-opposition” adjustment is not implemented yet (the current normalized feed does not include enough opponent-quality context to do this reliably).

- **Every insight should cite**:
  - sample size (`matchesAnalyzed`, `mapsPlayed`)
  - time window (last 30/60/90 days)
  - a linkable list of series IDs used
- **Confidence / stability indicators**:
  - “High confidence” when `n >= threshold` and low variance
  - show “insufficient data” instead of forcing conclusions
- **Recency weighting**:
  - weight last `k` series more; show “trend arrow” (improving/declining)
- **Strength-of-opposition** (if you can infer opponent quality):
  - adjust “win rate” if they only played weak teams recently
- **Explain metric definitions** inline (tooltips):
  - what “Aggression Profile” means, how it’s computed

### 3) Upgrade the “How to Win” engine from rules → ranked, testable system
Keep rules, but make it feel like an “engine”:

**Status:** ✅ Implemented (2026-02-03)
- Added a transparent, testable scoring engine (`impact = weaknessSeverity × exploitability × confidence`) via `report.howToWinEngine`.
- Backend now returns:
  - top 3–5 selected tips (`report.howToWin`)
  - full ranked candidate list with score breakdown + “why not picked” reasons (`report.howToWinEngine.candidates`)
- Added guardrail handling for low-sample map recommendations: any map with `<3` games is explicitly marked as **Low confidence**.
- Rendered the engine transparency in both web UI (expandable details) and PDF (candidate score table).
- Added backend unit tests: `backend/test/howToWinEngine.test.js`.

- **Score each candidate recommendation** with a transparent formula:
  - `impact = weaknessSeverity × exploitability × confidence`
- **Show the top 3–5** plus “why it didn’t pick others.”
- **Backtesting panel (killer judge feature)**:
  - Run your own recommendations on historical matches (“if we had forced map X, historically their win rate is…”) or at least show “recommendations correlate with lower opponent win%.”
- **Guardrails**:
  - avoid recommending a map with `matchesPlayed < 3` unless explicitly marked “low confidence.”

### 4) UX / product polish that immediately improves judge perception
These are “wow” multipliers even if the underlying logic is unchanged.

**Status:** ✅ Implemented (2026-02-03)
- Added **Guided demo mode** in the UI:
  - preset example-team dropdown (per game) — now **hardcoded** to teams we verified have real match data
    - `VALORANT`: `Cloud9` (first), `Sentinels`, `G2 Esports`, `Evil Geniuses`, `EDward Gaming`, `Team Heretics`
    - `LoL`: `Cloud9 Kia` (first), `Fnatic`, `G2 Esports`, `T1`, `Gen.G Esports`
  - “Random example” button
- Added a **Game selector** and ensured game-specific sections render only when relevant.
- Added **report shareability**:
  - “Copy share link” button
  - share link encodes `team`, `game` (+ compare params)
  - opening a share link hydrates the form and auto-runs the report
- Added a basic **Compare view**:
  - side-by-side opponent snapshots (A vs B) with top maps + how-to-win summaries
- Improved empty/error states:
  - `POST /api/scout` now returns `404` with suggestions when a team can’t be resolved
  - UI shows a friendly error panel with clickable suggested teams
- Made **mock mode** clearer:
  - mock banner now includes a short reason (`MissingApiKey` vs `ApiError`)
- Accessibility/readability polish:
  - added `aria-label`s, improved control spacing/contrast, and increased overall readability

- **Guided demo mode**:
  - a dropdown of known teams (“Try: `Astralis`”), plus “random example”
- **Game selector** (`LOL` / `VALORANT`) and show game-specific sections only when relevant.
- **Report shareability**:
  - “Copy share link” that encodes params (team, game)
- **Compare view**:
  - side-by-side “Opponent A vs Opponent B” or “Opponent vs Field average”
- **Better empty/error states**:
  - “Team not found” → show closest matches from `searchTeams`
- **Make mock mode obvious**:
  - prominent banner when `isMockData` is true; judges appreciate honesty
- **Accessibility & readability**:
  - stronger typographic hierarchy, color contrast, keyboard navigation

### 5) Performance, reliability, and “production readiness” improvements
You already have caching + exponential backoff. Push it over the finish line:

**Status:** ✅ Implemented (2026-02-03)
- Added **persistent, disk-backed caching** for GRID GraphQL responses (default `.grid-cache/`) and kept in-memory caching for speed (`backend/src/data/gridGraphqlClient.ts`).
- Added **request coalescing** (in-flight de-duplication) so concurrent identical requests share a single upstream call (`backend/src/data/gridGraphqlClient.ts`).
- Improved **rate-limit awareness** (HTTP `429` + `Retry-After` backoff) and introduced a typed `GridRateLimitError` for safe upstream error mapping if we choose to surface it (`backend/src/data/gridGraphqlClient.ts`).
- Added **observability**:
  - `x-request-id` header on every response
  - structured JSON request logs with per-request duration (`backend/src/index.ts`)
- Hardened the API:
  - input validation for `teamName`/`ourTeamName`
  - bounded `limit` / `timeframeDays`
  - safer error responses (no internal error message leakage)
  - **CORS allowlist** via `CORS_ORIGINS` (defaults to `http://localhost:5173`) (`backend/src/index.ts`)
- Added tests for cache/coalescing (`backend/test/gridGraphqlClientCache.test.js`) and ignored cache artifacts in `.gitignore`.

- **Persistent caching** (optional but strong):
  - replace in-memory cache with something durable (`SQLite`, `Redis`, or file cache) so repeated demos are instant.
- **Request coalescing**:
  - if 5 users request same team concurrently, only fetch once.
- **Rate-limit aware behavior**:
  - detect 429s and show “queued / retrying” UI state.
- **Observability**:
  - structured logs with request IDs
  - basic timing metrics (“GRID fetch: X ms, normalize: Y ms, analysis: Z ms”)
- **API hardening**:
  - input validation (teamName length, allowed characters)
  - safe error mapping (don’t leak internals to client)
  - CORS tightening (only your frontend origin)

### 6) Better “data story”: show what you used from GRID
Judges want to see that you meaningfully leveraged official data.

**Status:** ✅ Implemented (2026-02-03)
- Added explicit `report.dataSources` metadata to every `ScoutingReport` (Central Data + Series State, plus a mock source when applicable), including endpoint URLs and “what it contributed”.
- Added a judge-facing “Show raw inputs” toggle in the web UI that reveals a bounded, normalized match list (date/map/result/score/opponent/seriesId) instead of dumping huge raw payloads.
- Updated PDF export to include a “Data sources” subsection and a small normalized match sample table (bounded).

- Add a dedicated “Data Sources” section in the report:
  - endpoints used (`central-data`, `series-state`)
  - what each contributed (team lookup vs match details)
- Add “Show raw inputs” toggle (for judges):
  - show normalized match list, maps, outcomes (no huge dumps—just enough)

### 7) Testing & CI improvements (high leverage for judge confidence)
Even a small test suite signals seriousness.

**Status:** ✅ Implemented (2026-02-03)
- Added missing unit tests for core analysis helpers:
  - `calculateWinRate` (`backend/test/winRate.test.js`)
  - `calculateMapStats` (`backend/test/mapStats.test.js`)
  - `calculateAggressionProfile` (`backend/test/aggressionProfile.test.js`)
  - `generateHowToWin` (`backend/test/howToWinRules.test.js`)
- Added a golden/snapshot-style report test to catch unintended behavioral regressions:
  - `backend/test/scoutingReportGolden.test.js` + fixture `backend/test/fixtures/scoutingReport.golden.json`
  - Uses `generateReportFromMatches()` to validate a full `ScoutingReport` without calling GRID.
- Added CI pipeline via GitHub Actions (`.github/workflows/ci.yml`) running `npm ci`, `npm run build`, and `npm test` on push/PR.

- **Unit tests** for:
  - `calculateWinRate`, `calculateMapStats`, `calculateAggressionProfile`, `generateHowToWin`
- **Golden tests**:
  - run normalization on a fixed fixture and snapshot the resulting `ScoutingReport`
- **CI pipeline**:
  - `npm run build` + tests on PR
  - optional Qodana/static analysis badge (you already have `qodana.yaml`)

### 8) Deployment + “one click to try”
Hackathon judges frequently don’t run local setups.

**Status:** 🚧 In progress (started 2026-02-03)

#### Option B (chosen): Host *everything* on Vercel (frontend + API + PDF)

Goal: a single URL where judges can generate reports (real GRID data when `GRID_API_KEY` is set, mock fallback otherwise) **and** export PDFs.

##### 8.1 Architecture on Vercel
- Keep the current Vite app for UI, deployed as a **static build** on Vercel.
- Replace the long-running Express backend with **Vercel Serverless Functions** under a top-level `api/` directory.
- Use same-origin requests from the frontend (call `/api/...`) so CORS is largely unnecessary in production.

**Implementation progress (as of 2026-02-03):**
- ✅ Added Vercel serverless functions in top-level `api/`:
  - `GET /api/health`
  - `GET /api/teams/search?q=...&game=...`
  - `POST /api/scout` (supports optional `ourTeamName`, `game`, `limit`, `timeframeDays`)
  - `GET /api/scout/name/:teamName/pdf?...` (dynamic route: `api/scout/name/[teamName]/pdf.js`)
  - (Optional) `GET /api/scout/:teamId`
- ✅ Added `vercel.json` for monorepo build (`npm run build`), SPA rewrites to `frontend/dist/index.html`, and `includeFiles` for `backend/dist/**` and `shared/dist/**`.
- ✅ PDF generation is now serverless-safe on Vercel:
  - `backend/src/utils/pdfGenerator.ts` uses `puppeteer-core` + `@sparticuz/chromium` on Vercel.
  - Local PDF requires a system Chrome/Chromium or setting `CHROME_EXECUTABLE_PATH`.
- ✅ Persistent caching updated for Vercel:
  - `backend/src/data/gridGraphqlClient.ts` supports KV/Upstash (`KV_REST_API_URL`/`KV_REST_API_TOKEN` or `UPSTASH_REDIS_REST_URL`/`UPSTASH_REDIS_REST_TOKEN`).
  - Disk cache is automatically disabled when `VERCEL=1`.
- ☐ Deploy to Vercel and run the full hosted smoke test checklist (report generation + PDF + mock mode).
- ☐ Update `README.md` with the final hosted URL + exact env var list + troubleshooting notes.

##### 8.2 Backend migration: Express → Serverless Functions
Implement Vercel functions that mirror current endpoints:
- `POST /api/scout`
  - Inputs: `teamName`, optional `ourTeamName`, optional `game`, optional `limit`, optional `timeframeDays`
  - Output: `ScoutingReport` JSON
- `GET /api/scout/name/:teamName/pdf` (or a function-compatible equivalent like `GET /api/scout/pdf?teamName=...`)
  - Inputs: `teamName`, optional `ourTeamName`, `game`, `limit`, `timeframeDays`
  - Output: `application/pdf`
- `GET /api/teams/search?query=...&game=...` (team search/suggestions)

Implementation notes (to keep it “foolproof”):
- Avoid wrapping the full Express app; implement thin handlers that call the existing core logic (e.g., `generateScoutingReportByName()`, `generateMatchupScoutingReportByName()`, PDF generator).
- Ensure every function returns safe HTTP errors (400 input validation, 404 team-not-found with `suggestions`, 429/5xx mapped cleanly).
- Add per-function Vercel config:
  - `maxDuration` high enough for upstream calls + PDF generation (e.g., 30–60s)
  - `memory` large enough for Chromium (e.g., 1024–1536MB)

##### 8.3 PDF on Vercel: Puppeteer in a serverless-safe way
Current `puppeteer` usage must be adapted for serverless.

Plan:
- Switch to `puppeteer-core` + a serverless Chromium build:
  - add `puppeteer-core`
  - add `@sparticuz/chromium`
- Update PDF generation to launch Chromium like:
  - `executablePath: await chromium.executablePath()`
  - `args: chromium.args`, `defaultViewport: chromium.defaultViewport`, `headless: chromium.headless`
- Keep local dev working:
  - In non-Vercel environments, either:
    - use system Chrome/Chromium via env `CHROME_EXECUTABLE_PATH`, or
    - keep `puppeteer` installed for local runs and dynamically choose between `puppeteer` (local) and `puppeteer-core` (Vercel).

Acceptance checks for PDF:
- PDF works on Vercel for both:
  - mock reports (no `GRID_API_KEY`)
  - real reports (with `GRID_API_KEY`)
- PDF generation does not exceed function timeout (increase `maxDuration` if needed).

##### 8.4 Caching on Vercel (replace disk persistence)
Vercel serverless filesystem is ephemeral; the `.grid-cache/` disk cache won’t persist reliably.

Plan:
- Keep **in-memory** cache/coalescing within a single invocation (still useful).
- Replace persistent cache layer with a network store:
  - Recommended: **Vercel KV** (Upstash Redis) or Upstash Redis directly.
- Update cache implementation in `gridGraphqlClient` to:
  - write/read cached GraphQL responses from KV with a TTL
  - include request-key hashing and versioning (so schema changes don’t poison cache)
  - gracefully degrade to “no persistent cache” if KV env vars are missing

##### 8.5 Frontend changes for Vercel
- Ensure frontend calls the API using same-origin paths:
  - default base URL: `''` (relative)
  - optional override via `VITE_API_BASE_URL` for non-Vercel environments
- Confirm share links work unchanged (they should, since they’re client-only).

##### 8.6 Repo / build configuration on Vercel (monorepo)
Set Vercel project to root of repo and use workspace scripts.

Recommended settings:
- **Install command:** `npm ci`
- **Build command:** `npm run build`
- **Output directory:** `frontend/dist`

Add `vercel.json` (plan):
- Define rewrites so UI routes fall back to `index.html` (SPA) and `/api/*` routes hit serverless functions.
- Confirm that static assets are served correctly from `frontend/dist`.

##### 8.7 Environment variables on Vercel
Set these in Vercel Project → Settings → Environment Variables:
- `GRID_API_KEY` (optional; if missing the app still works in mock mode)
- `CORS_ORIGINS` (optional; can be omitted if same-origin; keep for safety in local/dev)
- KV config (if using Vercel KV / Upstash):
  - Vercel KV: `KV_REST_API_URL`, `KV_REST_API_TOKEN`
  - Upstash REST: `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN`
- Optional PDF/local Chrome config (if needed): `CHROME_EXECUTABLE_PATH`

##### 8.8 Verification checklist (must pass before marking 8 as complete)
- `npm run build` succeeds.
- Hosted URL loads and generates reports.
- Mock mode banner shows clearly when `GRID_API_KEY` is missing.
- Team-not-found errors return suggestions in hosted env.
- PDF export works in hosted env.
- Basic performance sanity:
  - repeated requests for same team hit KV cache (verify via logs/metrics)

##### 8.9 (Optional) Docker fallback
If Vercel PDF proves unreliable under hackathon constraints, keep a `docker compose up` path as a backup.

**Judge-friendly README** updates (to do as part of deployment):
- Add “Try it now” hosted URL
- Add “Local quickstart”
- Add a short “PDF on hosted demo” note (timeouts/limits) and troubleshooting

### 9) Submission materials that win points on Devpost
These are often decisive.

- **Video (≈3 minutes) refinements** (you already have `DEMO.md`):
  - add a 10–15s “proof of GRID data” moment (show request/response or “real data” badge)
  - show 1 “wow” feature: compare mode, comp detection, confidence scoring, or backtest
  - end with a crisp claim: “X minutes saved per opponent scout”
- **Screenshots/GIFs**:
  - landing screen, generated report, PDF export
- **Devpost writeup**:
  - “Problem → Why it matters → What we built → Why GRID makes it possible → What’s next”
- **Explicit Category 2 mapping paragraph**:
  - literally list “strategies”, “tendencies”, “setups/comps” and point to where they appear.

### 10) “Stretch” ideas that can differentiate you (if time allows)
- **Interactive coach chat** (careful):
  - a constrained Q&A over the generated report (“What’s their weakest map and why?”) using an LLM *only* to rephrase/summarize, not to invent.
- **Scenario planning**:
  - “If they ban map X, your next best option is Y” (simple decision tree)
- **Export options**:
  - PDF + “shareable web link” + “coach notes” section

### Recommended priority order (maximize judge delight fast)
1. Add “Comps & Draft” + “Player tendencies” sections (Category 2 alignment)
2. Add evidence/confidence + match list citations (trust)
3. Add compare/share + mock-mode banner (polish)
4. Add minimal tests + CI badge (engineering credibility)
5. Add hosted demo or Docker Compose (judge friendliness)

### One clarifying question (so I can tailor the list even more)
Is your current target game primarily `VALORANT`, `LoL`, or “both”? That determines whether “default site setups” (VAL) vs “draft/comps” (LoL) should be the hero section in the demo and writeup.