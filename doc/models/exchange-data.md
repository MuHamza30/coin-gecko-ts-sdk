
# Exchange Data

## Structure

`ExchangeData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string \| undefined` | Optional | exchange name |
| `yearEstablished` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | exchange established year |
| `country` | `string \| undefined` | Optional | exchange incorporated country |
| `description` | `string \| undefined` | Optional | exchange description |
| `url` | `string \| undefined` | Optional | exchange website url |
| `image` | `string \| undefined` | Optional | exchange image url |
| `facebookUrl` | `string \| undefined` | Optional | exchange facebook url |
| `redditUrl` | `string \| undefined` | Optional | exchange reddit url |
| `telegramUrl` | `string \| undefined` | Optional | exchange telegram url |
| `slackUrl` | `string \| undefined` | Optional | exchange slack url |
| `otherUrl1` | `string \| undefined` | Optional | - |
| `otherUrl2` | `string \| undefined` | Optional | - |
| `twitterHandle` | `string \| undefined` | Optional | exchange twitter handle |
| `hasTradingIncentive` | `boolean \| undefined` | Optional | exchange trading incentive |
| `centralized` | `boolean \| undefined` | Optional | exchange type (true for centralized, false for decentralized) |
| `publicNotice` | `string \| undefined` | Optional | public notice for exchange |
| `alertNotice` | `string \| undefined` | Optional | alert notice for exchange |
| `trustScore` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | exchange trust score |
| `trustScoreRank` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | exchange trust score rank |
| `tradeVolume24hBtc` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | - |
| `coins` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | number of coins listed on the exchange |
| `pairs` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | number of trading pairs on the exchange |
| `tickers` | `unknown[] \| undefined` | Optional | - |

## Example (as JSON)

```json
{
  "name": "Binance",
  "year_established": 2017.0,
  "country": "Cayman Islands",
  "description": "",
  "url": "https://www.binance.com/",
  "image": "https://assets.coingecko.com/markets/images/52/small/binance.jpg?1706864274",
  "facebook_url": "https://www.facebook.com/binanceexchange",
  "reddit_url": "https://www.reddit.com/r/binance/",
  "telegram_url": "",
  "slack_url": "",
  "other_url_1": "https://medium.com/binanceexchange",
  "other_url_2": "https://steemit.com/@binanceexchange",
  "twitter_handle": "binance",
  "has_trading_incentive": false,
  "centralized": true,
  "public_notice": "",
  "alert_notice": "",
  "trust_score": 9,
  "trust_score_rank": 6,
  "trade_volume_24h_btc": 207319.133772613,
  "coins": 384,
  "pairs": 1281,
  "tickers": [
    {
      "base": "BTC",
      "target": "USDT",
      "market": {
        "name": "Binance",
        "identifier": "binance",
        "has_trading_incentive": false,
        "logo": "https://assets.coingecko.com/markets/images/52/small/binance.jpg?1706864274"
      },
      "last": 69476,
      "volume": 20242.03975,
      "cost_to_move_up_usd": 19320706.3958517,
      "cost_to_move_down_usd": 16360235.3694131,
      "converted_last": {
        "btc": 1.000205,
        "eth": 20.291404,
        "usd": 69498
      },
      "converted_volume": {
        "btc": 20249,
        "eth": 410802,
        "usd": 1406996874
      },
      "trust_score": "green",
      "bid_ask_spread_percentage": 0.010014,
      "timestamp": "2024-04-08T04:02:01+00:00",
      "last_traded_at": "2024-04-08T04:02:01+00:00",
      "last_fetch_at": "2024-04-08T04:03:00+00:00",
      "is_anomaly": false,
      "is_stale": false,
      "trade_url": "https://www.binance.com/en/trade/BTC_USDT?ref=37754157",
      "token_info_url": null,
      "coin_id": "bitcoin",
      "target_coin_id": "tether"
    }
  ]
}
```

