# Product Requirements Document (PRD): Card Tournament Tracker

| Field | Value |
| :--- | :--- |
| **Product Name** | Card Tournament Tracker (`cards-tour`) |
| **Repository** | `fysvlabs/cards-tour` |
| **Status** | Draft — **Pending Approval (No implementation yet)** |
| **Last Updated** | December 29, 2026 |
| **Target Hosting / DB** | Google Firebase (Firebase Hosting + Cloud Firestore) |

---

## 1. Overview & Goals

A lightweight, web-based tournament tracking system for a **6-team, 2v2 playing-card tournament**. Organizers and players can register players, assemble pairs into teams, record round-robin match results across an unlimited number of rounds, and view live cumulative standings persisted in Google Cloud / Firebase storage with minimal setup overhead.

### Goals
- Replace manual spreadsheets/paper scorecards with a clean, fast, persistent web app.
- Automatically generate the full round-robin schedule for every round (all 6 teams play the other 5 teams).
- Enforce the exact scoring rule: **winner receives 3, 2, or 1 points; loser receives 0 points**.
- Persist all players, teams, rounds, and match scores in a managed Google database so data survives refreshes, device switches, and restarts.
- Minimize operational overhead using Google's zero-server, free-tier offering.

### Non-Goals (Out of Scope for v1)
- Support for variable team counts other than 6 (note: data model will stay extensible so this can be lifted later if desired).
- In-app card gameplay, shuffling, or trick-taking rules enforcement.
- Complex multi-tenant tournament SaaS features, billing, or user profiles.
- Automated SMS/email notifications or push alerts.

---

## 2. Tournament Format & Scoring Rules

- **Format**: Pair vs. pair (2 players per team, 12 players total across 6 teams).
- **Teams**: Exactly **6 teams**.
- **Round Structure**: Full single round-robin per round:
  - Each team plays each of the other 5 teams **once per round**.
  - Total matches per team per round: **5 matches**.
  - Total unique matches per round: $\frac{6 \times 5}{2} = \mathbf{15\text{ matches}}$.
  - Pairings are auto-generated when a new round is created using the standard circle method so matches can be played neatly in 5 sub-slots of 3 concurrent games (no team plays twice in the same sub-slot).
- **Number of Rounds**: **Unlimited** — users can create as many rounds as needed (Round 1, Round 2, Round 3, …).
- **Match Scoring**:
  - Exactly one team wins each completed match.
  - Winning team is awarded **3**, **2**, or **1** points.
  - Losing team automatically receives **0** points.
  - Unplayed matches remain in `pending` state (excluded from wins/losses and counted as 0 toward cumulative totals until recorded).
- **Cumulative Results**:
  - Total points = sum of all points earned across all completed matches in all rounds.
  - Derived stats (proposed): Matches Played, Wins, Losses, 3-pt / 2-pt / 1-pt Win Breakdown, Per-Round Subtotals, Win Rate.

---

## 3. Functional Requirements

### 3.1 Navigation & Layout — Sidebar Menu
A persistent left sidebar menu (collapsible drawer on mobile viewports) with three primary sections:
1. **Players & Teams** — Manage the player roster and configure the 6 teams with their 2 assigned members.
2. **Score Entry (Rounds)** — Create new rounds, view the 15 auto-generated matches per round, and enter/edit match outcomes.
3. **Results** — View each team's cumulative standings, round-by-round breakdown, and export/reset options.

> *(Proposed enhancement)* Show a compact tournament status indicator in the sidebar footer (e.g., `6/6 Teams Ready`, `Round N Active`, sync indicator `Saved` / `Saving…` / `Offline`).

---

### 3.2 Players & Teams Page

| ID | Requirement | Priority |
| :--- | :--- | :--- |
| FR-PT-1 | **Add Player**: Create a player by entering their name (trimmed, non-empty). Warn on duplicate names. | Must |
| FR-PT-2 | **Edit / Delete Player**: Rename a player; allow deleting unassigned players (or confirm unassigning if currently on a team). | Must |
| FR-PT-3 | **Manage 6 Teams**: Pre-initialize or allow creating up to 6 teams with a team name (defaults to `Team 1`–`Team 6` if unnamed) and optional color/badge for visual scanning. | Must |
| FR-PT-4 | **Assign Team Members**: Assign **2 players per team** via dropdown/selector from the player roster. | Must |
| FR-PT-5 | **Prevent Duplicate Assignment**: A player cannot be assigned to two different teams at the same time (UI disables already-assigned players or offers a clean swap). | Must |
| FR-PT-6 | **Readiness Indicator**: Clearly show whether all 6 teams have 2 players assigned (`12/12 players assigned`). Starting Round 1 requires all 6 teams to be set up. | Must |
| FR-PT-7 | **Post-Start Edit Safety**: Changing player or team names updates display labels everywhere immediately; prevent deleting a team that already has recorded match history. | Should |

