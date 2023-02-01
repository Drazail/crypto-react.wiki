```javaScript
import {useHmac, HmacAlgorithms} from `crypto-react`;

export const demo = () => {
const [hmacMessage, setConfig] = useHmac({ message: 'message', secret: 'secretKey', algorithm: HmacAlgorithms.MD5 }))

const handleHMacStringChange = (event) => {
    setConfig({ message : event.target.value });
  };

  .
  .
  .
   return(
        .
        .
        .
        <TextField
          label="message"
          onChange={handleHMacStringChange}
        />
        <p>{hmac}</p>
        .
        .
        .
        )
}
```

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