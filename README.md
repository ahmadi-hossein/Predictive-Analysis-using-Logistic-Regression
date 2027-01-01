# Predictive Analysis using Logistic Regression

## Citation

Please cite this work if you use it.

```bibtex
@misc{ahmadi2024predictiveanalysisusinglogisticregression,
  author = {Hossein Ahmadi},
  title = {Predictive Analysis using Logistic Regression},
  year = {2024},
  url = {https://github.com/ahmadi-hossein/Predictive-Analysis-using-Logistic-Regression}
}
```

This project is released under the MIT License. See the LICENSE file in this repository.

This notebook studies one small clinical dataset and asks a narrow question. Can routine clinical features separate patients who died during follow up from patients who survived. It is a learning project, not a clinical tool, and nothing in it should be used for patient care.

## Data

The data cover 299 heart failure patients with 13 clinical features, including age, anaemia, diabetes and ejection fraction. The target is the death event recorded during follow up. The follow up time column is dropped from the features, because time under observation is not a patient characteristic and keeping it would leak information about the outcome.

## Diagrams

![Study flow](diagrams/diagram-1.svg)

![Why scaling matters](diagrams/diagram-2.svg)

![Reading the result](diagrams/diagram-3.svg)


## How the notebook is organised, and why

1. Loading and exploration come first. With only 299 rows, a quick look at distributions and class balance decides whether accuracy alone can be trusted. It cannot, because the classes are uneven.
2. SMOTE is imported for class imbalance. Synthetic minority examples can help a model see the smaller class, but they must only be created from training data. Readers reusing this notebook should check that order before trusting any score.
3. Features are scaled with StandardScaler. Logistic regression, support vector machines and nearest neighbours all react to feature scale, so scaling puts age, platelet count and ejection fraction on a comparable footing.
4. Several classifiers are compared inside pipelines with GridSearchCV. A pipeline keeps preprocessing and the model together, so the same steps are applied to training and test data without manual copying.
5. Visualisation and a final tuned logistic regression close the notebook. The point of the last section is a simpler, readable model rather than the largest possible score.

## Results recorded in the notebook

| Model | Accuracy | Precision | Recall | F1 |
| - | - | - | - | - |
| Logistic regression | 0.8000 | 0.9333 | 0.5600 | 0.7000 |
| Multi layer perceptron | 0.7333 | 0.8000 | 0.4800 | 0.6000 |

Other classifiers in the comparison loop recorded test accuracy between about 0.63 and 0.72, with recall as low as 0.20. A later tuned logistic regression run reports 77.55 percent accuracy, and one grid search reports best cross validation accuracy of about 0.77. These numbers come from different runs inside the notebook, so they should be read as a range, not as one final benchmark.

The honest reading is mixed. Precision is high, so when the model flags a patient it is often right. Recall near 0.56 means it still misses many deaths. On a dataset this small, that gap is the main finding.

## Limitations

There is no external validation cohort, no calibration check, and no confidence interval. A single 80 and 20 split on 299 patients leaves about 60 test patients, so a few cases move every metric. The notebook also imports tools such as PCA, RFE and ARIMA that do not drive the final result.

## Why the other models did not win, and what was not compared

Within the runs recorded here, the multi layer perceptron and the other compared classifiers scored lower on accuracy and F1 than logistic regression, and several had much weaker recall. That is the evidence in the notebook, and it is modest evidence. Tree ensembles and gradient boosting were part of the comparison loop but no separate final table for each of them is kept in the notebook text, so I will not claim a precise ranking for them. Logistic regression was kept because it scored best in these runs and because its coefficients can be read and questioned by a clinician. What was not compared: calibrated probabilities, decision thresholds chosen for recall, repeated cross validation, and any model trained on an independent hospital cohort. Those checks would matter more than another classifier on the same split.

## Sources

Data: the heart failure clinical table described above, with 299 patients and 13 clinical features. No external data source is named in this repository, so none is claimed here.

Methods and tools named in the notebook: logistic regression, SMOTE for class imbalance, StandardScaler, pipelines and GridSearchCV for hyperparameter search.

## Licence

MIT License, copyright 2024 Hossein Ahmadi. See the LICENSE file for the full text.
