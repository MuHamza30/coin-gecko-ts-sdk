
# Data 2

## Structure

`Data2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `marketCap` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | category market cap |
| `marketCapBtc` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | category market cap in btc |
| `totalVolume` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | category total volume |
| `totalVolumeBtc` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | category total volume in btc |
| `marketCapChangePercentage24h` | [`MarketCapChangePercentage24h \| undefined`](../../doc/models/market-cap-change-percentage-24-h.md) | Optional | category market cap change percentage in 24 hours |
| `sparkline` | `string \| undefined` | Optional | category sparkline image url |

## Example (as JSON)

```json
{
  "market_cap": 185.84,
  "market_cap_btc": 23.48,
  "total_volume": 16.06,
  "total_volume_btc": 198.68,
  "market_cap_change_percentage_24h": {
    "btc": 91.94,
    "usd": 66.02
  }
}
```

