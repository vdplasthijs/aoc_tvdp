# Decisions longlist

## 2026-12-02 — uv environment setup

### D1. Use uv with a `pyproject.toml` at repo root
- **Who:** user requested; Claude chose the layout.
- **What:** `uv init --bare` (only `pyproject.toml`, no sample `main.py`/README), the venv lives in `.venv/` at the repo root, and `uv.lock` is committed for reproducibility.
- **Why:** this is a notebook repo, not a package, so it needs no build backend or package layout.

### D2. Pin Python 3.14
- **Who:** Claude (not discussed).
- **What:** `.python-version` = `3.14`, `requires-python = ">=3.14"`.
- **Why:** the most recent notebook (`2026/day2/day2.ipynb`) ran on 3.14.7. Older notebooks record 3.7–3.12 (the README still says 3.10).
- **Note:** uv selected the existing interpreter at `/opt/miniconda3/bin/python3.14` (conda base) for the venv.

### D3. Dependencies taken from imports in the repo
- **Who:** Claude (not discussed).
- **What:** runtime: numpy, tqdm, matplotlib, scipy, shapely. Dev group: ipykernel (to run the notebooks in VS Code/Jupyter).
- **Why:** these are the only third-party modules imported across all `.ipynb`/`.py` files (searched with grep). Everything else is stdlib or local (`aoc_utils`, `machine`, `keypads`).

### D4. Leave `.vscode/settings.json` and CI workflow unchanged
- **Who:** Claude (not discussed).
- **Why:** these are outside the request. VS Code still defaults to conda as the env manager, and `.github/workflows` still uses pip + Python 3.10.
