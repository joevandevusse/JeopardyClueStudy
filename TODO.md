# TODO

Small tasks that span the repos. Bigger plans go in `docs/`; known bugs and ideas are in `README.md` under "Known gaps and ideas".

- [ ] **Copy the database backup to an external drive.** On the desktop Mac, copy `~/Documents/Development/Jeopardy/backups/` (first backup: `jeopardy-pre-v42-20261228-134156.dump`). Keep backups out of git: this repo is public.
- [ ] **Set up Time Machine on the desktop Mac.** It had no backup disk configured when checked on 2026-12-28. System Settings → General → Time Machine.
- [ ] **Fix the two type errors in `clue-study/src/components/StudyMode.tsx`** that make `npm run build` fail (`current` may be null). `npm run dev` isn't affected.
