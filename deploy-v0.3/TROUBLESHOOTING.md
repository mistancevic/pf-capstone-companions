# Troubleshooting — When Shipping Hiccups

The universal move stays the same: copy the error, paste it back, "fix this." This map covers the known failures so the companion fixes them fast.

## Installing gh (D03)

| Symptom | Fix |
|---|---|
| `brew: command not found` (Mac) | Skip brew. Download the official gh standalone binary (macOS arm64/amd64) from GitHub cli/cli releases into `deploy-companion/bin/`, use its full path. No admin rights needed. |
| `winget` missing / blocked (Windows) | Same standalone-binary path, Windows build. |
| Corporate machine blocks downloads | Use the browser-only fallback below — shipping still works without gh. |

## Connecting the account (D04)

| Symptom | Fix |
|---|---|
| Device code expired | Re-run login, get a fresh code, enter it faster — codes live ~15 minutes. |
| "authentication failed" loops | `gh auth logout` then login again; check the student approved the right account in the browser. |
| Student pasted a token/password into chat | Tell them to revoke it at github.com → Settings → Developer settings, then use the device flow. Never use a pasted credential. |

## Push and Pages (D05–D06)

| Symptom | Fix |
|---|---|
| Repo name taken | Append a suffix (`-capstone`), confirm with student. |
| Push rejected | Almost always auth or branch name — check `gh auth status`, ensure branch is `main`. |
| Pages API returns 404/409 | 409 = already enabled → use PUT instead of POST. 404 = check the repo is public and the token scope includes it; re-auth if needed. |
| Live URL shows 404 after enabling | Normal for 1–3 minutes while Pages builds. Poll. Past 10 minutes: confirm the file is named exactly `index.html` at repo root, branch main, path `/`. |
| Site loads but looks broken | Check the file pushed is the FINAL index.html (the one that passed Develop prompt 21). Re-upload, commit, wait for rebuild. |

## The one that stops everything

**A key in a pushed file.** Do not "fix it in the next commit" — the key lives in git history. Revoke the key at console.anthropic.com immediately, delete the repo, re-run the safety scan, recreate the repo clean. Five minutes, zero drama, but it must be done in that order.

## Browser-only fallback (no gh possible)

If a locked-down machine defeats the CLI entirely, ship the old-fashioned way — same result:

1. github.com → New repository → public → create.
2. "Uploading an existing file" → drag `index.html` (and data/policies if desired) → commit.
3. Settings → Pages → Deploy from a branch → main → root → Save.
4. Wait a minute → the URL appears. Continue at D07.
