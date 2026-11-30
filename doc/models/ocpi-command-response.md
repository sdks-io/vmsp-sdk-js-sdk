
# OCPI Command Response

## Structure

`OCPICommandResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `statusCode` | `number \| undefined` | Optional | OCPI status code, any value other than 1000 indicates an error. |

## Example

```ts
import { OCPICommandResponse } from 'vmsp-sdk';

const oCPICommandResponse: OCPICommandResponse = {
  statusCode: 2001,
};
```

