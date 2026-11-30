# UpdateChannelPoliciesRequestBody

## Example Usage

```typescript
import { UpdateChannelPoliciesRequestBody } from "@moderation-api/sdk/models/operations";

let value: UpdateChannelPoliciesRequestBody = {
  policies: [
    {
      key: "<key>",
      enabled: false,
    },
  ],
};
```

## Fields

| Field                                                                                                                    | Type                                                                                                                     | Required                                                                                                                 | Description                                                                                                              |
| ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| `policies`                                                                                                               | [operations.UpdateChannelPoliciesPolicy](../../models/operations/update-channel-policies-policy.md)[]                    | :heavy_check_mark:                                                                                                       | The policies to change. Policies you leave out keep their state. All changes are saved together, or none when one fails. |