
# Signed Data

This class contains all the information of the signed data. Which encoding method is used,
if needed, the public key and a list of signed values.

## Structure

`SignedData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `encodingMethod` | `string` | Required | The name of the encoding used in the SignedData field. This is the name given to the encoding by a company or group of companies.<br><br>**Constraints**: *Maximum Length*: `36` |
| `encodingMethodVersion` | `number \| undefined` | Optional | Version of the EncodingMethod (when applicable). |
| `publicKey` | `string \| undefined` | Optional | Public key used to sign the data, base64 encoded.<br><br>**Constraints**: *Maximum Length*: `512` |
| `signedValues` | [`SignedValue[]`](../../doc/models/signed-value.md) | Required | One or more signed values.<br><br>**Constraints**: *Minimum Items*: `1` |
| `url` | `string \| undefined` | Optional | URL that can be shown to an EV driver. This URL gives the EV driver the possibility to check the signed data from a charging session.<br><br>**Constraints**: *Maximum Length*: `512` |

## Example

```ts
import { SignedData } from 'vmsp-sdk';

const signedData: SignedData = {
  encodingMethod: 'encoding_method6',
  signedValues: [
    {
      nature: 'nature2',
      plainData: 'plain_data4',
      signedData: 'signed_data0',
    }
  ],
  encodingMethodVersion: 236,
  publicKey: 'public_key4',
  url: 'url6',
};
```

