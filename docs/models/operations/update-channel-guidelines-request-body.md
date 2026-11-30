# UpdateChannelGuidelinesRequestBody

## Example Usage

```typescript
import { UpdateChannelGuidelinesRequestBody } from "@moderation-api/sdk/models/operations";

let value: UpdateChannelGuidelinesRequestBody = {
  guidelines: [],
};
```

## Fields

| Field                                                                                                                                       | Type                                                                                                                                        | Required                                                                                                                                    | Description                                                                                                                                 |
| ------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `guidelines`                                                                                                                                | [operations.UpdateChannelGuidelinesGuideline](../../models/operations/update-channel-guidelines-guideline.md)[]                             | :heavy_check_mark:                                                                                                                          | The guidelines to add, change or delete. Guidelines you leave out stay as they are. All changes are saved together, or none when one fails. |