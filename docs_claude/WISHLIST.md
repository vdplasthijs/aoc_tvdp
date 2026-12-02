# Wishlist

- Point VS Code at `.venv` (`.vscode/settings.json` currently sets conda as the default env manager).
- Update the CI workflow (`.github/workflows`) to use `astral-sh/setup-uv` and `uv sync` instead of pip + Python 3.10.
- Update README (still says Python 3.10 / AOC 2023).
- Use a uv-managed Python (`uv python install 3.14`) instead of the conda-base interpreter, so the venv doesn't depend on conda.
