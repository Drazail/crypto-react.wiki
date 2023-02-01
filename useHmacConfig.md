```typescript
interface useHmacConfig {
  message?: WordArray | string;
  secret?: string;
  algorithm?: HmacHasherHelper;
  encoder?: Encoder;
}
```