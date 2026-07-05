# Hermes Agent 仓库更新简报 (2026-07-05)

## 概述

本次更新周期（2026-07-04 ~ 2026-07-05）共包含 **3 个提交**，由 2 位贡献者完成。

## 提交详情

### 1. `a3f6d96` — feat: improve custom provider support for third-party endpoints
- **作者:** makato
- **时间:** 2026-07-05 09:59 +0800
- **文件:** `hermes_cli/models.py` (+20行), `run_agent.py` (+1行)
- **内容:**
  - 在 `provider_model_ids()` 中增加了对自定义 `extra_models` 配置的支持
  - 允许用户在 `config.yaml` 的 `model.extra_models.<provider>` 中定义额外模型ID
  - 这些自定义模型ID会被**前置**到模型选择器顶部，无需修改源代码
  - 同时将 `"custom"` 提供商类型标记为第三方（third-party），启用其 `supports_third_party_models()` 检查
- **意义:** 用户无需改代码就能在模型选择器中看到自己添加的第三方模型

### 2. `582f4bd` — fix(qqbot): add missing is_reconnect param to QQAdapter.connect()
- **作者:** makato
- **时间:** 2026-07-05 02:53 +0800
- **文件:** `gateway/platforms/qqbot/adapter.py` (1行)
- **内容:**
  - 修复 QQ Bot 适配器 `connect()` 方法缺少 `is_reconnect` 关键字参数
  - 网关的重连循环会传入 `is_reconnect=True`，但 QQAdapter 的 `connect()` 没接受该参数
  - 导致每次 WebSocket 重连时抛出 `TypeError`，使QQ机器人无法自动恢复
  - 添加 `*, is_reconnect: bool = False` 参数，与其他所有平台适配器保持一致
- **意义:** QQ 机器人断线后能正常自动重连，不再需要手动重启网关

### 3. `86a0c55` — feat: allow suppressing Codex gpt-5.5 autoraise notice
- **作者:** Shashwat Gokhe
- **时间:** 2026-07-04 17:04 +0530
- **内容:** 允许用户隐藏/抑制 Codex gpt-5.5 的自动提价通知

## 分支状态

| 分支 | 状态 | 说明 |
|------|------|------|
| `origin/main` | `86a0c55` | 上游主线 |
| `feat/custom-provider-model-support` | `a3f6d96` | ✅ 已推送至 makat0 远端 |
| `fix/qqbot-connect-is-reconnect` | `582f4bd` | ✅ 已推送至 makat0 远端 |

## 关键改进

1. **自定义 Provider 模型配置** — 新增 `extra_models` 支持，允许用户在 `config.yaml` 中自定义模型列表
2. **QQ Bot 重连修复** — 修复了QQ适配器缺少 `is_reconnect` 参数的问题，确保自动重连正常工作
3. **Codex 抑制** — 允许用户抑制 Codex gpt-5.5 的自动提价通知

## 影响范围

- **gateway 层:** QQ 平台适配器（1行修复）
- **模型层:** 模型选择器和 provider 检测（21行新增）
- **用户层:** QQ 机器人稳定性和自定义模型展示

---
*生成时间: 2026-07-05 13:45*
*生成工具: Hermes Agent*