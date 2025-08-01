
# Developer Data

coin developer data

## Structure

`DeveloperData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `forks` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin repository forks |
| `stars` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin repository stars |
| `subscribers` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin repository subscribers |
| `totalIssues` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin repository total issues |
| `closedIssues` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin repository closed issues |
| `pullRequestsMerged` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin repository pull requests merged |
| `pullRequestContributors` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin repository pull request contributors |
| `codeAdditionsDeletions4Weeks` | [`CodeAdditionsDeletions4Weeks \| undefined`](../../doc/models/code-additions-deletions-4-weeks.md) | Optional | coin code additions and deletions in 4 weeks |
| `commitCount4Weeks` | [`number \| undefined`](../../doc/models/precision-enum.md) | Optional | coin repository commit count in 4 weeks |
| `last4WeeksCommitActivitySeries` | [`number[] \| undefined`](../../doc/models/precision-enum.md) | Optional | coin repository last 4 weeks commit activity series |

## Example (as JSON)

```json
{
  "forks": 255.02,
  "stars": 197.48,
  "subscribers": 238.54,
  "total_issues": 133.7,
  "closed_issues": 184.74
}
```

