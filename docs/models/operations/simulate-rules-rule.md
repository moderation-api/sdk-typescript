# SimulateRulesRule

## Example Usage

```typescript
import { SimulateRulesRule } from "@moderation-api/sdk/models/operations";

let value: SimulateRulesRule = {
  name: "<value>",
  conditions: [
    [
      {
        field: "<value>",
        operator: "eq",
        value: "<value>",
      },
    ],
    [
      {
        field: "<value>",
        operator: "eq",
        value: "<value>",
      },
    ],
  ],
  action: "allow",
};
```

## Fields

| Field                                                                                                                                                                                                                        | Type                                                                                                                                                                                                                         | Required                                                                                                                                                                                                                     | Description                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`                                                                                                                                                                                                                       | *string*                                                                                                                                                                                                                     | :heavy_check_mark:                                                                                                                                                                                                           | A short name, for example "Reject severe toxicity".                                                                                                                                                                          |
| `priority`                                                                                                                                                                                                                   | *number*                                                                                                                                                                                                                     | :heavy_minus_sign:                                                                                                                                                                                                           | The order rules run in: lower runs first.                                                                                                                                                                                    |
| `enabled`                                                                                                                                                                                                                    | *boolean*                                                                                                                                                                                                                    | :heavy_minus_sign:                                                                                                                                                                                                           | N/A                                                                                                                                                                                                                          |
| `conditions`                                                                                                                                                                                                                 | [models.RuleCondition](../../models/rule-condition.md)[][]                                                                                                                                                                   | :heavy_check_mark:                                                                                                                                                                                                           | The conditions, as one group: every condition in it must match (AND). Write it as a list in a list: `[[{ "field": "policy.toxicity.score", "operator": "gte", "value": 0.9 }]]`. For "this or that", make one rule for each. |
| `action`                                                                                                                                                                                                                     | [operations.SimulateRulesAction](../../models/operations/simulate-rules-action.md)                                                                                                                                           | :heavy_check_mark:                                                                                                                                                                                                           | What content gets when the rule matches: `allow`, `review` or `reject`.                                                                                                                                                      |