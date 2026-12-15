---
layout: page
permalink: /publications/
title: Publications
description: Preprints and publications.
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

<p><sup>*</sup> Corresponding author</p>

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

<h2>Preprints</h2>

{% bibliography --query @*[abbr=arXiv] %}

<h2>Publications</h2>

{% bibliography --query @*[abbr!=arXiv] %}

</div>
