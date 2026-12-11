---
layout: paper
title: "Estimating the COVID-19 Prevalence in Spain With Indirect Reporting via Open Surveys"
description: "Brief research report (Frontiers in Public Health, 2021) validating CoronaSurveys' indirect reporting (network scale-up) against Spain's ENE-COVID serology study. Participants report how many people they know in their region and how many of them had COVID-19, and prevalence is estimated as total cases over total reach. 999 responses (up to 100 per region, as of 20 April 2020) reached about 67,000 people. Per-region estimates correlate with seroprevalence at R² = 0.89, using a simple outlier filter. The surveys consistently underestimate seroprevalence by a uniform factor (about 46%, consistent with the roughly one third of seropositive cases that are asymptomatic), so the estimates can be corrected. About 50 responses per region are enough."
authors: ["Augusto Garcia-Agundez", "Oluwasegun Ojo", "Harold A. Hernández-Roig", "Carlos Baquero", "Davide Frey", "Chryssis Georgiou", "Mathieu Goessens", "Rosa E. Lillo", "Raquel Menezes", "Nicolas Nicolaou", "Antonio Ortega", "Efstathios Stavrakis", "Antonio Fernandez Anta"]
venue: "Frontiers in Public Health"
venue_type: journal
volume: 9
year: 2021
pub_date: "2021/04/09"
publisher: "Frontiers Media"
doi: "10.3389/fpubh.2021.658544"
pdf: /pdf/garciaagundez2021-covid-prevalence-spain-indirect-surveys-fpubh-published-ccby.pdf
pdf_version: "Published version (brief research report, article 658544), open access under CC BY 4.0."
other_versions:
  - label: "medRxiv preprint 2021.01.29.20248125 (January 2021)"
    url: "https://doi.org/10.1101/2021.01.29.20248125"
  - label: "HAL hal-03518670"
    url: "https://inria.hal.science/hal-03518670"
keywords: ["COVID-19", "prevalence estimation", "indirect reporting", "network scale-up method", "open surveys", "serology", "ENE-COVID", "Spain", "participatory surveillance", "pandemic sensing", "CoronaSurveys"]
abstract: |
  During the initial phases of the COVID-19 pandemic, accurate tracking has proven unfeasible. Initial estimation methods pointed toward case numbers that were much higher than officially reported. In the CoronaSurveys project, we have been addressing this issue using open online surveys with indirect reporting. We compare our estimates with the results of a serology study for Spain, obtaining high correlations (R squared 0.89). In our view, these results strongly support the idea of using open surveys with indirect reporting as a method to broadly sense the progress of a pandemic.
bibtex: |
  @article{GarciaAgundez21spain,
    author    = {Augusto Garcia-Agundez and Oluwasegun Ojo and Harold A. Hern{\'a}ndez-Roig and Carlos Baquero and Davide Frey and Chryssis Georgiou and Mathieu Goessens and Rosa E. Lillo and Raquel Menezes and Nicolas Nicolaou and Antonio Ortega and Efstathios Stavrakis and Antonio Fernandez Anta},
    title     = {Estimating the {COVID-19} Prevalence in {Spain} With Indirect Reporting via Open Surveys},
    journal   = {Frontiers in Public Health},
    volume    = {9},
    pages     = {658544},
    year      = {2021},
    doi       = {10.3389/fpubh.2021.658544}
  }
---

## Summary

Early in the pandemic, official counts badly underestimated COVID-19 cases, and mass testing was not feasible. This brief report tests whether **open, anonymous online surveys with indirect reporting**, as used in CoronaSurveys, can measure cumulative prevalence. It checks them against a gold standard: Spain's national **ENE-COVID serology study** (Pollán et al.; 61,075 participants, tested 27 April to 11 May 2020).

- **Indirect reporting (network scale-up).** Each participant picks a region and answers two questions:
  1. How many people in your area do you know the health condition of (the **reach** r)?
  2. How many of them were diagnosed with, or have symptoms of, COVID-19 (the **cases** c)?

  Regional prevalence is estimated as Σc / Σr, so a few responses cover many people.
- **Data handling.**
  - The survey runs on a private LimeSurvey instance. Responses are shuffled when aggregated daily for anonymity and published on GitHub.
  - Outliers are removed if the reach exceeds 1.5 times the interquartile range above the upper quartile (here, more than 175), or if more than a third of the reach are cases.
  - The analysis uses the latest (up to) 100 responses per region as of **20 April 2020**, about 14 days before the serology tests, to allow for antibody development. That gives **999 responses** reaching about **67,000 people**, about 75 contacts per participant, which fits Dunbar-style estimates.
- **Results.**
  - Across the Spanish regions, survey estimates correlate strongly with seroprevalence (**R² = 0.89**), and a Bland-Altman analysis shows good agreement.
  - About **50 responses per region** already give a reasonable estimate. Extra responses help mainly when they come from under-covered regions.
- **A consistent bias.** The surveys underestimate seroprevalence by a similar factor everywhere (about **46%**), plausibly because of asymptomatic cases, of which serology found about a third. This matches the direct-reporting Covid19Impact survey. Because the bias is uniform, estimates can be corrected.
- **Limitations.** Some regions had very few responses (9 in La Rioja, 16 in Navarra and Cantabria), and the outlier rules are heuristic.

## Cite this paper for

- **Validation of indirect-reporting (network scale-up) open surveys against a national serology study** (R² = 0.89 across Spanish regions).
- **Low-cost, rapid pandemic sensing**: about 50 responses per region suffice, and the underestimate is uniform and correctable.
- **Evidence for open online surveys as an early-pandemic surveillance tool** when testing is scarce.

## Implementations

- [GCGImdea/coronasurveys](https://github.com/GCGImdea/coronasurveys) holds the survey datasets used in the paper, per its data availability statement.

## Related papers (Carlos Baquero and co-authors)

- [CoronaSurveys: Using Surveys with Indirect Reporting to Estimate the Incidence and Evolution of Epidemics]({{ '/papers/coronasurveys-indirect-reporting-epidemics/' | relative_url }}). KDD 2020 Humanitarian Mapping workshop (arXiv), on the network scale-up method for epidemic monitoring in low- and middle-income countries.
- [Measuring Icebergs: Using Different Methods to Estimate the Number of COVID-19 Cases in Portugal and Spain]({{ '/papers/measuring-icebergs-covid-portugal-spain/' | relative_url }}). medRxiv 2020, the first CoronaSurveys report, comparing survey-based and fatality-based case estimates.
- [The CoronaSurveys System for COVID-19 Incidence Data Collection and Processing]({{ '/papers/coronasurveys-system/' | relative_url }}). Frontiers in Computer Science 2021, the system that collects and processes these surveys.
- [Using Survey Data to Estimate the Impact of the Omicron Variant on Vaccine Efficacy against COVID-19 Infection]({{ '/papers/omicron-vaccine-efficacy-survey-data/' | relative_url }}). Scientific Reports 2023, a later CoronaSurveys team study using direct-reporting symptom surveys (UMD Global CTIS).
- [Consistent Comparison of Symptom-based Methods for COVID-19 Infection Detection]({{ '/papers/symptom-based-covid-detection-comparison/' | relative_url }}). International Journal of Medical Informatics 2023, on estimating infection from survey symptoms.
