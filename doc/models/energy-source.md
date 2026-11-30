
# Energy Source

Key-value pairs (enum + percentage) of energy sources. All given values of all categories should add up to 100 percent.

## Structure

`EnergySource`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `source` | [`EnergySourceCategoryEnum`](../../doc/models/energy-source-category-enum.md) | Required | Categories of energy sources. |
| `percentage` | `number` | Required | Percentage of this source (0-100) in the mix. |

## Example

```ts
import { EnergySource, EnergySourceCategoryEnum } from 'vmsp-sdk';

const energySource: EnergySource = {
  source: EnergySourceCategoryEnum.WIND,
  percentage: 222.64,
};
```

