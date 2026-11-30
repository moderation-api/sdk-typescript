# RuleDefaultAction

The action when no rule matches.

## Example Usage

```typescript
import { RuleDefaultAction } from "@moderation-api/sdk/models";

let value: RuleDefaultAction = "reject";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"review" | "allow" | "reject" | Unrecognized<string>
```