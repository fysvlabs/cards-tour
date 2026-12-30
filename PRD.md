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

A lightweight, **browser- and mobile-friendly** web application for tracking a **2v2 (pair vs. pair) playing-card tournament** designed for **minimum typing and minimum clicks**. Players and teams are preassigned (with **any number of teams**). Adding a round via a **tab button** automatically prepopulates all team-pair matches; scoring a match takes **just 2 taps** (click winning team → pick `3`, `2`, or `1`) and **auto-saves immediately with no Save button**.

### Goals
- Minimize typing and clicks during live play (2 taps per match, zero Save buttons, 1 tap to add a round).
- Support **any number of teams** (no fixed 6-team constraint — fewer than, equal to, or more than 6 teams).
- Prepopulate every unique pair of teams automatically when a new round tab is added.
- Allow **preassigned players and teams**, with the flexibility to swap/update team members at any time while preserving the team's historical scores.
- Enforce the exact scoring rule: **winning team receives 3, 2, or 1 points; losing team receives 0 points**.
- Persist all players, teams, rounds, and scores automatically in **Google Cloud Firestore** with real-time multi-device sync and minimal operational overhead.

### Non-Goals (Out of Scope for v1)
- Google Sign-In / role-based authorization (planned for **Phase 2**; v1 launches with open link access).
- Multiple separate tournaments / tournament archiving (v1 manages a **single active tournament** with a reset option).
- In-app card gameplay, shuffling, or trick-taking rules enforcement.
- Automated SMS/email notifications or push alerts.

---

## 2. Tournament Format & Scoring Rules

- **Format**: Pair vs. pair (2 players per team).
- **Teams**: **Unconstrained team count** — supports `< 6`, `= 6`, or `> 6` teams.
- **Auto-Generated Team Names**:
  - Team names are derived automatically from the assigned players' names — **no manual team name typing needed**.
  - Rule: take the **first 2 characters** of each member's name (first letter uppercase, second letter lowercase) and join with `&`.
  - Example: **Alice** + **Bob** → **`Al&Bo`**.
  - Partial/empty states: 1 player assigned → **`Al`**; 0 players assigned → **`Empty Team`**; single-letter name → **`A&Bo`**.
  - Full member names (e.g., `Alice & Bob`) remain visible as subtle sub-labels so pairs are always unambiguous even if two players share the same 2-letter prefix.
