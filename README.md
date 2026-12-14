<h1 align="center">SCDG</h1>

<p align="center">
  <strong>Beyond Representational Similarity: Source-Conditioned Description-Length Gain<br>
  for Generative Plagiarism Detection and Candidate Source Reranking</strong>
</p>

<p align="center">
  Peijia Guo · Wenxuan Xie · ZiGuang Li · Ming Li
</p>

<p align="center">
  <strong>AAAI 2027</strong> &nbsp;·&nbsp;
  <a href="https://arxiv.org/abs/2608.03859">arXiv</a> &nbsp;·&nbsp;
  <a href="https://arxiv.org/pdf/2608.03859">论文 PDF</a> &nbsp;·&nbsp;
  <a href="#datasets">数据集</a> &nbsp;·&nbsp;
  <a href="#citation">引用</a>
</p>

## 方法简介

一篇文章经过大幅改写后，如何判断它是否仍然借用了某个来源的内容？

SCDG 使用同一个冻结的语言模型，对同一段目标文本打两次分。第一次只给出目标文本的前文，第二次再提供候选来源。两次预测所需的描述长度之差，衡量了这个来源为预测目标文本提供了多少额外信息。

论文将这一信号用于以下两项任务。

- **生成式抄袭检测**　给定待检测文档和候选来源，判断两者之间是否存在内容复用。
- **候选来源重排**　在检索系统返回的候选文档中，优先排列更可能被复用的来源。

> **代码发布进度**　实验代码与复现说明将在此仓库发布。

<a name="datasets"></a>

## 数据集

| 数据集 | 论文中的用途 | 获取方式 |
| --- | --- | --- |
| PAN 2025 | 文档对级别的内容复用检测 | [Zenodo](https://zenodo.org/records/14969012) |
| PAN 2026 | 多来源检索与候选来源重排 | [Zenodo](https://zenodo.org/records/20590774) |
| Multi-News | 评估报道相同事件时的误报风险 | [项目主页](https://github.com/Alex-Fabbri/Multi-News) |

本仓库仅提供原始数据集入口。请按各数据集的访问要求和使用条款获取数据。

<a name="citation"></a>

## 引用

如需引用论文，可使用以下 arXiv 版本的 BibTeX 记录。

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
