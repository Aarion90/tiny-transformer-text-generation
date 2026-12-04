# Tiny Transformer: a GPT-style language model from scratch

A small decoder-only Transformer (the architecture behind GPT), written from scratch in PyTorch and trained character by character on Tiny Shakespeare to generate new text.

**Dataset:** Tiny Shakespeare (≈1.1M characters, from Andrej Karpathy's *char-rnn*). It is downloaded at run time and not redistributed here.

**Topics:** character tokenization · train/validation split · token & positional embeddings · scaled dot-product attention with a causal mask · multi-head attention · feed-forward blocks · residual connections & LayerNorm · AdamW with a one-cycle learning-rate schedule · cross-entropy & perplexity · sampling with temperature and top-k.

## Model & training
| | |
|---|---|
| Parameters | 627,009 |
| Vocabulary | 65 characters |
| Context window | 128 characters |
| Training | 2,000 iterations, 7.5 minutes on a laptop CPU |
| Validation loss | 4.37 at start → **1.632** (perplexity 5.11 per character) |
| Training loss | 1.441 |

![Loss curves](images/loss_curve.png)

## Sample (prompt "ROMEO:", temperature 0.8, top-k 20)
```
ROMEO:
No, catter her scents, follow they death.

Nurse:
We shall the many news.

GLOUCESTER:
Hence sad in the tree too fight: and oneeck,
We day stre and a long hangry will of the wearth:
One oppieral on of when you do plack, are treesent throof.
Did a this is awsin, some an that pleast.

DUKE VINCENTIO:
```

## Key findings
- With under a million parameters and a few minutes of CPU training, the model learns spelling, punctuation, line breaks and the speaker-name format of a play, but not long-range meaning.
- Lower temperature and top-k give more coherent text; higher temperature gives more diverse but noisier text.
- Next steps: subword tokenization (BPE), a longer context, more layers on a GPU, and comparison with a pretrained model fine-tuned with Hugging Face.

## Repository structure
```
notebooks/tiny_transformer.ipynb  full implementation and analysis (executed, with outputs)
images/                           loss curves
results/tiny_gpt.pt               trained weights
results/metrics.json              metrics and a generated sample
data/raw/                         dataset is downloaded here at run time (git-ignored)
```

## Run it

```bash
git clone https://github.com/Aarion90/tiny-transformer-text-generation.git
cd tiny-transformer-text-generation
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/tiny_transformer.ipynb
```

---
*Built while attending the AI Engineering Bootcamp at Big Blue Data Academy — an independent practice project on a public dataset.*
*Author: Angelos Stavrakoglou · [LinkedIn](https://www.linkedin.com/in/angelos-stavrakoglou-768286411) · [GitHub](https://github.com/Aarion90) · License: MIT*
