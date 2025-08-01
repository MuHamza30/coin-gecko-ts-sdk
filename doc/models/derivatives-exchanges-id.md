
# Derivatives Exchanges ID

## Structure

`DerivativesExchangesID`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string \| undefined` | Optional | derivatives exchange name |
| `openInterestBtc` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | derivatives exchange open interest in BTC |
| `tradeVolume24hBtc` | `string \| undefined` | Optional | derivatives exchange trade volume in BTC in 24 hours |
| `numberOfPerpetualPairs` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | number of perpetual pairs in the derivatives exchange |
| `numberOfFuturesPairs` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | number of futures pairs in the derivatives exchange |
| `image` | `string \| undefined` | Optional | derivatives exchange image url |
| `yearEstablished` | [`number \| null \| undefined`](../../doc/models/precision-enum.md) | Optional | derivatives exchange established year |
| `country` | `string \| null \| undefined` | Optional | derivatives exchange incorporated country |
| `description` | `string \| undefined` | Optional | derivatives exchange description |
| `url` | `string \| undefined` | Optional | derivatives exchange website url |
| `tickers` | [`DerivativesTickersList[] \| undefined`](../../doc/models/derivatives-tickers-list.md) | Optional | - |

## Example (as JSON)

```json
{
  "name": "name8",
  "open_interest_btc": 35.98,
  "trade_volume_24h_btc": "trade_volume_24h_btc2",
  "number_of_perpetual_pairs": 113.24,
  "number_of_futures_pairs": 215.44
}
```

