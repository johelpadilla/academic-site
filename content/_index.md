---
title: ''
summary: ''
date: 2022-10-24
type: landing

sections:
  # ── Hero: photo + tagline + social chips ────────────────────────────────
  - block: markdown
    id: hero
    content:
      title: ''
      text: |-
        <div class="tau-hero tau-hero-split">
          <div class="tau-hero-copy">
            <p class="tau-hero-kicker">Investigación abierta · UPR</p>
            <h1 class="tau-hero-title">Systemic Tau (τ<sub>s</sub>) · RECD · PIO-AI</h1>
            <p class="tau-hero-lede">
              Álgebra ordinal, tiempo relacional por eventos (λ<sub>RECD</sub> = 3/2), límites de información y sistemas dinámicos alostáticos — con verificación formal en Lean 4 (<code>0 sorry</code>), 11 paquetes en PyPI, tratados abiertos y la <em>Summa Tau Sistemica</em> (Tomos I–IV v1.1).
            </p>
            <div class="tau-hero-actions">
              <a class="tau-btn tau-btn-primary" href="publications/">Publicaciones</a>
              <a class="tau-btn tau-btn-ghost" href="project/">Proyectos</a>
              <a class="tau-btn tau-btn-ghost" href="software/">Software</a>
              <a class="tau-btn tau-btn-ghost" href="about/">Sobre mí</a>
            </div>
            <div class="tau-hero-socials">
              <a class="tau-social-chip" href="https://orcid.org/0000-0002-5797-6931" target="_blank" rel="noopener">ORCID</a>
              <a class="tau-social-chip" href="https://scholar.google.com/citations?user=y5sLFVkAAAAJ&amp;hl=en" target="_blank" rel="noopener">Scholar</a>
              <a class="tau-social-chip" href="https://github.com/johelpadilla" target="_blank" rel="noopener">GitHub</a>
              <a class="tau-social-chip" href="https://pypi.org/user/johelpadilla/" target="_blank" rel="noopener">PyPI</a>
              <a class="tau-social-chip" href="https://zenodo.org/communities/tau-sistemic/" target="_blank" rel="noopener">Zenodo</a>
              <a class="tau-social-chip" href="https://x.com/mrjohelpadilla" target="_blank" rel="noopener">X</a>
              <a class="tau-social-chip" href="mailto:joel.padilla2@upr.edu">Email</a>
            </div>
          </div>
          <div class="tau-hero-photo">
            <img src="/academic-site/media/authors/me.jpg?v=2" width="220" height="220" alt="Dr. Johel Padilla-Villanueva, DrPH" class="tau-hero-avatar" loading="eager" decoding="async">
            <p class="tau-hero-photo-caption">Dr. Johel Padilla-Villanueva, DrPH</p>
          </div>
        </div>
    design:
      columns: '1'

  - block: stats
    id: impact
    content:
      title: ''
      text: ''
      items:
        - statistic: "75"
          description: Publicaciones y libros
          icon: hero/document-text
        - statistic: "11"
          description: Paquetes PyPI y apps web
          icon: hero/code-bracket
        - statistic: "229"
          description: Teoremas Lean 4 (0 sorry)
          icon: hero/check-badge
        - statistic: "I–IV"
          description: Summa v1.1 (V en curso)
          icon: hero/book-open
    design:
      layout: minimal

  - block: features
    id: pillars
    content:
      title: 'Líneas del programa'
      subtitle: 'Núcleo identitario'
      text: ''
      items:
        - name: 'Systemic Tau (τ_s) y límites ordinales'
          description: 'Concordancia multivariada, cancelación oculta κ y cotas exactas de información de Wijsman (Sándwich Ordinal) bajo recalibración monótona.'
          icon: hero/chart-bar
        - name: 'RECD y renormalización (λ = 3/2)'
          description: 'Reloj extramental discreto por eventos, punto fijo intrínseco de mayoría (ν_RECD = ln 3 / ln(3/2)) y haces simpliciales de Hodge.'
          icon: hero/clock
        - name: 'PIO-AI · TauCore · excess³'
          description: 'Neural ODEs ordinales alostáticas de doble reloj, autorreparación sin cicatriz, espectrometría entera POPCNT³ (8,95 pJ) y aseguramiento TauPQC-Guard.'
          icon: hero/cube-transparent
        - name: 'Summa, tratados y salud ambiental'
          description: 'Summa Tau Sistemica (I–IV v1.1, V dengue), tratados abiertos (The Theory of / An Introduction to Systemic Tau) y vigilancia multi-dominio.'
          icon: hero/academic-cap
    design:
      layout: grid

  - block: collection
    id: papers
    content:
      title: 'Publicaciones y libros destacados'
      text: 'Selección reciente con portada, DOI y acceso. Catálogo completo (75 obras) en [Publicaciones](publications/).'
      count: 12
      filters:
        folders:
          - publications
        featured_only: true
    design:
      view: card
      columns: 2

  - block: collection
    id: projects
    content:
      title: 'Proyectos'
      text: 'Arquitectura teórica, software WebAssembly/PyPI, silicio abierto, Summa y vigilancia ambiental.'
      count: 8
      filters:
        folders:
          - project
        featured_only: true
    design:
      view: card
      columns: 2

  - block: markdown
    id: software
    content:
      title: 'Software'
      subtitle: 'Ecosistema abierto (WebAssembly · PyPI · CMOS RTL · Docencia)'
      text: |-
        <div class="tau-product-grid">
          <div class="tau-product-card">
            <span class="tau-kicker">WebAssembly · 64-bit</span>
            <h3>TauObservatory</h3>
            <p>Workbench cliente sin instalación (<code>i64.popcnt</code>, EN/ES, 100 % local) para τ<sub>s</sub>, reloj RECD, límites ordinales y sinergia triádica.</p>
            <div class="tau-links">
              <a href="https://johelpadilla.github.io/tauobservatory/">App</a>
              <a href="https://doi.org/10.5281/zenodo.25028499">DOI</a>
              <a href="https://pypi.org/project/tauobservatory/">PyPI</a>
              <a href="https://github.com/johelpadilla/tauobservatory">Código</a>
            </div>
          </div>
          <div class="tau-product-card">
            <span class="tau-kicker">Silicio CMOS · PQC</span>
            <h3>TauCore &amp; TauPQC-Guard</h3>
            <p>Kernel entero <code>POPCNT³</code> (5.989 celdas CMOS, 8,95 pJ), espectrometría Parseval–Walsh <em>Zero-RNG</em> y aseguramiento físico post-cuántico.</p>
            <div class="tau-links">
              <a href="https://johelpadilla.github.io/taucore-silicon/">TauCore</a>
              <a href="https://johelpadilla.github.io/taupqc-guard/">TauPQC</a>
              <a href="https://pypi.org/project/taucore-silicon/">PyPI</a>
              <a href="https://doi.org/10.5281/zenodo.24911042">DOI</a>
            </div>
          </div>
          <div class="tau-product-card">
            <span class="tau-kicker">SciML · Python</span>
            <h3>PIO-AI (v1.1)</h3>
            <p>Neural ODEs ordinales de doble reloj, hipergrafos triádicos alostáticos, Sándwich Ordinal y criterios operacionales C1–C13.</p>
            <div class="tau-links">
              <a href="https://johelpadilla.github.io/pio-ai/">Studio</a>
              <a href="https://pypi.org/project/pio-ai/">PyPI</a>
              <a href="https://doi.org/10.5281/zenodo.24670307">DOI</a>
              <a href="https://github.com/johelpadilla/pio-ai">Código</a>
            </div>
          </div>
        </div>
        <div class="tau-product-grid">
          <div class="tau-product-card">
            <span class="tau-kicker">Python · 11 paquetes</span>
            <h3>Ecosistema PyPI</h3>
            <p>Suite verificada: <code>systemictau</code>, <code>recd-clock</code>, <code>nested-recd</code>, <code>phi3-recd</code>, <code>taucore-silicon</code>, <code>pio-ai</code> y más.</p>
            <div class="tau-links">
              <a href="https://pypi.org/user/johelpadilla/">Perfil PyPI</a>
              <a href="https://doi.org/10.5281/zenodo.25104731">Manual DOI</a>
            </div>
          </div>
          <div class="tau-product-card">
            <span class="tau-kicker">Web · docencia</span>
            <h3>Academy Learning Tau</h3>
            <p>Plataforma Streamlit (v1.1) para τ<sub>s</sub>, RECD, señales de alerta temprana y laboratorio reproducible. ES · EN · FR.</p>
            <div class="tau-links">
              <a href="https://academylearningtau.streamlit.app">App</a>
              <a href="https://doi.org/10.5281/zenodo.21301571">DOI</a>
              <a href="https://github.com/johelpadilla/academy-learning-tau">Código</a>
            </div>
          </div>
          <div class="tau-product-card">
            <span class="tau-kicker">macOS · Métodos</span>
            <h3>Systemic Tau &amp; excess³</h3>
            <p>Aplicación de escritorio macOS para análisis ordinal y suite metodológica preespecificada de orden 3 (excess³).</p>
            <div class="tau-links">
              <a href="https://github.com/johelpadilla/systemictau/releases">macOS</a>
              <a href="https://doi.org/10.5281/zenodo.21385937">excess³ DOI</a>
              <a href="https://github.com/johelpadilla/excess3">Código</a>
            </div>
          </div>
        </div>
        <p class="tau-section-more"><a href="software/">Ver catálogo completo de Software →</a></p>
    design:
      columns: '1'

  - block: resume-biography-3
    id: profile
    content:
      username: me
      text: ''
      button:
        text: Descargar CV (PDF)
        url: uploads/resume.pdf
      headings:
        about: 'Perfil'
        education: 'Formación'
        interests: 'Líneas de trabajo'
    design:
      background:
        gradient_mesh:
          enable: false
      name:
        size: md
      avatar:
        size: small
        shape: circle

  - block: markdown
    id: contact
    content:
      title: 'Contacto'
      text: |-
        <div class="tau-contact-block">
          <p class="tau-contact-lede">Colaboraciones, docencia y consultas sobre el programa Systemic Tau / RECD / PIO-AI.</p>
          <div class="tau-hero-socials">
            <a class="tau-social-chip" href="mailto:joel.padilla2@upr.edu">Email</a>
            <a class="tau-social-chip" href="https://orcid.org/0000-0002-5797-6931" target="_blank" rel="noopener">ORCID</a>
            <a class="tau-social-chip" href="https://scholar.google.com/citations?user=y5sLFVkAAAAJ&amp;hl=en" target="_blank" rel="noopener">Scholar</a>
            <a class="tau-social-chip" href="https://github.com/johelpadilla" target="_blank" rel="noopener">GitHub</a>
            <a class="tau-social-chip" href="https://pypi.org/user/johelpadilla/" target="_blank" rel="noopener">PyPI</a>
            <a class="tau-social-chip" href="https://zenodo.org/communities/tau-sistemic/" target="_blank" rel="noopener">Zenodo</a>
            <a class="tau-social-chip" href="https://x.com/mrjohelpadilla" target="_blank" rel="noopener">X</a>
          </div>
          <p class="tau-section-more">
            <a href="/academic-site/about/">Sobre mí</a> ·
            <a href="/academic-site/cv/">CV</a> ·
            <a href="/academic-site/authors/me/">Perfil de autor</a>
          </p>
        </div>
    design:
      columns: '1'
---
