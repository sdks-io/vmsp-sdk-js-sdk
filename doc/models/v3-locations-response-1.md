
# V3 Locations Response 1

## Structure

`V3LocationsResponse1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `statusCode` | `number` | Required | OCPI status code, 1000 for success. |
| `statusMessage` | `string \| undefined` | Optional | An optional status message which may help when debugging. |
| `timestamp` | `string` | Required | The time this message was generated. |
| `data` | [`Location1 \| undefined`](../../doc/models/location-1.md) | Optional | Response data object or list of objects. |

## Example

```ts
import { V3LocationsResponse1 } from 'vmsp-sdk';

const v3LocationsResponse1: V3LocationsResponse1 = {
  statusCode: 1000,
  timestamp: '2016-03-13T12:52:32.123Z',
  statusMessage: 'status_message0',
  data: {
    countryCode: 'country_code0',
    partyId: 'party_id2',
    id: 'id0',
    publish: false,
    address: 'address6',
    city: 'city0',
    country: 'country4',
    coordinates: {
      latitude: 'latitude4',
      longitude: 'longitude4',
    },
    timeZone: 'time_zone2',
    lastUpdated: '2016-03-13T12:52:32.123Z',
    chargingAccessibility: 'charging_accessibility0',
    name: 'name0',
    postalCode: 'postal_code2',
    state: 'state6',
    province: 'province4',
  },
};
```

