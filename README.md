<p align="center"><img src="images/header.svg" alt="Tiny Transformer: a GPT-style language model from scratch" width="100%"></p>

<p align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white) ![License: MIT](https://img.shields.io/badge/License-MIT-3DA639?style=for-the-badge) [![nbviewer](https://img.shields.io/badge/view-notebook-E66581?style=for-the-badge&logo=jupyter&logoColor=white)](https://nbviewer.org/github/Aarion90/tiny-transformer-text-generation/blob/main/notebooks/tiny_transformer.ipynb)

</p>

<h3 align="center">Tiny Transformer: a GPT-style language model from scratch</h3>

A small decoder-only Transformer (the architecture behind GPT), written from scratch in PyTorch and trained character by character on Tiny Shakespeare to generate new text.

<table align="center"><tr>
<td align="center" width="25%"><h2>🧩<br>0.63M</h2><sub>parameters</sub></td>
<td align="center" width="25%"><h2>📉<br>1.63</h2><sub>validation loss</sub></td>
<td align="center" width="25%"><h2>⏱️<br>7.5 min</h2><sub>CPU training</sub></td>
<td align="center" width="25%"><h2>🔡<br>65</h2><sub>character vocabulary</sub></td>
</tr></table>

**Dataset:** Tiny Shakespeare (≈1.1M characters, from Andrej Karpathy's *char-rnn*). It is downloaded at run time and not redistributed here.

**Topics:** character tokenization · train/validation split · token & positional embeddings · scaled dot-product attention with a causal mask · multi-head attention · feed-forward blocks · residual connections & LayerNorm · AdamW with a one-cycle learning-rate schedule · cross-entropy & perplexity · sampling with temperature and top-k.

## 🏗️ Model & training
| | |
|---|---|
| Parameters | 627,009 |
| Vocabulary | 65 characters |
| Context window | 128 characters |
| Training | 2,000 iterations, 7.5 minutes on a laptop CPU |
| Validation loss | 4.37 at start → **1.632** (perplexity 5.11 per character) |
| Training loss | 1.441 |

<p align="center"><img src="images/loss_curve.png" alt="Loss curves" width="85%"></p>
## ✍️ Sample (prompt "ROMEO:", temperature 0.8, top-k 20)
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

## 💡 Key findings
- With under a million parameters and a few minutes of CPU training, the model learns spelling, punctuation, line breaks and the speaker-name format of a play, but not long-range meaning.
- Lower temperature and top-k give more coherent text; higher temperature gives more diverse but noisier text.
- Next steps: subword tokenization (BPE), a longer context, more layers on a GPU, and comparison with a pretrained model fine-tuned with Hugging Face.

## 🗂️ Repository structure
```
notebooks/tiny_transformer.ipynb  full implementation and analysis (executed, with outputs)
images/                           loss curves
results/tiny_gpt.pt               trained weights
results/metrics.json              metrics and a generated sample
data/raw/                         dataset is downloaded here at run time (git-ignored)
```

## ▶️ Run it

```bash
git clone https://github.com/Aarion90/tiny-transformer-text-generation.git
cd tiny-transformer-text-generation
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/tiny_transformer.ipynb
```

<p align="center"><img src="images/footer.svg" width="100%"></p>

<p align="center"><sub>Built while attending the <b>AI Engineering Bootcamp at Big Blue Data Academy</b> — an independent practice project on a public dataset.<br>
Made by <b>Angelos Stavrakoglou</b> · <a href="https://www.linkedin.com/in/angelos-stavrakoglou-768286411">LinkedIn</a> · <a href="https://github.com/Aarion90">more projects</a> · MIT License</sub></p>
