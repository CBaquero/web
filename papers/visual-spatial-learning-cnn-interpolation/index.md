---
layout: paper
title: "Visual Spatial Learning: Single-Field Spatial Interpolation Using Convolutional Neural Networks"
description: "Preprint (arXiv 2026) proposing a CNN for spatial interpolation that is trained and applied on a single partially observed field, with no external training data or prior fields, as an alternative to Kriging. The approach treats interpolation as image inpainting and uses a U-Net-like encoder-decoder with partial convolutions (a deep-image-prior idea), supervised only at observed locations. Its adaptive mixed smooth loss adds Gaussian and Laplacian smoothness terms, weighted by distance from the observations and decayed over training. It needs no variogram or covariance model. On synthetic stationary Gaussian fields it is comparable to Ordinary Kriging; on non-stationary, anisotropic and composite (smooth plus oscillatory) fields it is comparable or better. On real IPMA PELAGO22 acoustic survey data for anchovy off Portugal, it cuts RMSE from 564 to 399 and MAE from 305 to 175 relative to Ordinary Kriging. Code is on GitHub."
authors: ["Daniel Tinoco", "Raquel Menezes", "Carlos Baquero", "Alexandra Silva"]
venue: "arXiv:2605.30167 [stat.ML]"
venue_type: preprint
year: 2026
pub_date: "2026/05/28"
publisher: "arXiv"
report_number: "arXiv:2605.30167"
arxiv_id: "2605.30167"
doi: "10.48550/arXiv.2605.30167"
pdf: /pdf/tinoco2026-visual-spatial-learning-arxiv-ccbyncsa.pdf
pdf_version: "Authors' preprint (arXiv v1, 28 May 2026), licensed CC BY-NC-SA 4.0."
other_versions:
  - label: "arXiv abstract page: arXiv:2605.30167"
    url: "https://arxiv.org/abs/2605.30167"
keywords: ["spatial interpolation", "convolutional neural networks", "Kriging", "geostatistics", "deep image prior", "partial convolutions", "U-Net", "image inpainting", "non-stationary fields", "sparse supervision", "acoustic survey", "fisheries", "anchovy", "spatial statistics"]
abstract: |
  Predicting a complete spatially correlated field from sparse observations is a fundamental challenge in spatial statistics and environmental modelling. Classical interpolation methods such as Kriging rely on Gaussian process assumptions and variography, which can limit their effectiveness in non-stationary settings and require substantial domain expertise. In this work, we leverage an architecture based on convolutional neural networks (CNNs) for spatial interpolation that is trained and applied on a single partially observed field, without access to external data or prior fields. The model is supervised directly on the observed locations and learns to predict values at unobserved points on the user defined grid. Unlike Kriging, our method does not require explicit covariance modelling or variogram estimation, and it can flexibly capture local spatial patterns in a data-driven manner. This work demonstrates the potential of CNNs for single-instance spatial interpolation under sparse supervision, offering a practical alternative to classical geostatistical methods, and extending the use of CNNs to a new problem domain.
bibtex: |
  @misc{TinocoMBS26vsl,
    author        = {Daniel Tinoco and Raquel Menezes and Carlos Baquero and Alexandra Silva},
    title         = {Visual Spatial Learning: Single-Field Spatial Interpolation Using Convolutional Neural Networks},
    year          = {2026},
    eprint        = {2605.30167},
    archivePrefix = {arXiv},
    primaryClass  = {stat.ML},
    doi           = {10.48550/arXiv.2605.30167}
  }
---

## Summary

**Kriging**, the standard geostatistical interpolator, needs variography and assumes stationarity, which fails for heterogeneous fields. Inverting its covariance matrices can also be expensive on large grids. This paper treats spatial interpolation as **image inpainting**: a convolutional network fills in a gridded field from sparse observations, trained **only on that single field**.

- **Single-field ("posterior-only") learning.** There are no external datasets and no pre-training. The network is optimized on the observed cells of one field and then predicts the unobserved cells. As in **deep image prior**, the structure of the convolutional network itself acts as the spatial prior. No stationarity or Gaussianity assumptions and no variogram are needed.
- **Architecture.** A **U-Net-like encoder-decoder with partial convolutions**, which handle the missing regions.
- **Adaptive mixed smooth loss.**
  - A masked reconstruction loss on observed cells is combined with a smoothness term built from **Gaussian and Laplacian filters**.
  - The smoothness term is weighted more heavily **farther from the observations** and **decays over training**, which balances fidelity to the data against coherent interpolation.
- **Synthetic experiments** (32 × 32 grids, 20–80% of points known, 100 runs each), compared with Ordinary Kriging and a basic CNN, using RMSE and the RMSE of Moran's I:
  - **Stationary, isotropic Gaussian fields**, where Kriging's assumptions hold: the method (VSL) is **comparable to Kriging** and far better than the basic CNN.
  - **Non-stationary and anisotropic fields** (non-stationary Matérn covariance): comparable or better.
  - **Composite fields** (a smooth region joined to an oscillatory region): VSL keeps both regimes with fewer boundary artifacts, while Kriging over-smooths or adds spurious oscillations.
- **Real data.** Acoustic backscatter for **anchovy** from IPMA's **PELAGO22** survey off the Portuguese coast and the Bay of Cádiz (March 2022), which shows patchy, non-stationary aggregations.
  - On a 128 × 128 grid with an 80/20 split, VSL reduces **RMSE from 564 to 399** and **MAE from 305 to 175** relative to Ordinary Kriging.
  - It preserves high-density patches and secondary structures that Kriging smooths away.
- **Future work.** Multivariate fields and uncertainty quantification.

## Cite this paper for

- **Single-field CNN spatial interpolation**: deep-image-prior-style learning from one partially observed field, with no external training data and no variogram.
- **An adaptive mixed smooth loss** (masked reconstruction plus distance-weighted, decaying Gaussian and Laplacian smoothness) for sparse-supervision field completion.
- **A data-driven alternative to Kriging for non-stationary fields**, demonstrated on fisheries acoustic survey data (PELAGO22 anchovy).

## Implementations

- [dbtnc/visual_spatial_learning](https://github.com/dbtnc/visual_spatial_learning) holds the code for reproducing the paper's experiments, as stated in the paper.

## Related papers (Carlos Baquero and co-authors)

- [Distributed Generalized Linear Models: A Privacy-Preserving Approach]({{ '/papers/distributed-generalized-linear-models/' | relative_url }}). Computational Statistics 2025, also with Daniel Tinoco and Raquel Menezes.
