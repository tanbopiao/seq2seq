[![CircleCI](https://circleci.com/gh/google/seq2seq.svg?style=svg)](https://circleci.com/gh/google/seq2seq)

---

**[READ THE DOCUMENTATION](https://google.github.io/seq2seq)**

**[CONTRIBUTING](https://google.github.io/seq2seq/contributing/)**

---

A general-purpose encoder-decoder framework for Tensorflow that can be used for Machine Translation, Text Summarization, Conversational Modeling, Image Captioning, and more.

![Translation Model](https://3.bp.blogspot.com/-3Pbj_dvt0Vo/V-qe-Nl6P5I/AAAAAAAABQc/z0_6WtVWtvARtMk0i9_AtLeyyGyV6AI4wCLcB/s1600/nmt-model-fast.gif)

---

The official code used for the [Massive Exploration of Neural Machine Translation Architectures](https://arxiv.org/abs/1703.03906) paper.

If you use this code for academic purposes, please cite it as:

```
@ARTICLE{Britz:2017,
  author          = {{Britz}, Denny and {Goldie}, Anna and {Luong}, Thang and {Le}, Quoc},
  title           = "{Massive Exploration of Neural Machine Translation Architectures}",
  journal         = {ArXiv e-prints},
  archivePrefix   = "arXiv",
  eprinttype      = {arxiv},
  eprint          = {1703.03906},
  primaryClass    = "cs.CL",
  keywords        = {Computer Science - Computation and Language},
  year            = 2017,
  month           = mar,
}
```

This is not an official Google product.

---

## 保存说明（tanbopiao 保存线收编）

> 本仓库为 tanbopiao 保存线收编仓（2026-11-29 落位），用于架构研究与深读，文章发布于 huodouai.com 生态社区（agentcontent 频道）；不用于对外服务分发。

- 上游：google/seq2seq（已归档，末次提交 2020-10）
- 许可：Apache-2.0（归外，可按许可对外服务）
- 保存定位：序列到序列框架的早期完整实现：数据管线、注意力机制与评测协议的工程参照
- 保存价值：Seq2Seq＋注意力范式的奠基工程样本：数据变换管线、解码器设计与 BLEU 评测协议的完整实现
- 利用方案：深读（数据管线与注意力实现）；归外可服务化（翻译/摘要 MCP 候选）
