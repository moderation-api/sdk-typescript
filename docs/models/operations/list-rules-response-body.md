# ListRulesResponseBody

Rules retrieved successfully

## Example Usage

```typescript
import { ListRulesResponseBody } from "@moderation-api/sdk/models/operations";

let value: ListRulesResponseBody = {
  data: [
    {
      id: "<id>",
      channelId: "<id>",
      key: "<key>",
      name: "<value>",
      description: "orchid until coop sport mmm zesty duh CD deed",
      priority: 290400,
      enabled: true,
      conditions: [],
      action: "reject",
      warning: "<value>",
      createdAt: "1732903395602",
      updatedAt: "1735674230026",
    },
  ],
  pagination: {
    page: 335492,
    pageSize: 148408,
    total: 57774,
    totalPages: 915803,
    hasMore: false,
  },
};
```

## Fields

| Field                                           | Type                                            | Required                                        | Description                                     |
| ----------------------------------------------- | ----------------------------------------------- | ----------------------------------------------- | ----------------------------------------------- |
| `data`                                          | [models.Rule](../../models/rule.md)[]           | :heavy_check_mark:                              | The items on this page.                         |
| `pagination`                                    | [models.Pagination](../../models/pagination.md) | :heavy_check_mark:                              | Where this page is in the full list.            |