# GetRuleFieldsResponse

Rule fields retrieved successfully

## Example Usage

```typescript
import { GetRuleFieldsResponse } from "@moderation-api/sdk/models/operations";

let value: GetRuleFieldsResponse = {
  fields: [],
};
```

## Fields

| Field                                                                                     | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `fields`                                                                                  | [models.RuleField](../../models/rule-field.md)[]                                          | :heavy_check_mark:                                                                        | The fields a rule condition on this channel can read. They follow the channel's policies. |