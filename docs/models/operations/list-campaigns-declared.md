# ListCampaignsDeclared

What the registration declared about the content. `null` means not known.

## Example Usage

```typescript
import { ListCampaignsDeclared } from "@moderation-api/sdk/models/operations";

let value: ListCampaignsDeclared = {
  links: true,
  phoneNumbers: true,
  lending: false,
  ageGated: true,
};
```

## Fields

| Field                                 | Type                                  | Required                              | Description                           |
| ------------------------------------- | ------------------------------------- | ------------------------------------- | ------------------------------------- |
| `links`                               | *boolean*                             | :heavy_check_mark:                    | The campaign sends links.             |
| `phoneNumbers`                        | *boolean*                             | :heavy_check_mark:                    | The campaign sends phone numbers.     |
| `lending`                             | *boolean*                             | :heavy_check_mark:                    | The campaign sends loan offers.       |
| `ageGated`                            | *boolean*                             | :heavy_check_mark:                    | The campaign sends age-gated content. |