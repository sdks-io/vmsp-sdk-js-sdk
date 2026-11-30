
# EVSE

The EVSE object describes the part that controls the power supply to a single EV in a single session.
It always belongs to a Location object. The object only contains directions to get from the location
itself to the EVSE (i.e. floor, physical_reference or directions).
An EVSE object has a list of Connectors which can not be used simultaneously: only one connector
per EVSE can be used at the time.

## Structure

`EVSE`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uid` | `string` | Required | Uniquely identifies the EVSE within the CPOs platform (and suboperator platforms).<br>This field can never be changed, modified or renamed. This is the 'technical' identification<br>of the EVSE, not to be used as 'human readable' identification, use the field evse_id for that.<br><br>**Constraints**: *Maximum Length*: `36` |
| `evseId` | `string \| undefined` | Optional | Compliant with the following specification for EVSE ID: "E-mobility ID-codes: the purpose of IDs, ID usage and ID format" (https://evroaming.org/contract-evse-ids/).<br>Optional because: if an evse_id is to be re-used in the real world, the evse_id can be removed<br>from an EVSE object if the status is set to REMOVED.<br><br>**Constraints**: *Maximum Length*: `48` |
| `status` | [`StatusEnum`](../../doc/models/status-enum.md) | Required | The status of an EVSE. |
| `statusSchedule` | [`StatusSchedule[] \| undefined`](../../doc/models/status-schedule.md) | Optional | Indicates a planned status update of the EVSE. |
| `capabilities` | [`CapabilityEnum[] \| undefined`](../../doc/models/capability-enum.md) | Optional | List of functionalities that the EVSE is capable of. |
| `connectors` | [`Connector[]`](../../doc/models/connector.md) | Required | List of available connectors on the EVSE.<br><br>**Constraints**: *Minimum Items*: `1` |
| `floorLevel` | `string \| undefined` | Optional | Level on which the Charge Point is located (in garage buildings) in the locally displayed numbering scheme.<br><br>**Constraints**: *Maximum Length*: `4` |
| `coordinates` | [`GeoLocation \| undefined`](../../doc/models/geo-location.md) | Optional | This class defines the geo location of the Charge Point. The geodetic system to be used is WGS 84.<br>Five decimal places is seen as a minimum for GPS coordinates as this gives approximately 1 meter precision.<br>More is always better. Seven decimal places gives approximately 1cm precision. |
| `physicalReference` | `string \| undefined` | Optional | A number/string printed on the outside of the EVSE for visual identification.<br><br>**Constraints**: *Maximum Length*: `100` |
| `directions` | [`DisplayText[] \| undefined`](../../doc/models/display-text.md) | Optional | Multi-language human-readable directions when more detailed information on how to reach the EVSE from the Location is required. |
| `parkingRestrictions` | [`ParkingRestrictionEnum[] \| undefined`](../../doc/models/parking-restriction-enum.md) | Optional | All applicable restrictions on who can charge at the EVSE, apart from those related to the vehicle type. |
| `images` | [`Image[] \| undefined`](../../doc/models/image.md) | Optional | Links to images related to the EVSE such as photos or logos. |
| `lastUpdated` | `string` | Required | Timestamp when this EVSE or one of its Connectors was last updated (or created). |

## Example

```ts
import {
  CapabilityEnum,
  ConnectorFormatEnum,
  ConnectorTypeEnum,
  EVSE,
  PowerTypeEnum,
  StatusEnum,
} from 'vmsp-sdk';

const eVSE: EVSE = {
  uid: 'uid2',
  status: StatusEnum.REMOVED,
  connectors: [
    {
      id: 'id8',
      standard: ConnectorTypeEnum.DOMESTICC,
      format: ConnectorFormatEnum.SOCKET,
      powerType: PowerTypeEnum.AC2PHASE,
      maxVoltage: 152,
      maxAmperage: 18,
      lastUpdated: '2016-03-13T12:52:32.123Z',
      maxElectricPower: 34,
      tariffIds: [
        'tariff_ids7',
        'tariff_ids8',
        'tariff_ids9'
      ],
      tariffId: 'tariff_id2',
      termsAndConditions: 'terms_and_conditions2',
    }
  ],
  lastUpdated: '2016-03-13T12:52:32.123Z',
  evseId: 'evse_id4',
  statusSchedule: [
    {
      periodBegin: '2016-03-13T12:52:32.123Z',
      status: StatusEnum.RESERVED,
      periodEnd: '2016-03-13T12:52:32.123Z',
    },
    {
      periodBegin: '2016-03-13T12:52:32.123Z',
      status: StatusEnum.RESERVED,
      periodEnd: '2016-03-13T12:52:32.123Z',
    },
    {
      periodBegin: '2016-03-13T12:52:32.123Z',
      status: StatusEnum.RESERVED,
      periodEnd: '2016-03-13T12:52:32.123Z',
    }
  ],
  capabilities: [
    CapabilityEnum.DEBITCARDPAYABLE,
    CapabilityEnum.CREDITCARDPAYABLE
  ],
  floorLevel: 'floor_level6',
  coordinates: {
    latitude: 'latitude4',
    longitude: 'longitude4',
  },
};
```

