# FlagRateSpike

## Example Usage

```typescript
import { FlagRateSpike } from "@moderation-api/sdk/models/operations";

let value: FlagRateSpike = {
  multiple: 6864.85,
  recentFlagRate: 6834.63,
  baselineFlagRate: 4818.31,
  recentFlagged: 179584,
  recentRequests: 580461,
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `multiple`                                                                                    | *number*                                                                                      | :heavy_check_mark:                                                                            | How many times higher the flag rate of the spike day is than the usual rate, for example 2.4. |
| `recentFlagRate`                                                                              | *number*                                                                                      | :heavy_check_mark:                                                                            | The flag rate of the spike day: today or yesterday.                                           |
| `baselineFlagRate`                                                                            | *number*                                                                                      | :heavy_check_mark:                                                                            | The usual flag rate: the median of the 28 days before the spike day.                          |
| `recentFlagged`                                                                               | *number*                                                                                      | :heavy_check_mark:                                                                            | Flagged requests on the spike day.                                                            |
| `recentRequests`                                                                              | *number*                                                                                      | :heavy_check_mark:                                                                            | Requests on the spike day.                                                                    |