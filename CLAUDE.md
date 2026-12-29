# CLAUDE.md

Jeopardy! study app: clues are loaded into PostgreSQL, grouped into study topics, played back as timed flashcards, and results are recorded per topic (and per clue, going forward) to show what to study. See `README.md` for the overview and `docs/` for plans.

## Layout

This folder is its own small git repo (README, `docs/`, this file). It contains four **separate** git repos, which its `.gitignore` excludes:

| Repo | What | GitHub name |
|------|------|-------------|
| `ClueStorer/` | Java 21 loader/scraper + Python pipeline (`pipeline/`); `db/migrations.sql` is the schema for all repos | ClueStorer |
| `ClueApi/` | Javalin REST API on port 7070 | ClueAPI (clone into `ClueApi/`) |
| `clue-study/` | React + Vite + D3 web app | clue-study |
| `clue-study-android/` | Kotlin + Compose offline Android app | clue-study-android |

- Commit in the repo the change belongs to. A change that spans repos is one commit per repo.
- Plans that span repos go in `docs/` here; repo-specific notes stay in that repo.
- `docs/ANDROID_APP_PLAN.md` is the source of truth for the Android work. A browser copy of it may exist as a claude.ai page; when the plan or a phase's status changes, update both.

**Keep these repos out of iCloud-synced folders** (`~/Documents`, `~/Desktop`). iCloud evicts file contents and makes conflict copies (`clues 2.db`), which caused hung builds, Gradle "Operation timed out" errors and broken APKs.

Where the project lives on each Mac:

| Mac | Path | Notes |
|-----|------|-------|
| Laptop | `~/Development/Trivia/JeopardyClueStudy` | `~/Documents` syncs to iCloud here, so keep the project out of it |
| Desktop (Mac mini) | `~/Documents/Development/Jeopardy/JeopardyClueStudy` | Holds the real `jeopardy` database. iCloud syncing of Documents is off here (checked 2026-12-28); if it's ever turned on, move the project to `~/Development` first |

## Commands

Environment for ClueStorer, ClueApi and the pipeline: `DB_URL`, `DB_USER`, `DB_PASSWORD`. The Java code expects `DB_URL` as a JDBC URL (`jdbc:postgresql://localhost:5432/jeopardy`); the older Python scripts expect `host/dbname` (`localhost/jeopardy`). `export_clue_pack.py` accepts either, or `--dsn "<libpq string>"`.

```bash
# ClueStorer / ClueApi
mvn test
mvn package

# After a dataset load: clean quotes, then sort new categories (details in ClueStorer/README.md)
psql -d jeopardy -f ClueStorer/db/clean_quotes.sql
ClueStorer/.venv/bin/python ClueStorer/pipeline/classify_topics.py --new   # review file only; apply_topics.py saves

# Clue pack for the Android app (writes ClueStorer/build/clue-pack/clues.db, git-ignored)
python ClueStorer/pipeline/export_clue_pack.py                   # real pack: Season 30+, with topics
python ClueStorer/pipeline/export_clue_pack.py --no-topics --dsn "dbname=<db>"   # temporary pack

# Web app
cd clue-study && npm run dev

# Android app (needs JDK 17+ and the Android SDK; the build copies the clue pack in)
cd clue-study-android
./gradlew testDebugUnitTest
./gradlew installDebug        # phone over USB; if it hangs: adb install -r app/build/outputs/apk/debug/app-debug.apk
```

Android build gotchas: opening the project in Android Studio needs Ladybug (2024.2) or newer (AGP 8.7). If a build hangs on Kotlin compilation, run `./gradlew --stop` and retry with `-Pkotlin.compiler.execution.strategy=in-process`.

## Rules that span repos

- **Rounds** are stored as `J`, `DJ`, `FJ` (not "Final Jeopardy!").
- **Timer:** 15 s per clue (≈10 s for the host to read + 5 s to respond); Final Jeopardy 40 s (reading + the show's 30 s). A timeout counts as exactly one miss.
- **Clue pack ↔ Room:** the tables written by `export_clue_pack.py` must match the Android entities in `clue-study-android/app/src/main/java/org/cluestudy/data/Entities.kt` exactly (names, types, NOT NULL, index). `PACK_FORMAT` in the script equals the Room database version. Change both sides together.
- **Temporary packs** (`--no-topics`, `meta.temporary = true`) have clue IDs that may not match the real database, so the app hides Tracking for them. Only the real pack, built from the database that ClueApi serves, may record results.
- **Results** on the phone live in `results.db`, separate from the clue pack, shaped for the `POST /api/stats/batch` sync (`client_uuid` makes retries safe). Its Room schema is exported to `clue-study-android/app/schemas/`; any change needs a migration, because uninstalling is the only other way to reset it and that deletes unsynced results.
- **Offline first:** gameplay must never depend on the network; the Android app uses it only to sync results.
- **Android signing:** both Macs must share the same `~/.android/debug.keystore`, or the phone refuses the update. Never uninstall the app to get around it: that deletes unsynced results.
- **Clue IDs** come from `clues_java.id`: TSV-loaded rows use `UUID.nameUUIDFromBytes(round|category|question|date)`, scraped rows a random UUID. Both are stable once stored.

- **Topics** are the 43 names in `ClueStorer/pipeline/topics.json`. Change them only through `apply_topics.py` (`--rename` moves past results). Don't run `normalize_categories.py` or `consolidate_topics.py`; they use old topic lists.
- **In `clues_java`, `answer` is the clue read out and `question` is the response**, as on the show.
- **Load first, clean quotes after:** TSV clue IDs are hashes of the raw text, so `clean_quotes.sql` runs after `TsvLoader`, never before.

## Known issues

Tracked in `README.md` under "Known gaps and ideas".
