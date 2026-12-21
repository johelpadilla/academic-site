---
title: 'Sobre mí · About'
date: 2026-12-21
type: landing
summary: 'Perfil académico, líneas de investigación y contacto.'
aliases:
  - /about/
  - /sobre/
  - /perfil/

design:
  spacing: '3rem'

sections:
  - block: resume-biography-3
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
          enable: true
          style: orbs
          animation: none
          intensity: subtle
          orb_count: 2
          colors:
            - "primary-500/10"
            - "secondary-500/8"
      name:
        size: md
      avatar:
        size: large
        shape: circle

  - block: markdown
    id: about-detail
    content:
      title: 'Programa de investigación'
      text: |-
        El trabajo se articula en torno a **Systemic Tau ($\tau_s$)**, el **Reloj Extramental Discreto (RECD)** y la **IA Ordinal Informada por la Física (`PIO-AI`)**: álgebra ordinal con cancelación por arista ($\kappa$), renormalización intrínseca por mayoría ($\lambda_{\mathrm{RECD}} = 3/2$, $\nu_{\mathrm{RECD}} = \ln 3 / \ln(3/2)$), cohomología simplicial de Hodge de relojes locales ($\lambda_{\mathrm{ST}} = 9/4$), límites exactos de información de Wijsman y dependencia sinérgica de orden superior (**excess³ / `POPCNT³`**), verificados en **27 módulos de Lean 4.14.0** (`229` teoremas primarios / `397` declaraciones `theorem`, `0 sorry`) y desplegados en **11 paquetes abiertos en PyPI**.

        La arquitectura filosófica y metodológica canónica reside en la *[Summa Tau Sistemica](/academic-site/publications/summa-tau-sistemica/)* (Tomos **I–IV** cerrados en edición `v1.1`; **Tomus V** sobre epidemiología y dengue en fase β). La síntesis matemática formal y docente se presenta en el díptico abierto *[The Theory of Systemic Tau](/academic-site/publications/theory-of-systemic-tau/)* (`10.5281/zenodo.25500615`) y *[An Introduction to Systemic Tau](/academic-site/publications/introduction-to-systemic-tau/)* (`10.5281/zenodo.25500897`), junto al libro de historia y divulgación *[The Order Beneath the Clock](/academic-site/publications/the-order-beneath-the-clock/)* (495 págs.) y la monografía filosófica poliana *El acto de ser relacional-discreto*.

        ### Enlaces rápidos
        - [Perfil de autor](/academic-site/authors/me/) · [Publicaciones](/academic-site/publications/) · [Proyectos](/academic-site/project/) · [Software](/academic-site/software/)
        - [ORCID](https://orcid.org/0000-0002-5797-6931) · [Google Scholar](https://scholar.google.com/citations?user=y5sLFVkAAAAJ&hl=en) · [GitHub](https://github.com/johelpadilla) · [PyPI](https://pypi.org/user/johelpadilla/)
        - [Comunidad Zenodo (`tau-sistemic`)](https://zenodo.org/communities/tau-sistemic/) · [BibTeX 2026](/academic-site/uploads/BibTeX_Clean_2026.bib) · [CV PDF](/academic-site/uploads/resume.pdf)
        - Contacto: [joel.padilla2@upr.edu](mailto:joel.padilla2@upr.edu)
    design:
      columns: '1'

  - block: resume-experience
    content:
      username: me
    design:
      date_format: 'January 2006'
      is_education_first: false

  - block: resume-skills
    content:
      title: Skills
      username: me

  - block: resume-languages
    content:
      title: Idiomas · Languages
      username: me
---
