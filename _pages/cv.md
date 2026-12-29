---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* Ph.D in School of Earth and Space Sciences, Peking University, 2024
* B.S. in School of Earth and Space Sciences, Peking University, 2019

Research experience
======
* Bachelor project
  * Title: Electron- and ion-scale, nested magnetic cavities: Manifestation of cross-scale theta-pinches in space plasmas.
  * Supervisor: Prof. Xu-Zhi Zhou

* PhD project: Equilibrium model for magnetic structures
  * 2019.9-2021.2: Construct self-consistent kinetic models to describe the nested and helical magnetic cavities, respectively, and investigate the 90◦-concentrated and donut-shaped electron pitch angle distributions.
  * 2023.1-2023.7: Use the self-consistent kinetic model above to reconstruct an ion-vortex magnetic hole with reversed field direction.
  * Supervisor: Prof. Xu-Zhi Zhou

* PhD project: wave-particle interactions in near-Earth environments
  * 2022.5-2024.7: Use the MMS spacecraft measurements to identify coupled Landau and anomalous resonances from the direct observations.
  * 2022.5-2025.2: Understand the cross-scale energy transfer via multiple wave-particle interactions in the foreshock region.
  * 2023.10-2024.7: Understand the coupling between the whistler waves and the bow shock surface waves.
  * Supervisor: Prof. Xu-Zhi Zhou

* Postdoc project: wave-particle interactions in the solar wind
  * 2024.10-Now: Nonlinear interactions between ion cyclotron waves and solar wind protons.
  * 2025.7-Now: Falling-tone ICWs in the solar wind.
  * 2025.7-Now: Coupling between the ICWs and large-amplitude compressional waves.
  * Supervisor: Prof. Yuri V. Khotyaintsev

* Postdoc project: Understand kinetic-scale phenomena in the solar wind
  * 2025.1-2025.11: Use in situ observations and a kinetic equilibrium model to understand the ion-scale magnetic hole.
  * 2026.1-Now: Understand the reconnecting heliospheric current sheet
  * Supervisor: Prof. Yuri V. Khotyaintsev
  
Awards
======
* Cai Shidong Plasma Physics Award (Excellent PhD Thesis), Zhou Peiyuan Foundation, China, 2025
  * Awarded for an outstanding PhD thesis in plasma physics.
* [Kunioki Mima U30 Doctoral Scientist/Student Award](https://www.aappsdpp.org/AAPPSDPPF/U30awardtable.html), Division of Plasma Physics, Association of Asia Pacific Physical Societies (AAPPS-DPP), 2025
  * Awarded in the space plasma field "for contributions to advancing our understanding of nonlinear wave-particle interactions through spacecraft observations".

Skills
======
* Languages
  * Mandarin Chinese
  * fluent English
* Coding
  * Matlab
  * Python
  * IDL
  * Latex
  * Fortran

Publications
======
  <ul>{% for post in site.publications reversed %}{% unless post.coauthored %}
    {% include archive-single-cv.html %}
  {% endunless %}{% endfor %}</ul>

Co-authored papers
======
  <ul>{% for post in site.publications reversed %}{% if post.coauthored %}
    {% include archive-single-cv.html %}
  {% endif %}{% endfor %}</ul>
  
Talks
======
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html  %}
  {% endfor %}</ul>

