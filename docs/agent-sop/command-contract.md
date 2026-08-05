# Agent 工具命令规范 v0.1

本文定义未来 Agent 工具必须实现的命令接口。v0.1 SOP 文档包先固定契约；CLI 实现必须另行经过代码设计、测试和发布。

## 通用规则

- 从仓库根目录运行。
- 不接受密码、Token、API Key 或 OSS Secret 作为命令行参数。
- 默认不访问生产环境，不触发付费调用，不部署代码。
- 所有命令支持 `--format text|json`，默认 `text`。
- JSON 输出必须符合：

```json
{
  "command": "agent:check",
  "sopVersion": "0.1.0",
  "agentKey": "example-agent",
  "status": "passed",
  "gates": [],
  "evidence": [],
  "warnings": [],
  "errors": []
}
```

退出码：

| 退出码 | 含义 |
| --- | --- |
| 0 | 全部适用门禁通过 |
| 1 | 一个或多个门禁失败 |
| 2 | 参数、Manifest 或工具配置无效 |
| 3 | 外部环境不可用，无法形成有效结论 |
| 4 | 操作需要明确的人类批准 |

## `agent:new`

```bash
npm run agent:new -- \
  --key example-agent \
  --name "Example Agent" \
  --profiles conversational,external-provider \
  --owner-team example-team
```

必须：

- 校验 key 未被 registry、数据库迁移或路由占用。
- 生成 Manifest、Agent Package、测试文件和证据目录。
- 按 profile 生成必要的 Capability 骨架。
- 不生成示例密钥、假 Provider 响应或可误认为真实数据的 UI 内容。
- 不覆盖现有文件。

## `agent:check`

```bash
npm run agent:check -- --agent example-agent --format json
```

必须执行：

- JSON Schema 校验。
- registry key、版本和 identity 唯一性。
- profile、risk、permissions、entrypoint 和 execution 一致性。
- paid/sensitive/high-risk 的追加字段检查。
- 禁止密钥、裸 Provider 错误和客户端直连配置扫描。
- migration、route、audit event 和测试声明一致性检查。

## `agent:test`

```bash
npm run agent:test -- --agent example-agent
```

必须：

- 运行 G1-G4 及 profile 追加测试。
- 不连接生产数据库、生产 OSS 或真实付费 Provider。
- 输出测试命令、耗时、通过数、失败数和证据路径。
- 无适用测试时判定失败，而不是静默通过。

## `agent:smoke`

```bash
npm run agent:smoke -- \
  --agent example-agent \
  --environment sandbox \
  --account-ref MIAOXUN_SMOKE_ACCOUNT
```

必须：

- 仅允许 `local`、`sandbox`、`staging`；生产 smoke 由发布流程单独授权。
- 凭据从安全环境或 Secret Store 读取。
- 测试注册、授权、创建、状态、取消、恢复、Artifact 和删除。
- 默认使用 Provider Mock 或供应商沙箱。
- 真实付费调用必须同时提供人类批准记录、调用上限和预算上限；失败不自动重试。

## `agent:release`

```bash
npm run agent:release -- \
  --agent example-agent \
  --environment staging \
  --format json
```

必须：

- 确认工作区、Git SHA、锁文件和 Manifest。
- 汇总 G0-G7 证据、迁移账本、兼容矩阵和批准记录。
- 生成只读 ReleaseEvidence 目录和摘要哈希。
- 检查目标环境 readiness，不打印密钥值。
- 仅生成发布证据，不 SSH、上传 TestFlight 或部署生产。

## 待实现代码的最低测试

- 每个命令的参数、成功和失败测试。
- JSON 输出 Schema 测试。
- 付费与生产保护测试。
- 路径遍历和覆盖保护测试。
- dirty worktree、缺失 Git、缺失依赖和中断恢复测试。
- Windows 不作为 v0.1 阻塞平台；macOS 和 Linux 必须通过。
