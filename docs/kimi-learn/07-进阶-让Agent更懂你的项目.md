# 7 进阶：让 Agent 更懂你的项目

前六章解决“会用”。这一章解决“不用每次重复交代”：把项目规矩写进文件，把重复流程存成技能，把外部工具接进来。

四个手段，按性价比排序：

| 手段 | 解决什么 | 成本 |
| --- | --- | --- |
| `AGENTS.md` | 每次对话都要重复的项目背景和规矩 | 10 分钟，一次 |
| Skill | 反复执行的多步流程 | 一个文件 |
| MCP | Agent 访问外部系统（Jira、浏览器、数据库） | 配置一次 |
| subagent / Swarm / Goal | 大任务拆分与长任务托管 | 按需 |

## 7.1 AGENTS.md：最划算的一步

Agent 每次开工前会读 `AGENTS.md`。写进去的内容不用再口头交代。Desktop、CLI、VS Code 都读。

三个位置，优先级从高到低：

| 位置 | 作用范围 |
| --- | --- |
| 项目根 `AGENTS.md` 或 `.kimi-code/AGENTS.md` | 当前项目 |
| `~/.kimi-code/AGENTS.md` | 你所有项目 |
| `~/.agents/AGENTS.md` | 所有支持该协议的 Agent 工具 |

Desktop 用户改全局指令：**设置 → 智能体与会话 → 自定义指令**。

### 先生成，再删减

在项目根目录执行 `/init`，Agent 会分析代码库并生成 `AGENTS.md`。自动生成的内容通常偏多，**必须人工删**。只留“看代码看不出来”的信息：为什么这样分层、哪些命令不能跑、什么算完成。

### 最小模板

复制下面内容，替换尖括号部分，存成项目根的 `AGENTS.md`：

```markdown
# 项目说明

<一句话：这个项目是什么，给谁用>

## 结构

- `src/` 业务代码，按功能分目录
- `tests/` 测试，文件名与被测文件同名
- `docs/` 文档，改接口必须同步

## 常用命令

- 安装：`<命令>`
- 开发：`<命令>`
- 测试：`<命令>`（提交前必须通过）
- 类型检查：`<命令>`

## 代码规范

- 使用 <语言/框架> 现有写法，不引入新依赖
- 新增函数必须有类型标注
- 不修改自动生成的 `<目录>`

## 禁区

- 不执行 `git push`、`git reset --hard`
- 不改 `.env`、证书、生产配置
- 不动 `<核心模块>`，除非我明确要求

## 完成定义

- 测试通过，类型检查无报错
- 改动涉及接口时，同步更新 `docs/`
- 最后列出改了哪些文件、为什么
```

写好之后做一次验证：新开一个会话，问“这个项目的测试怎么跑”。它应该直接答对，不用你补充。

### 让 Agent 帮你完善

```text
读一遍项目根目录的 AGENTS.md 和最近的 20 次提交，找出里面过时或缺失的内容。
只提出修改建议，不要直接改文件。重点看：命令是否还能用、目录结构是否变了、有没有该写进去的坑。
```

## 7.2 Skill：把重复流程存成文件

一件事你教过 Agent 三遍，就该写成 Skill。

Skill 就是一个 Markdown 文件，里面写清“什么时候用、按什么步骤做、产出什么”。之后用 `/skill:<名字>` 调用，Agent 也能在合适的时候自动调用。

### 放在哪

| 位置 | 作用范围 | 路径 |
| --- | --- | --- |
| 项目级 | 当前项目，可提交到仓库 | `.kimi-code/skills/` 或 `.agents/skills/` |
| 用户级 | 你的所有项目 | `~/.kimi-code/skills/` 或 `~/.agents/skills/` |
| 额外目录 | 团队共享 | 配置 `extra_skill_dirs = ["~/team-skills"]` |

两种写法都支持：

- 目录形式：`skills/review-pr/SKILL.md`
- 单文件形式：`skills/review-pr.md`

### 最小示例

建 `.kimi-code/skills/review-pr/SKILL.md`：

```markdown
---
name: review-pr
description: 审查 Pull Request。用户给出 PR 编号或链接时使用。
---

# 审查 PR

## 步骤

1. 用 `gh pr view <编号> --json title,body,files` 读 PR 描述和改动文件
2. 用 `gh pr diff <编号>` 读完整 diff
3. 按下面四项检查，每项给结论：
   - 正确性：边界条件、错误处理、并发
   - 兼容性：是否破坏现有接口或数据格式
   - 测试：新增逻辑是否有测试，测试是否真的覆盖
   - 可维护性：命名、重复代码、无关改动
4. 输出格式：
   - 必须修复（阻塞合并）
   - 建议修改（不阻塞）
   - 可以直接合并

## 约束

- 只评论，不改代码
- 每条意见给出文件路径和行号
- 没有问题时明确说“未发现问题”，不要凑数
```

调用：

```text
/skill:review-pr 128
```

Desktop 里也可以直接在正文后输入 `/`，从列表插入技能标签。

### 让 Agent 代写

