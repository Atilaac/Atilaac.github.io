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
* Ph.D in Materials Science and Engineering, [Friedrich-Alexander-Universität Erlangen-Nürnberg](https://www.fau.eu), 2023
* M.Sc. Physics and new technologies, [Hassan II university](https://www.univh2c.ma), 2017
* B.Sc. Physics and applications, [Hassan II university](https://www.univh2c.ma), 2015

Work experience
======
* Jun 2026 - present: Staff scientist @ Federal Institute for Materials Research and Testing (BAM)

* Jan 2025 - Jun 2026: Postdoctoral scientist @ Federal Institute for Materials Research and Testing (BAM)
  * Design automated workflows for various atomistic simulations
  * Develop analysis tools for interpreting atomistic simulation data
  * Conduct simulations to investigate the mechanisms behind intermittent aging in glasses
  * Work on topics related to glasses, including bioactive glasses, metallic glasses, and mechanical properties.

* Jul 2022 - Dec 2024: Postdoctoral Research Associate @ Saarland University
  * Performed atomistic simulations that uncovered new mechanisms of ice friction 
  * Conducted the largest realistic atomistic simulations of nanoindentation in metallic glasses, revealing a potential link between the fragile-to-strong liquid transition and room-temperature mechanical behavior
  * Led side projects on the mechanical properties of glasses, bioactivity, phase separation in oxide glasses, and machine learning approaches to segregation spectrum analysis
  * Served as a teaching assistant for five semesters, delivering two hours of lectures and two hours of tutorials per week to master’s students
  * Created lecture content from scratch in theoretical materials physics and computational materials physics
  * Designed and led tutorials, wrote exam questions, and supervised students throughout the courses

* Jul 2021 - Dec 2022: Guest Scientist @ Max Planck Institute for Sustainable Materials

* Apr 2018 - Apr 2022: Research Associate @ Friedrich-Alexander-Universität Erlangen-Nürnberg
  * Performed atomistic simulations to uncover the origins of structural anisotropy in oxide glasses
  * Studied the impact of defects on the mechanical behavior of oxide glasses
  * I contributed to side projects on the mechanisms of dislocation motion in Laves phases, bioactivity in oxide glasses, and some other topics related to glasses.
  * Participated as a teaching assistant in lectures by leading tutorial sessions and pre-courses on Linux and atomistic simulations
  
Software
======
* [**amorphouspy**](https://github.com/glasagent/amorphouspy) — End-to-end workflows for computational glass science, covering structure generation, melt-quench simulations with LAMMPS, and property calculation (elastic moduli, viscosity, CTE). Lead developer; collaboration with BAM, Schott AG, and MPI-SusMat.
* [**journalfig**](https://github.com/Atilaac/journalfig) — Publication-ready matplotlib themes for twelve scientific publishers, with exact column widths, compliant fonts, and one string to retarget a figure. Sole developer and maintainer. `pip install journalfig`

Publications
======
  <ul class="cv-list">{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
  
Talks
======
  <ul class="cv-list">{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html  %}
  {% endfor %}</ul>
  
Teaching
======
  {% assign courses = site.teaching | sort: "path" | group_by: "title" %}
  <ul class="cv-list">{% for course in courses %}
    <li class="cv-item">
      <span class="cv-item__title">{{ course.name }}</span>
      <p class="cv-item__meta">{{ course.items.first.type }}, {{ course.items.first.venue }} · {% for post in course.items %}<a href="{{ post.url }}">{{ post.semester }}</a>{% unless forloop.last %}, {% endunless %}{% endfor %}</p>
    </li>
  {% endfor %}</ul>
  
Service
======
* I reviewed 90+ papers for different journals (e.g., Nature Physics, Nature Communications, NPJ Computational Materials, Journal of Non-Crystalline Solids, Acta Materialia, Journal of Applied Physics, Journal of Materials Science, Scientific Reports, Applied Physics Letters, Chemistry - An Asian Journal, Journal of the American Ceramic Society, Physical Review E, The Journal of Physical Chemistry)
