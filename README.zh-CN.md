<h1 align="center">SCDG</h1>

<p align="center">
  <strong>Beyond Representational Similarity: Source-Conditioned Description-Length Gain<br>
  for Generative Plagiarism Detection and Candidate Source Reranking</strong>
</p>

<p align="center">
  Peijia Guo<sup>*</sup> · Wenxuan Xie<sup>*</sup> · ZiGuang Li<sup>*</sup> · Ming Li<br>
  <sup>*</sup> 同等贡献
</p>

<p align="center">
  <strong>AAAI 2027</strong> &nbsp;·&nbsp;
  <a href="https://arxiv.org/abs/2608.03859">arXiv</a> &nbsp;·&nbsp;
  <a href="https://arxiv.org/pdf/2608.03859">论文 PDF</a> &nbsp;·&nbsp;
  <a href="#datasets">数据集</a> &nbsp;·&nbsp;
  <a href="#citation">引用</a>
</p>

<p align="center">
  <a href="./README.md">English</a> &nbsp;|&nbsp; <strong>简体中文</strong>
</p>

> **代码发布进度**  
> 实验代码和复现说明将在本仓库发布。

## 方法简介

**SCDG**（Source-Conditioned Description-Length Gain）衡量候选来源 $S$ 能在多大程度上帮助语言模型预测目标文档 $P$。我们用同一个参数冻结的语言模型，对目标文档中的每个词元进行两次评分。第一次只使用该词元之前的内容，第二次额外提供候选来源。

$$
D_\theta(P \leftarrow S) = L_\theta^0(P) - L_\theta^S(P) = \log \frac{p_\theta(P \mid S)}{p_\theta(P)}
$$

增益为正，表示提供候选来源后，模型为目标文档赋予了更高的概率，所需的编码长度随之缩短。我们可以对全部目标词元的增益取平均，也可以只对增益最大的部分词元取平均。后一种方式有助于识别集中在少数段落中的内容复用。

- 在**文档对检测**中，将聚合后的增益与校准阈值比较，判断目标文档是否可能复用了候选来源的内容。
- 在**候选来源重排**中，将增益与初始检索分数结合，在保持候选集合不变的情况下重新排序。

<a name="datasets"></a>

## 数据集

| 数据集 | 论文中的用途 | 获取方式 |
| --- | --- | --- |
| PAN 2025 | 文档对级别的内容复用检测 | [Zenodo](https://zenodo.org/records/14969012) |
| PAN 2026 | 多来源检索与候选来源重排 | [Zenodo](https://zenodo.org/records/20590774) |
| Multi-News | 利用报道同一事件的文章对，评估主题重合对检测结果的影响 | [项目主页](https://github.com/Alex-Fabbri/Multi-News) |

请通过原始发布方获取数据，并遵守各数据集的访问要求和使用条款。

<a name="citation"></a>

## 引用

引用 [arXiv 预印本](https://arxiv.org/abs/2608.03859)时，可使用以下 BibTeX 记录。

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
