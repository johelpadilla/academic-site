---
title: "Model-Free Blind Identification of the RECD Scaling Exponent ν_RECD = ln 3 / ln(3/2): Discrepancy-Well Geometry, Finite-Aperture Koenigs Shift, and Non-Circular Rejection of Gaussian and Feigenbaum Scaling"
authors:
- me
date: "2026-12-17T20:14:00Z"
publishDate: "2026-12-17T20:14:00Z"

publication_types: ["preprint"]

peer_reviewed: false
open_access: true
license: "CC-BY-4.0"

hugoblox:
  ids:
    doi: "10.5281/zenodo.25343757"

links:
  - type: doi
    url: "https://doi.org/10.5281/zenodo.25343757"
  - type: pdf
    url: "https://doi.org/10.5281/zenodo.25343757"

abstract: "Technical note v1.0.0 (4 pp., 17 Dec 2026) supplementing 10.5281/zenodo.25340727. Audits the model-free blind discrepancy-well identification of ν_RECD across 50 held-out seeds, proving in Lean 4.14.0 (24_BlindCollapseIdentifiability.lean, 0 sorry) that the ninth-order Koenigs linearizing coordinate u*(θ) = θ + (4/15)θ³ + (48/325)θ⁵ + (4352/43225)θ⁷ + O(θ⁹) accounts for the +O(θ_max²) finite-aperture shift while rejecting Gaussian (38.7 SE) and Feigenbaum (105.1 SE) scaling non-circularly. Concept DOI 10.5281/zenodo.25343756."

summary: "Nota técnica sobre la identificación inversa ciega y libre de modelo de ν_RECD: geometría del pozo de discrepancia, desplazamiento finito de Koenigs +O(θ_max²) en Lean 4 y rechazo no circular de CLT (38,7 SE) y Feigenbaum (105,1 SE). Zenodo 10.5281/zenodo.25343757."

tags:
- Renormalization
- Koenigs Linearization
- Lean 4
- RECD

featured: false
---

## Aportaciones principales

- Audita sin circularidad la recuperación inversa ciega de $\nu_{\mathrm{RECD}}$ minimizando dispersión inter-nivel sin asumir forma funcional para la curva maestra.
- Demuestra en Lean 4.14.0 (`24_BlindCollapseIdentifiability.lean`, `0 sorry`) que la superlinealidad de la coordenada linealizante de Koenigs $u^*(\theta)$ explica exactamente el micro-desplazamiento de apertura finita $+\mathcal{O}(\theta_{\max}^2)$, excluyendo $\nu=2$ a `38,7 SE` y $\delta_{\mathrm{Feig}}$ a `105,1 SE`.

## Enlaces

| Recurso | URL |
|----------|-----|
| DOI oficial (Zenodo) | [10.5281/zenodo.25343757](https://doi.org/10.5281/zenodo.25343757) |
| Concept DOI (todas las versiones) | [10.5281/zenodo.25343756](https://doi.org/10.5281/zenodo.25343756) |
| Artículo principal que suplementa | [Universal Ordinal Scaling Collapse](../universal-nu2709-scaling/) |

## Cita

```
Padilla-Villanueva, J. (2026). Model-Free Blind Identification of the RECD Scaling Exponent ν_RECD = ln 3 / ln(3/2) (v1.0.0). Zenodo. https://doi.org/10.5281/zenodo.25343757
```
