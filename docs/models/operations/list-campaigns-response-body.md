# ListCampaignsResponseBody

Campaigns retrieved successfully

## Example Usage

```typescript
import { ListCampaignsResponseBody } from "@moderation-api/sdk/models/operations";

let value: ListCampaignsResponseBody = {
  data: [
    {
      id: "<id>",
      brandId: "<id>",
      accountId: "<id>",
      subAccountId: "<id>",
      name: "<value>",
      useCases: [
        "<value 1>",
        "<value 2>",
        "<value 3>",
      ],
      description: "consequently whether conjecture",
      registeredBrandNames: [
        "<value 1>",
      ],
      websites: [
        "<value 1>",
      ],
      sampleMessages: [
        "<value 1>",
        "<value 2>",
        "<value 3>",
      ],
      declared: {
        links: false,
        phoneNumbers: false,
        lending: false,
        ageGated: false,
      },
      status: "active",
      createdAt: "1713081400144",
      updatedAt: "1735671290694",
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

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `data`                                                                           | [operations.ListCampaignsData](../../models/operations/list-campaigns-data.md)[] | :heavy_check_mark:                                                               | The items on this page.                                                          |
| `pagination`                                                                     | [models.Pagination](../../models/pagination.md)                                  | :heavy_check_mark:                                                               | Where this page is in the full list.                                             |