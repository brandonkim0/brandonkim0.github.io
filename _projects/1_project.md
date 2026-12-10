---
layout: page
title: Patient Privacy
description: ICU Patient Data De-identification & Privacy Preservation
img: assets/img/5965148.png
importance: 1
category: data
related_publications: false
---

# Project Overview

Large healthcare datasets often contain very valuable, yet vulnerable clinical information that can support medical research, patient outcomes, and advance healthcare analytics. The more utility, the more sensitive. Patient information must be protected against unauthorized disclosure and re-identification, even for good-faith reasons. I aimed to protect not only the data, but the people. 

During my experience at SickKids Research Institute, I worked with [MIMIC-IV](https://physionet.org/content/mimiciv/3.1/), a large relational database containing intensive care unit (ICU) patient records. I led a project that focused solely on protecting the privacy of patients through privacy-conscious data prep and processing pipelines. The primary goals were to improve data quality, implement several methods of de-identification, and measure potential re-identification risk afterwards, all while preserving the analytical utility of the data for research and patient outcome improvement. 

# Data Description

MIMIC-IV contains all ICU-relevant data, and with that comes direct and indirect methods to identify a patient. The dataset includes data masking for the patients, but allows for combinations of data points pointing to certain individuals due to the lack of de-identification, especially in rare disease cases. The dataset is a relational database that includes all of the below subsets to be used by researchers and physicians to help improve patient outcomes.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        <a href="{{ '/assets/img/mimic_mind2.png' | relative_url }}"
           data-glightbox="title: MIMIC-IV structural overview">
            {% include figure.liquid loading="eager" path="assets/img/mimic_mind2.png" title="overview" class="img-fluid rounded z-depth-1" %}
        </a>
    </div>
</div>
<div class="caption">
    MIMIC-IV structural overview
</div>


# De-identification Methodology

The main goal was to keep the utility of the data while protecting it at the same time. First, I identified the direct and indirect identifiers, transforming or removing them as necessary using hashing techniques/other pseudonymization methods. Dates were transformed by shifting and adding perturbation using upper and lower limits. I used generalization for qualitative quasi-identifiers to reduce re-identification risk.

This approach balanced privacy with utility, and it allowed for efficient de-identification and was validated/backtested on synthetic patient data. 

Throughout this project, I adhered to the [Health Insurance Portability and Accountability Act (HIPAA)](https://www.cdc.gov/phlp/php/resources/health-insurance-portability-and-accountability-act-of-1996-hipaa.html) and the [Personal Health Information Protection Act (PHIPA)](https://www.ontario.ca/laws/statute/04p03) as much as possible by de-identifying the identifiers these acts deem as vulnerable.

# Re-identification Risk

I completed an exploratory re-identification risk assessment by evaluating patient record uniqueness and the potential for specific singling out within the dataset before/after de-identification/masking. I gave particular attention to the quasi-identifiers that may result in identification when used in combination. I analyzed the uniqueness based on the identifiers that were deemed the most identifiable by physicians on my team and tried to find the high-risk re-identification identifiers and reevaluate my de-identification methods for them. This general assessment also weighed the trade-off between overly de-identifying the data and utility.


<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/mind-map3.png" title="overview" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    De-identification and Re-identification Methodology
</div>
