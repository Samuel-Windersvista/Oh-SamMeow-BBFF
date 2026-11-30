# Oh-My-BBFF × 本机 DSH 配置兼容性评估

- 评估日期：2026-11-21
- 评估对象：本工作区 `Oh-SamMeow-BBFF`（发布名 `oh-my-bbff` 1.0.1，含 Widgets / Team / Memory / Scope / Superpowers 五个成员包）
- 本机环境：DeepSeek Harness Desktop **0.2.2-rc.5**，profile `desktop`，Windows x64，`DSH_HOME=C:/Users/Winde/.dsh`
- 方法：静态审查仓库源码与文档 + 读取本机 DSH 安装包、profile 清单和现有插件；**本次没有实际安装，也没有改动 profile**

---

## 0. 结论

**能装，但不建议把“整套 bundle + 默认设置”直接装进现在的 `desktop` profile。**

版本门槛是通过的：BBFF 要求 `dsh >= 0.2.2-rc.2`，本机是 `0.2.2-rc.5`。真正的问题不是“装不上/跑不起来”，而是四类差异：

1. **证据基线落后一个 RC**：BBFF 1.0.1 的适配层是按 `0.2.2-rc.2` 逐包验证的，本机所有原生包都是 `0.2.2-rc.5`，适配器的版本校验会大面积报“未在当前 DSH 版本上验证”。
2. **预设不匹配**：BBFF Team 只支持 `standard` / `cordis` 预设，而你的 profile 把 `selectedDefault` 设成了 `ptc`；当前会话的工具面（`run_code` 为唯一直接入口）也符合 ptc。
3. **三个“重复”**：记忆（`dsh-plugin-memory` vs BBFF Memory）、技能（3 个同名方法论技能会被遮蔽）、团队语义（BBFF Team 会改变原生 subagent/list_agents 的行为）。
4. **会改你的 profile patch**：BBFF Memory 的“instruction budget”会重写 `cordis.patch.yml`，而你这份 patch 是手工维护的（权限预设、QQ 配置、预设选择都在里面）。

### 模块级速览

| 模块 | 与当前配置的兼容性 | 判断 |
|---|---|---|
| Widgets（家族根、状态面板、设置） | 较高 | 服务依赖都满足；主要风险是与 `dsh-better-sidebar` 的 UI 叠加，属可接受 |
| Scope（按工作区可用性） | 较高 | 默认不建规则就不生效；但一旦配错会隐藏你的知识库 MCP / 技能 |
| Superpowers（8 个方法技能） | 低 | `brainstorming` / `writing-plans` / `test-driven-development` 与你现有市场技能同名，BBFF 会以更高优先级遮蔽 |
| Team（角色化团队） | 低—中 | 当前 `ptc` 预设下官方明确“will not work”；需切 `standard` 或 `cordis` |
| Memory（常驻/路由记忆 + Dreaming） | 低 | 与 `dsh-plugin-memory` 是两套独立记忆：目录不同、注入不同、写入协议不同，会形成双重指令层 |

**推荐路径**：先只装 `oh-my-bbff-widgets` + `oh-my-bbff-scope` 试水；要用 Team 就再加 `oh-my-bbff-team` 并在 `standard` 预设的新会话里用；Memory 和 Superpowers 默认不装，或装了立刻禁用。

---

## 1. 你的现状基线

### 1.1 DSH 与 Profile

| 项 | 值 | 来源 |
|---|---|---|
| DSH Desktop | `0.2.2-rc.5` | `resources/runtime/primary-runtime/runtime.json` |
| 运行时 Node / pnpm | Node `24.21.0` / pnpm `11.28.5` | 同上 |
| 系统 PATH | Node `24.14.1` / pnpm `10.12.4`（Corepack） | `node -v` / `pnpm -v` |
| 活动 profile | `desktop` | `C:/Users/Winde/.dsh/profiles/desktop` |
| 权限默认 | `danger-full-access` | `cordis.patch.yml` L112–125 |
| 预设选择 | `default: standard`，`selectedDefault: ptc` | `cordis.patch.yml` L134–138 |

