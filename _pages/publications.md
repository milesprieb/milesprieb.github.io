---
layout: page
permalink: /publications/
title: publications/patents
nav: true
nav_order: 3
---
<!-- _pages/publications.md -->
<div class="publications">

  <h2 class="year">Publications</h2>
  {% bibliography -f {{ site.scholar.bibliography }} -q @*[key=10.1145/3379350.3416177]* %}

  <h2 class="year">Patents</h2>
  {% bibliography -f {{ site.scholar.bibliography }} -q @*[key^=patent]* %}

</div>
