# 仓库协作规范

流程、授权、验证和 Git 遵循全局协作规范。修改前依次阅读本文件、[项目地图](PROJECT_MAP.md) 和 [README](README.md)，同步更新本次改动涉及的文档。

## 修改原则

- 这是个人 Go 基础类库，优先保持 API 简洁、行为统一和向后兼容。
- 代码注释、维护文档和面向使用者的说明统一使用简体中文。
- `logx/log.go` 直接来源于 zerolog 上游实现，保持原样，不修改该文件。

## 设计约束

- `config` 在 `logx` 之前完成包级默认配置初始化，业务日志仅使用标准 `log/slog`；启动时通过 `internal/logging` 安装统一的 zerolog 控制台格式，不得依赖公开的 `logx` 包。
- `logx` 负责进程级全局日志，允许在包初始化时建立默认配置，并在应用读取配置后再次调用 `Init`；包初始化的默认日志参数读取 `config` 的 `log.*` 配置。
- 日志按进程统一管理，不维护独立 Logger 的资源生命周期；文件 Writer 由 `lifex` 在进程解构时自动关闭。
- `seq` 的 Snowflake 生成器起始年份和机器编号读取 `config` 的 `sonyflake.start_year`、`sonyflake.machine_id`（默认 2020 和 56565），初始化失败直接 panic；机器编号约束为同一时间仅运行一个生成器实例。
- `seq` 在包初始化时启用 UUID 随机池，这是本类库的既定性能策略。
- `osx.GetEnv` 以第一个已设置的环境变量为准；即使为空或转换失败也返回转换结果，仅在全部未设置时返回默认值。
- `cmdx` 丢弃 cobra 自身的错误输出，命令错误由 `Execute` 返回；`WrapRunE` 将 `errx.Nil` 视为无错误，其余错误原样返回。

## 验证边界

- 仅对改动文件运行 `gofmt`。确认可离线执行后，用 `golangci-lint run --timeout 5m` 检查，按需用 `go build -mod=readonly ./...` 纯编译。
- `make lint` 和 `make test` 都先执行 `go mod tidy`，须获准整理依赖。测试须明确授权。执行的 lint 和测试均应无错误、无警告。
- 测试不得访问真实外部接口、数据库、消息队列、云资源或设备；需要网络交互时使用本地测试服务或测试替身。
