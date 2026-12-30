# Product Requirements Document (PRD): Card Tournament Tracker

| Field | Value |
| :--- | :--- |
| **Product Name** | Card Tournament Tracker (`cards-tour`) |
| **Repository** | `fysvlabs/cards-tour` |
| **Status** | Revised Draft — **Pending Final Approval to Implement** |
| **Last Updated** | December 29, 2026 |
| **Target Platforms** | Desktop Browser & Mobile Web (Responsive) |
| **Target Hosting / DB** | Google Firebase (Firebase Hosting + Cloud Firestore) |

---

## 1. Overview & Goals

A lightweight, **browser- and mobile-friendly** web application for tracking a **2v2 (pair vs. pair) playing-card tournament**. Organizers and players can manage a roster of players, preassign pairs into **any number of teams**, manually record match scores for any round number at any time, and view live cumulative standings persisted in Google Cloud / Firebase storage with minimal setup overhead.

### Goals
- Replace manual spreadsheets/paper scorecards with a fast, persistent web app that works smoothly on both desktop and mobile browsers.
- Support **any number of teams** (no fixed 6-team limit — fewer or more than 6 teams are both supported).
- Allow **preassigned players and teams**, with the flexibility to swap/update team members at any time while keeping the team's historical scores intact.
- Allow **manual, ad-hoc score entry** for **any round number and any team at any time** (no auto-generated round-robin schedule).
- Enforce the exact scoring rule: **winning team receives 3, 2, or 1 points; losing team receives 0 points**.
- Persist all players, teams, and scores in Google Cloud Firestore with real-time multi-device sync and minimal operational overhead.

### Non-Goals (Out of Scope for v1)
- Auto-generated round-robin pairing schedules (matches are recorded manually when played).
- Google Sign-In / role-based authorization (planned for **Phase 2**; v1 launches with open link access).
- Multiple separate tournaments / tournament archiving (v1 manages a **single active tournament** with a reset option).
- In-app card gameplay, shuffling, or trick-taking rules enforcement.
- Automated SMS/email notifications or push alerts.

---

## 2. Tournament Format & Scoring Rules

- **Format**: Pair vs. pair (2 players per team).
- **Teams**: **Flexible team count** — no hard minimum or maximum constraint of 6 teams (supports `< 6`, `= 6`, or `> 6` teams).
- **Schedule**: **No auto-generated round-robin.** Players and teams are preassigned, and users manually enter results as games are played.
- **Rounds**: **Unlimited & non-sequential entry.** At any time, the user can enter any positive round number (e.g., Round `1`, `2`, `3`, …, or jump back to edit/add a match in Round `1`) and log scores for any team.
- **Match Scoring**:
  - Winning team receives **3**, **2**, or **1** points.
  - Losing team automatically receives **0** points.
  - Users can record, edit, or delete any match entry at any time; cumulative standings recalculate immediately.
- **Team Member Changes (Score Inheritance)**:
  - Teams themselves are persistent entities (`teamId`).
  - Team members (players) assigned to a team can be changed **at any time**, including mid-tournament.
  - Because all scores are attached to the **team** (`teamId`) rather than individual players, **new team members automatically inherit all of that team's previous and future scores**.
- **Cumulative Results & Tie-Breaker Order**:
  - Total points = sum of all points earned across all recorded matches in all rounds.
  - Confirmed tie-breaker order:
    1. **Total Points** (descending)
    2. **3-point wins** (descending)
    3. **2-point wins** (descending)
    4. **Total wins** (descending)
    5. Shared rank if still tied

---

## 3. Functional Requirements

### 3.1 Navigation & Layout — Responsive Sidebar Menu
- **Desktop**: Persistent left sidebar menu.
- **Mobile / Tablet**: Collapsible hamburger drawer sidebar with large, touch-friendly tap targets.
- Three primary sections:
  1. **Players & Teams** — Manage players, add/edit/remove teams (any count), and assign/swap team members.
  2. **Score Entry** — Manually enter the round number and match score for any team at any time, and browse/edit/delete recorded scores.
  3. **Results** — View each team's cumulative standings, tie-breaker stats, round-by-round breakdown, export, and tournament reset.
- Compact footer status showing team count, total recorded matches, and Firestore sync state (`Saved` / `Saving…` / `Offline`).

---

### 3.2 Players & Teams Page

