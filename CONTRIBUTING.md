# Contributing to LLM-speedrun

Thanks for your interest in contributing to **LLM-speedrun**!

## Workflow

1. **Branch from `main`** — Direct pushes to `main` are blocked by branch protection.
   Use descriptive branch names:
   - `feat/<short-name>` — new model components, tokenizer, training or sampling features
   - `fix/<short-name>` — bug fixes (shape mismatches, numerical stability, causality, etc.)
   - `exp/<short-name>` — experiments and hyperparameter runs
   - `docs/<short-name>` — documentation updates
2. **Follow Code Standards**
   - Keep code clean, typed (Python 3.10+), and readable.
   - Follow the review standards in [`.gemini/styleguide.md`](.gemini/styleguide.md).
   - Run `ruff check .`, `ruff format --check .`, and `pytest` before pushing.
3. **Commit Messages**
   Use clear, imperative commit messages following [Conventional Commits](https://www.conventionalcommits.org/):
   - `feat: implement rotary positional embeddings`
   - `fix: enforce causal mask when using KV cache`
   - `docs: update architecture diagram`
   - `test: add gradient flow checks for transformer block`
4. **Open a Pull Request**
   - Fill out the Pull Request template completely.
   - Ensure CI checks pass.
   - Review feedback from **Gemini Code Assist** and resolve review threads before merging.
   - Comment `/gemini review` on the PR if you push follow-up changes and want a fresh review.

## What Not to Commit
- Large datasets, model checkpoints, or binary weights (`*.pt`, `*.safetensors`, `*.bin`, etc.)
- API keys, tokens, or `.env` files
- Local virtual environments or experiment log directories
