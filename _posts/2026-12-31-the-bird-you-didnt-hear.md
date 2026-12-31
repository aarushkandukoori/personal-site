---
title: "The Bird You Didn't Hear"
date: 2026-12-31 14:00:00 -05:00
categories: [Writing, Research]
tags: [statistics, simulation, birds, calibration, ecology, building-in-public]
image:
  path: /assets/img/previews/the-bird-you-didnt-hear.png
  alt: "Of 200 places where a map gave an 85 percent chance of a bird, 172 had one and 69 were heard on one visit."
  hide: true
---

I made a bird map that was right, then checked it by listening. At the 200 places where it was most confident, it promised a bird about 85% of the time. 172 of them had one. I heard 69.

The birds are simulated, so I know where every one of them is. Outdoors, nobody gets the answer key. Here it is in 59 seconds.

<video controls playsinline preload="metadata" width="100%" style="border-radius:12px" poster="/assets/files/research/the-bird-you-didnt-hear/poster.jpg" aria-label="A 59 second silent film with on-screen text showing how a correct bird map looks wrong when birds are missed">
  <source src="/assets/files/research/the-bird-you-didnt-hear/film.mp4" type="video/mp4">
</video>

### Why I was making up birds

Software that names a bird from its song can also use a map of where each species tends to live. I read [a recent paper](https://arxiv.org/abs/2609.35863) on combining the two and got stuck on a smaller question: is the map any good?

The obvious check is to go outside. If the map says 85%, about 85 out of 100 of those places should have the bird. But birds don't sing on request. Mine get heard on 40% of visits.

### A right map with a bad grade

I made 2,000 places. The map expected 856 birds and there were 850. One visit to each place found 351.

<figure class="ml-figure" markdown="0">
  <img src="{% include asset-url.html path='/assets/img/research/the-bird-you-didnt-hear/figure.svg' %}" alt="Ten wires, one for each group of 200 places. The birds really there sit close to what the map said. The birds heard on one visit sit far to the left, and the gap grows from 4 points to 52." style="width:100%;max-width:560px;display:block;margin:auto" loading="lazy">
  <figcaption>Each wire is 200 places. The gap is widest where the map is most sure of itself.</figcaption>
</figure>

Averaged over 20 fresh simulations, the map looks off by about 26 percentage points after one visit. Graded against where the birds really are, it's off by about 2.

Tap a place to listen. Tap again if you hear nothing.

<iframe
  class="interactive-embed"
  src="/assets/files/research/the-bird-you-didnt-hear/explorer.html"
  title="Listen for hidden birds"
  sandbox="allow-scripts"
  width="100%"
  scrolling="no"
  loading="lazy"
></iframe>

### Silence is hard to read

Going back helps. After four visits I'd found 754 of the 850. Ecologists know this problem well, and [a 2002 paper](https://doi.org/10.1890/0012-9658(2002)083[2248:ESORWD]2.0.CO;2) shows how repeat visits let you estimate what you missed.

My birds were easy, though. Every one was equally likely to be heard. Real ones sit near loud roads, or just sing less. If the quiet places are quiet for a reason, how many visits would it take before you trusted the map?

*Small print: all simulated, with no real birds, recordings or published maps. Counts come from one run; the 26 and 2 average 20 runs. Real recordings also have false alarms, and mine had none.*

<script defer src="/assets/js/interactive-embed-resize.js"></script>
