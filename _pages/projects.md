---
layout: page
title: Research Program
permalink: /projects/
description: Overview of the Levesque genome editing lab research program
nav: true
nav_order: 3
horizontal: false
---
<div style="text-align:center; margin:0 0 2rem;">
  <img src="/assets/img/Levesque_Lab_Logo_v19_crop.png" alt="Levesque Genome Editing Lab" style="max-width:420px; width:100%; height:auto;">
</div>
Our research program spans three main pillars, from technology development to gene and cell therapy applications.

{% include figure.liquid path="assets/img/Graphical_Program_v10.png" class="img-fluid rounded z-depth-1" %}
<div class="caption">Overview of the research program.</div>
<!-- pages/projects.md -->
<div class="projects">
{% if site.enable_project_categories and page.display_categories %}
  <!-- Display categorized projects -->
  {% for category in page.display_categories %}
  <a id="{{ category }}" href=".#{{ category }}">
    <h2 class="category">{{ category }}</h2>
  </a>
  {% assign categorized_projects = site.projects | where: "category", category %}
  {% assign sorted_projects = categorized_projects | sort: "importance" %}
  <!-- Generate cards for each project -->
  {% if page.horizontal %}
  <div class="container">
    <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% else %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
  {% endif %}
  {% endfor %}

{% else %}

<!-- Display projects without categories -->

{% assign sorted_projects = site.projects | sort: "importance" %}

  <!-- Generate cards for each project -->

{% if page.horizontal %}

  <div class="container">
    <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% else %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
  {% endif %}
{% endif %}
</div>
## Funding

We gratefully acknowledge the support of our funding agencies.

<div style="display:flex; flex-wrap:wrap; align-items:center; justify-content:center; gap:2.5rem; background:#ffffff; padding:1.75rem 2rem; border-radius:8px; margin-top:1.5rem;">
  <img src="/assets/img/Fondation_CHUQ.png" alt="Fondation du CHU de Québec" style="height:58px; width:auto; max-width:190px; object-fit:contain;">
  <img src="/assets/img/CRS.png" alt="Cancer Research Society" style="height:58px; width:auto; max-width:190px; object-fit:contain;">
  <img src="/assets/img/PRF.webp" alt="Fondation de la recherche pédiatrique" style="height:58px; width:auto; max-width:190px; object-fit:contain;">
  <img src="/assets/img/NSERC.svg" alt="Natural Sciences and Engineering Research Council of Canada" style="height:58px; width:auto; max-width:190px; object-fit:contain;">
  <img src="/assets/img/SickKids.png" alt="SickKids Foundation" style="height:58px; width:auto; max-width:190px; object-fit:contain;">
</div>
