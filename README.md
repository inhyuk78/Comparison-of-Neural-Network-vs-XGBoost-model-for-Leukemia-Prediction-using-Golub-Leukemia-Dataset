# Comparison-of-Neural-Network-vs-XGBoost-model-for-Leukemia-Prediction-using-Golub-Leukemia-Dataset
This repository contains the notebook comparing Neural Network vs XGBoost model for Leukemia Prediction using Golub Leukemia Dataset

<u>XGBoost model</u>
- <b>ALL (0):</b> shows high precision (0.95), meaning when the model predicts ALL, its correct 95% of the time. The slightly lower recall (0.90) indicates that 90% of actual ALL samples were correctly identified, while a few were misclassified as AML.
- <b>AML (1):</b> shows lower precision (0.87), meaning when the model predicts AML, its correct 87% of the time. The higher recall (0.93) indicates that 93% of actual AML were correctly classified whereas a few were misclassified as ALL. This can be attributed to the relatively smaller AML sample size, which may have made it harder for the model to learn robust AML-specific patterns.
- <b>Overall performance:</b> weighted f1-score (0.91) indicates good overall performance with good precision and recall. Moreover, accuracy of 0.91 indicates 91% of predictions were correct.

_____

<u>Neural Network model</u>
- <b>ALL (0) / AML (1):</b> High precision and recall was observed for both ALL/AML. Similar pattern of both precision and recall being slightly lower in AML was also observed in Neural Networks. The cause of this may be attributable to the same cause in that AML had a relatively smaller sample size compared to ALL.
- <b>Overall performance:</b> high weighted f1-score (0.94) indicates good overall performance with good precision and recall. Moreover, accuracy of 0.94 indicates 94% of predictions were correct

------

<u>Evaluation</u>

It was observed that the Neural Network model showed slightly better performance on the Golub Leukemia Dataset compared to the XGBoost model. This was surprising as it is expected that tree-based models work better on Tabular data than Neural Networks.

This result can be due to few reasons:
1. <b>The supposed performance gap is not meaningful.</b> The Golub test set has a small sample size with only 34 test samples. Thus, the difference in accuracy between the 2 models is likely within that margin of noise. So resolve this, it would be good to confirm this with a Cross-validation dataset.
2. <b>The data happens to suit Neural Networks better.</b> After feature selection reduced the dataset to 50 highly descriminative genes, the Neural Network may have had an advantage in learning interaction effects between those features - patterns that depend on combinations of genes rather than individual genes. The XGBoost model, with max_depth=3 and n_estimators=50 to prevent overfitting, may not have had sufficient capacity to capture those same interactions.
