# UpdateChannelWordlistsResponse

Wordlists updated successfully

## Example Usage

```typescript
import { UpdateChannelWordlistsResponse } from "@moderation-api/sdk/models/operations";

let value: UpdateChannelWordlistsResponse = {
  wordlists: [
    {
      wordlistId: "<id>",
      name: "<value>",
      key: "<key>",
      enabled: true,
      type: "REQUIRE_LIST",
      mask: "<value>",
      threshold: 2297.31,
    },
  ],
};
```

## Fields

| Field                                                                                                                               | Type                                                                                                                                | Required                                                                                                                            | Description                                                                                                                         |
| ----------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `wordlists`                                                                                                                         | [models.ChannelWordlist](../../models/channel-wordlist.md)[]                                                                        | :heavy_check_mark:                                                                                                                  | Every wordlist in the organization, with whether the channel uses it. Wordlists the channel does not use show the default settings. |