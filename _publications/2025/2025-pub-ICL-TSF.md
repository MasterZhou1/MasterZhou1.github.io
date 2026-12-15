---
title:          "Why and When Do Transformers Fail to Forecast Time Series In-Context?"
date:           2025-10-13 00:01:00 +0800
selected:       false
pub:            "NeurIPS 2025 Workshop: What Can('t) Transformers Do?"
pub_last:       '<span class="badge badge-pill badge-publication badge-success">Oral (3/68 ≈ 4.4%)</span>'
# pub_date:       "2025"

abstract: >-
  We show that in-context time-series forecasting with attention suffers from a scale-response mismatch, proving $O(1/n)$ single-layer and $n^{-(3^L-1)/2}$ $L$-layer excess-risk lower bounds for linear attention, persistent excess risk for softmax attention under random scale, and exponential decay for Chain-of-Thought rollout, while showing how instance normalization, MLPs, and positional softmax mitigate the gap.

cover:          /assets/images/covers/icl-tsf.png
authors:
  - Yufa Zhou*
  - Yixiao Wang*
  - Surbhi Goel
  - Anru R. Zhang

bib: |
  @article{zhou2025tsf,
    title={Why and When Do Transformers Fail to Forecast Time Series In-Context?},
    author={Zhou, Yufa and Wang, Yixiao and Goel, Surbhi and Zhang, Anru R.},
    journal={arXiv preprint arXiv:2510.09776},
    year={2025}
  }

links:
  Paper: https://arxiv.org/abs/2510.09776
  Code: https://github.com/MasterZhou1/ICL-Time-Series
  Poster: /assets/pdfs/ICL_TSF_Poster.pdf
  Slides: /assets/pdfs/ICL_TSF_Slides.pdf
---
