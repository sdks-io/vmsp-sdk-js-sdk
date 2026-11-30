
# Status Enum

The status of an EVSE.

## Enumeration

`StatusEnum`

## Fields

| Name |
|  --- |
| `AVAILABLE` |
| `BLOCKED` |
| `CHARGING` |
| `INOPERATIVE` |
| `OUTOFORDER` |
| `PLANNED` |
| `REMOVED` |
| `RESERVED` |
| `UNKNOWN` |

## Example

```ts
import { StatusEnum } from 'vmsp-sdk';

const status = StatusEnum.UNKNOWN;
```

