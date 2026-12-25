# Jeopardy Clue Study

A personal trivia training app ("Moneyball" trivia engine). It downloads Jeopardy! clues, stores them in PostgreSQL, plays them back as timed flashcards, and records results against study topics so it's clear what to study next.

This folder is its own small git repo, holding this README and the plans in `docs/` that span repos. It contains four separate git repos, which its `.gitignore` excludes:

| Repo | Stack | Role |
|------|-------|------|
| [`ClueStorer/`](https://github.com/joevandevusse/ClueStorer) | Java 21, Python | Loads and scrapes clues into Postgres; maps categories to study topics |
| [`ClueApi/`](https://github.com/joevandevusse/ClueAPI) | Java 21, Javalin | REST API over the database (port 7070) |
| [`clue-study/`](https://github.com/joevandevusse/clue-study) | React 19, TypeScript, Vite, D3 | Study UI: flashcards and the knowledge map |
| [`clue-study-android/`](https://github.com/joevandevusse/clue-study-android) | Kotlin, Jetpack Compose, Room | Offline Android study app (in progress; see `docs/ANDROID_APP_PLAN.md`) |

```
jwolle1 TSV / J! Archive ──► ClueStorer ──► PostgreSQL ◄── ClueApi ◄── clue-study (browser)
                                  │              ▲
                                  └─ pipeline/ ──┘  (Claude API → category_mappings)
```

## Docs

- [`docs/PLAN.md`](docs/PLAN.md): the four phases of the plan
- [`docs/PHASE4_KNOWLEDGE_MAP.md`](docs/PHASE4_KNOWLEDGE_MAP.md): the bubble chart design
- [`docs/ANDROID_APP_PLAN.md`](docs/ANDROID_APP_PLAN.md): plan for an offline Android study app (not started)

## 1. ClueStorer: getting the data in

- **`TsvLoader`** loads the [jwolle1/jeopardy_clue_dataset v41](https://github.com/jwolle1/jeopardy_clue_dataset/releases/tag/v41) (seasons 1–41, about 529k clues) into `clues_java`. Running it twice won't create duplicates, and it supports `--dry-run`.
- **`ClueStorage`** scrapes newer seasons from J! Archive with Jsoup (for example `ClueStorage 42`).
- **`pipeline/normalize_categories.py`** uses Claude Haiku to sort the ~56k Jeopardy category names into a short list of study topics, stored in `category_mappings` (`jeopardy_category → canonical_topic`). It started at 74 topics; `consolidate_topics.py` brought it to about 46.
- `pipeline/cluster_clues.py` is an earlier TF-IDF + K-Means experiment (table `cluster_assignments`). It was kept for reference but isn't used by the app.

ClueStorer also holds `db/migrations.sql` (the database schema used by all three repos) and `docs/IMPROVEMENTS.md` (its own cleanup backlog, all done).

## 2. ClueApi: the REST server

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/topics` | All study topics, sorted alphabetically |
| GET | `/api/clues?topic=&fromDate=` | 20 random clues; both filters are optional (no topic means all topics) |
| POST | `/api/stats` | Save a pass or fail: `{ "canonicalTopic": "...", "passed": true }` |
| GET | `/api/stats/bubble` | Per topic: clue count, average dollar value, attempt count and accuracy |

Tests (`mvn test`) run on an in-memory H2 database, so they don't need Postgres.

## 3. clue-study: the study app

- **TopicPicker:** choose a topic (or All Topics) and a starting season (default Season 30+). This screen also opens the Knowledge Map.
- **StudyMode:** timed flashcards: 15 seconds per clue (about 10 seconds for the host to read it plus 5 to respond), 30 for Final Jeopardy. You can pause, then mark each clue **Miss** or **Got it**; running out of time counts as a miss. Switch between **Practice** and **Tracking**; only Tracking saves results to `user_stats`.
- **BubbleChart (Knowledge Map):** a D3 bubble chart. Average dollar value is across, accuracy is up and down, and bubble size is clue count. Bubble colour shows accuracy: red below 40%, gold below 70%, green otherwise, and grey with a dashed outline means no data yet. Clicking a bubble starts a study session on that topic.

## Database

Local PostgreSQL. To create the tables, run `ClueStorer/db/migrations.sql`, then grant access to your app user (see the notes at the top of that file, including the `user_stats_id_seq` sequence grant).

| Table | Contents |
|-------|----------|
| `clues_java` | Raw clues (category, round, value, question, answer, game date, …) |
| `category_mappings` | Jeopardy category → study topic |
| `user_stats` | One row per graded clue: `canonical_topic`, `passed`, `recorded_at` |
| `cluster_assignments` | Output of the K-Means experiment (unused) |

## Running locally

All Java and Python pieces read the same environment variables:

```bash
export DB_URL=jdbc:postgresql://localhost:5432/jeopardy
export DB_USER=jeopardy_user
export DB_PASSWORD=yourpassword
export ANTHROPIC_API_KEY=...   # only for the pipeline scripts
```

**Load data** (one time):
```bash
cd ClueStorer && mvn package
java -cp target/ClueStorer-1.0-SNAPSHOT.jar org.storer.loader.TsvLoader \
  jeopardy_dataset_seasons_1-41/combined_season1-41.tsv
java -cp target/ClueStorer-1.0-SNAPSHOT.jar org.storer.ClueStorage 42   # optional: newer seasons
python pipeline/normalize_categories.py                                  # builds category_mappings
```

**Start the API:**
```bash
cd ClueApi && mvn package && java -jar target/ClueApi-1.0-SNAPSHOT.jar   # http://localhost:7070
```

**Start the UI:**
```bash
cd clue-study && npm install && npm run dev
```
The UI calls `http://localhost:7070` by default; set `VITE_API_URL` to change that.

## Known gaps and ideas

- **Results are saved by topic only.** `user_stats` stores no clue ID and no original Jeopardy category, so you can't see which clues or categories you miss, or avoid repeating clues you already know.
- **Older dollar values drag down the average.** The average value on the map mixes clues from before and after values doubled in November 2001, so topics with lots of old clues look less valuable.
- **Final Jeopardy gets 15 seconds on the web, not 30.** `StudyMode.tsx` gives the longer time only when `round === 'Final Jeopardy!'`, but rounds are stored as `J`, `DJ` and `FJ`. (Unless the desktop's data was relabelled after loading.)
- **A timed-out clue can be counted twice on the web.** When the timer runs out, `StudyMode.tsx` records a miss and reveals the answer, but still shows Miss / Got it, and grading records a second result. The Android app shows only "Next clue" after a timeout.
- **Failed saves go unnoticed.** `recordStat` in the UI doesn't check whether the save worked.
- **`clue-study/README.md` is still the default Vite template text.**
