# ListBrandsData

## Example Usage

```typescript
import { ListBrandsData } from "@moderation-api/sdk/models/operations";

let value: ListBrandsData = {
  id: "<id>",
  name: "<value>",
  status: "enabled",
  createdAt: "1707199662587",
  updatedAt: "1735677407777",
};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `id`                                                                         | *string*                                                                     | :heavy_check_mark:                                                           | Your ID for the brand.                                                       |
| `name`                                                                       | *string*                                                                     | :heavy_check_mark:                                                           | The name of the brand.                                                       |
| `status`                                                                     | [operations.ListBrandsStatus](../../models/operations/list-brands-status.md) | :heavy_check_mark:                                                           | Whether the brand is blocked.                                                |
| `createdAt`                                                                  | *string*                                                                     | :heavy_check_mark:                                                           | When the brand was created.                                                  |
| `updatedAt`                                                                  | *string*                                                                     | :heavy_check_mark:                                                           | When the brand was last changed.                                             |