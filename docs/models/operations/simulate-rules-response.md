# SimulateRulesResponse

Simulation finished

## Example Usage

```typescript
import { SimulateRulesResponse } from "@moderation-api/sdk/models/operations";

let value: SimulateRulesResponse = {
  actual: {
    allow: 588149,
    review: 211527,
    reject: 807904,
  },
  simulated: {
    allow: 140604,
    review: 409513,
    reject: 413523,
  },
  sampleSize: 561834,
  timeRange: {
    from: "<value>",
    to: "<value>",
  },
};
```

## Fields

| Field                                                                       | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `actual`                                                                    | [operations.Actual](../../models/operations/actual.md)                      | :heavy_check_mark:                                                          | What the sample got from the rules the channel ran at the time.             |
| `simulated`                                                                 | [operations.Simulated](../../models/operations/simulated.md)                | :heavy_check_mark:                                                          | What the sample would get from the rules you sent.                          |
| `sampleSize`                                                                | *number*                                                                    | :heavy_check_mark:                                                          | How many of the channel's recent requests were checked. 0 when it has none. |
| `timeRange`                                                                 | [operations.TimeRange](../../models/operations/time-range.md)               | :heavy_check_mark:                                                          | When the sampled requests were made.                                        |