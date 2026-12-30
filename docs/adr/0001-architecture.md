# ADR 0001：gRPC 服务分层

日期：2026-12-30
状态：已接受

## 背景

项目由 cheetah `grpc-go` 模板生成，提供内部服务间通信的 gRPC 接口。

## 决策

1. **proto 单一来源**：服务契约只在 `api/*.proto` 定义，`pb/` 是 protoc 生成物并随仓库提交，调用方无需安装工具链即可编译。修改契约必须通过 `make generate` 重新生成，不手改 `pb/`。
2. **分层**：`cmd`（入口，Cobra 命令）-> `internal/server`（gRPC 启动与注册）-> `internal/service`（业务实现）-> `internal/data`（数据访问）；配置解析在 `internal/conf`（Viper）。
3. **工具链版本**：protoc 29.x + protoc-gen-go v1.31.0 + protoc-gen-go-grpc v1.3.0；运行时依赖 google.golang.org/grpc 与 protobuf。
4. **架构守护**：`make verify`（fmt 检查 + vet + lint + 测试）在 CI 中强制执行。

## 后果

- 契约变更需要同步重新生成 `pb/` 并提交，调用方可直接引用 `pb/` 目录。
- 需要新增接口时优先修改 proto 再生成，避免实现与契约漂移。
