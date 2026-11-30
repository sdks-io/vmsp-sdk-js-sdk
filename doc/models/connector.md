
# Connector

A Connector is the socket or cable and plug available for the EV to use.
A single EVSE may provide multiple Connectors but only one of them can be in use at the same time.
A Connector always belongs to an EVSE object.

## Structure

`Connector`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Required | Identifier of the Connector within the EVSE. Two Connectors may have the same id as long as they do not belong to the same EVSE object.<br><br>**Constraints**: *Maximum Length*: `36` |
| `standard` | [`ConnectorTypeEnum`](../../doc/models/connector-type-enum.md) | Required | The socket or plug standard of the charging point. |
| `format` | [`ConnectorFormatEnum`](../../doc/models/connector-format-enum.md) | Required | The format of the connector, whether it is a socket or a plug. |
| `powerType` | [`PowerTypeEnum`](../../doc/models/power-type-enum.md) | Required | The type of power at the connector. |
| `maxVoltage` | `number` | Required | Maximum voltage of the connector (line to neutral for AC_3_PHASE), in volt [V]. For example DC Chargers might vary the voltage during charging when battery almost full. |
| `maxAmperage` | `number` | Required | Maximum amperage of the connector, in ampere [A]. |
| `maxElectricPower` | `number \| undefined` | Optional | Maximum electric power that can be delivered by this connector, in Watts (W).<br>When the maximum electric power is lower than the calculated value from voltage and amperage,<br>this value should be set. |
| `tariffIds` | `string[] \| undefined` | Optional | Identifiers of the currently valid charging tariffs.<br>Multiple tariffs are possible, but only one of each Tariff.type can be active at the same time.<br>Tariffs with the same type are only allowed if they are not active at the same time:<br>start_date_time and end_date_time period not overlapping.<br>For a "free of charge" tariff, this field should be set and point to a defined<br>"free of charge" tariff.<br><br>**Constraints**: *Maximum Length*: `64` |
| `tariffId` | `string \| undefined` | Optional | Main tariff of the CPO. Shared for backwards compatibility, but deprecated in favor of tariff_ids.<br><br>**Constraints**: *Maximum Length*: `64` |
| `termsAndConditions` | `string \| undefined` | Optional | URL to the operator's terms and conditions. |
| `lastUpdated` | `string` | Required | Timestamp when this Connector was last updated (or created). |

## Example

```ts
import {
  Connector,
  ConnectorFormatEnum,
  ConnectorTypeEnum,
  PowerTypeEnum,
} from 'vmsp-sdk';

const connector: Connector = {
  id: 'id6',
  standard: ConnectorTypeEnum.NEMA1030,
  format: ConnectorFormatEnum.SOCKET,
  powerType: PowerTypeEnum.DC,
  maxVoltage: 216,
  maxAmperage: 82,
  lastUpdated: '2016-03-13T12:52:32.123Z',
  maxElectricPower: 98,
  tariffIds: [
    'tariff_ids5'
  ],
  tariffId: 'tariff_id6',
  termsAndConditions: 'terms_and_conditions0',
};
```

