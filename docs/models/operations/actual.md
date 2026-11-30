# Actual

What the sample got from the rules the channel ran at the time.

## Example Usage

```typescript
import { Actual } from "@moderation-api/sdk/models/operations";

let value: Actual = {
  allow: 163575,
  review: 269370,
  reject: 622499,
};
```

## Fields

| Field              | Type               | Required           | Description        |
| ------------------ | ------------------ | ------------------ | ------------------ |
| `allow`            | *number*           | :heavy_check_mark: | N/A                |
| `review`           | *number*           | :heavy_check_mark: | N/A                |
| `reject`           | *number*           | :heavy_check_mark: | N/A                |