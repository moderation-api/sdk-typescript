# Condition

## Example Usage

```typescript
import { Condition } from "@moderation-api/sdk/models";

let value: Condition = {
  field: "<value>",
  operator: "eq",
  value: 9912.23,
};
```

## Fields

| Field                                             | Type                                              | Required                                          | Description                                       |
| ------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------- |
| `field`                                           | *string*                                          | :heavy_check_mark:                                | N/A                                               |
| `operator`                                        | [models.RuleOperator](../models/rule-operator.md) | :heavy_check_mark:                                | N/A                                               |
| `value`                                           | *models.RuleValue2*                               | :heavy_check_mark:                                | N/A                                               |