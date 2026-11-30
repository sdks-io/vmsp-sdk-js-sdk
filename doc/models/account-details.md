
# Account Details

## Structure

`AccountDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountId` | `string` | Required | Unique identifier for the account |
| `accountState` | [`AccountStateEnum`](../../doc/models/account-state-enum.md) | Required | Current state of the account:<br><br>* PENDING: user data stored at Shell (after accepting Shell terms → also trigger account linking with GCDM), but account creation flow not finished (e.g. payment setup not completed) → on new webscreens link out, redirect customer directly to pending account creation step<br>* ACTIVE: user creation fully finished, e.g. also payment method added<br>* BLOCKED: user account blocked due to terms updated, pending deletion, payment invalid (CC deleted or expired) |
| `accountStateReason` | [`AccountStateReasonEnum \| undefined`](../../doc/models/account-state-reason-enum.md) | Optional | Reason for the current account state:<br><br>* UNKNOWN: Used for unknown reasons when account_state is BLOCKED - Maps to status_code 2904<br>* USER_PENDING_DELETION: Oauth2OemUserDetails.pendingDeletion is true - user pending deletion - Maps to status_code 2900<br>* USER_TERMS_NOT_ACCEPTED: User has not accepted terms and conditions - Maps to status_code 2903<br>* PAYMENT_METHOD_NOT_SET_UP: Payment method not configured in payment system - Maps to status_code 2906<br>* PAYMENT_METHOD_CARD_EXPIRED: Payment card has expired - Maps to status_code 2907<br>* EMAID_NOT_CREATED: EMAID not created - Maps to status_code 2908<br>* PAYMENT_FAILED: Account in blocked state due to payment collection failure - Maps to status_code 2910<br><br>The field is undefined: No specific reason (returned with status_code 1000 when account_state is ACTIVE, or 2902 when PENDING) |
| `products` | [`Product[]`](../../doc/models/product.md) | Required | - |
| `benefits` | [`Benefit[] \| undefined`](../../doc/models/benefit.md) | Optional | - |
| `emaids` | [`Emaid[] \| undefined`](../../doc/models/emaid.md) | Optional | - |
| `createdAt` | `string` | Required | Timestamp when the account was created. |
| `updatedAt` | `string` | Required | Timestamp when the account was last updated. In initial account creation, same as created_at. |

## Example

```ts
import {
  AccountDetails,
  AccountStateEnum,
  AccountStateReasonEnum,
  Status2Enum,
  SubscriptionRenewalCadenceEnum,
  TypeOfEmaidEnum,
} from 'vmsp-sdk';

const accountDetails: AccountDetails = {
  accountId: 'account_id8',
  accountState: AccountStateEnum.PENDING,
  products: [
    {
      serviceProductId: 'ionna-premium',
      serviceName: 'IONNA Premium',
      serviceProviderName: 'ChargingNetwork',
      subscribedOn: '2026-01-01T00:00:00Z',
      discount: 10,
      subscriptionValidUpto: '2026-12-31T00:00:00Z',
      subscriptionNextPayment: '2026-12-31T00:00:00Z',
      subscriptionFee: 50,
      currency: 'USD',
      subscriptionRenewalCadence: SubscriptionRenewalCadenceEnum.NORENEWAL,
    }
  ],
  createdAt: '2016-03-13T12:52:32.123Z',
  updatedAt: '2016-03-13T12:52:32.123Z',
  accountStateReason: AccountStateReasonEnum.PAYMENTMETHODCARDEXPIRED,
  benefits: [
    {
      benefitId: 'benefit_id6',
      benefitType: 'benefit_type4',
      benefitUnit: 'benefit_unit6',
      name: 'name4',
      priority: 128,
      activatedOn: '2016-03-13T12:52:32.123Z',
      expiresOn: '2016-03-13T12:52:32.123Z',
      currency: 'currency4',
      cposIncluded: [
        'cpos_included8',
        'cpos_included9'
      ],
      cposExcluded: [
        'cpos_excluded2',
        'cpos_excluded1',
        'cpos_excluded0'
      ],
      initialValue: 115.72,
      remainingValue: 51.92,
    },
    {
      benefitId: 'benefit_id6',
      benefitType: 'benefit_type4',
      benefitUnit: 'benefit_unit6',
      name: 'name4',
      priority: 128,
      activatedOn: '2016-03-13T12:52:32.123Z',
      expiresOn: '2016-03-13T12:52:32.123Z',
      currency: 'currency4',
      cposIncluded: [
        'cpos_included8',
        'cpos_included9'
      ],
      cposExcluded: [
        'cpos_excluded2',
        'cpos_excluded1',
        'cpos_excluded0'
      ],
      initialValue: 115.72,
      remainingValue: 51.92,
    },
    {
      benefitId: 'benefit_id6',
      benefitType: 'benefit_type4',
      benefitUnit: 'benefit_unit6',
      name: 'name4',
      priority: 128,
      activatedOn: '2016-03-13T12:52:32.123Z',
      expiresOn: '2016-03-13T12:52:32.123Z',
      currency: 'currency4',
      cposIncluded: [
        'cpos_included8',
        'cpos_included9'
      ],
      cposExcluded: [
        'cpos_excluded2',
        'cpos_excluded1',
        'cpos_excluded0'
      ],
      initialValue: 115.72,
      remainingValue: 51.92,
    }
  ],
  emaids: [
    {
      emaid: 'emaid0',
      typeOfEmaid: TypeOfEmaidEnum.APP,
      status: Status2Enum.ACTIVE,
      vin: 'vin4',
      pcid: 'pcid8',
      pkiContractStartDate: '2016-03-13T12:52:32.123Z',
      pkiContractEndDate: '2016-03-13T12:52:32.123Z',
    }
  ],
};
```

