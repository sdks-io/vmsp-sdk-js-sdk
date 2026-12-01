
# Getting Started with eMobility VMSP OCPI APIs

## Introduction

eMobility VMSP OCPI APIs. This set of APIs are for North Americas Region. These set of APIs lets you manage

- Find & get list of all EV locations.
- Get updates on the status of the charger on updated locations.
- Manage CDRs (Charge Detail Records).
- Manage tariffs and pricing information.
- Manage accounts and their details.

## Install the Package

Run the following command from your project directory to install the package from npm:

```bash
npm install vmsp-sdk@1.0.0
```

For additional package details, see the [Npm page for the vmsp-sdk@1.0.0 npm](https://www.npmjs.com/package/vmsp-sdk/v/1.0.0).

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/vmsp-sdk-js-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| url | `UrlEnum` | This variable specifies the type of environment. Environments:<br><br>* `api.shell.com/na/ev` - Production<br>* `api-test.shell.com/na/ev` - TEST<br>*Default*: `UrlEnum.EnumApitestshellcomnaev` |
| environment | [`Environment`](https://www.github.com/sdks-io/vmsp-sdk-js-sdk/tree/1.0.0/README.md#environments) | The API environment. <br> **Default: `Environment.Production`** |
| timeout | `number` | Timeout for API calls.<br>*Default*: `0` |
| httpClientOptions | [`Partial<HttpClientOptions>`](https://www.github.com/sdks-io/vmsp-sdk-js-sdk/tree/1.0.0/doc/http-client-options.md) | Stable configurable http client options. |
| unstableHttpClientOptions | `any` | Unstable configurable http client options. |
| bearerAuthorizationCredentials | [`BearerAuthorizationCredentials`](https://www.github.com/sdks-io/vmsp-sdk-js-sdk/tree/1.0.0/doc/auth/oauth-2-bearer-token.md) | The credential object for bearerAuthorization |
| ocpiAuthorizationCredentials | [`OcpiAuthorizationCredentials`](https://www.github.com/sdks-io/vmsp-sdk-js-sdk/tree/1.0.0/doc/auth/custom-header-signature.md) | The credential object for ocpiAuthorization |

The API client can be initialized as follows:

### Code-Based Client Initialization

```ts
import { Client, Environment, UrlEnum } from 'vmsp-sdk';

const client = new Client({
  bearerAuthorizationCredentials: {
    accessToken: 'AccessToken'
  },
  ocpiAuthorizationCredentials: {
    'Authorization': 'Authorization'
  },
  timeout: 0,
  environment: Environment.Production,
  url: UrlEnum.EnumApitestshellcomnaev,
});
```

### Configuration-Based Client Initialization

```ts
import * as path from 'path';
import * as fs from 'fs';
import { Client } from 'vmsp-sdk';

// Provide absolute path for the configuration file
const absolutePath = path.resolve('./config.json');

// Read the configuration file content
const fileContent = fs.readFileSync(absolutePath, 'utf-8');

// Initialize client from JSON configuration content
const client = Client.fromJsonConfig(fileContent);
```

See the [Configuration-Based Client Initialization](https://www.github.com/sdks-io/vmsp-sdk-js-sdk/tree/1.0.0/doc/configuration-based-client-initialization.md) section for details.

### Environment-Based Client Initialization

```ts
import * as dotenv from 'dotenv';
import * as path from 'path';
import * as fs from 'fs';
import { Client } from 'vmsp-sdk';

// Optional - Provide absolute path for the .env file
const absolutePath = path.resolve('./.env');

if (fs.existsSync(absolutePath)) {
  // Load environment variables from .env file
  dotenv.config({ path: absolutePath, override: true });
}

// Initialize client using environment variables
const client = Client.fromEnvironment(process.env);
```

See the [Environment-Based Client Initialization](https://www.github.com/sdks-io/vmsp-sdk-js-sdk/tree/1.0.0/doc/environment-based-client-initialization.md) section for details.

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| Production | **Default** |

## Authorization

This API uses the following authentication schemes.

* [`bearerAuthorization (OAuth 2 Bearer token)`](https://www.github.com/sdks-io/vmsp-sdk-js-sdk/tree/1.0.0/doc/auth/oauth-2-bearer-token.md)
* [`ocpiAuthorization (Custom Header Signature)`](https://www.github.com/sdks-io/vmsp-sdk-js-sdk/tree/1.0.0/doc/auth/custom-header-signature.md)

## List of APIs

* [CD Rs PULL](https://www.github.com/sdks-io/vmsp-sdk-js-sdk/tree/1.0.0/doc/controllers/cd-rs-pull.md)
* [CD Rs PUSH](https://www.github.com/sdks-io/vmsp-sdk-js-sdk/tree/1.0.0/doc/controllers/cd-rs-push.md)
* [Commands Callback](https://www.github.com/sdks-io/vmsp-sdk-js-sdk/tree/1.0.0/doc/controllers/commands-callback.md)
* [Locations PULL](https://www.github.com/sdks-io/vmsp-sdk-js-sdk/tree/1.0.0/doc/controllers/locations-pull.md)
* [Locations PUSH](https://www.github.com/sdks-io/vmsp-sdk-js-sdk/tree/1.0.0/doc/controllers/locations-push.md)
* [Sessions PULL](https://www.github.com/sdks-io/vmsp-sdk-js-sdk/tree/1.0.0/doc/controllers/sessions-pull.md)
* [Sessions PUSH](https://www.github.com/sdks-io/vmsp-sdk-js-sdk/tree/1.0.0/doc/controllers/sessions-push.md)
* [Tariffs PULL](https://www.github.com/sdks-io/vmsp-sdk-js-sdk/tree/1.0.0/doc/controllers/tariffs-pull.md)
* [Tariffs PUSH](https://www.github.com/sdks-io/vmsp-sdk-js-sdk/tree/1.0.0/doc/controllers/tariffs-push.md)
* [Account](https://www.github.com/sdks-io/vmsp-sdk-js-sdk/tree/1.0.0/doc/controllers/account.md)
* [Commands](https://www.github.com/sdks-io/vmsp-sdk-js-sdk/tree/1.0.0/doc/controllers/commands.md)

## SDK Infrastructure

### Configuration

* [HttpClientOptions](https://www.github.com/sdks-io/vmsp-sdk-js-sdk/tree/1.0.0/doc/http-client-options.md)
* [RetryConfiguration](https://www.github.com/sdks-io/vmsp-sdk-js-sdk/tree/1.0.0/doc/retry-configuration.md)
* [ProxySettings](https://www.github.com/sdks-io/vmsp-sdk-js-sdk/tree/1.0.0/doc/proxy-settings.md)
* [Configuration-Based Client Initialization](https://www.github.com/sdks-io/vmsp-sdk-js-sdk/tree/1.0.0/doc/configuration-based-client-initialization.md)
* [Environment-Based Client Initialization](https://www.github.com/sdks-io/vmsp-sdk-js-sdk/tree/1.0.0/doc/environment-based-client-initialization.md)

### HTTP

* [HttpRequest](https://www.github.com/sdks-io/vmsp-sdk-js-sdk/tree/1.0.0/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/sdks-io/vmsp-sdk-js-sdk/tree/1.0.0/doc/api-response.md)
* [ApiError](https://www.github.com/sdks-io/vmsp-sdk-js-sdk/tree/1.0.0/doc/api-error.md)

