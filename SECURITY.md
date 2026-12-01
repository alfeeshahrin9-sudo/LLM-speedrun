# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in this repository (such as unsafe checkpoint
deserialization, secret exposure, or dependency vulnerabilities), please **do not** open a
public issue.

Instead, report it privately via:
- GitHub Private Vulnerability Reporting (if enabled on the repository), or
- Email: `alfeeshahrin9@gmail.com`

Please include steps to reproduce, affected files, and any suggested mitigation.

## ML & Checkpoint Safety Practices

- Never commit API keys, credentials, or private datasets.
- Prefer safe serialization formats (`safetensors`) or `torch.load(..., weights_only=True)`
  over arbitrary `pickle` loading.
- Validate external datasets and untrusted model weights before loading or executing code.
