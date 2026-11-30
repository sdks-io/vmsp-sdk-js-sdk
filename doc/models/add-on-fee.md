
# Add on Fee

## Structure

`AddOnFee`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | [`ChargeTypeEnum \| undefined`](../../doc/models/charge-type-enum.md) | Optional | - |
| `description` | `string \| undefined` | Optional | Description of the add-on fee |
| `amount` | `number \| undefined` | Optional | Amount of the add-on fee |
| `feeCharged` | `number \| undefined` | Optional | Fee charged |
| `type` | [`AddOnFeeTypeEnum \| undefined`](../../doc/models/add-on-fee-type-enum.md) | Optional | - |

## Example

```ts
import { AddOnFee, AddOnFeeTypeEnum, ChargeTypeEnum } from 'vmsp-sdk';

const addOnFee: AddOnFee = {
  name: ChargeTypeEnum.RFIDFEE,
  description: 'description6',
  amount: 79.98,
  feeCharged: 136.92,
  type: AddOnFeeTypeEnum.HOURLY,
};
```

