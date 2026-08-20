# Agentic AI Capstone Deploy Companion

Welcome to the final phase. **Watch the Deploy Field Guide deck first** — it explains the phase; this kit runs it.

This companion does two jobs:

```text
1. Ship your prototype to a live public link — GitHub + GitHub Pages, with Claude Code doing the technical work.
2. Turn your project into a launch story — the 7 Deploy PRD rows, the 4-minute video, and the final checks.
```

## Where This Folder Goes

**Extract this ZIP into your existing project folder** — the same folder you built in during Develop. It becomes a subfolder:

```text
your-project/
  index.html            ← your prototype (built in Develop)
  data/  policies/  ...
  deploy-companion/     ← THIS folder
```

Do not open a new workspace. Deploy runs in the same Claude Code session, same folder, as Develop.

## What You Need Before Starting

1. A finished Develop phase: `index.html` runs, five eval verdicts recorded, 8 Develop PRD rows written. The companion checks this at the gate.
2. A GitHub account (free). If you do not have one, the companion walks you through creating it — takes two minutes in the browser.
3. Nothing else. No terminal knowledge. Claude Code installs and runs the tools itself; you approve and click.

## What Happens, In Order

| Step | Prompts | What you get |
|---|---|---|
| Gate | D00 | Develop confirmed done. No launch story on an untested prototype. |
| Pre-flight | D01 | Safety scan: no API key anywhere in files, data confirmed synthetic. |
| Ship | D02–D06 | GitHub connected, repo pushed, GitHub Pages on — your live URL. |
| Prove | D07 | The link opens on a phone, in a private window — verified live. |
| Launch story | D08 | The 7 Deploy PRD rows, grilled one question at a time. |
| The video | D09 | Your 4-minute outline, rehearsed, with the link on screen. |
| Final | D10 | The three FINAL checks, links in the Masterfile, submit. |

The prompts live in `SHIP_PLAYBOOK.md`. Same rhythm as Develop: paste → Claude works → verify → next. Errors get pasted back.

## The Two Rules Of Shipping

1. **The key never ships.** Your API key lives in your browser's localStorage — the pre-flight scan proves the files are clean before anything goes public. If a key is ever found, shipping stops until it is removed.
2. **The link is honest.** The public URL shows your product; the agent runs for whoever brings their own key. That is correct security design — say it proudly in the video.

## Timebox

Week 7: ship the link (about 20 minutes, mostly waiting for GitHub) + the launch plan. Week 8: video and final package. **Week 8 is the mandatory deadline.**

## What Is In This Folder

```text
START_HERE.md              ← you are here
STUDENT_START_PROMPT.md    ← the first prompt you paste
CLAUDE_DEPLOY.md           ← instructions for the AI (do not edit)
04_DEPLOY.md               ← the phase walkthrough the AI follows
SHIP_PLAYBOOK.md           ← prompts D00–D10, each with verify steps
DEPLOY_PRD_TEMPLATE.md     ← the 7 PRD rows + 3 FINAL checks
NORTHSTAR_LAUNCH_EXAMPLE.md← what a finished launch plan looks like
TROUBLESHOOTING.md         ← when shipping hiccups
```
