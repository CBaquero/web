---
layout: paper
title: "Consistent Comparison of Symptom-based Methods for COVID-19 Infection Detection"
description: "Compares 15 published methods for detecting COVID-19 from self-reported symptoms (rule-based, logistic regression, and tree-based machine learning) on one homogeneous dataset: UMD Global CTIS respondents with symptoms and a recent test result, in Brazil, Canada, Israel, Japan, Turkey and South Africa, for 2020 and 2021. No method exceeds an F1-score of 75%. The best choice depends on whether the test-positive rate is known, and symptom relevance varies by country and year, but stuffy or runny nose and aches or muscle pain are consistently relevant."
authors: ["Jesús Rufino", "Juan Marcos Ramírez", "Jose Aguilar", "Carlos Baquero", "Jaya Champati", "Davide Frey", "Rosa Elvira Lillo", "Antonio Fernández-Anta"]
venue: "International Journal of Medical Informatics"
venue_type: journal
volume: 177
year: 2023
pub_date: "2023/09"
publisher: "Elsevier"
doi: "10.1016/j.ijmedinf.2023.105133"
pdf: /pdf/rufino2023-symptom-based-covid-detection-ijmi-authorversion-ccby.pdf
pdf_version: "Authors' manuscript as deposited in HAL (hal-04406757) under CC BY 4.0, including the supplementary material and reporting checklist. The same file is in the INESC TEC repository. Article 105133 in the journal."
other_versions:
  - label: "HAL record (hal-04406757)"
    url: "https://inria.hal.science/hal-04406757"
  - label: "Preprint on Research Square, September 2022 (CC BY 4.0), an earlier version"
    url: "https://doi.org/10.21203/rs.3.rs-1987156/v1"
keywords: ["COVID-19", "symptom-based detection", "self-reported symptoms", "UMD Global CTIS", "machine learning", "logistic regression", "explainability", "SHAP", "F1-score", "test-positive rate"]
abstract: |
  Background: During the global pandemic crisis, various detection methods of COVID-19-positive cases based on self-reported information were introduced to provide quick diagnosis tools for effectively planning and managing healthcare resources. These methods typically identify positive cases based on a particular combination of symptoms, and they have been evaluated using different datasets.

  Purpose: This paper presents a comprehensive comparison of various COVID-19 detection methods based on self-reported information using the University of Maryland Global COVID-19 Trends and Impact Survey (UMD-CTIS), a large health surveillance platform, which was launched in partnership with Facebook.

  Methods: Detection methods were implemented to identify COVID-19-positive cases among UMD-CTIS participants reporting at least one symptom and a recent antigen test result (positive or negative) for six countries and two periods. Multiple detection methods were implemented for three different categories: rule-based approaches, logistic regression techniques, and tree-based machine-learning models. These methods were evaluated using different metrics including F1-score, sensitivity, specificity, and precision. An explainability analysis has also been conducted to compare methods.

  Results: Fifteen methods were evaluated for six countries and two periods. We identify the best method for each category: rule-based methods (F1-score: 51.48% - 71.11%), logistic regression techniques (F1-score: 39.91% - 71.13%), and tree-based machine learning models (F1-score: 45.07% - 73.72%). According to the explainability analysis, the relevance of the reported symptoms in COVID-19 detection varies between countries and years. However, there are two variables consistently relevant across approaches: stuffy or runny nose, and aches or muscle pain.

  Conclusions: Regarding the categories of detection methods, evaluating detection methods using homogeneous data across countries and years provides a solid and consistent comparison. An explainability analysis of a tree-based machine-learning model can assist in identifying infected individuals specifically based on their relevant symptoms. This study is limited by the self-report nature of data, which cannot replace clinical diagnosis.
