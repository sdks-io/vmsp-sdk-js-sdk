
# OCPI Response

OCPI Response envelope wrapping all successful responses.

## Structure

`OCPIResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `statusCode` | `number` | Required | OCPI status code, 1000 for success. |
| `statusMessage` | `string \| undefined` | Optional | An optional status message which may help when debugging. |
| `timestamp` | `string` | Required | The time this message was generated. |
| `data` | `unknown \| undefined` | Optional | Response data object or list of objects. |

## Example

```ts
import { OCPIResponse } from 'vmsp-sdk';

const oCPIResponse: OCPIResponse = {
  statusCode: 1000,
  timestamp: '2016-03-13T12:52:32.123Z',
  statusMessage: 'status_message2',
  data: { 'key1': 'val1', 'key2': 'val2' },
};
```

