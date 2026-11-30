# RuleEvaluationMode

`FIRST_MATCH`: the first matching rule, by priority, decides the action. `MOST_RESTRICTIVE`: every matching rule counts, and the strictest action wins.

## Example Usage

```typescript
import { RuleEvaluationMode } from "@moderation-api/sdk/models";

let value: RuleEvaluationMode = "FIRST_MATCH";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"MOST_RESTRICTIVE" | "FIRST_MATCH" | Unrecognized<string>
```