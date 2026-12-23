---
layout: page
permalink: /publications/
title: publications
description: Publications by year, followed by papers under review.
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

{% bibliography --query @*[status!=review] %}

{% include under_review.liquid %}

</div>
