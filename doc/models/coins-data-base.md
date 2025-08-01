
# Coins Data Base

## Structure

`CoinsDataBase`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string \| undefined` | Optional | coin ID |
| `symbol` | `string \| undefined` | Optional | coin symbol |
| `name` | `string \| undefined` | Optional | coin name |
| `webSlug` | `string \| undefined` | Optional | coin web slug |
| `assetPlatformId` | `string \| undefined` | Optional | coin asset platform ID |
| `platforms` | `Record<string, string> \| undefined` | Optional | coin asset platform and contract address |
| `detailPlatforms` | `Record<string, string> \| undefined` | Optional | detailed coin asset platform and contract address |
| `blockTimeInMinutes` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | blockchain block time in minutes |
| `hashingAlgorithm` | `string \| undefined` | Optional | blockchain hashing algorithm |
| `categories` | `string[] \| undefined` | Optional | coin categories |
| `previewListing` | `boolean \| undefined` | Optional | preview listing coin |
| `publicNotice` | `string \| undefined` | Optional | public notice |
| `additionalNotices` | `string[] \| undefined` | Optional | additional notices |
| `localization` | `Record<string, string> \| undefined` | Optional | coin name localization |
| `description` | `Record<string, string> \| undefined` | Optional | coin description |
| `links` | [`Links \| undefined`](../../doc/models/links.md) | Optional | links |
| `image` | [`Image \| undefined`](../../doc/models/image.md) | Optional | coin image url |
| `countryOrigin` | `string \| undefined` | Optional | coin country of origin |
| `genesisDate` | `string \| undefined` | Optional | coin genesis date |
| `sentimentVotesUpPercentage` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin sentiment votes up percentage |
| `sentimentVotesDownPercentage` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin sentiment votes down percentage |
| `watchlistPortfolioUsers` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | number of users watching this coin in portfolio |
| `marketCapRank` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin rank by market cap |
| `marketData` | [`MarketData \| undefined`](../../doc/models/market-data.md) | Optional | coin market data |
| `communityData` | [`CommunityData \| undefined`](../../doc/models/community-data.md) | Optional | coin community data |
| `developerData` | [`DeveloperData \| undefined`](../../doc/models/developer-data.md) | Optional | coin developer data |
| `statusUpdates` | `string[] \| undefined` | Optional | coin status updates |
| `lastUpdated` | `string \| undefined` | Optional | coin last updated timestamp |
| `tickers` | [`Ticker[] \| undefined`](../../doc/models/ticker.md) | Optional | coin tickers |

## Example (as JSON)

```json
{
  "id": "id0",
  "symbol": "symbol2",
  "name": "name0",
  "web_slug": "web_slug8",
  "asset_platform_id": "asset_platform_id2"
}
```

