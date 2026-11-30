
# OCPI Response Error

OCPI Response envelope wrapping all successful responses.

## Structure

`OCPIResponseError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `statusCode` | `number` | Required | OCPI status code, 1000 for success. |
| `statusMessage` | `string \| undefined` | Optional | An optional status message which may help when debugging. |
| `timestamp` | `string` | Required | The time this message was generated. |
| `data` | `unknown \| undefined` | Optional | Response data object or list of objects. |

## Example

```ts
try {
  // make the API call
} catch (error) {
  if (error instanceof OCPIResponseError) {
    console.log(error.result);
  }
}
```

