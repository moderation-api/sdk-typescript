# GetChannelGuidelinesResponse

Guidelines retrieved successfully

## Example Usage

```typescript
import { GetChannelGuidelinesResponse } from "@moderation-api/sdk/models/operations";

let value: GetChannelGuidelinesResponse = {
  guidelines: [
    {
      key: "<key>",
      instructions: "<value>",
      flag: true,
      threshold: 245.75,
    },
  ],
};
```

## Fields

| Field                                                          | Type                                                           | Required                                                       | Description                                                    |
| -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- |
| `guidelines`                                                   | [models.ChannelGuideline](../../models/channel-guideline.md)[] | :heavy_check_mark:                                             | The channel's guidelines.                                      |