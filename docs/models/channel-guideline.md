# ChannelGuideline

## Example Usage

```typescript
import { ChannelGuideline } from "@moderation-api/sdk/models";

let value: ChannelGuideline = {
  key: "<key>",
  instructions: "<value>",
  flag: true,
  threshold: 5306.39,
};
```

## Fields

| Field                                                                         | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `key`                                                                         | *string*                                                                      | :heavy_check_mark:                                                            | The guideline key. It names the guideline in results and rules.               |
| `instructions`                                                                | *string*                                                                      | :heavy_check_mark:                                                            | What the guideline flags, in plain words.                                     |
| `flag`                                                                        | *boolean*                                                                     | :heavy_check_mark:                                                            | Whether the policy flags content. When false, the policy only scores it.      |
| `threshold`                                                                   | *number*                                                                      | :heavy_check_mark:                                                            | The score (0 to 1) at which the guideline flags. Null uses the model default. |