---
title:          "DraftKV: Protecting Persistent Worlds through Hierarchical Streaming Retrieval"
date:           2026-11-24 00:01:00 +0800
selected:       false
pub:            "arXiv"
pub_date:       "2026"

abstract: >-
  We present DraftKV, a training-free framework that keeps interactive video world models consistent on revisits by retrieving historical KV caches with geometric grounding and query-conditioned relevance, and streams them from CPU with tile-wise attention that overlaps transfer and compute, giving 3.27× speedup and 42.2% lower peak GPU memory.

cover:          /assets/images/covers/draftkv.png
authors:
  - Xiaoling Zhou*
  - Haopeng Li*
  - Yufa Zhou
  - Rui Ding
  - Yu Li
  - Jun Lin
  - Enze Xie
  - Chunhua Shen
  - Xuan Shen

bib: |
  @article{zhou2026draftkv,
    title={DraftKV: Protecting Persistent Worlds through Hierarchical Streaming Retrieval},
    author={Zhou, Xiaoling and Li, Haopeng and Zhou, Yufa and Ding, Rui and Li, Yu and Lin, Jun and Xie, Enze and Shen, Chunhua and Shen, Xuan},
    journal={arXiv preprint arXiv:2611.31944},
    year={2026}
  }

links:
  Paper: https://arxiv.org/abs/2611.31944
  Code: https://github.com/aim-uofa/DraftKV
---
