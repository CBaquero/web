---
layout: paper
title: "Performance and Explainability of Feature Selection-Boosted Tree-Based Classifiers for COVID-19 Detection"
description: "Detects COVID-19 cases from self-reported UMD Global CTIS survey data with tree-based classifiers (random forest, LightGBM, XGBoost) after recursive feature elimination guided by Shapley values. It uses a broad set of features (symptoms, demographics, local community indicators, vaccination, isolation), not just a few symptoms. Evaluated on Brazil, Canada, Japan and South Africa for 2020 and 2021, it outperforms earlier survey-based methods on F1-score, and random forest does best. Explainability analysis finds loss of smell and taste the most relevant feature throughout, with vaccination becoming relevant in 2021."
authors: ["Jesús Rufino", "Juan Marcos Ramírez", "Jose Aguilar", "Carlos Baquero", "Jaya Champati", "Davide Frey", "Rosa Elvira Lillo", "Antonio Fernández-Anta"]
venue: "Heliyon"
venue_type: journal
volume: 10
issue: 1
year: 2024
pub_date: "2023/12/07"
publisher: "Elsevier (Cell Press)"
doi: "10.1016/j.heliyon.2023.e23219"
pdf: /pdf/rufino2024-tree-classifiers-covid-detection-heliyon-published-ccby.pdf
pdf_version: "Published version (Heliyon 10(1), e23219), open access under the Creative Commons Attribution 4.0 License (CC BY 4.0)."
keywords: ["COVID-19 detection", "self-reported symptoms", "UMD Global CTIS", "random forest", "gradient boosting", "XGBoost", "LightGBM", "recursive feature elimination", "Shapley values", "explainability"]
abstract: |
  In this paper, we evaluate the performance and analyze the explainability of machine learning models boosted by feature selection in predicting COVID-19-positive cases from self-reported information. In essence, this work describes a methodology to identify COVID-19 infections that considers the large amount of information collected by the University of Maryland Global COVID-19 Trends and Impact Survey (UMD-CTIS). More precisely, this methodology performs a feature selection stage based on the recursive feature elimination (RFE) method to reduce the number of input variables without compromising detection accuracy. A tree-based supervised machine learning model is then optimized with the selected features to detect COVID-19-active cases. In contrast to previous approaches that use a limited set of selected symptoms, the proposed approach builds the detection engine considering a broad range of features including self-reported symptoms, local community information, vaccination acceptance, and isolation measures, among others. To implement the methodology, three different supervised classifiers were used: random forests (RF), light gradient boosting (LGB), and extreme gradient boosting (XGB). Based on data collected from the UMD-CTIS, we evaluated the detection performance of the methodology for four countries (Brazil, Canada, Japan, and South Africa) and two periods (2020 and 2021). The proposed approach was assessed in terms of various quality metrics: F1-score, sensitivity, specificity, precision, receiver operating characteristic (ROC), and area under the ROC curve (AUC). This work also shows the normalized daily incidence curves obtained by the proposed approach for the four countries. Finally, we perform an explainability analysis using Shapley values and feature importance to determine the relevance of each feature and the corresponding contribution for each country and each country/year.
bibtex: |
  @article{RufinoRABCFLA24,
    author    = {Jes{\'{u}}s Rufino and Juan Marcos Ram{\'{\i}}rez and Jose Aguilar and Carlos Baquero and Jaya Champati and Davide Frey and Rosa Elvira Lillo and Antonio Fern{\'{a}}ndez{-}Anta},
    title     = {Performance and explainability of feature selection-boosted tree-based classifiers for {COVID-19} detection},
    journal   = {Heliyon},
    volume    = {10},
    number    = {1},
    pages     = {e23219},
    year      = {2024},
    doi       = {10.1016/j.heliyon.2023.e23219}
  }
---

## Summary

Earlier symptom-based COVID-19 detectors use a few hand-picked symptoms. This paper builds detectors from the much richer **self-reported data** of the **University of Maryland Global COVID-19 Trends and Impact Survey (UMD-CTIS)**. Besides symptoms, the features include demographics, local community indicators (for example, knowing someone with fever and cough), vaccination, and isolation measures.

- **Methodology.**
  - **Feature selection:** **recursive feature elimination (RFE)** guided by **Shapley values** reduces the inputs without losing accuracy, balancing model complexity against detection quality and limiting overfitting.
  - **Classifiers:** tree-based supervised classifiers, namely **random forest (RF)**, **LightGBM (LGB)** and **XGBoost (XGB)**, each with and without Shapley-based reduction, giving six variants. Each is optimized on the selected features.
- **Evaluation.**
  - **Data:** UMD-CTIS respondents with at least one symptom in the last 24 hours and a test result in the last 14 days, in **Brazil, Canada, Japan and South Africa**, for **2020 and 2021**.
  - **Metrics:** F1-score, sensitivity, specificity, precision, ROC and AUC. The paper also shows the normalized daily incidence curves the models produce.
- **Results.**
  - The method **outperforms earlier survey-based detectors on F1-score** in all four countries.
  - **RF and RF with Shapley-based reduction** perform best across countries and years.
- **Explainability**, by Shapley values and RF feature importance.
  - **Loss of smell and taste** is the most relevant feature regardless of year, country or technique.
  - In 2021, **COVID-19 vaccination** also becomes relevant.
  - Some features matter only in particular countries; for example, vaccination status in Brazil in 2020, which the authors relate to the national context.
- **Data.** The paper's dataset link is the CoronaSurveys repository (github.com/GCGImdea/coronasurveys), which holds aggregated CTIS data. The individual-level survey responses cannot be shared.

## Cite this paper for

- **Detecting COVID-19 from rich self-reported survey data** with tree-based classifiers (RF, LightGBM, XGBoost) and Shapley-guided recursive feature elimination, outperforming earlier symptom-based methods.
- **Explainable symptom and context patterns**: loss of smell and taste dominates, vaccination becomes relevant in 2021, and some features are specific to a country.

## Related papers (Carlos Baquero and co-authors)

- [Using Survey Data to Estimate the Impact of the Omicron Variant on Vaccine Efficacy against COVID-19 Infection]({{ '/papers/omicron-vaccine-efficacy-survey-data/' | relative_url }}). Scientific Reports 2023, which uses a Random Forest symptom classifier on UMD-CTIS data to estimate the drop in vaccine efficacy under Omicron.
- [Consistent Comparison of Symptom-based Methods for COVID-19 Infection Detection]({{ '/papers/symptom-based-covid-detection-comparison/' | relative_url }}). International Journal of Medical Informatics 2023, a comparison of earlier methods on the same kind of UMD-CTIS data, by the same authors.
- [The CoronaSurveys System for COVID-19 Incidence Data Collection and Processing]({{ '/papers/coronasurveys-system/' | relative_url }}). Frontiers in Computer Science 2021, the CoronaSurveys project whose repository hosts the aggregated data.