| ID | Requirement | Priority |
| :--- | :--- | :--- |
| FR-PT-1 | **Add Player**: Create a player by entering their name (trimmed, non-empty). Warn on duplicate names. | Must |
| FR-PT-2 | **Edit / Delete Player**: Rename a player; delete unassigned players (or confirm unassigning if currently on a team). | Must |
| FR-PT-3 | **Add / Edit / Delete Teams (Unconstrained Count)**: Create **any number of teams** (fewer than 6, equal to 6, or more than 6). Each team has a name and optional color badge. Prevent deleting a team that already has recorded match history (or require explicit confirmation with impact warning). | Must |
| FR-PT-4 | **Preassign & Swap Team Members**: Assign **2 players per team** (allow assigning 1 or 2 flexibly during setup, with a clear badge if a team has fewer than 2 members). Allow changing/swapping members **at any time** mid-tournament. | Must |
| FR-PT-5 | **Score Inheritance on Member Change**: When a team's members are updated, the team ID remains unchanged so the new members automatically inherit all previous round scores, wins, losses, and tie-breaker stats for that team. | Must |
| FR-PT-6 | **Prevent Duplicate Assignment**: Prevent accidentally assigning the same player to two teams simultaneously (disable already-assigned players or offer a clean swap). | Must |
| FR-PT-7 | **Post-Change Label Sync**: Renaming a player or team updates display labels immediately across Score Entry and Results. | Must |

---

### 3.3 Score Entry Page

| ID | Requirement | Priority |
| :--- | :--- | :--- |
| FR-SC-1 | **Manual Round Number Input**: User can enter or pick **any positive integer round number** at any time (e.g., `1`, `2`, `5`, `12`) — no requirement to pre-create rounds sequentially or auto-generate pairings. | Must |
| FR-SC-2 | **Manual Score Entry Form**: User selects: (1) **Round Number**, (2) **Winning Team** (any team), (3) **Points Won** (`3`, `2`, or `1` quick-tap segmented buttons), and (4) **Losing Team** (any other team — automatically awarded `0` points). | Must |
| FR-SC-3 | **Validation**: Prevent selecting the same team as both winner and loser. Require a valid positive integer round number and a point value in `{1, 2, 3}`. | Must |
| FR-SC-4 | **Multiple Matches per Round / Anytime Entry**: Users can log any number of matches under any round number in any order (backfilling past rounds or entering future rounds at any time). | Must |
| FR-SC-5 | **Recorded Scores History**: List all recorded matches grouped by round number (collapsible, newest or selected round first) with quick filters by **Round Number** and **Team**. | Must |
| FR-SC-6 | **Edit / Delete Any Score**: Users can edit (round, teams, winner, or points `3/2/1`) or delete any previously recorded match, and Results recalculate immediately. | Must |
| FR-SC-7 | **Mobile-Friendly Quick Entry**: Large touch buttons for `3 | 2 | 1`, sticky/accessible Submit button, instant confirmation toast, and smart form retention (keeps the last-used Round Number selected after submitting for rapid back-to-back entry). | Must |
| FR-SC-8 | **Immediate Persistence**: Every create/edit/delete persists directly to Cloud Firestore with optimistic UI and offline queueing. | Must |

---

### 3.4 Results Page

| ID | Requirement | Priority |
| :--- | :--- | :--- |
| FR-RS-1 | **Cumulative Leaderboard**: Ranked table (mobile-friendly cards/horizontal scroll) showing Rank, Team Name & Current Player Pair, Matches Played, Wins, Losses, `3pt` / `2pt` / `1pt` Win Counts, and **Total Cumulative Points**. | Must |
| FR-RS-2 | **Confirmed Tie-Breaker Ranking**: Sort strictly by: (1) **Total Points** desc → (2) **3-pt wins** desc → (3) **2-pt wins** desc → (4) **Total wins** desc. Teams equal on all four share the same rank. | Must |
| FR-RS-3 | **Round-by-Round Breakdown**: Matrix showing points earned by each team for every round number that has recorded scores, plus the cumulative total column. | Must |
| FR-RS-4 | **Real-Time Multi-Device Sync**: Standings update instantaneously across all open browsers/phones via Firestore `onSnapshot` listeners. | Must |
| FR-RS-5 | **Export Backup**: Download players, teams, matches, and standings as **CSV** or **JSON** for zero-cost backup/sharing. | Should |
| FR-RS-6 | **Reset Tournament**: Single-tournament reset button protected by an explicit confirmation step (e.g., choose between **Clear all scores (keep players & teams)** vs. **Full reset (clear everything)**). | Must |
| FR-RS-7 | **Visual Summary**: *(Optional nice-to-have)* Compact bar chart showing cumulative team points. | Could |

