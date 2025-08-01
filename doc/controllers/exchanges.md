# Exchanges

```ts
const exchangesController = new ExchangesController(client);
```

## Class Name

`ExchangesController`

## Methods

* [Exchanges](../../doc/controllers/exchanges.md#exchanges)
* [Exchanges-List](../../doc/controllers/exchanges.md#exchanges-list)
* [Exchanges-Id](../../doc/controllers/exchanges.md#exchanges-id)
* [Exchanges-Id-Tickers](../../doc/controllers/exchanges.md#exchanges-id-tickers)
* [Exchanges-Id-Volume-Chart](../../doc/controllers/exchanges.md#exchanges-id-volume-chart)


# Exchanges

This endpoint allows you to **query all the supported exchanges with exchanges’ data (ID, name, country, ...) that have active trading volumes on CoinGecko**

```ts
async exchanges(
  perPage?: number,
  page?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<Exchanges>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `perPage` | `number \| undefined` | Query, Optional | total results per page, default: 100 <br> Valid values: 1...250 |
| `page` | `number \| undefined` | Query, Optional | page through results, default: 1 |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`Exchanges`](../../doc/models/exchanges.md).

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await exchangesController.exchanges();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Exchanges-List

This endpoint allows you to **query all the exchanges with ID and name**

```ts
async exchangesList(
  status?: StatusEnum,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ExchangesList>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status` | [`StatusEnum \| undefined`](../../doc/models/status-enum.md) | Query, Optional | filter by status of exchanges, default: active |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ExchangesList`](../../doc/models/exchanges-list.md).

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await exchangesController.exchangesList();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Exchanges-Id

This endpoint allows you to **query exchange’s data (name, year established, country, ...), exchange volume in BTC and top 100 tickers based on exchange’s ID**

```ts
async exchangesId(
  id: string,
  dexPairFormat?: DexPairFormatEnum,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ExchangeData>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | exchange ID <br> *refers to [`/exchanges/list`](/reference/exchanges-list). |
| `dexPairFormat` | [`DexPairFormatEnum \| undefined`](../../doc/models/dex-pair-format-enum.md) | Query, Optional | set to `symbol` to display DEX pair base and target as symbols, default: `contract_address` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ExchangeData`](../../doc/models/exchange-data.md).

## Example Usage

```ts
const id = 'binance';

try {
  const { result, ...httpResponse } = await exchangesController.exchangesId(id);
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Exchanges-Id-Tickers

This endpoint allows you to **query exchange's tickers based on exchange’s ID**

```ts
async exchangesIdTickers(
  id: string,
  coinIds?: string,
  includeExchangeLogo?: boolean,
  page?: number,
  depth?: boolean,
  order?: Order3Enum,
  dexPairFormat?: DexPairFormatEnum,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CoinsTickers>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | exchange ID <br> *refers to [`/exchanges/list`](/reference/exchanges-list). |
| `coinIds` | `string \| undefined` | Query, Optional | filter tickers by coin IDs, comma-separated if querying more than 1 coin <br> *refers to [`/coins/list`](/reference/coins-list). |
| `includeExchangeLogo` | `boolean \| undefined` | Query, Optional | include exchange logo, default: false |
| `page` | `number \| undefined` | Query, Optional | page through results |
| `depth` | `boolean \| undefined` | Query, Optional | include 2% orderbook depth (Example: cost_to_move_up_usd & cost_to_move_down_usd),default: false |
| `order` | [`Order3Enum \| undefined`](../../doc/models/order-3-enum.md) | Query, Optional | use this to sort the order of responses, default: trust_score_desc |
| `dexPairFormat` | [`DexPairFormatEnum \| undefined`](../../doc/models/dex-pair-format-enum.md) | Query, Optional | set to `symbol` to display DEX pair base and target as symbols, default: `contract_address` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CoinsTickers`](../../doc/models/coins-tickers.md).

## Example Usage

```ts
const id = 'binance';

const coinIds = 'bitcoin';

try {
  const { result, ...httpResponse } = await exchangesController.exchangesIdTickers(
    id,
    coinIds
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Example Response *(as JSON)*

```json
{
  "name": "Binance",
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


# Exchanges-Id-Volume-Chart

This endpoint allows you to **query the historical volume chart data with time in UNIX and trading volume data in BTC based on exchange’s ID**

```ts
async exchangesIdVolumeChart(
  id: string,
  days: DaysEnum,
  requestOptions?: RequestOptions
): Promise<ApiResponse<number[]>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | exchange ID or derivatives exchange ID <br> *refers to [`/exchanges/list`](/reference/exchanges-list) or [`/derivatives/exchanges/list`](/reference/derivatives-exchanges-list). |
| `days` | [`DaysEnum`](../../doc/models/days-enum.md) | Query, Required | data up to number of days ago |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type `number[]`.

## Example Usage

```ts
const id = 'binance';

const days = DaysEnum.Enum1;

try {
  const { result, ...httpResponse } = await exchangesController.exchangesIdVolumeChart(
    id,
    days
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Example Response

```
[
  [
    1711792200000,
    "306800.0517941023777005"
  ],
  [
    1711795800000,
    "302561.8185582217570913"
  ],
  [
    1711799400000,
    "298240.5127048246776691"
  ]
]
```

