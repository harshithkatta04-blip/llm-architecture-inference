# LLM Architecture & Inference Lab

Calibo AI Academy · Phase 2 · Module 9 — LLM & Foundation Models

An educational Python notebook that implements fundamental components of transformer inference using small, inspectable numerical examples.

## Experiments

| Topic | Implementation |
|---|---|
| Tokenization | BERT pretrained tokenizer, token IDs, word vs. token counts |
| Next-token prediction | NumPy softmax, probability normalization and greedy selection |
| Temperature | Probability distributions at multiple temperature values |
| Sampling | Greedy, top-k and nucleus (top-p) decoding |
| Self-attention | Q/K/V matrices, scaled dot-product scores and causal mask |
| Numerical stability | Shifted softmax and probability-sum assertions |

The numerical results are shown in the original notebook. This lab demonstrates individual inference mechanics; it does not train a foundation model or benchmark a deployed LLM.

## Run locally

Install Python and the dependencies in `requirements.txt`, then open [the notebook](Harshith_LLM_TASK.ipynb) with Jupyter or Colab. Run the cells in order. The first tokenizer run requires access to the pretrained tokenizer files; no API key is required by the demonstrated experiments.

## Author

Harshith Katta — Calibo AI Academy
