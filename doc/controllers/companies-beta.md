# Companies Beta

```ts
const companiesBetaController = new CompaniesBetaController(client);
```

## Class Name

`CompaniesBetaController`


# Companies-Public-Treasury

This endpoint allows you **query public companies’ Bitcoin or Ethereum holdings**

```ts
async companiesPublicTreasury(
  coinId: CoinIdEnum,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CompaniesTreasury>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `coinId` | [`CoinIdEnum`](../../doc/models/coin-id-enum.md) | Template, Required | coin ID |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CompaniesTreasury`](../../doc/models/companies-treasury.md).

## Example Usage

```ts
const coinId = CoinIdEnum.Bitcoin;

try {
  const { result, ...httpResponse } = await companiesBetaController.companiesPublicTreasury(coinId);
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

