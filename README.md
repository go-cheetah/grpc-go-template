# grpc-go-template

cheetah 的 gRPC 模板仓库（`go-cheetah/grpc-go-template`）。

使用方式：

```bash
cheetah create grpc-go -n <project>
```

## 仓库结构说明

- `*.tmpl` 文件在生成时会被渲染（变量：`{{ .Title }}` = 项目名/模块名），后缀 `.tmpl` 会被去掉。
- 其余文件原样复制到生成项目。
- `README.md.tmpl` 渲染后是生成项目的 README（生成时覆盖本仓库 README 的复制副本）。
- `AGENTS.md.tmpl` 渲染后是生成项目的 AI 编码约束（保持 <= 40 行）。

## 维护约定

- `pb/` 是 `api/helloworld.proto` 的生成物，随仓库提交；修改 proto 后用 protoc（安装方式见 `README.md.tmpl` 的工具链章节）重新生成并同步本仓库。
- 规范优先落到 Makefile（`fmt`/`lint`/`test`/`verify`/`generate`）、`.golangci.yml` 和 CI，而不是写长文档。
- 修改后在本仓库同步 `internal/command/templates/grpc-go` 克隆，并用 cheetah 生成示例项目跑 `make verify` 验证。
