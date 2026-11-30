# Signal

## Example Usage

```typescript
import { Signal } from "@moderation-api/sdk/models/operations";

let value: Signal = "sender_missing";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"off_purpose" | "sender_missing" | "sender_similar" | "sender_mismatch" | "url_not_declared" | "url_mismatch" | Unrecognized<string>
```