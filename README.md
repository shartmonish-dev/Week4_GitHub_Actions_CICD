# Week 4 — Automated Deployment Using GitHub Actions

A small Flask application with Docker and a GitHub Actions CI pipeline.

## What this project does

- Runs a Flask web application.
- Tests the `/` and `/health` endpoints with pytest.
- Runs tests automatically on pushes and pull requests to `main`.
- Builds a Docker image after tests pass.
- Keeps repository permissions read-only for this workflow.

## Run locally

Requirements: Python 3.12+ and Docker Desktop (for Docker steps).

### Run with Python

```bash
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS/Linux:
# source .venv/bin/activate

pip install -r requirements.txt -r requirements-dev.txt
pytest -v
python app.py
```

Open http://localhost:5000 and http://localhost:5000/health.

### Run with Docker

```bash
docker build -t week4-cicd-app .
docker run --rm -p 5000:5000 week4-cicd-app
```

Or use Docker Compose:

```bash
docker compose up --build
```

Open http://localhost:5000. Stop with `Ctrl+C` (or `docker compose down`).

## GitHub Actions workflow

Workflow file: `.github/workflows/ci-cd.yml`

1. GitHub Actions checks out the repository.
2. It installs Python dependencies.
3. It runs pytest.
4. Only if tests pass, it builds the Docker image.

Check **GitHub → repository → Actions → CI - Build and Test** to review run status and logs.

## Repository secrets and credentials

This workflow does not need credentials because it only tests code and builds an image locally.
Do not create or commit passwords, access tokens, `.env` files, or cloud credentials.
If a future deployment step needs a credential, add it under **Settings → Secrets and variables → Actions**
and reference it as `${{ secrets.SECRET_NAME }}`. Never print secrets in logs.

## Suggested submission checklist

- [ ] Push the project to your own GitHub repository.
- [ ] Confirm the GitHub Actions workflow has a green successful run.
- [ ] Confirm no secrets or credentials are committed.
- [ ] Add a screenshot of the successful Actions run to your project documentation if required.
- [ ] Add your GitHub repository URL and LinkedIn post URL to the internship submission form.

## Note

This is a CI pipeline that validates the app and builds a Docker image. It does not publish
the image or deploy to a hosting provider; those steps require a registry/hosting account
and should only be added if your internship instructions require them.
