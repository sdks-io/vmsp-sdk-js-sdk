
# Energy Mix

This type is used to specify the energy mix and environmental impact of the supplied energy at a location or in a tariff.

## Structure

`EnergyMix`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `isGreenEnergy` | `boolean` | Required | True if 100% from regenerative sources. (CO2 and nuclear waste is zero) |
| `energySources` | [`EnergySource[] \| undefined`](../../doc/models/energy-source.md) | Optional | Key-value pairs (enum + percentage) of energy sources of this location's tariff. |
| `environImpact` | [`EnvironmentalImpact[] \| undefined`](../../doc/models/environmental-impact.md) | Optional | Key-value pairs (enum + percentage) of nuclear waste and CO2 exhaust of this location's tariff. |
| `supplierName` | `string \| undefined` | Optional | Name of the energy supplier, delivering the energy for this location or tariff.<br><br>**Constraints**: *Maximum Length*: `64` |
| `energyProductName` | `string \| undefined` | Optional | Name of the energy supplier's product/tariff plan used at this location.<br><br>**Constraints**: *Maximum Length*: `64` |

## Example

```ts
import {
  EnergyMix,
  EnergySourceCategoryEnum,
  EnvironmentalImpactCategoryEnum,
} from 'vmsp-sdk';

const energyMix: EnergyMix = {
  isGreenEnergy: false,
  energySources: [
    {
      source: EnergySourceCategoryEnum.COAL,
      percentage: 123.6,
    },
    {
      source: EnergySourceCategoryEnum.COAL,
      percentage: 123.6,
    }
  ],
  environImpact: [
    {
      category: EnvironmentalImpactCategoryEnum.NUCLEARWASTE,
      amount: 199.06,
    },
    {
      category: EnvironmentalImpactCategoryEnum.NUCLEARWASTE,
      amount: 199.06,
    }
  ],
  supplierName: 'supplier_name4',
  energyProductName: 'energy_product_name8',
};
```

