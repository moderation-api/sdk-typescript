# SimulateRulesRequestBody

## Example Usage

```typescript
import { SimulateRulesRequestBody } from "@moderation-api/sdk/models/operations";

let value: SimulateRulesRequestBody = {
  rules: [],
};
```

## Fields

| Field                                                                                                                                  | Type                                                                                                                                   | Required                                                                                                                               | Description                                                                                                                            |
| -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `rules`                                                                                                                                | [operations.SimulateRulesRule](../../models/operations/simulate-rules-rule.md)[]                                                       | :heavy_check_mark:                                                                                                                     | The full set of rules to try, in place of the channel's rules. To try one new rule, send the channel's current rules plus the new one. |
| `evaluationMode`                                                                                                                       | [operations.EvaluationMode](../../models/operations/evaluation-mode.md)                                                                | :heavy_minus_sign:                                                                                                                     | How the rules combine. Defaults to the channel's `ruleEvaluationMode`.                                                                 |