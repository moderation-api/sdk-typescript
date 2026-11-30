# UpdateChannelPoliciesRequest

## Example Usage

```typescript
import { UpdateChannelPoliciesRequest } from "@moderation-api/sdk/models/operations";

let value: UpdateChannelPoliciesRequest = {
  id: "<id>",
  body: {
    policies: [
      {
        key: "<key>",
        enabled: false,
      },
    ],
  },
};
```

## Fields

| Field                                                                                                          | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                           | *string*                                                                                                       | :heavy_check_mark:                                                                                             | The ID of the channel.                                                                                         |
| `body`                                                                                                         | [operations.UpdateChannelPoliciesRequestBody](../../models/operations/update-channel-policies-request-body.md) | :heavy_check_mark:                                                                                             | N/A                                                                                                            |