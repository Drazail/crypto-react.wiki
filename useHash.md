### Example

```javaScript
import {useHash, HashAlgorithms} from `crypto-react`;

export const demo = () => {
const [hashed, setConfig] = useHash({ message: 'testMessage', algorithm: HashAlgorithms.MD5 }));

const handleHashStringChange = (event) => {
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
          fullWidth
          variant="outlined"
          style={{ marginTop: 20 }}
          onChange={handleHashStringChange}
        />
        <p>{hashed}</p>
        .
        .
        .
        )
}
```
> **_NOTE:_**  will update lazily AFTER a call to one of the setters is resolved.

> **_NOTE:_**  all the setter functions of this hooks are async and will return a promise.

### Signature
```typescript
function useHash(
  config: useHashConfig
): [hashed: string, setConfig: (config: useHashConfig) => Promise<void>];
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