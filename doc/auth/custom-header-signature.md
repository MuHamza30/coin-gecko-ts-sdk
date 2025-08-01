
# Custom Header Signature



Documentation for accessing and setting credentials for apiKeyAuth.

## Auth Credentials

| Name | Type | Description | Setter |
|  --- | --- | --- | --- |
| x-cg-demo-api-key | `string` | - | `xCgDemoApiKey` |



**Note:** Auth credentials can be set using `apiKeyAuthCredentials` object in the client.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```ts
import { Client } from 'apimatic-coin-gecko-api';

const client = new Client({
  apiKeyAuthCredentials: {
    'x-cg-demo-api-key': 'x-cg-demo-api-key'
  },
});
```


