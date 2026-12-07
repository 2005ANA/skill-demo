---
title: "kimi-coding-docs 项目知识库"
source: "https://www.kimi.com/code/docs/project-knowledge.html"
---

# kimi-coding-docs 项目知识库

> 本文档记录文档站维护背后的业务逻辑与决策规则，供后续协作者（包括 AI）持续积累使用。 每条规则必须能直接执行或据以判断。新增条目格式见文末「如何持续积累」。 本地工作文档，默认不入库（是否入库由仓库所有者决定）。

## 1. 项目概览

### 是什么

Kimi Code 产品文档站。VitePress（^2.0.0-alpha.17）构建，中英双语（`zh/`、`en/`），GitLab 托管在 `dev.msh.team/agentic/kimi-coding-docs`，线上路径前缀为 `/code/docs/`（由 `vercel.json` 的 rewrites 和 `Dockerfile` 中 nginx 的站点目录共同保证）。

### 四条产品线与目录约定

| 产品线 | 中文目录 | 英文目录 | 内容来源 |
| --- | --- | --- | --- |
| Kimi Code（主站） | `zh/kimi-code/` | `en/kimi-code/` | 本地原创（会员、模型、What's New 等） |
| Kimi Code CLI | `zh/kimi-code-cli/` | `en/kimi-code-cli/` | **上游镜像**，来自 GitHub `MoonshotAI/kimi-code` 的 `docs/` |
| Kimi Code Desktop | `zh/kimi-code-desktop/` | `en/kimi-code-desktop/` | 本地原创；版本变更来源：GitHub releases（`github.com/MoonshotAI/kimi-code-app`）+ 飞书 wiki「Kimi Code Desktop Changelog」（`moonshot.feishu.cn/wiki/UVhBw4eD7ikTtNktF55ciCX4nVc`） |
| VS Code 扩展 / 第三方工具 | `zh/kimi-code-for-vscode/`、`zh/third-party-tools/` | `en/...` | 本地原创 |

侧边栏配置：`config.mts`（zh）、`en/config.mts`（en）。CLI 区的侧边栏会被同步脚本自动更新，每次同步都要 review 其 diff。

### 构建 / 预览 / 部署

- 开发预览：`npm run dev`（VitePress，默认 5173，端口占用时自动递增，无需处理）。
- 构建：`npm run build`，产物在 `.vitepress/dist`。
- 锚点校验：`node scripts/check-anchors.mjs <root>`（用 VitePress 真实 slugify 规则校验 md 内 `#anchor` 链接）。
- 部署（Vercel）：`vercel.json` 指定 `outputDirectory: .vitepress/dist`、`cleanUrls: true`，并把 `/code/docs/:path*` 重写回站点根；尾斜杠 URL 307 到无斜杠版本（MR !166 中 `f8e009a` 等三个 commit 修过这块，改 vercel.json 时注意回归）。
- 部署（自建 k8s，备用通道）：`make deploy`（= `prepare` → docker build/push → `update-k8s` 改 `k8s/{deva,prod}/deployment.yaml` 镜像 tag → commit+tag+push）。镜像仓库 `msai-cn-beijing.cr.volces.com/agent/kimi-coding-docs`。nginx 层在 `nginx.conf` 里维护了大量旧路径 301 重定向（CLI 文档历次改目录的兼容），**改目录结构时必须同步加 nginx 重定向**。
- 同步脚本：`node scripts/sync-kimi-code-cli-docs.mjs --allow-dirty`（或 `make sync-kimi-code-cli-docs`）；一键同步+MR+预览：`scripts/sync-and-preview.sh`；脚本测试：`node --test scripts/sync-kimi-code-cli-docs.test.mjs`。

### 图片资源约定

- 静态资源统一放 `public/images/`，按产品线/语言分目录：`kimi-code-cli/`（同步脚本从上游 `docs/media/` 拷贝而来）、`kimi-code-desktop/`、`zh/`、`en/`、`community/` 等。
- 桌面端截图命名：`home.jpg`、`login.jpg`、`qs-NN.jpg`（quickstart）、`ui-NN.jpg`（界面说明）；流程示意图用 svg（如 `using-desktop-flow.svg`）。

