### Example

```javascript
import { hmac, HmacAlgorithms, Encoders } from 'crypto-react';

hmac(
  'Message',
  'SecretKey',
  HmacAlgorithms.HmacSHA256,
  Encoders.hex,
).then(hmacMessage => console.log(hmacMessage));

```
### Signature
```typescript
function JSHmac(
  message: string | WordArray,
  secret: string | WordArray,
  algorithm: HmacHasherHelper,
  encoder?: Encoder
): Promise<string>;
```

### Supported Encoders
  - Base64
  - latin1
  - hex
  - utf8
  - utf16
> **_NOTE:_**  defaults to hex
### Supported Algorithms:
  - HmacMD5,
  - HmacSHA1,
  - HmacSHA224,
  - HmacSHA256,
  - HmacSHA384,
  - HmacSHA512,
  - HmacSHA3,
  - HmacRIPEMD160,

