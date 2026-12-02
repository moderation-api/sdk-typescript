# ListBrandsResponse

## Example Usage

```typescript
import { ListBrandsResponse } from "@moderation-api/sdk/models/operations";

let value: ListBrandsResponse = {
  result: {
    data: [
      {
        id: "<id>",
        name: "<value>",
        status: "blocked",
        createdAt: "1706508901436",
        updatedAt: "1735640732737",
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

| Field                                                                                     | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `result`                                                                                  | [operations.ListBrandsResponseBody](../../models/operations/list-brands-response-body.md) | :heavy_check_mark:                                                                        | N/A                                                                                       |