# RuleFieldType

The kind of value. Numbers are 0 to 1 scores unless `format` is `integer`.

## Example Usage

```typescript
import { RuleFieldType } from "@moderation-api/sdk/models";

let value: RuleFieldType = "number";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"boolean" | "number" | "string" | "enum" | "ordinal_enum" | Unrecognized<string>
```