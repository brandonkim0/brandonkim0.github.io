---
layout: page
title: Patient Privacy
description: ICU Patient Data De-identification & Privacy Preservation
img: assets/img/5965148.png
importance: 1
category: data
related_publications: true
---

# Project Overview

Large healthcare datasets often contain very valuable, yet vulnerable clinical information that can support medical research, patient outcomes, and advance healthcare analytics. The more utility, the more sensitive. Patient information must be protected against unauthorized disclosure and re-identification, even for good-faith reasons. I aimed to protect not only the data, but the people. 

During my experience at SickKids Research Institute, I worked with [MIMIC-IV](https://physionet.org/content/mimiciv/3.1/), a large relational database containing intensive care unit (ICU) patient records. I led a project that focused solely on protecting the privacy of patients through privacy-conscious data prep and processing pipelines. The primary goals were to improve data quality, implement several methods of de-identification, and measure potential re-identification risk afterwards, all while preserving the analytical utility of the data for research and patient outcome improvement. 

# Data Description


<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/mimic mindmap.png" title="overview" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    MIMIC-IV structural overview
</div>


# De-identification & Identifiers


You can also put regular text between your rows of images, even citations {% cite einstein1950meaning %}.
Say you wanted to write a bit about your project before you posted the rest of the images.
You describe how you toiled, sweated, _bled_ for your project, and then... you reveal its glory in the next row of images.

<div class="row justify-content-sm-center">
    <div class="col-sm-8 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/6.jpg" title="example image" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm-4 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/11.jpg" title="example image" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    You can also have artistically styled 2/3 + 1/3 images, like these.
</div>

The code is simple.
Just wrap your images with `<div class="col-sm">` and place them inside `<div class="row">` (read more about the <a href="https://getbootstrap.com/docs/4.4/layout/grid/">Bootstrap Grid</a> system).
To make images responsive, add `img-fluid` class to each; for rounded corners and shadows use `rounded` and `z-depth-1` classes.
Here's the code for the last row of images above:

{% raw %}

```html
<div class="row justify-content-sm-center">
  <div class="col-sm-8 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/6.jpg" title="example image" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="col-sm-4 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/11.jpg" title="example image" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
```

{% endraw %}
