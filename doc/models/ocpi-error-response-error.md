
# OCPI Error Response Error

## Structure

`OCPIErrorResponseError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | `unknown \| undefined` | Optional | Optional additional error information.<br>Content is not strictly defined by OCPI and may be null. |
| `statusCode` | `number \| undefined` | Optional | OCPI status code.<br>Any value other than 1000 indicates an error. |
| `statusMessage` | `string \| undefined` | Optional | Human-readable description of the error. |
| `timestamp` | `string \| undefined` | Optional | Timestamp when the error occurred. |

## Example

```ts
try {
  // make the API call
} catch (error) {
  if (error instanceof OCPIErrorResponseError) {
    console.log(error.result);
  }
}
```

