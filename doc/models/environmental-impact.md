
# Environmental Impact

Amount of waste produced/emitted per kWh.

## Structure

`EnvironmentalImpact`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `category` | [`EnvironmentalImpactCategoryEnum`](../../doc/models/environmental-impact-category-enum.md) | Required | Categories of environmental impact values. |
| `amount` | `number` | Required | Amount of this portion in g/kWh. |

## Example

```ts
import {
  EnvironmentalImpact,
  EnvironmentalImpactCategoryEnum,
} from 'vmsp-sdk';

const environmentalImpact: EnvironmentalImpact = {
  category: EnvironmentalImpactCategoryEnum.NUCLEARWASTE,
  amount: 4.6,
};
```

