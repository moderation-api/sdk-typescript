# DeleteBrandResponse

Brand deleted successfully

## Example Usage

```typescript
import { DeleteBrandResponse } from "@moderation-api/sdk/models/operations";

let value: DeleteBrandResponse = {
  deleted: true,
  id: "<id>",
};
```

## Fields

| Field                          | Type                           | Required                       | Description                    |
| ------------------------------ | ------------------------------ | ------------------------------ | ------------------------------ |
| `deleted`                      | *boolean*                      | :heavy_check_mark:             | Whether the brand was deleted. |
| `id`                           | *string*                       | :heavy_check_mark:             | Your ID for the brand.         |