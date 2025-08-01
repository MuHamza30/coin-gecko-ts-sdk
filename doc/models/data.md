
# Data

## Structure

`Data`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `price` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin price in usd |
| `priceBtc` | `string \| undefined` | Optional | coin price in btc |
| `priceChangePercentage24h` | [`PriceChangePercentage24h \| undefined`](../../doc/models/price-change-percentage-24-h.md) | Optional | coin price change percentage in 24 hours |
| `marketCap` | `string \| undefined` | Optional | coin market cap in usd |
| `marketCapBtc` | `string \| undefined` | Optional | coin market cap in btc |
| `totalVolume` | `string \| undefined` | Optional | coin total volume in usd |
| `totalVolumeBtc` | `string \| undefined` | Optional | coin total volume in btc |
| `sparkline` | `string \| undefined` | Optional | coin sparkline image url |
| `content` | `string \| undefined` | Optional | - |

## Example (as JSON)

```json
{
  "price": 171.88,
  "price_btc": "price_btc6",
  "price_change_percentage_24h": {
    "btc": 2.06,
    "usd": 23.86
  },
  "market_cap": "market_cap6",
  "market_cap_btc": "market_cap_btc8"
}
```

