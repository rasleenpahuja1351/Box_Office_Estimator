# Domestic Box Office Estimator 

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rasleenpahuja1351/Box_Office_Estimator/blob/main/box_office_project.ipynb)

A linear regression project that estimates a film's **domestic (US and Canada) box office earnings** before it opens, using only details known before release. Each estimate comes with an **honest range** based on how wrong the model has been on films it never saw.

## The problem
A film distributor has to decide how many prints to order for the home market **before** a film opens. Nobody knows yet how it will do. Can we estimate its earnings from what is known in advance, and say how far off that estimate might be?

## Data
`movies_project.csv` has 3,201 films with:

| Column | Meaning |
|---|---|
| `Title` | Film title |
| `Release_Date` | Release date (e.g. `Jun 12 1998`) |
| `Production_Budget` | Budget in US dollars |
| `US_Gross` | Domestic earnings in US dollars (the **target**) |
| `MPAA_Rating` | Age rating (G, PG, PG-13, R, ...) |

Money is in US dollars as recorded, **not adjusted for inflation**.

## Approach
1. **Clean the data** and count the films after every step: 3,201 → 3,192 (missing values dropped) → 3,126 (films with $0 reported earnings dropped) → **2,939** (budgets under $1M dropped).
2. **Build features**, all known before release:
   - `budget_m`: budget in $ million
   - `summer`: released in May, June or July
   - `holiday`: released in November or December
   - `sequel`: the title ends in a number or a Roman numeral
   - `rated_r`: rated R
3. **Split** the films 70/30 into training and test sets (`random_state=42`).
4. **Baseline:** predict the training average for every film. Any model must beat this.
5. **Model:** fit `LinearRegression` on the training films only.
6. **Evaluate** on the unseen test films with MAE and R², with predictions floored at $0.
7. **Estimator:** prediction ± the typical miss for the film's budget band.

## Results

| Model (882 unseen test films) | MAE | R² |
|---|---|---|
| Baseline: always predict $48.43M | $41.07M | 0.00 |
| **Linear regression (5 features)** | **$29.66M** | **0.40** |

**What the model learned:**

| Feature | Coefficient ($M) |
|---|---|
| budget_m (per extra $1M) | +0.96 |
| summer | +18.75 |
| holiday | +12.97 |
| sequel | +34.60 |
| rated_r | −12.87 |

These are associations in past films, not causes.

**Bigger budgets, bigger misses:**

| Budget band | Typical miss |
|---|---|
| Under $20M | $18.94M |
| $20M to $60M | $28.87M |
| $60M and over | $61.90M |

**The estimator on three unseen films:**

| Film | Estimate | Range | Real | Inside? |
|---|---|---|---|---|
| Knock Off | $32.1M | $3.3M to $61.0M | $10.3M | ✅ |
| End of Days | $107.2M | $45.3M to $169.1M | $66.9M | ✅ |
| The Hangover | $50.9M | $22.0M to $79.8M | $277.3M | ❌ |

## Limitations
- It cannot foresee a **runaway hit**: The Hangover earned more than three times the top of its range.
- It does not know about the cast, reviews, marketing or the number of screens.
- Dollars are not adjusted for inflation.
- The sequel flag is a simple title rule, so it can mislabel some films.

## How to run
1. Open `box_office_project.ipynb` in [Google Colab](https://colab.research.google.com/) or Jupyter.
2. Put `movies_project.csv` in the same folder (in Colab, upload it to the Files panel).
3. Choose **Run all**.

**Requirements:** Python 3, pandas, NumPy, scikit-learn.

## Files
```
├── box_office_project.ipynb   # the full analysis
├── movies_project.csv         # the data
└── README.md
```

## Skills shown
Data cleaning · feature engineering · train/test split · baseline comparison · linear regression · reading coefficients · error analysis · communicating uncertainty
