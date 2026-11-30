
# Product

List of subscription products associated with the user account.

## Structure

`Product`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `serviceProductId` | `string` | Required | Unique identifier for the service product. |
| `serviceName` | `string` | Required | Name of the service. |
| `serviceProviderName` | `string` | Required | Name of the service provider. |
| `subscribedOn` | `string` | Required | Timestamp when the service was subscribed to. |
| `subscriptionValidUpto` | `string \| undefined` | Optional | Date until which the subscription is valid. |
| `subscriptionNextPayment` | `string \| undefined` | Optional | Date of the next payment. |
| `subscriptionFee` | `number \| undefined` | Optional | Subscription fee amount. |
| `currency` | `string \| undefined` | Optional | Currency code (ISO 4217). |
| `subscriptionRenewalCadence` | [`SubscriptionRenewalCadenceEnum \| undefined`](../../doc/models/subscription-renewal-cadence-enum.md) | Optional | Subscription renewal frequency. |
| `discount` | `number` | Required | Discount value associated with the product. |

## Example

```ts
import { Product, SubscriptionRenewalCadenceEnum } from 'vmsp-sdk';

const product: Product = {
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
};
```

