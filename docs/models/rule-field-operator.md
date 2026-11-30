# RuleFieldOperator

## Example Usage

```typescript
import { RuleFieldOperator } from "@moderation-api/sdk/models";

let value: RuleFieldOperator = "not_in";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"eq" | "neq" | "gt" | "gte" | "lt" | "lte" | "in" | "not_in" | Unrecognized<string>
```