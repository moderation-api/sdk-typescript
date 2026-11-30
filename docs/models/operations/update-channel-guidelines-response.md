# UpdateChannelGuidelinesResponse

Guidelines updated successfully

## Example Usage

```typescript
import { UpdateChannelGuidelinesResponse } from "@moderation-api/sdk/models/operations";

let value: UpdateChannelGuidelinesResponse = {
  guidelines: [],
};
```

## Fields

| Field                                                          | Type                                                           | Required                                                       | Description                                                    |
| -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- |
| `guidelines`                                                   | [models.ChannelGuideline](../../models/channel-guideline.md)[] | :heavy_check_mark:                                             | The channel's guidelines.                                      |