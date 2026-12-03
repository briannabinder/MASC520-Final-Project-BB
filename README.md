# Conditional Flow Matching for Probabilistic Inverse Problems

**MASC 520 Final Project** | Brianna Binder

This repository contains a compact PyTorch implementation of **conditional flow matching (CFM)** and a worked example  of a simple probabilistic inverse problem: recovering the distribution of $x$ given an observation $y$ where the joint distribution is a 2-D spiral distribution.

---

## Setup

Install the project dependencies using pip (Python 3.9 or newer):

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

---

## References

- A. Dasgupta, A. Fardisi, M. Aminy, B. Binder, B. Shaddy, S. Moazami, V. Mohan Ramu, A. Oberai. *Conditional flow matching for physics-based inverse problems with finite training data*, Computer Methods in Applied Mechanics and Engineering, Volume 464, Part B, 2027, 119562, ISSN 0045-7825. (https://doi.org/10.1016/j.cma.2026.119562)
- Y. Lipman, R. T. Chen, H. Ben-Hamu, M. Nickel, M. Le. *Flow matching for generative modeling*, arXiv preprint [arXiv:2210.02747](https://arxiv.org/abs/2210.02747) (2022).
- X. Liu, C. Gong, Q. Liu. *Flow straight and fast: Learning to generate and transfer data with rectified flow*, arXiv preprint [arXiv:2209.03003](https://arxiv.org/abs/2209.03003) (2022).
- M. S. Albergo, E. Vanden-Eijnden. *Building normalizing flows with stochastic interpolants*, arXiv preprint [arXiv:2209.15571](https://arxiv.org/abs/2209.15571) (2022).