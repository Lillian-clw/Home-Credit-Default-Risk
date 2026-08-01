# Gradient Boosting — Home Credit Default Risk

End-to-end supervised ML pipeline predicting loan default risk on the [Kaggle Home Credit Default Risk](https://www.kaggle.com/c/home-credit-default-risk) competition dataset.

- **Target:** `TARGET` (1 = payment difficulty/default, 0 = otherwise)
- **Primary metric:** ROC-AUC
- **Key challenge:** missing values, high-cardinality categoricals, class imbalance, and avoiding data leakage across the auxiliary tables (bureau, previous applications, installments, credit card balance, POS/cash balance)

## Setup

```bash
pip install -r requirements.txt
```

## Kaggle API credentials

1. Go to kaggle.com → your profile → **Settings** → **Create New Token**, which downloads `kaggle.json`
2. Place it at `~/.kaggle/kaggle.json` and run `chmod 600 ~/.kaggle/kaggle.json`
3. Accept the competition rules at [kaggle.com/c/home-credit-default-risk](https://www.kaggle.com/c/home-credit-default-risk) (**Join Competition**) — the API won't allow downloads otherwise

## Run

Open `Gradient_Boosting.ipynb` and run all cells. The first data cell will automatically download and unzip the competition data into `data/` if it isn't already present. Model outputs (plots, `submission.csv`) are written to `outputs/`.
