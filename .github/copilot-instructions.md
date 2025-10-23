# Copilot Instructions for weight-tracker-py

These instructions orient AI coding agents to the minimal weight-tracker-py Python project. The repo is small and currently only contains a `README.md`. Use the notes below when making changes or proposing new files.

1. Project overview
   - This repository currently only contains a top-level `README.md` and no source package. Expect that features will be added (CLI, web, or library). When implementing features, keep the project structure minimal and Pythonic (module per feature, tests in `tests/`, and packaging with `pyproject.toml` or `setup.cfg`).

2. When you add code
   - Use a `src/` layout for Python packages (e.g., `src/weight_tracker/__init__.py`) to avoid import ambiguities.
   - Add a `pyproject.toml` (PEP 621) if creating a package. Otherwise, add a `requirements.txt` for quick dependency lists.
   - Include a small runner script for manual testing (`tools/run.py` or `bin/weight-tracker`) when adding CLIs.

3. Tests and CI
   - Add pytest-based tests under `tests/` with simple fixtures. Keep tests fast and deterministic.
   - If adding CI, prefer GitHub Actions with a single workflow file under `.github/workflows/ci.yml` that runs linting and pytest on supported Python versions.

4. Conventions
   - Keep code formatting consistent with black and flake8/ruff. Add configuration files if introduced.
   - Prefer type hints for public functions and dataclasses for simple value objects.

5. PR and commit guidance for AI contributors
   - Make small commits with focused scope. Each PR should include tests and, if relevant, a README update.
   - When changing public APIs, include a short compatibility note in `README.md`.

6. Integration points and assumptions
   - No external services are present. If adding integrations (e.g., a database, web server, or cloud API), add environment-driven configs and clear mocking strategies for tests.

7. Files to reference
   - `README.md` — current repo entry point (very minimal). Update it when adding features.

8. If you need clarification
   - Ask the repository owner for intended direction (CLI, webapp, library). When in doubt, implement minimal, well-tested prototypes.

If you'd like, I can expand this into a more detailed agent guide that includes exact GitHub Action workflows, a starter `pyproject.toml`, and example test scaffolding; tell me which direction you prefer (CLI, web app, or library).