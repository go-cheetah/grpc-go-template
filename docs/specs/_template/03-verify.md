# <需求名> 验收记录

只记实际跑过的命令与结果；没跑过的一律写「未验证」，不许写成通过。
下表为格式示例，实际使用时删除示例行，填真实记录。

## 验收记录

| 时间 | 环境 | 命令 / 操作 | 结果 |
|---|---|---|---|
| 20260101 | 本地 | `make verify` | 通过 |
| 20260101 | 本地 | `grpcurl -plaintext -d '{"id": 1}' localhost:50051 helloworld.HelloService/GetHello` | 返回 `hello world` |

未验证：protoc 重新生成未跑（无 protoc 环境）。
