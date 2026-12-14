# The Parity Clock

**When will each country close its gender gap, at the pace it has kept since 2006?**

The World Economic Forum calculates how many years the *world* needs to reach gender parity at the current pace. This project does the same **per country**, as a reusable "find your country" format that can be updated with every new edition of the Global Gender Gap Report.

By Richie de Haan · December 2026

## Links
- Flourish table, "find your country": https://public.flourish.studio/visualisation/31243425/
- Flourish line chart, projections for Iceland, France, Switzerland and the Netherlands: https://public.flourish.studio/visualisation/31243840/
- Article: https://richiedehaan.nl/portfolio/parity-clock/
- Interactive explorer: [link]
- 20-second video: [link]

## What's in this repository
| File / folder | What it is |
|---|---|
| `WEF_parity_clock_data_story.ipynb` | The full analysis: collecting, cleaning, checking, analysing and exporting the data |
| `data/raw/` | Data exactly as downloaded (never edited) |
| `data/clean/parity_clock.csv` | One row per country: score, pace, parity year, income group, population |
| `data/flourish/` | Files ready to upload to Flourish |
| `data/checks.csv` | Spot checks against the WEF reports |

## Sources
- World Economic Forum, *Global Gender Gap Report*, editions 2006–2026 (primary source for the index scores)
- Wikipedia, table "Global Gender Gap Report", downloaded 14 December 2026 (time series 2006–2025 plus the 2026 ranking; checked against the WEF reports, see below)
- World Bank API: country list with income groups, and total population (`SP.POP.TOTL`), downloaded 14 December 2026

## Method
- **Pace** = the slope of a straight trend line through a country's scores since its first edition, in percentage points per year
- **Parity year** = latest year + (100 − latest score) / pace. This is a projection "at the current pace", the same logic the WEF uses for its global figure. It is not a forecast.
- **Second estimate** with the pace over the last 10 years only, to show how sensitive the result is. Where the two estimates are far apart, the projection is uncertain.
- Included: countries with at least 12 editions that are in the 2026 edition (**129 countries**)
- Countries with (almost) no progress (less than 0.01 points per year) get no parity year
- Years after 2200 are shown as "After 2200": a straight line can't support that level of precision
- **Robustness check: half-life of the gap.** A straight line favours countries that start low and rise fast (catch-up effect) and penalises countries near the top, where the remaining gaps are hardest to close (ceiling effect). As a second measure, the notebook fits a trend to the *share of the remaining gap* closed per year and reports the number of years each country needs to halve its remaining gap. Conclusions in the article only rely on countries that score similarly on both measures.

## Checks
- **5 of 5** spot-checked scores matched the WEF Global Gender Gap Reports 2017 and 2021 (`data/checks.csv`)
- The Wikipedia time series had **misaligned 2023 values** for Jamaica, Japan and Kazakhstan (Japan showed 77.9 instead of 64.7). Corrected to the scores reported for the WEF Global Gender Gap Report 2023: Japan 0.647, Jamaica 0.779, Kazakhstan 0.721.
- **Gabon and Uzbekistan are missing** from the Wikipedia time series (included by the WEF since 2025 and 2024). They have too few editions to affect the Parity Clock.
- No duplicate country-years; all scores between 0 and 100; all country names matched to World Bank codes
- **Robustness:** the ranking by parity year and the ranking by half-life of the gap agree almost completely (Spearman correlation above 0.99; countries move a few places at most). The slow progress of the Netherlands (half-life 151 years), Denmark (94) and Sweden (254) holds on both measures, so it is not a side effect of the straight line.
- The 2023 correction for Japan moved its projected parity year from 2134 to 2206: an example of how one wrong value in a source changes the outcome
- Our rough global estimate (unweighted average of countries in every edition) is **93 years** to parity, against **120 years** in the WEF's 2026 report. Same order of magnitude; the difference comes from method: the WEF uses its constant sample of economies and its own calculation of the pace, while this project averages countries without weighting them by population.

## Limitations
- A straight line is a simplification: progress can speed up, stall or reverse
- Ceiling and catch-up effects: the clock measures momentum, not how equal a country is today (see the half-life check above)
- Some index values rely on data up to 10 years old (WEF methodology)
- The set of countries changes per edition
- Countries that went backwards get no parity year
- Population shares are dominated by a few very large countries, such as China and India

## Use of AI
The code was written with help from Claude (Anthropic). Every output was checked by running the notebook, by testing the results for plausibility, and against the sources above.
