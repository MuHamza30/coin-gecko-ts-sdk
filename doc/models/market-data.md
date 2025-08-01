
# Market Data

coin market data

## Structure

`MarketData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `currentPrice` | [`CurrentPrice \| undefined`](../../doc/models/current-price.md) | Optional | coin current price in currency |
| `totalValueLocked` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | total value locked |
| `mcapToTvlRatio` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | market cap to total value locked ratio |
| `fdvToTvlRatio` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | fully diluted valuation to total value locked ratio |
| `roi` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin return on investment |
| `ath` | [`Ath \| undefined`](../../doc/models/ath.md) | Optional | coin all time high (ATH) in currency |
| `athChangePercentage` | [`AthChangePercentage \| undefined`](../../doc/models/ath-change-percentage.md) | Optional | coin all time high (ATH) change in percentage |
| `athDate` | [`AthDate \| undefined`](../../doc/models/ath-date.md) | Optional | coin all time high (ATH) date |
| `atl` | [`Atl \| undefined`](../../doc/models/atl.md) | Optional | coin all time low (atl) in currency |
| `atlChangePercentage` | [`AtlChangePercentage \| undefined`](../../doc/models/atl-change-percentage.md) | Optional | coin all time low (atl) change in percentage |
| `atlDate` | [`AtlDate \| undefined`](../../doc/models/atl-date.md) | Optional | coin all time low (atl) date |
| `marketCap` | [`MarketCap \| undefined`](../../doc/models/market-cap.md) | Optional | coin market cap in currency |
| `marketCapRank` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin rank by market cap |
| `fullyDilutedValuation` | [`FullyDilutedValuation \| undefined`](../../doc/models/fully-diluted-valuation.md) | Optional | coin fully diluted valuation (fdv) in currency |
| `marketCapFdvRatio` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | market cap to fully diluted valuation ratio |
| `totalVolume` | [`TotalVolume \| undefined`](../../doc/models/total-volume.md) | Optional | coin total trading volume in currency |
| `high24h` | [`High24h \| undefined`](../../doc/models/high-24-h.md) | Optional | coin 24hr price high in currency |
| `low24h` | [`Low24h \| undefined`](../../doc/models/low-24-h.md) | Optional | coin 24hr price low in currency |
| `priceChange24h` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin 24hr price change in currency |
| `priceChangePercentage24h` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin 24hr price change in percentage |
| `priceChangePercentage7d` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin 7d price change in percentage |
| `priceChangePercentage14d` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin 14d price change in percentage |
| `priceChangePercentage30d` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin 30d price change in percentage |
| `priceChangePercentage60d` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin 60d price change in percentage |
| `priceChangePercentage200d` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin 200d price change in percentage |
| `priceChangePercentage1y` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin 1y price change in percentage |
| `marketCapChange24h` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin 24hr market cap change in currency |
| `marketCapChangePercentage24h` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin 24hr market cap change in percentage |
| `priceChangePercentage1hInCurrency` | [`PriceChangePercentage1hInCurrency \| undefined`](../../doc/models/price-change-percentage-1-h-in-currency.md) | Optional | coin 1h price change in currency |
| `priceChangePercentage24hInCurrency` | [`PriceChangePercentage24hInCurrency \| undefined`](../../doc/models/price-change-percentage-24-h-in-currency.md) | Optional | coin 24hr price change in currency |
| `priceChangePercentage7dInCurrency` | [`PriceChangePercentage7dInCurrency \| undefined`](../../doc/models/price-change-percentage-7-d-in-currency.md) | Optional | coin 7d price change in currency |
| `priceChangePercentage14dInCurrency` | [`PriceChangePercentage14dInCurrency \| undefined`](../../doc/models/price-change-percentage-14-d-in-currency.md) | Optional | coin 14d price change in currency |
| `priceChangePercentage30dInCurrency` | [`PriceChangePercentage30dInCurrency \| undefined`](../../doc/models/price-change-percentage-30-d-in-currency.md) | Optional | coin 30d price change in currency |
| `priceChangePercentage60dInCurrency` | [`PriceChangePercentage60dInCurrency \| undefined`](../../doc/models/price-change-percentage-60-d-in-currency.md) | Optional | coin 60d price change in currency |
| `priceChangePercentage200dInCurrency` | [`PriceChangePercentage200dInCurrency \| undefined`](../../doc/models/price-change-percentage-200-d-in-currency.md) | Optional | coin 200d price change in currency |
| `priceChangePercentage1yInCurrency` | [`PriceChangePercentage1yInCurrency \| undefined`](../../doc/models/price-change-percentage-1-y-in-currency.md) | Optional | coin 1y price change in currency |
| `marketCapChange24hInCurrency` | [`MarketCapChange24hInCurrency \| undefined`](../../doc/models/market-cap-change-24-h-in-currency.md) | Optional | coin 24hr market cap change in currency |
| `marketCapChangePercentage24hInCurrency` | [`MarketCapChangePercentage24hInCurrency \| undefined`](../../doc/models/market-cap-change-percentage-24-h-in-currency.md) | Optional | coin 24hr market cap change in percentage |
| `totalSupply` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin total supply |
| `maxSupply` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin max supply |
| `circulatingSupply` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin circulating supply |
| `lastUpdated` | `string \| undefined` | Optional | coin market data last updated timestamp |

## Example (as JSON)

```json
{
  "current_price": {
    "btc": 92.38,
    "eur": 208.4,
    "usd": 66.46
  },
  "total_value_locked": 93.72,
  "mcap_to_tvl_ratio": 192.88,
  "fdv_to_tvl_ratio": 159.98,
  "roi": 214.72
}
```

