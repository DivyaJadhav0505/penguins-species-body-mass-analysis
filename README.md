# Penguins Species & Body Mass Analysis

## Project objective
Explore how penguin body measurements are associated with body mass. The analysis compares average body mass by species and island and identifies the measured characteristic with the strongest absolute Pearson correlation with body mass. Correlation is association, not causation.

## Dataset
The project uses the Seaborn `penguins` dataset:
- Seaborn loader: `sns.load_dataset("penguins")`
- CSV source: https://raw.githubusercontent.com/mwaskom/seaborn-data/master/penguins.csv

The analysis uses these fields: `species`, `island`, `bill_length_mm`, `bill_depth_mm`, `flipper_length_mm`, and `body_mass_g`.

## Dependencies
- Python 3
- pandas
- seaborn
- matplotlib
- Jupyter / Jupyter support in VS Code

Install packages with:

```bash
python -m pip install pandas seaborn matplotlib jupyter ipykernel
```

## Run instructions
1. Clone or download this repository.
2. Open `penguins_species_body_mass_analysis.ipynb` in Jupyter Notebook, JupyterLab, Google Colab, or VS Code with the Python and Jupyter extensions.
3. Select a Python 3 kernel.
4. Run all notebook cells from top to bottom.
5. If the Seaborn dataset loader is unavailable, the notebook falls back to the public CSV URL.

## Cleaning and verification results
The dataset contained **344 original rows**. Missing values in the six required fields were:
- `species`: 0
- `island`: 0
- `bill_length_mm`: 2
- `bill_depth_mm`: 2
- `flipper_length_mm`: 2
- `body_mass_g`: 2

Dropping rows with any missing value among the six required fields produced **342 cleaned rows** (2 rows removed).

## Descriptive statistics
Values rounded to two decimal places:

| Measurement | Mean | Median | Sample standard deviation |
|---|---:|---:|---:|
| bill_length_mm | 43.92 | 44.45 | 5.46 |
| bill_depth_mm | 17.15 | 17.30 | 1.97 |
| flipper_length_mm | 200.92 | 197.00 | 14.06 |
| body_mass_g | 4201.75 | 4050.00 | 801.95 |

## Findings
The strongest absolute Pearson correlation with `body_mass_g`, excluding body mass itself, was for **`flipper_length_mm`**, with a signed correlation coefficient of **r = +0.871**.

Two other correlations with body mass were:
- `bill_length_mm`: r = +0.595
- `bill_depth_mm`: r = -0.472

Mean body mass by species (chart labels rounded to the nearest gram):
- Gentoo: 5076 g
- Chinstrap: 3733 g
- Adelie: 3701 g

Mean body mass by island (chart labels rounded to the nearest gram):
- Biscoe: 4716 g
- Dream: 3713 g
- Torgersen: 3706 g

The notebook includes the Pearson correlation heatmap and both labeled mean-body-mass bar charts. Group differences and correlations are descriptive; this analysis does not establish causation.

## Edge cases and limitations
- Rows missing any of the six required fields are excluded from the cleaned analysis.
- Pearson correlation describes linear association.
- Group means are based on the cleaned dataset.
- This is an observational, descriptive analysis; it does not use regression or make causal claims.
