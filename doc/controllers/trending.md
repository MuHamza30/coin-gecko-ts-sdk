# Trending

```ts
const trendingController = new TrendingController(client);
```

## Class Name

`TrendingController`


# Trending-Search

This endpoint allows you **query trending search coins, NFTs and categories on CoinGecko in the last 24 hours**

```ts
async trendingSearch(
  requestOptions?: RequestOptions
): Promise<ApiResponse<TrendingSearch>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TrendingSearch`](../../doc/models/trending-search.md).

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await trendingController.trendingSearch();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

