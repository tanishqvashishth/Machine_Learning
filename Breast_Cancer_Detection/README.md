# Breast cancer detection

This notebook compares three models that classify breast tumours as malignant or benign.

- **Data:** the Breast Cancer Wisconsin dataset from scikit-learn, with 569 samples and 30 measurements each
- **Split:** 80% for training, 20% (114 samples) for testing

| Model | Test accuracy |
|---|---|
| Support vector machine (SVM) | 98.2% |
| Random forest | 97.4% |
| k-nearest neighbours (k = 6) | 94.7% |

The SVM did best. It missed 2 of the 47 malignant samples and raised no false alarms.

You can try the SVM's cutoff yourself on [my website](https://tanishqvashishth.github.io/#practice).

This is a practice project, not a medical tool.
