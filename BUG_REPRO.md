# Bug reproduction

## Bug

同一个 import_id 并发确认时会重复入库并返回不同批次 ID。

## Trigger

在项目根目录执行：

```bash
go test ./internal/application -run ^TestImportConfirmIsIdempotent$ -count=1
```

## Error

`application_test.go:72: idempotent requests returned different IDs`：同一个 `import_id` 返回了两个不同的批次 ID。
