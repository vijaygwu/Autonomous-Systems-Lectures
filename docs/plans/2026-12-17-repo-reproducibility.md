# Repo reproducibility and cleanup

Date: 2026-12-17

The repo review gave it 7/10. Its weakest point was reproducibility: there was no requirements file and nothing re-ran the notebooks.

## Changes

1. Add `requirements.txt`, pinned to the versions all six notebooks were tested with. Colab already has these packages.
2. Add `.github/workflows/notebooks.yml`. It runs each notebook with nbconvert in a matrix job, one job per notebook, with Python 3.12 and CPU-only PyTorch. It runs on every push and pull request that touches the notebooks or requirements, monthly on a schedule, and on demand. It has read-only permissions, and the actions are pinned by commit SHA. Outputs go to a temporary directory, so the saved outputs are never changed.
3. Update `.gitignore`: add Python and venv entries, and keep the private-document patterns.
4. README: point local setup at `requirements.txt`, add a CI badge, and add the file to the repo tree.

## Verified

A clean Python 3.12 environment built only from `requirements.txt` ran all six notebooks with no errors. Run times were 3–171 s.

`docs/plans/` stays in the repo, following the commit-your-plans preference.

Commit locally only. Pushing still waits for the owner's go-ahead.