Profile 当前 bundles（16 项）：`dsh-base`、`dsh-web-app`、`dsh-experimental-auto-review`、`dsh-experimental-inspector-profile`、`dsh-experimental-session-titles-bundle`、`dsh-experimental-plugin-market-bundle`、`dsh-skill-studio`、`dsh-experimental-terminal-bundle`、`dsh-experimental-session-search`、`dsh-experimental-ralph-bundle`、`@weibaohui/skills-management`、`@alpacachen/dsh-kanban`、`@michengai/dsh-skills-manager`、`dshmarket`、`dsh-better-sidebar`、`dsh-plugin-memory`。

依赖里还有 `@tencent-connect/dsh-qqbot@0.5.5`，但**不在 bundles 列表**，patch 末尾另有一条 `im-qqbot` 的 `disabled: true`（`cordis.patch.yml` L139–140）。也就是说 QQ 通道现在是关的，但插件已安装。

### 1.2 现有插件各自占的坑

| 插件 | 干什么 | 与 BBFF 的关系 |
|---|---|---|
| `dsh-plugin-memory` 0.19.5 | 启动注入 `~/.memory/SOUL.md + MEMORY.md + index.md`，注册 `memory` 技能，带 digest 提醒、recall 提醒、tone 指南 | 与 BBFF Memory 功能重叠，但**存储目录不同**：它用 `~/.memory`，BBFF 用 `$DSH_HOME/memory` |
| `dsh-skill-studio` 0.3.1 | 技能工作台，编辑 `~/.agents/skills`，管理 frontmatter | BBFF Superpowers 是运行时技能，不落盘，工作台只能看不能按文件管 |
| `@weibaohui/skills-management` 0.9.3 | 技能市场/安装/停用，市场货架 rank 500 | BBFF 运行时技能 rank 250，同名时 BBFF 胜出 |
| `@michengai/dsh-skills-manager` 1.2.23 | 另一套技能来源/策略覆盖 | 同上，多一个技能入口 |
| `@alpacachen/dsh-kanban` 1.10.0 | 看板卡片 | 与 BBFF 的 Team/Goal 卡片概念重叠，但工具名不冲突（`kanban_*`） |
| `dsh-better-sidebar` 0.32.1 | 原生右栏 + 自绘底栏 | BBFF Widgets 也往 sidebar/layout 注入卡片，属于 UI 叠加 |
| `dshmarket` 1.73.19 | 插件市场 | 与 BBFF 的 Discover 索引不冲突；装 BBFF 可以用它，也可以直接 Add plugin |

### 1.3 技能来源与优先级（这是同名冲突的关键）

本机 DSH 的技能解析是“rank 小者胜”：

- `dsh-skill-filesystem`：项目 `.dsh` = 100，项目 `.agents` = 200，自定义目录 = 300，用户 `~/.dsh/skills` = 400，用户 `~/.agents/skills` = 500。
- 运行时注册的技能：`RUNTIME_RANK = 250`。
- `skills-management` 的市场货架：`RANK_MARKET = 500`，用户安装项 `RANK_INSTALLED = 100`。

你现在的 `brainstorming`、`writing-plans`、`test-driven-development` 来自市场货架（`~/.dsh/skills-management/market/skills/...`），rank 500。BBFF Superpowers 是运行时技能，rank 250。**因此装 BBFF 后，这三个名字在模型目录里会被 BBFF 版本顶掉**，而且是静默的，只在 DSH 日志里留一条 “ignored because a higher-priority skill already exists”。

---

## 2. BBFF 会往系统里加什么

| 成员包 | 注入的服务 | 新增模型工具 | 新增技能 | 落盘数据 |
|---|---|---|---|---|
| Widgets | `webServer`、`agents`、`goals`、`sessionQuery`、`tools`（通过 family 契约） | `read_user_notes` | 无 | `$DSH_HOME/oh-my-bbff-widgets` |
| Team | `tools` | 14 个 `bbff_team_*` | 无 | `$DSH_HOME/oh-my-bbff-team`（roles、bindings、ledger.sqlite） |
| Memory | `workingDirectory`、`webServer`、`tools` | 8 个 `memory_*` + 7 个 `dream_*`（梦境会话内） | `update-memory`（写入 `$DSH_HOME/skills/update-memory/SKILL.md`） | `$DSH_HOME/oh-my-bbff-memory`、`$DSH_HOME/memory` |
| Scope | `tools` | 无 | 无 | `$DSH_HOME/oh-my-bbff-scope` |
| Superpowers | `skills` | 无 | 8 个运行时技能 | 包内 `skills/`，不落盘 |

