# Agent API、事件与 Artifact 契约

- Agent key: `REQUIRED_AGENT_KEY`
- Contract version: `REQUIRED_VERSION`

## AgentRun 创建

记录 endpoint、鉴权、权限、Idempotency-Key、输入 Schema、确认版本、成功响应和稳定错误码。

## 状态机

列出每个公共状态、detailStatus、允许来源、允许目标、触发条件、超时、取消和恢复行为。

## 领域 API

列出专用 endpoint，以及其 CapabilityJob 如何绑定 `agentRunId`。

## 事件

列出事件名称、Schema、顺序保证、重复处理、断线恢复和保留期。

## Artifact

逐类列出类型、MIME、大小、格式版本、所有权、默认可见性、查看器、移动端版本、保留、分享和删除。

## 错误

逐项定义公开错误 `code`、产品文案、是否可重试、用户动作和内部运维映射。公开字段禁止包含 Provider 原文。

## 兼容

说明最低 App build、最低后端契约、旧任务读取和 major 版本迁移策略。
