# Codex Auto Model Router

[![Validate](https://github.com/orange-the-weak/codex-auto-model-router/actions/workflows/validate.yml/badge.svg)](https://github.com/orange-the-weak/codex-auto-model-router/actions/workflows/validate.yml)

[English](README.md) · [路由反馈](https://github.com/orange-the-weak/codex-auto-model-router/issues/new?template=routing-feedback.yml) · [问题反馈](https://github.com/orange-the-weak/codex-auto-model-router/issues/new?template=bug-report.yml)

## 为什么停止更新

这是最后一次计划内更新。仓库会继续保留，已有的 Router 仍可按需使用。

最初做这个 Router，是为了通过逐任务选型节省时间和用量，并在适合时委派并行工作。现在 GPT-6.2 Sol 的轻度和中度已经能覆盖我大部分日常任务，质量、速度和用量都很合适。我的 Pro 额度增加后，日常基本可以一直开着 Fast，切换到更轻量模型能省下的用量对我也没那么重要了。需要并发时，直接在对话里让 Codex 使用原生子智能体即可。这些变化让自动路由给我带来的收益不足以支撑继续维护。[Fast 模式](https://learn.chatgpt.com/docs/agent-configuration/speed) · [子智能体](https://learn.chatgpt.com/docs/agent-configuration/subagents)

## 推荐用法：直接使用 GPT-6.2 Sol

边界清楚的小任务用轻度，需要规划、实现和验证的任务用中度。Fast 会更快消耗额度。需要并发时，可以直接说「让子智能体并行检查这两个独立模块，汇总发现」。

在 Codex 的 `config.toml` 顶层设置：

```toml
model = "gpt-6.2-sol"
model_reasoning_effort = "medium"
```

## 按需选型梯度

以下是这个项目参考官方模型用途和起始强度后采用的五档策略。[Codex 模型指南](https://learn.chatgpt.com/docs/models)

| 档位 | 适用任务 |
|---|---|
| GPT-6 Luna / High | 重复、可预测、易验收的工作 |
| GPT-6.2 Sol / Light | 常规小改动、快速检查 |
| GPT-6.2 Sol / Medium | 多步骤实现、较大范围的扫描和验证 |
| GPT-6 Astra / Light | 高歧义、高耦合或高后果任务 |
| GPT-6 Astra / Medium | 复杂任务发生已分类的推理或验证失败后升级 |

Light 在配置中写作 `low`。Astra 自动最高 medium。GPT-6.1 Terra 仍可用于明确的视觉、电脑操作、写作或限定修复专项。完整矩阵见[路由配置](references/routing-profiles.md)。

## 可选：安装 Router

Router 供显式调用。安装并重启 Codex 后，可以发「$codex-auto-model-router 请为这项任务选型」。仅使用上面的固定模型配置时，可跳过本节。

```bash
git clone https://github.com/orange-the-weak/codex-auto-model-router.git
cd codex-auto-model-router
./install.sh
```

可选提示钩子可用 `./install.sh --install-hook` 或 `./install.ps1 -InstallHook` 启用。它提醒 Codex 遵循显式调用规则。通过 `/hooks` 查看、信任或停用。

## 路由配置档

`balanced` 优先使用 GPT-6.2 Sol 完成普通和复杂项目任务；`economy` 的普通任务和扫描使用 Luna，并沿用共用的升级档位；`quality` 从 Sol/medium 开始处理普通任务。完整矩阵及处理顺序见[路由配置说明](references/routing-profiles.md)。已有配置档选择和自定义覆盖保持不变，不引入 Plus/Pro 策略。

```bash
python3 scripts/router_lite.py profile-show --repository .
python3 scripts/router_lite.py profile-set quality --scope project --repository .
python3 scripts/router_lite.py decide --profile economy --repository .
```

全局设置、TOML 档位覆盖和优先级见[路由配置说明](references/routing-profiles.md)。配置档和可选提示钩子改编自 [David Soff](https://github.com/Davidsoff) 的 PR #4 与 #6。

## 退出当前项目

直接告诉 Codex“当前项目不再使用这个 Skill”，或运行：

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/codex-auto-model-router/scripts/router_lite.py" project-disable --repository .
```

该命令会保留其他设置，只在当前项目的 `.codex/config.toml` 中加入一条受管理的 `[[skills.config]]` 禁用项。Router 命令会立即停止；随后重启 Codex，可信项目就能在后续任务中阻止该 Skill 正常加载。它只影响当前项目，不修改全局 `~/.codex/config.toml`。

恢复或查看状态：

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/codex-auto-model-router/scripts/router_lite.py" project-enable --repository .
python3 "${CODEX_HOME:-$HOME/.codex}/skills/codex-auto-model-router/scripts/router_lite.py" project-status --repository .
```

`--no-subagents` 含义不同：它只针对一次 Router 命令禁用子智能体，不会退出整个 Skill。项目配置遵循 Codex 官方的 [`config.toml` 机制](https://developers.openai.com/codex/config-reference/)。

## 工作方式

显式调用 Router 后，它会从以下三种执行方式中选择。

| 路径 | 行为 |
|---|---|
| Local | 推荐路由，然后由当前主智能体完成工作。 |
| Tool concurrency | 不创建子智能体，并发运行独立安全的工具或进程调用。 |
| Benefit-gated subagents | 路由收益明确超过有界开销时，自动委派、复用或进行多模型推理。 |

默认路径不使用 Restore、计划哈希、游标、环境变量门禁或阻塞式台账。路由或执行器启动失败不会阻塞普通工作。旧的严格状态机只在用户明确要求严格审计或防重放时启用。

所有可见路由提示都会跟随当前请求的语言：英文请求使用英文标签，中文请求使用中文标签；模型、推理强度和原因值保持不变。

当建议路由不同但仍由主线程执行时，提示会简洁说明主对话模型已固定、子智能体启动成本高于预期收益。实际委派时则写出切换原因，避免把推荐模型误认为已经执行的模型。Skill 内只保存英文规范模板，运行时再按用户当前语言自然翻译。

Skill 加载时，本轮主对话的模型和推理强度已经确定，因此 Router 不能主动切换它们。`recommended_route` 在实际委派前只是建议；委派后由独立叶子任务运行建议模型，并不改变已经开始的主对话。用户在 UI 选模或修改配置通常只影响后续任务或请求。直接工具并发仍共享当前主模型和推理强度，不会产生独立推理流或子智能体卡片。

适合直接并发的工作包括独立文件读取、搜索、元数据查询，以及不共享构建状态的测试。依赖前一步语义判断、重叠写入、Git 修改、部署、审批，以及共享模拟器、设备或构建资源的动作必须串行。

当路由适配、质量、延迟或资源收益明确超过有界启动与汇总开销时，子智能体模式会自动启用，不需要额外询问用户许可；用户可用 `--no-subagents` 明确禁用。委派仍保留有界生命周期规则：`completed` 是正常终态，子任务 `task_complete` 覆盖父侧陈旧的 `running`，单次等待超时本身不等于停滞，复用也不会跨用户请求。

主线程发送最终回复前，只要本轮使用过子智能体，就会停止新调度、禁用复用、清空当前请求的复用登记、刷新当前任务树、中断所有仍真实 `running` 但已非必需的子智能体，并再次刷新。只有当前请求拥有的全部子智能体都进入终态后才结束。这个流程能结束当前任务的子智能体，但 Codex 协作接口没有删除已完成子智能体 UI 历史的操作；历史卡片可能继续显示，Skill 不会声称已经清除。

CLI 默认启用收益门槛委派；`--no-subagents` 是明确退出开关。旧的 `--allow-subagents` 仍为调用方兼容而接受，但不再代表授权，也不是必需参数。执行器预设只在收益门槛通过后自动选择，绝不预热或预建等待队列。

## 测评与台账

历史公开编码测评用于旧版 GPT-5.6 策略。当前五档选型结合项目偏好与 Codex 官方指导，任务本身的证据和用户明确指定的配置优先。

完整数据见[测评证据](references/benchmark-evidence.md)和[机器可读快照](references/benchmark-evidence.json)。快照缺失、损坏或过期时，Router 直接使用确定性规则，不阻塞任务。

只有观察到的真实执行才会写入台账，推荐路由绝不记作实际模型使用。收益门槛子智能体模式会返回机器可读的启动契约：执行器类型必须搭配 `fork_turns="none"`；契约不匹配时不重试，直接由主任务接管。台账失败不会影响项目交付。

## 开发

```bash
python3 -m unittest discover -s tests
python3 tests/validate_distribution.py
```

隐私安全的反馈与贡献方式见 [CONTRIBUTING.md](CONTRIBUTING.md)。
