
# Location

The Location object describes the location and its properties where a group of EVSEs
that belong together are installed. Typically, the Location object is the exact location
of the group of EVSEs, but it can also be the entrance of a parking garage which contains
these EVSEs. The exact way to reach each EVSE can be further specified by its own properties.

## Structure

`Location`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chargingAccessibility` | `string \| undefined` | Optional | Site accessibility by vehicle or program. This field is specific for Tesla chargers. |
| `countryCode` | `string` | Required | ISO-3166 alpha-2 country code of the CPO that 'owns' this Location.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` |
| `partyId` | `string` | Required | ID of the CPO that 'owns' this Location (following the ISO-15118 standard).<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `id` | `string` | Required | Uniquely identifies the location within the CPOs platform (and suboperator platforms). This field can never be changed, modified or renamed.<br><br>**Constraints**: *Maximum Length*: `64` |
| `publish` | `boolean` | Required | Defines if a Location may be published on a website or app etc.<br>When the same location has EVSEs that may be published and may not be published,<br>two 'Locations' should be created. |
| `name` | `string \| undefined` | Optional | Display name of the location.<br><br>**Constraints**: *Maximum Length*: `255` |
| `address` | `string` | Required | Street/block name and house number if available.<br><br>**Constraints**: *Maximum Length*: `45` |
| `city` | `string` | Required | City or town.<br><br>**Constraints**: *Maximum Length*: `45` |
| `postalCode` | `string \| undefined` | Optional | Postal code of the location, may only be omitted when the location has no postal code.<br><br>**Constraints**: *Maximum Length*: `10` |
| `state` | `string \| undefined` | Optional | State or province of the location, only to be used when relevant.<br><br>**Constraints**: *Maximum Length*: `20` |
| `province` | `string \| undefined` | Optional | Province of the location, only to be used when relevant.<br><br>**Constraints**: *Maximum Length*: `100` |
| `country` | `string` | Required | ISO 3166-1 alpha-3 code for the country of this location.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `coordinates` | [`GeoLocation`](../../doc/models/geo-location.md) | Required | This class defines the geo location of the Charge Point. The geodetic system to be used is WGS 84.<br>Five decimal places is seen as a minimum for GPS coordinates as this gives approximately 1 meter precision.<br>More is always better. Seven decimal places gives approximately 1cm precision. |
| `relatedLocations` | [`AdditionalGeoLocation[] \| undefined`](../../doc/models/additional-geo-location.md) | Optional | Geographical location of related points relevant to the user. |
| `parkingType` | [`ParkingTypeEnum \| undefined`](../../doc/models/parking-type-enum.md) | Optional | Reflects the general type of the charge point's location. May be used for user information. |
| `evses` | [`EVSE[] \| undefined`](../../doc/models/evse.md) | Optional | List of EVSEs that belong to this Location. |
| `helpPhone` | `string \| undefined` | Optional | Phone number for help or support at the location. New in OCPI 2.3.0.<br><br>**Constraints**: *Maximum Length*: `25` |
| `directions` | [`DisplayText[] \| undefined`](../../doc/models/display-text.md) | Optional | Human-readable directions on how to reach the location. |
| `operator` | [`BusinessDetails \| undefined`](../../doc/models/business-details.md) | Optional | Business details of an operator, suboperator, or owner. |
| `suboperator` | [`BusinessDetails \| undefined`](../../doc/models/business-details.md) | Optional | Business details of an operator, suboperator, or owner. |
| `owner` | [`BusinessDetails \| undefined`](../../doc/models/business-details.md) | Optional | Business details of an operator, suboperator, or owner. |
| `facilities` | [`FacilityEnum[] \| undefined`](../../doc/models/facility-enum.md) | Optional | Optional list of facilities this charging location directly belongs to. |
| `timeZone` | `string` | Required | One of IANA tzdata's TZ-values representing the time zone of the location. Examples "Europe/Oslo", "Europe/Zurich".<br><br>**Constraints**: *Maximum Length*: `255` |
| `openingTimes` | [`Hours \| undefined`](../../doc/models/hours.md) | Optional | Opening and access hours of the location. |
| `chargingWhenClosed` | `boolean \| undefined` | Optional | Indicates if the EVSEs are still charging outside the opening hours of the location. Default is true. |
| `images` | [`Image[] \| undefined`](../../doc/models/image.md) | Optional | Links to images related to the location such as photos or logos. |
| `lastUpdated` | `string` | Required | Timestamp when this Location or one of its EVSEs or Connectors were last updated (or created). |

## Example

```ts
import { Location } from 'vmsp-sdk';

const location: Location = {
  countryCode: 'country_code4',
  partyId: 'party_id6',
  id: 'id4',
  publish: false,
  address: 'address0',
  city: 'city6',
  country: 'country8',
  coordinates: {
    latitude: '50.770774',
    longitude: '-126.104965',
  },
  timeZone: 'time_zone6',
  lastUpdated: '2016-03-13T12:52:32.123Z',
  chargingAccessibility: 'charging_accessibility4',
  name: 'name4',
  postalCode: 'postal_code6',
  state: 'state0',
  province: 'province2',
};
```

