# PPP Calculator

Original purchasing power parity salary converter built for learning and public use.

## What it does

Convert salary or amount between countries using PPP conversion factors from the World Bank API, not only market exchange rate.

Formula:

```text
PPP equivalent = amount / source country PPP factor * target country PPP factor
```

Example:

```text
₹1,00,000 India / 19.8389 * 1 = about $5,041 United States PPP equivalent
```

## World Bank API

The page loads the latest available PPP factors from the World Bank API:

```text
https://api.worldbank.org/v2/country/all/indicator/PA.NUS.PRVT.PP?format=json&per_page=20000&mrv=1
```

Indicator: `PA.NUS.PRVT.PP` — PPP conversion factor, households and NPISHs final consumption expenditure (LCU per international $).

If the API is unavailable, selected-country fallback factors are used.

## Source

World Bank API, indicator `PA.NUS.PRVT.PP`.

## Limitation

PPP is a national average. City rent, tax, health cost, school fees, family expenses and savings goal can change the real answer.

Education only. Not financial advice.

## Publish on GitHub Pages

1. Create a GitHub repository named `pppsalarycalculator.github.io`.
2. Upload `index.html` and `README.md`.
3. Open repository Settings.
4. Open Pages.
5. Select branch `main` and folder `/root`.
6. Save.

Public URL:

```text
https://pppsalarycalculator.github.io/
```
