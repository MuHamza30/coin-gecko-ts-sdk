# Contract

```ts
const contractController = new ContractController(client);
```

## Class Name

`ContractController`

## Methods

* [Coins-Contract-Address](../../doc/controllers/contract.md#coins-contract-address)
* [Contract-Address-Market-Chart](../../doc/controllers/contract.md#contract-address-market-chart)
* [Contract-Address-Market-Chart-Range](../../doc/controllers/contract.md#contract-address-market-chart-range)


# Coins-Contract-Address

This endpoint allows you to **query all the metadata (image, websites, socials, description, contract address, etc.) and market data (price, ATH, exchange tickers, etc.) of a coin from the CoinGecko coin page based on an asset platform and a particular token contract address**

```ts
async coinsContractAddress(
  id: string,
  contractAddress: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CoinsDataBase>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | asset platform ID <br> *refers to [`/asset_platforms`](/reference/asset-platforms-list). |
| `contractAddress` | `string` | Template, Required | the contract address of token |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CoinsDataBase`](../../doc/models/coins-data-base.md).

## Example Usage

```ts
const id = 'ethereum';

const contractAddress = '0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48';

try {
  const { result, ...httpResponse } = await contractController.coinsContractAddress(
    id,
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


# Contract-Address-Market-Chart

This endpoint allows you to **get the historical chart data including time in UNIX, price, market cap and 24hr volume based on asset platform and particular token contract address**

```ts
async contractAddressMarketChart(
  id: string,
  contractAddress: string,
  vsCurrency: string,
  days: string,
  interval?: IntervalEnum,
  precision?: PrecisionEnum,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CoinsMarketChart>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | asset platform ID <br> *refers to [`/asset_platforms`](/reference/asset-platforms-list). |
| `contractAddress` | `string` | Template, Required | the contract address of token |
| `vsCurrency` | `string` | Query, Required | target currency of market data <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `days` | `string` | Query, Required | data up to number of days ago <br> You may use any integer for number of days |
| `interval` | [`IntervalEnum \| undefined`](../../doc/models/interval-enum.md) | Query, Optional | data interval, leave empty for auto granularity Possible value: daily |
| `precision` | [`PrecisionEnum \| undefined`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CoinsMarketChart`](../../doc/models/coins-market-chart.md).

## Example Usage

```ts
const id = 'ethereum';

const contractAddress = '0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48';

const vsCurrency = 'usd';

const days = '1';

try {
  const { result, ...httpResponse } = await contractController.contractAddressMarketChart(
    id,
    contractAddress,
    vsCurrency,
    days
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


# Contract-Address-Market-Chart-Range

This endpoint allows you to **get the historical chart data within certain time range in UNIX along with price, market cap and 24hr volume based on asset platform and particular token contract address**

```ts
async contractAddressMarketChartRange(
  id: string,
  contractAddress: string,
  vsCurrency: string,
  from: number,
  to: number,
  precision?: PrecisionEnum,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CoinsMarketChartRange>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | asset platform ID <br> *refers to [`/asset_platforms`](/reference/asset-platforms-list) |
| `contractAddress` | `string` | Template, Required | the contract address of token |
| `vsCurrency` | `string` | Query, Required | target currency of market data <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `from` | `number` | Query, Required | starting date in UNIX timestamp |
| `to` | `number` | Query, Required | ending date in UNIX timestamp |
| `precision` | [`PrecisionEnum \| undefined`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CoinsMarketChartRange`](../../doc/models/coins-market-chart-range.md).

## Example Usage

```ts
const id = 'ethereum';

const contractAddress = '0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48';

const vsCurrency = 'usd';

const from = 1711929600;

const to = 1712275200;

try {
  const { result, ...httpResponse } = await contractController.contractAddressMarketChartRange(
    id,
    contractAddress,
    vsCurrency,
    from,
    to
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

