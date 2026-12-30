# Bank Marketing Analysis with SAS

**Academic data analysis and logistic regression case study**

## Business question

Which customer, outreach and economic factors are associated with successful term-deposit subscription campaigns? This coursework analyzed the public UCI Bank Marketing research dataset using SAS. The project focused on descriptive analysis, data preparation, interpretable binary classification and the interpretation of model diagnostics.

## Dataset

The analysis used the public **Bank Marketing** dataset, specifically the version with 41,188 records, 20 input fields and one binary target. It includes customer demographic variables, previous marketing contact and campaign activity, and economic indicators. The data were provided by researchers, not obtained from a private bank client or employer.

Source: Moro, S., Rita, P., & Cortez, P. (2014). *Bank Marketing* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5K306 (CC BY 4.0). Download information and dataset descriptions: https://archive.ics.uci.edu/dataset/222/bank+marketing.

This case study does not redistribute customer-level records.

## Workflow

1. Import the data into SAS, assess categorical encodings, check ranges, and review missing or unknown values.
2. Examine customer segments and campaign features with frequency tables, descriptive statistics, charts and grouped comparisons.
3. Encode subscription status as a binary outcome; fit a logistic regression using categorical predictors and numeric campaign and economic indicators.
4. Interpret coefficients, odds ratios and discrimination. Assess model fit, class imbalance and potential influential observations.
5. Translate the exploratory findings into hypotheses for future campaign testing, rather than claiming causal effects.

```text
Public research dataset
    → SAS import & quality review
    → Descriptive statistics & EDA
    → Logistic regression
    → ROC/AUC & model diagnostics
    → Business interpretation
```

## Reported results

The submitted written report and presentation describe different preprocessing choices and record counts. Their evaluation results are therefore listed separately and not averaged or treated as independently reproduced benchmarks.

| Reported analysis | Written report | Presentation |
|---|---:|---:|
| Observations analyzed | 41,188 | 30,478 |
| Reported positive outcome prevalence | 11.3% | 12.7% |
| Reported AUC / C-statistic | 0.795 | 0.802 |
| Reported classification accuracy | approximately 87% | not specified |
| Reported AIC | not specified | 23,155 null → 18,102 full |

The written report states that observations with unknown categories were retained; the presentation describes exclusions during cleaning. The original model code and raw SAS output were not supplied with these materials, so the precise preprocessing, validation split, confusion matrix and fit reproducibility cannot be independently verified from the artifacts alone.

Both documents identify outreach method, timing, prior campaign outcome and economic factors as relevant predictors in the fitted model. The reported positive class prevalence is low, so accuracy by itself is not a reliable indicator of campaign usefulness. For example, always predicting the majority class in the written report would achieve approximately 88.7% accuracy. AUC summarizes discrimination and does not demonstrate deployment performance.

## Limitations and next experiments

- Distinguish model fit or in-sample evaluation from a chronological holdout; original split details are unverified.
- Exclude post-contact call duration and other information not available at decision time from a pre-contact model.
- Establish precision, recall, PR-AUC, calibrated probabilities and threshold performance versus a simple baseline.
- Check how excluding versus retaining unknown categories changes sample composition and model estimates.
- Inspect subgroup performance and fairness before considering any real-world targeting use.
- Evaluate prospective changes in a controlled study rather than interpreting associations as causal recommendations.

## Project status

This portfolio document is an AI-assisted sanitized summary of supplied academic report and slide artifacts, with results identified as reported by those artifacts. No original SAS files were available for independent execution; the project is not described as an independently validated or deployed model, professional bank engagement, or production financial system. Source documents, institutional identifiers and customer-level data are not included.
