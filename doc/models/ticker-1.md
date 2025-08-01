
# Ticker 1

## Structure

`Ticker1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `base` | `string \| undefined` | Optional | coin ticker base currency |
| `target` | `string \| undefined` | Optional | coin ticker target currency |
| `market` | [`Market1 \| undefined`](../../doc/models/market-1.md) | Optional | coin ticker exchange |
| `last` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin ticker last price |
| `volume` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin ticker volume |
| `costToMoveUpUsd` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin ticker cost to move up in usd |
| `costToMoveDownUsd` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin ticker cost to move down in usd |
| `convertedLast` | [`ConvertedLast \| undefined`](../../doc/models/converted-last.md) | Optional | coin ticker converted last price |
| `convertedVolume` | [`ConvertedVolume \| undefined`](../../doc/models/converted-volume.md) | Optional | coin ticker converted volume |
| `trustScore` | `string \| undefined` | Optional | coin ticker trust score |
| `bidAskSpreadPercentage` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin ticker bid ask spread percentage |
| `timestamp` | `string \| undefined` | Optional | coin ticker timestamp |
| `lastTradedAt` | `string \| undefined` | Optional | coin ticker last traded timestamp |
| `lastFetchAt` | `string \| undefined` | Optional | coin ticker last fetch timestamp |
| `isAnomaly` | `boolean \| undefined` | Optional | coin ticker anomaly |
| `isStale` | `boolean \| undefined` | Optional | coin ticker stale |
| `tradeUrl` | `string \| undefined` | Optional | coin ticker trade url |
| `tokenInfoUrl` | `string \| null \| undefined` | Optional | coin ticker token info url |
| `coinId` | `string \| undefined` | Optional | coin ticker base currency coin ID |
| `targetCoinId` | `string \| undefined` | Optional | coin ticker target currency coin ID |

## Example (as JSON)

```json
{
  "base": "base6",
  "target": "target2",
  "market": {
    "name": "name0",
    "identifier": "identifier2",
    "has_trading_incentive": false,
    "logo": "logo6"
  },
  "last": 196.0,
  "volume": 195.86
}
```

