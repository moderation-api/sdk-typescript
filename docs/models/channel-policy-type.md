# ChannelPolicyType

`classifier` scores content and can flag it. `insight` only reports (sentiment, language, tone). `entity` finds and masks entities (PII, URLs). `custom_model` and `ai_agent` are models made for the organization.

## Example Usage

```typescript
import { ChannelPolicyType } from "@moderation-api/sdk/models";

let value: ChannelPolicyType = "entity";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"classifier" | "insight" | "entity" | "custom_model" | "ai_agent" | Unrecognized<string>
```