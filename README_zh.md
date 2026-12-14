# AI 指令工作区

[English](README.md)

## 使用背景

在 Codex、Claude Code 和 Antigravity 之间切换时，沟通方式、修改权限和交付习惯往往需要反复交代。这个仓库把这些约定、可复用技能和独立审查 Agent 放在一起，方便在不同项目和机器上复用。

全局文件保存个人默认习惯，项目自己的指令文件记录架构、技术栈和验证命令。专业技能和 Agent 按任务需要使用，适合个人开发与内容工作。

## 模块介绍

### 工具目录

| 工具 | 英文版 | 中文版 | 全局文件 |
|---|---|---|---|
| Codex | `codex/` | `codex_zh/` | `AGENTS.md` |
| Claude Code | `claude/` | `claude_zh/` | `CLAUDE.md` |
| Antigravity | `antigravity/` | `antigravity_zh/` | `AGENTS.md` |

每个工具选择一种语言即可，中英文版本语义对应。

### 文件职责

| 模块 | 用途 |
|---|---|
| 全局指令 | `AGENTS.md` 和 `CLAUDE.md` 保存沟通、授权边界和验证交付约定 |
| `skills/` | 按需加载的专业工作方法，在当前对话中使用 |
| `agents/` | 可委派的专业角色，用于独立执行任务 |
| `python-bootstrap/code-dev.md` | Python 项目规范种子，由 `python-bootstrap` 技能按项目需要改写使用 |
| `claude/settings.json` | Claude Code 的权限规则：确定性执行推送确认、敏感文件读取确认等硬约束 |
| `codex/config.toml` | Codex 模型、推理、记忆、默认启用的 Context7 和默认关闭的社媒插件设置 |
| `codex/marketplace.json` + `plugins/social-mcp/` | 个人插件目录模板与按需社媒 MCP 插件 |
| `antigravity/settings.json` | Antigravity CLI (`agy`) 默认模式、沙盒策略、模型选择（`Gemini 4 Carbon`）与命令前缀权限 |
| `antigravity/mcp_config.json` | Antigravity 常驻全局 MCP 配置（仅保留通用研发服务 `context7`） |
| `antigravity/plugins/social-mcp/` | 按需启停的社媒 MCP 插件包（`xiaohongshu` 与 `social-superpowers`，默认关闭） |
| `reference/` | 供编写指令时参考的材料，不会自动加载 |

### 专业能力

| 能力 | Codex | Antigravity | Claude Code |
|---|---|---|---|
| 需求、范围和验收标准 | `product-manager` 技能 | `product-manager` 技能 | `product-manager` 技能 |
| 架构设计与实施计划 | `architect` 技能 | `architect` 技能 | `architect` 技能 |
| 独立代码审查 | `code-review` Agent | `code-review` Agent | `code-review` Agent |
| 文章、报告和文档 | `pro-writer` 技能（仅专业文档） | `pro-writer` 技能（仅专业文档） | `pro-writer` 技能（仅专业文档） |
| 量化正确性护栏与存储分层 | `quant-guardrails` 技能 | `quant-guardrails` 技能 | `quant-guardrails` 技能 |

## 使用方法

### 安装

复制前备份已有文件，并合并需要保留的个人修改。

#### Codex

1. 将 `codex/AGENTS.md` 复制到 `~/.codex/AGENTS.md`。
2. 将 `codex/agents/` 中的文件复制到 `~/.codex/agents/`。
3. 将 `codex/skills/` 中的技能目录复制到 `~/.agents/skills/`。
4. 将 `codex/config.toml` 合并到 `~/.codex/config.toml`，保留已有 MCP、插件和项目设置。

使用中文版时，将源目录换成 `codex_zh/`。模板默认使用 `gpt-6.3-astra`，推理强度为 `high`，服务档位为 `fast`。自定义 Agent 未覆盖模型或推理设置时，继承主 Agent 的设置。本仓库附带 `architect`、`product-manager`、`pro-writer`、`quant-guardrails` 技能和 `code-review` Agent。

Codex 指令参考 OpenAI 的 [Astra 指南](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra)：收窄技能描述，按任务需要阅读资料，并持续推进到用户要求的结果。技能保持简短、自包含。设计与需求的边界仅适用于各自阶段，不会阻止已授权的后续实现。

