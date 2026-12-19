# Breast cancer classification with a linear SVM

[Open the notebook](svm_breast_cancer_prediction.ipynb) · [View the CSV](Breast_Cancer_Diagnostic.csv) · [Dataset reference](https://www.kaggle.com/uciml/breast-cancer-wisconsin-data/data)

I trained a support vector machine to classify samples as benign (B) or malignant (M) using ten measurements from the Wisconsin Diagnostic Breast Cancer dataset.

## Experiment

I checked the data for missing values, held out 30% of the rows for testing (`random_state=42`), and fitted a linear scikit-learn classifier with `C=30`. The saved run achieved **95.91% accuracy** on the test split.

Accuracy alone does not show how many malignant samples the model missed. A useful next step would be to report the confusion matrix and recall for malignant samples across multiple splits. This coursework exercise is for learning and has no clinical validation.

## Run locally

Keep the CSV beside the notebook. Install the dependencies with `python -m pip install jupyter pandas numpy matplotlib scikit-learn`, then run `jupyter notebook svm_breast_cancer_prediction.ipynb` from the repository directory and execute the cells in order.

Part of my [Ostad data science coursework](https://github.com/fardiiin/ostad-ds-32).
