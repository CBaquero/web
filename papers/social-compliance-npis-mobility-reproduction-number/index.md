---
layout: paper
title: "Social Compliance With NPIs, Mobility Patterns, and Reproduction Number: Lessons From COVID-19 in Europe"
description: "Data-driven study of how COVID-19 non-pharmaceutical interventions (NPIs) shaped mobility, and how mobility shaped the effective reproduction number Rt, across 13 European countries (April 2020 to May 2021). It uses OxCGRT restrictions, Google and Facebook (UMD CTIS) mobility and mask data, and infection rates from a SIRD-based model. Per-country XGBoost models fill missing mobility and Rt data. K-means clustering separates Northern Europe (Finland, Norway, Sweden), with high compliance, from more variable Southern Europe. NPIs correlate strongly with mobility; mobility correlates more weakly with Rt, with delays."
authors: ["Daniele Baccega", "Jose Aguilar", "Carlos Baquero", "Antonio Fernández Anta", "Juan Marcos Ramirez"]
venue: "IEEE Access"
venue_type: journal
volume: 13
firstpage: 134357
lastpage: 134375
year: 2025
pub_date: "2025/07/07"
publisher: "IEEE"
doi: "10.1109/ACCESS.2025.3586508"
pdf: /pdf/baccega2025-npi-compliance-mobility-access-published-ccby.pdf
pdf_version: "Published version, open access under the Creative Commons Attribution 4.0 License (CC BY 4.0)."
other_versions:
  - label: "Preprint on medRxiv, January 2025 (CC BY-ND), an earlier version"
    url: "https://doi.org/10.1101/2025.01.10.25320334"
keywords: ["COVID-19", "non-pharmaceutical interventions", "mobility", "effective reproduction number", "social compliance", "XGBoost", "K-means clustering", "OxCGRT", "Google mobility", "UMD Global CTIS", "Europe"]
abstract: |
  Non-pharmaceutical interventions (NPIs), such as lockdowns, travel restrictions, and social distancing mandates, play a critical role in controlling the spread of infectious diseases by shaping human mobility patterns. Using COVID-19 as a case study, this research investigates the relationships between NPIs, mobility, and the effective reproduction number (Rt) across 13 European countries. We employ XGBoost regression models to estimate missing mobility data from NPIs and missing Rt values from mobility, achieving high accuracy. Additionally, using clustering techniques, we uncover national distinctions in social compliance. Northern European countries demonstrate higher adherence to NPIs than Southern Europe, which exhibits more variability in response to restrictions. These differences highlight the influence of cultural and social norms on public health outcomes. In general, our analysis reveals a strong correlation between NPIs and mobility reductions, highlighting the immediate impact of restrictions on population movement. However, the relationship between mobility and Rt is weaker and more nuanced, reflecting the time delays involved, as changes in mobility take time to influence transmission rates. These results underscore the interdependence of restrictions, mobility, and disease spread while demonstrating the potential for data-driven approaches to guide policy decisions. Our approach offers valuable insights for optimizing public health strategies and tailoring interventions to diverse cultural contexts during future health crises.
bibtex: |
  @article{BaccegaABAR25,
    author    = {Daniele Baccega and Jose Aguilar and Carlos Baquero and Antonio Fern{\'{a}}ndez Anta and Juan Marcos Ramirez},
    title     = {Social Compliance With {NPIs}, Mobility Patterns, and Reproduction Number: Lessons From {COVID-19} in Europe},
    journal   = {{IEEE} Access},
    volume    = {13},
    pages     = {134357--134375},
    year      = {2025},
    doi       = {10.1109/ACCESS.2025.3586508}
  }
---

## Summary

How did **non-pharmaceutical interventions** (NPIs: lockdowns, closures, travel limits, distancing) change people's movement, and how did movement change transmission? The study links three kinds of data for **13 European countries**: Finland, Norway, Sweden, Belgium, Ireland, the UK, France, Germany, Austria, Italy, Greece, Spain and Portugal. The main window runs from 29 April 2020 to 19 May 2021, after which the survey questions changed.

- **Data.**
  - **Restrictions:** the Oxford COVID-19 Government Response Tracker (OxCGRT) and its stringency index.
  - **Mobility:** Google Community Mobility Reports (workplaces, transit stations, recreation, residential, grocery) and Facebook-based mobility and mask-wearing answers from the **University of Maryland Global COVID-19 Trends and Impact Survey (CTIS)**. The Google and Facebook mobility measures were confirmed to correlate strongly.
  - **Transmission:** infection rates, similar to Rt, extracted with **Sybil**, a machine-learning approach based on a SIRD model with waning immunity.
- **Methods.**
  - Three ratios capture compliance and impact: **StringencyOnMobility**, **MobilityOnInfRates** and **StringencyOnInfRates**.
  - **K-means** clustering (with CONNECTOR for comparison in the supplementary material) groups countries by these ratios.
  - **XGBoost** regression models, one per country, estimate missing mobility from restrictions and missing Rt from mobility. Five-fold cross-validation gives low RMSE and NMAE.
- **Findings.**
  - **NPIs correlate strongly with reduced mobility.**
  - **Mobility correlates more weakly with Rt**, in a more nuanced way, because changes in movement take time to affect transmission.
  - Clustering on StringencyOnMobility separates **Northern Europe** from the **South**. Finland, Norway and Sweden form their own cluster, with consistently high adherence. Southern countries respond to restrictions more variably.
  - The authors read these differences as reflecting cultural and social norms, and argue for interventions tailored to each country's context.
- **Limitations, as stated by the authors.** The study covers Europe only, and mostly the early pandemic, before variants and vaccination; it trains a separate model per country; and it does not deeply analyse economic or psychological factors.

## Cite this paper for

- **Quantifying the NPI → mobility → Rt chain for COVID-19 in Europe**: a strong link from restrictions to mobility, and a weaker, delayed link from mobility to transmission.
- **Differences in social compliance across countries**: clustering separates Northern Europe (Finland, Norway, Sweden), with high adherence, from more variable Southern Europe.
- **Filling gaps in epidemic data with XGBoost**: missing mobility estimated from restrictions, and missing Rt from mobility.

## Implementations

- [qBioTurin/mobility-study](https://github.com/qBioTurin/mobility-study) is the paper's analysis code in R, with a Dockerfile and a `reproduce.sh` script.
- [GCGImdea/coronasurveys](https://github.com/GCGImdea/coronasurveys) holds the aggregated UMD Global CTIS survey data used in the study. The microdata cannot be shared.

## Related papers (Carlos Baquero and co-authors)

- [Consistent Comparison of Symptom-based Methods for COVID-19 Infection Detection]({{ '/papers/symptom-based-covid-detection-comparison/' | relative_url }}). International Journal of Medical Informatics 2023, which compares 15 symptom-based detection methods on UMD-CTIS data.
- [The CoronaSurveys System for COVID-19 Incidence Data Collection and Processing]({{ '/papers/coronasurveys-system/' | relative_url }}). Frontiers in Computer Science 2021, also with Antonio Fernández Anta. Its public repository hosts the aggregated CTIS data used here.
