# TODO

Small tasks that span the repos. Bigger plans go in `docs/`; known bugs and ideas are in `README.md` under "Known gaps and ideas".

- [ ] **Copy the database backup to an external drive.** On the desktop Mac, copy `~/Documents/Development/Jeopardy/backups/` (`jeopardy-pre-v42-20261228-134156.dump`, `jeopardy-pre-topics-20261228-171522.dump` and `user_stats-pre-migration6-20261228-180133.dump`). Keep backups out of git: this repo is public.
- [ ] **Set up Time Machine on the desktop Mac.** It had no backup disk configured when checked on 2026-12-28. System Settings → General → Time Machine.
- [ ] **Drop the topic re-sort's undo tables** once the new topics have proved themselves: `category_mappings_before_20261228_171559` and `user_stats_before_20261228_171559` in the `jeopardy` database.
