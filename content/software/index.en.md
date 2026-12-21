---
title: Software
summary: Open ecosystem of the Systemic Tau, RECD, PIO-AI, and TauCore program (11 PyPI packages, WebAssembly, CMOS RTL, and teaching tools).
date: 2026-12-21
---

Open, patent-free, and cryptographically verified tools for **τ_s**, **RECD**, **PIO-AI**, **TauCore / TauPQC-Guard**, **excess³**, and reproducible teaching. Official reference manual across all 11 PyPI packages: [DOI 10.5281/zenodo.25104731](https://doi.org/10.5281/zenodo.25104731).

<div class="tau-product-grid">
  <div class="tau-product-card">
    <span class="tau-kicker">WebAssembly · 64-bit</span>
    <h3>TauObservatory</h3>
    <p>Zero-install interactive WebAssembly workbench (native 602-byte <code>i64.popcnt</code> kernel, bilingual EN/ES, WCAG AA Light/Dark modes, air-gapped CSP) with 5 SHA-256 real-world datasets and local CSV/Excel/JSON upload.</p>
    <div class="tau-links">
      <a href="https://johelpadilla.github.io/tauobservatory/">Launch App</a>
      <a href="https://doi.org/10.5281/zenodo.25028499">DOI</a>
      <a href="https://pypi.org/project/tauobservatory/">PyPI</a>
      <a href="https://github.com/johelpadilla/tauobservatory">Code</a>
    </div>
  </div>
  <div class="tau-product-card">
    <span class="tau-kicker">CMOS Silicon · C11</span>
    <h3>TauCore Silicon (v1.1)</h3>
    <p>Zero-float 64-bit <code>POPCNT³</code> engine synthesized in Yosys 0.71 (5,989 CMOS cells, 8.95 pJ/scan), integer Parseval–Walsh butterfly, and analytic <em>Zero-RNG</em> null towers.</p>
    <div class="tau-links">
      <a href="https://johelpadilla.github.io/taucore-silicon/">Studio</a>
      <a href="https://pypi.org/project/taucore-silicon/">PyPI</a>
      <a href="https://doi.org/10.5281/zenodo.24911042">DOI</a>
      <a href="https://github.com/johelpadilla/taucore-silicon">Code</a>
    </div>
  </div>
  <div class="tau-product-card">
    <span class="tau-kicker">Cryptography · PQC</span>
    <h3>TauPQC-Guard (v1.1)</h3>
    <p>Calibration-free physical assurance for <code>FIPS 203 ML-KEM</code> and <code>ML-DSA</code>: dual-rail side-channel auditing, TRNG/QRNG lattice-entropy guardianship, and RECD invariance.</p>
    <div class="tau-links">
      <a href="https://johelpadilla.github.io/taupqc-guard/">Studio</a>
      <a href="https://pypi.org/project/taupqc-guard/">PyPI</a>
      <a href="https://doi.org/10.5281/zenodo.24962639">DOI</a>
      <a href="https://github.com/johelpadilla/taupqc-guard">Code</a>
    </div>
  </div>
</div>

<div class="tau-product-grid">
  <div class="tau-product-card">
    <span class="tau-kicker">SciML · Neural ODEs</span>
    <h3>PIO-AI (v1.1)</h3>
    <p>Physics-Informed Ordinal AI: Wijsman Ordinal Sandwich bounds, <code>Dual-Clock</code> and <code>Triadic Hypergraph PIO-ODEs</code>, barrier-rescue certificates, and Criteria C1–C13.</p>
    <div class="tau-links">
      <a href="https://johelpadilla.github.io/pio-ai/">Studio</a>
      <a href="https://pypi.org/project/pio-ai/">PyPI</a>
      <a href="https://doi.org/10.5281/zenodo.24670307">DOI</a>
      <a href="https://github.com/johelpadilla/pio-ai">Code</a>
    </div>
  </div>
  <div class="tau-product-card">
    <span class="tau-kicker">Web · teaching</span>
    <h3>Academy Learning Tau</h3>
    <p>Educational Streamlit platform (v1.1) for τ<sub>s</sub>, RECD, early-warning signals, and a reproducible laboratory in three languages (ES · EN · FR).</p>
    <div class="tau-links">
      <a href="https://academylearningtau.streamlit.app">App</a>
      <a href="https://doi.org/10.5281/zenodo.21301571">DOI</a>
      <a href="https://github.com/johelpadilla/academy-learning-tau">Code</a>
    </div>
  </div>
  <div class="tau-product-card">
    <span class="tau-kicker">macOS · Methods</span>
    <h3>Systemic Tau &amp; excess³</h3>
    <p>Native macOS desktop application, core <code>systemictau</code> library (v4.6.1), and pre-specified order-3 synergy suite (<code>excess³</code>).</p>
    <div class="tau-links">
      <a href="https://github.com/johelpadilla/systemictau/releases">macOS</a>
      <a href="https://pypi.org/project/systemictau/">PyPI</a>
      <a href="https://doi.org/10.5281/zenodo.21385937">excess³ DOI</a>
    </div>
  </div>
</div>

## Eleven Official PyPI Packages

All packages are published under [`pypi.org/user/johelpadilla`](https://pypi.org/user/johelpadilla/) and documented in the Official Reference Manual ([`10.5281/zenodo.25104731`](https://doi.org/10.5281/zenodo.25104731)):

| Package (`pip install ...`) | Version | Role in the ecosystem |
|---|---|---|
| [`systemictau`](https://pypi.org/project/systemictau/) | `4.6.1` | Core $\tau_s$ multivariate ordinal concordance and early-warning diagnostics |
| [`recd-clock`](https://pypi.org/project/recd-clock/) | `1.1.1` | Discrete Extramental Clock (`RECD`) generator and inter-tick waiting times |
| [`nested-recd`](https://pypi.org/project/nested-recd/) | `0.2.3` | Nested $\Phi_1\text{–}\Phi_3$ hierarchy, layer shares $f_\ell$, and $\alpha_\ell(\lambda)$ engine |
| [`phi3-recd`](https://pypi.org/project/phi3-recd/) | `0.5.0` | Dynamic integration of `excess³` ($\Phi_3$) into the RECD accumulator |
| [`systemictau-cancellation`](https://pypi.org/project/systemictau-cancellation/) | `0.1.0` | Exact ordinal activity decomposition $D_E = |\bar{\Delta}_E| + C_E$ and cancellation ratio $\kappa$ |
| [`systemictau-declare`](https://pypi.org/project/systemictau-declare/) | `0.1.2` | Frozen protocol layer, time-generator declaration, and FAR guardrails |
| [`tau-linux`](https://pypi.org/project/tau-linux/) | `0.6.0` | Lightweight ordinal telemetry for Linux processes and systems |
| [`pio-ai`](https://pypi.org/project/pio-ai/) | `1.1.0` | Ordinal Neural ODEs (`Dual-Clock`, `Allostatic`, `Triadic`), Ordinal Sandwich, Criteria `C1–C13` |
| [`taucore-silicon`](https://pypi.org/project/taucore-silicon/) | `1.1.0` | 64-bit `POPCNT³` kernel, integer Parseval–Walsh butterfly, and *Zero-RNG* null towers |
| [`taupqc-guard`](https://pypi.org/project/taupqc-guard/) | `1.1.0` | Calibration-free physical side-channel and `TRNG/QRNG` entropy assurance for PQC |
| [`tauobservatory`](https://pypi.org/project/tauobservatory/) | `1.0.0` | Zero-dependency offline launcher and SHA-256 verifier for the WebAssembly workbench |

Also on the [homepage](/academic-site/en/#software) · [Projects](../project/) · [Publications](../publications/).
