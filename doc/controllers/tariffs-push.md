# Tariffs PUSH

```ts
const tariffsPUSHController = new TariffsPUSHController(client);
```

## Class Name

`TariffsPUSHController`


# Receiver Put Tariff

Push new or updated Tariff object to the eMSP.

```ts
async receiverPutTariff(
  xRequestID: string,
  xCorrelationID: string,
  countryCode: string,
  partyId: string,
  tariffId: string,
  body: Tariff,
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
| `tariffId` | `string` | Template, Required | Tariff.id of the Tariff object to retrieve, update, or delete.<br><br>**Constraints**: *Maximum Length*: `64` |
| `body` | [`Tariff`](../../doc/models/tariff.md) | Body, Required | New or updated Tariff object. |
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

const tariffId = 'tariff_id0';

const body: Tariff = {
  countryCode: 'country_code6',
  partyId: 'party_id8',
  id: 'id6',
  currency: 'currency6',
  taxIncluded: TaxIncludedEnum.YES,
  elements: [
    {
      priceComponents: [
        {
          type: TariffDimensionTypeEnum.CONGESTIONTIME,
          price: 107.9,
          stepSize: 52,
        }
      ],
    }
  ],
  lastUpdated: '2016-03-13T12:52:32.123Z',
  shellServiceProductId: 'ionna-premium',
  shellServiceProviderName: 'ChargingNetwork',
  shellServiceName: 'IONNA Premium',
};

try {
  const response = await tariffsPUSHController.receiverPutTariff(
    xRequestID,
    xCorrelationID,
    countryCode,
    partyId,
    tariffId,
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

