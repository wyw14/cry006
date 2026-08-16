# Bug reproduction

## Bug

导入事件重放缺少 failed 终态，前端一直等待校验完成。

## Trigger

在项目根目录执行：

```bash
go test ./internal/application -run ^TestImportIsAtomicOnRowFailure$ -count=1
```

## Error

`application_test.go:91: bad replay: []`
