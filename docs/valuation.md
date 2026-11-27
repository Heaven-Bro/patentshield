# Portfolio valuation

Scenarios are created under a valuation study. Calculations use bounded `Decimal` arithmetic. Scenario revisions are append-only and preserve the assumptions, calculated result, methodology version, and asset-manifest hash.

| Method | Meaning | Core inputs |
|---|---|---|
| `INCOME` | Relief-from-royalty discounted projection | `annual_revenue`, `royalty_rate`, `annual_revenue_growth_rate`, `discount_rate`, `tax_rate`, `projection_years`; optional terminal-value inputs |
| `MARKET` | Weighted comparable transactions | 1 to 50 sourced `comparables` (`label`, `transaction_value`, `weight`, `adjustment_rate`, evidence reference or HTTPS source) |
| `COST` | Replacement cost less obsolescence | `replacement_cost`, `obsolescence_rate`, optional `documented_additional_costs` |

The discount input is named `discount_rate`, not `wacc`. When `include_terminal_value` is `true`, provide `terminal_growth_rate`, which must be lower than `discount_rate`.

## Create a study

```http
POST /api/v1/valuation/studies/
```

```json
{ "title": "Semiconductor IP portfolio diligence", "description": "Illustrative workspace", "currency": "USD" }
```

## Income scenario

```http
POST /api/v1/valuation/studies/{study_id}/scenarios/
```

```json
{
  "name": "Base case — relief from royalty",
  "method": "INCOME",
  "currency": "USD",
  "assumptions": {
    "annual_revenue": "2500000",
    "royalty_rate": "0.04",
    "annual_revenue_growth_rate": "0.05",
    "discount_rate": "0.12",
    "tax_rate": "0.25",
    "projection_years": 5,
    "include_terminal_value": false,
    "basis_note": "Illustrative internal forecast; replace with an approved source."
  }
}
```

## Cost and market assumptions

```json
{ "replacement_cost": "120000", "obsolescence_rate": "0.15", "documented_additional_costs": "5000", "basis_note": "Illustrative evidence." }
```

```json
{
  "comparables": [
    { "label": "Comparable A", "transaction_value": "950000", "weight": "1.0", "adjustment_rate": "0.05",
      "evidence_reference": "Deal memo / record ID", "transaction_date": "2025-06-30", "notes": "Explain comparability." }
  ],
  "basis_note": "Illustrative comparable set; verify transaction evidence."
}
```

> Outputs are assumption-driven indicated values. They are not independently verified market prices, investment advice, or a certified valuation opinion.
