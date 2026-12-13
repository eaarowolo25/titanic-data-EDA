# Titanic Investigation

What characteristics were associated with survival on the Titanic? An exploratory
data analysis of 891 passengers using pandas, matplotlib and seaborn.

Part of a series of Python projects by an energy trader learning data science
properly — probability, simulation and data analysis, one project at a time.

## Questions investigated

- Does sex affect survival?
- Does passenger class affect survival?
- Does age matter? Are children more likely to survive?
- Does fare matter?
- Does family size matter?

## Key findings

- **Sex:** 74.2% of women survived vs 18.9% of men.
- **Class:** survival fell sharply by ticket class — 1st: 63.0%, 2nd: 47.3%, 3rd: 24.2%.
- **Children:** passengers under 13 survived at 58.0% vs 38.8% for older passengers.
- **Family size:** small families did best (family of 4: 72.4%); solo travellers
  survived at 30.4%, and large families (6+) fared worst.
- **Missing data:** Age was missing for 177 passengers. Rather than dropping them,
  ages were imputed using the mean age for each title/prefix (Mr, Mrs, Master, Miss…),
  since titles carry age information.

## Structure

- `notebooks/titanic_investigation.ipynb` — data cleaning and EDA, with
  survival-rate tables and visualisations (bar charts by sex, class, age group
  and family size).
- `data/titanic.csv` — the passenger dataset (891 rows).

## Running it

```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook notebooks/titanic_investigation.ipynb
```

## Next steps

- Boxplot of age distribution by survival
- Correlation heatmap
- A first predictive model (logistic regression) and honest evaluation
