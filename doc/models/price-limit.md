
# Price Limit

Price limit with before and after taxes values.

## Structure

`PriceLimit`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `beforeTaxes` | `number` | Required | Price/Cost excluding taxes. |
| `afterTaxes` | `number \| undefined` | Optional | Price/Cost including taxes. |

## Example

```ts
import { PriceLimit } from 'vmsp-sdk';

const priceLimit: PriceLimit = {
  beforeTaxes: 54.34,
  afterTaxes: 200.96,
};
```

