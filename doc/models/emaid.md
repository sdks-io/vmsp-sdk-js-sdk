
# Emaid

## Structure

`Emaid`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `emaid` | `string` | Required | The eMAID string |
| `vin` | `string \| undefined` | Optional | Vehicle Identification Number |
| `pcid` | `string \| undefined` | Optional | Payment Contract ID |
| `pkiContractStartDate` | `string \| undefined` | Optional | PKI contract start date |
| `pkiContractEndDate` | `string \| undefined` | Optional | PKI contract end date |
| `typeOfEmaid` | [`TypeOfEmaidEnum`](../../doc/models/type-of-emaid-enum.md) | Required | The type of eMAID. |
| `status` | [`Status2Enum`](../../doc/models/status-2-enum.md) | Required | - |

## Example

```ts
import { Emaid, Status2Enum, TypeOfEmaidEnum } from 'vmsp-sdk';

const emaid: Emaid = {
  emaid: 'EMAID-0012345678',
  typeOfEmaid: TypeOfEmaidEnum.PLUGANDCHARGE,
  status: Status2Enum.DEACTIVATED,
  vin: '1HGCM82633A123456',
  pcid: 'PCID-A1B2C3D4E5',
  pkiContractStartDate: '2026-01-01T00:00:00Z',
  pkiContractEndDate: '2026-12-31T00:00:00Z',
};
```

