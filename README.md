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
- [`docs/ANDROID_APP_PLAN.md`](docs/ANDROID_APP_PLAN.md): plan for an offline Android study app (in progress: offline study with the real clues and topics works on the phone; ClueApi is ready for sync; next is the phone's side of it)

## 1. ClueStorer: getting the data in

- **`TsvLoader`** loads the [jwolle1/jeopardy_clue_dataset v42](https://github.com/jwolle1/jeopardy_clue_dataset/releases/tag/v42) (seasons 1–42, about 544k clues, up to July 24, 2026) into `clues_java`. Running it twice won't create duplicates, and it supports `--dry-run`.
- **`ClueStorage`** scrapes a season from J! Archive with Jsoup (for example `ClueStorage 43`). Scraped clues get random IDs, so they would be duplicated when a later dataset includes them; waiting for the next dataset is simpler.
- **`pipeline/classify_topics.py`** uses Claude Haiku to sort the ~58k Jeopardy categories into the 43 study topics in `pipeline/topics.json`, looking at sample clues as well as the name. **`pipeline/apply_topics.py`** saves the reviewed result in `category_mappings` (`jeopardy_category → canonical_topic`). In December 2026 they replaced `normalize_categories.py` and `consolidate_topics.py`, whose topics were often wrong; don't run those two.
- `pipeline/cluster_clues.py` is an earlier TF-IDF + K-Means experiment (table `cluster_assignments`). It was kept for reference but isn't used by the app.

ClueStorer also holds `db/migrations.sql` (the database schema used by all three repos) and `docs/IMPROVEMENTS.md` (its own cleanup backlog, all done).

## 2. ClueApi: the REST server

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/topics` | All study topics, sorted alphabetically |
| GET | `/api/clues?topic=&fromDate=` | 20 random clues; both filters are optional (no topic means all topics) |
| GET | `/api/health` | 200 when the API and database are up; the phone checks it before syncing |
| POST | `/api/stats` | Save a pass or fail: `{ "canonicalTopic": "...", "passed": true }`, plus optional clue details (`clueId`, `jeopardyCategory`, `responseMs`, …) |
| POST | `/api/stats/batch` | Save up to 500 results from the phone; sending the same ones again is safe |
| GET | `/api/stats/bubble` | Per topic: clue count, average dollar value, attempt count and accuracy |

Tests (`mvn test`) run on an in-memory H2 database, so they don't need Postgres.

## 3. clue-study: the study app

- **TopicPicker:** choose a topic (or All Topics) and a starting season (default Season 30+). This screen also opens the Knowledge Map.
- **StudyMode:** timed flashcards: 15 seconds per clue (about 10 seconds for the host to read it plus 5 to respond), 40 for Final Jeopardy (the same reading time plus the show's 30). You can pause, then mark each clue **Miss** or **Got it**; running out of time counts as a miss. Switch between **Practice** and **Tracking**; only Tracking saves results to `user_stats`.
- **BubbleChart (Knowledge Map):** a D3 bubble chart. Average dollar value is across, accuracy is up and down, and bubble size is clue count. Bubble colour shows accuracy: red below 40%, gold below 70%, green otherwise, and grey with a dashed outline means no data yet. Clicking a bubble starts a study session on that topic.

## Database

Local PostgreSQL. To create the tables, run `ClueStorer/db/migrations.sql`, then grant access to your app user (see the notes at the top of that file, including the `user_stats_id_seq` sequence grant).

| Table | Contents |
|-------|----------|
| `clues_java` | Raw clues (category, round, value, question, answer, game date, …) |
| `category_mappings` | Jeopardy category → study topic |
| `user_stats` | One row per graded clue: `canonical_topic`, `passed`, `recorded_at` and, since December 28, 2026, `clue_id`, `jeopardy_category`, `response_ms`, `source` and `client_uuid` |
| `cluster_assignments` | Output of the K-Means experiment (unused) |

## Running locally

All Java and Python pieces read the same environment variables:

```bash
export DB_URL=jdbc:postgresql://localhost:5432/jeopardy
export DB_USER=jeopardy_user
export DB_PASSWORD=yourpassword
```

The topic scripts are the exception: they use `--dsn` (default `dbname=jeopardy`), and `classify_topics.py` needs a Claude sign-in. Setup is in `ClueStorer/README.md`.

**Load data** (once, and again for each new dataset; back up the database first):
```bash
cd ClueStorer
mvn compile exec:java -Dexec.mainClass=org.storer.loader.TsvLoader \
  -Dexec.args="jeopardy_dataset_seasons_1-42/combined_season1-42.tsv"
psql -d jeopardy -f db/clean_quotes.sql                                   # always after loading, never before
.venv/bin/python pipeline/classify_topics.py --new                        # topics for new categories
.venv/bin/python pipeline/apply_topics.py build/topics/new.jsonl --apply  # after checking build/topics/new.csv
```

**Start the API:**
```bash
cd ClueApi && mvn compile exec:java -Dexec.mainClass=org.clueapi.ClueApi   # http://localhost:7070
```

**Start the UI:**
```bash
cd clue-study && npm install && npm run dev
```
The UI calls `http://localhost:7070` by default; set `VITE_API_URL` to change that.

## Known gaps and ideas

- **Per-clue results aren't used yet.** Results now record the clue, category and response time, but nothing shows which clues you miss or avoids repeating ones you know.
- **Old results have old topics.** The 445 results saved before the December 2026 topic re-sort can't be re-sorted, because they don't say which clue they were for. Many were under the wrong topic, especially Law & Criminal Justice.
- **Older dollar values drag down the average.** The average value on the map mixes clues from before and after values doubled in November 2001, so topics with lots of old clues look less valuable.
- **Failed saves go unnoticed.** `recordStat` in the UI doesn't check whether the save worked.
