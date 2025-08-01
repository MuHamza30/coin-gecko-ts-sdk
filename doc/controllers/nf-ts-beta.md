# NF Ts Beta

```ts
const nFTsBetaController = new NFTsBetaController(client);
```

## Class Name

`NFTsBetaController`

## Methods

* [Nfts-List](../../doc/controllers/nf-ts-beta.md#nfts-list)
* [Nfts-Id](../../doc/controllers/nf-ts-beta.md#nfts-id)
* [Nfts-Contract-Address](../../doc/controllers/nf-ts-beta.md#nfts-contract-address)


# Nfts-List

This endpoint allows you to **query all supported NFTs with ID, contract address, name, asset platform ID and symbol on CoinGecko**

```ts
async nftsList(
  order?: Order5Enum,
  perPage?: number,
  page?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<NFTList>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order` | [`Order5Enum \| undefined`](../../doc/models/order-5-enum.md) | Query, Optional | use this to sort the order of responses |
| `perPage` | `number \| undefined` | Query, Optional | total results per page <br> Valid values: 1...250 |
| `page` | `number \| undefined` | Query, Optional | page through results |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`NFTList`](../../doc/models/nft-list.md).

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await nFTsBetaController.nftsList();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Nfts-Id

This endpoint allows you to **query all the NFT data (name, floor price, 24hr volume ...) based on the NFT collection ID**

```ts
async nftsId(
  id: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<NFTData>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | NFTs ID <br> *refers to [`/nfts/list`](/reference/nfts-list). |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`NFTData`](../../doc/models/nft-data.md).

## Example Usage

```ts
const id = 'pudgy-penguins';

try {
  const { result, ...httpResponse } = await nFTsBetaController.nftsId(id);
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```


# Nfts-Contract-Address

This endpoint allows you to **query all the NFT data (name, floor price, 24hr volume ...) based on the NFT collection contract address and respective asset platform**

```ts
async nftsContractAddress(
  assetPlatformId: string,
  contractAddress: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<NFTData>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `assetPlatformId` | `string` | Template, Required | asset platform ID <br> *refers to [`/asset_platforms`](/reference/asset-platforms-list) |
| `contractAddress` | `string` | Template, Required | the contract address of token |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`NFTData`](../../doc/models/nft-data.md).

## Example Usage

```ts
const assetPlatformId = 'ethereum';

const contractAddress = '0xBd3531dA5CF5857e7CfAA92426877b022e612cf8';

try {
  const { result, ...httpResponse } = await nFTsBetaController.nftsContractAddress(
    assetPlatformId,
    contractAddress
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

