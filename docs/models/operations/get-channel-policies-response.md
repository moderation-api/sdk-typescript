# GetChannelPoliciesResponse

Policies retrieved successfully

## Example Usage

```typescript
import { GetChannelPoliciesResponse } from "@moderation-api/sdk/models/operations";

let value: GetChannelPoliciesResponse = {
  policies: [],
};
```

## Fields

| Field                                                                                                                                               | Type                                                                                                                                                | Required                                                                                                                                            | Description                                                                                                                                         |
| --------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `policies`                                                                                                                                          | [models.ChannelPolicy](../../models/channel-policy.md)[]                                                                                            | :heavy_check_mark:                                                                                                                                  | Every policy the channel can use, on and off. Policies that are off show their default settings. Guidelines and wordlists have their own endpoints. |