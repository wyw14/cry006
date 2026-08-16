# Bug reproduction

## Bug

指纹写入失败后资产状态已经启用，但指纹与审计没有同步提交。

## Trigger

在项目根目录执行：

```bash
go test ./internal/application -run ^TestFingerprintRotationFailureRollsBack$ -count=1
```

## Error

`application_test.go:119: partial commit: before={ID:workflow State:queued Secondary:ready Version:1} after={ID:workflow State:completed Secondary:ready Version:2}`
