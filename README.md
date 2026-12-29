# Over 2.5 vs the Bookmakers

Can a machine learning model beat the bookmakers? This project predicts football matches with 3 or more goals (**Over 2.5**) using neural networks (**MLP** and **LSTM**), **Logistic Regression**, and **Gradient Boosting**, and compares the results against market-implied odds and simulated betting returns.

**Authors:** Alexandre Sousa and Gustavo Araújo

## Key Findings

No model consistently and meaningfully outperformed the market. We found no robust evidence of sustained profitable value against bookmaker odds.

## What the Project Does

- Uses historical data from **9 European leagues** (**20,692 matches**) sourced from [football-data.co.uk](https://www.football-data.co.uk).
- Estimates the probability of a match ending with 3 or more goals based on implied odds probability, recent team form (5-match rolling average), and league context.
- Applies a strict chronological split (**training up to 2023/24**, **validation in 2024/25**, and **testing in 2025/26**) to prevent data leakage.
- Evaluates and compares models using **log-loss**, **AUC**, and simulated betting **ROI**.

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

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/XandeeS/Over25-Football-Bookmakers-ML.git
   cd Over25-Football-Bookmakers-ML
   ```

2. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Extract `data/csv.zip` so that the CSV files are in `notebooks/csv/`, where the notebook looks for them.

4. Open the notebook and run the cells in order:
   ```bash
   jupyter notebook notebooks/notebook.ipynb
   ```