下表说明本仓库将 Claude Code 约定适配到 Codex 时的指令取舍，重点保留个人偏好和任务约定，不代表两款产品能力的普遍差异。[模型指南](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6-astra#prompting-best-practices)指出 Astra 指令遵循能力强、验证充分，也更可能寻求澄清或提前停止，因此这里明确完成边界，并限制重复检查。

| 本仓库的 Claude Code 约定 | Codex 的适配方式 |
|---|---|
| 中文正文、英文技术名称、`uv` | 移植为个人默认偏好，用户明确要求和仓库已有约定优先 |
| 量化护栏与存储分层 | 新增限定范围的技能，记录数据与执行约定；存储作为默认偏好，只验证受影响行为 |
| 可独立执行的 spec、计划，以及对照 spec 的审查 | 补充验收场景、实现交接要求和需求遗漏检查 |
| 大范围探索时委派子 Agent；同一修复失败两次后换思路或询问；非平凡或有风险的修改后要求独立审查 | 按任务决定阅读、诊断和委派，不规定重试次数，也不要求每次非平凡修改后都运行审查 Agent |
| 专业文档 `pro-writer` | 精简保留证据、论证与表达标准，合并动笔前五项检查，按需使用其他写作或排版技能 |
| 日常写作与整套 Python 初始化模板 | 普通写作和实现交给主 Agent，项目工具与规范写入项目配置或 `AGENTS.md` |
| Claude 权限规则、`@` 导入和压缩指令 | 不移植为 Codex 指令；使用宿主的权限与上下文机制，按具体环境配置 |

`quant-guardrails` 适用于量化行为及其存储，不用于所有数据库任务。存储偏好不构成迁移技术栈的授权，上线顺序也不构成交易授权。项目长期必需的具体约定写入该项目的 `AGENTS.md`，不依赖技能每次都被选中。

`pro-writer` 用于撰写或修订专业报告、白皮书、正式方案、综述和长篇技术文章，负责论证、证据与表达；用户要求的需求与架构决策仍由对应技能处理。日常消息、README 和简单润色不触发该技能。

模板通过 `features.memories = true` 开启 Codex 本地记忆。默认情况下，使用 MCP 工具、网页搜索或工具搜索的对话也可以参与记忆生成。从旧版升级时，删除 `memories.disable_on_external_context = true` 即可采用这一默认设置。使用 `/memories` 可分别控制当前对话能否读取已有记忆、参与生成新记忆。

配置附带官方 schema，供编辑器校验。其他默认值见[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)。安装后，可分别尝试小修复、设计请求和只读审查，检查实际环境中的路由与完成行为。

##### MCP 与按需社媒插件

Context7 默认启用，使用 `npx -y @upstash/context7-mcp`；需要 Node.js / npm，首次运行需要网络下载包。保留本机已有的 Context7 认证配置，不把真实凭据写入仓库。`node_repl`、`computer-use` 等桌面组件由宿主管理，不复制其应用路径和环境变量。

社媒插件使用官方 [插件格式与个人 marketplace 机制](https://developers.openai.com/plugins/build/plugins)，按以下步骤安装（中文版将源目录换成 `codex_zh/`）：

1. 将 `codex/plugins/social-mcp/` 复制到 `~/.codex/plugins/social-mcp/`。
2. 将 `codex/marketplace.json` 安装到 `~/.agents/plugins/marketplace.json`。已有文件时合并插件条目，不覆盖其他条目；模板中的相对路径以个人 marketplace 根目录 `~` 为基准。若保留已有 marketplace 名称，将配置中的 `social-mcp@ai-instructions` 同步改为 `social-mcp@你的名称`。
3. 确认已合并 `config.toml` 中的插件设置，`enabled = false`。重启桌面宿主，在插件目录中找到并安装 `social-mcp`；安装后确认它仍为禁用状态。仅复制插件目录不等于完成安装。
4. 从旧的全局 `[mcp_servers]` 中移除或禁用 `xiaohongshu`、`social-superpowers`，避免重复连接，也避免插件关闭后全局连接仍启用。保留其他 MCP 设置。
5. 需要使用时，将 `[plugins."social-mcp@ai-instructions"]` 的 `enabled` 改为 `true`；用完改回 `false`，并重启宿主或 CLI 会话使设置生效。在 CLI 中用 `/mcp` 检查连接状态。

插件仅配置连接，不安装或启动后台服务：小红书需要在 MCP 执行环境中运行 `http://localhost:18060/mcp` 服务，并完成账号登录；Social Superpowers 连接 `https://superpowers.social/mcp`，需要网络及服务要求的认证。其他机器或远程执行环境应先调整源插件的 `mcp.json` 地址，再重新安装或刷新插件缓存。禁用插件不会停止你自行运行的小红书进程。

插件不包含凭据，也不授予发布或互动权限；发布、评论、点赞等操作仍需用户授权。本仓库默认关闭的是整个插件；配置合并和安装均需完成后，这个默认值才生效。详见 [MCP 配置](https://learn.chatgpt.com/docs/extend/mcp?surface=cli)。

#### Claude Code

1. 将 `claude/CLAUDE.md` 复制到 `~/.claude/CLAUDE.md`。
2. 将 `claude/agents/` 中的文件复制到 `~/.claude/agents/`。
3. 将 `claude/skills/` 中的技能目录复制到 `~/.claude/skills/`。
4. 将 `claude/settings.json` 中的 `permissions` 合并到 `~/.claude/settings.json`，保留已有设置。

使用中文版时，将源目录换成 `claude_zh/`。全局文件名保持 `CLAUDE.md`。如果之前安装过旧版，删除 `~/.claude/agents/` 下的 `architect.md`、`product-manager.md`、`writer.md` 和 `~/.claude/templates/`，避免与同名技能重复。

Claude Code 指令参考官方[最佳实践](https://code.claude.com/docs/en/best-practices)：
- `CLAUDE.md` 只保留每次会话都适用、且 Claude 无法从代码推断的规则；只在部分任务相关的知识和流程放进按需加载的技能。
- 需求与设计需要和用户来回沟通，子 Agent 无法向用户提问，因此 `product-manager`、`architect`、`pro-writer`改为在主对话中运行的技能；只保留 `code-review` 作为子 Agent，利用全新上下文做对抗式审查。
- 必须每次执行、不容例外的约束交给 `settings.json` 的权限规则，而不是依赖文字提醒。
- 量化项目可在项目 `CLAUDE.md` 中加入 `@~/.claude/skills/quant-guardrails/SKILL.md`，让护栏每次会话都加载，而不依赖技能自动触发。
- `python-bootstrap` 只能手动调用（`/python-bootstrap`），用于把 Python 规范改写进项目的 `CLAUDE.md`。

安装后运行 `/context` 确认指令和技能已加载，再分别尝试小修复、设计请求和只读审查，观察行为是否符合预期。

#### Antigravity

1. 将 `antigravity/AGENTS.md` 复制或软链接到 `~/.gemini/AGENTS.md`。
2. 将 `antigravity/agents/` 中的文件复制或软链接到 `~/.gemini/config/agents/`。
3. 将 `antigravity/skills/` 中的技能目录复制或软链接到 `~/.gemini/config/skills/`。
4. 将 `antigravity/mcp_config.json` 复制或软链接到 `~/.gemini/config/mcp_config.json`，将 `antigravity/plugins/social-mcp` 复制或软链接到 `~/.gemini/config/plugins/social-mcp`，并将 `antigravity/settings.json` 合并或软链接到 `~/.gemini/antigravity-cli/settings.json`。

使用中文版时，将源目录换成 `antigravity_zh/`。Antigravity 原生支持 `AGENTS.md` 作为全局（`~/.gemini/AGENTS.md`）与项目级指令文件。`social-mcp` 插件默认关闭，避免日常研发时尝试连接本地社媒服务；需要时运行 `agy plugin enable social-mcp`（或在 `/plugin` 面板开启），用完运行 `agy plugin disable social-mcp` 关闭；单个全局 MCP 服务也可通过 `agy mcp enable <name>` / `agy mcp disable <name>` 按需开关。如果之前安装过旧版，删除 `~/.gemini/GEMINI.md`、`~/.gemini/config/skills/writer` 和 `~/.gemini/templates/`，并在手动合并时移除 `mcp_config.json` 中旧的全局社媒条目及 `settings.json` 中旧的 `//**/.env*` 与尾随 ` *` 规则，避免与新版规则及插件冲突。本仓库附带 `architect`、`product-manager`、`pro-writer`、`quant-guardrails`、`python-bootstrap` 技能、`code-review` Agent 与 `social-mcp` 按需插件。

### 日常调用

普通任务直接交给主 Agent。技能在当前对话中提供工作方法；需要独立执行时再委派 Agent，没有必须走完的固定流程。

例如：

- “使用 `product-manager` 技能澄清需求和验收标准。”
- “使用 `architect` 技能给出实施方案，先不写生产代码。”
- “委派 `code-review` Agent 独立审查当前修改，不要改文件。”
- 在 Codex 中：“使用 `$quant-guardrails` 检查这次回测变更的数据可见性和执行假设。”
- 在 Antigravity、Codex 或 Claude Code 中：“使用 `pro-writer` 技能把这些笔记整理成研究报告。”
- 在 Antigravity 中：“使用 `python-bootstrap` 技能为当前 Python 项目落地编码规范。”
- 在 Claude Code 中：“/python-bootstrap” 为当前 Python 项目落地编码规范。

加载技能无需创建子 Agent。在 Codex CLI 或 IDE 扩展中，也可以用 `$architect`、`$product-manager`、`$pro-writer` 明确指定技能。机制说明见官方 [Codex 技能](https://learn.chatgpt.com/docs/build-skills)与[子 Agent](https://learn.chatgpt.com/docs/agent-configuration/subagents)文档。

项目特有的规则写入项目自己的指令文件。仓库文件需要安装到上面的目标路径才会生效。
