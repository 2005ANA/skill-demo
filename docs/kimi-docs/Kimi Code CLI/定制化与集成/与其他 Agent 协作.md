---
title: "与其他 Agent 协作"
source: "https://www.kimi.com/code/docs/kimi-code-cli/guides/other-agents.html"
---

# 在其他 Agent 中使用

Kimi Code CLI 与桌面端内置 Kimi Agent Protocol，简称 KAP。通过本机服务，Claude Code、Codex、Cursor 等其他 AI Agent 可以与本机 Kimi Code 双向交接会话、整理各工作区的历史会话，或组成 Agent Team 多轮讨论方案。

## 选择接入方式

根据任务是否需要一次性执行、编辑器集成或跨 Agent 协作选择协议。

| 你想做什么 | 协议和使用方式 | 特点 |
| --- | --- | --- |
| 执行一次性任务，如 benchmark 测试或仅需结果的任务派发 | `kimi -p`，详见 [print 模式](../参考手册/kimi%20命令.md#print-模式) | 执行一次性无交互任务，完成后退出。 |
| 在 IDE 或自己开发的客户端中集成 Kimi Code | ACP 协议，命令为 `kimi acp`，详见 [Kimi Code ACP](../参考手册/kimi%20acp%20子命令.md) | 接入 Zed、JetBrains 等支持 ACP 的编辑器，与当前窗口绑定并由编辑器执行文件与终端操作。 |
| 在其他 Agent 中协同开发或管理会话 | Kimi Agent Protocol，见本页 | 连接本机 Kimi Code 进行双向任务交接、历史会话整理和 Agent-to-Agent 讨论。 |

## 前置准备

开始前，请确认本机版本和登录状态满足以下要求：

- **版本要求**：Kimi Code CLI >= v2.7.0，Kimi Code Desktop >= v1.4.0。
- **已完成登录或模型配置**：首次使用前先执行 `kimi login` 或配置模型供应商，见[开始使用](../开始使用.md)。

## 安装 use-kimi-code Skill

需要让其他 Agent 使用预置的交接与会话管理能力时，可以安装 `use-kimi-code` Skill。

### 使用命令行安装

```sh
npx skills add https://code.kimi.com/kimi-code/skills/use-kimi-code.md -g
```

### 让 Agent 安装

把下面的要求发给你的 Agent：

> 请阅读 `https://code.kimi.com/kimi-code/skills/use-kimi-code.md`，保存为本地 `use-kimi-code` Skill。

## 使用场景

安装后，直接用自然语言告诉 Agent 要完成的任务。

### 对话交接

把当前任务交接到本机 Kimi Code 时，可以这样写：

> 整理我们当前的目标、已改文件和下一步计划成一份 HandOff 文档，交接到本机 Kimi Code 新建会话继续推进，并且给我对应的 Session ID。

让 Kimi Code 接手已有会话时，可以这样写：

> 读取本机 Kimi Code 中关于 `[某个主题或会话 ID]` 的会话，读取进度与卡点，理解后听我后续安排。

### 整理本机历史会话

可以跨工作区检查近期会话，重命名含糊的标题，并批量归档已完成的会话：

> 整理本机 Kimi Code 各工作区的历史会话：把含糊的标题改清楚，归档已完成的会话，并汇总仍在进行的工作。

### 组成 Agent Team 讨论方案

以下只是简易示例，可以根据需要调整讨论方式：

> 使用 `use-kimi-code` Skill，让 Kimi K3.1 Pro 围绕这个方案讨论最多 5 轮，然后给我结论。

## 相关文档

需要一次性执行或编辑器集成时，参见以下页面：

- [print 模式](../参考手册/kimi%20命令.md#print-模式)：单次执行、结构化输出与退出码。
- [在 IDE 中使用](在%20IDE%20中使用.md)：通过 `kimi acp` 接入 Zed 与 JetBrains IDE。
