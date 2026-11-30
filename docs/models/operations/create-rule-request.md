# CreateRuleRequest

## Example Usage

```typescript
import { CreateRuleRequest } from "@moderation-api/sdk/models/operations";

let value: CreateRuleRequest = {
  id: "<id>",
  body: {
    name: "<value>",
    conditions: [
      [
        {
          field: "<value>",
          operator: "eq",
          value: "<value>",
        },
      ],
      [
        {
          field: "<value>",
          operator: "eq",
          value: "<value>",
        },
      ],
      [
        {
          field: "<value>",
          operator: "eq",
          value: "<value>",
        },
      ],
    ],
    action: "reject",
  },
};
```

## Fields

| Field                                                                                                                                                                                                                                        | Type                                                                                                                                                                                                                                         | Required                                                                                                                                                                                                                                     | Description                                                                                                                                                                                                                                  |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                                                                                                                                                         | *string*                                                                                                                                                                                                                                     | :heavy_check_mark:                                                                                                                                                                                                                           | The ID of the channel.                                                                                                                                                                                                                       |
| `projectId`                                                                                                                                                                                                                                  | *string*                                                                                                                                                                                                                                     | :heavy_minus_sign:                                                                                                                                                                                                                           | The project to act on, by ID or name. Required with an organization key unless the key reaches only one project; list projects with GET /projects. A project key acts on its own project and needs no value: naming another one is an error. |
| `body`                                                                                                                                                                                                                                       | [operations.CreateRuleRequestBody](../../models/operations/create-rule-request-body.md)                                                                                                                                                      | :heavy_check_mark:                                                                                                                                                                                                                           | N/A                                                                                                                                                                                                                                          |