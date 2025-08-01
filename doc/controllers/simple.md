# Simple

```ts
const simpleController = new SimpleController(client);
```

## Class Name

`SimpleController`

## Methods

* [Simple-Price](../../doc/controllers/simple.md#simple-price)
* [Simple-Token-Price](../../doc/controllers/simple.md#simple-token-price)
* [Simple-Supported-Currencies](../../doc/controllers/simple.md#simple-supported-currencies)


# Simple-Price

This endpoint allows you to **query the prices of one or more coins by using their unique Coin API IDs**

```ts
async simplePrice(
  vsCurrencies: string,
  ids?: string,
  names?: string,
  symbols?: string,
  includeTokens?: IncludeTokensEnum,
  includeMarketCap?: boolean,
  include24hrVol?: boolean,
  include24hrChange?: boolean,
  includeLastUpdatedAt?: boolean,
  precision?: PrecisionEnum,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SimplePrice>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vsCurrencies` | `string` | Query, Required | target currency of coins, comma-separated if querying more than 1 currency. <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `ids` | `string \| undefined` | Query, Optional | coins' IDs, comma-separated if querying more than 1 coin. <br> *refers to [`/coins/list`](/reference/coins-list). |
| `names` | `string \| undefined` | Query, Optional | coins' names, comma-separated if querying more than 1 coin. |
| `symbols` | `string \| undefined` | Query, Optional | coins' symbols, comma-separated if querying more than 1 coin. |
| `includeTokens` | [`IncludeTokensEnum \| undefined`](../../doc/models/include-tokens-enum.md) | Query, Optional | for `symbols` lookups, specify `all` to include all matching tokens <br> Default `top` returns top-ranked tokens (by market cap or volume) |
| `includeMarketCap` | `boolean \| undefined` | Query, Optional | include market capitalization, default: false |
| `include24hrVol` | `boolean \| undefined` | Query, Optional | include 24hr volume, default: false |
| `include24hrChange` | `boolean \| undefined` | Query, Optional | include 24hr change, default: false |
| `includeLastUpdatedAt` | `boolean \| undefined` | Query, Optional | include last updated price time in UNIX, default: false |
| `precision` | [`PrecisionEnum \| undefined`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SimplePrice`](../../doc/models/simple-price.md).

## Example Usage

```ts
const vsCurrencies = 'usd';

const ids = 'bitcoin';

const names = 'Bitcoin';

const symbols = 'btc';

try {
  const { result, ...httpResponse } = await simpleController.simplePrice(
    vsCurrencies,
    ids,
    names,
    symbols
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


# Simple-Token-Price

This endpoint allows you to **query one or more token prices using their token contract addresses**

```ts
async simpleTokenPrice(
  id: string,
  contractAddresses: string,
  vsCurrencies: string,
  includeMarketCap?: boolean,
  include24hrVol?: boolean,
  include24hrChange?: boolean,
  includeLastUpdatedAt?: boolean,
  precision?: PrecisionEnum,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SimpleTokenPrice>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | asset platform's ID <br> *refers to [`/asset_platforms`](/reference/asset-platforms-list). |
| `contractAddresses` | `string` | Query, Required | the contract address of a token |
| `vsCurrencies` | `string` | Query, Required | target currency of coins, comma-separated if querying more than 1 currency. <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `includeMarketCap` | `boolean \| undefined` | Query, Optional | include market capitalization, default: false |
| `include24hrVol` | `boolean \| undefined` | Query, Optional | include 24hr volume, default: false |
| `include24hrChange` | `boolean \| undefined` | Query, Optional | include 24hr change <br> default: false |
| `includeLastUpdatedAt` | `boolean \| undefined` | Query, Optional | include last updated price time in UNIX , default: false |
| `precision` | [`PrecisionEnum \| undefined`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SimpleTokenPrice`](../../doc/models/simple-token-price.md).

## Example Usage

```ts
const id = 'ethereum';

const contractAddresses = '0x2260fac5e5542a773aa44fbcfedf7c193bc2c599';

const vsCurrencies = 'usd';

try {
  const { result, ...httpResponse } = await simpleController.simpleTokenPrice(
    id,
    contractAddresses,
    vsCurrencies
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


# Simple-Supported-Currencies

This endpoint allows you to **query all the supported currencies on CoinGecko**

```ts
async simpleSupportedCurrencies(
  requestOptions?: RequestOptions
): Promise<ApiResponse<string[]>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type `string[]`.

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await simpleController.simpleSupportedCurrencies();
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
  "btc",
  "eth",
  "ltc",
  "bch",
  "bnb",
  "eos",
  "xrp",
  "xlm",
  "link",
  "dot",
  "yfi",
  "usd",
  "aed",
  "ars",
  "aud",
  "bdt",
  "bhd",
  "bmd",
  "brl",
  "cad",
  "chf",
  "clp",
  "cny",
  "czk",
  "dkk",
  "eur",
  "gbp",
  "gel",
  "hkd",
  "huf",
  "idr",
  "ils",
  "inr",
  "jpy",
  "krw",
  "kwd",
  "lkr",
  "mmk",
  "mxn",
  "myr",
  "ngn",
  "nok",
  "nzd",
  "php",
  "pkr",
  "pln",
  "rub",
  "sar",
  "sek",
  "sgd",
  "thb",
  "try",
  "twd",
  "uah",
  "vef",
  "vnd",
  "zar",
  "xdr",
  "xag",
  "xau",
  "bits",
  "sats"
]
```

