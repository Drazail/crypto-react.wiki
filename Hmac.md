```typescript
function JSHmac(
  message: string | WordArray,
  secret: string | WordArray,
  algorithm: HmacHasherHelper,
  encoder?: Encoder
): Promise<string>;
```