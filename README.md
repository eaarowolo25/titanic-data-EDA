# Titanic Data EDA

An exploratory data analysis of passenger survival on the Titanic. This project
uses pandas, NumPy, matplotlib, and seaborn to clean 891 passenger records,
investigate the strongest relationships with survival, and present the findings
as tables and visualisations.

The project also preserves the full investigative process in a Jupyter
notebook rather than presenting only a final statistical summary.

## Research questions

- Did sex affect survival?
- Did passenger class affect survival?
- Did age affect survival, particularly for children and other age groups?
- Did fare and class interact in the passenger population?
- Did family size affect a passenger's chance of survival?

## Key findings

The dataset contains 891 passengers, of whom 38.4% survived.

| Question | Result |
| --- | --- |
| Sex | 74.2% of women survived, compared with 18.9% of men. |
| Passenger class | Survival was 63.0% in 1st class, 47.3% in 2nd class, and 24.2% in 3rd class. |
| Age | Children were more likely to survive than older passengers, and survival generally declined across older age groups. |
| Family size | Passengers travelling with a small family of 2-4 had the best outcomes; solo travellers and large families of 6 or more generally did worse. |

These findings describe associations in the dataset; they do not establish
causation. Sex and passenger class appear to be the strongest univariate
patterns in this analysis.

## Data and methodology

The source dataset is `titanic-investigation/data/titanic.csv`. It includes
passenger demographics, ticket and fare details, family relationships, embarkation
port, survival status, and cabin information.

The notebook performs the following work:

1. **Load and inspect** the 891-row dataset.
2. **Review missing values** in columns including `Age`, `Cabin`, and
   `Embarked`.
3. **Clean the data** by removing the `Cabin` column and extracting titles such
   as Mr, Mrs, Master, and Miss from passenger names.
4. **Impute missing ages** using the mean age associated with each title/prefix.
   This is preferable to dropping every passenger with missing age because titles
   retain some information about likely age.
5. **Create derived fields** for age groups and family size.
6. **Aggregate survival rates** by sex, passenger class, age group, and family
   size.
7. **Visualise comparisons** with bar charts and seaborn plots.

Age groups are defined as: child (-1-12), teen (13-19), young adult (20-30),
adult (31-50), and elderly (51-100). Family size is calculated as
`SibSp + Parch + 1`, including the passenger themselves.

## Project structure

```text
.
|-- README.md
`-- titanic-investigation/
    |-- README.md
    |-- requirements.txt
    |-- data/
    |   `-- titanic.csv
    `-- notebooks/
        `-- titanic_investigation.ipynb
```

- `titanic-investigation/notebooks/titanic_investigation.ipynb` contains the
  cleaning steps, grouped tables, conclusions, and charts.
- `titanic-investigation/data/titanic.csv` contains the source data.
- `titanic-investigation/README.md` provides a concise project summary.
- `titanic-investigation/requirements.txt` lists the Python dependencies.

## Setup

Python 3 and Jupyter Notebook are required.

```bash
git clone https://github.com/eaarowolo25/titanic-data-EDA.git
cd titanic-data-EDA
pip install -r titanic-investigation/requirements.txt
```

## Running the notebook

```bash
cd titanic-investigation
jupyter notebook notebooks/titanic_investigation.ipynb
```

The notebook uses a relative path to `../data/titanic.csv`, so open or run it
from the `titanic-investigation` directory.

## Current visualisations

The notebook includes charts for:

- survival rate by sex;
- survival rate by passenger class;
- survival rate by age group and sex;
- survival rate by family size.

It also compares average age and fare across passenger classes.

## Limitations

- Age imputation uses prefix-level means and does not account for uncertainty
  introduced by filling missing values.
- Univariate charts do not control for interactions between sex, age, class,
  fare, and family size.
- The dataset is a historical sample and is not a representative population
  for all passenger travel.
- The analysis is descriptive; no predictive model is included yet.

## Next steps

- Compare age distributions for survivors and non-survivors with a boxplot.
- Explore correlations and interactions with a heatmap and grouped summaries.
- Use logistic regression or another baseline model to predict survival.
- Report model performance with cross-validation and an appropriate held-out test
  set.
- Use more robust missing-value and feature-engineering pipelines.
