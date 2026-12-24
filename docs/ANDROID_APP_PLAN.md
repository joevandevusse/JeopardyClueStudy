# Android App: Plan & Design

## Goal

A native Android app for **playing clues and recording results**, usable fully **offline** (planes, subways, no signal). Results recorded on the phone flow back into the same PostgreSQL `user_stats` data the web app uses, so the Knowledge Map stays accurate.

### In scope
- Topic and season selection (same choices as the web TopicPicker)
- Study mode: timed flashcards, reveal, Miss / Got it, pause, Practice vs Tracking, session score
- Storing results on the device
- Syncing results to ClueApi when it's reachable

### Out of scope (for now)
- Knowledge Map / bubble chart (stays in the web app)
- Scraping, loading or category normalization (stays in ClueStorer)
- Accounts, multiple users, Play Store release (it can be sideloaded)

---

## 1. Key decision: offline-first

The phone can't rely on reaching ClueApi, which runs on the laptop at `localhost:7070`. So:

| Concern | Approach |
|---------|----------|
| Clues | Bundled in the app as a prebuilt SQLite database (a "clue pack"), opened by Room with `createFromAsset` |
| Results | Written to a local Room table first, always |
| Sync | When the phone can reach ClueApi (home Wi-Fi or Tailscale), unsynced results are sent in batches; the server ignores duplicates |
| Clue updates | Rebuild the clue pack and reinstall the app (v1). A downloadable pack can come later. |

Rejected alternative: **calling ClueApi live** (what the web app does). It's simpler, but it doesn't work without a connection, which rules out planes.

---

## 2. System overview

```
            ClueStorer                         ClueApi (laptop)
  Postgres ──► export_clue_pack ──► clues.db    ▲  POST /api/stats/batch
                                      │         │  (when reachable)
                                      ▼         │
                         ┌──────────── Android app ────────────┐
                         │  assets/clues.db  ──► Room (read)    │
                         │  results table    ──► Room (write)   │
                         │  WorkManager SyncWorker ─────────────┼──►
                         └──────────────────────────────────────┘
```

---

## 3. Backend changes (do these first; they help the web app too)

### 3a. Record results per clue, not just per topic
Today `user_stats` only has `canonical_topic`, `passed` and `recorded_at`. Add the following columns, as a new migration in `db/migrations.sql`:

```sql
-- Migration 6: per-clue results + idempotent sync
ALTER TABLE user_stats
  ADD COLUMN clue_id           VARCHAR REFERENCES clues_java(id),
  ADD COLUMN jeopardy_category VARCHAR,
  ADD COLUMN response_ms       INT,          -- time from clue shown to reveal/timeout
  ADD COLUMN source            VARCHAR NOT NULL DEFAULT 'web',  -- 'web' | 'android'
  ADD COLUMN client_uuid       UUID UNIQUE;  -- set by the client; makes sync retries safe

CREATE INDEX idx_user_stats_clue ON user_stats (clue_id);
```
The new columns are nullable (or have defaults), so the existing 425+ rows stay valid.

Clue IDs are already stable. `TsvLoader` makes them with `UUID.nameUUIDFromBytes(...)`, so they come out the same on every load. The scraper uses random UUIDs, but those never change once stored. A clue pack built from Postgres can therefore point back to the exact rows.

