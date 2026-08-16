# Bug reproduction

## Bug

CSV 解析取消后仍继续处理并保存导入会话。

## Trigger

在项目根目录执行：

```bash
go test ./internal/application -run ^TestCanceledParseWritesNothing$ -count=1
```

## Error

`application_test.go:102: error=<nil>, want context.Canceled`
