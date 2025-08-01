
# Coins Historical Data

## Structure

`CoinsHistoricalData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string \| undefined` | Optional | coin ID |
| `symbol` | `string \| undefined` | Optional | coin symbol |
| `name` | `string \| undefined` | Optional | coin name |
| `localization` | `Record<string, string> \| undefined` | Optional | coin localization |
| `image` | [`Image1 \| undefined`](../../doc/models/image-1.md) | Optional | coin image url |
| `marketData` | [`MarketData1 \| undefined`](../../doc/models/market-data-1.md) | Optional | coin market data |
| `communityData` | [`CommunityData1 \| undefined`](../../doc/models/community-data-1.md) | Optional | coin community data |
| `developerData` | [`DeveloperData1 \| undefined`](../../doc/models/developer-data-1.md) | Optional | coin developer data |
| `publicInterestStats` | [`PublicInterestStats \| undefined`](../../doc/models/public-interest-stats.md) | Optional | coin public interest stats |

## Example (as JSON)

```json
{
  "id": "id4",
  "symbol": "symbol6",
  "name": "name4",
  "localization": {
    "key0": "localization6",
    "key1": "localization7",
    "key2": "localization8"
  },
  "image": {
    "thumb": "thumb4",
    "small": "small0"
  }
}
```

