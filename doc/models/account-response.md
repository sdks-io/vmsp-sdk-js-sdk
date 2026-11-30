
# Account Response

## Structure

`AccountResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `statusCode` | `number` | Required | OCPI status code, 1000 for success. |
| `statusMessage` | `string \| undefined` | Optional | An optional status message which may help when debugging. |
| `timestamp` | `string` | Required | The time this message was generated. |
| `data` | [`AccountDetails2 \| undefined`](../../doc/models/account-details-2.md) | Optional | Response data object or list of objects. |

## Example

```ts
import {
  AccountResponse,
  AccountStateEnum,
  AccountStateReasonEnum,
  Status2Enum,
  SubscriptionRenewalCadenceEnum,
  TypeOfEmaidEnum,
} from 'vmsp-sdk';

const accountResponse: AccountResponse = {
  statusCode: 1000,
  timestamp: '2016-03-13T12:52:32.123Z',
  statusMessage: 'status_message4',
  data: {
    accountId: 'account_id2',
    accountState: AccountStateEnum.PENDING,
    products: [
      {
        serviceProductId: 'service_product_id4',
        serviceName: 'service_name8',
        serviceProviderName: 'service_provider_name0',
        subscribedOn: '2016-03-13T12:52:32.123Z',
        discount: 166.88,
        subscriptionValidUpto: '2016-03-13T12:52:32.123Z',
        subscriptionNextPayment: '2016-03-13T12:52:32.123Z',
        subscriptionFee: 35.3,
        currency: 'currency8',
        subscriptionRenewalCadence: SubscriptionRenewalCadenceEnum.QUARTERLY,
      }
    ],
    createdAt: '2016-03-13T12:52:32.123Z',
    updatedAt: '2016-03-13T12:52:32.123Z',
    accountStateReason: AccountStateReasonEnum.USERPENDINGDELETION,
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
  },
};
```

