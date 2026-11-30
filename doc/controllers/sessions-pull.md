# Sessions PULL

```ts
const sessionsPULLController = new SessionsPULLController(client);
```

## Class Name

`SessionsPULLController`


# Sender Get Sessions

Fetch a list of Sessions from the CPO system (paginated).
Only Sessions with last_updated between the given date_from (including) and date_to (excluding) will be returned.
`date_from` is required unless at least one `session_id` is provided.

```ts
async senderGetSessions(
  xRequestID: string,
  xCorrelationID: string,
  oCPIToCountryCode?: string,
  oCPIToPartyId?: string,
  dateFrom?: string,
  dateTo?: string,
  sessionId?: string[],
  locationId?: string,
  offset?: number,
  limit?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<V3SessionsResponse>>
```

## Authentication

This endpoint requires [bearerAuthorization](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xRequestID` | `string` | Header, Required | Every request SHALL contain a unique request ID, the response to this request SHALL<br>contain the same ID. It is advised to use GUID/UUID as values. |
| `xCorrelationID` | `string` | Header, Required | Every request/response SHALL contain a unique correlation ID, every response to this<br>request SHALL contain the same ID. It is advised to use GUID/UUID as values.<br>When a Hub forwards a request to a party, the request SHALL contain the same<br>X-Correlation-ID HTTP header (with the same value). |
| `oCPIToCountryCode` | `string \| undefined` | Header, Optional | When `location_id` is specified, this header can be used to identify the right CPO that owns the location. 'country code' of the CPO that owns this location. This must match the `country_code` field of the location. When it is not provided, the country code is "US".<br><br>**Default**: `'US'`<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` |
| `oCPIToPartyId` | `string \| undefined` | Header, Optional | When `location_id` is specified, this header can be used to identify the right CPO that owns the location. 'party id' of the CPO that owns this location. This must match the `party_id` field of the entity.<br>When no party ID is provided and the `location_id` starts with three alphanumeric characters followed by an underscore (e.g., "TSL_1234" or "A1B_1234"), those first three characters are used as the party ID ("TSL" or "A1B"). Otherwise (e.g., "HBA1234"), the default party ID "GRL" is used.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `dateFrom` | `string \| undefined` | Query, Optional | Only return Sessions that have last_updated after or equal to this Date/Time (inclusive). Required unless at least one session_id is provided. |
| `dateTo` | `string \| undefined` | Query, Optional | Only return objects that have last_updated up to this Date/Time, but not including (exclusive). |
| `sessionId` | `string[] \| undefined` | Query, Optional | Filter sessions by one or more Session IDs. This parameter may be repeated to request multiple sessions, e.g. `/v3/sessions?session_id=1&session_id=2`. When the session is not found, the `session_id` is ignored and not returned in the response. When no session is found, an empty list will be returned.<br><br>**Constraints**: *Maximum Length*: `36` |
| `locationId` | `string \| undefined` | Query, Optional | Filter sessions by Location ID. Only sessions that took place at the given location will be returned.<br><br>**Constraints**: *Maximum Length*: `64` |
| `offset` | `number \| undefined` | Query, Optional | The offset of the first object returned. Default is 0.<br><br>**Default**: `0`<br><br>**Constraints**: `>= 0` |
| `limit` | `number \| undefined` | Query, Optional | Maximum number of objects to GET.<br><br>**Constraints**: `>= 1` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**200**: Successful response containing a list of Session objects.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`V3SessionsResponse`](../../doc/models/v3-sessions-response.md).

## Example Usage

```ts
const xRequestID = 'X-Request-ID2';

const xCorrelationID = 'X-Correlation-ID2';

const oCPIToCountryCode = 'US';

const oCPIToPartyId = 'GRL';

const offset = 0;

try {
  const response = await sessionsPULLController.senderGetSessions(
    xRequestID,
    xCorrelationID,
    oCPIToCountryCode,
    oCPIToPartyId,
    undefined,
    undefined,
    undefined,
    undefined,
    offset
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
    if (error instanceof OCPIErrorResponseError) {
      console.log(error.result);
    } else if (error instanceof OCPIUnauthorizedResponseError) {
      console.log(error.result);
    }
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | OCPI error response envelope | [`OCPIErrorResponseError`](../../doc/models/ocpi-error-response-error.md) |
| 401 | Authorization failed. The credentials token is missing, invalid, or does not<br>match any known party. | [`OCPIUnauthorizedResponseError`](../../doc/models/ocpi-unauthorized-response-error.md) |

