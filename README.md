# U.S. Food Import Trends and Forecasts

**Analyzed how U.S. food import values and volumes have changed, forecast the next five years, and flagged the most volatile food categories.**

Team capstone project for MGT 286B. Built in R (R Markdown).

---

## Questions

1. How have import value and volume changed over time for each food category?
2. Do value and volume move together?
3. What will import values look like over the next five years?
4. Which categories are the most volatile?

## Data

U.S. food import data from Data.gov, by commodity, country and year, starting in 1999 (`FoodImports.csv`), plus world value and volume series by category (`FoodImports_WorldData.xlsx`).

Categories analyzed: meats, fruits, vegetables, grains, dairy and fish.

## Approach

For each category:

1. **Trend:** import value (million USD) and volume (thousand metric tons) over time.
2. **Correlation** between value and volume.
3. **Forecast:** linear regression of value on year, projected five years ahead.
4. **Volatility:** years with more than a 10% year-over-year change.
5. **Prescriptive insight** for supply chain planning.

Model checks: cross-validation with a train/test split, residual and normality plots, and a linear vs. log (non-linear) fit comparison.

## Key findings

- **Volatility shows little trend over time.** Across the six categories, the volatility regressions explained between 0.6% and 26.9% of the variation (R² 0.006 to 0.269).
- **Linear trend forecasts give a five-year baseline** for each category, checked with a train/test split and compared against a log (non-linear) fit.

## Files

| File | What it is |
|---|---|
| `MGT286B_WorldData_LMForecast.rmd` | Main analysis in R Markdown |
| `MGT286B_WorldData_LMForecast_Enhanced.pdf` / `.html` | Rendered report with model evaluation |
| `286.Rmd`, `286.pdf` | Earlier version of the analysis |
| `Document 2.docx` | Written report |
| `FoodImports.csv`, `FoodImports_WorldData.xlsx` | Data |

## Skills

R · tidyverse · ggplot2 · Linear regression forecasting · Cross-validation · Volatility analysis
