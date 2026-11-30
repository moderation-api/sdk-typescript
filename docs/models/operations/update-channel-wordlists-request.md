# UpdateChannelWordlistsRequest

## Example Usage

```typescript
import { UpdateChannelWordlistsRequest } from "@moderation-api/sdk/models/operations";

let value: UpdateChannelWordlistsRequest = {
  id: "<id>",
  body: {
    wordlists: [],
  },
};
```

## Fields

| Field                                                                                                            | Type                                                                                                             | Required                                                                                                         | Description                                                                                                      |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                             | *string*                                                                                                         | :heavy_check_mark:                                                                                               | The ID of the channel.                                                                                           |
| `body`                                                                                                           | [operations.UpdateChannelWordlistsRequestBody](../../models/operations/update-channel-wordlists-request-body.md) | :heavy_check_mark:                                                                                               | N/A                                                                                                              |