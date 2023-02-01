### Example

```javascript
import { hash, HashAlgorithms, Encoders } from 'crypto-react';

hash('Message', HashAlgorithms.SHA256, Encoders.hex)
  .then((hashedMessage)=>{console.log(hashedMessage)});
```

### Signature
```typescript
function hash(
  message: string | WordArray,
  algorithm: HasherHelper,
  encnoder?: Encoder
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

  - MD5,
  - SHA1,
  - SHA224,
  - SHA256,
  - SHA384,
  - SHA512,
  - SHA3,
  - RIPEMD160,