### 写作总规范

用户级 skill `~/.agents/skills/kimi-docs-style/SKILL.md`：**事实保真 > 内容必要性 > 结构扫读 > 措辞简约**。要点：先判断页面职责（概览/指南/参考/配置/FAQ）；一条事实只设一个权威出处，其他页面摘要+链接；参考页默认全保留参数与限制；参考页必须有顶部导航总表；链接锚点要精确到小节并验证实际生成的锚点。

---

## 2. 核心业务逻辑与决策规则

### R1. 发布边界：已发布文档不得领先于 CLI 最新已发布版本

- **规则**：每次同步 CLI 文档时，把变更拆成「已发布（released）」与「main 领先（main-ahead）」两部分，只发布前者；后者回退（`git checkout origin/main -- <files>`，新页面直接 `rm`），等对应版本发布后再纳入。
- **为什么**：上游 `main` 在两个 release 之间会积累「代码已合并但版本未发布」的文档（实验功能转正、新 API 字段、行为改写）。原样发布会让站点描述用户拿不到的行为。
- **判定方法**：
  1. 看同步后 `release-notes/changelog.md` 顶部版本，对比 `gh api repos/MoonshotAI/kimi-code/releases --jq '.[0].tag_name'`。
  2. 「diff 存在但 changelog 顶部版本没变」是最典型的信号（内容改了但没有版本号）。
  3. 对存疑 PR，用 release body + compare API（`ahead_by`/`behind_by`）确认是否被 tag 包含。实例：上游 PR #3787 不在 release notes 正文，但经 compare 确认包含在 v2.0.0 tag 内 → 算已发布。
  4. 晚到的文档可以收：功能已随某版本发布、文档页在版本之后才合入上游 main（如 Remote Control 指南，功能在 v0.39.0 发布、页面晚于 v0.39.1 合入）→ 同步该页并补 What's New 链接。
  5. 单文件同时含已发布/未发布改动时，先整体回退再手工重放已发布部分。
  6. **不确定时默认压住不发，并问用户。**
- **配套义务**：被暂缓的上游变更必须列在 MR 描述里，让版本发布后的下一次同步知道要收它们；What's New 从不为未发布功能写条目。
- **出处**：`.agents/skills/sync-kimi-code-cli-workflow/SKILL.md` 第 3 步；本次会话决策 #1。

### R2. datasource.md 等上游页面不上线

- **规则**：上游每次同步都会重新带来 `datasource.md`（及未来类似的不发布页面），每次同步后都要删文件、并从 `config.mts` / `en/config.mts` 移除侧边栏条目，然后再提交。
- **为什么**：同步脚本逐字镜像上游 `docs/` 并自动更新侧边栏，删除不是一次性的，是每次同步的固定动作。
- **出处**：SKILL.md 第 4 步与 Common Mistakes；本次会话决策 #2。
- **对照**：goal mode 页面相反——见 R3。

### R3. goal mode 页面保留但不回加侧边栏；链接指向 interaction 页锚点

- **规则**：自 v0.43.0 同步（2026-09-14）起，上游从侧边栏移除了 `guides/goals` 但保留页面文件。每次同步都会继续镜像 `guides/goals.md`——这是预期，**不要删页面，也不要把侧边栏条目加回去**。所有指向 goal mode 的链接（含 What's New）统一指向：`/kimi-code-cli/guides/interaction#目标模式`（zh）、`/en/kimi-code-cli/guides/interaction#goal-mode`（en）。
- **出处**：SKILL.md Notes（v0.43.0 同步记录）。

### R4. CLI 文档是上游镜像，本地直接改会被覆盖

