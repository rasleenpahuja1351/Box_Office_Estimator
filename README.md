# Box_Office_Estimator
Predicts a film's US box office earnings before release using linear regression in Python (pandas, NumPy, scikit-learn) on 2,939 films.
Covers data cleaning, feature engineering (budget, summer/holiday release, sequel flag via regex, R-rating), a 70/30 train-test split and a baseline comparison.
Evaluated with MAE and R² (MAE $29.7M vs $41.1M baseline, R² 0.40), with error analysis by budget band and an estimator that gives each prediction an honest range.
