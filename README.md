# Sample Application for Demo 020-060

This is the sample Python application used with the **Simple CI/CD Pipeline** demo.

## Usage

Push this directory to a GitHub repository to use as the source for the CodePipeline
console walkthrough. You can do this automatically with `demo.sh`:

```bash
# Create a GitHub repo and push sample-app in one step
./demo.sh setup-repo
```

Or manually:

```bash
cd sample-app/
git init
git add .
git commit -m "Initial commit"
gh repo create 020-060-sample-app --public --source=. --push
```

## What's Included

| File | Purpose |
|------|---------|
| `buildspec.yml` | CodeBuild build specification (install, lint, test) |
| `requirements.txt` | Python dependencies (Flask, pytest, flake8) |
| `src/app.py` | Minimal Flask application with health-check endpoint |
| `tests/test_app.py` | Unit tests that run during the Build stage |

## Running Locally

```bash
pip install -r requirements.txt

# Run tests
python -m pytest tests/

# Run linting (same checks as buildspec pre_build phase)
python -m flake8 src/ --count --select=E9,F63,F7,F82 --show-source

# Start the app
python -m src.app
```
