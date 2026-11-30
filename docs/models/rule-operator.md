# RuleOperator

## Example Usage

```typescript
import { RuleOperator } from "@moderation-api/sdk/models";

let value: RuleOperator = "lt";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"eq" | "neq" | "gt" | "gte" | "lt" | "lte" | "in" | "not_in" | "exists" | Unrecognized<string>
```