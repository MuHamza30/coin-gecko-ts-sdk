# Derivatives

```ts
const derivativesController = new DerivativesController(client);
```

## Class Name

`DerivativesController`

## Methods

* [Derivatives-Tickers](../../doc/controllers/derivatives.md#derivatives-tickers)
* [Derivatives-Exchanges](../../doc/controllers/derivatives.md#derivatives-exchanges)
* [Derivatives-Exchanges-Id](../../doc/controllers/derivatives.md#derivatives-exchanges-id)
* [Derivatives-Exchanges-List](../../doc/controllers/derivatives.md#derivatives-exchanges-list)


# Derivatives-Tickers

This endpoint allows you to **query all the tickers from derivatives exchanges on CoinGecko**

```ts
async derivativesTickers(
  requestOptions?: RequestOptions
): Promise<ApiResponse<DerivativesTickersList>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`DerivativesTickersList`](../../doc/models/derivatives-tickers-list.md).

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await derivativesController.derivativesTickers();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Derivatives-Exchanges

This endpoint allows you to **query all the derivatives exchanges with related data (ID, name, open interest, ...) on CoinGecko**

```ts
async derivativesExchanges(
  order?: Order4Enum,
  perPage?: number,
  page?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<DerivativesExchanges>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order` | [`Order4Enum \| undefined`](../../doc/models/order-4-enum.md) | Query, Optional | use this to sort the order of responses, default: open_interest_btc_desc |
| `perPage` | `number \| undefined` | Query, Optional | total results per page |
| `page` | `number \| undefined` | Query, Optional | page through results, default: 1 |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`DerivativesExchanges`](../../doc/models/derivatives-exchanges.md).

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await derivativesController.derivativesExchanges();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Derivatives-Exchanges-Id

This endpoint allows you to **query the derivatives exchange’s related data (ID, name, open interest, ...) based on the exchanges’ ID**

```ts
async derivativesExchangesId(
  id: string,
  includeTickers?: IncludeTickersEnum,
  requestOptions?: RequestOptions
): Promise<ApiResponse<DerivativesExchangesID>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | derivative exchange ID <br> *refers to [`/derivatives/exchanges/list`](/reference/derivatives-exchanges-list). |
| `includeTickers` | [`IncludeTickersEnum \| undefined`](../../doc/models/include-tickers-enum.md) | Query, Optional | include tickers data |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`DerivativesExchangesID`](../../doc/models/derivatives-exchanges-id.md).

## Example Usage

```ts
const id = 'binance_futures';

try {
  const { result, ...httpResponse } = await derivativesController.derivativesExchangesId(id);
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Derivatives-Exchanges-List

This endpoint allows you to **query all the derivatives exchanges with ID and name on CoinGecko**

```ts
async derivativesExchangesList(
  requestOptions?: RequestOptions
): Promise<ApiResponse<DerivativesExchangesList>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`DerivativesExchangesList`](../../doc/models/derivatives-exchanges-list.md).

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await derivativesController.derivativesExchangesList();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

