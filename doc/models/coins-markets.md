
# Coins Markets

## Structure

`CoinsMarkets`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string \| undefined` | Optional | coin ID |
| `symbol` | `string \| undefined` | Optional | coin symbol |
| `name` | `string \| undefined` | Optional | coin name |
| `image` | `string \| undefined` | Optional | coin image url |
| `currentPrice` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin current price in currency |
| `marketCap` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin market cap in currency |
| `marketCapRank` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin rank by market cap |
| `fullyDilutedValuation` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin fully diluted valuation (fdv) in currency |
| `totalVolume` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin total trading volume in currency |
| `high24h` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin 24hr price high in currency |
| `low24h` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin 24hr price low in currency |
| `priceChange24h` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin 24hr price change in currency |
| `priceChangePercentage24h` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin 24hr price change in percentage |
| `marketCapChange24h` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin 24hr market cap change in currency |
| `marketCapChangePercentage24h` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin 24hr market cap change in percentage |
| `circulatingSupply` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin circulating supply |
| `totalSupply` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin total supply |
| `maxSupply` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin max supply |
| `ath` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin all time high (ATH) in currency |
| `athChangePercentage` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin all time high (ATH) change in percentage |
| `athDate` | `string \| undefined` | Optional | coin all time high (ATH) date |
| `atl` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin all time low (atl) in currency |
| `atlChangePercentage` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin all time low (atl) change in percentage |
| `atlDate` | `string \| undefined` | Optional | coin all time low (atl) date |
| `roi` | `string \| undefined` | Optional | - |
| `lastUpdated` | `string \| undefined` | Optional | coin last updated timestamp |

## Example (as JSON)

```json
{
  "id": "id4",
  "symbol": "symbol6",
  "name": "name4",
  "image": "image2",
  "current_price": 139.5
}
```

