---
layout: page
title: Morphology Analysis
description: Analyzing Morphology Differences Between Catfish Families
img: assets/img/lori.jpg
importance: 2
category: research
related_publications: false
---

# Project Overview

I conducted a quantitative research project for the [Royal Ontario Museum](https://www.rom.on.ca/) comparing cranial morphology across 35+ Loricariidae species from the [Hypostomini](https://en.wikipedia.org/wiki/Hypostominae) and [Peckoltini](https://en.wikipedia.org/wiki/Peckoltia) tribes. The study involved investigating morphological variation across the mandible, neurocranium, and suspensorium to identify differences between evolutionary lineages and their potential relationship to feeding habits.

I processed CT scan data using VGStudio and 3D Slicer, exported landmarks into CSV files, and used various custom R scripts to perform Principal Component Analysis (PCA) to compare species. 

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/PC1PNG.png" title="overview" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    PCA of Mandible
</div>

# Results

The analysis revealed distinct morphological clustering and showed that, due to genetic and environmental factors, the 2 species did undergo various structural changes throughout generations, but these did not lead to any significant functional changes.

You can view the full project and analysis [here]({{ '/assets/pdf/eeb498_final.pdf' | relative_url }}).
