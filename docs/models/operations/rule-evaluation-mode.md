# RuleEvaluationMode

`FIRST_MATCH`: the first matching rule, by priority, decides the action. `MOST_RESTRICTIVE`: every matching rule counts, and the strictest action wins.

## Example Usage

```typescript
import { RuleEvaluationMode } from "@moderation-api/sdk/models/operations";

let value: RuleEvaluationMode = "FIRST_MATCH";
```

## Values

```typescript
"MOST_RESTRICTIVE" | "FIRST_MATCH"
```