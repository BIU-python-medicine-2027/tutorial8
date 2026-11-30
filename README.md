# Tutorial 8 — Data processing with pandas

Practice for lecture 8: build and edit a table with **pandas**, then clean, filter, group and plot a real dataset (basis for **PS8**).

**Colab from GitHub:** use **Ctrl+click** / **⌘+click** (or middle-click) so Colab opens in a new tab.

- <a href="https://colab.research.google.com/github/BIU-python-medicine-2027/tutorial8/blob/main/pandas_basic.ipynb" target="_blank" rel="noopener noreferrer"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Pandas basic"/></a> `pandas_basic.ipynb`
- <a href="https://colab.research.google.com/github/BIU-python-medicine-2027/tutorial8/blob/main/data_processing.ipynb" target="_blank" rel="noopener noreferrer"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Data processing"/></a> `data_processing.ipynb`

## Order in class

1. `pandas_basic.ipynb` — Series and DataFrame, adding a column and a row, `dtypes`, `.at`, saving to CSV/Excel and loading back.
2. `data_processing.ipynb` — Palmer Penguins: `read_csv` from a URL, filtering, `dropna`, `drop_duplicates`, z-score outliers, `describe`, `groupby`, histograms and `seaborn` plots.

## New ideas to introduce briefly

`pd.Series` · `pd.DataFrame` · `df["col"] = ...` · `df.loc` / `df.at` · `df.dtypes` · `to_csv` / `read_csv` · `dropna` · `drop_duplicates` · z-score · `groupby` · `sns.relplot`

## Colab tips

- Write your answer in the empty code cell below each task; run with **Shift+Enter**.
- Files you save (`to_csv`) appear in the **Files** panel on the left; download / upload them from there.
- **File ▸ Save a copy in GitHub** saves the notebook to a repository — you will use exactly this in **PS8**, so it is worth trying once now.

No commit is required for the tutorial itself (PS8 is the submission).