### 3b. ClueApi
- `ClueDto`: add `id`, so the web app can start recording `clue_id` too.
- `StatEntry`: add optional `clueId`, `jeopardyCategory`, `responseMs`, `clientUuid`, `source`, `recordedAt`.
- **New `POST /api/stats/batch`**: takes `StatEntry[]` and inserts them with `ON CONFLICT (client_uuid) DO NOTHING`. It returns the list of accepted `clientUuid`s, and the phone marks only those as synced. It should accept `recordedAt` from the client, because results recorded on a plane are synced hours later.
- `GET /api/health`: a cheap check the phone can call to see whether the server is reachable.
- Bind to `0.0.0.0` (Javalin's default) so the phone can reach the laptop over Wi-Fi.
- Tests: add H2 tests for the batch endpoint, covering a duplicate `clientUuid`, a mixed batch and a missing optional field.

### 3c. Clue pack export (ClueStorer)
Add a new script, `pipeline/export_clue_pack.py`, that writes `clues.db` (SQLite) with this schema:

```sql
CREATE TABLE clues (
  id                TEXT PRIMARY KEY,
  question          TEXT NOT NULL,
  answer            TEXT NOT NULL,
  category          TEXT NOT NULL,
  canonical_topic   TEXT NOT NULL,
  clue_value        TEXT,
  round             TEXT,
  game_date         TEXT
);
CREATE INDEX idx_clues_topic_date ON clues (canonical_topic, game_date);
CREATE TABLE meta (key TEXT PRIMARY KEY, value TEXT);  -- pack_version, built_at, from_date, row_count
```
- The data comes from `clues_java JOIN category_mappings`, the same query the API uses.
- Option `--from-date` (default `2013-09-09`, Season 30+) controls how much goes in.
- It writes the Room schema version into `meta`, so the app can reject a pack that doesn't match.

**Decision: ship Season 30+** (`--from-date 2013-09-09`), matching the web app's default. Estimated at about 40–45 MB for ~170k clues (all ~529k would be about 130 MB); confirm the real size after the first export. Bundling more seasons stays possible as a build option.

---

## 4. Android app

### 4a. Tech stack
| Area | Choice |
|------|--------|
| Language / UI | Kotlin, Jetpack Compose, Material 3 |
| Architecture | One activity; each screen has a `ViewModel` that exposes `StateFlow`; Navigation Compose |
| Storage | Room (bundled clue pack + results table); DataStore for settings |
| Networking | Retrofit + kotlinx.serialization (or Ktor client); only used for sync |
| Background sync | WorkManager (`CoroutineWorker`, requires a network connection, exponential backoff) |
| Dependency injection | Wired by hand to start; add Hilt only if it starts to hurt |
| Min / target SDK | 26 / latest |

The app goes in a new repo in this folder: `clue-study-android/`.

### 4b. Local data model
```kotlin
// Read-only, from the asset pack
@Entity(tableName = "clues") data class ClueEntity(
  @PrimaryKey val id: String, val question: String, val answer: String,
  val category: String, val canonicalTopic: String,
  val clueValue: String?, val round: String?, val gameDate: String?)

// Written by the app
@Entity(tableName = "results") data class ResultEntity(
  @PrimaryKey val clientUuid: String,   // UUID.randomUUID()
  val clueId: String, val canonicalTopic: String, val jeopardyCategory: String,
  val passed: Boolean, val responseMs: Int, val recordedAt: Long,
  val synced: Boolean = false)
```
Keep `results` in a **separate database file** from the clue pack. Then replacing the pack on an update can never wipe results that haven't synced yet.

**Random clue selection:** `ORDER BY RANDOM() LIMIT 20` over about 170k rows in SQLite is probably fine (tens of milliseconds), but measure it. If it's slow, choose random `rowid`s within the filtered range instead.

### 4c. Screens
1. **Topic picker:** list of topics (`SELECT DISTINCT canonical_topic`) plus All Topics, a season filter (the same `SEASON_OPTIONS` as the web), and a Start button. Show the number of unsynced results and when the last sync happened.
2. **Study mode** (matches the web `StudyMode.tsx`):
   - Countdown of 15 seconds (about 10 seconds for the host to read the clue plus 5 to respond), or 30 for Final Jeopardy. Running out of time records a miss and reveals the answer.
   - Tap the card to reveal; then Miss / Got it buttons, or **swipe left / right**.
   - Pause / Resume, and a Practice / Tracking toggle (only Tracking writes results).
   - Session score (passes out of total, with the percentage coloured like the web).
   - Keep the screen on while studying; vibrate on timeout.
   - Keep the queue topped up from local Room: refill when fewer than 5 clues are left, as the web does.
3. **Settings:** ClueApi base URL (for example `http://192.168.1.20:7070` or a Tailscale name), a **Sync now** button, and the clue pack version.

### 4d. Timer and grading logic
Put this in `StudyViewModel`, not in the composables, so it can be unit tested:
- Keep one `StudyState` (current clue, queue, revealed, secondsLeft, paused, tracking, score) in a `MutableStateFlow`.
- Run the timer as a coroutine `Job`; cancel it on reveal, pause, grade, or when the app goes to the background (pause automatically in `onStop`).
- Allow only one result per clue, the job the web's `autoFired` ref does.
- Time `responseMs` from when the clue appears, not counting pauses.

### 4e. Sync
- `SyncWorker` reads up to 500 rows with `synced = false`, sends them to `POST /api/stats/batch`, and marks the returned `clientUuid`s as synced.
- It runs when the app opens, after each study session ends, from **Sync now**, and as a periodic job (every 6 hours, network required).
- If the server can't be reached, it retries with backoff. Nothing is lost, because the results stay on the phone.
- Sending to a plain-HTTP LAN address needs a `network_security_config` that allows cleartext traffic to the configured host. Tailscale avoids exposing the API beyond your own devices.

---

## 5. Implementation phases

| Phase | Work | Done when |
|-------|------|-----------|
| **0. Backend prep** | Migration 6, `ClueDto.id`, `POST /api/stats/batch`, `/api/health`, H2 tests; web app sends `clueId` | Web app records per-clue results; batch endpoint passes its tests |
| **1. Clue pack** | `export_clue_pack.py`; check size and how fast random selection is | `clues.db` opens in the sqlite3 CLI with the expected row count |
| **2. App skeleton** | Gradle project, Room with `createFromAsset`, topic picker | App lists topics in airplane mode |
| **3. Study mode** | ViewModel timer and grading, flashcard UI, swipe, pause, Practice / Tracking | A full session works offline, with results in the local database |
| **4. Sync** | Settings screen, Retrofit client, SyncWorker, unsynced count | Offline results show up in Postgres and the web Knowledge Map after reconnecting |
| **5. Polish** | Haptics, keep screen on, dark theme matching the web's gold-on-blue, app icon, signed release APK | Installed on your phone and used on a real flight |

---

## 6. Testing
- **ClueApi:** H2 tests for the batch endpoint, including sending the same batch twice.
- **Android unit tests:** `StudyViewModel` with `kotlinx-coroutines-test` and virtual time (a timeout records exactly one miss; pause freezes the countdown; grading moves to the next clue; the queue refills).
- **Room:** in-memory DAO tests for random selection with filters and for the unsynced query.
- **Manual:** run a session in airplane mode, reconnect, and check that the rows arrived and none were duplicated.

---

## 7. Decisions and open questions

### Decided
- **Clue pack:** Season 30+.
- **Timer:** keep 15 seconds per clue (30 for Final Jeopardy). It stands in for the host reading the clue (about 10 seconds) plus about 5 seconds to respond. The 3-second figure in `PLAN.md` was the original idea, not the target.

### Open
1. **How does the phone reach the laptop to sync:** same Wi-Fi only, or Tailscale so it can sync from anywhere? (Under discussion.)
2. **Skip clues you already know:** now that results are stored per clue, the app could avoid showing clues you got right recently, and show clues you missed again sooner. Optional; easy to add after Phase 4.
3. **Sync in the other direction:** should results recorded on the web be pulled down to the phone, for example so skipping known clues works across both? Not needed for v1.
