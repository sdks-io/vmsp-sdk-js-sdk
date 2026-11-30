
# Hours

Opening and access hours of the location.

## Structure

`Hours`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `twentyfourseven` | `boolean` | Required | True to represent 24 hours a day and 7 days a week, except the given exceptions. |
| `regularHours` | [`RegularHours[] \| undefined`](../../doc/models/regular-hours.md) | Optional | Regular hours, weekday-based. Only to be used if twentyfourseven=false, then this field needs to contain at least one RegularHours object. |
| `exceptionalOpenings` | [`ExceptionalPeriod[] \| undefined`](../../doc/models/exceptional-period.md) | Optional | Exceptions for specified calendar dates, time-range based. Periods the station is operating/accessible. Additional to regular_hours. May overlap regular rules. |
| `exceptionalClosings` | [`ExceptionalPeriod[] \| undefined`](../../doc/models/exceptional-period.md) | Optional | Exceptions for specified calendar dates, time-range based. Periods the station is not operating/accessible. Overwriting regular_hours and exceptional_openings. |

## Example

```ts
import { Hours } from 'vmsp-sdk';

const hours: Hours = {
  twentyfourseven: false,
  regularHours: [
    {
      weekday: 7,
      periodBegin: 'period_begin4',
      periodEnd: 'period_end4',
    },
    {
      weekday: 7,
      periodBegin: 'period_begin4',
      periodEnd: 'period_end4',
    },
    {
      weekday: 7,
      periodBegin: 'period_begin4',
      periodEnd: 'period_end4',
    }
  ],
  exceptionalOpenings: [
    {
      periodBegin: '2016-03-13T12:52:32.123Z',
      periodEnd: '2016-03-13T12:52:32.123Z',
    }
  ],
  exceptionalClosings: [
    {
      periodBegin: '2016-03-13T12:52:32.123Z',
      periodEnd: '2016-03-13T12:52:32.123Z',
    },
    {
      periodBegin: '2016-03-13T12:52:32.123Z',
      periodEnd: '2016-03-13T12:52:32.123Z',
    },
    {
      periodBegin: '2016-03-13T12:52:32.123Z',
      periodEnd: '2016-03-13T12:52:32.123Z',
    }
  ],
};
```

