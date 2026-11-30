# EvaluationMode

How the rules combine. Defaults to the channel's `ruleEvaluationMode`.

## Example Usage

```typescript
import { EvaluationMode } from "@moderation-api/sdk/models/operations";

let value: EvaluationMode = "FIRST_MATCH";
```

## Values

```typescript
"MOST_RESTRICTIVE" | "FIRST_MATCH"
```