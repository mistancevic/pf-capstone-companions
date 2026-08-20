# 04 - Deploy Walkthrough

Goal: ship the prototype to a live public link, then turn the project into a launch story a decision-maker could trust — 7 Deploy PRD rows, a 4-minute video, three FINAL checks.

Deploy answers one question:

```text
Could this actually be used, responsibly, by real people — and can you show me?
```

## The Two Halves

**Half one is shipping (D01–D07).** The AI operates: safety scan, GitHub CLI install, device-flow auth, public repo, GitHub Pages. The student approves the public moments and clicks in the browser. Twenty minutes.

**Half two is thinking (D08–D10).** Nothing new gets built. The launch plan, the video, the final package. This half is where the grade lives.

## Deployment Does Not Mean Production

The live link is a published prototype, not a production system. The register that wins: "a capstone prototype, piloted under human review, live at this link." Overclaiming ("fully autonomous", "replaces the team", "99% accurate", "production-ready") is the only way to make a good project sound bad. Enforce the honest register everywhere.

## The Honest Link

The public URL shows the product — console, cases, labeled loop, first-load state. The agent runs with the visitor's own key (localStorage, set in the app's settings). For the demo and video, that visitor is the student, in their own browser. This is correct security design, and the student should be able to say so in one sentence.

## The Pilot Standard

Small, reversible, observed:

- **Small:** one named team or person, a narrow slice of cases, a fixed window. Northstar: two senior support associates, two weeks, standard returns and delivery only — no legal, no VIP, nothing over $500.
- **Reversible:** one switch pauses it; the manual process never stopped existing.
- **Observed:** every output reviewed at first. Autonomy is earned with evidence, never assumed.

Success defined before it starts — including the most honest metric: do the pilot users want to keep it?

## The Operating Model

Three named roles: the **operator** (runs it daily, watches the queue), the **escalation owner** (takes the hard cases, has authority to resolve them), the **decision owner** (the only person who changes prompts, policies, or scope). One person may wear two hats; a hat nobody wears is how pilots quietly die.

## Monitoring

Three families, one or two metrics each, thresholds that trigger action:

- **Quality:** approval rate (bar: ≥80%), share of drafts edited.
- **Value:** time per case (Northstar: ~8 min → under 2), voluntary continued use.
- **Risk:** hard zeros — unapproved sends, missed escalations. One breach pauses the pilot.

Plus drift defense: re-run the five eval cases monthly and after any model or policy change.

## Risk, Privacy, Rollback

Privacy: name what data enters, where it goes, who sees logs, what a leak would expose — and state plainly that the capstone is synthetic end to end; a real pilot would require a formal privacy review first. Rollback: pause → fall back → diagnose (logs + evals) → return smaller. Written on a calm Tuesday.

## The 7 Deploy PRD Rows

1. Go / no-go view — verdict with reasons; "no-go, until X" is respectable
2. Privacy & safety risks — the review, plus the synthetic-data sentence
3. Human operating model — three named roles, review gates
4. Quality monitoring — three families with thresholds
5. User feedback plan — buttons, check-ins, weekly eval samples
6. Pilot plan — small, reversible, observed, with numbers
7. Video outline — the four-minute story, link on screen at the end

Self-contained, no link-outs, honest. Template in `DEPLOY_PRD_TEMPLATE.md`.

## The Final Checks

1. **Final PRD check** — every grading-critical decision written in the sheet; zero required link-outs.
2. **Prototype check** — a reviewer can understand the working demo loop from the PRD and video alone.
3. **Video check** — four minutes; problem, demo, evidence, launch; clear, concise, persuasive.

## Final Message

When rows, checks, and links are done:

```text
Deploy is complete. Your product is live, your launch plan is written, and your final package is ready. Submit before the end of Week 8. Congratulations — you built an agent and shipped the story.
```
