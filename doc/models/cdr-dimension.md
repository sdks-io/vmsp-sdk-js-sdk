
# Cdr Dimension

A dimension value for a charging period.

## Structure

`CdrDimension`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`CdrDimensionTypeEnum`](../../doc/models/cdr-dimension-type-enum.md) | Required | Defines the type of a CDR dimension. Some of these values are not useful for CDRs,<br>and SHALL therefore only be used in Sessions (marked as Session Only). |
| `volume` | `number` | Required | Volume of the dimension consumed, measured according to the dimension type. |

## Example

```ts
import { CdrDimension, CdrDimensionTypeEnum } from 'vmsp-sdk';

const cdrDimension: CdrDimension = {
  type: CdrDimensionTypeEnum.ENERGY,
  volume: 237.18,
};
```

