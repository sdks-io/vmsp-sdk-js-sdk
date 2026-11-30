
# Session

The Session object describes one charging session. That doesn't mean it is required that energy
has been transferred between EV and the Charge Point. It is possible that the EV never took
energy from the Charge Point because it was instructed not to take energy by the driver.
But as the EV was connected to the Charge Point, some form of start tariff, park tariff or
reservation cost might be relevant.

## Structure

`Session`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `countryCode` | `string` | Required | ISO-3166 alpha-2 country code of the CPO that 'owns' this Session.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` |
| `partyId` | `string` | Required | ID of the CPO that 'owns' this Session (following the ISO-15118 standard).<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `id` | `string` | Required | The unique id that identifies the charging session in the CPO platform.<br><br>**Constraints**: *Maximum Length*: `36` |
| `startDateTime` | `string` | Required | The timestamp when the session became ACTIVE in the Charge Point.<br>When the session is still PENDING, this field SHALL be set to the time the Session was<br>created at the Charge Point. When a Session goes from PENDING to ACTIVE, this field SHALL<br>be updated to the moment the Session went to ACTIVE in the Charge Point. |
| `endDateTime` | `string \| undefined` | Optional | The timestamp when the session was completed/finished, charging might have finished before the session ends, for example EV is full, but parking cost also has to be paid. |
| `kwh` | `number` | Required | How many kWh were charged. |
| `cdrToken` | [`CdrToken`](../../doc/models/cdr-token.md) | Required | Token information used to start a charging session, containing all relevant information to identify the unique token. |
| `authMethod` | [`AuthMethodEnum`](../../doc/models/auth-method-enum.md) | Required | Method used for authentication. |
| `authorizationReference` | `string \| undefined` | Optional | Reference to the authorization given by the eMSP. When the eMSP provided an<br>authorization_reference in either real-time authorization, StartSession or ReserveNow,<br>this field SHALL contain the same value. When different authorization_reference values<br>have been given by the eMSP that are relevant to this Session, the last given value<br>SHALL be used here.<br><br>**Constraints**: *Maximum Length*: `36` |
| `addOnFee` | [`AddOnFee[] \| undefined`](../../doc/models/add-on-fee.md) | Optional | - |
| `locationId` | `string` | Required | Location.id of the Location object of this CPO, on which the charging session is/was happening.<br><br>**Constraints**: *Maximum Length*: `64` |
| `evseUid` | `string` | Required | EVSE.uid of the EVSE of this Location on which the charging session is/was happening. Allowed to be set to '#NA' when this session is created for a reservation, but no EVSE yet assigned to the driver.<br><br>**Constraints**: *Maximum Length*: `36` |
| `connectorId` | `string \| undefined` | Optional | Connector.id of the Connector of this Location where the charging session is/was happening. Allowed to be set to '#NA' when this session is created for a reservation, but no connector yet assigned to the driver.<br><br>**Constraints**: *Maximum Length*: `36` |
| `currency` | `string` | Required | ISO 4217 code of the currency used for this session.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `chargingPeriods` | [`ChargingPeriod[] \| undefined`](../../doc/models/charging-period.md) | Optional | An optional list of Charging Periods that can be used to calculate and verify the total cost. |
| `totalCost` | [`Price \| undefined`](../../doc/models/price.md) | Optional | Price information with tax details. |
| `status` | [`SessionStatusEnum`](../../doc/models/session-status-enum.md) | Required | Defines the state of a session. |
| `lastUpdated` | `string` | Required | Timestamp when this Session was last updated (or created). |

## Example

```ts
import {
  AddOnFeeTypeEnum,
  AuthMethodEnum,
  CdrDimensionTypeEnum,
  ChargeTypeEnum,
  Session,
  SessionStatusEnum,
  TokenTypeEnum,
} from 'vmsp-sdk';

const session: Session = {
  countryCode: 'country_code8',
  partyId: 'party_id0',
  id: 'id8',
  startDateTime: '2016-03-13T12:52:32.123Z',
  kwh: 59.2,
  cdrToken: {
    countryCode: 'country_code8',
    partyId: 'party_id4',
    type: TokenTypeEnum.OTHER,
    contractId: 'contract_id0',
  },
  authMethod: AuthMethodEnum.COMMAND,
  locationId: 'location_id2',
  evseUid: 'evse_uid8',
  currency: 'currency8',
  status: SessionStatusEnum.IDLING,
  lastUpdated: '2016-03-13T12:52:32.123Z',
  endDateTime: '2016-03-13T12:52:32.123Z',
  authorizationReference: 'authorization_reference8',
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
    }
  ],
  connectorId: 'connector_id4',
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
    }
  ],
};
```

