# UpdateChannelWordlistsType

`BLOCK_LIST` flags content that matches. `REQUIRE_LIST` flags content that does not match. `PASS_LIST` never flags, but still returns matches and masks them.

## Example Usage

```typescript
import { UpdateChannelWordlistsType } from "@moderation-api/sdk/models/operations";

let value: UpdateChannelWordlistsType = "REQUIRE_LIST";
```

## Values

```typescript
"BLOCK_LIST" | "REQUIRE_LIST" | "PASS_LIST"
```