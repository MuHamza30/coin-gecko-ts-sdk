# Search

```ts
const searchController = new SearchController(client);
```

## Class Name

`SearchController`


# Search-Data

This endpoint allows you to **search for coins, categories and markets listed on CoinGecko**

```ts
async searchData(
  query: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<Search>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `query` | `string` | Query, Required | search query |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`Search`](../../doc/models/search.md).

## Example Usage

```ts
const query = 'query0';

try {
  const { result, ...httpResponse } = await searchController.searchData(query);
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

