# Exchange Rates

```ts
const exchangeRatesController = new ExchangeRatesController(client);
```

## Class Name

`ExchangeRatesController`


# Exchange-Rates

This endpoint allows you to **query BTC exchange rates with other currencies**

```ts
async exchangeRates(
  requestOptions?: RequestOptions
): Promise<ApiResponse<ExchangeRates>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ExchangeRates`](../../doc/models/exchange-rates.md).

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await exchangeRatesController.exchangeRates();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

