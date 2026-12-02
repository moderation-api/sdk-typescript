# CreateCampaignResponse

Campaign created successfully

## Example Usage

```typescript
import { CreateCampaignResponse } from "@moderation-api/sdk/models/operations";

let value: CreateCampaignResponse = {
  id: "<id>",
  brandId: "<id>",
  accountId: "<id>",
  subAccountId: "<id>",
  name: "<value>",
  useCases: [
    "<value 1>",
  ],
  description: "continually instead bah um ew",
  registeredBrandNames: [
    "<value 1>",
  ],
  websites: [],
  sampleMessages: [],
  declared: {
    links: false,
    phoneNumbers: false,
    lending: true,
    ageGated: true,
  },
  status: "active",
  createdAt: "1732829194278",
  updatedAt: "1735660264523",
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
| `declared`                                                                                                | [operations.CreateCampaignDeclaredResponse](../../models/operations/create-campaign-declared-response.md) | :heavy_check_mark:                                                                                        | What the registration declared about the content. `null` means not known.                                 |
| `status`                                                                                                  | [operations.CreateCampaignStatus](../../models/operations/create-campaign-status.md)                      | :heavy_check_mark:                                                                                        | Whether the campaign is paused.                                                                           |
| `createdAt`                                                                                               | *string*                                                                                                  | :heavy_check_mark:                                                                                        | When the campaign was created.                                                                            |
| `updatedAt`                                                                                               | *string*                                                                                                  | :heavy_check_mark:                                                                                        | When the campaign was last changed.                                                                       |