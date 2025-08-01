
# Derivatives Exchanges

## Structure

`DerivativesExchanges`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string \| undefined` | Optional | derivatives exchange name |
| `id` | `string \| undefined` | Optional | derivatives exchange ID |
| `openInterestBtc` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | derivatives exchange open interest in BTC |
| `tradeVolume24hBtc` | `string \| undefined` | Optional | derivatives exchange trade volume in BTC in 24 hours |
| `numberOfPerpetualPairs` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | number of perpetual pairs in the derivatives exchange |
| `numberOfFuturesPairs` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | number of futures pairs in the derivatives exchange |
| `image` | `string \| undefined` | Optional | derivatives exchange image url |
| `yearEstablished` | [`number \| null \| undefined`](../../doc/models/precision-enum.md) | Optional | derivatives exchange established year |
| `country` | `string \| null \| undefined` | Optional | derivatives exchange incorporated country |
| `description` | `string \| undefined` | Optional | derivatives exchange description |
| `url` | `string \| undefined` | Optional | derivatives exchange website url |

## Example (as JSON)

```json
{
  "name": "name6",
  "id": "id6",
  "open_interest_btc": 122.6,
  "trade_volume_24h_btc": "trade_volume_24h_btc0",
  "number_of_perpetual_pairs": 26.62
}
```

