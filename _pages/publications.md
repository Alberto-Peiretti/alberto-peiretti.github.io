---
layout: page
permalink: /publications/
title: Research
description:
nav: true
nav_order: 2
---

<div class="publications">

<h2>Preprints</h2>

{% bibliography --query @*[status=preprint] %}

<h2>Publications and Accepted articles</h2>

{% bibliography --query @*[status=published] %}

</div>
