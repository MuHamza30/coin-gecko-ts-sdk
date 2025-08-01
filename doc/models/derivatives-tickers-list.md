
# Derivatives Tickers List

## Structure

`DerivativesTickersList`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `market` | `string \| undefined` | Optional | derivative market name |
| `symbol` | `string \| undefined` | Optional | derivative ticker symbol |
| `indexId` | `string \| undefined` | Optional | derivative underlying asset |
| `price` | `string \| undefined` | Optional | derivative ticker price |
| `pricePercentageChange24h` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | derivative ticker price percentage change in 24 hours |
| `contractType` | `string \| undefined` | Optional | derivative contract type |
| `index` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | derivative underlying asset price |
| `basis` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | difference of derivative price and index price |
| `spread` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | derivative bid ask spread |
| `fundingRate` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | derivative funding rate |
| `openInterest` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | derivative open interest |
| `volume24h` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | derivative volume in 24 hours |
| `lastTradedAt` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | derivative last updated time |
| `expiredAt` | `string \| null \| undefined` | Optional | - |

## Example (as JSON)

```json
{
  "market": "market4",
  "symbol": "symbol2",
  "index_id": "index_id8",
  "price": "price6",
  "price_percentage_change_24h": 145.4
}
```

