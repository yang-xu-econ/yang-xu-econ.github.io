---
title: "Centrality Estimation from Sampled Networks"
collection: publications
category: jmp
permalink: /research/centrality-sampling
date: 2026-09-01
venue: ""
paperurl: "https://yangxu.org/files/JMP_Xu.pdf"
coauthors: ""
keywords: "Partially Observed Networks, Sampling Design, Eigenvector Centrality"
citation: ""
---

Does a sampled network suffice to estimate individual centrality? Centrality shapes economic outcomes and guides policy. However, computing it requires full network data, which is costly and slow to collect. Simple random sampling biases centrality estimates. I propose a sequential sampling design: start with a random household, record its contacts, draw one of them at random, and repeat. The estimated eigenvector centrality is consistent at the rate of the average degree over the largest eigenvalue, for a fixed sampling fraction and nonvanishing spectral gaps. In least-squares regressions of an outcome on the estimated centrality, the robust *t*-statistics from the sampled and the full network are asymptotically equivalent under the null of a zero slope. In an application to the village networks of Banerjee et al. (2019), sequentially surveying half the households reproduces their full-network regression slopes within about one percent, whereas a simple random sample understates them by eleven to twelve percent.