
# V3 Tariffs Response

## Structure

`V3TariffsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `statusCode` | `number` | Required | OCPI status code, 1000 for success. |
| `statusMessage` | `string \| undefined` | Optional | An optional status message which may help when debugging. |
| `timestamp` | `string` | Required | The time this message was generated. |
| `data` | [`Tariff[] \| undefined`](../../doc/models/tariff.md) | Optional | Response data object or list of objects. |

## Example

```ts
import {
  TariffDimensionTypeEnum,
  TariffTypeEnum,
  TaxIncludedEnum,
  V3TariffsResponse,
} from 'vmsp-sdk';

const v3TariffsResponse: V3TariffsResponse = {
  statusCode: 1000,
  timestamp: '2016-03-13T12:52:32.123Z',
  statusMessage: 'status_message8',
  data: [
    {
      countryCode: 'country_code0',
      partyId: 'party_id2',
      id: 'id0',
      currency: 'currency0',
      taxIncluded: TaxIncludedEnum.YES,
      elements: [
        {
          priceComponents: [
            {
              type: TariffDimensionTypeEnum.CONGESTIONTIME,
              price: 107.9,
              stepSize: 52,
              vat: 186.46,
            },
            {
              type: TariffDimensionTypeEnum.CONGESTIONTIME,
              price: 107.9,
              stepSize: 52,
              vat: 186.46,
            },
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
        },
        {
          priceComponents: [
            {
              type: TariffDimensionTypeEnum.CONGESTIONTIME,
              price: 107.9,
              stepSize: 52,
              vat: 186.46,
            },
            {
              type: TariffDimensionTypeEnum.CONGESTIONTIME,
              price: 107.9,
              stepSize: 52,
              vat: 186.46,
            },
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
        },
        {
          priceComponents: [
            {
              type: TariffDimensionTypeEnum.CONGESTIONTIME,
              price: 107.9,
              stepSize: 52,
              vat: 186.46,
            },
            {
              type: TariffDimensionTypeEnum.CONGESTIONTIME,
              price: 107.9,
              stepSize: 52,
              vat: 186.46,
            },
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
      type: TariffTypeEnum.ADHOCPAYMENT,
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
      tariffAltUrl: 'tariff_alt_url6',
      minPrice: {
        beforeTaxes: 101.04,
        afterTaxes: 247.66,
      },
      maxPrice: {
        beforeTaxes: 63.46,
        afterTaxes: 210.08,
      },
    },
    {
      countryCode: 'country_code0',
      partyId: 'party_id2',
      id: 'id0',
      currency: 'currency0',
      taxIncluded: TaxIncludedEnum.YES,
      elements: [
        {
          priceComponents: [
            {
              type: TariffDimensionTypeEnum.CONGESTIONTIME,
              price: 107.9,
              stepSize: 52,
              vat: 186.46,
            },
            {
              type: TariffDimensionTypeEnum.CONGESTIONTIME,
              price: 107.9,
              stepSize: 52,
              vat: 186.46,
            },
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
        },
        {
          priceComponents: [
            {
              type: TariffDimensionTypeEnum.CONGESTIONTIME,
              price: 107.9,
              stepSize: 52,
              vat: 186.46,
            },
            {
              type: TariffDimensionTypeEnum.CONGESTIONTIME,
              price: 107.9,
              stepSize: 52,
              vat: 186.46,
            },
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
        },
        {
          priceComponents: [
            {
              type: TariffDimensionTypeEnum.CONGESTIONTIME,
              price: 107.9,
              stepSize: 52,
              vat: 186.46,
            },
            {
              type: TariffDimensionTypeEnum.CONGESTIONTIME,
              price: 107.9,
              stepSize: 52,
              vat: 186.46,
            },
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
      type: TariffTypeEnum.ADHOCPAYMENT,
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
      tariffAltUrl: 'tariff_alt_url6',
      minPrice: {
        beforeTaxes: 101.04,
        afterTaxes: 247.66,
      },
      maxPrice: {
        beforeTaxes: 63.46,
        afterTaxes: 210.08,
      },
    },
    {
      countryCode: 'country_code0',
      partyId: 'party_id2',
      id: 'id0',
      currency: 'currency0',
      taxIncluded: TaxIncludedEnum.YES,
      elements: [
        {
          priceComponents: [
            {
              type: TariffDimensionTypeEnum.CONGESTIONTIME,
              price: 107.9,
              stepSize: 52,
              vat: 186.46,
            },
            {
              type: TariffDimensionTypeEnum.CONGESTIONTIME,
              price: 107.9,
              stepSize: 52,
              vat: 186.46,
            },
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
        },
        {
          priceComponents: [
            {
              type: TariffDimensionTypeEnum.CONGESTIONTIME,
              price: 107.9,
              stepSize: 52,
              vat: 186.46,
            },
            {
              type: TariffDimensionTypeEnum.CONGESTIONTIME,
              price: 107.9,
              stepSize: 52,
              vat: 186.46,
            },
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
        },
        {
          priceComponents: [
            {
              type: TariffDimensionTypeEnum.CONGESTIONTIME,
              price: 107.9,
              stepSize: 52,
              vat: 186.46,
            },
            {
              type: TariffDimensionTypeEnum.CONGESTIONTIME,
              price: 107.9,
              stepSize: 52,
              vat: 186.46,
            },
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
      type: TariffTypeEnum.ADHOCPAYMENT,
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
      tariffAltUrl: 'tariff_alt_url6',
      minPrice: {
        beforeTaxes: 101.04,
        afterTaxes: 247.66,
      },
      maxPrice: {
        beforeTaxes: 63.46,
        afterTaxes: 210.08,
      },
    }
  ],
};
```

