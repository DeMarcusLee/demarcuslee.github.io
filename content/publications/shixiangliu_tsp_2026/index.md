---
title: 'Learning Joint Graphical Models With Computational Efficiency, Dynamic Regularization, and Adaptation'

authors:
  - 'Shixiang Liu'
  - 'Yanhang Zhang'
  - me
  - 'Jianxin Yin'

# Equal contribution is stated on the first page of the supplied arXiv v4 PDF.
author_notes:
  - 
  - 
  -
  -

# IEEE Signal Processing Society lists October 2026; the exact publication day
# is unverified. The first day of that month is used only for site ordering.
# https://signalprocessingsociety.org/publications-resources/ieee-transactions-signal-processing/2026/10/learning-joint-graphical-models-computational-efficiency-dynamic-regularization-and-adaptation
date: '2026-10-01T00:00:00Z'
publishDate: '2026-10-01T00:00:00Z'

publication_types: ["article-journal"]

# Volume, pages, author order, and DOI verified against Crossref and arXiv.
# https://api.crossref.org/works/10.1109/TSP.2026.3739576
# https://arxiv.org/abs/2503.18722
publication:
  name: 'IEEE Transactions on Signal Processing'
  short_name: 'IEEE Trans. Signal Process.'
  volume: 74
  pages: '4483-4497'

peer_reviewed: true
# The journal version uses the standard IEEE license; an arXiv version is linked below.
open_access: false

# Abstract transcribed from the user-supplied PDF.
abstract: >
  Multi-sourced datasets are common in studies of variable interactions, for example,
  heterogeneous gene networks, cross-domain recommendation, etc., where each source
  induces a related but distinct dependency structure. Joint learning of multiple
  graphical models (i.e., multiple precision matrices) has emerged as an important
  tool in analyzing such data. Unlike separate learning, joint learning can leverage
  shared structural patterns across graphs to yield more accurate results. In this
  paper, we present an adaptive method named MIGHT (Multi-task Iterative Graphical
  Hard Thresholding) to estimate multiple graphs jointly. We introduce an
  $\ell_0$-based similarity measure, reformulate the joint model as a series of
  multi-task learning problems, and solve them using a dynamically regularized
  algorithm based on iterative hard thresholding. By leveraging the efficiency of
  the iterative procedure and the inherent parallelizability of the nodewise
  framework, the proposed method is computationally efficient and amenable to
  parallel implementation. Theoretically, we derive the non-asymptotic error bound
  for the resulting estimator under joint Gaussian graphical models. Furthermore,
  the proposed algorithm is adaptive to heterogeneous column-wise signal strengths:
  for nodes with strong signals, our estimator achieves improved error bounds and
  selection consistency adaptively, and also exhibits asymptotic normality without
  an additional debiasing step. The performance of our method is illustrated through
  numerical simulations and real-data analysis on a cancer gene-expression RNA-seq
  dataset.

math: true

summary: >
  We propose MIGHT, a computationally efficient method for jointly estimating
  multiple Gaussian graphical models, with dynamic regularization and adaptation
  to heterogeneous column-wise signal strengths.

tags:
  - Graphical model
  - Joint estimation
  - Multi-task learning
  - Nodewise regression
  - Precision matrix estimation
  - Selection consistency

featured: false

hugoblox:
  ids:
    doi: '10.1109/TSP.2026.3739576'

links:
  - type: pdf
    url: 'Learning Joint Graphical Models with Computational Efficiency, Dynamic Regularization, and Adaptation.pdf'
  - type: source
    label: arXiv
    url: 'https://arxiv.org/abs/2503.18722'

projects: []
slides: ''
---

The linked PDF is the arXiv v4 version. The publication details above refer to the journal article.
