
# OCPI Unauthorized Response Error

## Structure

`OCPIUnauthorizedResponseError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `statusCode` | `number \| undefined` | Optional | OCPI status code. |
| `statusMessage` | `string \| undefined` | Optional | Human-readable error description. |
| `timestamp` | `string \| undefined` | Optional | - |

## Example

```ts
try {
  // make the API call
} catch (error) {
  if (error instanceof OCPIUnauthorizedResponseError) {
    console.log(error.result);
  }
}
```

