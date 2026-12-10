---
layout: page
title: Retail Payments Analysis
description: Fraud Detection, Sales Analytics, Forecasting
img: assets/img/finance.jfif
importance: 2
category: data
related_publications: false
---

# Project Overview

I developed an end-to-end financial analytics project to help a local small business evaluate payment activity, monitor financial performance, and monitor potential fraud. The project combined transaction data analysis, statistical modelling, and predictive analysis to visualize trends. The main objective was to turn raw data into actionable, impactful insights that could support overall business health.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/ticket.png" title="overview" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Transactions vs. Sales by Ticket Size
</div>

# Methods

I used various libraries in Python for data cleaning and transformation, and SQL for organizing and structuring the data using a star schema. I implemented many automated data quality checks and validation methods backtested on synthetic transaction data. 

For modelling, I conducted exploratory and statistical analysis using multiple linear regression, hypothesis testing, and non-parametric methods to evaluate sales trends and payment behaviour. For the fraud detection method, I used a rule-based fraud detection model and scored it based on risk factors. 

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/results.png" title="overview" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Various Methods Used and Their Conclusions
</div>

# Results

I successfully identified statistically significant positive weekly trends and changes in payment behaviour. This resulted in real, actionable steps to increase revenue, such as higher/lower employee scheduling to reduce costs, product pricing, and payment method policy changes! 

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/weekly.png" title="overview" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Sales Trend
</div>

