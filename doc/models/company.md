
# Company

## Structure

`Company`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string \| undefined` | Optional | company name |
| `symbol` | `string \| undefined` | Optional | company symbol |
| `country` | `string \| undefined` | Optional | company incorporated country |
| `totalHoldings` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | total btc/eth holdings of company |
| `totalEntryValueUsd` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | total entry value in usd |
| `totalCurrentValueUsd` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | total current value of btc/eth holdings in usd |
| `percentageOfTotalSupply` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | percentage of total btc/eth supply |

## Example (as JSON)

```json
{
  "name": "name2",
  "symbol": "symbol4",
  "country": "country6",
  "total_holdings": 179.52,
  "total_entry_value_usd": 219.38
}
```

