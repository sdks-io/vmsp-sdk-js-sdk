
# Start Session

The eMSP provides a Token that has to be used by the Charge Point.

## Structure

`StartSession`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `responseUrl` | `string` | Required | URL that the CommandResult POST should be sent to. This URL might contain a unique ID to be able to distinguish between StartSession requests. |
| `token` | [`StartSessionToken`](../../doc/models/start-session-token.md) | Required | The Token object describes the token information of an eMSP. CPOs can use this to build<br>a cache of known Tokens. When a request to authorize comes from a Charge Point, the CPO<br>can check against this cache to know to which eMSP they can later send a CDR. |
| `locationId` | `string` | Required | Location.id of the Location (belonging to the CPO this request is sent to) on which a session is to be started.<br><br>**Constraints**: *Maximum Length*: `64` |
| `evseUid` | `string` | Required | EVSE.uid of the EVSE of this Location on which a session is to be started.<br><br>**Constraints**: *Maximum Length*: `36` |
| `connectorId` | `string \| undefined` | Optional | Optional Connector.id of the Connector of the EVSE on which a session is to be started. This field is required when the capability START_SESSION_CONNECTOR_REQUIRED is set on the EVSE.<br><br>**Constraints**: *Maximum Length*: `36` |

## Example

```ts
import { StartSession } from 'vmsp-sdk';

const startSession: StartSession = {
  responseUrl: 'response_url2',
  token: {
    contractId: 'contract_id4',
  },
  locationId: 'location_id6',
  evseUid: 'evse_uid6',
  connectorId: 'connector_id8',
};
```

