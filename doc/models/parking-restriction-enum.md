
# Parking Restriction Enum

This value, if provided, represents the restriction to the parking spot for different purposes.

## Enumeration

`ParkingRestrictionEnum`

## Fields

| Name |
|  --- |
| `EVONLY` |
| `PLUGGED` |
| `DISABLED` |
| `CUSTOMERS` |
| `MOTORCYCLES` |
| `EMPLOYEES` |
| `TAXIS` |
| `TENANTS` |

## Example

```ts
import { ParkingRestrictionEnum } from 'vmsp-sdk';

const parkingRestriction = ParkingRestrictionEnum.EVONLY;
```

