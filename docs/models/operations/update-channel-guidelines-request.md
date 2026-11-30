# UpdateChannelGuidelinesRequest

## Example Usage

```typescript
import { UpdateChannelGuidelinesRequest } from "@moderation-api/sdk/models/operations";

let value: UpdateChannelGuidelinesRequest = {
  id: "<id>",
  body: {
    guidelines: [],
  },
};
```

## Fields

| Field                                                                                                              | Type                                                                                                               | Required                                                                                                           | Description                                                                                                        |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| `id`                                                                                                               | *string*                                                                                                           | :heavy_check_mark:                                                                                                 | The ID of the channel.                                                                                             |
| `body`                                                                                                             | [operations.UpdateChannelGuidelinesRequestBody](../../models/operations/update-channel-guidelines-request-body.md) | :heavy_check_mark:                                                                                                 | N/A                                                                                                                |