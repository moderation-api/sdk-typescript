# UpgradeChannelPolicyResponse

Policy upgraded successfully

## Example Usage

```typescript
import { UpgradeChannelPolicyResponse } from "@moderation-api/sdk/models/operations";

let value: UpgradeChannelPolicyResponse = {
  successor: "<value>",
  rulesUpdated: 282031,
};
```

## Fields

| Field                                                    | Type                                                     | Required                                                 | Description                                              |
| -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- |
| `successor`                                              | *string*                                                 | :heavy_check_mark:                                       | The policy the channel runs now.                         |
| `rulesUpdated`                                           | *number*                                                 | :heavy_check_mark:                                       | How many of the channel's rules now read the new policy. |