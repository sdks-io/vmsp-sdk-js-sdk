
# Price

Price information with tax details.

## Structure

`Price`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `beforeTaxes` | `number` | Required | Price/Cost excluding taxes. |
| `taxes` | [`TaxAmount[] \| undefined`](../../doc/models/tax-amount.md) | Optional | All taxes that are applicable to this price and relevant to the receiver of the Session or CDR. |

## Example

```ts
import { Price } from 'vmsp-sdk';

const price: Price = {
  beforeTaxes: 183.82,
  taxes: [
    {
      name: 'name0',
      amount: 37.12,
      accountNumber: 'account_number0',
      percentage: 98.08,
    },
    {
      name: 'name0',
      amount: 37.12,
      accountNumber: 'account_number0',
      percentage: 98.08,
    }
  ],
};
```

