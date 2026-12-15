# Over 2.5 vs the Bookmakers

Prediction of football matches with 3 or more goals (**Over 2.5**) using neural networks (**MLP** and **LSTM**), **Logistic Regression**, and **Gradient Boosting**, compared against market-implied odds and simulated betting returns.

**Authors:** Alexandre Sousa and Gustavo Araújo

## What the Project Does

- Uses historical data from **9 European leagues** (**20,692 matches**) sourced from `football-data.co.uk`.
- Estimates the probability of a match ending with 3 or more goals based on implied odds probability, recent team form (5-match rolling average), and league context.
- Applies a strict chronological split (**training up to 2023/24**, **validation in 2024/25**, and **testing in 2025/26**) to prevent *data leakage*.
- Evaluates and compares models using **log-loss**, **AUC**, and simulated betting **ROI**.

## Key Findings

No model consistently and meaningfully outperformed the market — no robust evidence of sustained profitable value was found against bookmaker odds.

## Repository Structure

```text
├── data/
│   └── csv.zip            # Compressed archive containing match CSV files
├── docs/
│   ├── Planeamento.pdf    # Project planning document (in Portuguese)
│   └── Relatório.pdf      # Complete final report (in Portuguese)
├── notebooks/
│   └── notebook.ipynb     # Data preparation, training, and evaluation pipeline
├── .gitignore
├── README.md
└── requirements.txt
```
