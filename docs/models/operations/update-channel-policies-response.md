# UpdateChannelPoliciesResponse

Policies updated successfully

## Example Usage

```typescript
import { UpdateChannelPoliciesResponse } from "@moderation-api/sdk/models/operations";

let value: UpdateChannelPoliciesResponse = {
  policies: [],
};
```

## Fields

| Field                                                                                                                                               | Type                                                                                                                                                | Required                                                                                                                                            | Description                                                                                                                                         |
| --------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `policies`                                                                                                                                          | [models.ChannelPolicy](../../models/channel-policy.md)[]                                                                                            | :heavy_check_mark:                                                                                                                                  | Every policy the channel can use, on and off. Policies that are off show their default settings. Guidelines and wordlists have their own endpoints. |