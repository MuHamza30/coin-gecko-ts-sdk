# Global

```ts
const globalController = new GlobalController(client);
```

## Class Name

`GlobalController`

## Methods

* [Crypto-Global](../../doc/controllers/global.md#crypto-global)
* [Global-De Fi](../../doc/controllers/global.md#global-de-fi)


# Crypto-Global

This endpoint allows you **query cryptocurrency global data including active cryptocurrencies, markets, total crypto market cap and etc**

```ts
async cryptoGlobal(
  requestOptions?: RequestOptions
): Promise<ApiResponse<Global>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`Global`](../../doc/models/global.md).

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await globalController.cryptoGlobal();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Global-De Fi

This endpoint allows you **query top 100 cryptocurrency global decentralized finance (DeFi) data including DeFi market cap, trading volume**

```ts
async globalDeFi(
  requestOptions?: RequestOptions
): Promise<ApiResponse<GlobalDeFi>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`GlobalDeFi`](../../doc/models/global-de-fi.md).

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await globalController.globalDeFi();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

