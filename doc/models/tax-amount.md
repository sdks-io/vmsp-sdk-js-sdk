
# Tax Amount

Tax information for a price component.

## Structure

`TaxAmount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | A description of the tax. In countries where a tax name is required like Canada this can be something like "QST". In countries where this is not required, this can be something more generic like "VAT" or "General Sales Tax". |
| `accountNumber` | `string \| undefined` | Optional | Tax Account Number of the business entity remitting these taxes. Optional as this is not required in all countries. |
| `percentage` | `number \| undefined` | Optional | Tax percentage. Optional as this is not required in all countries. |
| `amount` | `number` | Required | The amount of money of this tax that is due. |

## Example

```ts
import { TaxAmount } from 'vmsp-sdk';

const taxAmount: TaxAmount = {
  name: 'name8',
  amount: 60.3,
  accountNumber: 'account_number8',
  percentage: 121.26,
};
```

