---
title: "Bitwise Higher-Order Contingency Hardware Overcomes the Parity and Balanced-Fault Impossibility Barriers in Label-Free Neuromorphic Self-Repair (TauCore Open Silicon & C11 Suite v1.0.0)"
authors:
- me
date: "2026-12-06T20:49:00Z"
publishDate: "2026-12-06T20:49:00Z"

publication_types: ["preprint"]

peer_reviewed: false
open_access: true
license: "CC-BY-4.0"

hugoblox:
  ids:
    doi: "10.5281/zenodo.24911042"

links:
  - type: doi
    url: "https://doi.org/10.5281/zenodo.24911042"
  - type: pdf
    url: "https://doi.org/10.5281/zenodo.24911042"
  - type: code
    url: "https://github.com/johelpadilla/taucore-silicon"

abstract: "Preprint and open-source patent-free hardware/software suite v1.0.0 (6 Dec 2026; Apache-2.0 + NOTICE). Synthesizes zero-float 64-bit POPCNT³ contingency hardware in Yosys 0.71 (taucore_bisr_compact64: 5,989 CMOS standard cells, 8,405.5 NAND2 GE, 437.09 µm², 8.95 pJ/scan at 7 nm FinFET, 0 bit discrepancies across 6.77M gate-level evaluations) plus a C11/ARM64 kernel (13.25M triads/s) and PyPI package taucore-silicon. Backed by 10 Lean 4.14.0 theorems (0 sorry) and 8/8 confirmed hypotheses. Concept DOI 10.5281/zenodo.24911041."

summary: "Hardware abierto libre de patentes (Verilog sintetizado en Yosys a 5.989 celdas CMOS, 8,95 pJ/scan, cero FP32) y paquete C11/PyPI taucore-silicon que superan la barrera de paridad XOR en autorreparación neuromórfica. Zenodo 10.5281/zenodo.24911042."

tags:
- TauCore
- Neuromorphic
- CMOS RTL
- POPCNT
- PyPI

featured: true
---

## Aportaciones principales

- Sintetiza físicamente en `Yosys 0.71` el núcleo RTL libre de punto flotante `taucore_bisr_compact64`: **5.989 celdas estándar CMOS** (`8.405,5 NAND2 GE`, `437,09 µm²` y `8,95 pJ/scan` en `7 nm` FinFET), con **0 discrepancias de bit** en `6,77 millones` de evaluaciones gate-level.
- Supera la barrera formal de imposibilidad diádica en fallos balanceados y compuertas de paridad `XOR` (`50/50` restauraciones completas en RRAM mixto; `13,25 millones` de tríadas/s en C11 ARM64).
- Respaldado por **10 teoremas** en Lean 4.14.0 (`16_TauCoreSiliconBISR.lean`, `0 sorry`) y publicado como paquete instalable `taucore-silicon` en PyPI.

## Enlaces

| Recurso | URL |
|----------|-----|
| DOI oficial (Zenodo) | [10.5281/zenodo.24911042](https://doi.org/10.5281/zenodo.24911042) |
| Concept DOI (todas las versiones) | [10.5281/zenodo.24911041](https://doi.org/10.5281/zenodo.24911041) |
| Estudio interactivo web | [johelpadilla.github.io/taucore-silicon](https://johelpadilla.github.io/taucore-silicon/) |
| Paquete PyPI (`v1.1.0`) | [pypi.org/project/taucore-silicon](https://pypi.org/project/taucore-silicon/) |
| Nota Parseval–Walsh Zero-RNG (`v1.1.0`) | [Walsh–Parseval Zero-RNG](../walsh-parseval-zerorng/) |

## Cita

```
Padilla-Villanueva, J. (2026). Bitwise Higher-Order Contingency Hardware Overcomes the Parity and Balanced-Fault Impossibility Barriers in Label-Free Neuromorphic Self-Repair (TauCore Open Silicon & C11 Suite v1.0.0). Zenodo. https://doi.org/10.5281/zenodo.24911042
```
