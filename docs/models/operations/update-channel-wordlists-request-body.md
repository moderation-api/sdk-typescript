# UpdateChannelWordlistsRequestBody

## Example Usage

```typescript
import { UpdateChannelWordlistsRequestBody } from "@moderation-api/sdk/models/operations";

let value: UpdateChannelWordlistsRequestBody = {
  wordlists: [
    {
      wordlistId: "<id>",
      enabled: true,
    },
  ],
};
```

## Fields

| Field                                                                                                                      | Type                                                                                                                       | Required                                                                                                                   | Description                                                                                                                |
| -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `wordlists`                                                                                                                | [operations.Wordlist](../../models/operations/wordlist.md)[]                                                               | :heavy_check_mark:                                                                                                         | The wordlists to change. Wordlists you leave out keep their state. All changes are saved together, or none when one fails. |