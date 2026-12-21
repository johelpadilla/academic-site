---
title: "Relational-Clock and Higher-Order Ordinal-Contingency Bounds in Classical, Cyber-Physical, and Post-Quantum Cryptography: Machine-Checked Impossibility Barriers, Calibration-Free Side-Channel Auditing, Online Lattice-Entropy Guardianship, and Silicon Fault Circuit Breaking (TauPQC-Guard v1.0.0)"
authors:
- me
date: "2026-12-07T23:19:00Z"
publishDate: "2026-12-07T23:19:00Z"

publication_types: ["preprint"]

peer_reviewed: false
open_access: true
license: "CC-BY-4.0"

hugoblox:
  ids:
    doi: "10.5281/zenodo.24962639"

links:
  - type: doi
    url: "https://doi.org/10.5281/zenodo.24962639"
  - type: pdf
    url: "https://doi.org/10.5281/zenodo.24962639"
  - type: code
    url: "https://github.com/johelpadilla/taupqc-guard"

abstract: "Monograph (12 pp.) and open-source assurance suite v1.0.0 (7 Dec 2026; Apache-2.0 + NOTICE). Proves typed BQP/Shor boundaries (12 primary Lean 4.14.0 theorems, 0 sorry) separating mathematical hardness from physical implementation assurance across FIPS 203 ML-KEM, FIPS 204 ML-DSA, FIPS 205 SLH-DSA, and LPN-320. Confirms 8/8 pre-registered hypotheses (50/50 unanimous seed wins) in calibration-free B2A/dual-rail side-channel auditing, TRNG/QRNG parity-defect guardianship, Fujisaki–Okamoto balanced fault-injection blocking, and RECD invariance under stretched low-and-slow attacks. Concept DOI 10.5281/zenodo.24962638."

summary: "Monografía y suite abierta TauPQC-Guard: fronteras tipadas BQP/Shor en Lean 4 y aseguramiento físico libre de calibración para ML-KEM/ML-DSA (canales laterales dual-rail, entropía TRNG/QRNG e inyección doble de fallos). Zenodo 10.5281/zenodo.24962639."

tags:
- Post-Quantum Cryptography
- Side-Channel
- TauPQC-Guard
- Lean 4
- PyPI

featured: true
---

## Aportaciones principales

- Traza con rigor verificable en **12 teoremas primarios de Lean 4.14.0** (`17_PostQuantumTauGuard.lean`, `0 sorry`) la frontera *no-overclaim*: la estadística ordinal no sustituye supuestos matemáticos `BQP`-duros frente a Shor, sino que blinda la **implementación física y ciberfísica** de `FIPS 203 ML-KEM`, `FIPS 204 ML-DSA` y `FIPS 205 SLH-DSA`.
- Confirma **`8/8` hipótesis prerregistradas** (`50/50` semillas): auditoría de canal lateral `ML-KEM B2A`/dual-rail bajo deriva térmica (`0,9766` vs. `0,2462` Welch TVLA), guardián de entropía `TRNG/QRNG` (`168×` menos compromiso de clave `LWE`), bloqueo de *fault-injection* balanceado en Fujisaki–Okamoto e invarianza `RECD` frente a ataques *low-and-slow*.

## Enlaces

| Recurso | URL |
|----------|-----|
| DOI oficial (Zenodo) | [10.5281/zenodo.24962639](https://doi.org/10.5281/zenodo.24962639) |
| Concept DOI (todas las versiones) | [10.5281/zenodo.24962638](https://doi.org/10.5281/zenodo.24962638) |
| Estudio interactivo web | [johelpadilla.github.io/taupqc-guard](https://johelpadilla.github.io/taupqc-guard/) |
| Paquete PyPI (`v1.1.0`) | [pypi.org/project/taupqc-guard](https://pypi.org/project/taupqc-guard/) |
| Hardware base TauCore | [TauCore Open Silicon](../taucore-silicon-bisr/) |

## Cita

```
Padilla-Villanueva, J. (2026). Relational-Clock and Higher-Order Ordinal-Contingency Bounds in Classical, Cyber-Physical, and Post-Quantum Cryptography (TauPQC-Guard v1.0.0). Zenodo. https://doi.org/10.5281/zenodo.24962639
```
