# GetCampaignResponse

Campaign retrieved successfully

## Example Usage

```typescript
import { GetCampaignResponse } from "@moderation-api/sdk/models/operations";

let value: GetCampaignResponse = {
  id: "<id>",
  brandId: null,
  accountId: "<id>",
  subAccountId: "<id>",
  name: "<value>",
  useCases: [
    "<value 1>",
    "<value 2>",
  ],
  description: "resource prioritize obnoxiously doubtfully the gladly",
  registeredBrandNames: [
    "<value 1>",
    "<value 2>",
    "<value 3>",
  ],
  websites: [
    "<value 1>",
    "<value 2>",
  ],
  sampleMessages: [],
  declared: {
    links: false,
    phoneNumbers: true,
    lending: false,
    ageGated: true,
  },
  status: "paused",
  createdAt: "1705645098237",
  updatedAt: "1735663738529",
};
```

## Fields

| Field                                                                              | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `id`                                                                               | *string*                                                                           | :heavy_check_mark:                                                                 | Your ID for the campaign.                                                          |
| `brandId`                                                                          | *string*                                                                           | :heavy_check_mark:                                                                 | Your ID for the brand that owns the campaign.                                      |
| `accountId`                                                                        | *string*                                                                           | :heavy_check_mark:                                                                 | The ID of the account.                                                             |
| `subAccountId`                                                                     | *string*                                                                           | :heavy_check_mark:                                                                 | The ID of the sub-account.                                                         |
| `name`                                                                             | *string*                                                                           | :heavy_check_mark:                                                                 | The name of the campaign.                                                          |
| `useCases`                                                                         | *string*[]                                                                         | :heavy_check_mark:                                                                 | The registered use cases, as TCR codes.                                            |
| `description`                                                                      | *string*                                                                           | :heavy_check_mark:                                                                 | What the campaign is for, as registered.                                           |
| `registeredBrandNames`                                                             | *string*[]                                                                         | :heavy_check_mark:                                                                 | The brand names in the registration.                                               |
| `websites`                                                                         | *string*[]                                                                         | :heavy_check_mark:                                                                 | The websites in the registration.                                                  |
| `sampleMessages`                                                                   | *string*[]                                                                         | :heavy_check_mark:                                                                 | The sample messages in the registration.                                           |
| `declared`                                                                         | [operations.GetCampaignDeclared](../../models/operations/get-campaign-declared.md) | :heavy_check_mark:                                                                 | What the registration declared about the content. `null` means not known.          |
| `status`                                                                           | [operations.GetCampaignStatus](../../models/operations/get-campaign-status.md)     | :heavy_check_mark:                                                                 | Whether the campaign is paused.                                                    |
| `createdAt`                                                                        | *string*                                                                           | :heavy_check_mark:                                                                 | When the campaign was created.                                                     |
| `updatedAt`                                                                        | *string*                                                                           | :heavy_check_mark:                                                                 | When the campaign was last changed.                                                |