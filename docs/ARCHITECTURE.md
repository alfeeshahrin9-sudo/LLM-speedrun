# Architecture Blueprint — LLM-speedrun

This document outlines the planned architecture, tensor conventions, and module boundaries
for building an autoregressive Large Language Model (LLM) from scratch.

## High-Level Pipeline

```text
Raw Text
  │
  ▼
Tokenizer (Character / BPE) ──► Token IDs [B, T]
  │
  ▼
Token Embeddings (+ Positional Encoding / RoPE) ──► Hidden States [B, T, C]
  │
  ▼
N × Transformer Decoder Block
  ├── Pre-Norm (RMSNorm / LayerNorm)
  ├── Causal Self-Attention (MHA / GQA) + Residual
  ├── Pre-Norm (RMSNorm / LayerNorm)
  └── Feed-Forward Network (MLP / SwiGLU) + Residual
  │
  ▼
Final Norm ──► LM Head Linear Projection ──► Logits [B, T, V]
  │
  ├── Training: Cross-Entropy Loss against shifted targets [B, T]
  └── Inference: Sampling (Greedy / Temperature / Top-k / Top-p) + KV Cache
```

## Tensor Shape Conventions

Use consistent single-letter annotations across docstrings and comments:

| Symbol | Meaning |
| --- | --- |
| `B` | Batch size |
| `T` | Sequence length (number of tokens) |
| `C` | Model embedding dimension (`d_model`) |
| `H` | Number of attention heads (`n_heads`) |
| `D` | Per-head dimension (`C // H`) |
| `V` | Vocabulary size (`vocab_size`) |

## Planned Directory Layout

```text
.
├── docs/                 # Architecture, roadmap, development guide, model card, ADRs
├── configs/              # Model and training hyperparameter configs (YAML/TOML/JSON)
├── src/
│   └── llm_speedrun/
│       ├── tokenizer/    # Vocabulary, BPE / char tokenizer, encode/decode
│       ├── data/         # Dataset loading, chunking, batching
│       ├── model/        # Attention, FFN, norms, RoPE, Transformer blocks, LM head
│       ├── training/     # Training loop, optimizer, LR schedule, checkpointing, eval
│       └── inference/    # Sampling strategies, KV cache, CLI generation
└── tests/                # Unit tests for shapes, causality, gradients, and sampling
```

## Key Design Decisions

Update this table as implementation choices are finalized (record rationale in `docs/ADR/`):

| Component | Options Considered | Chosen | Notes |
| --- | --- | --- | --- |
| Tokenizer | Char-level, Byte-level BPE | *TBD* | Start simple; upgrade to BPE as needed |
| Normalization | LayerNorm, RMSNorm | *TBD* | Pre-norm preferred for training stability |
| Positional Encoding | Learned absolute, Sinusoidal, RoPE | *TBD* | RoPE generalizes well across context lengths |
| Attention | Multi-Head (MHA), Grouped-Query (GQA) | *TBD* | Causal mask strictly enforced |
| FFN Activation | GELU, SwiGLU | *TBD* | SwiGLU uses gated projection |
| Weight Tying | Tied vs. untied embedding & LM head | *TBD* | Reduces parameter count on small models |
