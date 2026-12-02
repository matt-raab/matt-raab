---
layout: page
title: Projects
permalink: /projects/
nav: true
nav_order: 3
---
<link rel="stylesheet" href="{{ '/assets/css/portfolio-modern.css' | relative_url }}">
<div class="portfolio-modern">
<section class="portfolio-gallery">
<p class="portfolio-kicker">Selected work</p>
<h1>Projects &amp; <span>case studies.</span></h1>
<p>Applied research and design across urban planning, spatial analysis and public health.</p>
<div class="portfolio-grid">
{% assign sorted_projects = site.projects | sort: 'importance' %}
{% for project in sorted_projects %}
<a class="portfolio-card" href="{{ project.url | relative_url }}">
{% if project.img %}<img src="{{ project.img | relative_url }}" alt="" loading="lazy">{% endif %}
<div><p class="portfolio-kicker">{{ project.category | replace: '-', ' ' }}</p><h3>{{ project.title }}</h3><p>{{ project.description }}</p><span class="portfolio-card-link">Explore project →</span></div>
</a>
{% endfor %}
</div>
</section>
</div>