- **规则**：内容修改必须先去上游仓库 `MoonshotAI/kimi-code` 的 `docs/` 提 PR。若某处本地改动在上游 PR 合入前必须保持线上可见，把它 cherry-pick 回同步分支，并在 MR 描述中注明。
- **为什么**：同步脚本逐字镜像上游，本地独有的改动会在下次同步时被静默还原。
- **案例**：本地给 `web.md` 补的斜杠命令表格（commit `e80fe6d`）在 2026-09-14 的同步中丢失。
- **出处**：SKILL.md Notes；本次会话决策 #3。

### R5. What's New 编辑规则

- **条目选择**：minor 版本给条目——2–3 个用户影响最大的功能，各为 `#### 标题` + 一段描述，段尾 `→ [页面](/path#anchor)`（无合适页面可省链接）；末尾「此外：…/ Also in this release: …」一行只放精选的 1–2 个其余修复/改进，**绝不枚举全量 changelog**。
- **patch 版本（x.y.z）不单列条目**；仅当 patch 带关键用户可见修复时，折一句进最近 minor 条目的「此外」行。完整记录以同步的 changelog 页为准。
- **版本标题结构**（不可改回 `<div class="wn-version">`）：

  ```markdown
  ## <span class="ignore-header">v0.13.0</span> <span class="wn-date">2026 年 6 月 10 日</span>
  ```

  页面前言设 `outline: 2`，右侧大纲每个版本只显示日期（`ignore-header` 把版本号从大纲文本剔除；`####` 功能标题不进大纲）。
