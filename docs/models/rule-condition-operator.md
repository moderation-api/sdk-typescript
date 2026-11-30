# RuleConditionOperator

How to compare. The field's `operators` in Get rule fields lists the ones it takes.

## Example Usage

```typescript
import { RuleConditionOperator } from "@moderation-api/sdk/models";

let value: RuleConditionOperator = "neq";
```

## Values

```typescript
"eq" | "neq" | "gt" | "gte" | "lt" | "lte" | "in" | "not_in"
```