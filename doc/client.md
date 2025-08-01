
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| timeout | `number` | Timeout for API calls.<br>*Default*: `0` |
| httpClientOptions | [`Partial<HttpClientOptions>`](../doc/http-client-options.md) | Stable configurable http client options. |
| unstableHttpClientOptions | `any` | Unstable configurable http client options. |
| apiKeyAuthCredentials | [`ApiKeyAuthCredentials`](auth/custom-header-signature.md) | The credential object for apiKeyAuth |
| apiKeyQueryParamCredentials | [`ApiKeyQueryParamCredentials`](auth/custom-query-parameter.md) | The credential object for apiKeyQueryParam |

The API client can be initialized as follows:

```ts
import { Client } from 'apimatic-coin-gecko-api';

const client = new Client({
  apiKeyAuthCredentials: {
    'x-cg-demo-api-key': 'x-cg-demo-api-key'
  },
  apiKeyQueryParamCredentials: {
    'x_cg_demo_api_key': 'x_cg_demo_api_key'
  },
  timeout: 0,
});
```

## CoinGecko Public API V3 Client

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

## Controllers

| Name | Description |
|  --- | --- |
| ping | Gets PingController |
| simple | Gets SimpleController |
| coins | Gets CoinsController |
| contract | Gets ContractController |
| assetPlatforms | Gets AssetPlatformsController |
| categories | Gets CategoriesController |
| exchanges | Gets ExchangesController |
| derivatives | Gets DerivativesController |
| nFTsBeta | Gets NFTsBetaController |
| exchangeRates | Gets ExchangeRatesController |
| search | Gets SearchController |
| trending | Gets TrendingController |
| global | Gets GlobalController |
| companiesBeta | Gets CompaniesBetaController |

