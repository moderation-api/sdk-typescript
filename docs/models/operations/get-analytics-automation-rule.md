# GetAnalyticsAutomationRule

## Example Usage

```typescript
import { GetAnalyticsAutomationRule } from "@moderation-api/sdk/models/operations";

let value: GetAnalyticsAutomationRule = {
  name: "<value>",
  count: 509155,
};
```

## Fields

| Field                                                                | Type                                                                 | Required                                                             | Description                                                          |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `name`                                                               | *string*                                                             | :heavy_check_mark:                                                   | The rule name. "Other rules" holds all rules after the largest ones. |
| `count`                                                              | *number*                                                             | :heavy_check_mark:                                                   | Flagged requests that this rule settled.                             |