
# Exceptional Period

Specifies one exceptional period for opening or access hours.

## Structure

`ExceptionalPeriod`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `periodBegin` | `string` | Required | Begin of the exception. In UTC, time_zone field of the Location can be used to convert to local time. |
| `periodEnd` | `string` | Required | End of the exception. In UTC, time_zone field of the Location can be used to convert to local time. |

## Example

```ts
import { ExceptionalPeriod } from 'vmsp-sdk';

const exceptionalPeriod: ExceptionalPeriod = {
  periodBegin: '2016-03-13T12:52:32.123Z',
  periodEnd: '2016-03-13T12:52:32.123Z',
};
```

