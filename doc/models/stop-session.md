
# Stop Session

Object to stop an ongoing session.

## Structure

`StopSession`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `responseUrl` | `string` | Required | URL that the CommandResult POST should be sent to. This URL might contain a unique ID to be able to distinguish between StopSession requests. |
| `sessionId` | `string` | Required | Session.id of the Session that is requested to be stopped.<br><br>**Constraints**: *Maximum Length*: `36` |

## Example

```ts
import { StopSession } from 'vmsp-sdk';

const stopSession: StopSession = {
  responseUrl: 'response_url4',
  sessionId: 'session_id4',
};
```

