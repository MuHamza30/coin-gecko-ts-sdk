
# Token Lists

## Structure

`TokenLists`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string \| undefined` | Optional | - |
| `logoURI` | `string \| undefined` | Optional | - |
| `keywords` | `string[] \| undefined` | Optional | - |
| `timestamp` | `string \| undefined` | Optional | - |
| `tokens` | [`Token[] \| undefined`](../../doc/models/token.md) | Optional | - |

## Example (as JSON)

```json
{
  "name": "CoinGecko",
  "logoURI": "https://static.coingecko.com/s/thumbnail-007177f3eca19695592f0b8b0eabbdae282b54154e1be912285c9034ea6cbaf2.png",
  "keywords": [
    "defi"
  ],
  "timestamp": "2024-04-08T14:02:47.028+00:00",
  "tokens": [
    {
      "chainId": 1.0,
      "address": "0xd2877702675e6ceb975b4a1dff9fb7baf4c91ea9",
      "name": "Wrapped Terra Classic",
      "symbol": "LUNC",
      "decimals": 18.0,
      "logoURI": "https://assets.coingecko.com/coins/images/13628/thumb/wluna.png?1696513376"
    },
    {
      "chainId": 1.0,
      "address": "0x5bb29c33c4a3c29f56f8aca40b4db91d8a5fe2c5",
      "name": "One Share",
      "symbol": "ONS",
      "decimals": 18.0,
      "logoURI": "https://assets.coingecko.com/coins/images/13531/thumb/bss.a1671c75.png?1696513292"
    }
  ]
}
```

