# UpgradeChannelPolicyRequest

## Example Usage

```typescript
import { UpgradeChannelPolicyRequest } from "@moderation-api/sdk/models/operations";

let value: UpgradeChannelPolicyRequest = {
  id: "<id>",
  policyId: "illicit_alcohol",
};
```

## Fields

| Field                                                                                                     | Type                                                                                                      | Required                                                                                                  | Description                                                                                               |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                      | *string*                                                                                                  | :heavy_check_mark:                                                                                        | The ID of the channel.                                                                                    |
| `policyId`                                                                                                | [operations.PolicyId](../../models/operations/policy-id.md)                                               | :heavy_check_mark:                                                                                        | The ID of the legacy policy, for example `illicit_alcohol`. Policies with an `upgradeTo` can be upgraded. |