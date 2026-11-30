
# Command Response 1

Response data object or list of objects.

## Structure

`CommandResponse1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `result` | [`CommandResponseTypeEnum`](../../doc/models/command-response-type-enum.md) | Required | Response to the command request from the eMSP to the CPO. |
| `timeout` | `number` | Required | Timeout for this command in seconds. When the Result is not received within this timeout, the eMSP can assume that the message might never be sent. |
| `message` | [`DisplayText[] \| undefined`](../../doc/models/display-text.md) | Optional | Human-readable description of the result (if one can be provided), multiple languages can be provided. |

## Example

```ts
import { CommandResponse1, CommandResponseTypeEnum } from 'vmsp-sdk';

const commandResponse1: CommandResponse1 = {
  result: CommandResponseTypeEnum.ACCEPTED,
  timeout: 2,
  message: [
    {
      language: 'language2',
      text: 'text0',
    },
    {
      language: 'language2',
      text: 'text0',
    }
  ],
};
```

