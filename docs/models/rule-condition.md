# RuleCondition

## Example Usage

```typescript
import { RuleCondition } from "@moderation-api/sdk/models";

let value: RuleCondition = {
  field: "<value>",
  operator: "neq",
  value: "<value>",
};
```

## Fields

| Field                                                                                                                                             | Type                                                                                                                                              | Required                                                                                                                                          | Description                                                                                                                                       |
| ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `field`                                                                                                                                           | *string*                                                                                                                                          | :heavy_check_mark:                                                                                                                                | What the condition reads: a field from Get rule fields, for example `policy.toxicity.score` or `author.trust_level`.                              |
| `operator`                                                                                                                                        | [models.RuleConditionOperator](../models/rule-condition-operator.md)                                                                              | :heavy_check_mark:                                                                                                                                | How to compare. The field's `operators` in Get rule fields lists the ones it takes.                                                               |
| `value`                                                                                                                                           | *models.RuleConditionValue2*                                                                                                                      | :heavy_check_mark:                                                                                                                                | The value to compare with. Scores are 0 to 1, so 80% is `0.8`; fields with `format: integer` are plain counts. Use a list with `in` and `not_in`. |