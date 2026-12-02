# CreateBrandResponse

Brand created successfully

## Example Usage

```typescript
import { CreateBrandResponse } from "@moderation-api/sdk/models/operations";

let value: CreateBrandResponse = {
  id: "<id>",
  name: "<value>",
  status: "blocked",
  createdAt: "1715353035519",
  updatedAt: "1735654741321",
};
```

## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `id`                                                                           | *string*                                                                       | :heavy_check_mark:                                                             | Your ID for the brand.                                                         |
| `name`                                                                         | *string*                                                                       | :heavy_check_mark:                                                             | The name of the brand.                                                         |
| `status`                                                                       | [operations.CreateBrandStatus](../../models/operations/create-brand-status.md) | :heavy_check_mark:                                                             | Whether the brand is blocked.                                                  |
| `createdAt`                                                                    | *string*                                                                       | :heavy_check_mark:                                                             | When the brand was created.                                                    |
| `updatedAt`                                                                    | *string*                                                                       | :heavy_check_mark:                                                             | When the brand was last changed.                                               |