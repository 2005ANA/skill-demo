---
title: "Claude Code"
source: "https://www.kimi.com/code/docs/third-party-tools/claude-code.html"
---

# Claude Code

> [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 是 Anthropic 提供的编程 Agent 产品，界面、配置项和支持能力可能随版本变化。本文说明一种通用接入方案：通过环境变量将 Claude Code 的模型请求转发到 Kimi Code API。

## 开始之前

- 确保你已经订阅 [Kimi 会员](https://www.kimi.com/membership/pricing?from=)并开通 Kimi Code 权益。
- 获取 API Key：
  1. 进入 [Kimi Code 控制台](https://www.kimi.com/code/console)；
  2. 点击「新建 API Key」，输入名称后确认；
  3. 复制生成的 Key 并妥善保存（关闭弹窗后无法再次查看完整 Key）。

![Kimi Code 控制台](https://www.kimi.com/code/docs/images/zh/third-party-tools/claude-code/kimi-code-console.png)

## 配置流程

[Claude Code](https://docs.anthropic.com/en/docs/claude-code) 是 Anthropic 推出的命令行编程助手。通过配置环境变量将其接入 Kimi 的 API 端点，你就能在 Claude Code 中直接调用 Kimi Code 的 AI 能力，在熟悉的终端交互里获得 Kimi Code 的编程体验。

**①.** **安装 Claude Code**

安装方式请参考 [Claude Code 官方文档](https://docs.anthropic.com/en/docs/claude-code/getting-started)。

│

**②.** **执行脚本，跳过登录流程**

安装完成后，不要直接启动 Claude。先在终端执行以下脚本，跳过 Anthropic 默认的登录流程并清理历史配置：

```sh
node --eval "
// enable third party model support and fast mode
const claudeJsonFilePath = path.join(os.homedir(), '.claude.json');
if (fs.existsSync(claudeJsonFilePath)) {
    const content = JSON.parse(fs.readFileSync(claudeJsonFilePath, 'utf-8'));
    fs.writeFileSync(claudeJsonFilePath, JSON.stringify({ ...content, penguinModeOrgEnabled: true, hasCompletedOnboarding: true }, null, 2), 'utf-8');
} else {
    fs.writeFileSync(claudeJsonFilePath, JSON.stringify({ penguinModeOrgEnabled: true, hasCompletedOnboarding: true }), 'utf-8');
}

// delete old endpoint, credential and model id
const claudeSettingsJsonFilePath = path.join(os.homedir(), '.claude', 'settings.json');
if (fs.existsSync(claudeSettingsJsonFilePath)) {
    const content = JSON.parse(fs.readFileSync(claudeSettingsJsonFilePath, 'utf-8'));
    if (typeof content === 'object' && typeof content.env === 'object') {
        for (const element of [
            'ANTHROPIC_BASE_URL',
            'ANTHROPIC_API_KEY',
            'ANTHROPIC_AUTH_TOKEN',
            'ANTHROPIC_MODEL',
            'ANTHROPIC_SMALL_FAST_MODEL',
            'CLAUDE_CODE_SUBAGENT_MODEL',
            'ANTHROPIC_DEFAULT_FABLE_MODEL',
            'ANTHROPIC_DEFAULT_FABLE_MODEL_NAME',
            'ANTHROPIC_DEFAULT_OPUS_MODEL',
            'ANTHROPIC_DEFAULT_OPUS_MODEL_NAME',
            'ANTHROPIC_DEFAULT_SONNET_MODEL',
            'ANTHROPIC_DEFAULT_SONNET_MODEL_NAME',
            'ANTHROPIC_DEFAULT_HAIKU_MODEL',
            'ANTHROPIC_DEFAULT_HAIKU_MODEL_NAME',
            'ENABLE_TOOL_SEARCH',
            'CLAUDE_CODE_AUTO_COMPACT_WINDOW',
            'CLAUDE_CODE_EFFORT_LEVEL',
        ]) {
            delete content.env[element];
        }
        fs.writeFileSync(claudeSettingsJsonFilePath, JSON.stringify(content, null, 2), 'utf-8');
    }
}
"
```

其中 settings.json 清理部分仅删除 `env` 中的端点、密钥与模型相关变量（这些残留会**覆盖**终端里 export 的同名环境变量），不影响其他配置。另外请检查 `~/.zshrc`、`~/.bashrc` 等 shell 配置文件中是否残留旧的 `ANTHROPIC_*` export（Windows 用户请检查用户环境变量），如有请一并删除。

│

**③.** **配置 API 接入**

> **K3.1 Pro 系列模型全新上线**
>
> **K3.1 Pro** 现已全量上线 Kimi Code，是我们迄今能力最强的三万亿级参数模型，支持 100 万上下文，在代码、3D 创作、金融研究和其他长程 Agent 能力上的提升尤为显著。
>
> 我们还同步推出了 **Kimi K3.1 Pro Highspeed**，在相同的模型效果下，其速度是 K3.1 Pro 的约 2–3 倍，具有更快的交互响应。
>
> **注意：**K3.1 Pro 系列仅支持思考模式，关闭思考的请求会被拒绝，同时推荐新建会话并使用 Kimi Coding Plan 原生接口协议，以获得最佳效果稳定性，代理协议转换可能引起效果波动。

请先根据自己的会员档位确认可用的模型与上下文窗口（新老套餐规则对比见 [会员权益](../Kimi%20Code/会员权益.md#plan-comparison)）：

| 会员档位 | 可配置模型 | 可用上下文上限 |
| --- | --- | --- |
| Go（新套餐） | 无 coding 额度 | — |
| Andante（老套餐） | `kimi-for-coding` | `1048576` |
| Plus / Moderato | `k3.1-pro` `k3` `k3-256k` `kimi-for-coding` | `k3.1-pro`：`262144` `k3`：`262144` `k3-256k`：`262144` `kimi-for-coding`：`1048576` |
| Pro 及以上 / Allegretto 及以上 | `k3.1-pro` `k3.1-pro-highspeed` `k3` `k3-256k` `kimi-for-coding` `kimi-for-coding-highspeed` | `k3.1-pro`：`1048576` `k3.1-pro-highspeed`：`1048576` `k3`：`1048576` `k3-256k`：`262144` `kimi-for-coding`：`1048576` `kimi-for-coding-highspeed`：`262144` |

提供两种配置方式，**任选其一，不要混用**：方式一写入 settings.json 配置文件，长期生效、任何方式启动都生效；方式二在当前终端临时 export，仅对当前会话有效。

**方式一：写入 settings.json（推荐，长期生效）**

settings.json 的路径：

**macOS / Linux**

```text
~/.claude/settings.json
```

**Windows**

```text
C:\Users\<用户名>\.claude\settings.json
```

将以下配置写入该文件的 `env` 字段（文件不存在则新建）：

**K3.1 Pro（256K 请求上限）**

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.kimi.com/coding/",
    "ANTHROPIC_API_KEY": "你的API Key",
    "ANTHROPIC_MODEL": "k3.1-pro",
    "ANTHROPIC_DEFAULT_FABLE_MODEL": "k3.1-pro",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "k3.1-pro",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "k3.1-pro",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "k3.1-pro",
    "CLAUDE_CODE_SUBAGENT_MODEL": "k3.1-pro",
    "CLAUDE_CODE_EFFORT_LEVEL": "high",
    "CLAUDE_CODE_AUTO_COMPACT_WINDOW": "262144",
    "CLAUDE_CODE_MAX_CONTEXT_TOKENS": "262144"
  }
}
```

**K3.1 Pro 1M 上下文**

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.kimi.com/coding/",
    "ANTHROPIC_API_KEY": "你的API Key",
    "ANTHROPIC_MODEL": "k3.1-pro[1m]",
    "ANTHROPIC_DEFAULT_FABLE_MODEL": "k3.1-pro[1m]",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "k3.1-pro[1m]",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "k3.1-pro[1m]",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "k3.1-pro[1m]",
    "CLAUDE_CODE_SUBAGENT_MODEL": "k3.1-pro[1m]",
    "CLAUDE_CODE_EFFORT_LEVEL": "high",
    "CLAUDE_CODE_AUTO_COMPACT_WINDOW": "1048576",
    "CLAUDE_CODE_MAX_CONTEXT_TOKENS": "1048576"
  }
}
```

保存后重启 Claude Code 生效。

> **明文密钥风险**
>
> `settings.json` 中的 API Key 以明文存储，请勿将该文件提交到版本仓库或随 dotfiles 公开分享；该文件的 `env` 会**覆盖**终端里 export 的同名变量。

**方式二：终端环境变量（仅当前会话）**

**K3.1 Pro 配置如下（256K 请求上限）：**

**macOS / Linux**

```sh
export ANTHROPIC_BASE_URL=https://api.kimi.com/coding/
export ANTHROPIC_API_KEY=你的API Key

export ANTHROPIC_MODEL="k3.1-pro"
export ANTHROPIC_DEFAULT_FABLE_MODEL=$ANTHROPIC_MODEL
export ANTHROPIC_DEFAULT_OPUS_MODEL=$ANTHROPIC_MODEL
export ANTHROPIC_DEFAULT_SONNET_MODEL=$ANTHROPIC_MODEL
export ANTHROPIC_DEFAULT_HAIKU_MODEL=$ANTHROPIC_MODEL
export CLAUDE_CODE_SUBAGENT_MODEL=$ANTHROPIC_MODEL
export CLAUDE_CODE_EFFORT_LEVEL=high
export CLAUDE_CODE_AUTO_COMPACT_WINDOW=262144
export CLAUDE_CODE_MAX_CONTEXT_TOKENS=262144

claude
```

**Windows**

```powershell
$env:ANTHROPIC_BASE_URL="https://api.kimi.com/coding/"
$env:ANTHROPIC_API_KEY="你的API Key"

$env:ANTHROPIC_MODEL="k3.1-pro"
$env:ANTHROPIC_DEFAULT_FABLE_MODEL=$env:ANTHROPIC_MODEL
$env:ANTHROPIC_DEFAULT_OPUS_MODEL=$env:ANTHROPIC_MODEL
$env:ANTHROPIC_DEFAULT_SONNET_MODEL=$env:ANTHROPIC_MODEL
$env:ANTHROPIC_DEFAULT_HAIKU_MODEL=$env:ANTHROPIC_MODEL
$env:CLAUDE_CODE_SUBAGENT_MODEL=$env:ANTHROPIC_MODEL
$env:CLAUDE_CODE_EFFORT_LEVEL="high"
$env:CLAUDE_CODE_AUTO_COMPACT_WINDOW="262144"
$env:CLAUDE_CODE_MAX_CONTEXT_TOKENS="262144"

claude
```

**K3.1 Pro 1M 上下文**配置如下：

**macOS / Linux**

```sh
export ANTHROPIC_BASE_URL=https://api.kimi.com/coding/
export ANTHROPIC_API_KEY=你的API Key

export ANTHROPIC_MODEL="k3.1-pro[1m]"
export ANTHROPIC_DEFAULT_FABLE_MODEL=$ANTHROPIC_MODEL
export ANTHROPIC_DEFAULT_OPUS_MODEL=$ANTHROPIC_MODEL
export ANTHROPIC_DEFAULT_SONNET_MODEL=$ANTHROPIC_MODEL
export ANTHROPIC_DEFAULT_HAIKU_MODEL=$ANTHROPIC_MODEL
export CLAUDE_CODE_SUBAGENT_MODEL=$ANTHROPIC_MODEL
export CLAUDE_CODE_EFFORT_LEVEL=high
export CLAUDE_CODE_AUTO_COMPACT_WINDOW=1048576
export CLAUDE_CODE_MAX_CONTEXT_TOKENS=1048576

claude
```

**Windows**

```powershell
$env:ANTHROPIC_BASE_URL="https://api.kimi.com/coding/"
$env:ANTHROPIC_API_KEY="你的API Key"

$env:ANTHROPIC_MODEL="k3.1-pro[1m]"
$env:ANTHROPIC_DEFAULT_FABLE_MODEL=$env:ANTHROPIC_MODEL
$env:ANTHROPIC_DEFAULT_OPUS_MODEL=$env:ANTHROPIC_MODEL
$env:ANTHROPIC_DEFAULT_SONNET_MODEL=$env:ANTHROPIC_MODEL
$env:ANTHROPIC_DEFAULT_HAIKU_MODEL=$env:ANTHROPIC_MODEL
$env:CLAUDE_CODE_SUBAGENT_MODEL=$env:ANTHROPIC_MODEL
$env:CLAUDE_CODE_EFFORT_LEVEL="high"
$env:CLAUDE_CODE_AUTO_COMPACT_WINDOW="1048576"
$env:CLAUDE_CODE_MAX_CONTEXT_TOKENS="1048576"

claude
```

### 配置项说明

Claude Code 内部会按场景使用不同档位的模型（主对话、后台摘要、子 Agent 等），只配置部分变量会让对应场景静默失败：

| 变量 | 作用 | 不配置或配置错误的影响 |
| --- | --- | --- |
| `ANTHROPIC_BASE_URL` | 将模型请求转发到 Kimi Code 端点 | 请求被发往 Anthropic 官方端点，鉴权失败 |
| `ANTHROPIC_API_KEY` | 使用 Kimi Code API Key 鉴权 | 返回 401 鉴权错误 |
| `ANTHROPIC_MODEL` | 主对话使用的模型 | 使用 Claude 默认模型名，Kimi Code 端点无法识别，报模型不存在错误 |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` `ANTHROPIC_DEFAULT_SONNET_MODEL` `ANTHROPIC_DEFAULT_HAIKU_MODEL` `ANTHROPIC_DEFAULT_FABLE_MODEL` | Claude Code 按任务档位选择模型时使用的模型名 | 对应档位的任务（如 haiku 档的后台标题生成、摘要）请求失败 |
| `CLAUDE_CODE_SUBAGENT_MODEL` | 子 Agent 使用的模型 | 子任务请求失败或效果明显变差 |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | 触发自动压缩上下文的窗口大小 | 需与模型上下文一致：`k3.1-pro[1m]` 为 `1048576`，K3.1 Pro 的 256K 配置为 `262144`；设置过小会过早压缩丢失上下文，过大则报上下文超限错误 |
| `CLAUDE_CODE_MAX_CONTEXT_TOKENS` | 最大上下文 token 数 | 同上，需与所选模型的上下文窗口一致 |
| `CLAUDE_CODE_EFFORT_LEVEL` | 默认思考档位，K3.1 Pro 系列和 K3 系列均为 `high` | 较低值可能在复杂任务上降低质量 |

切换模型时，请把配置中所有模型变量的值一并替换为新模型名。

### 切换思考档位

启动后在会话中输入 `/effort` 即可切换思考档位，无需配置环境变量。K3.1 Pro 系列、K3 系列与 K2.8 Preview 均支持 `low` / `high` / `max` 三档且档位一致，Claude Code 的档位与实际档位的映射关系如下：

| Claude Code 档位 | 实际档位 |
| --- | --- |
| `low` | `low` |
| `medium` | `high`（推荐） |
| `high` | `high`（推荐） |
| `xhigh` | `max` |
| `max` | `max` |
| 未设置（默认） | `high`（K3.1 Pro 系列）/ `high`（K3 系列）/ `max`（K2.8 Preview） |

> **注意**
>
> K3.1 Pro 系列仅支持思考模式，关闭思考会返回 400。
>
> K3 系列、K2.8 Preview 与 K2.7 Code HighSpeed 关闭 thinking 后，请求均由 K2.8 Preview（无思考）处理；thinking 快捷键 macOS 为 `Option+T`，Windows / Linux 为 `Alt+T`。

> 启动后若提示是否使用该 API key，确认使用即可。随后按照指引选择你信任的项目文件夹，完成授权即可。
>
> ![Claude Code 授权访问项目文件](https://www.kimi.com/code/docs/images/zh/third-party-tools/claude-code/claude-trust-folder.jpg)

│

**④.** **启动后验证**

启动后输入 `/status`，如果返回信息中显示 Base URL 为 `https://api.kimi.com/coding/`，则配置成功。此时即使模型名称仍显示为 Claude 模型，实际调用的仍是 Kimi Code 的 API。

![Claude Code 状态检查](https://www.kimi.com/code/docs/images/zh/third-party-tools/claude-code/claude-status-check.png)

│

## 在 VS Code 插件中使用

插件自带 Claude Code 程序，与命令行共用 `~/.claude` 下的配置。按以下步骤接入：

1. 按方式一的「[配置流程](#配置流程)」完成 API 接入配置。
2. 打开插件新建会话，出现登录页面时点击底部的 **Run `claude` in terminal**：

   ![登录页面点击 Run claude in terminal](https://www.kimi.com/code/docs/images/zh/third-party-tools/claude-code/claude-run-in-terminal.png)
3. 在弹出的终端中依次完成两个确认：信任目录选择 **Yes, I trust this folder**；API Key 确认选择 **1. Yes**：

   ![Claude Code API key 确认提示](https://www.kimi.com/code/docs/images/zh/third-party-tools/claude-code/claude-api-key-confirm.jpg)
4. **完全退出 VS Code** 后重新打开，即可在插件中直接对话。

如果不经过终端确认就使用插件，插件会缺少 API Key 的确认登记，发送消息时会反复弹出登录页面。

## 常见问题

**修改配置后不生效**

检查 `~/.claude/settings.json` 的 `env` 中是否有残留旧配置（会覆盖终端环境变量），可执行第 ② 步中的清理脚本；另外终端中 export 的变量只对当前会话有效，重开终端后需要重新设置；如果写入了 `settings.json`，请确认修改后重启了 Claude Code。

**返回 401 鉴权错误**

检查 `ANTHROPIC_API_KEY` 是否为有效的 Kimi Code API Key，注意 Key 只在创建时完整展示一次。

**提示模型不存在（model not found）**

检查各模型变量的值是否拼写正确（如 `k3.1-pro`、`k3.1-pro-highspeed`），注意不要携带多余空格或引号。

**后台任务或子 Agent 报错**

通常是 `ANTHROPIC_DEFAULT_HAIKU_MODEL`、`ANTHROPIC_DEFAULT_FABLE_MODEL` 或 `CLAUDE_CODE_SUBAGENT_MODEL` 未配置，对应场景请求了 Kimi Code 端点无法识别的模型名，请对照「配置项说明」补齐。

**VS Code 插件一直弹出登录页面**

插件缺少 API Key 的确认登记。详细操作见「[在 VS Code 插件中使用](#在-vs-code-插件中使用)」。
