# ChannelWordlistType

`BLOCK_LIST` flags content that matches. `REQUIRE_LIST` flags content that does not match. `PASS_LIST` never flags, but still returns matches and masks them.

## Example Usage

```typescript
import { ChannelWordlistType } from "@moderation-api/sdk/models";

let value: ChannelWordlistType = "REQUIRE_LIST";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"BLOCK_LIST" | "REQUIRE_LIST" | "PASS_LIST" | Unrecognized<string>
```