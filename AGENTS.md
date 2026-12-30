# routerplus-pass-watcher

A tiny Python monitor for the RouterPlus $5 Pass availability page. Runs on
GitHub Actions every 5 minutes (`.github/workflows/watch.yml`), checks the
public page, and sends one ntfy push per reopening.

## How to work in this repo

- **Single file:** `watcher.py` (standard library only — no pip installs).
- **Run locally:** needs `NTFY_TOPIC` in the environment. It lives in the
git-ignored `.env` — load it quietly without printing it:
  `set -a; source .env; set +a; python3 watcher.py`. Never echo or commit its value.
- **No automated tests exist.** Verify by running the script against the live
  page and reading its `available=...: <reason>` line. If you change the parsing
  logic, test `inspect_availability()` with a saved HTML fixture in a scratch
  file and delete it afterwards.
- **State file:** `.watcher_state.json` holds `{"alerted": bool}`. The Actions
  workflow commits it back to the repo. Don't delete it or change its shape
  without updating the workflow.

## Behavior that must not change

- **Fail closed.** Only alert on positive evidence in the $5 Pass card (no
  pause notice + an active purchase label). If the page layout changes, report
  "could not confidently locate" and send nothing — never guess.
- **One alert per reopening.** Alert only on the false→true state transition;
  re-arm (set `alerted: false`) when the pass closes again.
- **Read-only.** Never sign in, click purchase controls, or touch user data.
- **Secrets stay out of the repo.** `NTFY_TOPIC` comes from the environment /
  GitHub secret. Never echo it or put it in code, logs, or commit messages.

## Scope

- Keep it stdlib-only and small. Don't add frameworks, dependencies, or a
  database for a one-page watcher.
- Don't change the 5-minute cron cadence unless asked.
