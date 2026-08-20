# The Ship Playbook — D00 to D10

Same rhythm as Develop: paste the prompt → Claude works → EXPECT / CHECK → next. Claude runs the technical steps; you click in the browser when asked. Errors: copy, paste back, "fix this."

---

## D00 — The gate

Paste `STUDENT_START_PROMPT.md` first. When asked, paste your 8 Develop PRD answers.

**EXPECT:** Companion confirms: index.html runs, eval verdicts recorded, improvement documented, limitations named.
**CHECK:** If anything is missing, it sends you back to finish Develop — that is correct behavior, not a bug.

## D01 — Pre-flight safety scan

```text
Run the pre-flight scan before anything touches GitHub. Search every file in this project for API keys or secrets (sk-ant, sk-, api_key, long random tokens) and anything that looks like real personal data. Report what you found and where. Nothing ships until this is clean.
```

**EXPECT:** "Scan clean" — or a named finding, removed, and a re-scan.
**CHECK:** Ask it to show the exact search it ran. Open index.html yourself, Ctrl-F "sk-" — zero hits.

## D02 — GitHub account

```text
Check if I am ready for GitHub. If I do not have an account, walk me through creating one at github.com/signup — then wait for me to confirm.
```

**EXPECT:** Two browser minutes if you need an account; skip if you have one.
**CHECK:** You can log in at github.com.

## D03 — Install the GitHub tool

```text
Install the GitHub CLI (gh) yourself. Try the package manager for my system first; if there is none, download the official standalone binary into deploy-companion/bin/ and use it from there. Tell me which way you did it and show me the version.
```

**EXPECT:** One plain sentence per step, ending with a version number.
**CHECK:** It never asked you to open a terminal or install anything by hand.

## D04 — Connect my account

```text
Connect my GitHub account using the browser device flow. Give me the one-time code and tell me exactly where to enter it. Never ask me for a password or token in this chat.
```

**EXPECT:** A code like `XXXX-XXXX` + instruction to open github.com/login/device, sign in, approve.
**CHECK:** Companion confirms "authenticated as <your-username>". If it ever asks for a password in chat — refuse; that is against its own rules.

## D05 — Create the repo and push

```text
Create a public repo named after my product (confirm the name with me first), add a .gitignore that excludes deploy-companion/, commit everything with the message "capstone prototype v1", and push. Before you push, say plainly that this makes my code public, and wait for my yes.
```

**EXPECT:** Name confirmation → public warning → your yes → push → repo URL.
**CHECK:** Open the repo in your browser: index.html and your data/policies are there; `deploy-companion/` is NOT; Ctrl-F "sk-" in index.html — zero hits.

## D06 — Turn on GitHub Pages

```text
Enable GitHub Pages on the repo, main branch, root folder — do it via the API yourself. Then wait for it to build and give me the live URL.
```

**EXPECT:** A minute or two of "building…" then: `https://<username>.github.io/<repo>/`
**CHECK:** Claude confirms the page returns success, not just "should work."

## D07 — Verify like a stranger

Open the URL in a **private/incognito window** and on your **phone**.

**EXPECT:** Your product's first-load state — the one-line explanation and the settings pointer. Not an error, not a blank page, and no agent runs (no key in that browser — correct).
**CHECK:** Add your key in settings in the private window → run one case → it works. That is the honest link, demonstrated. Screenshot the live site for your evidence set.

## D08 — The launch plan, grilled

```text
Now switch from operator to coach. Grill me on my launch plan, one question at a time, using deploy-companion/04_DEPLOY.md. Do not let me finish with an unscoped pilot, no named owner, missing metrics, an unenforced boundary, no rollback plan, or overclaiming language. Then help me write the 7 Deploy PRD rows from deploy-companion/DEPLOY_PRD_TEMPLATE.md — self-contained, honest, in my own words.
```

**EXPECT:** One question at a time; pushback on vague answers; 7 drafted rows at the end.
**CHECK:** Your pilot has names and numbers (who, how many, how long, which cases, what success means). Your go/no-go has reasons. Paste the rows into your PRD sheet.

## D09 — The video, rehearsed

```text
Build my 4-minute video outline: 0:30 intro, 1:00 problem and discovery, 1:00 live demo (happy path then the refusal), 1:00 evidence (eval scoreboard, improvement story, one honest limit), 0:30 launch plan ending with the live link on screen. Then make me pitch it out loud and critique me: where did I ramble, overclaim, or lose the story?
```

**EXPECT:** A beat-by-beat outline with your project's specifics, then a critique of your pitch.
**CHECK:** The demo minute includes the refusal moment. The last frame is your URL. Under 4 minutes when you say it aloud, timed.

## D10 — Final checks and submit

```text
Run me through the three FINAL checks from the PRD template, honestly. Then list exactly what I submit and where: the PRD sheet shared with faculty, the video uploaded, and my Masterfile row with both links — PRD and live URL.
```

**EXPECT:** Three verdicts with anything failing named and fixed; a submission checklist.
**CHECK:** Click both links on your Masterfile row yourself. Both open. Submitted before end of Week 8. Done — and proud.

---

## After D10

Nothing. You are finished. Put the link in your portfolio, your LinkedIn, your next interview. You built an agent and shipped the story.
