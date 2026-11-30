
# Session Status Enum

Defines the state of a session.

## Enumeration

`SessionStatusEnum`

## Fields

| Name |
|  --- |
| `ACTIVE` |
| `COMPLETED` |
| `INVALID` |
| `PENDING` |
| `RESERVATION` |
| `CONGESTED` |
| `IDLING` |
| `UNKNOWN` |

## Example

```ts
import { SessionStatusEnum } from 'vmsp-sdk';

const sessionStatus = SessionStatusEnum.INVALID;
```

