# Android App: Plan & Design

## Goal

A native Android app for **playing clues and recording results**, usable fully **offline** (planes, subways, no signal). Results recorded on the phone flow back into the same PostgreSQL `user_stats` data the web app uses, so the Knowledge Map stays accurate.

### In scope
- Topic and season selection (same choices as the web TopicPicker)
- Study mode: timed flashcards, reveal, Miss / Got it, pause, Practice vs Tracking, session score
- Storing results on the device
- Syncing results to ClueApi over home Wi-Fi

### Milestones
- **v0: play offline, no sync.** Clue pack, topic picker, study mode, results saved on the phone. No backend changes needed. It starts on a temporary clue pack with Tracking hidden, and switches to the real pack (from the desktop) before any results are recorded.
- **v1: sync.** Backend changes in ClueApi, then results sync to Postgres over home Wi-Fi.

v0 saves results in the same format v1 will sync. Nothing recorded in v0 is lost: the first sync in v1 uploads all of it.

### Out of scope (for now)
- Knowledge Map / bubble chart (stays in the web app)
- Scraping, loading or category normalization (stays in ClueStorer)
- Accounts, multiple users, Play Store release (it can be sideloaded)

---

## 1. Key decision: offline-first

The phone can't rely on reaching ClueApi, which runs on the desktop Mac at home (port 7070), where the real database lives. So:

| Concern | Approach |
|---------|----------|
| Clues | Bundled in the app as a prebuilt SQLite database (a "clue pack"), opened by Room with `createFromAsset` |
| Results | Written to a local Room table first, always |
| Sync (v1) | When the phone is on home Wi-Fi and can reach ClueApi on the desktop, unsynced results are sent in batches; the server ignores duplicates |
| Clue updates | Rebuild the clue pack and reinstall the app. A downloadable pack can come later. |

Rejected alternative: **calling ClueApi live** (what the web app does). It's simpler, but it doesn't work without a connection, which rules out planes.

---

## 2. System overview

```
            ClueStorer                         ClueApi (desktop)
  Postgres ──► export_clue_pack ──► clues.db    ▲  POST /api/stats/batch
                                      │         │  (v1, home Wi-Fi only)
                                      ▼         │
                         ┌──────────── Android app ────────────┐
                         │  assets/clues.db  ──► Room (read)    │
                         │  results table    ──► Room (write)   │
                         │  WorkManager SyncWorker ─────────────┼──►
                         └──────────────────────────────────────┘
```

---

## 3. Backend changes

The clue pack export (3c) is needed for v0. The ClueApi changes (3a, 3b) are only needed for v1 sync, but they also let the web app record results per clue, so they can land any time.

### 3a. Record results per clue, not just per topic
Done 2026-12-28. `user_stats` had only `canonical_topic`, `passed` and `recorded_at`; migration 6 in `db/migrations.sql` added:

```sql
-- Migration 6: per-clue results + idempotent sync
ALTER TABLE user_stats
  ADD COLUMN clue_id           VARCHAR,
  ADD COLUMN jeopardy_category VARCHAR,
  ADD COLUMN response_ms       INT,          -- time from clue shown to reveal/timeout
  ADD COLUMN source            VARCHAR NOT NULL DEFAULT 'web',  -- 'web' | 'android'
  ADD COLUMN client_uuid       UUID UNIQUE;  -- set by the client; makes sync retries safe

CREATE INDEX idx_user_stats_clue ON user_stats (clue_id);
```
The new columns are nullable (or have defaults), so the 445 older rows stay valid. `clue_id` has no foreign key on purpose: a dataset update can replace a clue under a new ID, and that must not delete old results or block a sync.

Clue IDs are already stable. `TsvLoader` makes them with `UUID.nameUUIDFromBytes(...)`, so they come out the same on every load. The scraper uses random UUIDs, but those never change once stored. A clue pack built from Postgres can therefore point back to the exact rows.

