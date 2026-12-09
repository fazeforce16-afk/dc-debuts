---
title: Then and Now
layout: page
permalink: /compare.html
---

## Then and Now

Drag the slider to compare a hero's first cover with a later issue that defined them. It's a quick way to see how much DC's cover art changed over the years.

<link rel="stylesheet" href="https://cdn.knightlab.com/libs/juxtapose/latest/css/juxtapose.css">

{% assign pairs = "Superman|dcd_01|1938|dcd_21|1993;Batman|dcd_02|1939|dcd_17|1986;Wonder Woman|dcd_09|1941|dcd_18|1987;The Flash|dcd_03|1940|dcd_10|1956;Green Lantern|dcd_06|1940|dcd_12|1959;Robin to Nightwing|dcd_04|1940|dcd_45|1996" | split: ";" %}
{% for pair in pairs %}{% assign p = pair | split: "|" %}
### {{ p[0] }}: {{ p[2] }} vs. {{ p[4] }}

<div class="compare-wrap mb-5">
  <div class="juxtapose" data-startingposition="50%" data-animate="true">
    <img src="{{ '/assets/img/compare/' | append: p[1] | append: '.jpg' | relative_url }}" data-label="{{ p[2] }}" alt="{{ p[0] }} cover from {{ p[2] }}">
    <img src="{{ '/assets/img/compare/' | append: p[3] | append: '.jpg' | relative_url }}" data-label="{{ p[4] }}" alt="{{ p[0] }} cover from {{ p[4] }}">
  </div>
</div>
{% endfor %}

These sliders were made with [JuxtaposeJS](https://juxtapose.knightlab.com/) from Northwestern University's Knight Lab.

<script src="https://cdn.knightlab.com/libs/juxtapose/latest/js/juxtapose.min.js"></script>
