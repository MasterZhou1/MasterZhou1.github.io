---
title:          "The Arithmetic of LLM Post-Training: Merging and Distillation on a Moving Recipient"
date:           2026-12-10 00:01:00 +0800
selected:       false
pub:            "arXiv"
pub_date:       "2026"

abstract: >-
  We show that RLVR and on-policy distillation updates compose nonlinearly with a moving recipient checkpoint: direct addition helps early checkpoints but degrades mature ones, where zero-cost weight averaging outperforms same-size peer distillation by up to 7.9 points because distillation forfeits recipient-only capabilities that averaging preserves.

cover:          /assets/images/covers/posttrain-arithmetic.png
authors:
  - Yufa Zhou
  - Yu Li

bib: |
  @article{zhou2026arithmetic,
    title={The Arithmetic of LLM Post-Training: Merging and Distillation on a Moving Recipient},
    author={Zhou, Yufa and Li, Yu},
    journal={arXiv preprint arXiv:2612.17722},
    year={2026}
  }

links:
  Paper: https://arxiv.org/abs/2612.17722
  Code: https://github.com/MasterZhou1/posttrain-arithmetic
---
