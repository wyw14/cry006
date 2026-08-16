# Bug reproduction

## Bug

导入预览会混入其他管理员的会话，并暴露不属于当前范围的数据。

## Trigger

在项目根目录执行：

```bash
go test ./internal/application -run ^TestPreviewNeverReturnsRawToken$ -count=1
```

## Error

`application_test.go:37: scope leak`：同一次管理员导入预览查询同时返回了 `Scope:beta` 与 `Scope:alpha` 的记录。
