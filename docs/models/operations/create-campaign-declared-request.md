# CreateCampaignDeclaredRequest

What the registration declared about the content. Use `null` for a value that you do not know.

## Example Usage

```typescript
import { CreateCampaignDeclaredRequest } from "@moderation-api/sdk/models/operations";

let value: CreateCampaignDeclaredRequest = {};
```

## Fields

| Field                                 | Type                                  | Required                              | Description                           |
| ------------------------------------- | ------------------------------------- | ------------------------------------- | ------------------------------------- |
| `links`                               | *boolean*                             | :heavy_minus_sign:                    | The campaign sends links.             |
| `phoneNumbers`                        | *boolean*                             | :heavy_minus_sign:                    | The campaign sends phone numbers.     |
| `lending`                             | *boolean*                             | :heavy_minus_sign:                    | The campaign sends loan offers.       |
| `ageGated`                            | *boolean*                             | :heavy_minus_sign:                    | The campaign sends age-gated content. |