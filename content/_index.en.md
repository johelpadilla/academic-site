---
title: ''
summary: ''
date: 2022-10-24
type: landing

sections:
  - block: markdown
    id: hero
    content:
      title: ''
      text: |-
        <div class="tau-hero tau-hero-split">
          <div class="tau-hero-copy">
            <p class="tau-hero-kicker">Open research · UPR</p>
            <h1 class="tau-hero-title">Systemic Tau (τ<sub>s</sub>) · RECD · PIO-AI</h1>
            <p class="tau-hero-lede">
              Ordinal algebra, relational event time (λ<sub>RECD</sub> = 3/2), information limits, and allostatic dynamical systems — backed by Lean 4 formal proofs (<code>0 sorry</code>), 11 PyPI packages, open treatises, and the <em>Summa Tau Sistemica</em> (Tomes I–IV v1.1).
            </p>
            <div class="tau-hero-actions">
              <a class="tau-btn tau-btn-primary" href="publications/">Publications</a>
              <a class="tau-btn tau-btn-ghost" href="project/">Projects</a>
              <a class="tau-btn tau-btn-ghost" href="software/">Software</a>
              <a class="tau-btn tau-btn-ghost" href="about/">About</a>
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
          description: Publications and books
          icon: hero/document-text
        - statistic: "11"
          description: PyPI packages & web apps
          icon: hero/code-bracket
        - statistic: "229"
          description: Lean 4 theorems (0 sorry)
          icon: hero/check-badge
        - statistic: "I–IV"
          description: Summa v1.1 (V in progress)
          icon: hero/book-open
    design:
      layout: minimal

  - block: features
    id: pillars
    content:
      title: 'Program lines'
      subtitle: 'Core identity'
      text: ''
      items:
        - name: 'Systemic Tau (τ_s) & ordinal limits'
          description: 'Multivariate concordance, hidden cancellation κ, and exact Wijsman rank-orbit information bounds (Ordinal Sandwich) under monotone recalibration.'
          icon: hero/chart-bar
        - name: 'RECD & renormalization (λ = 3/2)'
          description: 'Discrete Extramental Clock, intrinsic three-tick majority fixed point (ν_RECD = ln 3 / ln(3/2)), and simplicial Hodge clock-shear sheaves.'
          icon: hero/clock
        - name: 'PIO-AI · TauCore · excess³'
          description: 'Allostatic dual-clock ordinal Neural ODEs, scar-free neuromorphic self-repair, 8.95 pJ POPCNT³ CMOS silicon, and TauPQC-Guard assurance.'
          icon: hero/cube-transparent
        - name: 'Summa, treatises & environmental health'
          description: 'Summa Tau Sistemica (I–IV v1.1, V dengue), open treatises (The Theory of / An Introduction to Systemic Tau), and multi-domain surveillance.'
          icon: hero/academic-cap
    design:
      layout: grid

  - block: collection
    id: papers
    content:
      title: 'Featured publications & books'
      text: 'Selected works with cover, DOI, and open access. Full catalog (75 works) at [Publications](publications/).'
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
      title: 'Projects'
      text: 'Theoretical architecture, WebAssembly/PyPI software, open silicon, Summa, and environmental surveillance.'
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
      subtitle: 'Open ecosystem (WebAssembly · PyPI · CMOS RTL · Teaching)'
      text: |-
        <div class="tau-product-grid">
          <div class="tau-product-card">
            <span class="tau-kicker">WebAssembly · 64-bit</span>
            <h3>TauObservatory</h3>
            <p>Zero-install client-side workbench (<code>i64.popcnt</code>, EN/ES, air-gapped CSP) for τ<sub>s</sub>, RECD clocks, ordinal bounds, and triadic synergy.</p>
            <div class="tau-links">
              <a href="https://johelpadilla.github.io/tauobservatory/">App</a>
              <a href="https://doi.org/10.5281/zenodo.25028499">DOI</a>
              <a href="https://pypi.org/project/tauobservatory/">PyPI</a>
              <a href="https://github.com/johelpadilla/tauobservatory">Code</a>
            </div>
          </div>
          <div class="tau-product-card">
            <span class="tau-kicker">CMOS Silicon · PQC</span>
            <h3>TauCore &amp; TauPQC-Guard</h3>
            <p>Bitwise <code>POPCNT³</code> kernel (5,989 CMOS cells, 8.95 pJ), Parseval–Walsh <em>Zero-RNG</em> spectrometry, and post-quantum physical assurance.</p>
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
            <p>Dual-clock ordinal Neural ODEs, directed triadic allostatic hypergraphs, Ordinal Sandwich bounds, and Criteria C1–C13.</p>
            <div class="tau-links">
              <a href="https://johelpadilla.github.io/pio-ai/">Studio</a>
              <a href="https://pypi.org/project/pio-ai/">PyPI</a>
              <a href="https://doi.org/10.5281/zenodo.24670307">DOI</a>
              <a href="https://github.com/johelpadilla/pio-ai">Code</a>
            </div>
          </div>
        </div>
        <div class="tau-product-grid">
          <div class="tau-product-card">
            <span class="tau-kicker">Python · 11 packages</span>
            <h3>PyPI Ecosystem</h3>
            <p>Verified suite: <code>systemictau</code>, <code>recd-clock</code>, <code>nested-recd</code>, <code>phi3-recd</code>, <code>taucore-silicon</code>, <code>pio-ai</code>, and more.</p>
            <div class="tau-links">
              <a href="https://pypi.org/user/johelpadilla/">PyPI Profile</a>
              <a href="https://doi.org/10.5281/zenodo.25104731">Manual DOI</a>
            </div>
          </div>
          <div class="tau-product-card">
            <span class="tau-kicker">Web · teaching</span>
            <h3>Academy Learning Tau</h3>
            <p>Streamlit platform (v1.1) for τ<sub>s</sub>, RECD, early-warning signals, and a reproducible lab. ES · EN · FR.</p>
            <div class="tau-links">
              <a href="https://academylearningtau.streamlit.app">App</a>
              <a href="https://doi.org/10.5281/zenodo.21301571">DOI</a>
              <a href="https://github.com/johelpadilla/academy-learning-tau">Code</a>
            </div>
          </div>
          <div class="tau-product-card">
            <span class="tau-kicker">macOS · Methods</span>
            <h3>Systemic Tau &amp; excess³</h3>
            <p>macOS desktop app for ordinal reporting and pre-specified order-3 synergy methods suite (excess³).</p>
            <div class="tau-links">
              <a href="https://github.com/johelpadilla/systemictau/releases">macOS</a>
              <a href="https://doi.org/10.5281/zenodo.21385937">excess³ DOI</a>
              <a href="https://github.com/johelpadilla/excess3">Code</a>
            </div>
          </div>
        </div>
        <p class="tau-section-more"><a href="software/">Full Software catalog →</a></p>
    design:
      columns: '1'

  - block: resume-biography-3
    id: profile
    content:
      username: me
      text: ''
      button:
        text: Download CV (PDF)
        url: uploads/resume.pdf
      headings:
        about: 'Profile'
        education: 'Education'
        interests: 'Research lines'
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
      title: 'Contact'
      text: |-
        <div class="tau-contact-block">
          <p class="tau-contact-lede">Collaborations, teaching, and inquiries about the Systemic Tau / RECD / PIO-AI program.</p>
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
            <a href="/academic-site/en/about/">About</a> ·
            <a href="/academic-site/cv/">CV</a> ·
            <a href="/academic-site/authors/me/">Author profile</a>
          </p>
        </div>
    design:
      columns: '1'
---
