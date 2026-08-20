# Product Faculty capstone companions

The 4D companion kits, in one place, so no project has to go back to Drive for
them again.

**Private, and it stays private.** These are Product Faculty's course materials.

## What is here

| Phase | Version | State |
|---|---|---|
| [`discovery-v0.2`](discovery-v0.2) | v0.2 | 7 of 8 files. `SYNTHETIC_DATA_STARTER.md` missing |
| [`design-v0.2`](design-v0.2) | v0.2 | 6 of 8. Three files recovered as pasted text |
| [`develop-v0.3`](develop-v0.3) | v0.3 | 11 files, provenance uncertain — see below |
| [`deploy-v0.3`](deploy-v0.3) | v0.3 | complete, from the original zip |

Folders carry the version so a later kit can sit beside an older one and a
project can say which it used.

## Provenance, honestly

**Deploy** came straight out of the original zip. Trustworthy.

**Discovery** was recovered from Drive through a text channel and every file was
checksum-verified before being written here. One file failed and is absent.

**Design** lost five files the same way, three times, in three different places.
`02_DESIGN.md` was recovered by pasting it as plain text — content complete,
formatting reconstructed.

**Develop** was copied from a working project folder rather than from a zip, so
these may have been edited. Replace them from the original zip when convenient.

## The gaps

Design still lacks `START_HERE.md`, `NORTHSTAR_HOME_EXAMPLE.md` and the setup
guides — none of them needed to run the phase. Develop is the real gap, and the
original zip is what fixes it.

Attach it to a chat message rather than linking it. A link means the file comes
back as encoded text and has to be retyped, which is exactly what lost the files
in the first place.

## Where each phase starts

Every kit has a `STUDENT_START_PROMPT.md`. That is the first thing to paste, not
the walkthrough. The Design prompt lives on the course page rather than in the
zip; it is recorded in `worth-eating-capstone/docs/design.md`.

## The two grills

Worth knowing these exist, because they are the sharpest things in the kits and
they are easy to miss.

**`discovery-v0.2/PROJECT_IDEA_GRILL.md`** — ten questions to break an idea
before committing to it, plus a Go / No-Go filter.

**`design-v0.2/AGENT_BLUEPRINT_GRILL.md`** — the same for a blueprint. Its
not-ready list is the useful half: *the role needs a paragraph · context is "the
data" with no file names · tools exist that no workflow step uses · memory is
"everything, to be helpful" · escalation is "the agent will know" · every eval
case would obviously pass.*
