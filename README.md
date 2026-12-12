# Multi-Model Classification Benchmark

A supervised classification notebook comparing multiple scikit-learn algorithms on `Dataset.csv` and serializing the trained model with Joblib.

## Models Compared

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- K-Nearest Neighbors (KNN)

![Classification Accuracy Comparison](screenshots/classification_output.png)

## Project Structure

```text
classification-using-ai/
├── AI_Classification.ipynb     # Preprocessing, training, and comparison notebook
├── Dataset.csv                 # Input dataset
├── model.pkl                   # Saved model artifact
├── screenshots/
│   └── classification_output.png
├── requirements.txt
└── README.md
```

## Running Locally

```bash
git clone https://github.com/WardaAhad/classification-using-ai.git
cd classification-using-ai
pip install -r requirements.txt
jupyter notebook AI_Classification.ipynb
```