Superpowers 的 8 个技能：`bbff-team-leading`、`bbff-team-member`、`brainstorming`、`independent-review`、`systematic-debugging`、`test-driven-development`、`verification-before-completion`、`writing-plans`。

工具面总计最多约 30 个（根会话 1 + 8 + 14，梦境会话再加 7）。对上下文和工具目录来说不是小数。

---

## 3. 逐项兼容性判断

### 3.1 版本门槛：通过

- BBFF 所有包声明 `engines.dsh >= 0.2.2-rc.2`（`packages/oh-my-bbff/package.json`、各成员包 `package.json`）。
- 本机 `0.2.2-rc.5` 满足该范围；DSH 不会因为引擎范围把 BBFF 禁用。
- 运行时 Node 要求 `>=24.9`，DSH 自带 `24.21.0`，满足。

### 3.2 原生服务/API：基本通过

我核对了 BBFF 依赖的原生能力在当前 `0.2.2-rc.5` 中仍然存在：

- `dsh-agent-team`、`dsh-tool-agent-team`、`dsh-agent-preset`、`dsh-agent-preset-registry`、`dsh-scope`、`dsh-tools` 都在安装包内。
- `agentPresets.composedPreset(ctx)` 仍存在（Team 的预设校验用它）。
- `agent.model.select()` 仍存在（Team 切换成员模型用它）。
- `ctx.tools.register`、`ctx.skills.registerProvider`、`ctx.webServer.register` 都是现有插件在用的接口。

### 3.3 适配器证据基线：不通过（这是最重要的一条）

BBFF 的 SDK 适配器把每个约定绑定到“拥有该约定的原生包 + 已验证版本”，例如：

- `packages/oh-my-bbff-sdk/DSH_ADAPTER.md`：FROZEN v1.6，2026-11-08，按 `0.2.2-rc.2` 重新读取和验证；74 行原生工具覆盖、178 个注册点。
- `packages/oh-my-bbff-sdk/dsh-adapter.js` L3013：版本校验是 `basis.verifiedPackageVersions.includes(version)`，**精确匹配，不是范围匹配**。
- 同一文件 L2955 起：`selfCheck()` 对每条 applicable 约定做版本检查；不匹配就记一条 `not-verified-on-owning-package-version`，`complete: false`。

本机所有原生包都是 `0.2.2-rc.5`，而 BBFF 的已验证列表是 `0.2.2-rc.2` / 更早。结果：

- 功能通常还能跑（它只降级“该包拥有的推断”，不是整插件禁用）；
- 但 BBFF 面板里会有大量“未在当前 DSH 版本上验证”的诊断；
- 依赖适配器证据完整性的视图/动作（资源地址、指令加载回执、保留组合覆盖等）可能显示 unavailable / incomplete；
- 这是一次**未做回归验证的 RC 升级**，不能当作“官方已验证兼容”。

### 3.4 预设：不通过（Team 当前不可用）

- BBFF Team 的支持列表硬编码为 `['standard', 'cordis']`（`packages/oh-my-bbff-team/lib/preset-requirement.js` L6）。
- 你的 profile 是 `selectedDefault: ptc`（`cordis.patch.yml` L134–138）。
- 官方文档也写明：只支持 `standard` 和 `cordis`（Creator），其他预设会警告 Team 不能正常工作（`docs/KNOWN-LIMITATIONS.md` L55–56）。
- 当前会话的工具面（`run_code` 是唯一直接入口、其他工具通过 SDK 调用）正是 ptc 的形态。

影响：Team 的 hire / dispatch 会返回警告，角色会继承 ptc，权限/工具遮蔽在 PTC 执行路径上不可靠。**要评估 Team，必须新建 `standard` 或 `cordis` 预设的会话。**

### 3.5 安装环境：通过，但要用 GUI 安装器

- pnpm 在 PATH 上（`C:/Program Files/nodejs/pnpm.CMD`，10.12.4）。DSH 运行时装的是 11.28.5，读 `lockfileVersion 9.0` 没问题。
- 建议用 **Plugins → Add plugin**（走正在运行的 DSH server 的包管理器），不要用另一个 pnpm 版本在 profile 里手工装，避免 “unexpected-store” 类错误（`docs/KNOWN-LIMITATIONS.md` L44–47）。
- 不要同时装 bundle 和单包；二者混装虽然能收敛，但实际运行的版本可能不是你以为的那个（同文件 L31–33）。

