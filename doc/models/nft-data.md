
# NFT Data

## Structure

`NFTData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string \| undefined` | Optional | NFT collection ID |
| `contractAddress` | `string \| undefined` | Optional | NFT collection contract address |
| `assetPlatformId` | `string \| undefined` | Optional | NFT collection asset platform ID |
| `name` | `string \| undefined` | Optional | NFT collection name |
| `symbol` | `string \| undefined` | Optional | NFT collection symbol |
| `image` | [`Image3 \| undefined`](../../doc/models/image-3.md) | Optional | NFT collection image url |
| `bannerImage` | [`BannerImage \| undefined`](../../doc/models/banner-image.md) | Optional | NFT collection banner image url |
| `description` | `string \| undefined` | Optional | NFT collection description |
| `nativeCurrency` | `string \| undefined` | Optional | NFT collection native currency |
| `nativeCurrencySymbol` | `string \| undefined` | Optional | NFT collection native currency symbol |
| `marketCapRank` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin market cap rank |
| `floorPrice` | [`FloorPrice \| undefined`](../../doc/models/floor-price.md) | Optional | NFT collection floor price |
| `marketCap` | [`MarketCap2 \| undefined`](../../doc/models/market-cap-2.md) | Optional | NFT collection market cap |
| `volume24h` | [`Volume24h \| undefined`](../../doc/models/volume-24-h.md) | Optional | NFT collection volume in 24 hours |
| `floorPriceInUsd24hPercentageChange` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | NFT collection floor price in usd 24 hours percentage change |
| `floorPrice24hPercentageChange` | [`FloorPrice24hPercentageChange \| undefined`](../../doc/models/floor-price-24-h-percentage-change.md) | Optional | - |
| `marketCap24hPercentageChange` | [`MarketCap24hPercentageChange \| undefined`](../../doc/models/market-cap-24-h-percentage-change.md) | Optional | NFT collection market cap 24 hours percentage change |
| `volume24hPercentageChange` | [`Volume24hPercentageChange \| undefined`](../../doc/models/volume-24-h-percentage-change.md) | Optional | NFT collection volume in 24 hours percentage change |
| `numberOfUniqueAddresses` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | number of unique address owning the NFTs |
| `numberOfUniqueAddresses24hPercentageChange` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | number of unique address owning the NFTs 24 hours percentage change |
| `volumeInUsd24hPercentageChange` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | NFT collection volume in usd 24 hours percentage change |
| `totalSupply` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | NFT collection total supply |
| `oneDaySales` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | NFT collection one day sales |
| `oneDaySales24hPercentageChange` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | NFT collection one day sales 24 hours percentage change |
| `oneDayAverageSalePrice` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | NFT collection one day average sale price |
| `oneDayAverageSalePrice24hPercentageChange` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | NFT collection one day average sale price 24 hours percentage change |
| `links` | [`Links1 \| undefined`](../../doc/models/links-1.md) | Optional | NFT collection links |
| `floorPrice7dPercentageChange` | [`FloorPrice7dPercentageChange \| undefined`](../../doc/models/floor-price-7-d-percentage-change.md) | Optional | NFT collection floor price 7 days percentage change |
| `floorPrice14dPercentageChange` | [`FloorPrice14dPercentageChange \| undefined`](../../doc/models/floor-price-14-d-percentage-change.md) | Optional | NFT collection floor price 14 days percentage change |
| `floorPrice30dPercentageChange` | [`FloorPrice30dPercentageChange \| undefined`](../../doc/models/floor-price-30-d-percentage-change.md) | Optional | NFT collection floor price 30 days percentage change |
| `floorPrice60dPercentageChange` | [`FloorPrice60dPercentageChange \| undefined`](../../doc/models/floor-price-60-d-percentage-change.md) | Optional | NFT collection floor price 60 days percentage change |
| `floorPrice1yPercentageChange` | [`FloorPrice1yPercentageChange \| undefined`](../../doc/models/floor-price-1-y-percentage-change.md) | Optional | NFT collection floor price 1 year percentage change |
| `explorers` | [`Explorer[] \| undefined`](../../doc/models/explorer.md) | Optional | NFT collection block explorers links |
| `userFavoritesCount` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | NFT collection user favorites count |
| `ath` | [`Ath1 \| undefined`](../../doc/models/ath-1.md) | Optional | NFT collection all time highs |
| `athChangePercentage` | [`AthChangePercentage1 \| undefined`](../../doc/models/ath-change-percentage-1.md) | Optional | NFT collection all time highs change percentage |
| `athDate` | [`AthDate1 \| undefined`](../../doc/models/ath-date-1.md) | Optional | NFT collection all time highs date |

## Example (as JSON)

```json
{
  "id": "id0",
  "contract_address": "contract_address4",
  "asset_platform_id": "asset_platform_id2",
  "name": "name0",
  "symbol": "symbol2"
}
```

