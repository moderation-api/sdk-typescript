# DeleteRuleResponse

Rule deleted successfully

## Example Usage

```typescript
import { DeleteRuleResponse } from "@moderation-api/sdk/models/operations";

let value: DeleteRuleResponse = {
  deleted: false,
  id: "<id>",
};
```

## Fields

| Field                         | Type                          | Required                      | Description                   |
| ----------------------------- | ----------------------------- | ----------------------------- | ----------------------------- |
| `deleted`                     | *boolean*                     | :heavy_check_mark:            | Whether the rule was deleted. |
| `id`                          | *string*                      | :heavy_check_mark:            | The ID of the rule.           |