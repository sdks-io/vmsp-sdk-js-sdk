
# Accounts OCPI Unauthorized Response Error

## Structure

`AccountsOCPIUnauthorizedResponseError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `statusCode` | `number \| undefined` | Optional | - |
| `statusMessage` | `string \| undefined` | Optional | - |
| `timestamp` | `string \| undefined` | Optional | - |

## Example

```ts
try {
  // make the API call
} catch (error) {
  if (error instanceof AccountsOCPIUnauthorizedResponseError) {
    console.log(error.result);
  }
}
```

