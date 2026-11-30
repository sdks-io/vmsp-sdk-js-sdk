# Tariffs PULL

```ts
const tariffsPULLController = new TariffsPULLController(client);
```

## Class Name

`TariffsPULLController`

## Methods

* [Sender Get Tariffs](../../doc/controllers/tariffs-pull.md#sender-get-tariffs)
* [Sender Get Tariff](../../doc/controllers/tariffs-pull.md#sender-get-tariff)


# Sender Get Tariffs

Fetch information about all Tariffs. If additional parameters date_from and/or date_to
are provided, only Tariffs with last_updated between the given date_from (including)
and date_to (excluding) will be returned. This request is paginated.

```ts
async senderGetTariffs(
  xRequestID: string,
  xCorrelationID: string,
  dateFrom?: string,
  dateTo?: string,
  offset?: number,
  limit?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<V3TariffsResponse>>
```

## Authentication

This endpoint requires [bearerAuthorization](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xRequestID` | `string` | Header, Required | Every request SHALL contain a unique request ID, the response to this request SHALL<br>contain the same ID. It is advised to use GUID/UUID as values. |
| `xCorrelationID` | `string` | Header, Required | Every request/response SHALL contain a unique correlation ID, every response to this<br>request SHALL contain the same ID. It is advised to use GUID/UUID as values.<br>When a Hub forwards a request to a party, the request SHALL contain the same<br>X-Correlation-ID HTTP header (with the same value). |
| `dateFrom` | `string \| undefined` | Query, Optional | Only return objects that have last_updated after or equal to this Date/Time (inclusive). |
| `dateTo` | `string \| undefined` | Query, Optional | Only return objects that have last_updated up to this Date/Time, but not including (exclusive). |
| `offset` | `number \| undefined` | Query, Optional | The offset of the first object returned. Default is 0.<br><br>**Default**: `0`<br><br>**Constraints**: `>= 0` |
| `limit` | `number \| undefined` | Query, Optional | Maximum number of objects to GET.<br><br>**Constraints**: `>= 1` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**200**: Successful response containing a list of Tariffs.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`V3TariffsResponse`](../../doc/models/v3-tariffs-response.md).

## Example Usage

```ts
const xRequestID = 'X-Request-ID2';

const xCorrelationID = 'X-Correlation-ID2';

const offset = 0;

try {
  const response = await tariffsPULLController.senderGetTariffs(
    xRequestID,
    xCorrelationID,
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


# Sender Get Tariff

Fetch a specific Tariff by its ID.

```ts
async senderGetTariff(
  xRequestID: string,
  xCorrelationID: string,
  tariffId: string,
  oCPIToCountryCode?: string,
  oCPIToPartyId?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<V3TariffsResponse1>>
```

## Authentication

This endpoint requires [bearerAuthorization](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xRequestID` | `string` | Header, Required | Every request SHALL contain a unique request ID, the response to this request SHALL<br>contain the same ID. It is advised to use GUID/UUID as values. |
| `xCorrelationID` | `string` | Header, Required | Every request/response SHALL contain a unique correlation ID, every response to this<br>request SHALL contain the same ID. It is advised to use GUID/UUID as values.<br>When a Hub forwards a request to a party, the request SHALL contain the same<br>X-Correlation-ID HTTP header (with the same value). |
| `tariffId` | `string` | Template, Required | Tariff.id of the Tariff object to retrieve, update, or delete.<br><br>**Constraints**: *Maximum Length*: `64` |
| `oCPIToCountryCode` | `string \| undefined` | Header, Optional | 'country code' of the CPO this message is to be sent to. This must match the `country_code` field of the entity. When it is not provided, the country code is "US".<br><br>**Default**: `'US'`<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` |
| `oCPIToPartyId` | `string \| undefined` | Header, Optional | 'party id' of the CPO this message is to be sent to. This must match the `party_id` field of the entity.<br>When no party ID is provided and the entity_id starts with three alphanumeric characters followed by an underscore (e.g., "TSL_1234" or "A1B_1234"), those first three characters are used as the party ID ("TSL" or "A1B"). Otherwise (e.g., "HBA1234"), the default party ID "GRL" is used.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**200**: Successful response containing a specific Tariff object.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`V3TariffsResponse1`](../../doc/models/v3-tariffs-response-1.md).

## Example Usage

```ts
const xRequestID = 'X-Request-ID2';

const xCorrelationID = 'X-Correlation-ID2';

const tariffId = 'tariff_id0';

const oCPIToCountryCode = 'US';

const oCPIToPartyId = 'GRL';

try {
  const response = await tariffsPULLController.senderGetTariff(
    xRequestID,
    xCorrelationID,
    tariffId,
    oCPIToCountryCode,
    oCPIToPartyId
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
    } else if (error instanceof OCPIResponseError) {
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
| 404 | The requested resource was not found. | [`OCPIResponseError`](../../doc/models/ocpi-response-error.md) |

