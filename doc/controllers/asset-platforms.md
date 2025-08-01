# Asset Platforms

```ts
const assetPlatformsController = new AssetPlatformsController(client);
```

## Class Name

`AssetPlatformsController`

## Methods

* [Asset-Platforms-List](../../doc/controllers/asset-platforms.md#asset-platforms-list)
* [Token-Lists](../../doc/controllers/asset-platforms.md#token-lists)


# Asset-Platforms-List

This endpoint allows you to **query all the asset platforms on CoinGecko**

```ts
async assetPlatformsList(
  filter?: FilterEnum,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AssetPlatform[]>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `filter` | [`FilterEnum \| undefined`](../../doc/models/filter-enum.md) | Query, Optional | apply relevant filters to results |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AssetPlatform[]`](../../doc/models/asset-platform.md).

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await assetPlatformsController.assetPlatformsList();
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
    "id": "polygon-pos",
    "chain_identifier": 137,
    "name": "Polygon POS",
    "shortname": "MATIC",
    "native_coin_id": "matic-network",
    "image": {
      "thumb": "https://coin-images.coingecko.com/asset_platforms/images/15/thumb/polygon_pos.png?1706606645",
      "small": "https://coin-images.coingecko.com/asset_platforms/images/15/small/polygon_pos.png?1706606645",
      "large": "https://coin-images.coingecko.com/asset_platforms/images/15/large/polygon_pos.png?1706606645"
    }
  }
]
```


# Token-Lists

This endpoint allows you to **get full list of tokens of a blockchain network (asset platform) that is supported by [Ethereum token list standard](https://tokenlists.org/)**

```ts
async tokenLists(
  assetPlatformId: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TokenLists>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `assetPlatformId` | `string` | Template, Required | asset platform ID <br> *refers to [`/asset_platforms`](/reference/asset-platforms-list) |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TokenLists`](../../doc/models/token-lists.md).

## Example Usage

```ts
const assetPlatformId = 'ethereum';

try {
  const { result, ...httpResponse } = await assetPlatformsController.tokenLists(assetPlatformId);
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

