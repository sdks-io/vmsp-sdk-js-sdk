
# V3 Cdrs Response

## Structure

`V3CdrsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `statusCode` | `number` | Required | OCPI status code, 1000 for success. |
| `statusMessage` | `string \| undefined` | Optional | An optional status message which may help when debugging. |
| `timestamp` | `string` | Required | The time this message was generated. |
| `data` | [`CDR[] \| undefined`](../../doc/models/cdr.md) | Optional | Response data object or list of objects. |

## Example

```ts
import {
  AuthMethodEnum,
  CdrDimensionTypeEnum,
  ConnectorFormatEnum,
  ConnectorTypeEnum,
  PowerTypeEnum,
  TariffDimensionTypeEnum,
  TariffTypeEnum,
  TaxIncludedEnum,
  TokenTypeEnum,
  V3CdrsResponse,
} from 'vmsp-sdk';

const v3CdrsResponse: V3CdrsResponse = {
  statusCode: 1000,
  timestamp: '2016-03-13T12:52:32.123Z',
  statusMessage: 'status_message0',
  data: [
    {
      countryCode: 'country_code0',
      partyId: 'party_id2',
      id: 'id0',
      startDateTime: '2016-03-13T12:52:32.123Z',
      endDateTime: '2016-03-13T12:52:32.123Z',
      cdrToken: {
        countryCode: 'country_code8',
        partyId: 'party_id4',
        type: TokenTypeEnum.OTHER,
        contractId: 'contract_id0',
      },
      authMethod: AuthMethodEnum.WHITELIST,
      cdrLocation: {
        id: 'id4',
        address: 'address0',
        city: 'city4',
        country: 'country8',
        coordinates: {
          latitude: 'latitude4',
          longitude: 'longitude4',
        },
        evseUid: 'evse_uid2',
        evseId: 'evse_id6',
        connectorId: 'connector_id0',
        connectorStandard: ConnectorTypeEnum.DOMESTICE,
        connectorFormat: ConnectorFormatEnum.SOCKET,
        connectorPowerType: PowerTypeEnum.AC1PHASE,
        name: 'name4',
        postalCode: 'postal_code6',
        state: 'state0',
      },
      currency: 'currency0',
      chargingPeriods: [
        {
          startDateTime: '2016-03-13T12:52:32.123Z',
          dimensions: [
            {
              type: CdrDimensionTypeEnum.MAXPOWER,
              volume: 148.9,
            },
            {
              type: CdrDimensionTypeEnum.MAXPOWER,
              volume: 148.9,
            }
          ],
          tariffId: 'tariff_id2',
        },
        {
          startDateTime: '2016-03-13T12:52:32.123Z',
          dimensions: [
            {
              type: CdrDimensionTypeEnum.MAXPOWER,
              volume: 148.9,
            },
            {
              type: CdrDimensionTypeEnum.MAXPOWER,
              volume: 148.9,
            }
          ],
          tariffId: 'tariff_id2',
        },
        {
          startDateTime: '2016-03-13T12:52:32.123Z',
          dimensions: [
            {
              type: CdrDimensionTypeEnum.MAXPOWER,
              volume: 148.9,
            },
            {
              type: CdrDimensionTypeEnum.MAXPOWER,
              volume: 148.9,
            }
          ],
          tariffId: 'tariff_id2',
        }
      ],
      totalCost: {
        beforeTaxes: 40.94,
        taxes: [
          {
            name: 'name0',
            amount: 37.12,
            accountNumber: 'account_number0',
            percentage: 98.08,
          }
        ],
      },
      totalEnergy: 172.9,
      totalTime: 148.82,
      lastUpdated: '2016-03-13T12:52:32.123Z',
      sessionId: 'session_id2',
      bookingId: 'booking_id4',
      authorizationReference: 'authorization_reference0',
      meterId: 'meter_id2',
      tariffs: [
        {
          countryCode: 'country_code8',
          partyId: 'party_id0',
          id: 'id8',
          currency: 'currency8',
          taxIncluded: TaxIncludedEnum.NO,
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
            }
          ],
          lastUpdated: '2016-03-13T12:52:32.123Z',
          type: TariffTypeEnum.PROFILEFAST,
          tariffAltText: [
            {
              language: 'language6',
              text: 'text4',
            }
          ],
          tariffAltUrl: 'tariff_alt_url4',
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
          countryCode: 'country_code8',
          partyId: 'party_id0',
          id: 'id8',
          currency: 'currency8',
          taxIncluded: TaxIncludedEnum.NO,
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
            }
          ],
          lastUpdated: '2016-03-13T12:52:32.123Z',
          type: TariffTypeEnum.PROFILEFAST,
          tariffAltText: [
            {
              language: 'language6',
              text: 'text4',
            }
          ],
          tariffAltUrl: 'tariff_alt_url4',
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
          countryCode: 'country_code8',
          partyId: 'party_id0',
          id: 'id8',
          currency: 'currency8',
          taxIncluded: TaxIncludedEnum.NO,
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
            }
          ],
          lastUpdated: '2016-03-13T12:52:32.123Z',
          type: TariffTypeEnum.PROFILEFAST,
          tariffAltText: [
            {
              language: 'language6',
              text: 'text4',
            }
          ],
          tariffAltUrl: 'tariff_alt_url4',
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
    }
  ],
};
```

