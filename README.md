# iris-flower-classifier

My first machine learning project: predicting the species of an iris flower from four measurements.

## How to run
1. Open https://colab.research.google.com
2. Choose File > Upload notebook and select `iris_classifier.ipynb`
3. Click Runtime > Run all

## Results
80/20 stratified split, random_state=42

| Model | Test accuracy |
|---|---|
| Baseline (most common class) | 33.3% |
| k-nearest neighbours (k=5) | 93.3% |
| Decision tree (max_depth=3) | 96.7% |
