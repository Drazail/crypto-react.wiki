```typescript
function hash(
  message: string | WordArray,
  algorithm: HasherHelper,
  encnoder?: Encoder
): Promise<string>;
```
***
```typescript
function JSHmac(
  message: string | WordArray,
  secret: string | WordArray,
  algorithm: HmacHasherHelper,
  encoder?: Encoder
): Promise<string>;
```