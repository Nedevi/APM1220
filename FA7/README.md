# APM1220 Formative Assessment 7

**Authors:** Cobarrubias, Quijano

## Description
Predicting whether a bank client will subscribe to a term deposit using **binary logistic regression** and **CART**, with a conceptual discussion of neural networks. The data are split chronologically (first 70% for training, last 30% for testing), and `duration` is excluded to avoid leakage.

## Dataset
[UCI Bank Marketing Dataset](https://archive.ics.uci.edu/dataset/222/bank+marketing), file `bank-additional-full.csv` (semicolon-separated).

## Files
- `APM1220_FA7_Cobarrubias_Quijano.ipynb`: source code and write-up
- `APM1220_FA7_Cobarrubias_Quijano.html`: rendered report
- `fig1` to `fig5` (`.png`): figures

## How to Reproduce
1. Download the dataset from the link above and extract `bank-additional-full.csv`.
2. Install the requirements: `pip install numpy pandas matplotlib seaborn scipy statsmodels scikit-learn jupyter`
3. Update the file path in the `pd.read_csv` cell.
4. Run all cells in order.

## Key Results
Logistic regression performed better than CART on the test set (AUC 0.683 vs. 0.492).
