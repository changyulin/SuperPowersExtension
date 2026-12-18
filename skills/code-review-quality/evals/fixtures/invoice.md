# 发票模块变更

`docs/adr/009.md` 第 2 条要求发票服务通过 `InvoiceRepository` 读取数据。即使只有一行转发，也要保留这个边界，便于在测试时替换存储。

`CONTRIBUTING.md` 第 4 条要求 `src/http/` 下的所有成功响应使用 `ok(data)` 包装成 `{ data, requestId }`。客户端只读取响应的 `data` 字段。没有全局响应包装器。

`src/invoices/repository.ts` 本次新增的方法

```ts
find(id: string) {
  return this.db.invoice.find(id);
}
```

`src/http/invoices.ts` 本次新增的处理函数

```ts
async function getInvoice(id: string) {
  const invoice = await invoiceRepository.find(id);
  return invoice;
}
```
