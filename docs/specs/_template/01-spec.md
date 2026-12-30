# <需求名>

## 背景与目标

一句话说明为什么做、做完达到什么效果。
示例：给 `HelloService/GetHello` 增加按名称返回问候语的能力。

## 做什么

- 示例：`api/helloworld.proto` 的 `DemoRequest` 增加 `name` 字段，响应按名称生成
- 示例：`id` 不存在时返回明确 gRPC 错误状态

## 明确不做什么

- 示例：不新增 service，不改动现有 `id = 1` 的返回文案
- 示例：不引入数据库，不改动 `conf/conf.yaml` 结构

## 对外契约

- 接口：`helloworld.HelloService/GetHello`（`api/helloworld.proto` 中的请求与响应消息）
- 数据结构：示例 `DemoRequest` / `DemoResponse`
- 错误码：示例 gRPC `codes.NotFound` 与 `codes.InvalidArgument`

## 验收条件

- [ ] 示例：调用 `GetHello` 返回预期文案，无错误
- [ ] 示例：非法参数返回约定 gRPC 状态码
- [ ] `make verify` 通过

## 尚未确定的问题

- 无（有就逐条列出，不要先按猜测实现）
