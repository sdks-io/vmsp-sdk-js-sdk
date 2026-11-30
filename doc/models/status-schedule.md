
# Status Schedule

This type is used to schedule status periods in the future. The eMSP can provide this information to the EV user for trip planning purposes. A period MAY have no end.

## Structure

`StatusSchedule`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `periodBegin` | `string` | Required | Begin of the scheduled period. |
| `periodEnd` | `string \| undefined` | Optional | End of the scheduled period, if known. |
| `status` | [`StatusEnum`](../../doc/models/status-enum.md) | Required | The status of an EVSE. |

## Example

```ts
import { StatusEnum, StatusSchedule } from 'vmsp-sdk';

const statusSchedule: StatusSchedule = {
  periodBegin: '2016-03-13T12:52:32.123Z',
  status: StatusEnum.RESERVED,
  periodEnd: '2016-03-13T12:52:32.123Z',
};
```

