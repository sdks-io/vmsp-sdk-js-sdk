
# Cdr Dimension Type Enum

Defines the type of a CDR dimension. Some of these values are not useful for CDRs,
and SHALL therefore only be used in Sessions (marked as Session Only).

## Enumeration

`CdrDimensionTypeEnum`

## Fields

| Name |
|  --- |
| `CURRENT` |
| `ENERGY` |
| `ENERGYEXPORT` |
| `ENERGYIMPORT` |
| `MAXCURRENT` |
| `MINCURRENT` |
| `MAXPOWER` |
| `MINPOWER` |
| `PARKINGTIME` |
| `POWER` |
| `RESERVATIONTIME` |
| `RESERVATIONEXPIRES` |
| `RESERVATIONOVERTIME` |
| `STATEOFCHARGE` |
| `TIME` |
| `MIN` |
| `MAX` |

## Example

```ts
import { CdrDimensionTypeEnum } from 'vmsp-sdk';

const cdrDimensionType = CdrDimensionTypeEnum.STATEOFCHARGE;
```

