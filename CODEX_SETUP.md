# Codex Cloud setup

## Environment
- Python 3.11
- Install declared dependencies with `python -m pip install -r requirements.txt`.
- Current `app.py` is empty; do not assume a runnable UI exists yet.

## Workflow
1. Read `AGENTS.md` and `data/DATASET_SPECIFICATION.md`.
2. Validate datasets before processing; avoid printing raw rows.
3. Add tests alongside implemented quality rules.
4. Run the Python quality workflow. It checks syntax and dependency consistency, not product functionality.
