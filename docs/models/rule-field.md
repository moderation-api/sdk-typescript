# RuleField

## Example Usage

```typescript
import { RuleField } from "@moderation-api/sdk/models";

let value: RuleField = {
  field: "<value>",
  label: "<value>",
  group: "<value>",
  type: "string",
  format: "integer",
  operators: [
    "in",
  ],
  values: null,
};
```

## Fields

| Field                                                                      | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `field`                                                                    | *string*                                                                   | :heavy_check_mark:                                                         | The value for `field` in a condition.                                      |
| `label`                                                                    | *string*                                                                   | :heavy_check_mark:                                                         | N/A                                                                        |
| `group`                                                                    | *string*                                                                   | :heavy_check_mark:                                                         | What the field belongs to, for example a policy or "Author".               |
| `type`                                                                     | [models.RuleFieldType](../models/rule-field-type.md)                       | :heavy_check_mark:                                                         | The kind of value. Numbers are 0 to 1 scores unless `format` is `integer`. |
| `format`                                                                   | [models.Format](../models/format.md)                                       | :heavy_check_mark:                                                         | `integer` for plain counts, such as days or redirects.                     |
| `operators`                                                                | [models.RuleFieldOperator](../models/rule-field-operator.md)[]             | :heavy_check_mark:                                                         | The operators this field takes.                                            |
| `values`                                                                   | *string*[]                                                                 | :heavy_check_mark:                                                         | For enums: the values the field can have.                                  |