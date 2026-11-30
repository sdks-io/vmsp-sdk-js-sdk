# Locations PUSH

```ts
const locationsPUSHController = new LocationsPUSHController(client);
```

## Class Name

`LocationsPUSHController`


# Receiver Put Location

The CPO pushes available Location objects to the eMSP.
PUT can be used to send new Location objects to the eMSP but also to replace existing Locations.

The country_code and party_id in the URL SHALL be the same value as the country_code and
party_id in the Location object being pushed.

```ts
async receiverPutLocation(
  xRequestID: string,
  xCorrelationID: string,
  countryCode: string,
  partyId: string,
  locationId: string,
  body: Location,
  requestOptions?: RequestOptions
): Promise<ApiResponse<OCPIResponse>>
```

## Authentication

This endpoint requires [ocpiAuthorization](../../doc/auth/custom-header-signature.md) **OR** [bearerAuthorization](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xRequestID` | `string` | Header, Required | Every request SHALL contain a unique request ID, the response to this request SHALL<br>contain the same ID. It is advised to use GUID/UUID as values. |
| `xCorrelationID` | `string` | Header, Required | Every request/response SHALL contain a unique correlation ID, every response to this<br>request SHALL contain the same ID. It is advised to use GUID/UUID as values.<br>When a Hub forwards a request to a party, the request SHALL contain the same<br>X-Correlation-ID HTTP header (with the same value). |
| `countryCode` | `string` | Template, Required | Country code of the CPO that 'owns' this object (ISO-3166 alpha-2).<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` |
| `partyId` | `string` | Template, Required | Party ID (Provider ID) of the CPO that 'owns' this object (following the ISO-15118 standard).<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `locationId` | `string` | Template, Required | Location.id of the Location object to retrieve or update.<br><br>**Constraints**: *Maximum Length*: `64` |
| `body` | [`Location`](../../doc/models/location.md) | Body, Required | New Location object, or Location object to replace. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**200**: Successful OCPI response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`OCPIResponse`](../../doc/models/ocpi-response.md).

## Example Usage

```ts
const xRequestID = 'X-Request-ID2';

const xCorrelationID = 'X-Correlation-ID2';

const countryCode = 'country_code0';

const partyId = 'party_id2';

const locationId = 'location_id4';

const body: Location = {
  countryCode: 'country_code6',
  partyId: 'party_id8',
  id: 'id6',
  publish: false,
  address: 'address2',
  city: 'city4',
  country: 'country0',
  coordinates: {
    latitude: '50.770774',
    longitude: '-126.104965',
  },
  timeZone: 'time_zone8',
  lastUpdated: '2016-03-13T12:52:32.123Z',
};

try {
  const response = await locationsPUSHController.receiverPutLocation(
    xRequestID,
    xCorrelationID,
    countryCode,
    partyId,
    locationId,
    body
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

