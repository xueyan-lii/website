---
title: "Efficient Test-Time Inference via Deterministic Exploration of Truncated Decoding Trees"
collection: publications
category: ongoing
permalink: /publication/2026-04-22-decoding-trees
excerpt: 'Preprint. With Johannes Zenn, Ekaterina Fadeeva, Guinan Su, Mrinmaya Sachan, and Jonas Geiping. Distinct Leaf Enumeration walks a truncated decoding tree and lists distinct leaves, instead of resampling the same high-probability prefixes. [arXiv](https://arxiv.org/abs/2604.20500).'
date: 2026-04-22
paperurl: 'https://arxiv.org/abs/2604.20500'
---

Self-consistency spends a lot of its budget resampling prefixes it has already seen. Distinct Leaf Enumeration treats truncated sampling as a walk over a pruned decoding tree and enumerates distinct leaves. Shared prefixes are reused, so the same token budget covers more of the search space. On math, code, and general reasoning, those extra distinct traces translate into higher accuracy than stochastic self-consistency.