bibtex: |
  @article{RufinoRABCFLA23,
    author    = {Jes{\'{u}}s Rufino and Juan Marcos Ram{\'{\i}}rez and Jose Aguilar and Carlos Baquero and Jaya Champati and Davide Frey and Rosa Elvira Lillo and Antonio Fern{\'{a}}ndez{-}Anta},
    title     = {Consistent comparison of symptom-based methods for {COVID-19} infection detection},
    journal   = {International Journal of Medical Informatics},
    volume    = {177},
    pages     = {105133},
    year      = {2023},
    doi       = {10.1016/j.ijmedinf.2023.105133}
  }
---

## Summary

During the pandemic, many methods were proposed to flag likely COVID-19 cases from **self-reported symptoms**. Each was evaluated on a different dataset, so they could not be compared. This paper re-implements **15 such methods** and evaluates them all on the same data.

- **Data.** The **University of Maryland Global COVID-19 Trends and Impact Survey (UMD-CTIS)**, run with Facebook, is the largest health surveillance survey to date: 56 languages, 114 countries and territories.
  - The study uses respondents who reported at least one symptom and a recent test result.
  - Countries: **Brazil, Canada, Israel, Japan, Turkey and South Africa**, chosen for geographic diversity and sample size.
  - Periods: **2020 and 2021**, before and after vaccination.
- **Methods compared.** Three families:
  - **rule-based** symptom combinations;
  - **logistic regression** models;
  - **tree-based machine-learning** models.

  Each follows its original description, including hyperparameter procedures, and is scored by F1-score, sensitivity, specificity and precision.
- **Findings.**
  - **No method exceeds an F1-score of 75%.**
  - The best method in each family reaches F1-scores of 51.5–71.1% (rule-based), 39.9–71.1% (logistic regression) and 45.1–73.7% (tree-based).
  - The **test-positive rate (TPR)** of the population strongly affects F1 and precision, so the best choice depends on whether the TPR is known. When it is unknown, the Smith method performs best overall. When it is known, Menni and Astley do best at low and high TPR, respectively. For 2020, before vaccination, Mika (fever, cough, loss of taste and smell, gastrointestinal problems) is the best overall.
  - **Explainability.** Feature importance shows that symptom relevance varies by country and year. Loss of smell and taste, cough and fever dominate in 2020, but **stuffy or runny nose** and **aches or muscle pain** are relevant across approaches.
- **Limitation.** Self-reported data cannot replace clinical diagnosis.

## Cite this paper for

- **A like-for-like comparison of symptom-based COVID-19 detection methods** on homogeneous UMD-CTIS data across six countries and two years.
- **The effect of the test-positive rate on how detectors are evaluated**: F1 and precision depend on the TPR, and so does the choice of the best method.
- **Explainability of symptom relevance**: it varies by country and year, but stuffy or runny nose and aches or muscle pain are consistently relevant.

## Related papers (Carlos Baquero and co-authors)

- [Using Survey Data to Estimate the Impact of the Omicron Variant on Vaccine Efficacy against COVID-19 Infection]({{ '/papers/omicron-vaccine-efficacy-survey-data/' | relative_url }}). Scientific Reports 2023, which uses a Random Forest symptom classifier on UMD-CTIS data to estimate the drop in vaccine efficacy under Omicron.
- [Performance and Explainability of Feature Selection-Boosted Tree-Based Classifiers for COVID-19 Detection]({{ '/papers/feature-selection-tree-classifiers-covid-detection/' | relative_url }}). Heliyon 2024, the follow-up: tree-based classifiers with Shapley-guided feature selection on UMD-CTIS data.
- [The CoronaSurveys System for COVID-19 Incidence Data Collection and Processing]({{ '/papers/coronasurveys-system/' | relative_url }}). Frontiers in Computer Science 2021, which includes estimators based on the UMD symptom survey.
- [Social Compliance With NPIs, Mobility Patterns, and Reproduction Number: Lessons From COVID-19 in Europe]({{ '/papers/social-compliance-npis-mobility-reproduction-number/' | relative_url }}). IEEE Access 2025, which also uses UMD-CTIS data.
