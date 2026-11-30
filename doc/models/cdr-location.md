
# Cdr Location

The CdrLocation class contains only the relevant information from the Location object
that is needed in a CDR.

## Structure

`CdrLocation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Required | Uniquely identifies the location within the CPO's platform (and suboperator platforms). This field can never be changed, modified or renamed.<br><br>**Constraints**: *Maximum Length*: `64` |
| `name` | `string \| undefined` | Optional | Display name of the location.<br><br>**Constraints**: *Maximum Length*: `255` |
| `address` | `string` | Required | Street/block name and house number if available.<br><br>**Constraints**: *Maximum Length*: `45` |
| `city` | `string` | Required | City or town.<br><br>**Constraints**: *Maximum Length*: `45` |
| `postalCode` | `string \| undefined` | Optional | Postal code of the location, may only be omitted when the location has no postal code.<br><br>**Constraints**: *Maximum Length*: `10` |
| `state` | `string \| undefined` | Optional | State or province of the location, only to be used when relevant.<br><br>**Constraints**: *Maximum Length*: `20` |
| `country` | `string` | Required | ISO 3166-1 alpha-3 code for the country of this location.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `coordinates` | [`GeoLocation`](../../doc/models/geo-location.md) | Required | This class defines the geo location of the Charge Point. The geodetic system to be used is WGS 84.<br>Five decimal places is seen as a minimum for GPS coordinates as this gives approximately 1 meter precision.<br>More is always better. Seven decimal places gives approximately 1cm precision. |
| `evseUid` | `string` | Required | Uniquely identifies the EVSE within the CPO's platform (and suboperator platforms).<br>Allowed to be set to '#NA' when this CDR is created for a reservation that never<br>resulted in a charging session.<br><br>**Constraints**: *Maximum Length*: `36` |
| `evseId` | `string` | Required | Compliant with the following specification for EVSE ID: "E-mobility ID-codes: the purpose<br>of IDs, ID usage and ID format" (https://evroaming.org/contract-evse-ids/). Allowed to be<br>set to '#NA' when this CDR is created for a reservation that never resulted in a charging<br>session.<br><br>**Constraints**: *Maximum Length*: `48` |
| `connectorId` | `string` | Required | Identifier of the connector within the EVSE. Allowed to be set to '#NA' when this CDR<br>is created for a reservation that never resulted in a charging session.<br><br>**Constraints**: *Maximum Length*: `36` |
| `connectorStandard` | [`ConnectorTypeEnum`](../../doc/models/connector-type-enum.md) | Required | The socket or plug standard of the charging point. |
| `connectorFormat` | [`ConnectorFormatEnum`](../../doc/models/connector-format-enum.md) | Required | The format of the connector, whether it is a socket or a plug. |
| `connectorPowerType` | [`PowerTypeEnum`](../../doc/models/power-type-enum.md) | Required | The type of power at the connector. |

## Example

```ts
import {
  CdrLocation,
  ConnectorFormatEnum,
  ConnectorTypeEnum,
  PowerTypeEnum,
} from 'vmsp-sdk';

const cdrLocation: CdrLocation = {
  id: 'id4',
  address: 'address0',
  city: 'city6',
  country: 'country8',
  coordinates: {
    latitude: '50.770774',
    longitude: '-126.104965',
  },
  evseUid: 'evse_uid2',
  evseId: 'evse_id6',
  connectorId: 'connector_id0',
  connectorStandard: ConnectorTypeEnum.DOMESTICK,
  connectorFormat: ConnectorFormatEnum.SOCKET,
  connectorPowerType: PowerTypeEnum.AC1PHASE,
  name: 'name4',
  postalCode: 'postal_code6',
  state: 'state0',
};
```

