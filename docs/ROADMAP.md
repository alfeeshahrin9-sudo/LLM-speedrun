# Roadmap — LLM-speedrun

Phased milestones for building, training, and evaluating an LLM from scratch.

## Phase 0: Repository & Engineering Foundation
- [x] Initialize repository structure, documentation, and templates
- [x] Configure Gemini Code Assist review rules (`.gemini/`)
- [x] Set up CI workflow (linting, config validation, test runner)
- [ ] Protect `main` branch and enable automated PR reviews

## Phase 1: Data Pipeline & Tokenization
- [ ] Select starter training corpus and define train/validation split
- [ ] Implement tokenizer (character-level baseline and/or byte-level BPE)
- [ ] Build memory-efficient batch sampler (`(x, y)` next-token pairs)
- [ ] Add unit tests verifying encode/decode round-trip and target shifting

## Phase 2: Core Transformer Model
- [ ] Define serializable `ModelConfig` dataclass
- [ ] Implement normalization layer (LayerNorm / RMSNorm)
- [ ] Implement causal self-attention with unit test proving no future-token leakage
- [ ] Implement feed-forward network (MLP / SwiGLU) and Transformer decoder block
- [ ] Assemble full autoregressive LM with forward pass and cross-entropy loss
- [ ] Verify initial loss matches `~ln(vocab_size)` and single-batch overfit succeeds

## Phase 3: Training & Evaluation Loop
- [ ] Implement AdamW optimizer with weight-decay parameter grouping
- [ ] Add cosine learning-rate schedule with linear warmup
- [ ] Support gradient clipping, gradient accumulation, and optional mixed precision
- [ ] Implement periodic validation loss / perplexity evaluation and safe checkpointing
- [ ] Log training curves and throughput metrics

## Phase 4: Inference & Sampling
- [ ] Implement greedy, temperature, top-k, and top-p (nucleus) sampling
- [ ] Add KV caching for fast autoregressive decoding
- [ ] Create CLI entrypoint for interactive text generation

## Phase 5: Polish & Documentation
- [ ] Fill out `README.md` with project overview, quickstart, and results
- [ ] Complete `docs/MODEL_CARD.md` with hyperparameters, compute budget, and metrics
- [ ] Tag `v0.1.0` release in `CHANGELOG.md`