```text
把我们刚才做 <某件事> 的流程保存成一个项目级 Skill，名字叫 <name>。
要求：description 写清什么时候触发；步骤按实际执行顺序写；包含验收标准；
放在 .kimi-code/skills/<name>/SKILL.md。写完后告诉我怎么调用。
```

## 7.3 MCP：接外部工具

MCP 让 Agent 调用外部系统的工具，比如查 Jira、操作浏览器、读数据库。

配置文件两处：

- 用户级：`~/.kimi-code/mcp.json`
- 项目级：`.kimi-code/mcp.json`

Desktop 和 CLI 共用这两个文件。VS Code 在扩展设置里管理。

### 加一个 server

最快的方式是在 CLI 里执行 `/mcp-config`，按提示填。手写也可以：

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/tmp"]
    },
    "linear": {
      "url": "https://mcp.linear.app/mcp"
    }
  }
}
```

- `command` + `args`：本地进程，走 stdio
- `url`：远程服务，走 HTTP
- 远程 SSE 需加 `"transport": "sse"`

保存后 `/mcp` 看连接状态，新会话生效。

### 用之前先想安全

- 项目级 stdio server 会在会话启动时**执行命令**。只在你信任的仓库里启用。
- 只接可信来源的 server。它能读到的东西，Agent 就能读到。
- 需要限制时，在 `config.toml` 里加权限规则，例如只允许某个 server 的读操作：

```toml
[[permission.rules]]
decision = "allow"
pattern = "mcp__github__get_*"

[[permission.rules]]
decision = "ask"
pattern = "mcp__github__*"
```

### 验证

```text
列出当前可用的 MCP 工具，按 server 分组。
然后调用其中一个只读工具，告诉我返回了什么。不要做任何写操作。
```

## 7.4 subagent、Swarm、Goal：什么时候值得用

主 Agent 可以派子 Agent 干活。子 Agent 有独立上下文，也独立消耗 token。**简单任务不要派**，拆分成本高于收益。

| 方式 | 适合 | 不适合 |
| --- | --- | --- |
| 单 Agent | 改一个文件、回答一个问题 | 大范围调研 |
| `explore` 子 Agent | 先摸清代码库，只读，不改文件 | 需要动手改的场景 |
| `plan` 子 Agent | 只做方案，不执行命令 | 需要验证的调研 |
| Swarm | 多个互不依赖的子任务并行 | 有先后依赖的任务 |
| Goal | 有明确完成标准、可能跑很多轮的任务 | 一句话能说清的小改动 |

### 明确要求先调研

默认不会主动派子 Agent。需要时直接说：

```text
先用 explore 子 Agent 梳理这个仓库里 <功能> 的实现链路：
入口在哪、经过哪些模块、数据存哪。只读，不要改文件。
把结论整理成 5 条以内，再告诉我你建议从哪个文件开始改。
```

### Goal 模式

适合“做完为止”的任务，有明确的停止条件：

```text
/goal 把 checkout 流程的文档补全，运行 docs build 直到通过。
如果 20 轮后仍有构建错误，停下来告诉我卡在哪。
```

查看和干预：`/goal status`、`/goal pause`、`/goal resume`、`/goal cancel`。

Desktop 在输入框左下角 `+` 里选目标模式；Swarm 也在同一菜单。Tower 是实验功能，新手先不用。

## 7.5 配置文件：改一次，长期生效

配置文件在 `~/.kimi-code/config.toml`。改完执行 `/reload` 或新开会话。

最小可用配置：

```toml
default_model = "kimi-code/k3"
default_permission_mode = "manual"
default_plan_mode = false

# 只读操作直接放行
[[permission.rules]]
decision = "allow"
pattern = "Read"

# 危险命令永远拒绝
[[permission.rules]]
decision = "deny"
pattern = "Bash(rm -rf*)"

# 其他 shell 命令逐条询问
[[permission.rules]]
decision = "ask"
pattern = "Bash"
```

规则冲突时：`deny` > `ask` > `allow`。

三个注意点：

- `kimi-code/*` 这类模型别名由 `/login` 自动提供，不要手写成裸模型名。
- 项目级规则放 `.kimi-code/local.toml`，只在本地生效，且要求工作区已被信任。改完要新开会话。
- `dangerous_command_guard = false` 会关闭危险命令确认。除非你清楚后果，否则不要动。

不想手改就用内置 Skill：`/update-config` 会引导你改配置。

## 7.6 接入第三方工具

Kimi Code 兼容 OpenAI 和 Anthropic 两种接口，可以接到其他客户端里用。

| 接口 | 国内 Base URL | 海外 Base URL |
| --- | --- | --- |
| OpenAI 兼容 | `https://api.kimi.com/coding/v1` | `https://api.kimi.ai/coding/v1` |
| Anthropic 兼容 | `https://api.kimi.com/coding/` | `https://api.kimi.ai/coding/` |

模型 ID 填 `k3.1-pro`、`k3` 这类正式 ID，不要填展示名。K3.1 Pro 使用时需要开启思考（thinking）参数，否则可能报错。

API Key 在 Kimi 开放平台创建。**不要提交到仓库**，用环境变量传入。

## 下一步

配置和概念到这里够了。日常查快捷键、命令、模型 ID，看 [速查表](08-速查表.md)。
