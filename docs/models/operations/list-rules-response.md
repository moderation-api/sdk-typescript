# ListRulesResponse

## Example Usage

```typescript
import { ListRulesResponse } from "@moderation-api/sdk/models/operations";

let value: ListRulesResponse = {
  result: {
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
  },
};
```

## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `result`                                                                                | [operations.ListRulesResponseBody](../../models/operations/list-rules-response-body.md) | :heavy_check_mark:                                                                      | N/A                                                                                     |