---

## 4. 具体差异清单

### D1 版本证据基线：rc.2 → rc.5

| | 你 | BBFF 期望 |
|---|---|---|
| DSH | 0.2.2-rc.5 | 验证于 0.2.2-rc.2 |
| 原生包版本 | 全部 0.2.2-rc.5 | `verifiedPackageVersions` 精确包含 rc.2 |
| 结果 | 可加载，但适配器 complete=false | 面板大面积“未验证” |

**处理**：把它当“可用但未认证”。装完先看 BBFF 设置/诊断里的版本提示；不要在生产会话里直接依赖它的高级诊断能力。

### D2 预设：ptc vs standard/cordis

**现象**：Team 的预设检查会给出 “This will not work with this preset”。

**依据**：`preset-requirement.js` L6–7、L34–36；`cordis.patch.yml` L134–138；`KNOWN-LIMITATIONS.md` L55–56。

**处理**：Team 只在 `standard` / `cordis` 会话中使用；日常编码继续用 ptc。不要为了 BBFF 把全局默认预设改掉——那会影响所有会话的工具面。

### D3 记忆：两套独立体系

| | `dsh-plugin-memory` | BBFF Memory |
|---|---|---|
| 默认目录 | `~/.memory`（`memoryDir` 默认） | `$DSH_HOME/memory`（`defaults.json` L59–60） |
| 注入内容 | `SOUL.md`、`MEMORY.md`、`index.md`，上限 14000 字符（profile 配置） | 自己的 memory 目录；默认 `full` 模式，预算为上下文窗口的 10%（`defaults.json` L75、L98） |
| 写入协议 | 模型按 `MEMORY.md` 的 remember/digest 协议直接改文件 | `memory_write` / `memory_delete` / `agentsmd_write`，梦境会话 `dream_stage` / `dream_commit` |
| 后台行为 | digest 提醒（2 小时）、recall 提醒 | Dreaming Resident，默认每 6 小时唤醒（`defaults.json` L145–160） |
| 技能 | 注册 `memory` | 注册 `update-memory`（写到 `$DSH_HOME/skills`） |

关键点：**默认不共享数据**。BBFF 不会读 `~/.memory`，所以不会直接改你的 SOUL；`$DSH_HOME/memory` 现在也不存在（我核对过），首装基本是空库。

但会有**双重指令层**：一个说“收尾必须 digest 写回 ~/.memory”，另一个说“写入要经过 dream_stage/commit，写不写都正常”。两个都往系统提示里塞记忆规则，模型容易选错存储，或者两边都写一遍。Dreaming 还会每 6 小时跑一个后台会话，消耗模型额度。

**处理**：保留 `dsh-plugin-memory` 作为唯一记忆正本；BBFF Memory 不装，或装了就禁用。不要把它指到 `~/.memory`——它的整文件改写/归档语义不适合 SOUL/index 这种结构。

### D4 技能：3 个同名，BBFF 会静默遮蔽

- 现有市场技能：`brainstorming`、`writing-plans`、`test-driven-development`（还有 `tdd`）。
- BBFF Superpowers 提供同名三项，rank 250；市场货架 rank 500。
- 原生解析规则：同层内 rank 小者胜，重复项记 warning 后丢弃（`dsh-skill` 的 `collectLayer`）。
- 结果：模型调用到的是 BBFF 的版本，内容/流程与你现有市场版不同；技能管理器里仍能看到市场版，形成“列表里有、实际不是它”的错觉。

另外 5 个 BBFF 技能（`bbff-team-leading`、`bbff-team-member`、`independent-review`、`systematic-debugging`、`verification-before-completion`）与现有名字不冲突，但会新增 8 个技能目录项。

**处理**：如果现有市场技能是你调好的工作流，装 BBFF 后要么禁用 Superpowers，要么把冲突的三项从市场侧改名/移除，二选一，别让两套同名共存。

### D5 团队与子代理：语义重叠

BBFF Team 不是“再包一层 subagent”，它会改变根会话的行为：

