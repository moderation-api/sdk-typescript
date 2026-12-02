# DeleteCampaignResponse

Campaign deleted successfully

## Example Usage

```typescript
import { DeleteCampaignResponse } from "@moderation-api/sdk/models/operations";

let value: DeleteCampaignResponse = {
  deleted: false,
  id: "<id>",
};
```

## Fields

| Field                             | Type                              | Required                          | Description                       |
| --------------------------------- | --------------------------------- | --------------------------------- | --------------------------------- |
| `deleted`                         | *boolean*                         | :heavy_check_mark:                | Whether the campaign was deleted. |
| `id`                              | *string*                          | :heavy_check_mark:                | Your ID for the campaign.         |