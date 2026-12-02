# GetBrandResponse

Brand retrieved successfully

## Example Usage

```typescript
import { GetBrandResponse } from "@moderation-api/sdk/models/operations";

let value: GetBrandResponse = {
  id: "<id>",
  name: "<value>",
  status: "enabled",
  createdAt: "1724387144723",
  updatedAt: "1735645302391",
};
```

## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `id`                                                                     | *string*                                                                 | :heavy_check_mark:                                                       | Your ID for the brand.                                                   |
| `name`                                                                   | *string*                                                                 | :heavy_check_mark:                                                       | The name of the brand.                                                   |
| `status`                                                                 | [operations.GetBrandStatus](../../models/operations/get-brand-status.md) | :heavy_check_mark:                                                       | Whether the brand is blocked.                                            |
| `createdAt`                                                              | *string*                                                                 | :heavy_check_mark:                                                       | When the brand was created.                                              |
| `updatedAt`                                                              | *string*                                                                 | :heavy_check_mark:                                                       | When the brand was last changed.                                         |