---

### 3.3 Score Entry (Rounds) Page

| ID | Requirement | Priority |
| :--- | :--- | :--- |
| FR-SC-1 | **Create New Round**: Button to add the next sequential round (Round 1, Round 2, …) with **no upper limit** on round count. | Must |
| FR-SC-2 | **Auto-Generated Pairings**: Creating a round automatically creates all **15 unique matches** so each of the 6 teams plays the other 5 exactly once. Pairings are grouped into 5 slots of 3 parallel matches for easy table play. | Must |
| FR-SC-3 | **Round Switcher**: Easy tab/dropdown selector to jump between any existing round (plus progress badge such as `9 / 15 entered`). | Must |
| FR-SC-4 | **Enter Match Score**: For each match (`Team A vs Team B`), allow the user to select: (a) the **Winning Team** (`Team A` or `Team B`), and (b) the **Win Points** (`3`, `2`, or `1`). Automatically record `0` points for the losing team. | Must |
| FR-SC-5 | **Quick-Tap Ergonomics**: Designed for fast entry on phone/tablet/laptop (e.g., segmented buttons `Team A: 3 | 2 | 1` and `Team B: 3 | 2 | 1`, plus a `Clear` option to revert a match to pending). | Must |
| FR-SC-6 | **Edit Previously Saved Scores**: Users can update or clear any match score in any round (including past rounds), and cumulative standings recalculate immediately. | Must |
| FR-SC-7 | **Filter Matches**: *(Proposed)* Filter matches within a round by status (`All`, `Pending`, `Completed`) or by a specific team to quickly locate the game just finished. | Should |
| FR-SC-8 | **Delete Empty / Latest Round**: *(Proposed)* Allow deleting the latest round with confirmation if created by mistake. | Could |
| FR-SC-9 | **Immediate Persistence & Feedback**: Every score save persists directly to Cloud Firestore with clear optimistic UI and error handling if offline/failed. | Must |

---

### 3.4 Results Page

| ID | Requirement | Priority |
| :--- | :--- | :--- |
| FR-RS-1 | **Cumulative Leaderboard**: Ranked table showing each of the 6 teams with Rank, Team Name & Player Pair names, Matches Played, Wins, Losses, and **Total Cumulative Points**. | Must |
| FR-RS-2 | **Round-by-Round Breakdown**: Matrix/columns showing points earned by each team in Round 1, Round 2, …, Round N alongside the cumulative total. | Must |
| FR-RS-3 | **Win Point Breakdown**: *(Proposed)* Display counts of `3-pt`, `2-pt`, and `1-pt` wins per team (useful both as insight and tie-breaker). | Should |
| FR-RS-4 | **Tie-Breaker Order**: *(Proposed — confirm before build)* Rank teams by: (1) Total Points desc, (2) Number of 3-pt wins desc, (3) Number of 2-pt wins desc, (4) Total Wins desc, (5) Tied rank if still equal. | Should |
| FR-RS-5 | **Visual Summary**: *(Proposed)* Simple cumulative bar chart or round-progression line chart comparing the 6 teams over rounds. | Could |
| FR-RS-6 | **Head-to-Head / Match Matrix**: *(Proposed)* Expandable detail view or 6×6 grid showing outcomes between any two teams across all rounds. | Could |
| FR-RS-7 | **Real-Time Updates**: Results page reflects changes saved from any device immediately via Firestore real-time listeners. | Must |
| FR-RS-8 | **Export / Archive**: *(Proposed)* Download standings and match history as CSV or JSON for backup/sharing. | Should |

---

## 4. Non-Functional Requirements

- **Persistence & Durability**: Zero data loss on page reload, browser close, or redeployment. Stored in Google Cloud Firestore.
- **Multi-Device Real-Time Sync**: Two people at different tables can open the app and see updated scores live without manual refresh.
- **Responsive UI**: Works smoothly on desktop (persistent sidebar) and mobile/tablet screens (collapsible drawer sidebar, large tap targets for score buttons).
- **Offline Tolerance**: Enable Firestore's built-in local IndexedDB cache so transient Wi-Fi drops don't interrupt score entry and sync automatically when reconnected.
- **Performance**: Instant navigation; initial load < 2 s on standard broadband/4G. (Data volume is tiny: 12 players, 6 teams, 15 matches/round.)
- **Cost**: Operate well within Google's **$0/month Spark free tier** for typical usage.
- **Security (Minimum Viable)**: Discussed in Section 6.4 — avoid leaving Firestore completely unrestricted long-term; include a simple access control option (Google Sign-In / organizer passcode / locked-down rules).

