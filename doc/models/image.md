
# Image

This class references an image related to an EVSE in terms of a file name or url.
Per charge point an unlimited number of images of each type is allowed.
Recommended are at least two images where one is a network or provider logo and the second is a station photo.

## Structure

`Image`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `url` | `string` | Required | URL from where the image data can be fetched through a web browser. |
| `thumbnail` | `string \| undefined` | Optional | URL from where a thumbnail of the image can be fetched through a web browser. |
| `category` | [`ImageCategoryEnum`](../../doc/models/image-category-enum.md) | Required | The category of an image to obtain the correct usage in a user presentation. The category has to be set accordingly to the image content in order to guarantee the right usage. |
| `type` | `string` | Required | Image type like: gif, jpeg, png, svg.<br><br>**Constraints**: *Maximum Length*: `4` |
| `width` | `number \| undefined` | Optional | Width of the full scale image. |
| `height` | `number \| undefined` | Optional | Height of the full scale image. |

## Example

```ts
import { Image, ImageCategoryEnum } from 'vmsp-sdk';

const image: Image = {
  url: 'url0',
  category: ImageCategoryEnum.OPERATOR,
  type: 'type6',
  thumbnail: 'thumbnail2',
  width: 228,
  height: 120,
};
```

