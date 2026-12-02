# UpdateBrandResponse

Brand saved successfully

## Example Usage

```typescript
import { UpdateBrandResponse } from "@moderation-api/sdk/models/operations";

let value: UpdateBrandResponse = {
  id: "<id>",
  name: "<value>",
  status: "blocked",
  createdAt: "1734712581986",
  updatedAt: "1735614915974",
};
```

## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `id`                                                                           | *string*                                                                       | :heavy_check_mark:                                                             | Your ID for the brand.                                                         |
| `name`                                                                         | *string*                                                                       | :heavy_check_mark:                                                             | The name of the brand.                                                         |
| `status`                                                                       | [operations.UpdateBrandStatus](../../models/operations/update-brand-status.md) | :heavy_check_mark:                                                             | Whether the brand is blocked.                                                  |
| `createdAt`                                                                    | *string*                                                                       | :heavy_check_mark:                                                             | When the brand was created.                                                    |
| `updatedAt`                                                                    | *string*                                                                       | :heavy_check_mark:                                                             | When the brand was last changed.                                               |