---

## 5. Proposed Tech Stack & Data Model

### 5.1 Frontend Stack (Minimal & Fast)
- **React + TypeScript + Vite** — Fast build, static bundle output (`dist/`) compatible directly with Firebase Hosting.
- **Tailwind CSS** (with accessible component primitives, e.g., Lucide icons) — Clean, responsive sidebar layout and mobile-friendly score controls.
- **Firebase JS SDK v11+** (modular) — Direct client-to-Firestore reads, writes, and `onSnapshot` real-time subscriptions; no custom backend server required.

### 5.2 Proposed Cloud Firestore Schema

All data lives under a single tournament document so the app can later support multiple tournaments if ever needed (default ID: `default`):

```text
tournaments/{tournamentId}
  ├── name: string                   // e.g. "Friday Card Tournament"
  ├── createdAt: timestamp
  ├── updatedAt: timestamp
  └── activeRoundNumber: number

  ├── players/{playerId}
  │     ├── name: string
  │     ├── createdAt: timestamp
  │     └── updatedAt: timestamp

  ├── teams/{teamId}                 // 6 documents (slot 1..6)
  │     ├── slot: number             // 1..6
  │     ├── name: string             // e.g. "Team Alpha"
  │     ├── color: string            // hex or token for badge/chart
  │     ├── playerIds: string[]      // max length 2 (references players/{playerId})
  │     └── updatedAt: timestamp

  └── rounds/{roundId}               // e.g. roundNumber = 1, 2, 3, ...
        ├── roundNumber: number
        ├── createdAt: timestamp
        └── matches/{matchId}        // 15 documents per round
              ├── slotNumber: number // 1..5 (3 parallel matches per slot)
              ├── teamAId: string
              ├── teamBId: string
              ├── winnerTeamId: string | null  // null = pending
              ├── winnerPoints: 1 | 2 | 3 | null
              ├── teamAPoints: 0 | 1 | 2 | 3 | null
              ├── teamBPoints: 0 | 1 | 2 | 3 | null
              ├── updatedAt: timestamp
```

> **Note on storage efficiency**: Keeping `rounds` and `matches` as subcollections allows unlimited rounds without ever hitting Firestore's 1 MiB single-document size limit.
> **Single source of truth**: Cumulative team standings are computed client-side from the synced `teams`, `players`, and `matches` data (or via a Firestore collection-group query `collectionGroup('matches')`), guaranteeing totals never drift out of sync when past match scores are edited.

### 5.3 Round-Robin Pairing Algorithm (6 Teams)
Using the standard **circle method** (fix Team 1, rotate Teams 2–6 clockwise across 5 slots):

| Slot | Match 1 | Match 2 | Match 3 |
| :--- | :--- | :--- | :--- |
| 1 | T1 vs T6 | T2 vs T5 | T3 vs T4 |
| 2 | T1 vs T5 | T6 vs T4 | T2 vs T3 |
| 3 | T1 vs T4 | T5 vs T3 | T6 vs T2 |
| 4 | T1 vs T3 | T4 vs T2 | T5 vs T6 |
| 5 | T1 vs T2 | T3 vs T6 | T4 vs T5 |

Every team plays each of the other 5 teams **exactly once** per round (15 total matches), and every team plays once per slot.

---

## 6. Deployment & Persistence Strategy (Google Offerings)

### 6.1 Recommended Option: **Firebase Hosting + Cloud Firestore (Spark Free Plan)**

**Why this minimizes setup overhead:**
- **Zero servers, containers, or SQL migrations**: No Docker, VPC, connection pools, or backend API to deploy or keep patched.
- **No credit card required**: Runs on the **Spark (no-cost) plan**.
- **Built-in real-time sync & offline cache**: Updates appear instantaneously across devices.
- **Global HTTPS CDN** with a free `*.web.app` / `*.firebaseapp.com` domain out of the box.

#### Free Tier Capacity Check (Spark Plan, as of Dec 2026)

| Service | Free Quota | Tournament Usage Estimate |
| :--- | :--- | :--- |
| **Cloud Firestore** (1 free DB/project) | 1 GiB stored, 50,000 reads/day, 20,000 writes/day, 20,000 deletes/day, 10 GiB/month egress | < 1 MB stored, a few hundred reads/writes per tournament night |
| **Firebase Hosting** | 10 GB storage, 360 MB/day transfer, free SSL | Static app bundle < 2 MB; negligible transfer |

### 6.2 Google Alternatives Comparison