- 原生 Agent Teams 关闭时：根是 **orchestrator**，派一次性角色子代理。
- 原生 Agent Teams 打开时：根是 **Team Leader**（原生名 `lead`），成员是持久化的角色成员，成员自己还能再派子代理。
- 在 BBFF 团队树里，原生 `list_agents` 被禁用，Lead 改用 `bbff_team_roster`（`KNOWN-LIMITATIONS.md` L57–59），因为原生实现会解码每个后代的 session log。

你的现有工作流（并行内容生产、superpowers 的 subagent 派发）依赖原生 `subagent` / `list_agents` / `send_message`。装了 Team 后，只有在**开启 Agent Teams 的会话**里语义才变；普通会话仍走原生。但一旦在这个会话里开了团队，原生面板和 BBFF 面板看到的东西会不一致。

**处理**：把 BBFF Team 当成“另一个工作模式”，只在专门会话里开；不要让内容生产/QQ 这类已有固定流程的会话进入团队模式。

### D6 Profile patch 会被重写（仅在你点“应用”时）

BBFF Memory 的 instruction budget 不是改自己的配置，而是：

1. 读安装目录里的 4 个原生预设（`cordis` / `minimal` / `ptc` / `standard`）；
2. 抽出其中 `@deepseek-ai/dsh-agent-instructions` 的 `maxBytes`；
3. 生成一个带 `# >>> oh-my-bbff-memory:preset-budget` 标记的块；
4. 原子替换 `cordis.patch.yml`，保留块外的“foreign”条目（`packages/oh-my-bbff-memory/lib/preset-budget.js` L18–19、L104–140）。

你的 patch 有 72 行，里面是手工维护的权限预设、`im-qqbot`、preset registry、better-sidebar、memory 配置。虽然它做了语义比较和 foreign 保留，**仍然是整文件重写**，而且会把 4 个预设的片段复制进 profile patch。官方也提醒：另一个插件安装后如果重新序列化 patch，会出现 drift（`KNOWN-LIMITATIONS.md` L20–22）。

**处理**：不要用 BBFF 的 “Apply instruction budget”。保持原生 `maxBytes: 65536`。如果一定要试，先备份 `cordis.patch.yml`，并逐行 diff 预览内容。

### D7 Scope：默认不生效，但配错会藏工具

Scope 是“可用性控制”，不是沙箱：

- 默认没有规则时，不改变任何东西；未知工作区可以设为 allow 或 hide。
- 规则按工作区匹配，路径是文本匹配，Windows 下大小写不敏感，不解析 junction/symlink。
- 会话的根作用域在启动时固定（`docs/KNOWN-LIMITATIONS.md` L99–104）。

你的工作区依赖 8 个知识库和 3 个 MCP。如果以后给某个工作区配了 hide 规则，可能把 `mcp__*` 或某个技能藏掉，而且诊断只在 Scope 面板里看得到。

**处理**：初始保持“未知工作区 = allow”，不建规则；等确实需要按项目隔离时再逐条加，并在目标工作区用 Scope 诊断核对。

### D8 QQ 通道：现在关着，别让它被 BBFF 污染

`im-qqbot` 在 patch 里是 `disabled: true`（L139–140）。如果以后重新打开：

- BBFF 的 Memory 注入、Team 教义、8+ 个 `memory_*` 工具会进入 QQ 会话；
- 你的 QQ `groupPrompt` / `directPrompt` 是围绕 Alice 人格和“2–5 行、不说来源”的渠道格式写的；
- 两套人格/记忆指令会打架，QQ 侧的行为稳定性会下降。

**处理**：BBFF 只装在 `desktop` profile、只在 GUI 用；QQ 要么继续用独立的 qqbot profile，要么保持关闭。

### D9 UI 叠加：不是功能冲突，是注意力冲突

- Widgets 往原生右栏/layout 注入 BBFF 面板和设置。
- `dsh-better-sidebar` 已经提供原生右栏 + 自绘底栏，还有自己的任务/子代理拓扑。
- 两者可以共存，但右栏会多一套卡片；BBFF 的 Team 卡片和 better-sidebar 的 subagent 拓扑会同时展示团队状态。

**处理**：先装 Widgets 看实际布局；如果卡片挤占太多，禁用 Widgets 的卡片或不用 better-sidebar 的任务页。

### D10 后台负载：Dreaming + 30 个工具

