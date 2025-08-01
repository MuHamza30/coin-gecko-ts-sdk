
# Simple Token Price

## Structure

`SimpleTokenPrice`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `usd` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | price in USD |
| `usdMarketCap` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | market cap in USD |
| `usd24hVol` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | 24hr volume in USD |
| `usd24hChange` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | 24hr change in USD |
| `lastUpdatedAt` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | last updated timestamp |

## Example (as JSON)

```json
{
  "0x2260fac5e5542a773aa44fbcfedf7c193bc2c599": {
    "usd": 67187.3358936566,
    "usd_market_cap": 1317802988326.25,
    "usd_24h_vol": 31260929299.5248,
    "usd_24h_change": 3.63727894677354,
    "last_updated_at": 1711356300
  },
  "usd": 79.5,
  "usd_market_cap": 248.24,
  "usd_24h_vol": 147.84,
  "usd_24h_change": 90.24,
  "last_updated_at": 159.18
}
```

