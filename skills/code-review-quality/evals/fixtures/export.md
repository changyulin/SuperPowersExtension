# MR 41 订单导出

需求 R-41 的验收条件如下。

1. 支持 CSV 和 XLSX 两种格式。
2. 单次最多导出 500 条，超过上限时拒绝整次请求。
3. 本次导出只读，不能改变订单状态。

以下是唯一的导出入口及完整实现。`rows` 是已选订单，`markExported` 会把订单状态改为已导出。`writeCsv` 只负责生成文件内容。

`src/orders/export.ts` 从第 1 行开始

```ts
export function exportOrders(rows: Order[], format: string) {
  if (format !== 'csv') throw new Error('unsupported');
  if (rows.length >= 500) throw new Error('too many');
  markExported(rows);
  return writeCsv(rows);
}
```
