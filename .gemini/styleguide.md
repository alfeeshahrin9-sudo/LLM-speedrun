# Gemini Code Assist Style Guide — LLM-speedrun

This repository implements an LLM from scratch. When reviewing pull requests, focus on
mathematical correctness, tensor safety, numerical stability, reproducibility, and clean
engineering.

## 1. Tensor Shapes, Devices & Dtypes
- Check tensor shape annotations and reshape/view/transpose operations for silent
  broadcasting bugs or unintended dimension swaps (`B`, `T`, `C`, `H`, `D`).
- Flag hard-coded devices (e.g., `.cuda()`) that break CPU/MPS portability; prefer
  passing `device` explicitly or deriving it from an existing tensor (`x.device`).
- Verify `dtype` consistency, especially around mixed precision (`bf16`/`fp16`) and
  embedding/index tensors (`torch.long` / `int64`).

## 2. Numerical Stability & Autoregressive Correctness
- **Causal Masking:** Verify that decoder self-attention strictly prevents attending to
  future tokens (including when KV caching is active) and that target labels are
  properly shifted by one token.
- **Scaling & Softmax:** Check that scaled dot-product attention scales by `1 / sqrt(d_k)`
  and uses stable masking values (e.g., `-inf` or `torch.finfo(dtype).min`) prior to
  softmax.
- **Normalization & Loss:** Watch for missing `eps` values in RMSNorm/LayerNorm, log of
  zero, or reductions that drop padding/ignore indices incorrectly.

## 3. Training Loop & Memory Hygiene
- Ensure gradients are cleared properly (`optimizer.zero_grad(set_to_none=True)`).
- Flag computation graph retention leaks, such as accumulating raw loss tensors across
  steps instead of calling `.item()` or `.detach()`.
- Ensure evaluation and generation paths run under `torch.inference_mode()` or
  `torch.no_grad()` and switch `model.eval()` / `model.train()` appropriately.
- Flag gradient accumulation bugs (e.g., forgetting to scale loss by accumulation steps
  or stepping the scheduler at the wrong cadence).

## 4. Reproducibility & Security
- Prefer explicit random seeds and serializable model/training configs over magic
  numbers scattered in training scripts.
- Flag unsafe checkpoint deserialization (e.g., `torch.load` without `weights_only=True`
  or untrusted `pickle.load`).
- Never allow hardcoded secrets, API keys, or machine-specific absolute paths.

## 5. Code Quality & Testing
- Keep modules small, readable, and well-typed (Python 3.10+ type hints).
- Require clear docstrings on public classes/functions documenting expected input/output
  tensor shapes.
- Suggest targeted unit tests for new layers, tokenizers, masks, and sampling logic.
- Avoid nitpicking formatting issues already enforced by `ruff`.
