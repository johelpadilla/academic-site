---
title: Software
summary: Ecosistema abierto del programa Systemic Tau, RECD, PIO-AI y TauCore (11 paquetes PyPI, WebAssembly, RTL CMOS y docencia).
date: 2026-12-21
---

Herramientas abiertas, libres de patentes y verificadas por suma criptográfica para **τ_s**, **RECD**, **PIO-AI**, **TauCore / TauPQC-Guard**, **excess³** y docencia reproducible. Manual técnico oficial de los 11 paquetes en PyPI: [DOI 10.5281/zenodo.25104731](https://doi.org/10.5281/zenodo.25104731).

<div class="tau-product-grid">
  <div class="tau-product-card">
    <span class="tau-kicker">WebAssembly · 64-bit</span>
    <h3>TauObservatory</h3>
    <p>Workbench científico interactivo sin instalación (kernel nativo <code>i64.popcnt</code> de 602 bytes, bilingüe EN/ES, modo Light/Dark WCAG AA, 100 % local en navegador sin red) con 5 datasets reales SHA-256 y carga CSV/Excel/JSON.</p>
    <div class="tau-links">
      <a href="https://johelpadilla.github.io/tauobservatory/">Abrir App</a>
      <a href="https://doi.org/10.5281/zenodo.25028499">DOI</a>
      <a href="https://pypi.org/project/tauobservatory/">PyPI</a>
      <a href="https://github.com/johelpadilla/tauobservatory">Código</a>
    </div>
  </div>
  <div class="tau-product-card">
    <span class="tau-kicker">Silicio CMOS · C11</span>
    <h3>TauCore Silicon (v1.1)</h3>
    <p>Motor entero libre de punto flotante <code>POPCNT³</code> sintetizado en Yosys 0.71 (5.989 celdas CMOS, 8,95 pJ/scan), mariposa entera Parseval–Walsh y torres nulas analíticas <em>Zero-RNG</em>.</p>
    <div class="tau-links">
      <a href="https://johelpadilla.github.io/taucore-silicon/">Studio</a>
      <a href="https://pypi.org/project/taucore-silicon/">PyPI</a>
      <a href="https://doi.org/10.5281/zenodo.24911042">DOI</a>
      <a href="https://github.com/johelpadilla/taucore-silicon">Código</a>
    </div>
  </div>
  <div class="tau-product-card">
    <span class="tau-kicker">Criptografía · PQC</span>
    <h3>TauPQC-Guard (v1.1)</h3>
    <p>Aseguramiento físico libre de calibración para <code>FIPS 203 ML-KEM</code> y <code>ML-DSA</code>: auditoría de canales laterales dual-rail, guardián de entropía TRNG/QRNG e invarianza RECD.</p>
    <div class="tau-links">
      <a href="https://johelpadilla.github.io/taupqc-guard/">Studio</a>
      <a href="https://pypi.org/project/taupqc-guard/">PyPI</a>
      <a href="https://doi.org/10.5281/zenodo.24962639">DOI</a>
      <a href="https://github.com/johelpadilla/taupqc-guard">Código</a>
    </div>
  </div>
</div>

<div class="tau-product-grid">
  <div class="tau-product-card">
    <span class="tau-kicker">SciML · Neural ODEs</span>
    <h3>PIO-AI (v1.1)</h3>
    <p>IA ordinal informada por la física: Sándwich Ordinal de Wijsman, <code>Dual-Clock</code> y <code>Triadic Hypergraph PIO-ODE</code>, certificados de barrera clásica y criterios C1–C13.</p>
    <div class="tau-links">
      <a href="https://johelpadilla.github.io/pio-ai/">Studio</a>
      <a href="https://pypi.org/project/pio-ai/">PyPI</a>
      <a href="https://doi.org/10.5281/zenodo.24670307">DOI</a>
      <a href="https://github.com/johelpadilla/pio-ai">Código</a>
    </div>
  </div>
  <div class="tau-product-card">
    <span class="tau-kicker">Web · docencia</span>
    <h3>Academy Learning Tau</h3>
    <p>Plataforma educativa Streamlit (v1.1) para τ<sub>s</sub>, RECD, señales de alerta temprana y laboratorio reproducible en tres idiomas (ES · EN · FR).</p>
    <div class="tau-links">
      <a href="https://academylearningtau.streamlit.app">App</a>
      <a href="https://doi.org/10.5281/zenodo.21301571">DOI</a>
      <a href="https://github.com/johelpadilla/academy-learning-tau">Código</a>
    </div>
  </div>
  <div class="tau-product-card">
    <span class="tau-kicker">macOS · Métodos</span>
    <h3>Systemic Tau &amp; excess³</h3>
    <p>Aplicación nativa de escritorio para macOS, librería base <code>systemictau</code> (v4.6.1) y suite metodológica de orden 3 (<code>excess³</code>).</p>
    <div class="tau-links">
      <a href="https://github.com/johelpadilla/systemictau/releases">macOS</a>
      <a href="https://pypi.org/project/systemictau/">PyPI</a>
      <a href="https://doi.org/10.5281/zenodo.21385937">excess³ DOI</a>
    </div>
  </div>
</div>

## Los 11 paquetes oficiales en PyPI

Todos los paquetes están publicados bajo perfil verificado en [`pypi.org/user/johelpadilla`](https://pypi.org/user/johelpadilla/) y documentados en el Manual Oficial ([`10.5281/zenodo.25104731`](https://doi.org/10.5281/zenodo.25104731)):

| Paquete (`pip install ...`) | Versión | Rol dentro del ecosistema |
|---|---|---|
| [`systemictau`](https://pypi.org/project/systemictau/) | `4.6.1` | Núcleo estadístico de $\tau_s$, coherencia ordinal multivariada y diagnósticos EWS |
| [`recd-clock`](https://pypi.org/project/recd-clock/) | `1.1.1` | Generador del Reloj Extramental Discreto (`RECD`) y tiempos de espera entre ticks |
| [`nested-recd`](https://pypi.org/project/nested-recd/) | `0.2.3` | Jerarquía anidada $\Phi_1\text{–}\Phi_3$, participaciones $f_\ell$ y motor $\alpha_\ell(\lambda)$ |
| [`phi3-recd`](https://pypi.org/project/phi3-recd/) | `0.5.0` | Integración dinámica del proxy `excess³` ($\Phi_3$) en el acumulador RECD |
| [`systemictau-cancellation`](https://pypi.org/project/systemictau-cancellation/) | `0.1.0` | Descomposición exacta de actividad ordinal $D_E = |\bar{\Delta}_E| + C_E$ e índice de cancelación $\kappa$ |
| [`systemictau-declare`](https://pypi.org/project/systemictau-declare/) | `0.1.2` | Capa congelada de protocolo, declaración de generador temporal y control de FAR |
| [`tau-linux`](https://pypi.org/project/tau-linux/) | `0.6.0` | Telemetría ordinal ligera para procesos y sistemas Linux |
| [`pio-ai`](https://pypi.org/project/pio-ai/) | `1.1.0` | Neural ODEs ordinales (`Dual-Clock`, `Allostatic`, `Triadic`), Sándwich Ordinal y criterios `C1–C13` |
| [`taucore-silicon`](https://pypi.org/project/taucore-silicon/) | `1.1.0` | Kernel `POPCNT³` de 64 bits, mariposa entera Parseval–Walsh y torres nulas *Zero-RNG* |
| [`taupqc-guard`](https://pypi.org/project/taupqc-guard/) | `1.1.0` | Auditoría física libre de calibración para canales laterales post-cuánticos y entropía `TRNG/QRNG` |
| [`tauobservatory`](https://pypi.org/project/tauobservatory/) | `1.0.0` | Lanzador offline sin dependencias y verificador SHA-256 para el workbench WebAssembly |

También en la [portada](/academic-site/#software) · [Proyectos](../project/) · [Publicaciones](../publications/).
