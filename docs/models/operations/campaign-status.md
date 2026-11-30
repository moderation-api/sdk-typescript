# CampaignStatus

The status of the campaign. A paused campaign is rejected.

## Example Usage

```typescript
import { CampaignStatus } from "@moderation-api/sdk/models/operations";

let value: CampaignStatus = "active";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"active" | "paused" | Unrecognized<string>
```