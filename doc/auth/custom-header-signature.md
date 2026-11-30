
# Custom Header Signature



Documentation for accessing and setting credentials for ocpiAuthorization.

## Auth Credentials

| Name | Type | Description | Setter |
|  --- | --- | --- | --- |
| Authorization | `string` | A fixed token header. Format `Token <token_value>`. | `authorization` |



**Note:** Auth credentials can be set using `ocpiAuthorizationCredentials` object in the client.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```ts
import { Client } from 'vmsp-sdk';

const client = new Client({
  ocpiAuthorizationCredentials: {
    'Authorization': 'Authorization'
  },
});
```


