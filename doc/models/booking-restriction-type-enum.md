
# Booking Restriction Type Enum

Defines if a TariffElement is applicable for booking costs.

## Enumeration

`BookingRestrictionTypeEnum`

## Fields

| Name |
|  --- |
| `BOOKING` |
| `BOOKINGEXPIRES` |
| `BOOKINGCANCELLATIONFEES` |
| `BOOKINGOVERTIME` |

## Example

```ts
import { BookingRestrictionTypeEnum } from 'vmsp-sdk';

const bookingRestrictionType = BookingRestrictionTypeEnum.BOOKINGCANCELLATIONFEES;
```

