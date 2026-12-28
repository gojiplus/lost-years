# Examples

This section contains practical examples demonstrating how to use the `lost_years` package to calculate expected years lost using different data sources.

## Overview

The examples showcase the three main functions of the package:

- **`lost_years_ssa`**: Calculate expected years lost using US Social Security Administration data
- **`lost_years_hld`**: Calculate expected years lost using international Human Life-Table Database 
- **`lost_years_who`**: Calculate expected years lost using WHO life expectancy data

## Available Examples

```{toctree}
:maxdepth: 1

examples/example
examples/corona_virus
examples/corona_virus_fr
examples/corona_virus_fr_daily
```

### Basic Usage Example
The basic example demonstrates simple usage with sample data across different countries and demographics.

### COVID-19 Analysis Examples
The notebooks use the age distribution of reported deaths to estimate average remaining life expectancy.

- [China](examples/corona_virus.ipynb) compares the 1981 Chinese male life table with the 2022 US table.
- [France](examples/corona_virus_fr.ipynb) counts each reported death once, using the last cumulative report.
- [France by reporting date](examples/corona_virus_fr_daily.ipynb) follows the cumulative average through May 17, 2020.

The death counts are in `examples/data/`. Run `lost_years update --source hld` before executing the notebooks. See the [data dictionary](data-dictionary.md) for the year matching rules. The WHO series available through the updater measures life expectancy at birth and cannot supply remaining years by age.
