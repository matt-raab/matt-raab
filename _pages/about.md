---
layout: page
title: about
permalink: /
---
<link rel="stylesheet" href="{{ '/assets/css/portfolio-modern.css' | relative_url }}">
<div class="portfolio-modern">
<section class="portfolio-hero">
<div class="portfolio-intro">
<p class="portfolio-kicker">Urban planning / GIS / Public health / Energy resilience</p>
<h1>People, Places,<br>and <span>Healthier Cities.</span></h1>
<p>I'm Matt Raab, an urban planning and public health practitioner with experience in grid-independent energy projects. My interests center on how the built environment, infrastructure, and public policy affect everyday health and quality of life.</p>
<div class="portfolio-actions"><a class="portfolio-primary" href="{{ '/projects/' | relative_url }}">View projects →</a><a class="portfolio-secondary" href="#about-me">About me</a></div>
</div>
<div class="portfolio-portrait"><img src="{{ '/assets/img/matt-image01.png' | relative_url }}" alt="Matt Raab"></div>
</section>
<section class="portfolio-featured"><div><p class="portfolio-kicker">Selected work</p><h2>Featured projects</h2><p>Applied planning, spatial analysis and public health.</p><a href="{{ '/projects/' | relative_url }}">View all projects →</a></div>
<div class="portfolio-grid">
{% assign featured = site.projects | sort: 'importance' %}
{% for project in featured limit: 3 %}
<a class="portfolio-card" href="{{ project.url | relative_url }}"><img src="{{ project.img | relative_url }}" alt=""><div><h3>{{ project.title }}</h3><p>{{ project.description }}</p></div></a>
{% endfor %}
</div></section>
<section id="about-me" class="portfolio-about" markdown="1">
## About me

I studied international agricultural trade as an undergraduate. While studying abroad in the Netherlands, I saw how everyday cycling was part of life for people of all ages. That experience helped me recognize the connection between how communities are designed and how people live and stay healthy. After three years of working, I returned to school to pursue master's degrees in public health and urban planning.

My projects explore pedestrian and bicycle safety, geographic information systems, housing, green space, and public health programs. I value practical solutions that connect research, community priorities, and implementation.

Outside work, I enjoy tennis, the gym, reading history and social science, and spending time outdoors.

[Download résumé (March 2025)]({{ '/assets/original/resume/Matt_Raab_resume.pdf' | relative_url }}) · [GitHub](https://github.com/matt-raab)
</section>
</div>
