
# V3 Commands STOPSESSION Response

## Structure

`V3CommandsSTOPSESSIONResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `statusCode` | `number` | Required | OCPI status code, 1000 for success. |
| `statusMessage` | `string \| undefined` | Optional | An optional status message which may help when debugging. |
| `timestamp` | `string` | Required | The time this message was generated. |
| `data` | [`CommandResponse1 \| undefined`](../../doc/models/command-response-1.md) | Optional | Response data object or list of objects. |

## Example

```ts
import {
  CommandResponseTypeEnum,
  V3CommandsSTOPSESSIONResponse,
} from 'vmsp-sdk';

const v3CommandsSTOPSESSIONResponse: V3CommandsSTOPSESSIONResponse = {
  statusCode: 1000,
  timestamp: '2016-03-13T12:52:32.123Z',
  statusMessage: 'status_message6',
  data: {
    result: CommandResponseTypeEnum.ACCEPTED,
    timeout: 58,
    message: [
      {
        language: 'language2',
        text: 'text0',
      },
      {
        language: 'language2',
        text: 'text0',
      },
      {
        language: 'language2',
        text: 'text0',
      }
    ],
  },
};
```