---

## 4. Non-Functional Requirements

- **Browser & Mobile Friendly**: Responsive layout across desktop (`≥ 1024px` persistent sidebar), tablet, and mobile (`360px+` collapsible drawer sidebar, touch targets `≥ 44px`, no clipped forms or unreadable tables).
- **Persistence & Durability**: Zero data loss on page refresh, browser close, or redeployment; persisted in Google Cloud Firestore.
- **Real-Time Sync**: Live updates across multiple devices viewing or editing the tournament simultaneously.
- **Offline Tolerance**: Firestore IndexedDB persistence enabled so brief Wi-Fi drops do not lose entered scores.
- **Cost**: Runs completely within Google's **$0/month Spark free tier**.
- **Access Control Roadmap**:
  - **v1 (Current)**: Open read/write access (no login) for anyone with the app URL, paired with Firestore schema validation rules.
  - **Phase 2 (Planned)**: Add **Firebase Authentication (Google Sign-In)** with an organizer email allow-list so anyone can view results while only authorized users can write/edit.

---

## 5. Confirmed Tech Stack & Data Model

### 5.1 Tech Stack
- **Frontend**: React + TypeScript + Vite
- **Styling & Icons**: Tailwind CSS + Lucide React
- **Hosting**: Firebase Hosting (global CDN, free HTTPS, `*.web.app` domain)
- **Database**: Cloud Firestore (NoSQL document DB, real-time sync, offline cache)
- **SDK**: Firebase JS SDK (modular v11+) — direct client-to-Firestore, no backend server needed

### 5.2 Cloud Firestore Schema

All data lives under a single tournament document (`tournaments/default`) for v1 simplicity:

```text
tournaments/default
  ├── name: string                     // e.g. "Card Tournament"
  ├── updatedAt: timestamp
  │
  ├── players/{playerId}
  │     ├── name: string
  │     ├── createdAt: timestamp
  │     └── updatedAt: timestamp
  │
  ├── teams/{teamId}                   // Any number of documents (no 6-team limit)
  │     ├── name: string               // e.g. "Team Alpha"
  │     ├── color: string              // badge/accent color
  │     ├── playerIds: string[]        // 0..2 refs to players/{playerId} (editable anytime)
  │     ├── createdAt: timestamp
  │     └── updatedAt: timestamp
  │
  └── matches/{matchId}                // Flat subcollection; unlimited matches & round numbers
        ├── roundNumber: number        // Any positive integer (1, 2, 3, ...)
        ├── winnerTeamId: string       // Ref to teams/{teamId}
        ├── loserTeamId: string        // Ref to teams/{teamId}
        ├── winnerPoints: 1 | 2 | 3    // Losing team always gets 0
        ├── createdAt: timestamp
        └── updatedAt: timestamp
```

> **Why this schema fits all requirements cleanly:**
> - **Unconstrained team count**: Add/remove any number of docs in `teams/`.
> - **No round-robin lock-in & arbitrary round entry**: `matches` is a flat subcollection indexed by `roundNumber`, so any round number and any pair of teams can be logged at any time.
> - **Automatic score inheritance on member change**: Matches reference `winnerTeamId` / `loserTeamId` (never `playerId`). Swapping players in `teams/{teamId}.playerIds` preserves 100% of that team's historical scores.
> - **Single source of truth**: Standings, round-by-round totals, and tie-breakers are computed live from `teams`, `players`, and `matches`, so totals never drift out of sync after edits or deletes.
> - **Future-proof for Phase 2 Auth**: Keeping everything under `tournaments/default/...` makes locking down writes with Google Sign-In later a small change to `firestore.rules`.

---

## 6. Deployment & Persistence Guide (Google Offerings)

### 6.1 Recommended Setup: Firebase Hosting + Cloud Firestore (Spark Free Plan)
- **Zero servers / containers / SQL setup** and **no credit card required**.
- **Free Tier Quotas (as of Dec 2026)**:
  - **Cloud Firestore** (1 free DB/project): `1 GiB` stored, `50,000` reads/day, `20,000` writes/day, `20,000` deletes/day, `10 GiB/month` egress.
  - **Firebase Hosting**: `10 GB` storage, `360 MB/day` transfer, free SSL, custom domain support.

### 6.2 Google Alternatives Comparison

