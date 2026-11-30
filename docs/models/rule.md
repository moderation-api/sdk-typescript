# Rule

## Example Usage

```typescript
import { Rule } from "@moderation-api/sdk/models";

let value: Rule = {
  id: "<id>",
  channelId: "<id>",
  key: "<key>",
  name: "<value>",
  description: "because as ah furthermore monstrous",
  priority: 771226,
  enabled: true,
  conditions: [
    [
      {
        field: "<value>",
        operator: "lte",
        value: false,
      },
    ],
    [
      {
        field: "<value>",
        operator: "lte",
        value: false,
      },
    ],
    [
      {
        field: "<value>",
        operator: "lte",
        value: false,
      },
    ],
  ],
  action: "reject",
  warning: "<value>",
  createdAt: "1729373979621",
  updatedAt: "1735629877316",
};
```

## Fields

| Field                                                                                                                           | Type                                                                                                                            | Required                                                                                                                        | Description                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                                            | *string*                                                                                                                        | :heavy_check_mark:                                                                                                              | The ID of the rule.                                                                                                             |
| `channelId`                                                                                                                     | *string*                                                                                                                        | :heavy_check_mark:                                                                                                              | The ID of the channel the rule is on.                                                                                           |
| `key`                                                                                                                           | *string*                                                                                                                        | :heavy_check_mark:                                                                                                              | Names the rule. Unique in the channel. When the rule decides, results show `rule:<key>` in `recommendation.reason_codes`.       |
| `name`                                                                                                                          | *string*                                                                                                                        | :heavy_check_mark:                                                                                                              | N/A                                                                                                                             |
| `description`                                                                                                                   | *string*                                                                                                                        | :heavy_check_mark:                                                                                                              | N/A                                                                                                                             |
| `priority`                                                                                                                      | *number*                                                                                                                        | :heavy_check_mark:                                                                                                              | The order rules run in: lower runs first.                                                                                       |
| `enabled`                                                                                                                       | *boolean*                                                                                                                       | :heavy_check_mark:                                                                                                              | Whether the rule runs. A rule that is off is kept.                                                                              |
| `conditions`                                                                                                                    | [models.Condition](../models/condition.md)[][]                                                                                  | :heavy_check_mark:                                                                                                              | The conditions, as a list of groups. Every condition in a group must match (AND); the rule matches when any group matches (OR). |
| `action`                                                                                                                        | [models.RuleAction](../models/rule-action.md)                                                                                   | :heavy_check_mark:                                                                                                              | What content gets when the rule matches: `allow`, `review` or `reject`.                                                         |
| `warning`                                                                                                                       | *string*                                                                                                                        | :heavy_check_mark:                                                                                                              | Set when the rule reads fields the channel does not have, for example a policy that is off. Those conditions never match.       |
| `createdAt`                                                                                                                     | *string*                                                                                                                        | :heavy_check_mark:                                                                                                              | N/A                                                                                                                             |
| `updatedAt`                                                                                                                     | *string*                                                                                                                        | :heavy_check_mark:                                                                                                              | N/A                                                                                                                             |