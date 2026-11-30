# RuleAction

What content gets when the rule matches: `allow`, `review` or `reject`.

## Example Usage

```typescript
import { RuleAction } from "@moderation-api/sdk/models";

let value: RuleAction = "allow";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"review" | "allow" | "reject" | Unrecognized<string>
```