### 3b. ClueApi
Done 2026-12-28:
- `ClueDto`: add `id`, so the web app can start recording `clue_id` too.
- `StatEntry`: add optional `clueId`, `jeopardyCategory`, `responseMs`, `clientUuid`, `source`, `recordedAt`.
- **New `POST /api/stats/batch`**: takes `StatEntry[]` and inserts them with `ON CONFLICT DO NOTHING`, up to 500 at a time, all or nothing. If the clue is known, its current topic is saved instead of the one sent, since the phone's pack may be older than the last topic re-sort. Invalid data gets a 400; anything else that fails is worth retrying. It returns the list of accepted `clientUuid`s, and the phone marks only those as synced. It should accept `recordedAt` from the client, because results recorded on a plane are synced hours later.
- `GET /api/health`: a cheap check the phone can call to see whether the server is reachable.
- Bind to `0.0.0.0` (Javalin's default) so the phone can reach the desktop over home Wi-Fi.
- Tests: add H2 tests for the batch endpoint, covering a duplicate `clientUuid`, a mixed batch and a missing optional field.

### 3c. Clue pack export (ClueStorer) ✅ written
`pipeline/export_clue_pack.py` writes `clues.db` (SQLite), by default to `ClueStorer/build/clue-pack/clues.db`, which git ignores:

```sql
CREATE TABLE clues (
  id              TEXT NOT NULL PRIMARY KEY,
  question        TEXT NOT NULL, -- the response (hidden until the reveal)
  answer          TEXT NOT NULL, -- the clue that's read out (shown first)
  category        TEXT NOT NULL,
  canonical_topic TEXT NOT NULL,
  clue_value      TEXT,
  round           TEXT,          -- 'J', 'DJ' or 'FJ', as stored in clues_java
  game_date       TEXT
);
CREATE INDEX idx_clues_topic_date ON clues (canonical_topic, game_date);
CREATE TABLE meta (key TEXT NOT NULL PRIMARY KEY, value TEXT NOT NULL);
-- meta keys: pack_format, built_at, from_date, row_count, temporary
```
- **Default mode:** `clues_java JOIN category_mappings`, the same join the API uses. Clues whose category has no mapping are left out, and the summary says how many.
- **`--no-topics`:** reads `clues_java` only, gives every clue the topic `All topics`, and sets `temporary = true` in `meta`. Nothing is sent to Claude.
- **`--from-date`** defaults to `2013-09-09` (Season 30+). **`--dsn`** overrides the `DB_*` variables.
- It sets SQLite's `user_version` to the pack format (1). Room reads that as the database version and rejects a pack that doesn't match.
- The summary prints the file size, row count, rounds, clues per topic, and how long picking 20 random clues takes.

**Temporary pack (built 2026-12-24, on the laptop):** 4,615 clues from Season 41 (aired Sept 9 to Dec 23, 2024), 1.3 MB, random selection under 1 ms. It came from an early scrape on the laptop, so its clue IDs don't match the desktop's database. That's why Tracking stayed hidden until the real pack was in. The real pack has now replaced it.

**Real pack (built 2026-12-28, on the desktop):** default mode, Season 30+ (matching the web app's default): 173,496 clues aired Sept 16, 2013 to July 24, 2026, in 43 topics, none left out for lack of a topic; 51.4 MB. Its contents match the database exactly. Picking 20 random clues takes about 68 ms across all topics and 6 ms within the biggest topic, on the desktop.

---

## 4. Android app

### 4a. Tech stack
| Area | Choice |
|------|--------|
| Language / UI | Kotlin, Jetpack Compose, Material 3 |
| Architecture | One activity; each screen has a `ViewModel` that exposes `StateFlow`; Navigation Compose |
| Storage | Room (bundled clue pack + results table); SharedPreferences for the sync address |
| Networking (v1) | `HttpURLConnection` + kotlinx.serialization (two calls don't need Retrofit); only used for sync |
| Background sync (v1) | WorkManager (`CoroutineWorker`, requires an unmetered (Wi-Fi) network, exponential backoff) |
| Dependency injection | Wired by hand to start; add Hilt only if it starts to hurt |
| Min / target SDK | 26 / latest |

The app lives in its own repo in this folder: `clue-study-android/`. Toolchain: Android Gradle Plugin 8.7.3, Gradle 8.10.2, Kotlin 2.1.0 with KSP, Compose BOM 2024.12, Room 2.6.1, compile and target SDK 35. Opening it in Android Studio needs Ladybug (2024.2) or newer; command-line builds need only JDK 17+ and the SDK.

- At build time Gradle copies the clue pack from `../ClueStorer/build/clue-pack/clues.db` into the app's assets (override with `-PcluePack=...`). The pack is never committed.
- The on-device copy is named after a hash of the pack (`clues-<hash>.db`). Room copies an asset only when the file doesn't exist yet, so this is what makes a new pack replace the old one; older copies are deleted at startup.

### 4b. Local data model
```kotlin
// Read-only, from the asset pack. Room checks the bundled tables against these
// definitions exactly: snake_case column names and the index must match the export.
@Entity(tableName = "clues",
        indices = [Index(name = "idx_clues_topic_date", value = ["canonical_topic", "game_date"])])
data class ClueEntity(
  @PrimaryKey val id: String, val question: String, val answer: String,
  val category: String,
  @ColumnInfo(name = "canonical_topic") val canonicalTopic: String,
  @ColumnInfo(name = "clue_value") val clueValue: String?,
  val round: String?,
  @ColumnInfo(name = "game_date") val gameDate: String?)

@Entity(tableName = "meta") data class MetaEntity(@PrimaryKey val key: String, val value: String)

// Written by the app
@Entity(tableName = "results") data class ResultEntity(
  @PrimaryKey val clientUuid: String,   // UUID.randomUUID()
  val clueId: String, val canonicalTopic: String, val jeopardyCategory: String,
  val passed: Boolean, val responseMs: Int, val recordedAt: Long,
  val synced: Boolean = false)
```
Keep `results` in a **separate database file** from the clue pack. Then replacing the pack on an update can never wipe results that haven't synced yet.

When `meta.temporary` is `true`, the app hides the Practice / Tracking toggle and stays in Practice, so no results are recorded against clue IDs that won't match the desktop.

The `results` table has `clientUuid` and `synced` from v0, even though v0 never syncs, so v1 needs no database migration on the phone.

**Caution:** unsynced results live only on the phone. Installing a new build over the old one (as Android Studio does) keeps them; **uninstalling the app deletes them**.

**Random clue selection:** `ORDER BY RANDOM() LIMIT 20` over 173,496 rows takes about 68 ms on the desktop (a phone is slower). If it ever feels slow on the phone, choose random `rowid`s within the filtered range instead.

### 4c. Screens
1. **Topic picker:** list of topics (`SELECT DISTINCT canonical_topic`) plus All Topics, a season filter (the same `SEASON_OPTIONS` as the web), and a Start button. In v1, also show the number of unsynced results and when the last sync happened.
2. **Study mode** (matches the web `StudyMode.tsx`):
   - Countdown of 15 seconds (about 10 seconds for the host to read the clue plus 5 to respond), or 40 for Final Jeopardy (about 10 seconds to read the clue plus the show's 30). Final Jeopardy is the round `FJ`. Running out of time records a miss and reveals the answer.
   - Tap the card to reveal; then Miss / Got it buttons, or **swipe left / right**.
   - Pause / Resume, and a Practice / Tracking toggle (only Tracking writes results).
   - Session score (passes out of total, with the percentage coloured like the web).
   - Keep the screen on while studying; vibrate on timeout.
   - Keep the queue topped up from local Room: refill when fewer than 5 clues are left, as the web does.
3. **Settings (v1):** ClueApi address on the home network (for example `http://192.168.1.20:7070`), a **Sync now** button, and the clue pack version. v0 doesn't need this screen.

### 4d. Timer and grading logic
Put this in `StudyViewModel`, not in the composables, so it can be unit tested:
- Keep one `StudyState` (current clue, queue, revealed, secondsLeft, paused, tracking, score) in a `MutableStateFlow`.
- Run the timer as a coroutine `Job`; cancel it on reveal, pause, grade, or when the app goes to the background (pause automatically in `onStop`).
- Allow only one result per clue, the job the web's `autoFired` ref does.
- Time `responseMs` from when the clue appears, not counting pauses.

### 4e. Sync (v1, home Wi-Fi)
- `SyncWorker` reads up to 500 rows with `synced = false`, sends them to `POST /api/stats/batch`, and marks the returned `clientUuid`s as synced.
- It runs when the app opens, after each study session ends, from **Sync now**, and as a periodic job (every 6 hours, Wi-Fi required).
- Before sending, it calls `GET /api/health`. If the desktop isn't reachable (away from home, desktop asleep, ClueApi not running), it quietly tries again later. Nothing is lost, because the results stay on the phone.
- Home network setup:
  - Use the Mac's `.local` name if the phone can find it; otherwise reserve the desktop's IP address in the router (DHCP reservation), so the address saved in the app keeps working.
  - `ClueApi/scripts/install-service.sh` starts ClueApi at login.
  - Allow incoming connections to Java when macOS asks (System Settings → Network → Firewall, if the firewall is on).
  - Android blocks plain HTTP by default, and a `network_security_config` can't name an address typed in later. So the app allows plain HTTP but accepts only private-network addresses.
- Tailscale (to sync from anywhere) can be added later by changing the address in Settings; no code changes needed.

---

## 5. Implementation phases

### v0: play offline, no sync
| Phase | Work | Done when |
|-------|------|-----------|
| **1. Temporary clue pack** ✅ | `export_clue_pack.py`; temporary pack from the laptop's 4,615 Season 41 clues, no topics | `clues.db` opens in sqlite3 with the expected row count ✅ |
| **2. App skeleton** ✅ | Gradle project, Room with `createFromAsset`, topic picker (All Topics only for now) | App lists topics in airplane mode ✅ (checked on an emulator; the app has no internet permission) |
| **3. Study mode** ✅ | ViewModel timer and grading, flashcard UI, swipe, pause, Practice only while the pack is temporary, keep screen on | A full practice session works on your phone ✅ (Pixel 8, 2026-12-25; the app has no internet permission, so it's offline by design) |
| **4. Real clue pack** ✅ | Run the export on the desktop, replace the temporary pack, check the unmapped count (0) | Topics appear; Tracking appears and saves results to the local database ✅ (confirmed working on the phone, 2026-12-28, after fixing the card, which showed the response before the clue) |

### v1: sync to the desktop over home Wi-Fi
| Phase | Work | Done when |
|-------|------|-----------|
| **5. Backend prep** ✅ | Migration 6, `ClueDto.id`, `POST /api/stats/batch`, `/api/health`, H2 tests; web app sends `clueId` | Web app records per-clue results; batch endpoint passes its tests ✅ (2026-12-28) |
| **6. Sync** ✅ | Settings screen, sync client, SyncWorker, unsynced count, home network setup. | All tracked results show up in Postgres and the web Knowledge Map ✅ (Pixel 8, 2026-12-29: each tracked result arrived once) |
| **7. Polish** | ~~Haptics~~ ✅ (vibration on timeout, phase 3), ~~dark theme matching the web's gold-on-blue~~ ✅, ~~app icon~~ ✅ (2026-12-25: gold clue cards with a question mark, adaptive + themed), signed release APK | Installed on your phone and used on a real flight |

---

## 6. Testing
- **Android unit tests (v0):** `StudyViewModel` with `kotlinx-coroutines-test` and virtual time (a timeout records exactly one miss; pause freezes the countdown; grading moves to the next clue; the queue refills).
- **Room (v0):** in-memory DAO tests for random selection with filters and for the unsynced query.
- **ClueApi (v1):** H2 tests for the batch endpoint, including sending the same batch twice.
- **Manual (v1):** run a session in airplane mode, come back to home Wi-Fi, and check that the rows arrived and none were duplicated.

---

## 7. Decisions and open questions

### Decided
- **Clue pack:** Season 30+.
- **Timer:** keep 15 seconds per clue. It stands in for the host reading the clue (about 10 seconds) plus about 5 seconds to respond. **Final Jeopardy: 40 seconds**, the same reading time plus the show's 30-second think music. The 3-second figure in `PLAN.md` was the original idea, not the target.
- **Where results sync to:** the desktop Mac at home, which holds the real database and is usually on. Home Wi-Fi only; Tailscale can be added later by changing the address in Settings.
- **Temporary clue pack:** build and test the app on the laptop's 4,615 Season 41 clues, with no topics and no tracking. Replaced by the real pack on 2026-12-28.
- **v0 first:** build the app with no sync at all, then add sync in v1.

### Open
1. **Sync in the other direction:** should results recorded on the web be pulled down to the phone? Not needed for v1, but the spaced repetition enhancement below would need it to work across both.

---

## 8. Future enhancements

### Spaced repetition: skip known clues, repeat missed ones
Today every clue is picked at random, so clues you've already nailed keep coming back. Because results are saved per clue (on the phone from v0, and in Postgres from v1), clue selection can use your history:
- **Skip clues you know:** leave out clues answered correctly in the last few weeks.
- **Repeat clues you missed:** bring a missed clue back sooner, for example 1 day later, then 1 week, then 1 month, with each step reached by getting it right.

Rough design:
- A per-clue review state, derived from `results` (or kept in its own `clue_reviews` table): `clue_id`, last result, consecutive correct answers, `next_due_at`.
- Each session mixes clues that are due with new random clues (for example 30% due, 70% new), still filtered by topic and season.
- On the phone alone it can use only results recorded on the phone; to include web results it needs the open question above.
- Could apply to the web app too, since ClueApi will have per-clue results.

Do this after v1 is working.