- **Rounds (Tab-Based)**:
  - Each round is represented as a **tab** (`R1`, `R2`, `R3`, …) plus a **`+ Add Round`** tab button.
  - **Unlimited rounds** can be added at any time.
  - When a round is added, **all unique team-pair matches are automatically prepopulated**:
    - Formula: $\frac{N \times (N - 1)}{2}$ matches for $N$ teams (e.g., 4 teams → 6 matches, 6 teams → 15 matches, 8 teams → 28 matches).
    - Pairings are grouped cleanly so matches are easy to scan and tap on both desktop and mobile (using circle-method ordering so teams don't cluster in consecutive rows).
    - If a new team is added *after* a round already exists, future rounds include it automatically; existing rounds show a lightweight one-click option (`+ Add missing pairings`) to append pairs for the new team without disturbing already-entered scores.
- **Match Scoring (2 Taps, Auto-Save, No Save Button)**:
  - Click/tap the **winning team** on any match row → inline quick-score picker (`3`, `2`, `1`) appears immediately.
  - Click/tap **`3`**, **`2`**, or **`1`** → **instantly saved to Firestore** (losing team automatically receives **`0`**).
  - Unplayed matches remain in `pending` state (excluded from wins/losses and contributing `0` to cumulative points).
  - Clicking an already-scored match lets you update the points (`3` ↔ `2` ↔ `1`), flip the winner (click the other team), or clear back to pending (`×` / `Clear`) — all auto-saved immediately.
- **Team Member Changes (Score Inheritance)**:
  - Teams themselves are persistent entities (`teamId`).
  - Team members (players) assigned to a team can be changed **at any time**, including mid-tournament.
  - When a member changes (e.g., replacing Bob with Leo), the auto-derived team name updates immediately (`Al&Bo` → `Al&Le`), and because all matches reference `teamId` (never `playerId`), **new team members automatically inherit all of that team's previous and future scores**.
- **Cumulative Results & Tie-Breaker Order**:
  - Total points = sum of all points earned across all completed matches in all rounds.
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
- **Mobile / Tablet**: Collapsible hamburger drawer sidebar with large, touch-friendly tap targets (`≥ 44px`).
- Three primary sections:
  1. **Players & Teams** — Manage players, add/edit/remove teams (any count), and assign/swap team members.
  2. **Rounds & Scores** — Round tabs (`R1`, `R2`, …, `+ Add Round`), prepopulated match pairs, 2-tap auto-save scoring.
  3. **Results** — Cumulative leaderboard, tie-breaker stats, round-by-round breakdown, export, and tournament reset.
- Subtle footer sync indicator (`Saved` / `Saving…` / `Offline`) plus team count & active round count.

---

### 3.2 Players & Teams Page

| ID | Requirement | Priority |
| :--- | :--- | :--- |
| FR-PT-1 | **Add Player**: Create a player by entering their name (trimmed, non-empty, press `Enter` to add quickly). Warn on duplicate names. | Must |
| FR-PT-2 | **Edit / Delete Player**: Inline rename a player (auto-saves on blur/`Enter`); delete unassigned players (or confirm unassigning if currently on a team). | Must |
| FR-PT-3 | **Add / Delete Teams (Unconstrained Count)**: Add **any number of teams** (`< 6`, `= 6`, or `> 6`). Each team has an auto-generated name from its members' first two initials (e.g., **`Al&Bo`**) and an optional color badge — no manual team naming required. Prevent deleting a team with recorded match history unless explicitly confirmed. | Must |
| FR-PT-4 | **Preassign & Swap Team Members**: Assign **2 players per team** via quick dropdown/selector. Allow changing/swapping members **at any time** mid-tournament (auto-saves immediately). | Must |
| FR-PT-5 | **Score Inheritance on Member Change**: Swapping a team's members keeps `teamId` intact so the new members automatically inherit all prior and future scores, wins, losses, and tie-breaker stats (and the auto-derived team name updates immediately, e.g., `Al&Bo` → `Al&Le`). | Must |
| FR-PT-6 | **Prevent Duplicate Assignment**: Picking a player already on another team cleanly moves them to the new team (or disables duplicates) so one player isn't on two teams at once. | Must |
| FR-PT-7 | **Live Label Sync**: Renaming a player or swapping team members updates the auto-generated `XX&YY` team names immediately across all round tabs and Results. | Must |

---

### 3.3 Rounds & Scores Page (Minimal Clicks & Zero Save Button)

| ID | Requirement | Priority |
| :--- | :--- | :--- |
| FR-SC-1 | **Round Tabs**: Display all rounds as clickable tabs (`R1`, `R2`, `R3`, …) with compact completion counts (e.g., `R1 12/15`, checkmark badge when complete), scrollable horizontally on mobile. | Must |
| FR-SC-2 | **`+ Add Round` Tab Button**: Clicking **`+ Add Round`** creates the next round immediately, switches to its tab, and **prepopulates all unique pairs of teams** ($\frac{N(N-1)}{2}$ matches) in one click. Requires at least 2 teams. | Must |
| FR-SC-3 | **Jump to Any Round Anytime**: Users can switch freely to any existing round tab (e.g., back to `R1` or forward to `R5`) to enter or update scores at any time. | Must |
| FR-SC-4 | **Click Winning Team → Pick Score (2 Taps)**: Each match displays two big clickable team buttons side by side (`[ Al&Bo ]  vs  [ Ca&Da ]`). Desktop shows full member names underneath; **mobile hides full names to save space** and shows only the compact `Al&Bo` label. Clicking a team highlights it as selected and opens inline point chips **`3` | `2` | `1`** directly on/under that match. | Must |
| FR-SC-5 | **Instant Auto-Save (No Save Button)**: Clicking **`3`**, **`2`**, or **`1`** immediately persists the outcome to Cloud Firestore (winner gets chosen points, loser automatically gets **`0`**) and closes the picker. **No Save / Submit button.** | Must |
| FR-SC-6 | **Fast Edit & Clear**: For a completed match, the winning team shows its point badge (e.g., `+3`) and the losing team shows `0`. Clicking the winning team lets you change `3`/`2`/`1` or tap **`Clear`** to reset to pending; clicking the losing team switches the winner and opens `3`/`2`/`1` — all auto-saved instantly. | Must |
| FR-SC-7 | **Compact Subtle Filters**: *(Should)* Optional pill filters above the match list: `All`, `Pending`, `Done`, plus a quick team dropdown to highlight/filter only one team's matches in that round. | Should |
| FR-SC-8 | **New Team After Round Exists**: If a new team is added after rounds were already created, future rounds include it automatically and existing rounds show a subtle one-click `+ Add pairings for [Team]` prompt. | Should |
| FR-SC-9 | **Delete Empty / Mistaken Round**: Small menu/icon option to delete a round (with confirmation if it contains scored matches). | Could |

#### Interaction Flow (Visual Reference)
```text
[ R1 (15/15 ✓) ]  [ R2 (4/15) ]  [ + Add Round ]

┌────────────────────────────────────────────────────┐
│  [ Al&Bo (Alice & Bob) ]   vs   [ Ca&Da (Carol…) ] │  ← Tap winning team
└────────────────────────────────────────────────────┘

After tapping "Al&Bo":
┌────────────────────────────────────────────────────┐
│  [ ★ Al&Bo ]  [ 3 ] [ 2 ] [ 1 ]      vs    Ca&Da   │  ← Tap 3, 2, or 1 (auto-saves!)
└────────────────────────────────────────────────────┘

After tapping "3" (auto-saved, no Save button):
┌────────────────────────────────────────────────────┐
│  [ ✓ Al&Bo  +3 ]             vs     [ Ca&Da  0 ]   │  ← Click either side to edit / Clear
└────────────────────────────────────────────────────┘
```

---

### 3.4 Results Page

| ID | Requirement | Priority |
| :--- | :--- | :--- |
| FR-RS-1 | **Cumulative Leaderboard**: Ranked table (mobile-friendly layout) showing Rank, Team Name & Current Player Pair, Matches Played, Wins, Losses, `3pt` / `2pt` / `1pt` Win Counts, and **Total Cumulative Points**. | Must |
| FR-RS-2 | **Confirmed Tie-Breaker Ranking**: Sort strictly by: (1) **Total Points** desc → (2) **3-pt wins** desc → (3) **2-pt wins** desc → (4) **Total wins** desc. Teams equal on all four share the same rank. | Must |
| FR-RS-3 | **Round-by-Round Breakdown**: Matrix showing points earned by each team across `R1`, `R2`, …, `Rn` plus the cumulative total column. | Must |
| FR-RS-4 | **Real-Time Multi-Device Sync**: Updates live across all open browsers/phones via Firestore `onSnapshot` listeners as soon as any score chip is tapped. | Must |
| FR-RS-5 | **Export Backup**: Download players, teams, rounds, matches, and standings as **CSV** or **JSON**. | Should |
| FR-RS-6 | **Reset Tournament**: Single-tournament reset button protected by confirmation modal (choose **Clear all scores (keep players & teams)** vs. **Full reset (clear everything)**). | Must |
| FR-RS-7 | **Visual Summary**: *(Optional nice-to-have)* Compact bar chart showing cumulative team points. | Could |

---

## 4. Non-Functional Requirements

- **Minimum Friction**: Adding a round = **1 tap**; scoring a match = **2 taps** (winning team → `3`/`2`/`1`); zero typing during play; no Save buttons anywhere in scoring.
- **Browser & Mobile Friendly**: Responsive layout across desktop (`≥ 1024px` persistent sidebar), tablet, and mobile (`360px+` collapsible drawer sidebar, scrollable round tabs, touch targets `≥ 44px`).
- **Persistence & Durability**: Zero data loss on refresh, browser close, or redeployment; persisted immediately in Google Cloud Firestore.
- **Real-Time Sync**: Live updates across multiple devices viewing or editing simultaneously.
- **Offline Tolerance**: Firestore IndexedDB persistence enabled so brief Wi-Fi drops queue writes locally and sync automatically when back online.
- **Cost**: Operates well within Google's **$0/month Spark free tier**.
- **Access Control Roadmap**:
  - **v1 (Current)**: Open read/write access (no login) for anyone with the app URL, paired with Firestore schema validation rules.
  - **Phase 2 (Planned)**: Add **Firebase Authentication (Google Sign-In)** with an organizer email allow-list so anyone can view results while only authorized users can edit.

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
  ├── name: string                        // e.g. "Card Tournament"
  ├── updatedAt: timestamp
  │
  ├── players/{playerId}
  │     ├── name: string
  │     ├── createdAt: timestamp
  │     └── updatedAt: timestamp
  │
  ├── teams/{teamId}                      // Any number of teams (no 6-team limit)
  │     ├── color: string                 // badge/accent color
  │     ├── playerIds: string[]           // 0..2 refs to players/{playerId} (editable anytime)
  │     ├── createdAt: timestamp
  │     └── updatedAt: timestamp
  │
  └── rounds/{roundId}                    // e.g. "1", "2", "3", ... (unlimited)
        ├── roundNumber: number           // 1, 2, 3, ...
        ├── createdAt: timestamp
        └── matches/{matchId}             // Deterministic ID: "{minTeamId}__{maxTeamId}"
              ├── teamAId: string         // Ref to teams/{teamId}
              ├── teamBId: string         // Ref to teams/{teamId}
              ├── order: number           // Display order (circle-method spread for readability)
              ├── winnerTeamId: string | null  // null = pending
              ├── winnerPoints: 1 | 2 | 3 | null // null = pending; loser always gets 0
              └── updatedAt: timestamp
```

> **Why this schema fits all requirements cleanly:**
> - **Auto-generated team names (`Al&Bo`)**: No stored duplicate `name` field to go stale — display name is computed live from the first 2 characters of each assigned player's name joined with `&`.
> - **Prepopulated pairs with zero duplicates**: Deterministic `matchId` (`{minTeamId}__{maxTeamId}`) guarantees every pair exists at most once per round and makes simultaneous edits safe.
> - **Unconstrained team count**: Works identically for 2, 4, 6, 8, or any number of teams.
> - **Unlimited rounds**: Subcollection `rounds/{roundId}` never approaches Firestore's 1 MiB document size limit.
> - **Instant 2-tap auto-save**: Tapping `3`/`2`/`1` updates a single match document (`winnerTeamId`, `winnerPoints`, `updatedAt`) with zero batching overhead.
> - **Automatic score inheritance**: Matches reference `teamAId` / `teamBId` / `winnerTeamId` (never `playerId`). Swapping members in `teams/{teamId}.playerIds` updates the `XX&YY` label automatically while preserving 100% of historical scores.
> - **Batch round creation**: Clicking `+ Add Round` creates the round doc and all $\binom{N}{2}$ prepopulated matches in a single atomic Firestore `writeBatch`.
> - **Future-proof for Phase 2 Auth**: Everything under `tournaments/default/**` makes locking down writes with Google Sign-In a small change to `firestore.rules`.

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
   - **v1 (Open Access with Schema Validation)**: Allow read/write under `tournaments/default/**` while validating required fields and ensuring `winnerPoints in [1, 2, 3]` (or `null` when pending) and `winnerTeamId in [teamAId, teamBId, null]`.
   - **Phase 2 (Google Sign-In Upgrade)**: Add Firebase Authentication (Google provider) and update write rules to:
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
| Team Count | **Unconstrained** — supports fewer than, equal to, or more than 6 teams |
| Team Naming | **Auto-generated from member initials** — first 2 chars of each player joined by `&` (e.g., Alice & Bob → **`Al&Bo`**) |
| Round Creation | **Tab-based** (`R1`, `R2`, …, `+ Add Round`) — 1 tap to add a new round |
| Match Population | **Auto-prepopulated pairs of teams** ($\frac{N(N-1)}{2}$ matches) when a round tab is added |
| Score Entry UX | **2 taps, zero Save button** — click winning team → tap `3`, `2`, or `1` → auto-saves immediately (loser gets `0`) |
| Access Control | **Open access for v1**; Google Sign-In + authorization added in **Phase 2** |
| Mid-Tournament Member Edits | Team stays the same; **members can change anytime** and **inherit all prior scores** |
| Tie-Breaker Order | `Total Points → 3-pt wins → 2-pt wins → Total wins` |
| Multiple Tournaments | **Single active tournament** for v1 (with Reset option) |
| Tech Stack & UX | **React + TypeScript + Vite + Tailwind CSS + Firebase Hosting + Cloud Firestore**, responsive for browser & mobile |

---

## 8. Approval & Implementation Plan

> **Status**: Updated per your latest UX feedback — ready to build once you approve.

Once approved, implementation will proceed in order:
1. Scaffold **React + TypeScript + Vite + Tailwind CSS** project with Firebase config and responsive sidebar shell (desktop sidebar + mobile drawer).
2. Implement Firestore data layer (`players`, `teams`, `rounds`, `matches`) with real-time `onSnapshot` subscriptions, offline persistence, atomic `writeBatch` round creation, and `firestore.rules` (plus `.env.example` and optional local persistence fallback if Firebase env vars aren't configured yet).
3. Build **Players & Teams** page (unlimited team creation, player CRUD, quick member assignment & mid-tournament swapping with automatic score inheritance, auto-save edits).
4. Build **Rounds & Scores** page (round tabs + `+ Add Round`, prepopulated team-pair matches using circle-method ordering for any $N$ teams, click winning team → inline `3`/`2`/`1` auto-save with **no Save button**, edit/clear, subtle status & team filters).
5. Build **Results** page (cumulative leaderboard with confirmed tie-breaker sorting, round-by-round matrix, CSV/JSON export, and protected Reset options).
6. Verify responsive layout (desktop & mobile), TypeScript typecheck, production build, and include Firebase Hosting deployment config (`firebase.json`, `firestore.rules`, setup `README.md`).
