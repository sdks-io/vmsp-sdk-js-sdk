# CD Rs PUSH

```ts
const cDRsPUSHController = new CDRsPUSHController(client);
```

## Class Name

`CDRsPUSHController`


# Receiver Post Cdr

Creates a new CDR. The POST method should contain the full and final CDR object.
CDRs cannot be changed or replaced once sent. Instead, a Credit CDR can be sent. Even though CDRs cannot change, it is possible that CDRs are delivered more than once.

```ts
async receiverPostCdr(
  xRequestID: string,
  xCorrelationID: string,
  body: CDR,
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
| `body` | [`CDR`](../../doc/models/cdr.md) | Body, Required | The new CDR object. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

**201**: CDR successfully created. The Location header contains the URL to the newly created CDR.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`OCPIResponse`](../../doc/models/ocpi-response.md).

## Example Usage

```ts
const xRequestID = 'X-Request-ID2';

const xCorrelationID = 'X-Correlation-ID2';

const body: CDR = {
  countryCode: 'country_code6',
  partyId: 'party_id8',
  id: 'id6',
  startDateTime: '2016-03-13T12:52:32.123Z',
  endDateTime: '2016-03-13T12:52:32.123Z',
  cdrToken: {
    countryCode: 'country_code8',
    partyId: 'party_id4',
    type: TokenTypeEnum.OTHER,
    contractId: 'contract_id0',
  },
  authMethod: AuthMethodEnum.WHITELIST,
  cdrLocation: {
    id: 'id4',
    address: 'address0',
    city: 'city4',
    country: 'country8',
    coordinates: {
      latitude: '50.770774',
      longitude: '-126.104965',
    },
    evseUid: 'evse_uid2',
    evseId: 'evse_id6',
    connectorId: 'connector_id0',
    connectorStandard: ConnectorTypeEnum.DOMESTICE,
    connectorFormat: ConnectorFormatEnum.SOCKET,
    connectorPowerType: PowerTypeEnum.AC1PHASE,
  },
  currency: 'currency6',
  chargingPeriods: [
    {
      startDateTime: '2016-03-13T12:52:32.123Z',
      dimensions: [
        {
          type: CdrDimensionTypeEnum.MAXPOWER,
          volume: 148.9,
        }
      ],
    }
  ],
  totalCost: {
    beforeTaxes: 40.94,
  },
  totalEnergy: 208.56,
  totalTime: 184.48,
  lastUpdated: '2016-03-13T12:52:32.123Z',
};

try {
  const response = await cDRsPUSHController.receiverPostCdr(
    xRequestID,
    xCorrelationID,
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

