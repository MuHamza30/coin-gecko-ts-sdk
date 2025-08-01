# Categories

```ts
const categoriesController = new CategoriesController(client);
```

## Class Name

`CategoriesController`

## Methods

* [Coins-Categories-List](../../doc/controllers/categories.md#coins-categories-list)
* [Coins-Categories](../../doc/controllers/categories.md#coins-categories)


# Coins-Categories-List

This endpoint allows you to **query all the coins categories on CoinGecko**

```ts
async coinsCategoriesList(
  requestOptions?: RequestOptions
): Promise<ApiResponse<CategoriesList>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CategoriesList`](../../doc/models/categories-list.md).

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await categoriesController.coinsCategoriesList();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Coins-Categories

This endpoint allows you to **query all the coins categories with market data (market cap, volume, ...) on CoinGecko**

```ts
async coinsCategories(
  order?: Order2Enum,
  requestOptions?: RequestOptions
): Promise<ApiResponse<Categories>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order` | [`Order2Enum \| undefined`](../../doc/models/order-2-enum.md) | Query, Optional | sort results by field, default: market_cap_desc |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`Categories`](../../doc/models/categories.md).

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await categoriesController.coinsCategories();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

