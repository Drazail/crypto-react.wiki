### Example
```javaScript
import {useHmac, HmacAlgorithms} from `crypto-react`;
const [hmacMessage, setConfig] = useHmac({ message: 'message', secret: 'secretKey', algorithm: HmacAlgorithms.MD5 }))
```

> **_NOTE:_**  will update AFTER a call to one of the setters is resolved.

> **_NOTE:_**  all the setter functions of this hooks are async and will return a promise.

### Signature
```typescript
function useHmac(
  config: useHmacConfig
): [hmacMessage: string, setConfig: (config: useHmacConfig) => Promise<void>];
```

### Config Object
```typescript
interface useHmacConfig {
  message?: WordArray | string;
  secret?: string;
  algorithm?: HmacHasherHelper;
  encoder?: Encoder;
}
```