# IMDb Top 100 Movies — Exploratory Data Analysis

<p>
  <img src="https://img.shields.io/badge/Python-0B1221?style=flat-square&logo=python&logoColor=22D3EE" alt="Python" />
  <img src="https://img.shields.io/badge/Pandas-0B1221?style=flat-square&logo=pandas&logoColor=38BDF8" alt="Pandas" />
  <img src="https://img.shields.io/badge/NumPy-0B1221?style=flat-square&logo=numpy&logoColor=3B82F6" alt="NumPy" />
  <img src="https://img.shields.io/badge/Seaborn-0B1221?style=flat-square&logo=python&logoColor=8B5CF6" alt="Seaborn" />
  <img src="https://img.shields.io/badge/Jupyter-0B1221?style=flat-square&logo=jupyter&logoColor=F97316" alt="Jupyter Notebook" />
</p>

## Project Overview

An exploratory data analysis notebook (`IMDb+Movie+Assignment.ipynb`) examining **100 top-rated movies (2010–2016)** across financial metrics (`budget`, `Gross`, derived `profit`), critical vs. audience ratings (`MetaCritic` and `IMDb_rating`), cast popularity, runtime distributions, and voter demographics by genre and region.

## Problem Statement

Using historical film performance and audience voting breakdowns, identify how production budgets relate to profit, how critics and general audiences align on ratings, and how voting patterns vary across genres, gender groups, age brackets, and US vs. non-US voters.

## Dataset Overview (Verified from Notebook)

- **File referenced**: `Movie+Assignment+Data.csv` (not committed in repository)
- **Dimensions**: `100` rows × `62` columns
- **Scope**: Top-rated films from 2010–2016 with box office, cast Facebook likes, genres, MPAA rating, and segmented IMDb voting counts (`CVotes*`, `Votes*`)

## Analysis Tasks Covered

1. **Data Inspection**: Shape, column types, and null-value audit.
2. **Financial Scaling & Profitability**: Converts `budget` and `Gross` from USD to million USD, creates `profit`, extracts the top 10 profitable films, plots Budget vs. Profit scatter chart, and investigates negative-profit entries (e.g., domestic-only gross data note on *Tangled*).
3. **Critics vs. Audiences**: Rescales `MetaCritic` to a 10-point scale and computes `Avg_rating` alongside `IMDb_rating`.
4. **Cast Popularity**: Aggregates `actor_1/2/3_facebook_likes` to surface the highest-combined-popularity trios.
5. **Runtime & R-Rated Analysis**: Plots movie runtime distribution and identifies the top 10 R-rated films by under-18 votes (`CVotesU18`).
6. **Demographic & Genre Analysis**: Aggregates movies across `genre_1/2/3`, filters genres with at least 10 occurrences, generates genre countplots, gender × genre vote heatmaps, US vs. non-US boxplots (`IFUS`), and top-1000 voter genre preferences (`CVotes1000`).

## Tech Stack

- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- Jupyter Notebook

## Installation & Execution

```bash
git clone https://github.com/12205120/IMDB.git
cd IMDB
pip install pandas numpy matplotlib seaborn jupyter
```

Place `Movie+Assignment+Data.csv` in the repository root directory and run:

```bash
jupyter notebook "IMDb+Movie+Assignment.ipynb"
```

## Limitations & Future Improvements

- **Missing Dataset File**: `Movie+Assignment+Data.csv` is not included in this repo.
- **Incomplete Optional Subtask**: Subtask 2.5 (balanced actor trio filter) is left as a placeholder cell.
- **Deprecated Plot Call**: Replace `sns.distplot(df["Runtime"])` with `sns.histplot(..., kde=True)` for modern Seaborn compatibility.
- **Documentation & Insights**: Add exported chart PNGs and written key takeaways beneath each visual section, and consider renaming the repo to `imdb-movie-eda`.

## Author

**Shaik Rameez** — [GitHub @12205120](https://github.com/12205120)
