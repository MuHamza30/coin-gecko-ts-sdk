
# Categories

## Structure

`Categories`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string \| undefined` | Optional | category ID |
| `name` | `string \| undefined` | Optional | category name |
| `marketCap` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | category market cap |
| `marketCapChange24h` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | category market cap change in 24 hours |
| `content` | `string \| undefined` | Optional | category description |
| `top3CoinsId` | `string[] \| undefined` | Optional | IDs of top 3 coins in the category |
| `top3Coins` | `string[] \| undefined` | Optional | images of top 3 coins in the category |
| `volume24h` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | category volume in 24 hours |
| `updatedAt` | `string \| undefined` | Optional | category last updated time |

## Example (as JSON)

```json
{
  "id": "id4",
  "name": "name4",
  "market_cap": 30.16,
  "market_cap_change_24h": 159.28,
  "content": "content8"
}
```

