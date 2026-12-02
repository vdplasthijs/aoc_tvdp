# Assumptions

| Assumption | Evidence | Could it change a result? |
|---|---|---|
| All third-party dependencies are numpy, tqdm, matplotlib, scipy, shapely | grep for `import`/`from` across all notebooks and `.py` files, 2026-12-02 | Only if a notebook imports a package dynamically or in a way grep missed. That would surface as an ImportError, not a wrong answer. |
| Old notebooks (Python 3.7/3.10) run on 3.14 | Not tested | Possibly, if they use removed stdlib APIs. Puzzle answers would not silently change. |
