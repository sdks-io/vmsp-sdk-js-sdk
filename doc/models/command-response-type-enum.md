
# Command Response Type Enum

Response to the command request from the eMSP to the CPO.

## Enumeration

`CommandResponseTypeEnum`

## Fields

| Name |
|  --- |
| `NOTSUPPORTED` |
| `REJECTED` |
| `ACCEPTED` |
| `UNKNOWNSESSION` |

## Example

```ts
import { CommandResponseTypeEnum } from 'vmsp-sdk';

const commandResponseType = CommandResponseTypeEnum.ACCEPTED;
```

