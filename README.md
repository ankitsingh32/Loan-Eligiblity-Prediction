# Loan Eligibility Prediction

A Jupyter notebook that explores loan approval classification using applicant attributes such as income, loan amount, credit history, and property area.

## Files

- [Loan Eligiblity Prediction .ipynb](Loan%20Eligiblity%20Prediction%20.ipynb)
- train.csv and test.csv — input data

## Run locally

    git clone https://github.com/ankitsingh32/Loan-Eligiblity-Prediction.git
    cd Loan-Eligiblity-Prediction
    python -m venv .venv

Activate the environment, then install the notebook dependencies:

    python -m pip install jupyter pandas numpy matplotlib seaborn scikit-learn
    jupyter notebook "Loan Eligiblity Prediction .ipynb"

The previous README reported 45% test accuracy. Re-run the notebook and inspect the split, class balance, and evaluation metrics before using that result in comparisons. The notebook contains the current analysis and model outputs.
