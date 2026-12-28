# Lost Years: Expected Number of Years Lost

[![PyPI Version](https://img.shields.io/pypi/v/lost-years.svg)](https://pypi.python.org/pypi/lost-years)
[![Documentation Status](https://github.com/gojiplus/lost-years/actions/workflows/docs.yml/badge.svg)](https://gojiplus.github.io/lost-years/)
[![Downloads](https://static.pepy.tech/badge/lost-years)](https://pepy.tech/project/lost-years)

Mortality rate is puzzling to mortals. A better number is the expected number of years lost. (A yet better number would be quality-adjusted years lost.) To make it easier to calculate the expected years lost, `lost_years` provides a convenient way to join to the [SSA actuarial data](https://www.ssa.gov/oact/STATS/table4c6.html), [HLD data](https://www.lifetable.de/), and [WHO Global Health Observatory life expectancy](https://www.who.int/data/gho).

**The data is yours to update.** Only the SSA table ships in the wheel -- a US federal work in the public domain, 10 KB, so US lookups work offline the moment you install. HLD and WHO are downloaded on request, because lifetable.de asks that users fetch their own copy and because a packaged WHO table would be stale the day WHO revises it:

```bash
lost_years update --source all   # download, validate, install
lost_years status                # what is installed, and has upstream moved?
```

An update downloads to a scratch directory, builds a typed Parquet table, checks it against the declared schema, a row-count contract and the published life-expectancy figures, and **only then** swaps it into place. A truncated or corrupt download never replaces a working table. Each installed table carries a manifest recording its source URL, upstream release, fetch time, row count and SHA-256. See the [data dictionary](https://gojiplus.github.io/lost-years/data-dictionary.html) for the columns, the checks and the known upstream defects.

**Every lookup either answers the question asked or says it cannot.** Each function returns a `*_match_status` column, and a row that could not be matched carries a missing life expectancy rather than the nearest number that happened to be in the table. The matching rules for each source are summarized below.

The package exposes three functions: `lost_years_ssa`, `lost_years_hld`, and `lost_years_who`:

* **`lost_years_ssa`**: Joins to the [SSA Actuarial Life Table](https://www.ssa.gov/oact/STATS/table4c6.html), the one table that ships in the wheel.

    * **Inputs:** `age`, `sex`, `year`.
    * **Matching:** the matched age and year are reported in `ssa_age` and `ssa_year`, and `ssa_match_status` spells out how far the match reached. The package ships one SSA table (2022) and `lost_years_ssa` is explicitly a counterfactual, so a distant year is still answered -- from the 2022 table, saying so. Pass `year_tolerance=5` to refuse instead.
    * **What the function does:** `lost_years_ssa` is only applicable to the US, so it ignores country and gives the counterfactual of what the expected years lost would be if the person who died had US mortality.

* **`lost_years_hld`**: Joins to the international [life table](https://www.lifetable.de/) data.

    * **Inputs:** `age`, `sex`, `year`, `country` (ISO-3166-1 alpha-3, matched exactly and case-insensitively).
    * **Matching:** HLD is a collection of *published* life tables, so one country-year is often covered by several. The default returns the **single whole-country, total-population table** chosen by the documented rule in the data dictionary (`docs/source/data-dictionary.md`): drop HLD's redundant re-abridgements, quarantine tables whose recalculated and published life expectancies disagree, keep the tables whose period contains the requested year, prefer the narrowest period, and break what is left by a fixed convention. `hld_n_candidates` reports how many tables that last step chose between.
    * **Sub-populations:** HLD also carries regions, urban/rural splits, ethnic groups and socio-demographic groups. Pass `subpopulations=True` to get **one row per sub-population** instead of the national total; the output then has more rows than the input.
    * **Age intervals:** many HLD tables are abridged, so "age 20" may come from an interval covering 20-24. The matched interval is reported in `hld_age` and `hld_age_interval` (99 marks the open-ended top interval).

    * **Output**
        * HLD's own codebook is [`formats.pdf`](https://www.lifetable.de/File/GetDocument/formats.pdf), archived in this repository at `data/hld/source/formats.pdf`. For more information, check [HLD](https://www.lifetable.de/).
        * To make it easier to use, we normalize the column names.

* **`lost_years_who`**: Joins to the WHO Global Health Observatory [life expectancy at birth](https://www.who.int/data/gho) indicator.

    * **Inputs:** `sex`, `year`, `country`. **There is no age input**: the WHO table is GHO indicator WHOSIS_000001, life expectancy *at birth*, and has no age dimension. The returned column is named `who_life_expectancy_at_birth` to say so, and passing an `age` mapping raises `ValueError` rather than being ignored. For remaining life expectancy at a given age, use `lost_years_hld`.
    * **Matching:** the matched year is reported in `who_year`; the table covers 2000-2021 and a year outside it is answered from the nearest year, which `who_match_status` reports. Pass `year_tolerance` to refuse instead.

### Matching rules

| | SSA | HLD | WHO |
|---|---|---|---|
| country | ignored (US only) | exact ISO-3, case-insensitive | exact ISO-3, case-insensitive |
| year | nearest, distance reported | period must contain the year | nearest, distance reported |
| age | nearest, within 1 year | the interval containing the age | not applicable |
| missing input | returns nothing, with a reason | returns nothing, with a reason | returns nothing, with a reason |
| rows out | one per input row | one per input row (more with `subpopulations=True`) | one per input row |

## Application

The figures below were recomputed in August 2026 against the corrected lookups. The linked notebooks show the original analyses and are not re-executed against this release: the China notebook needs the `year_tolerance=50` described below before `lost_years_hld` returns anything, and the French daily series cannot be reproduced at all. Each figure and the condition it depends on are stated here.

We illustrate the use of the package by estimating the average number of years by which people's lives are shortened due to coronavirus.

**China:** [Table 1](https://weekly.chinacdc.cn/fileCCDCW/journal/article/ccdcw/2020/8/PDF/COVID-19.pdf#page=3) gives the age distribution of 1,023 people who died of COVID-19 in China. Using male life tables, rounded age group midpoints and age 85 for people aged 80 or older, [we find](https://github.com/gojiplus/lost-years/blob/master/docs/source/examples/corona_virus.ipynb) an average remaining life expectancy of **11.3 years**. The most recent Chinese table in this HLD release is from **1981**. We pass `year_tolerance=50` to allow the 39-year gap and check the matched year. Using the 2022 US Social Security Administration table for the same deaths gives **15.3 years**. For comparison, a 25-year-old man in the US table has **51 years** of remaining life expectancy.

**France:** Using [COVID-19 Electronic Death Certification Data (CEPIDC)](https://www.data.gouv.fr/datasets/donnees-de-certification-electronique-des-deces-associes-au-covid-19-cepidc/), [we find](https://github.com/gojiplus/lost-years/blob/master/docs/source/examples/corona_virus_fr.ipynb) an average of **8.9 years** for the 10,254 deaths reported through May 17, 2020. We use the 2020–22 French male life table and assign age 99 to people aged 90 or older. At age 95 the estimate is **9.0 years**. The [series by reporting date](https://github.com/gojiplus/lost-years/blob/master/docs/source/examples/corona_virus_fr_daily.ipynb) covers cumulative reports through May 17. The archive cannot establish what happened through July.

Both examples describe population averages. The records cannot tell us how long the people who died would otherwise have lived.


## Installation

We strongly recommend installing `lost_years` inside a Python virtual environment (see [venv documentation](https://docs.python.org/3/library/venv.html#creating-virtual-environments)).

```bash
pip install lost-years
```

## Using lost_years

### Command Line Interface

The package provides four command-line tools:

```bash
# Install the tables that are not shipped (HLD, WHO)
lost_years update --source all

# US data (SSA)
lost_years_ssa input.csv -o output.csv

# International data (HLD) 
lost_years_hld input.csv -o output.csv

# Global data (WHO)
lost_years_who input.csv -o output.csv
```

All commands expect a CSV file with columns for age, sex and year (and country for HLD/WHO; `lost_years_who` takes no age column). `lost_years_hld` also accepts `--subpopulations`, `--year-tolerance` and `--no-quarantine`. See the [full CLI documentation](https://gojiplus.github.io/lost-years/cli.html) for all options and examples.

### As an External Library

Please also look at the Jupyter notebook [example.ipynb](https://github.com/gojiplus/lost-years/blob/master/docs/source/examples/example.ipynb).

### As an External Library with Pandas DataFrame

```python
>>> import pandas as pd
>>> from lost_years import lost_years_ssa, lost_years_hld, lost_years_who
>>>
>>> df = pd.DataFrame({
...     'year':    [2003, 2019, 1999, 2001, 2006, 2014, 2004, 2003, 2014, 1997],
...     'country': ['BRA', 'BLZ', 'PHL', 'THA', 'CHE', 'MNE', 'SLV', 'MKD', 'MKD', 'LBN'],
...     'age':     [80, 5, 62, 7, 57, 44, 34, 46, 6, 49],
...     'sex':     ['M', 'M', 'F', 'F', 'F', 'M', 'F', 'M', 'F', 'F'],
... })
>>> df
   year country  age sex
0  2003     BRA   80   M
1  2019     BLZ    5   M
2  1999     PHL   62   F
3  2001     THA    7   F
4  2006     CHE   57   F
5  2014     MNE   44   M
6  2004     SLV   34   F
7  2003     MKD   46   M
8  2014     MKD    6   F
9  1997     LBN   49   F
>>>
>>> cols = ['year', 'age', 'sex', 'ssa_age', 'ssa_year', 'ssa_life_expectancy',
...         'ssa_match_status']
>>> lost_years_ssa(df)[cols]
   year  age sex  ssa_age  ssa_year  ssa_life_expectancy                                        ssa_match_status
0  2003   80   M       80      2022                 8.11  ok: table year 2022 for requested 2003 (19 years away)
1  2019    5   M        5      2022                70.29   ok: table year 2022 for requested 2019 (3 years away)
2  1999   62   F       62      2022                22.50  ok: table year 2022 for requested 1999 (23 years away)
3  2001    7   F        7      2022                73.69  ok: table year 2022 for requested 2001 (21 years away)
4  2006   57   F       57      2022                26.63  ok: table year 2022 for requested 2006 (16 years away)
5  2014   44   M       44      2022                34.19   ok: table year 2022 for requested 2014 (8 years away)
6  2004   34   F       34      2022                47.47  ok: table year 2022 for requested 2004 (18 years away)
7  2003   46   M       46      2022                32.46  ok: table year 2022 for requested 2003 (19 years away)
8  2014    6   F        6      2022                74.68   ok: table year 2022 for requested 2014 (8 years away)
9  1997   49   F       49      2022                33.63  ok: table year 2022 for requested 1997 (25 years away)
```

Every row is answered from the one packaged table, and every row says how far
that reach was. `lost_years_ssa(df, year_tolerance=5)` refuses the reach
instead, leaving only 2019 with a figure.

HLD matches on the period a life table actually covers, so a country-year no
table covers returns nothing. `year_tolerance` reaches to the nearest period
and records how far it reached:

```python
>>> cols = ['country', 'year', 'age', 'hld_life_expectancy', 'hld_year1',
...         'hld_year2', 'hld_age', 'hld_age_interval', 'hld_n_candidates',
...         'hld_match_status']
>>> lost_years_hld(df, year_tolerance=5)[cols]
  country  year  age  hld_life_expectancy  hld_year1  hld_year2  hld_age  hld_age_interval  hld_n_candidates                      hld_match_status
0     BRA  2003   80                 5.18     2001.0     2001.0     80.0              99.0               1.0    ok: nearest period, 2 year(s) away
1     BLZ  2019    5                  NaN        NaN        NaN      NaN               NaN               NaN  no eligible life table covering year
2     PHL  1999   62                20.07     2000.0     2000.0     60.0               5.0               1.0    ok: nearest period, 1 year(s) away
3     THA  2001    7                  NaN        NaN        NaN      NaN               NaN               NaN    no eligible life table for country
4     CHE  2006   57                28.92     2007.0     2007.0     57.0               1.0               2.0    ok: nearest period, 1 year(s) away
5     MNE  2014   44                  NaN        NaN        NaN      NaN               NaN               NaN  no eligible life table covering year
6     SLV  2004   34                46.54     2000.0     2000.0     30.0               5.0               1.0    ok: nearest period, 4 year(s) away
7     MKD  2003   46                28.36     2006.0     2008.0     46.0               1.0               1.0    ok: nearest period, 3 year(s) away
8     MKD  2014    6                72.26     2014.0     2016.0      6.0               1.0               3.0                                    ok
9     LBN  1997   49                31.99     1998.0     1998.0     45.0               5.0               1.0    ok: nearest period, 1 year(s) away
```

Thailand has no whole-country table in HLD at all -- only sub-national ones --
so it gets no estimate rather than a silently substituted sub-population
figure. Row 8 is the only exact match: the 2014-2016 Macedonian table covers
2014, three tables were eligible, and the tie-break convention picked one.

```python
>>> lost_years_who(df)[['country', 'year', 'sex', 'who_year',
...                     'who_life_expectancy_at_birth']]
  country  year sex  who_year  who_life_expectancy_at_birth
0     BRA  2003   M      2003                     68.878514
1     BLZ  2019   M      2019                     72.549151
2     PHL  1999   F      2000                     73.996939
3     THA  2001   F      2001                     75.472367
4     CHE  2006   F      2006                     83.621429
5     MNE  2014   M      2014                     74.057255
6     SLV  2004   F      2004                     77.488542
7     MKD  2003   M      2003                     70.946491
8     MKD  2014   F      2014                     77.304988
9     LBN  1997   F      2000                     77.000376
```

These are life expectancies **at birth**, not remaining years at the age in
each row -- the WHO table has no age dimension.

## Documentation

For more information, please see [project documentation](https://gojiplus.github.io/lost-years/).

## Authors

Suriyan Laohaprapanon and Gaurav Sood

## Contributor Code of Conduct

The project welcomes contributions from everyone! In fact, it depends on it. To maintain this welcoming atmosphere, and to collaborate in a fun and productive way, we expect contributors to the project to abide by the [Contributor Code of Conduct](https://www.contributor-covenant.org/version/2/0/code_of_conduct/).

## License

The package is released under the [MIT License](https://opensource.org/licenses/MIT).
