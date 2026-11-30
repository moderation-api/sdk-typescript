# PolicyId

The ID of the legacy policy, for example `illicit_alcohol`. Policies with an `upgradeTo` can be upgraded.

## Example Usage

```typescript
import { PolicyId } from "@moderation-api/sdk/models/operations";

let value: PolicyId = "illicit";
```

## Values

```typescript
"intent_to_share" | "illicit" | "illicit_drugs" | "illicit_alcohol" | "illicit_firearms" | "illicit_tobacco" | "illicit_gambling" | "adult" | "self_promotion"
```