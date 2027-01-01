# CLAUDE.md: Podcast_Fetcher

Read `README.md` (setup, operations), then `SPEC.md` (source of truth for behaviour and decisions).

- **This repo is public.** Never commit secrets, email addresses, personal details, transcripts or article text. Logs of
  Actions runs are public too.
- It runs only on GitHub Actions. Each run commits its state to `main` (`[skip ci]` commits), so `git pull` before editing and
  again before pushing. Never edit `state/` by hand.
- GitHub drops or delays scheduled runs. Keep the crons off :00 and :30, and keep `schedule.py` and the workflow in step. A missed
  digest is sent by the next `collect` run, so a late brief is not a bug by itself.
- A failed Claude call is usually the **subscription's weekly limit** (shared with interactive use) or an expired token, not a
  code bug. "Claude unavailable" must never be reported as a quiet day.
- Extraction stays on **Sonnet**: cheaper than Opus, and reliable enough not to get the facts wrong. Transcripts are not
  shortened to save quota.
- The Gmail token can only send. Do not ask for wider access.
- Before pushing: `pytest` and `mypy`, both clean.
