---
layout: page
title: Bikeshare Analysis
description: Analyzing Bikeshare Usage Against Weather/Climate
img: assets/img/bike.png
importance: 3
category: data
related_publications: false
---

# Project Overview

In city life, a lot of people prefer to take public transit or bikeshare over driving due to increasing gas costs, traffic, and parking costs. Since Bikeshare is becoming increasingly popular, we decided to do a project analyzing public City of Toronto Bikeshare data to potentially give insights into policies that may be put in place to both reduce costs and increase Bikeshare usage!

One of the first data points we looked at was trip duration to get a high-level understanding of what type of people correspond to each level of trip duration.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/duration.png" title="overview" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Average Trip Duration
</div>

# Methods

We wrangled and integrated Toronto Bikeshare ridership data with historical weather records, performing all types of feature engineering and aggregation to get a clean joint dataset. We applied various statistical models and eventually visualized the distributions. This allowed for a good correlation and comparison of how users are affected by weather, and the potential insights we can gather from that.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/temp.png" title="overview" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Temperature vs. Trip Duration
</div>

# Results

After analyzing, we identified a very strong positive relationship between temperature and overall Bikeshare ridership, as predicted in the hypothesis. Although obvious, certain trends were not as intuitive as others, and we found out that membership type plays a large role in ridership tendencies. The actionable findings that can be applied to help both the users and the city are to target membership advertisements/campaigns and increase bike supply during certain weather, seasonal, and location-based days.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/month.png" title="overview" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Monthly Trip Duration Trend
</div>

You can view the full report [here]({{ '/assets/pdf/Bikeshare Analysis Report final.pdf' | relative_url }}) and raw analysis [here]({{ '/assets/jupyter/Bikeshare_group_6.ipynb' | relative_url }}).
