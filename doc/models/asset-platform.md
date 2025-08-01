
# Asset Platform

## Structure

`AssetPlatform`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string \| undefined` | Optional | asset platform ID |
| `chainIdentifier` | [`number \| null \| undefined`](../../doc/models/precision-enum.md) | Optional | chainlist's chain ID |
| `name` | `string \| undefined` | Optional | chain name |
| `shortname` | `string \| undefined` | Optional | chain shortname |
| `nativeCoinId` | `string \| undefined` | Optional | chain native coin ID |
| `image` | [`Image2 \| undefined`](../../doc/models/image-2.md) | Optional | image of the asset platform |

## Example (as JSON)

```json
{
  "id": "id0",
  "chain_identifier": 99.22,
  "name": "name0",
  "shortname": "shortname6",
  "native_coin_id": "native_coin_id8"
}
```

