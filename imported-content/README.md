# bestpricechart fair price methodology

**Canonical Reference & Live Lookup:** [https://bestpricechart.com/](https://bestpricechart.com/)

## Why Raw Average Prices Mislead Hardware Buyers

When consumers research fair market prices for electronics, appliances, HVAC systems, e-bikes, and power gear across retail and resale listings, naive arithmetic averages frequently collapse due to listing noise:

* **Accessory & Parts-Only Skew:** Low-cost replacement cables, manuals, protective cases, chargers, and "for parts or not working" listings drag raw averages far below complete-unit market value.
* **Small-Sample Volatility:** Categories or models with only a handful of active observations produce unstable price estimates.

## Interquartile Fair-Price Bands & Gating Rules

[BestPriceChart](https://bestpricechart.com/) publishes public USD fair-price reference bands built on three transparent rules:

{% stepper %}
{% step %}
### Accessory & Parts Filtering

Incomplete units, replacement parts, and accessory listings are filtered out prior to band calculation.
{% endstep %}

{% step %}
### Interquartile Range (Q1–Q3 & Median)

Instead of sensitive arithmetic means, each category and model exposes robust Q1, median, and Q3 USD reference bounds.
{% endstep %}

{% step %}
### Strict Sample-Size Withholding

Whenever fewer than 10 complete-unit samples are available, the fair-price band is explicitly withheld rather than guessed or extrapolated.
{% endstep %}
{% endstepper %}

## Open-Source MCP Integration

Developers and AI assistants can query fair-price bands directly via the MIT-licensed open-source MCP server:

* **npm / Official MCP Registry:** `bestpricechart-mcp` (`npx -y bestpricechart-mcp`)
* **Interactive Web Lookup & Buyer Calculators:** [https://bestpricechart.com/](https://bestpricechart.com/)