- Dreaming 默认 `dreamEnabled: true`、`dreamAutoWake: true`、每 6 小时一次（`defaults.json` L145–160）。
- 每次唤醒是一个独立会话，要读 delta、可能改写记忆、commit。
- 工具面新增约 30 个定义，系统提示和工具目录都会变长。

**处理**：如果装 Memory，先把 Dreaming 关掉，确认手动流程可用后再开；否则它会自己跑模型额度，而且你未必想要它改记忆。

---

## 5. 建议方案

### 方案 A（推荐）：最小组合试装

只装两个低耦合模块：

1. `oh-my-bbff-widgets`（家族根，必须先装）
2. `oh-my-bbff-scope`

不装 Team / Memory / Superpowers。这样：

- 不碰你的记忆正本；
- 不遮蔽任何技能；
- 不改预设；
- 只在右栏多一个状态面板和一套可用性设置。

如果面板正常、Scope 诊断正常，再决定要不要往下走。

### 方案 B：要用团队，再加 Team

在方案 A 基础上加 `oh-my-bbff-team`，并遵守：

- 只在**新建的 `standard` 或 `cordis` 会话**里使用 Team；
- 不要在 ptc 会话里 hire/dispatch；
- 不要把已有内容生产/QQ 会话切进团队模式；
- 接受 `list_agents` 在团队树内被 `bbff_team_roster` 替代。

### 方案 C：整套装，但装完立刻做三件事

如果你就是想完整体验：

1. **切预设**：BBFF 会话用 `standard`；日常继续 ptc。
2. **禁 Memory**：在 `cordis.patch.yml` 加一条
   ```yaml
   - id: oh-my-bbff-memory
     disabled: true
   ```
   或根本不装这个成员包。保留 `dsh-plugin-memory` 作为唯一记忆。
3. **处理技能冲突**：要么禁用 `oh-my-bbff-superpowers`，要么把市场侧的 `brainstorming` / `writing-plans` / `test-driven-development` 改名；不要两套同名共存。

另外：

- 不要点 “Apply instruction budget”；
- Scope 未知工作区保持 allow；
- 装完重启一次 DSH，确保后台 Dreaming（如果装了 Memory）不会沿用旧配置。

### 不建议的做法

| 做法 | 为什么不行 |
|---|---|
| 整套 bundle 直接装进 `desktop` 并保持默认 | 记忆双轨、技能遮蔽、Team 在 ptc 下不可用，三个问题同时出现 |
| 同时装 bundle 和单包 | 版本不可预期，官方明确不建议 |
| 把 BBFF Memory 指到 `~/.memory` | 它的整文件改写/归档语义会破坏 SOUL/index 结构 |
| 为了 BBFF 把全局默认预设改成 standard | 所有日常会话的工具面都会变，影响大于收益 |
| 在 QQ 会话里启用 BBFF | 人格/渠道格式与团队教义冲突 |

---

## 6. 操作顺序（如果要试）

1. **备份**（三件套）：
   - `C:/Users/Winde/.dsh/profiles/desktop/cordis.patch.yml`
   - `C:/Users/Winde/.dsh/profiles/desktop/package.json`
   - `C:/Users/Winde/.dsh/profiles/desktop/pnpm-lock.yaml`
2. 打开 **Plugins → Add plugin**，输入 `oh-my-bbff-widgets`，Install → Enable now。
3. 打开 BBFF 面板，确认：
   - 面板能加载；
   - 设置页能打开；
   - DSH 日志没有 loader error。
4. 再装 `oh-my-bbff-scope`，在 Scope 设置里确认“未知工作区”是 allow。
5. 如果要 Team：装 `oh-my-bbff-team`，新建 `standard` 预设会话，先试 `bbff_team_roles` 和一次 dispatch。
6. 如果要 Memory：装完先关 Dreaming，确认 `$DSH_HOME/memory` 和现有 `~/.memory` 是分开的，再决定是否使用。
7. 装完检查 `cordis.patch.yml` 只多了预期的 insert 行，没有被动过的权限/QQ 配置。

## 7. 验收清单

