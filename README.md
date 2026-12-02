# Clay County Property Tax Calculator

Estimates Clay County, Missouri property tax for any combination of city, school, fire, ambulance and library districts, with senior freeze savings. Pick the tax year (2025 or 2026) to figure that year's bill with that year's levy rates.

Live site: https://tomhoward1882.github.io/Clay-tax-calc/

Rates: 2026 estimated certified levies from the Clay County Clerk (October 2026), 2025 certified levies from the Clay County tax-rate export, and 2024 levies (used only as a senior freeze base year).

## Adding a new tax year

All in `index.html`:

1. In `YEARS`, add the year with `bill: true` and a one-line `source` for its rates. The newest bill year becomes the default.
2. In `DATA`, add the year's rate to every levy's `r`, for example `"r":{"2024":0.2227,"2025":0.2101,"2026":0.2101,"2027":0.2050}`. A levy with no rate for a year is left off that year's bill (the browser console warns about any missing rates).
3. If the county published only a district total, add the year to that district's `est` list so the "split est." tag shows.

The senior freeze base-year list fills itself with every year before the selected bill year.
