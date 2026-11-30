
# Business Details

Business details of an operator, suboperator, or owner.

## Structure

`BusinessDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | Name of the operator.<br><br>**Constraints**: *Maximum Length*: `100` |
| `website` | `string \| undefined` | Optional | Link to the operator's website. |
| `logo` | [`Image \| undefined`](../../doc/models/image.md) | Optional | This class references an image related to an EVSE in terms of a file name or url.<br>Per charge point an unlimited number of images of each type is allowed.<br>Recommended are at least two images where one is a network or provider logo and the second is a station photo. |

## Example

```ts
import { BusinessDetails, ImageCategoryEnum } from 'vmsp-sdk';

const businessDetails: BusinessDetails = {
  name: 'name8',
  website: 'website4',
  logo: {
    url: 'url8',
    category: ImageCategoryEnum.OTHER,
    type: 'type6',
    thumbnail: 'thumbnail0',
    width: 88,
    height: 60,
  },
};
```

