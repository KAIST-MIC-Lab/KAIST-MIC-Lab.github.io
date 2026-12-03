---
type: "Conference Paper"
layout: publication
group: publications
title: "Hard-Constrained Neural Surrogates for Tire-Force Estimation Under Sparse and Distribution-Shifted Data"
authors:
  - name: "Naol Samuel Erega"
  - name: "Myeongseok Ryu"
  - name: "Kyunghwan Choi"
    corresponding: true # true if this author is the corresponding author
domestic_or_international: "International" # or "domestic"
pub:
  - name: "International Conference on Robot Intelligence Technology and Applications (RiTA)"
    pub_url: "https://icrita.org"
    doi: 
    year: "2026"
    state: "accepted"
    pdf: "/static/pub/2026-hard-constrained.pdf"
    pp: 
pub_date: "2026-12-31"
image: "/static/pub/2026-hard-constrained.png"
abstract: "
Neural networks (NNs) offer fast tire-force surrogates for vehicle simulation, state estimation, and model predictive control, but may predict forces outside a prescribed envelope. This study develops a differentiable hard-constrained architecture that enforces input-dependent affine inequality constraints by construction. Pure-lateral and combined-slip force estimation are evaluated using Project Chrono datasets generated with PAC02 and TMeasy tire models, respectively. The proposed method is compared with unconstrained, soft-penalty, and post-hoc enforcement baselines under independent and identically distributed (IID) sampling, sparse training, out-of-distribution (OOD) slip and environmental shifts,and combined sparse-data and OOD(Sparse+OOD)conditions. It achieves near-zero empirical envelope violations across all conditions, whereas unconstrained and soft-penalty models exhibit substantial violations under distribution shift. It also reduces estimation error relative to post-hoc enforcement under OOD slip and environmental shifts in both tasks. Under Sparse+OOD, it improves combined-slip accuracy and remains competitive in pure-lateral estimation, where post-hoc enforcement is slightly more accurate. Unlike inference-only post-hoc enforcement, the proposed architecture enforces feasibility during both training and inference. The results provide a reproducible simulation benchmark and a basis for future physical-system validation.
"
# links:
#   - name: 
#     url: 
---
