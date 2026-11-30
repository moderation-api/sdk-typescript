# ClusterStatus

baseline: what the campaign is expected to send. pending: a new group that no person decided yet. allowed: a person allowed it. rejected: a person rejected it, and its messages are rejected.

## Example Usage

```typescript
import { ClusterStatus } from "@moderation-api/sdk/models/operations";

let value: ClusterStatus = "pending";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"baseline" | "pending" | "allowed" | "rejected" | Unrecognized<string>
```