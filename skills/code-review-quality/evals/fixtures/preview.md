# 预览模块变更

以下是本次变更的完整材料。项目内没有额外的需求文档或扩展协议。只有 `preview` 调用这些函数。`load` 按传入的条数取数据，不做二次限制。

`src/preview.ts`

```ts
const limits = { small: 10, large: 50 };
type Size = keyof typeof limits;

function createReader(size: Size) {
  if (size === 'small') return () => load(10);
  return () => load(50);
}

export function preview(size: Size) {
  const read = createReader(size);
  return { limit: limits[size], rows: read() };
}
```
