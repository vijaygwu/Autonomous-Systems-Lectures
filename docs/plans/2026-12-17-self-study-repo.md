# Plan: SEAS 6520 self-study repository

**Date:** 2026-12-17
**Goal:** Turn the SEAS 6520 (Autonomous Systems & Robotics, Fall 2026) lecture materials into a self-study repository in the same form as `vijaygwu/Generative-AI-Lectures`, so students can work through the course at their own pace.

## Sources

- `~/Desktop/Autonomous-Systems/`: 8 lecture decks and 4 sets of lecture notes (Lectures 1, 2, 3, 6).
- `github.com/vijaygwu/robotics`: 7 Colab notebooks for Lectures 3–7. Two of them (`Topology_Optimization.ipynb` and `Topology_Optimization_as_AI_SEAS6520.ipynb`) differ only in their Colab badge link, so only one is kept.

## Layout (mirrors the reference repo)

```text
README.md            course page: goals, how to study, concept map, lecture table, lectures in depth,
                     notebooks, self-check questions, ethics, references, license
LICENSE.md           same terms as the reference repo
.gitignore           same as the reference repo
slides/NN-name.pdf   one deck per lecture, renamed consistently
notes/NN-name.pdf    written notes, where they exist (1, 2, 3, 6)
notebooks/NN-name.ipynb  hands-on labs (Lectures 3–7)
```

## Steps

1. Copy and rename the decks and notes.
2. Copy the notebooks. Point each Colab badge at the new repo path, and drop the GPU accelerator setting from the metadata: every notebook runs on CPU, and a GPU request fails on free Colab.
3. Run every notebook headless to confirm it executes from top to bottom.
4. Identify the textbook behind the chapter numbers on the decks, and verify each reference link before it goes in the README.
5. Write the README from the lecture content only (no invented material). The self-check questions come from the decks' own concept-check and discussion slides.
6. Commit locally. Creating the GitHub repo and pushing are outward-facing, so wait for the owner's go-ahead on the name and visibility.

## Known gaps (to report, not to paper over)

- Lectures 4, 5, 7 and 8 have no written notes.
- The Class 6 notes give the dark-diode equation as the photodiode output (the −I_ph photocurrent term is missing).
- Lecture 8 has no notebook; Lectures 1 and 2 have no notebook.