- **徽章**：全页只有一个「最新 / Latest」徽章（`<span class="wn-badge">`），加新条目时把旧条目的徽章移除。
- **日期格式**：zh `2026 年 6 月 10 日`；en `June 10, 2026`。
- **锚点校验**：每次同步后跑 `scripts/check-anchors.mjs` 校验全部锚点，**包括历史条目**——上游改标题会破坏旧锚点（案例：`## 目标模式（实验功能）` → `## 目标模式` 使 `#目标模式-实验功能` 失效）。VitePress slug 规则：小写、空格→`-`、`&`→`--`。
- **中英对等**：两个文件条目与链接一致；zh 链接无前缀，en 链接带 `/en` 前缀。
- **提交分离**：同步结果单独一个 commit（`docs: sync Kimi Code CLI docs to vX.Y.Z`），What's New 更新另一个 commit（`docs: update what's new for vX.Y.Z`），便于分开审阅。
- **出处**：SKILL.md 第 4 步与 Common Mistakes；本次会话决策 #4。

### R6. 功能是否上线，以产品方确认为准；官宣文案不算证据

- **规则**：写文档前对每个「功能是否存在/可用」的断言找产品方确认。代码里存在、官宣文案提到，都不等于用户可见。
- **案例（双向）**：Desktop 官宣文案提到 tower，但产品方确认客户端尚未支持 → 不写入文档（commit `771fffb`）；目标模式曾被误删，产品方确认支持 → 恢复（commit `3559f85`）。
- **出处**：本次会话决策 #5；项目级 AGENTS.md 亦有同原则（「代码里存在的功能不等于用户可见功能」）。

### R7. UI 描述必须实机验证

- **规则**：桌面端（及任何 GUI 产品）的 UI 断言，用 Computer Use（`mcp__plugin-kimi-cu_mac__*` 工具）在真实应用里核对后再写，不凭代码或想象。
- **本次验证结论（2026-09，以此为基线）**：右侧面板可开标签只有四类：改动 / 浏览器 / 终端 / 侧边聊天；后台 Agent 运行时会动态打开任务详情标签页（显示模型、思考强度、执行摘要、思考过程、工具调用）；**没有**「思考与压缩」面板、**没有**「Agent 与子代理」汇总面板、**没有**「接管」按钮、上下文压缩无 UI 展示。文档已据此修正（commit `89d5e29`）。
- **出处**：本次会话决策 #6。

### R8. 文案语气边界：文档是手册，不是营销稿

- **规则**：不模仿官宣文案的营销语气（卖结果、用口号）。但每节导语以用户目的开头——先说能完成什么，再讲机制。
- **出处**：本次会话决策 #7。

### R9. 信息组织按功能类型，不按 UI 区域

- **规则**：章节按「用户要完成的任务类型」划分，而不是把同一 UI 区域的功能堆成一节。
- **案例**：「使用桌面端」原「审查改动」一节把右侧面板所有功能堆在一起；但侧边聊天是讨论、后台 Agent 详情是跟踪，都不是审查。重组后（commit `f93117f`）：后台 Agent 详情 → 管理后台任务；侧边聊天 → 追问与调整方向；Git 状态并入审查改动（去掉与「改动」重复的描述）。
- **出处**：本次会话决策 #8。

### R10. 术语一致性（详见第 4 节）

- 浏览器插件 v2.0.0 起更名 **Kimi Browser Extension**，所有文档同步更新（含 desktop 文档插件节，原名 Kimi WebBridge）。
- **侧边聊天**是 UI 实际名称（不用「侧边提问」）。
- 桌面端登录按区域分流：国内 kimi.com / 海外 kimi.ai，不写「均可登录」（commit `ec8b8ab`）。
- **出处**：本次会话决策 #9。

### R11. 文档改动一律走分支 + MR，不直推 main

- **规则**：任何文档改动都开分支提 MR。
- **案例**：会员概述补充桌面端的提交 `3275468` 直推 main 后被 `58a1a08` revert，改走 `docs/membership-desktop-overview` 分支重新提交。
- **出处**：本次会话决策 #10；`git log origin/main` 可见 revert 记录。

### R12. MR 组织与提交身份

- **规则**：多条相关工作流可合并为一个 MR（用户要求简化时），但 MR 描述必须按工作流分节，便于审阅。
- **提交身份**：commit author/committer 必须是用户本人（`wenhua020201-arch` / `wenhua020201@gmail.com`）。绝不加 `Co-Authored-By` 行；绝不在 commit message、PR 描述、文档、注释中暴露 AI 身份。提交前先确认 `git config user.name` / `user.email`。
- **出处**：本次会话决策 #11；用户级 AGENTS.md 硬性要求。

### R13. 预览确认后才推送

- **规则**：同步类改动在本地 dev server 截图核对（What's New 中英两页：布局、徽章、右侧大纲每版本一条日期、功能标题不入大纲；新增内链逐一验证目标页与锚点存在），把截图和本地 URL 给用户看过、得到确认后才 push / 建 MR。
- **出处**：SKILL.md 第 5 步与 Common Mistakes（"Pushing before the user confirms the preview"）。

### R14. 「更新 mr」的语义

- **规则**：已 push 过分支后用户说「更新 mr」，意思是把最新 commit push 到既有分支，不新建 MR。
- **出处**：SKILL.md Notes。

### R15. 会员新套餐背景（2026-09 已上线）

- **事实**：`docs/membership-new-plans` 已合入 main（merge `896f02b`）。新套餐取消每周额度限制，仅保留 5 小时滚动窗口；Go 档无 coding 额度，Plus 及以上可用 Kimi Code；老套餐（Legacy）不受影响。相关 stash 微调已被线上内容覆盖，无需再应用。
- **配套表述**：档位统一写「Allegretto / Pro 及以上」（`764544b`）；开放平台 Base URL 按区域区分（见第 4 节）。
- **出处**：本次会话决策 #12；`git log origin/main` 会员系列提交。

### R16. 同步脚本使用要点

- 必须带 `--allow-dirty`，否则工作区不干净时脚本中止。
- 建 MR 需要环境变量 `GITLAB_TOKEN` 或 `GITLAB_PRIVATE_TOKEN`；没有就把 MR 创建链接给用户，并可询问是否用 Kimi WebBridge 打开浏览器协助填单（daemon：`~/.kimi-webbridge/bin/kimi-webbridge status`，HTTP 端口 10086）。
- **出处**：SKILL.md 第 1、6 步与 Common Mistakes。

### R17. 中英文一致是最基本的要求

- **规则**：任何文档改动（新增、修改、删除）必须中英双语同步：小节结构、条目、链接、图片一一对等，翻译不是摘要。改完必须逐节对照检查另一语言版本，不能只改被指出的那句。截图也要语言对应（英文页用英文界面截图，图片放语言专属目录，如 `public/images/kimi-code-desktop/en/`）。
- **为什么**：双语站点，用户按各自语言查看；中英文不一致本身就是 bug，且构建不会报错，只能靠人工对照发现。
- **案例**：2026-09-18 一致性检查（MR !169）发现四处：英文版缺官方模型/会员段落、中文版缺三节（Continue exploring / Common commands / 桌面端和命令行的关系）、中文版任务模式条目缺 CLI 链接、登录与连接模型分节结构不一致；英文页截图替换（MR !168）。
- **出处**：2026-09-18 会话决策；SKILL 风格指南「zh/en 与来源」。

### R18. 预览分支（docs/\*-preview）不进生产

- **规则**：合入 `docs/*-preview` 预览分支的修复不会上线，必须另外向 main 提 MR。评审 MR 时先确认目标分支是 main。
- **案例**：MR !156（英文下载卡片修复 `7304a8f`）合入 `docs/desktop-cards-preview` 后未进 main；随后的 `docs/desktop-combined-159-161` 从旧基础重写英文页，线上回到坏样式，直到 MR !167 重新修复（2026-09-18 会话调查结论）。
- **出处**：2026-09-18 会话决策。

### R19. 长生命周期合并分支重写文件前先同步 main

- **规则**：跨多天/多 MR 的整合分支在重写文件前，先 merge 或 rebase 最新 main，避免用旧基础覆盖刚合入的修复。
- **案例**：`425842a`（docs/desktop-combined-159-161）用不含 !156 修复的旧基础重写 `en/kimi-code-desktop/getting-started.md`，导致 !156 的成果丢失。
- **出处**：2026-09-18 会话决策。

### R20. Desktop 版本更新的信息源与写法

- **规则**：桌面端发新版后，changelog 条目以两个来源交叉写成——GitHub `MoonshotAI/kimi-code-app` 的 release notes（全量 PR 列表，需翻译改写为用户语言、剔除内部项）和飞书 wiki「Kimi Code Desktop Changelog」（产品方用户向摘要，安全修复等口径以它为准）。using-desktop 等功能页只收产品方 changelog 确认的用户可见功能；修复类条目同步删掉功能页里对应的旧限制描述（如有）。
- **为什么**：GitHub 全但含 chore/ci/debug 等内部项；飞书是产品方口径但较简，两者互补。
- **出处**：2026-09-23 v1.0.3 同步会话（docs/desktop-1.0.3）。

---

## 3. 工作流速查

### CLI 文档同步（全流程）

```bash
git checkout main && git pull --ff-only
git checkout -b sync-kimi-code-cli-docs-$(date +%s)
node scripts/sync-kimi-code-cli-docs.mjs --allow-dirty
git status --porcelain        # 无变更 → 报告"已是最新"，只走预览
```

然后：R1 拆分 released/main-ahead → R2 删 datasource.md 等新页面并清侧边栏 → 提交 sync commit → 按 R5 更新 What's New（中英）→ `node scripts/check-anchors.mjs` → `npm run dev` 截图核对 → **用户确认后** push、建 MR（R13、R16）。

### 本地原创页面改动（会员、桌面端等）

开分支 → 写作遵循 kimi-docs-style + R6/R7/R8/R9 → 双语对等 → 预览验证 → MR（R11、R12）。

### 预览与验证

- `npm run dev` → `http://localhost:5173/code/docs/...`（注意前缀）。
- What's New 两页：`/code/docs/kimi-code/whats-new`、`/code/docs/en/kimi-code/whats-new`。
- 锚点：`node scripts/check-anchors.mjs <root>`；VitePress slug：小写、空格→`-`、`&`→`--`。

### 部署

- 线上走 Vercel（main 合并即部署）；`vercel.json` 的 rewrites/redirects 改动需回归测试 `/code/docs` 与尾斜杠两种入口。
- 备用：`make deploy`（docker + k8s）；改目录结构时同步维护 `nginx.conf` 的旧路径重定向。

---

## 4. 术语与命名约定

| 约定 | 正确写法 | 不要写 | 备注 |
| --- | --- | --- | --- |
| 浏览器插件 | Kimi Browser Extension | Kimi WebBridge（旧名） | v2.0.0 起更名，全站统一 |
| 桌面端右侧面板标签 | 侧边聊天 | 侧边提问 | 以 UI 实际名称为准 |
| 桌面端登录 | 国内 kimi.com / 海外 kimi.ai，按区域分流 | 「均可登录」 | commit `ec8b8ab` |
| 开放平台 Base URL | 国内 `api.moonshot.cn/v1`；海外 `api.kimi.ai` | 混用或只列一个 | main 上 `b3d5129`~`a78a73c` 一系列 fix 的最终结论：表格统一列出两个地址，每地址一行 |
| 会员档位 | 新：Allegretto / Pro /（Go 档无 coding 额度）；老：Legacy | — | 表述统一为「Allegretto / Pro 及以上」（`764544b`）；1M 上下文说明新老档位并列（`e1633af`） |
| What's New 徽章 | 「最新」（zh）/「Latest」（en），全页唯一 | 多个徽章 | R5 |
| 分支命名 | `sync-kimi-code-cli-docs-<timestamp>`、`docs/<topic>` | 直推 main | R11 |
| commit 风格 | `docs: ...` / `docs(scope): ...` / `fix(docs): ...` / `chore: bump deployment to <sha>` | 含 AI 身份的任何署名 | R12 |

---

## 5. 如何持续积累

1. 新规则追加到第 2 节，编号递增（R17、R18…），格式固定为四要素：
   - **规则**：可直接执行/判断的一句话（必要时展开步骤）。
   - **为什么**：业务原因，一句话。
   - **证据/案例**：commit、文件名、对话结论，能复核。
   - **出处**：文件路径（带行号更好）、MR 号、或「YYYY-MM-DD 会话决策」。
2. 术语变化追加到第 4 节表格。
3. 每次追加在下方变更记录加一行。
4. 规则失效时不要删，标注「（已废止，YYYY-MM-DD，原因）」保留历史。
5. 与本文件冲突的更具体规则，以 `.agents/skills/sync-kimi-code-cli-workflow/SKILL.md` 和 `~/.agents/skills/kimi-docs-style/SKILL.md` 为准——本文件是索引与决策记录，那两份是操作细则；改了行为要同步改那两份。

### 变更记录

- 2026-09-18：首次建立。收录 R1–R16：发布边界、datasource.md、goal mode 链接、上游镜像原则、What's New 规则、功能上线以产品确认为准、UI 实机验证、文案语气、按功能组织、术语一致性、分支+MR 流程、MR 组织与提交身份、预览确认后推送、「更新 mr」语义、会员新套餐背景、同步脚本要点。来源：当日会话决策 12 条 + sync-kimi-code-cli-workflow SKILL.md + main 近期提交历史（会员新套餐系列、桌面端文档 docs/desktop-combined-159-161、Base URL 区域化系列、3275468/58a1a08 直推 revert 事件）+ MR !166（docs/desktop-launch-membership：CLI 同步 v2.0.0、Desktop 发布文档、会员新套餐更新）。
- 2026-09-18：追加 R17（中英文一致是最基本要求，MR !167–!169 一致性工作）、R18（预览分支不进生产）、R19（长生命周期分支先同步 main）。来源：当日 MR 156 调查与中英一致性检查。
- 2026-09-23：记录 Desktop 版本更新的两个信息源地址（GitHub `MoonshotAI/kimi-code-app` releases、飞书 wiki「Kimi Code Desktop Changelog」`UVhBw4eD7ikTtNktF55ciCX4nVc`），并追加 R20（Desktop 版本更新写法）。来源：v1.0.3 同步会话（docs/desktop-1.0.3）。
