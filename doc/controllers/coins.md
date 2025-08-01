# Coins

```ts
const coinsController = new CoinsController(client);
```

## Class Name

`CoinsController`

## Methods

* [Coins-List](../../doc/controllers/coins.md#coins-list)
* [Coins-Markets](../../doc/controllers/coins.md#coins-markets)
* [Coins-Id](../../doc/controllers/coins.md#coins-id)
* [Coins-Id-Tickers](../../doc/controllers/coins.md#coins-id-tickers)
* [Coins-Id-History](../../doc/controllers/coins.md#coins-id-history)
* [Coins-Id-Market-Chart](../../doc/controllers/coins.md#coins-id-market-chart)
* [Coins-Id-Market-Chart-Range](../../doc/controllers/coins.md#coins-id-market-chart-range)
* [Coins-Id-Ohlc](../../doc/controllers/coins.md#coins-id-ohlc)


# Coins-List

This endpoint allows you to **query all the supported coins on CoinGecko with coins ID, name and symbol**

```ts
async coinsList(
  includePlatform?: boolean,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CoinsList[]>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `includePlatform` | `boolean \| undefined` | Query, Optional | include platform and token's contract addresses, default: false |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CoinsList[]`](../../doc/models/coins-list.md).

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await coinsController.coinsList();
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
[
  {
    "id": "0chain",
    "symbol": "zcn",
    "name": "Zus",
    "platforms": {
      "ethereum": "0xb9ef770b6a5e12e45983c5d80545258aa38f3b78",
      "polygon-pos": "0x8bb30e0e67b11b978a5040144c410e1ccddcba30"
    }
  },
  {
    "id": "01coin",
    "symbol": "zoc",
    "name": "01coin",
    "platforms": {}
  }
]
```


# Coins-Markets

This endpoint allows you to **query all the supported coins with price, market cap, volume and market related data**

```ts
async coinsMarkets(
  vsCurrency: string,
  ids?: string,
  names?: string,
  symbols?: string,
  includeTokens?: IncludeTokensEnum,
  category?: string,
  order?: OrderEnum,
  perPage?: number,
  page?: number,
  sparkline?: boolean,
  priceChangePercentage?: string,
  locale?: LocaleEnum,
  precision?: PrecisionEnum,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CoinsMarkets>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vsCurrency` | `string` | Query, Required | target currency of coins and market data <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `ids` | `string \| undefined` | Query, Optional | coins' IDs, comma-separated if querying more than 1 coin. <br> *refers to [`/coins/list`](/reference/coins-list). |
| `names` | `string \| undefined` | Query, Optional | coins' names, comma-separated if querying more than 1 coin. |
| `symbols` | `string \| undefined` | Query, Optional | coins' symbols, comma-separated if querying more than 1 coin. |
| `includeTokens` | [`IncludeTokensEnum \| undefined`](../../doc/models/include-tokens-enum.md) | Query, Optional | for `symbols` lookups, specify `all` to include all matching tokens <br> Default `top` returns top-ranked tokens (by market cap or volume) |
| `category` | `string \| undefined` | Query, Optional | filter based on coins' category <br> *refers to [`/coins/categories/list`](/reference/coins-categories-list). |
| `order` | [`OrderEnum \| undefined`](../../doc/models/order-enum.md) | Query, Optional | sort result by field, default: market_cap_desc |
| `perPage` | `number \| undefined` | Query, Optional | total results per page, default: 100 <br> Valid values: 1...250 |
| `page` | `number \| undefined` | Query, Optional | page through results, default: 1 |
| `sparkline` | `boolean \| undefined` | Query, Optional | include sparkline 7 days data, default: false |
| `priceChangePercentage` | `string \| undefined` | Query, Optional | include price change percentage timeframe, comma-separated if query more than 1 price change percentage timeframe <br> Valid values: 1h, 24h, 7d, 14d, 30d, 200d, 1y |
| `locale` | [`LocaleEnum \| undefined`](../../doc/models/locale-enum.md) | Query, Optional | language background, default: en |
| `precision` | [`PrecisionEnum \| undefined`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CoinsMarkets`](../../doc/models/coins-markets.md).

## Example Usage

```ts
const vsCurrency = 'usd';

const ids = 'bitcoin';

const names = 'Bitcoin';

const symbols = 'btc';

const category = 'layer-1';

const priceChangePercentage = '1h';

try {
  const { result, ...httpResponse } = await coinsController.coinsMarkets(
    vsCurrency,
    ids,
    names,
    symbols,
    undefined,
    category,
    undefined,
    undefined,
    undefined,
    undefined,
    priceChangePercentage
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


# Coins-Id

This endpoint allows you to **query all the metadata (image, websites, socials, description, contract address, etc.) and market data (price, ATH, exchange tickers, etc.) of a coin from the CoinGecko coin page based on a particular coin ID**

```ts
async coinsId(
  id: string,
  localization?: boolean,
  tickers?: boolean,
  marketData?: boolean,
  communityData?: boolean,
  developerData?: boolean,
  sparkline?: boolean,
  dexPairFormat?: DexPairFormatEnum,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CoinsDataBase>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | coin ID <br> *refers to [`/coins/list`](/reference/coins-list). |
| `localization` | `boolean \| undefined` | Query, Optional | include all the localized languages in the response, default: true |
| `tickers` | `boolean \| undefined` | Query, Optional | include tickers data, default: true |
| `marketData` | `boolean \| undefined` | Query, Optional | include market data, default: true |
| `communityData` | `boolean \| undefined` | Query, Optional | include community data, default: true |
| `developerData` | `boolean \| undefined` | Query, Optional | include developer data, default: true |
| `sparkline` | `boolean \| undefined` | Query, Optional | include sparkline 7 days data, default: false |
| `dexPairFormat` | [`DexPairFormatEnum \| undefined`](../../doc/models/dex-pair-format-enum.md) | Query, Optional | set to `symbol` to display DEX pair base and target as symbols, default: `contract_address` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CoinsDataBase`](../../doc/models/coins-data-base.md).

## Example Usage

```ts
const id = 'bitcoin';

try {
  const { result, ...httpResponse } = await coinsController.coinsId(id);
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Coins-Id-Tickers

This endpoint allows you to **query the coin tickers on both centralized exchange (CEX) and decentralized exchange (DEX) based on a particular coin ID**

```ts
async coinsIdTickers(
  id: string,
  exchangeIds?: string,
  includeExchangeLogo?: boolean,
  page?: number,
  order?: Order1Enum,
  depth?: boolean,
  dexPairFormat?: DexPairFormatEnum,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CoinsTickers>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | coin ID <br> *refers to [`/coins/list`](/reference/coins-list). |
| `exchangeIds` | `string \| undefined` | Query, Optional | exchange ID <br> *refers to [`/exchanges/list`](/reference/exchanges-list). |
| `includeExchangeLogo` | `boolean \| undefined` | Query, Optional | include exchange logo, default: false |
| `page` | `number \| undefined` | Query, Optional | page through results |
| `order` | [`Order1Enum \| undefined`](../../doc/models/order-1-enum.md) | Query, Optional | use this to sort the order of responses, default: trust_score_desc |
| `depth` | `boolean \| undefined` | Query, Optional | include 2% orderbook depth, ie. `cost_to_move_up_usd` and `cost_to_move_down_usd` <br> Default: false |
| `dexPairFormat` | [`DexPairFormatEnum \| undefined`](../../doc/models/dex-pair-format-enum.md) | Query, Optional | set to `symbol` to display DEX pair base and target as symbols, default: `contract_address` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CoinsTickers`](../../doc/models/coins-tickers.md).

## Example Usage

```ts
const id = 'bitcoin';

const exchangeIds = 'binance';

try {
  const { result, ...httpResponse } = await coinsController.coinsIdTickers(
    id,
    exchangeIds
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


# Coins-Id-History

This endpoint allows you to **query the historical data (price, market cap, 24hrs volume, ...) at a given date for a coin based on a particular coin ID**

```ts
async coinsIdHistory(
  id: string,
  date: string,
  localization?: boolean,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CoinsHistoricalData>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | coin ID <br> *refers to [`/coins/list`](/reference/coins-list). |
| `date` | `string` | Query, Required | the date of data snapshot <br> Format: `dd-mm-yyyy` |
| `localization` | `boolean \| undefined` | Query, Optional | include all the localized languages in response, default: true |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CoinsHistoricalData`](../../doc/models/coins-historical-data.md).

## Example Usage

```ts
const id = 'bitcoin';

const date = '30-12-2023';

try {
  const { result, ...httpResponse } = await coinsController.coinsIdHistory(
    id,
    date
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


# Coins-Id-Market-Chart

This endpoint allows you to **get the historical chart data of a coin including time in UNIX, price, market cap and 24hr volume based on particular coin ID**

```ts
async coinsIdMarketChart(
  id: string,
  vsCurrency: string,
  days: string,
  interval?: IntervalEnum,
  precision?: PrecisionEnum,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CoinsMarketChart>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | coin ID <br> *refers to [`/coins/list`](/reference/coins-list). |
| `vsCurrency` | `string` | Query, Required | target currency of market data <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `days` | `string` | Query, Required | data up to number of days ago <br> You may use any integer for number of days |
| `interval` | [`IntervalEnum \| undefined`](../../doc/models/interval-enum.md) | Query, Optional | data interval, leave empty for auto granularity Possible value: daily |
| `precision` | [`PrecisionEnum \| undefined`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CoinsMarketChart`](../../doc/models/coins-market-chart.md).

## Example Usage

```ts
const id = 'bitcoin';

const vsCurrency = 'usd';

const days = '1';

try {
  const { result, ...httpResponse } = await coinsController.coinsIdMarketChart(
    id,
    vsCurrency,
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


# Coins-Id-Market-Chart-Range

This endpoint allows you to **get the historical chart data of a coin within certain time range in UNIX along with price, market cap and 24hr volume based on particular coin ID**

```ts
async coinsIdMarketChartRange(
  id: string,
  vsCurrency: string,
  from: number,
  to: number,
  precision?: PrecisionEnum,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CoinsMarketChartRange>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | coin ID <br> *refers to [`/coins/list`](/reference/coins-list). |
| `vsCurrency` | `string` | Query, Required | target currency of market data <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `from` | `number` | Query, Required | starting date in UNIX timestamp |
| `to` | `number` | Query, Required | ending date in UNIX timestamp |
| `precision` | [`PrecisionEnum \| undefined`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CoinsMarketChartRange`](../../doc/models/coins-market-chart-range.md).

## Example Usage

```ts
const id = 'bitcoin';

const vsCurrency = 'usd';

const from = 1711929600;

const to = 1712275200;

try {
  const { result, ...httpResponse } = await coinsController.coinsIdMarketChartRange(
    id,
    vsCurrency,
    from,
    to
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


# Coins-Id-Ohlc

This endpoint allows you to **get the OHLC chart (Open, High, Low, Close) of a coin based on particular coin ID**

```ts
async coinsIdOhlc(
  id: string,
  vsCurrency: string,
  days: DaysEnum,
  precision?: PrecisionEnum,
  requestOptions?: RequestOptions
): Promise<ApiResponse<number[]>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | coin ID <br> *refers to [`/coins/list`](/reference/coins-list). |
| `vsCurrency` | `string` | Query, Required | target currency of price data <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `days` | [`DaysEnum`](../../doc/models/days-enum.md) | Query, Required | data up to number of days ago |
| `precision` | [`PrecisionEnum \| undefined`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type `number[]`.

## Example Usage

```ts
const id = 'bitcoin';

const vsCurrency = 'usd';

const days = DaysEnum.Enum1;

try {
  const { result, ...httpResponse } = await coinsController.coinsIdOhlc(
    id,
    vsCurrency,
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
    1709395200000,
    61942,
    62211,
    61721,
    61845
  ],
  [
    1709409600000,
    61828,
    62139,
    61726,
    62139
  ],
  [
    1709424000000,
    62171,
    62210,
    61821,
    62068
  ]
]
```

