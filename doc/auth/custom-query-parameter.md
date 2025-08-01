
# Custom Query Parameter



Documentation for accessing and setting credentials for apiKeyQueryParam.

## Auth Credentials

| Name | Type | Description | Setter |
|  --- | --- | --- | --- |
| x_cg_demo_api_key | `string` | - | `xCgDemoApiKey` |



**Note:** Auth credentials can be set using `apiKeyQueryParamCredentials` object in the client.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```ts
import { Client } from 'apimatic-coin-gecko-api';

const client = new Client({
  apiKeyQueryParamCredentials: {
    'x_cg_demo_api_key': 'x_cg_demo_api_key'
  },
});
```


