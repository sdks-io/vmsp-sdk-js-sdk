
# Display Text

Multi-language text with a language code and text value.

## Structure

`DisplayText`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `language` | `string` | Required | Language Code ISO 639-1.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` |
| `text` | `string` | Required | Text to be displayed to an end user. No markup, html etc. allowed.<br><br>**Constraints**: *Maximum Length*: `512` |

## Example

```ts
import { DisplayText } from 'vmsp-sdk';

const displayText: DisplayText = {
  language: 'language2',
  text: 'text0',
};
```

