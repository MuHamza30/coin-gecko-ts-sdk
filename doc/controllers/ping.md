# Ping

```ts
const pingController = new PingController(client);
```

## Class Name

`PingController`


# Ping-Server

This endpoint allows you to **check the API server status**

```ts
async pingServer(
  requestOptions?: RequestOptions
): Promise<ApiResponse<Ping>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`Ping`](../../doc/models/ping.md).

## Example Usage

```ts
try {
  const { result, ...httpResponse } = await pingController.pingServer();
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

