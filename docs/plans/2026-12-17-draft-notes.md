# Draft notes for Lectures 4, 5, 7 and 8

Date: 2026-12-17

The repo has written notes for Lectures 1, 2, 3 and 6 only. This plan adds drafts for the other four lectures so the instructor can review them.

## Done first

- Added GitHub topics so the repo shows up in searches for robotics, soft robotics, topology optimization and related subjects.
- Tagged `v1.0` on the published state: eight decks, four sets of notes, six notebooks. The notes become v1.1 once they are reviewed and merged.

## Notes

- Four drafts written in parallel, one agent per lecture. Each draft is based on that lecture's deck text, with the existing notes as a model for style.
- Format: GitHub Markdown in `notes/`, e.g. `notes/04-topology-optimization.md`. The existing notes are LaTeX PDFs, but Markdown can be edited on GitHub and renders math there. The instructor can convert the drafts to the PDF style later.
- Each draft opens with a "Draft, not yet reviewed" warning.
- Standard derivations that the slides only name are filled in, for example SIMP, the adjoint, Hall–Petch, ZT and diamagnetic levitation. No numbers beyond the deck, and no claims about the textbook chapters.
- Lecture 8 stays at the deck's level of detail on defense topics.

## Review and merge

- After the agents finish: check the drafts for accuracy, consistency with the README answers, and that GitHub math renders.
- Commit on a `draft-notes` branch, not on `main`.
- Update the README's lecture table and repo tree to link the new notes when they are merged.
- Pushing the branch or merging waits for the owner, because the repo is public.
