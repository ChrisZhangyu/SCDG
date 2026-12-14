<h1 align="center">SCDG</h1>

<p align="center">
  <strong>Beyond Representational Similarity: Source-Conditioned Description-Length Gain<br>
  for Generative Plagiarism Detection and Candidate Source Reranking</strong>
</p>

<p align="center">
  Peijia Guo<sup>*</sup> · Wenxuan Xie<sup>*</sup> · ZiGuang Li<sup>*</sup> · Ming Li<br>
  <sup>*</sup> Equal contribution
</p>

<p align="center">
  <strong>AAAI 2027</strong> &nbsp;·&nbsp;
  <a href="https://arxiv.org/abs/2608.03859">arXiv</a> &nbsp;·&nbsp;
  <a href="https://arxiv.org/pdf/2608.03859">Paper (PDF)</a> &nbsp;·&nbsp;
  <a href="#datasets">Datasets</a> &nbsp;·&nbsp;
  <a href="#citation">Citation</a>
</p>

<p align="center">
  <strong>English</strong> &nbsp;|&nbsp; <a href="./README.zh-CN.md">简体中文</a>
</p>

> **Code availability**  
> The implementation and instructions for reproducing the experiments will be released in this repository.

## Overview

**Source-Conditioned Description-Length Gain (SCDG)** measures how much a candidate source $S$ helps a language model predict a target document $P$. We use the same frozen model to score identical target tokens twice, first with only the preceding target tokens as context and then with the source as additional context.

$$
D_\theta(P \leftarrow S) = L_\theta^0(P) - L_\theta^S(P) = \log \frac{p_\theta(P \mid S)}{p_\theta(P)}
$$

A positive gain means the model assigns a higher probability to the target when the source is available. We average the gains over either all target tokens or the tokens with the largest gains. The latter helps identify reuse concentrated in short passages.

- For **pairwise detection**, we compare the aggregate gain with a calibrated threshold to flag potential source reuse.
- For **candidate source reranking**, we combine the gain with the initial retrieval score to reorder a fixed set of candidates.

## Datasets

| Dataset | Role in the paper | Access |
| --- | --- | --- |
| PAN 2025 | Pairwise detection of source reuse | [Zenodo](https://zenodo.org/records/14969012) |
| PAN 2026 | Multi-source retrieval and candidate reranking | [Zenodo](https://zenodo.org/records/20590774) |
| Multi-News | Testing sensitivity to topical overlap using articles about the same event | [Project page](https://github.com/Alex-Fabbri/Multi-News) |

Please obtain the datasets from their original providers and follow their access requirements and terms of use.

## Citation

To cite the [arXiv preprint](https://arxiv.org/abs/2608.03859), use the following BibTeX entry.

```bibtex
@misc{guo2026scdg,
  title         = {Beyond Representational Similarity: Source-Conditioned Description-Length Gain for Generative Plagiarism Detection and Candidate Source Reranking},
  author        = {Peijia Guo and Wenxuan Xie and ZiGuang Li and Ming Li},
  year          = {2026},
  eprint        = {2608.03859},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CL},
  url           = {https://arxiv.org/abs/2608.03859}
}
```
