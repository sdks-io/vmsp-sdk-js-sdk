
# Accounts OCPI Error Response Error

## Structure

`AccountsOCPIErrorResponseError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | `unknown \| undefined` | Optional | - |
| `statusCode` | `number \| undefined` | Optional | - |
| `statusMessage` | `string \| undefined` | Optional | - |
| `timestamp` | `string \| undefined` | Optional | - |

## Example

```ts
try {
  // make the API call
} catch (error) {
  if (error instanceof AccountsOCPIErrorResponseError) {
    console.log(error.result);
  }
}
```

