---
title: 'About'
date: 2026-12-21
type: landing
summary: 'Academic profile, research lines, and contact.'
aliases:
  - /en/about/

design:
  spacing: '3rem'

sections:
  - block: resume-biography-3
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
      title: 'Research program'
      text: |-
        Research centers on **Systemic Tau ($\tau_s$)**, the **Discrete Extramental Clock (RECD)**, and **Physics-Informed Ordinal AI (`PIO-AI`)**: ordinal algebra with edge cancellation ($\kappa$), intrinsic three-tick majority renormalization ($\lambda_{\mathrm{RECD}} = 3/2$, $\nu_{\mathrm{RECD}} = \ln 3 / \ln(3/2)$), simplicial Hodge clock-shear cohomology ($\lambda_{\mathrm{ST}} = 9/4$), exact Wijsman information bounds, and higher-order triadic synergy (**excess³ / `POPCNT³`**), verified across **27 Lean 4.14.0 modules** (`229` primary theorems / `397` `theorem` declarations, `0 sorry`) and deployed in **11 open-source PyPI packages**.

        The canonical philosophical and methodological architecture is the *[Summa Tau Sistemica](/academic-site/publications/summa-tau-sistemica/)* (Tomes **I–IV** closed in `v1.1` reading editions; **Tome V** on epidemiology and dengue in phase β). The formal and pedagogical synthesis is presented in the open two-volume pair *[The Theory of Systemic Tau](/academic-site/publications/theory-of-systemic-tau/)* (`10.5281/zenodo.25500615`) and *[An Introduction to Systemic Tau](/academic-site/publications/introduction-to-systemic-tau/)* (`10.5281/zenodo.25500897`), alongside the 495-page history and narrative monograph *[The Order Beneath the Clock](/academic-site/publications/the-order-beneath-the-clock/)* and the philosophical monograph *El acto de ser relacional-discreto*.

        ### Quick links
        - [Author profile](/academic-site/authors/me/) · [Publications](/academic-site/publications/) · [Projects](/academic-site/project/) · [Software](/academic-site/software/)
        - [ORCID](https://orcid.org/0000-0002-5797-6931) · [Google Scholar](https://scholar.google.com/citations?user=y5sLFVkAAAAJ&hl=en) · [GitHub](https://github.com/johelpadilla) · [PyPI](https://pypi.org/user/johelpadilla/)
        - [Zenodo Community (`tau-sistemic`)](https://zenodo.org/communities/tau-sistemic/) · [BibTeX 2026](/academic-site/uploads/BibTeX_Clean_2026.bib) · [CV PDF](/academic-site/uploads/resume.pdf)
        - Contact: [joel.padilla2@upr.edu](mailto:joel.padilla2@upr.edu)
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
      title: Languages
      username: me
---
