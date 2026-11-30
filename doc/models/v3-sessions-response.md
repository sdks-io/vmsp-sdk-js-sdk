
# V3 Sessions Response

## Structure

`V3SessionsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `statusCode` | `number` | Required | OCPI status code, 1000 for success. |
| `statusMessage` | `string \| undefined` | Optional | An optional status message which may help when debugging. |
| `timestamp` | `string` | Required | The time this message was generated. |
| `data` | [`Session[] \| undefined`](../../doc/models/session.md) | Optional | Response data object or list of objects. |

## Example

```ts
import {
  AddOnFeeTypeEnum,
  AuthMethodEnum,
  CdrDimensionTypeEnum,
  ChargeTypeEnum,
  SessionStatusEnum,
  TokenTypeEnum,
  V3SessionsResponse,
} from 'vmsp-sdk';

const v3SessionsResponse: V3SessionsResponse = {
  statusCode: 1000,
  timestamp: '2016-03-13T12:52:32.123Z',
  statusMessage: 'status_message6',
  data: [
    {
      countryCode: 'country_code0',
      partyId: 'party_id2',
      id: 'id0',
      startDateTime: '2016-03-13T12:52:32.123Z',
      kwh: 82.52,
      cdrToken: {
        countryCode: 'country_code8',
        partyId: 'party_id4',
        type: TokenTypeEnum.OTHER,
        contractId: 'contract_id0',
      },
      authMethod: AuthMethodEnum.WHITELIST,
      locationId: 'location_id4',
      evseUid: 'evse_uid4',
      currency: 'currency0',
      status: SessionStatusEnum.IDLING,
      lastUpdated: '2016-03-13T12:52:32.123Z',
      endDateTime: '2016-03-13T12:52:32.123Z',
      authorizationReference: 'authorization_reference0',
      addOnFee: [
        {
          name: ChargeTypeEnum.TAX,
          description: 'description6',
          amount: 251.98,
          feeCharged: 35.08,
          type: AddOnFeeTypeEnum.HOURLY,
        },
        {
          name: ChargeTypeEnum.TAX,
          description: 'description6',
          amount: 251.98,
          feeCharged: 35.08,
          type: AddOnFeeTypeEnum.HOURLY,
        },
        {
          name: ChargeTypeEnum.TAX,
          description: 'description6',
          amount: 251.98,
          feeCharged: 35.08,
          type: AddOnFeeTypeEnum.HOURLY,
        }
      ],
      connectorId: 'connector_id6',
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
    },
    {
      countryCode: 'country_code0',
      partyId: 'party_id2',
      id: 'id0',
      startDateTime: '2016-03-13T12:52:32.123Z',
      kwh: 82.52,
      cdrToken: {
        countryCode: 'country_code8',
        partyId: 'party_id4',
        type: TokenTypeEnum.OTHER,
        contractId: 'contract_id0',
      },
      authMethod: AuthMethodEnum.WHITELIST,
      locationId: 'location_id4',
      evseUid: 'evse_uid4',
      currency: 'currency0',
      status: SessionStatusEnum.IDLING,
      lastUpdated: '2016-03-13T12:52:32.123Z',
      endDateTime: '2016-03-13T12:52:32.123Z',
      authorizationReference: 'authorization_reference0',
      addOnFee: [
        {
          name: ChargeTypeEnum.TAX,
          description: 'description6',
          amount: 251.98,
          feeCharged: 35.08,
          type: AddOnFeeTypeEnum.HOURLY,
        },
        {
          name: ChargeTypeEnum.TAX,
          description: 'description6',
          amount: 251.98,
          feeCharged: 35.08,
          type: AddOnFeeTypeEnum.HOURLY,
        },
        {
          name: ChargeTypeEnum.TAX,
          description: 'description6',
          amount: 251.98,
          feeCharged: 35.08,
          type: AddOnFeeTypeEnum.HOURLY,
        }
      ],
      connectorId: 'connector_id6',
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
    }
  ],
};
```