| Option | Setup Overhead | Persistence | Free Tier | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **Firebase Hosting + Cloud Firestore** *(Recommended)* | **Lowest** | NoSQL Document DB (real-time, offline) | Yes (Spark, no card) | Interactive web app with minimal ops & instant multi-device sync |
| Firebase Hosting + Realtime Database | Very Low | JSON Key-Value tree (real-time) | Yes (Spark, 1 GB) | Ultra-simple key-value state; less flexible querying than Firestore |
| Cloud Run + Cloud Firestore | Medium | NoSQL Document DB | Yes (card required) | Only if you need a custom server-side REST API or SSR |
| Cloud Run + Cloud SQL (Postgres) | High | Relational SQL DB | No free tier | Enterprise/complex relational needs (overkill here) |
| Google Sheets + Apps Script | Low | Spreadsheet | Yes | Zero-UI spreadsheet users; poor mobile UX vs. a real web app |

### 6.3 Step-by-Step Deployment Guide (Once Approved)

1. **Create a Firebase Project**
   - Go to [console.firebase.google.com](https://console.firebase.google.com) → **Add project** (e.g., `cards-tour-app`).
   - Keep the project on the **Spark (no-cost)** plan (no billing required).
   - Enable **Cloud Firestore** (Native mode, pick a region close to your players, e.g., `us-west1` or `us-central1`).
   - Register a **Web App** in Project Settings and copy the `firebaseConfig` object into `.env.local` (Vite `VITE_FIREBASE_*` env vars).

2. **Initialize Firebase in the Repo**
   ```bash
   npm install -g firebase-tools
   firebase login
   firebase init hosting firestore
   ```
   - Select your Firebase project.
   - Set Hosting public directory to `dist` and configure as a **Single-Page App (SPA)** (`rewrites` to `/index.html`).
   - Keep `firestore.rules` and `firestore.indexes.json` version-controlled in the repo.

3. **Configure Security Rules (`firestore.rules`)**
   - **Recommended for v1**: Validate schema shape and point bounds (`winnerPoints in [1, 2, 3]`, loser gets `0`) inside `firestore.rules`.
   - Choose one access mode (see Open Questions below):
     - *Option A (Zero-login, trusted group)*: Public read/write restricted to the tournament path with strict schema validation (simplest, suitable for private URL shared with friends).
     - *Option B (Recommended for public-facing repo/URL)*: **Firebase Authentication (Google Sign-In)** — anyone with the link can **read** live results, while only signed-in allow-listed organizer email(s) can **write** players, teams, and scores. (No cost on Spark plan!)

4. **Build & Deploy**
   ```bash
   npm run build
   firebase deploy
   ```
   - Live app URL will be published at `https://<project-id>.web.app`.

5. **Optional CI/CD via GitHub Actions**
   - `firebase init hosting:github` automatically adds a GitHub Actions workflow so every push to `main` builds and deploys to Firebase Hosting.

6. **Optional Backups**
   - Add a client-side **Export JSON/CSV** button on the Results page for zero-cost manual backups at any time.
   - (Blaze plan is only needed if you later want automated scheduled GCP Firestore exports.)

---

## 7. Open Questions for Approval

Before implementation begins, please confirm your preference on these items:

1. **Access Control / Authentication**:
   - **Option A**: No login required (anyone with the link can edit players, teams, and scores — fastest setup).
   - **Option B (Recommended)**: Anyone with the link can **view** results, and **Google Sign-In** (Firebase Auth) is required to edit players/teams/scores.
2. **Mid-Tournament Team Edits**:
   - Should player assignments be locked once Round 1 begins, or allowed to change mid-tournament? (Team/player *names* can always be renamed.)
3. **Tie-Breaker Rule on Results Page**:
   - Confirm whether ties in cumulative points should be broken by `3-pt wins → 2-pt wins → total wins`, or simply share the same rank.
4. **Multiple Tournaments / Reset**:
   - Is a single active tournament with a "Reset Tournament" button sufficient, or would you like to archive/switch between multiple separate tournaments (e.g., by date)?
5. **Tech Stack Confirmation**:
   - Confirm **React + TypeScript + Vite + Tailwind CSS + Firebase Hosting + Cloud Firestore**.

---

## 8. Approval & Next Steps

> **Status**: Implementation is intentionally paused pending your review and approval of this PRD.

Once you approve (and answer any open questions above), implementation will proceed in phases:
1. Scaffold Vite + React + TypeScript + Tailwind app with responsive sidebar navigation.
2. Integrate Firebase / Firestore persistence layer (with local emulator or live project config).
3. Build **Players & Teams** page with 6-team × 2-player assignment validation.
4. Build **Score Entry (Rounds)** page with unlimited round creation, circle-method 15-match pairing generator, and `3/2/1 vs 0` scoring UI.
5. Build **Results** page with real-time cumulative standings, round-by-round breakdown, tie-breakers, and CSV/JSON export.
6. Verify build/tests and deploy to Firebase Hosting.
