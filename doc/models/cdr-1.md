
# CDR 1

Response data object or list of objects.

## Structure

`CDR1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `countryCode` | `string` | Required | ISO-3166 alpha-2 country code of the CPO that 'owns' this CDR.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` |
| `partyId` | `string` | Required | ID of the CPO that 'owns' this CDR (following the ISO-15118 standard).<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `id` | `string` | Required | Uniquely identifies the CDR.<br><br>**Constraints**: *Maximum Length*: `64` |
| `startDateTime` | `string` | Required | Start timestamp of the charging session, or in-case of a reservation (before the start of a session) the start of the reservation. |
| `endDateTime` | `string` | Required | The timestamp when the session was completed/finished, charging might have finished before the session ends, for example EV is full, but parking cost also has to be paid. |
| `sessionId` | `string \| undefined` | Optional | Unique ID of the Session for which this CDR is sent. Is only allowed to be omitted when the CPO has not implemented the Sessions module or this CDR is the result of a reservation that never became a charging session.<br><br>**Constraints**: *Maximum Length*: `36` |
| `bookingId` | `string \| undefined` | Optional | Unique ID of the Booking for which this CDR can also be sent. Is only allowed to be omitted when the Session was reserved.<br><br>**Constraints**: *Maximum Length*: `36` |
| `cdrToken` | [`CdrToken`](../../doc/models/cdr-token.md) | Required | Token information used to start a charging session, containing all relevant information to identify the unique token. |
| `authMethod` | [`AuthMethodEnum`](../../doc/models/auth-method-enum.md) | Required | Method used for authentication. |
| `authorizationReference` | `string \| undefined` | Optional | Reference to the authorization given by the eMSP. When the eMSP provided an<br>authorization_reference in either real-time authorization, StartSession or ReserveNow,<br>this field SHALL contain the same value. When different authorization_reference values<br>have been given by the eMSP that are relevant to this Session, the last given value<br>SHALL be used here.<br><br>**Constraints**: *Maximum Length*: `36` |
| `cdrLocation` | [`CdrLocation`](../../doc/models/cdr-location.md) | Required | The CdrLocation class contains only the relevant information from the Location object<br>that is needed in a CDR. |
| `meterId` | `string \| undefined` | Optional | Identification of the Meter inside the Charge Point.<br><br>**Constraints**: *Maximum Length*: `255` |
| `currency` | `string` | Required | Currency of the CDR in ISO 4217 Code.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `tariffs` | [`Tariff[] \| undefined`](../../doc/models/tariff.md) | Optional | List of relevant Tariffs, see the Tariffs module. When relevant, a "Free of Charge"<br>tariff should also be in this list, and point to a defined "Free of Charge" Tariff. |
| `chargingPeriods` | [`ChargingPeriod[]`](../../doc/models/charging-period.md) | Required | List of Charging Periods that make up this charging session.<br><br>**Constraints**: *Minimum Items*: `1` |
| `signedData` | [`SignedData \| undefined`](../../doc/models/signed-data.md) | Optional | This class contains all the information of the signed data. Which encoding method is used,<br>if needed, the public key and a list of signed values. |
| `totalCost` | [`Price`](../../doc/models/price.md) | Required | Price information with tax details. |
| `totalFixedCost` | [`Price \| undefined`](../../doc/models/price.md) | Optional | Price information with tax details. |
| `totalEnergy` | `number` | Required | Total energy charged, in kWh. |
| `totalEnergyCost` | [`Price \| undefined`](../../doc/models/price.md) | Optional | Price information with tax details. |
| `totalTime` | `number` | Required | Total duration of the charging session (including the duration of charging and not charging), in hours. |
| `totalTimeCost` | [`Price \| undefined`](../../doc/models/price.md) | Optional | Price information with tax details. |
| `totalParkingTime` | `number \| undefined` | Optional | Total duration of the charging session where the EV was not charging (no energy was transferred between EVSE and EV), in hours. |
| `totalParkingCost` | [`Price \| undefined`](../../doc/models/price.md) | Optional | Price information with tax details. |
| `totalReservationCost` | [`Price \| undefined`](../../doc/models/price.md) | Optional | Price information with tax details. |
| `remark` | `string \| undefined` | Optional | Optional remark, can be used to provide additional human readable information to the CDR, for example reason why a transaction was stopped.<br><br>**Constraints**: *Maximum Length*: `255` |
| `addOnFee` | [`AddOnFee[] \| undefined`](../../doc/models/add-on-fee.md) | Optional | - |
| `invoiceReferenceId` | `string \| undefined` | Optional | This field can be used to reference an invoice, that will later be sent for this CDR. Making it easier to link a CDR to a given invoice. Maybe even group CDRs that will be on the same invoice.<br><br>**Constraints**: *Maximum Length*: `39` |
| `credit` | `boolean \| undefined` | Optional | When set to true, this is a Credit CDR, and the field credit_reference_id needs to be set as well. |
| `creditReferenceId` | `string \| undefined` | Optional | Is required to be set for a Credit CDR. This SHALL contain the id of the CDR for which this is a Credit CDR.<br><br>**Constraints**: *Maximum Length*: `39` |
| `homeChargingCompensation` | `boolean \| undefined` | Optional | When set to true, this CDR is for a charging session using the home charger of the EV Driver for which the energy cost needs to be financially compensated to the EV Driver. |
| `lastUpdated` | `string` | Required | Timestamp when this CDR was last updated (or created). |

## Example

```ts
import {
  AuthMethodEnum,
  CDR1,
  CdrDimensionTypeEnum,
  ConnectorFormatEnum,
  ConnectorTypeEnum,
  PowerTypeEnum,
  TariffDimensionTypeEnum,
  TariffTypeEnum,
  TaxIncludedEnum,
  TokenTypeEnum,
} from 'vmsp-sdk';

const cDR1: CDR1 = {
  countryCode: 'country_code8',
  partyId: 'party_id0',
  id: 'id8',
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
      latitude: '50.770774',
      longitude: '-126.104965',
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
  currency: 'currency8',
  chargingPeriods: [
    {
      startDateTime: '2016-03-13T12:52:32.123Z',
      dimensions: [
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
  totalEnergy: 78.68,
  totalTime: 54.6,
  lastUpdated: '2016-03-13T12:52:32.123Z',
  sessionId: 'session_id0',
  bookingId: 'booking_id2',
  authorizationReference: 'authorization_reference8',
  meterId: 'meter_id0',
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
};
```

