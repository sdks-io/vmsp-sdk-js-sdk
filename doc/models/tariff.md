
# Tariff

A Tariff object consists of a list of one or more Tariff Elements, which in turn consist of
Price Components. A Tariff Element is a group of Price Components that apply under the same
conditions. The rules for the conditions under which a Tariff Element applies are known as
its "restrictions". A Price Component describes how the usage of a particular dimension
(time, energy, etcetera) is mapped to an amount of money owed.

When the list of Tariff Elements contains more than one Element that has a Price Component
for a certain dimension, then the first Tariff Element with a Price Component for that
dimension in the list with matching Tariff Restrictions will be used.

To define a "Free of Charge" tariff in OCPI, a Tariff containing one Tariff Element with
no restrictions containing one Price Component with type = FLAT and price = 0.00 has to
be provided.

## Structure

`Tariff`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `countryCode` | `string` | Required | ISO-3166 alpha-2 country code of the CPO that 'owns' this Tariff.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` |
| `partyId` | `string` | Required | ID of the CPO that 'owns' this Tariff (following the ISO-15118 standard).<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `id` | `string` | Required | Uniquely identifies the tariff within the CPO's platform (and suboperator platforms).<br><br>**Constraints**: *Maximum Length*: `64` |
| `currency` | `string` | Required | ISO-4217 code of the currency of this tariff.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `type` | [`TariffTypeEnum \| undefined`](../../doc/models/tariff-type-enum.md) | Optional | Type of tariff. |
| `tariffAltText` | [`DisplayText[] \| undefined`](../../doc/models/display-text.md) | Optional | List of multi-language alternative tariff info texts. |
| `tariffAltUrl` | `string \| undefined` | Optional | URL to a web page that contains an explanation of the tariff information in human readable form. |
| `minPrice` | [`PriceLimit \| undefined`](../../doc/models/price-limit.md) | Optional | Price limit with before and after taxes values. |
| `maxPrice` | [`PriceLimit \| undefined`](../../doc/models/price-limit.md) | Optional | Price limit with before and after taxes values. |
| `preauthorizeAmount` | `number \| undefined` | Optional | The amount that a Payment Terminal Provider should preauthorize when handling card<br>payment for a Session with this Tariff. |
| `taxIncluded` | [`TaxIncludedEnum`](../../doc/models/tax-included-enum.md) | Required | Indicates whether tax is included in the tariff price components. |
| `elements` | [`TariffElement[]`](../../doc/models/tariff-element.md) | Required | List of Tariff Elements.<br><br>**Constraints**: *Minimum Items*: `1` |
| `startDateTime` | `string \| undefined` | Optional | The time when this tariff becomes active, in UTC. time_zone field of the Location can<br>be used to convert to local time. Typically used for a new tariff that is already given<br>with the location, before it becomes active. |
| `endDateTime` | `string \| undefined` | Optional | The time after which this tariff is no longer valid, in UTC. time_zone field of the<br>Location can be used to convert to local time. Typically used when this tariff is going<br>to be replaced with a different tariff in the near future. |
| `energyMix` | [`EnergyMix \| undefined`](../../doc/models/energy-mix.md) | Optional | This type is used to specify the energy mix and environmental impact of the supplied energy at a location or in a tariff. |
| `lastUpdated` | `string` | Required | Timestamp when this Tariff was last updated (or created). |
| `shellServiceProductId` | `string \| undefined` | Optional | Unique identifier for the service, which has a one-to-one relationship with the corresponding product identifier (shell_service_product_ID).<br><br>**Constraints**: *Maximum Length*: `100` |
| `shellServiceProviderName` | `string \| undefined` | Optional | Name of the service provider, which has a one-to-one relationship with the corresponding product name (shell_service_provider_name).<br><br>**Constraints**: *Maximum Length*: `100` |
| `shellServiceName` | `string \| undefined` | Optional | Name of the charging service, which has a one-to-one relationship with the corresponding product name (shell_service_name).<br><br>**Constraints**: *Maximum Length*: `100` |
| `legacyType` | [`TariffTypeEnum \| undefined`](../../doc/models/tariff-type-enum.md) | Optional | Type of tariff. |
| `addOnFee` | [`AddOnFee[] \| undefined`](../../doc/models/add-on-fee.md) | Optional | - |

## Example

```ts
import {
  Tariff,
  TariffDimensionTypeEnum,
  TariffTypeEnum,
  TaxIncludedEnum,
} from 'vmsp-sdk';

const tariff: Tariff = {
  countryCode: 'country_code6',
  partyId: 'party_id8',
  id: 'id6',
  currency: 'currency6',
  taxIncluded: TaxIncludedEnum.YES,
  elements: [
    {
      priceComponents: [
        {
          type: TariffDimensionTypeEnum.CONGESTIONTIME,
          price: 107.9,
          stepSize: 52,
          vat: 186.46,
        }
      ],
      restrictions: {
        startTime: 'start_time2',
        endTime: 'end_time6',
        startDate: 'start_date2',
        endDate: 'end_date4',
        minKwh: 49.54,
      },
    }
  ],
  lastUpdated: '2016-03-13T12:52:32.123Z',
  type: TariffTypeEnum.PROFILECHEAP,
  tariffAltText: [
    {
      language: 'language6',
      text: 'text4',
    },
    {
      language: 'language6',
      text: 'text4',
    },
    {
      language: 'language6',
      text: 'text4',
    }
  ],
  tariffAltUrl: 'tariff_alt_url2',
  minPrice: {
    beforeTaxes: 101.04,
    afterTaxes: 247.66,
  },
  maxPrice: {
    beforeTaxes: 63.46,
    afterTaxes: 210.08,
  },
  shellServiceProductId: 'ionna-premium',
  shellServiceProviderName: 'ChargingNetwork',
  shellServiceName: 'IONNA Premium',
};
```

