---
layout: paper
title: "Measuring Icebergs: Using Different Methods to Estimate the Number of COVID-19 Cases in Portugal and Spain"
description: "medRxiv preprint (April 2020), the first report of the CoronaSurveys project. With laboratory testing limited, official confirmed cases understated the COVID-19 epidemic. It compares three estimates of the true number of cases in Portugal and Spain up to late March 2020: cumulative deaths times 400, a delay-corrected case fatality ratio calibrated to Wuhan's 1.38% (implying testing coverage of about 19% in Portugal and 4.7% in Spain), and open anonymous surveys with indirect reporting. The surveys ask how many people the respondent knows in an area and how many of them had COVID-19 symptoms, and the ratio is extrapolated to the population after outlier removal. The survey estimates track the fatality-based ones (higher in Portugal, close to them in Spain) and are much nearer the likely true scale than official counts."
authors: ["Carlos Baquero", "Paolo Casari", "Antonio Fernández Anta", "Davide Frey", "Augusto Garcia-Agundez", "Chryssis Georgiou", "Raquel Menezes", "Nicolas Nicolaou", "Oluwasegun Ojo", "Paul Patras"]
venue: "medRxiv 2020.04.20.20073056"
venue_type: preprint
year: 2020
pub_date: "2020/04/23"
publisher: "Cold Spring Harbor Laboratory (medRxiv)"
report_number: "medRxiv 2020.04.20.20073056"
doi: "10.1101/2020.04.20.20073056"
pdf: /pdf/baquero2020-measuring-icebergs-covid-medrxiv-ccby.pdf
pdf_version: "Authors' preprint (medRxiv v1, posted 23 April 2020), licensed CC BY 4.0. Not peer reviewed."
other_versions:
  - label: "medRxiv page"
    url: "https://doi.org/10.1101/2020.04.20.20073056"
keywords: ["COVID-19", "SARS-CoV-2", "case estimation", "underreporting", "case fatality ratio", "open surveys", "indirect reporting", "crowdsourcing", "network scale-up", "Portugal", "Spain", "CoronaSurveys", "privacy"]
abstract: |
  The world is suffering from a pandemic called COVID-19, caused by the SARS-CoV-2 virus. The different national governments have problems evaluating the reach of the epidemic, having limited resources and tests at their disposal. Hence, any means to evaluate the number of persons with symptoms compatible with COVID-19 with reasonable level of accuracy is useful. In this paper we present the initial results of the @CoronaSurveys project. The objective of this project is the collection and publication of data concerning the number of people that show symptoms compatible with COVID-19 in different countries using open anonymous surveys. While this data may be biased, we conjecture that it is still useful to estimate the number of infected persons with the COVID-19 virus at a given point in time in these countries, and the evolution of this number over time. We show here the initial results of the @CoronaSurveys project in Spain and Portugal.
bibtex: |
  @article{Baquero20icebergs,
    author  = {Carlos Baquero and Paolo Casari and Antonio Fern{\'a}ndez Anta and Davide Frey and Augusto Garcia-Agundez and Chryssis Georgiou and Raquel Menezes and Nicolas Nicolaou and Oluwasegun Ojo and Paul Patras},
    title   = {Measuring Icebergs: Using Different Methods to Estimate the Number of {COVID-19} Cases in {Portugal} and {Spain}},
    journal = {medRxiv},
    year    = {2020},
    note    = {Preprint 2020.04.20.20073056},
    doi     = {10.1101/2020.04.20.20073056}
  }
---

## Summary

In March 2020, testing was scarce, so official confirmed COVID-19 counts showed only the tip of the iceberg. This first report of the **CoronaSurveys** project compares several ways of estimating the true number of cases in **Portugal and Spain**, in data up to 29 March 2020.

- **Fatality-based estimates.**
  - **Delay-corrected case fatality ratio (cCFR).** Correcting for the delay from symptoms to death, and assuming Wuhan's CFR of **1.38%**, gives the share of cases actually confirmed: about **19% in Portugal and 4.7% in Spain**. Official counts are scaled up accordingly.
  - **Deaths × 400.** A gross estimate that multiplies cumulative deaths by 400.
- **Open anonymous surveys with indirect reporting.**
  - Respondents choose a geographic area and answer two questions: how many people they know there (whose health they likely know), and how many of those had COVID-19 symptoms or a diagnosis.
  - No personal data is collected. Each answer covers a large social circle, often hundreds of people.
  - Outliers are removed (reach beyond 1.5 times the interquartile range above the upper quartile, or more than 30% reported cases), and the case ratio is extrapolated to the population.
  - Early Twitter polls, which did not ask for reach, assume 150 contacts per respondent (the Dunbar number). Later rounds used Google Forms.
- **Results.**
  - In **Portugal**, the survey estimates are higher than the fatality-based ones, likely overestimates, but follow the same trend.
  - In **Spain**, where the gap between official and fatality-based numbers is even wider, the survey estimates come **very close to the fatality-based estimates**.
  - In both countries, they are much closer to the likely true scale than official counts.
- **Takeaway.** Simple, privacy-preserving surveys can give timely, meaningful estimates, especially where digital infrastructure is good but laboratory capacity is limited. By the time of writing, the project ran surveys for 24 countries in 13 languages, with all data openly available.

## Cite this paper for

- **The first CoronaSurveys report**: open anonymous surveys with indirect reporting to estimate COVID-19 cases early in the pandemic.
- **Comparing survey-based and fatality-based (delay-corrected CFR, deaths × 400) estimates** of true COVID-19 cases in Portugal and Spain, March 2020.
- **Evidence of large early under-ascertainment of COVID-19 cases** (estimated testing coverage about 19% in Portugal and 4.7% in Spain).

## Related papers (Carlos Baquero and co-authors)

- [CoronaSurveys: Using Surveys with Indirect Reporting to Estimate the Incidence and Evolution of Epidemics]({{ '/papers/coronasurveys-indirect-reporting-epidemics/' | relative_url }}). KDD 2020 Humanitarian Mapping workshop (arXiv), on the network scale-up method for epidemic monitoring in low- and middle-income countries.
- [The CoronaSurveys System for COVID-19 Incidence Data Collection and Processing]({{ '/papers/coronasurveys-system/' | relative_url }}). Frontiers in Computer Science 2021, the full system that grew from this first report.
- [Estimating the COVID-19 Prevalence in Spain With Indirect Reporting via Open Surveys]({{ '/papers/covid-prevalence-spain-indirect-reporting/' | relative_url }}). Frontiers in Public Health 2021, which validates the indirect-reporting surveys against Spain's national serology study.
- [Using Survey Data to Estimate the Impact of the Omicron Variant on Vaccine Efficacy against COVID-19 Infection]({{ '/papers/omicron-vaccine-efficacy-survey-data/' | relative_url }}). Scientific Reports 2023, a later CoronaSurveys team study.