| Option | Setup Overhead | Persistence | Free Tier | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **Firebase Hosting + Cloud Firestore** *(Confirmed)* | **Lowest** | NoSQL Document DB (real-time, offline) | Yes (Spark, no card) | Web & mobile app with minimal ops & live multi-device sync |
| Firebase Hosting + Realtime Database | Very Low | JSON Key-Value tree | Yes (Spark, 1 GB) | Ultra-simple key-value state |
| Cloud Run + Cloud Firestore | Medium | NoSQL Document DB | Yes (card required) | Only if custom backend API / SSR is needed |
| Cloud Run + Cloud SQL (Postgres) | High | Relational SQL DB | No free tier | Complex relational workloads (overkill here) |
| Google Sheets + Apps Script | Low | Spreadsheet | Yes | Spreadsheet-first workflows; weaker mobile UX |

### 6.3 Step-by-Step Deployment Instructions

1. **Create a Firebase Project**
   - Visit [console.firebase.google.com](https://console.firebase.google.com) → **Add project** (e.g., `cards-tour-app`).
   - Stay on the **Spark (no-cost)** plan.
   - Enable **Cloud Firestore** (Native mode; choose a region close to your users, e.g., `us-west1` or `us-central1`).
   - Register a **Web App** in Project Settings and copy its `firebaseConfig` values into `.env.local` (`VITE_FIREBASE_*` environment variables).

2. **Initialize Firebase CLI in the Repo**
   ```bash
   npm install -g firebase-tools
   firebase login
   firebase init hosting firestore
   ```
   - Public directory: `dist`
   - Configure as Single-Page App (rewrite all routes to `/index.html`).
   - Keep `firebase.json`, `firestore.rules`, and `firestore.indexes.json` in the repo.

3. **Security Rules (`firestore.rules`)**
   - **v1 (Open Access with Schema Validation)**: Allow read/write under `tournaments/default/**` while validating required fields and ensuring `winnerPoints in [1, 2, 3]` and `winnerTeamId != loserTeamId`.
   - **Phase 2 (Google Sign-In Upgrade)**: Add Firebase Authentication (Google provider) and change write rules to:
     ```text
     allow read: if true;
     allow write: if request.auth != null && request.auth.token.email in ['admin@example.com'];
     ```

4. **Build & Deploy**
   ```bash
   npm run build
   firebase deploy
   ```
   - Published live at `https://<project-id>.web.app`.

5. **Optional GitHub Actions CI/CD**
   - Run `firebase init hosting:github` to auto-deploy every push to `main`.

---

## 7. Confirmed Decisions Summary

| Topic | Decision |
| :--- | :--- |
| Round-Robin Generation | **No** — manual match entry; players & teams preassigned |
| Team Count | **Unconstrained** — supports fewer than, equal to, or more than 6 teams |
| Round & Score Entry | **Ad-hoc anytime** — input any round number and score for any team |
| Access Control | **Open access for v1**; Google Sign-In + authorization added in **Phase 2** |
| Mid-Tournament Member Edits | Team stays the same; **members can change anytime** and **inherit all prior scores** |
| Tie-Breaker Order | `Total Points → 3-pt wins → 2-pt wins → Total wins` |
| Multiple Tournaments | **Single active tournament** for v1 (with Reset option) |
| Tech Stack & UX | **React + TypeScript + Vite + Tailwind CSS + Firebase Hosting + Cloud Firestore**, responsive for browser & mobile |

---

## 8. Approval & Implementation Plan

> **Status**: Updated per your feedback — awaiting your final "go ahead" before writing application code.

Once approved, implementation will proceed in order:
1. Scaffold **React + TypeScript + Vite + Tailwind CSS** project with Firebase config and responsive sidebar shell (desktop sidebar + mobile drawer).
2. Implement Firestore data layer (`players`, `teams`, `matches`) with real-time `onSnapshot` subscriptions, offline persistence, and `firestore.rules`. (Also include a clear `.env.example` and optional demo/local fallback warning if Firebase env vars aren't configured yet.)
3. Build **Players & Teams** page (unlimited team creation, player CRUD, member assignment & mid-tournament swapping with automatic score inheritance).
4. Build **Score Entry** page (any round number + winner + `3/2/1` + loser `0`, fast mobile tap controls, filter/edit/delete match history).
5. Build **Results** page (cumulative leaderboard with confirmed tie-breaker sorting, round-by-round matrix, CSV/JSON export, and protected Reset options).
6. Verify responsive layout, TypeScript typecheck, production build, and add Firebase Hosting deployment files (`firebase.json`, `firestore.rules`, setup README).