| 检查项 | 期望 |
|---|---|
| Plugins 页 | 只出现你装的那个包（bundle 只出现 `oh-my-bbff`；单包各自出现） |
| BBFF 面板 | 能打开，卡片不报错 |
| DSH 日志 | 无 `loader` / `engine` 错误；技能重复只有 warning |
| 预设 | BBFF Team 会话是 standard/cordis；普通会话仍是 ptc |
| 记忆 | `~/.memory` 内容未被改动；`$DSH_HOME/memory` 独立 |
| 技能目录 | 同名技能只有一套生效；模型调用到的是你想要的那套 |
| Scope | 目标工作区的知识库 MCP / 技能仍可见 |
| QQ | 仍为 disabled，或独立 profile 不受影响 |
| patch | 除新增行外，权限、qqbot、preset registry 原样 |

## 8. 回滚

1. 在 Plugins 页禁用/卸载 BBFF 相关包。注意：卸载 bundle 会连带移除五个成员包（`KNOWN-LIMITATIONS.md` L38–40）。
2. 用备份恢复 `cordis.patch.yml` / `package.json`，再让 DSH 重新加载。
3. 如果 BBFF Memory 已经改过 `$DSH_HOME/memory` 或写过 `update-memory` 技能：
   - 删 `$DSH_HOME/skills/update-memory`；
   - 按 BBFF Memory 的历史/归档恢复它改过的文件；
   - 不要动 `~/.memory`。

## 9. 证据索引

**工作区源码**

- 版本与引擎：`packages/oh-my-bbff/package.json`、各成员包 `package.json`
- 适配器精确版本校验：[`packages/oh-my-bbff-sdk/dsh-adapter.js:3013`](../packages/oh-my-bbff-sdk/dsh-adapter.js#L3013)、[`selfCheck`](../packages/oh-my-bbff-sdk/dsh-adapter.js#L2955)
- 适配器验证基线：[`packages/oh-my-bbff-sdk/DSH_ADAPTER.md`](../packages/oh-my-bbff-sdk/DSH_ADAPTER.md)
- Team 预设限制：[`packages/oh-my-bbff-team/lib/preset-requirement.js:6`](../packages/oh-my-bbff-team/lib/preset-requirement.js#L6)
- Team 工具：`packages/oh-my-bbff-team/lib/tool-contract.js`
- Memory 目录/默认值：[`packages/oh-my-bbff-memory/lib/defaults.json:59`](../packages/oh-my-bbff-memory/lib/defaults.json#L59)
- Memory 工具：[`packages/oh-my-bbff-memory/lib/memory-tools.js:21`](../packages/oh-my-bbff-memory/lib/memory-tools.js#L21)
- Dream 工具：[`packages/oh-my-bbff-memory/lib/dream-tools.js:3`](../packages/oh-my-bbff-memory/lib/dream-tools.js#L3)
- 预设预算重写：[`packages/oh-my-bbff-memory/lib/preset-budget.js:104`](../packages/oh-my-bbff-memory/lib/preset-budget.js#L104)
- Superpowers 技能：[`packages/oh-my-bbff-superpowers/skills/`](../packages/oh-my-bbff-superpowers/skills/)
- Scope 说明：[`packages/oh-my-bbff-scope/README.md`](../packages/oh-my-bbff-scope/README.md)
- 官方限制：[`docs/KNOWN-LIMITATIONS.md`](KNOWN-LIMITATIONS.md)

**本机配置（不在仓库内）**

- `C:/Users/Winde/AppData/Local/Programs/DeepSeek Harness/resources/runtime/primary-runtime/runtime.json`（DSH 0.2.2-rc.5）
- `C:/Users/Winde/.dsh/profiles/desktop/package.json`（bundles / dependencies）
- `C:/Users/Winde/.dsh/profiles/desktop/cordis.patch.yml`（L112–140：权限、memory、preset、qqbot）
- `C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/lib/index.js`（L150–152、L447、L517）
- `C:/Users/Winde/.dsh/profiles/desktop/node_modules/@weibaohui/skills-management/src/index.js`（L44–45：rank 100 / 500）

**从安装包内核对的原生能力**

- `@deepseek-ai/dsh-agent-team`、`dsh-tool-agent-team`、`dsh-agent-preset-registry`、`dsh-scope`、`dsh-tools` 均存在于 0.2.2-rc.5 的 `app.asar`。
- 原生技能解析：`dsh-skill` 的 `RUNTIME_RANK = 250`、`compareIndexedCandidates`；`dsh-skill-filesystem` 的根 rank 100/200/300/400/500。
