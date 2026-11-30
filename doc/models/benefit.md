
# Benefit

## Structure

`Benefit`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `benefitId` | `string` | Required | Unique identifier for the benefit. |
| `benefitType` | `string` | Required, Constant | Type of benefit.<br><br>**Value**: `'WALLET'` |
| `benefitUnit` | `string` | Required, Constant | Unit of the benefit.<br><br>**Value**: `'CREDIT'` |
| `name` | `string` | Required | Name of the benefit. |
| `currency` | `string \| undefined` | Optional | Currency code, ISO4217. |
| `priority` | `number` | Required | Priority level of the benefit. |
| `cposIncluded` | `string[] \| undefined` | Optional | List of CPO IDs that are included for this benefit. If specified, only these CPOs are eligible. If not specified along with cpos_excluded, all CPOs are included. |
| `cposExcluded` | `string[] \| undefined` | Optional | List of CPO IDs that are excluded from this benefit. If specified, all CPOs except these are eligible. |
| `initialValue` | `number \| undefined` | Optional | Initial credit value assigned to the benefit, if applicable. |
| `remainingValue` | `number \| undefined` | Optional | Remaining credit value associated with the benefit, reflecting what is left for the customer to use. |
| `activatedOn` | `string` | Required | Date when the benefit was activated for the customer in ISO 8601 format. |
| `expiresOn` | `string` | Required | Expiration date of the benefit, indicating until when it remains valid in ISO 8601 format. |

## Example

```ts
import { Benefit } from 'vmsp-sdk';

const benefit: Benefit = {
  benefitId: 'ionna-wallet',
  benefitType: 'WALLET',
  benefitUnit: 'CREDIT',
  name: 'IONNA wallet',
  priority: 1,
  activatedOn: '2026-01-01T00:00:00Z',
  expiresOn: '2026-12-31T00:00:00Z',
  currency: 'USD',
  cposIncluded: [
    'ION'
  ],
  cposExcluded: [
    'TSL'
  ],
  initialValue: 300,
  remainingValue: 250,
};
```

