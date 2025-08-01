
# Data 3

## Structure

`Data3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `activeCryptocurrencies` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | number of active cryptocurrencies |
| `upcomingIcos` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | number of upcoming icos |
| `ongoingIcos` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | number of ongoing icos |
| `endedIcos` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | number of ended icos |
| `markets` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | number of exchanges |
| `totalMarketCap` | [`TotalMarketCap \| undefined`](../../doc/models/total-market-cap.md) | Optional | cryptocurrencies total market cap |
| `totalVolume` | [`TotalVolume2 \| undefined`](../../doc/models/total-volume-2.md) | Optional | cryptocurrencies total volume |
| `marketCapPercentage` | [`MarketCapPercentage \| undefined`](../../doc/models/market-cap-percentage.md) | Optional | cryptocurrencies market cap percentage |
| `marketCapChangePercentage24hUsd` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | cryptocurrencies market cap change percentage in 24 hours in usd |
| `updatedAt` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | - |

## Example (as JSON)

```json
{
  "active_cryptocurrencies": 153.76,
  "upcoming_icos": 189.74,
  "ongoing_icos": 100.52,
  "ended_icos": 10.02,
  "markets": 128.96
}
```

