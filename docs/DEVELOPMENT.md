# Development Guide

## Prerequisites
- Python **3.10+**
- Git

## Local Setup

```bash
# Clone the repository
git clone https://github.com/alfeeshahrin9-sudo/LLM-speedrun.git
cd LLM-speedrun

# Create and activate a virtual environment
python -m venv .venv
# Windows (PowerShell):
.venv\Scripts\Activate.ps1
# macOS / Linux:
source .venv/bin/activate

# Install dev dependencies
pip install -e ".[dev]"
```

## Linting, Formatting & Tests

```bash
# Lint with ruff
ruff check .

# Format check
ruff format --check .

# Run test suite
pytest
```

## Git & Pull Request Workflow

Because `main` is protected, all changes should go through a feature branch and Pull Request:

```bash
git checkout main
git pull origin main
git checkout -b feat/your-change

# Make edits, run ruff & pytest, then commit
git add .
git commit -m "feat: add causal self-attention module"
git push -u origin feat/your-change
```

Open a Pull Request against `main` on GitHub.

## Gemini Code Assist Bot

This repository includes `.gemini/config.yaml` and `.gemini/styleguide.md` for
**Gemini Code Assist for GitHub** (`https://github.com/apps/gemini-code-assist`).

Once the GitHub App is installed on this repository, Gemini will automatically:
- Summarize newly opened pull requests
- Perform inline code reviews using the LLM-specific rules in `.gemini/styleguide.md`

You can also invoke Gemini manually in any PR comment:
- `/gemini review` — re-run a full code review on the latest commits
- `/gemini summary` — regenerate the pull request summary
- `/gemini help` — list available bot commands
