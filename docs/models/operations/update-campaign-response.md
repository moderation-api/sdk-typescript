# UpdateCampaignResponse

Campaign saved successfully

## Example Usage

```typescript
import { UpdateCampaignResponse } from "@moderation-api/sdk/models/operations";

let value: UpdateCampaignResponse = {
  id: "<id>",
  brandId: "<id>",
  accountId: "<id>",
  subAccountId: "<id>",
  name: "<value>",
  useCases: [],
  description: "barring irritably yum",
  registeredBrandNames: [
    "<value 1>",
    "<value 2>",
    "<value 3>",
  ],
  websites: [],
  sampleMessages: [],
  declared: {
    links: false,
    phoneNumbers: true,
    lending: false,
    ageGated: false,
  },
  status: "active",
  createdAt: "1714302128126",
  updatedAt: "1735670616919",
};
```

## Fields

| Field                                                                                                     | Type                                                                                                      | Required                                                                                                  | Description                                                                                               |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                      | *string*                                                                                                  | :heavy_check_mark:                                                                                        | Your ID for the campaign.                                                                                 |
| `brandId`                                                                                                 | *string*                                                                                                  | :heavy_check_mark:                                                                                        | Your ID for the brand that owns the campaign.                                                             |
| `accountId`                                                                                               | *string*                                                                                                  | :heavy_check_mark:                                                                                        | The ID of the account.                                                                                    |
| `subAccountId`                                                                                            | *string*                                                                                                  | :heavy_check_mark:                                                                                        | The ID of the sub-account.                                                                                |
| `name`                                                                                                    | *string*                                                                                                  | :heavy_check_mark:                                                                                        | The name of the campaign.                                                                                 |
| `useCases`                                                                                                | *string*[]                                                                                                | :heavy_check_mark:                                                                                        | The registered use cases, as TCR codes.                                                                   |
| `description`                                                                                             | *string*                                                                                                  | :heavy_check_mark:                                                                                        | What the campaign is for, as registered.                                                                  |
| `registeredBrandNames`                                                                                    | *string*[]                                                                                                | :heavy_check_mark:                                                                                        | The brand names in the registration.                                                                      |
| `websites`                                                                                                | *string*[]                                                                                                | :heavy_check_mark:                                                                                        | The websites in the registration.                                                                         |
| `sampleMessages`                                                                                          | *string*[]                                                                                                | :heavy_check_mark:                                                                                        | The sample messages in the registration.                                                                  |
| `declared`                                                                                                | [operations.UpdateCampaignDeclaredResponse](../../models/operations/update-campaign-declared-response.md) | :heavy_check_mark:                                                                                        | What the registration declared about the content. `null` means not known.                                 |
| `status`                                                                                                  | [operations.UpdateCampaignStatus](../../models/operations/update-campaign-status.md)                      | :heavy_check_mark:                                                                                        | Whether the campaign is paused.                                                                           |
| `createdAt`                                                                                               | *string*                                                                                                  | :heavy_check_mark:                                                                                        | When the campaign was created.                                                                            |
| `updatedAt`                                                                                               | *string*                                                                                                  | :heavy_check_mark:                                                                                        | When the campaign was last changed.                                                                       |