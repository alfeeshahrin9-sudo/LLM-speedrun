## Summary
<!-- Describe what this PR changes and why. -->

## Type of Change
- [ ] New model / tokenizer / training feature (`feat`)
- [ ] Bug fix (`fix`)
- [ ] Experiment / hyperparameter tuning (`exp`)
- [ ] Refactor / performance improvement (`refactor` / `perf`)
- [ ] Documentation / config (`docs` / `chore`)

## Math, Shapes & Correctness Checks (if applicable)
- [ ] Tensor shapes verified (`B`, `T`, `C`, `H`, `D`, `V`)
- [ ] Causal masking / no future-token leakage verified
- [ ] Numerical stability checked (scaling, eps, dtype/mixed precision)
- [ ] Device portability checked (no hardcoded `.cuda()`)

## Verification
<!-- Describe tests, sanity checks, or training runs performed. -->
- [ ] `ruff check .` passed
- [ ] `ruff format --check .` passed
- [ ] `pytest` passed

## Review Checklist
- [ ] Reviewed automated feedback from Gemini Code Assist (or ran `/gemini review`)
- [ ] Updated relevant documentation in `docs/` if architecture or behavior changed
- [ ] No large weights, datasets, or secrets committed
