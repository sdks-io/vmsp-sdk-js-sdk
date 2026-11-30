
# Start Session Token

The Token object describes the token information of an eMSP. CPOs can use this to build
a cache of known Tokens. When a request to authorize comes from a Charge Point, the CPO
can check against this cache to know to which eMSP they can later send a CDR.

## Structure

`StartSessionToken`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `contractId` | `string` | Required | Uniquely identifies the EV Driver contract token within the eMSP's platform (and<br>suboperator platforms). Recommended to follow the specification for eMA ID from<br>"E-mobility ID-codes: the purpose of IDs, ID usage and ID format" (https://evroaming.org/contract-evse-ids/).<br><br>**Constraints**: *Maximum Length*: `36` |

## Example

```ts
import { StartSessionToken } from 'vmsp-sdk';

const startSessionToken: StartSessionToken = {
  contractId: 'contract_id4',
};
```

