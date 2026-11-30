# Account

```ts
const accountController = new AccountController(client);
```

## Class Name

`AccountController`


# Get Account

Returns the account details for the authenticated user, including products, benefits, and eMAIDs.

```ts
async getAccount(
  xRequestID: string,
  xCorrelationID: string,
  xCustomerID: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AccountResponse>>
```

## Authentication

This endpoint requires [ocpiAuthorization](../../doc/auth/custom-header-signature.md) **OR** [bearerAuthorization](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xRequestID` | `string` | Header, Required | Every request SHALL contain a unique request ID, the response to this request SHALL<br>contain the same ID. It is advised to use GUID/UUID as values. |
| `xCorrelationID` | `string` | Header, Required | Every request/response SHALL contain a unique correlation ID, every response to this<br>request SHALL contain the same ID. It is advised to use GUID/UUID as values.<br>When a Hub forwards a request to a party, the request SHALL contain the same<br>X-Correlation-ID HTTP header (with the same value). |
| `xCustomerID` | `string` | Header, Required | Unique customer ID. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AccountResponse`](../../doc/models/account-response.md).

## Example Usage

```ts
const xRequestID = 'X-Request-ID2';

const xCorrelationID = 'X-Correlation-ID2';

const xCustomerID = 'X-Customer-ID0';

try {
  const response = await accountController.getAccount(
    xRequestID,
    xCorrelationID,
    xCustomerID
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
    if (error instanceof AccountsOCPIErrorResponseError) {
      console.log(error.result);
    } else if (error instanceof AccountsOCPIUnauthorizedResponseError) {
      console.log(error.result);
    } else if (error instanceof AccountsOCPIResponseError) {
      console.log(error.result);
    }
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | OCPI error response envelope. Error codes are returned based on account state. | [`AccountsOCPIErrorResponseError`](../../doc/models/accounts-ocpi-error-response-error.md) |
| 401 | Authorization failed. | [`AccountsOCPIUnauthorizedResponseError`](../../doc/models/accounts-ocpi-unauthorized-response-error.md) |
| 404 | The requested resource was not found. | [`AccountsOCPIResponseError`](../../doc/models/accounts-ocpi-response-error.md) |
| 500 | OCPI error response envelope. Error codes are returned based on account state. | [`AccountsOCPIErrorResponseError`](../../doc/models/accounts-ocpi-error-response-error.md) |

