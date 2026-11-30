# 记忆系统取舍：dsh-plugin-memory vs Oh-My-BBFF Memory

- 日期：2026-11-21
- 对象：本机已装的 dsh-plugin-memory 0.19.5，与本工作区的 oh-my-bbff-memory 1.0.0
- 目的：判断能否互相替代，以及在本机现有 Alice 记忆库（~/.memory）上怎么共存或融合
- 前提：两者都**没有**被实际改动；以下是源码、文档与本机配置的静态核对

---

## 0. 一句话结论

**它们不是同类产品，替代性很低，互补性中等。**

- `dsh-plugin-memory` 是“人格 + 结构化 wiki 的硬注入系统”：SOUL/MEMORY/index 三件套、层级目录、index 路由表、last_access、图谱、健康检查、digest/主动追忆。它假设记忆是一个**有 schema 的库**。
- `oh-my-bbff-memory` 是“带预算和自动维护的扁平记忆存储”：全局 + 工作区多目录、full/routed 注入、token 预算、memory_* 工具、Dreaming 自动改写、历史回滚。它假设记忆是**一组平铺的 Markdown 文件**。

所以：**不要用 BBFF Memory 直接替换 dsh-plugin-memory。** 如果要用 BBFF，最合理的是“分域共存”或“导出检索层”，不是二选一。

---

## 1. 两套系统的画像

### 1.1 dsh-plugin-memory（0.19.5）

| 维度 | 事实 |
|---|---|
| 存储 | 单一 `memoryDir`，默认 `~/.memory`；支持层级目录与页面互链 |
| 数据格式 | frontmatter `title / date / type / salience / last_access / tags / summary`；`index.md` 是路由表，`log.md` 是时间线 |
| 注入 | `ctx.systemPrompt.context()` 硬注入；boot 文件默认 SOUL.md + MEMORY.md + index.md；`bootMaxChars` 默认 12000，本机配置 14000 |
| 预算 | 字符预算，按文件分配；index 优先补足；短文件让出额度 |
| 会话控制 | 每会话开关（chip / `/memory on|off` / 面板）；`disabledWorkspaces` 按 cwd 默认关闭 |
| 写入 | 没有专用 memory 工具；模型按 `memory` 技能 + MEMORY.md 协议直接用文件工具改；可选 git 自动提交 |
| 主动性 | digest 提醒（默认 2 小时）、主动追忆（30–240 分钟随机）、每周成长回顾、按语境调语气 |
| 维护 | 3D 记忆图谱、健康看板、`checkup` / `lint` / `doctor`、last_access 自动盖章、`pack`/`unpack` 迁移 |
| 多工作区 | 不原生支持“全局 + 多工作区同时”；换项目 = 换 `memoryDir`，或在一个库里按目录分 |
| 代价 | 每次会话固定注入一大块；库长大后要么截断，要么调高 `bootMaxChars` 吃上下文 |

### 1.2 oh-my-bbff-memory（1.0.0）

| 维度 | 事实 |
|---|---|
| 存储 | 全局 `$DSH_HOME/memory` + 工作区 `<workspace>/.dsh/memory`（兼容读 `.opencode/memory`、`.agent/memory`） |
| 扫描 | **只扫每个目录顶层的 `.md`，不递归**；子目录里的页面读不到 |
| 数据格式 | 纯 Markdown；routed 模式只认 frontmatter 的 `name` / `description`，再加一级标题、文件名 token；**不认** `salience` / `summary` / `tags` / `last_access` |
| 注入 | `full`（全部启用文件，受预算限制）或 `routed`（索引 + 每轮 top-K 匹配文件） |
| 预算 | token 预算，默认上下文窗口的 10%，用真实 tokenizer 估；可固定字节 |
| 工具 | `memory_list/read/search/write/delete`、`agentsmd_read/write`、`memory_candidate`；梦境会话另有 7 个 `dream_*` |
| 写入 | 工具化；根会话才能写；写前有 dry-run preview token；staging + 原子提交 + 回滚 |
| 自动维护 | Dreaming Resident 每 6 小时唤醒，读人类增量，可改写/合并/归档，保留历史与回滚；写不写都算正常 |
| 多工作区 | 原生支持全局 + 多个工作区同时读 |
| 指令预算 | 可把原生 AGENTS.md 的 `maxBytes` 写进 profile patch（需重启，且会重写 patch） |
| 代价 | 扁平结构；不认你的 wiki 语义；Dreaming 会主动改写；多一套工具和提示层 |

---

## 2. 结构级差异（决定能不能融合的关键）

### 2.1 层级 vs 扁平：BBFF 读不到你的子目录

BBFF 的扫描逻辑是 `readdirSync(dir)` 后只取 `isFile()` 的 `.md`（`packages/oh-my-bbff-memory/lib/store.js` L21–22），**不递归**。

你的 `~/.memory` 是：

```
SOUL.md  MEMORY.md  index.md  log.md  BOOTSTRAP.md
identity/  user/  skills/  decisions/  projects/  concepts/  raw/
```

如果直接把 BBFF 指到 `~/.memory`：

- 只能看到根目录 5 个文件；
- `identity/`、`projects/`、`skills/` 等全部消失；
- `index.md` 和 `log.md` 会被当成普通记忆文件整篇注入（BBFF 没有“索引/日志”概念）。

这不是配置问题，是数据模型不匹配。

### 2.2 frontmatter：路由语义对不上

BBFF 的 routed 索引取 `name` 和 `description`（`router.js` L164–165），没有就退回一级标题和首段。你的页面用的是 `title` / `summary` / `salience` / `tags`：

- `summary` 不会进入 BBFF 索引，routed 召回会明显变弱；
- `salience`、`last_access` 不参与 BBFF 的任何决策；
- 你的 `MEMORY.md` 里那套“salience 衰减、90 天归档”协议，BBFF 完全不执行。

### 2.3 单一 store vs 全局 + 多工作区

- dsh：一个 `memoryDir`。想项目隔离，就得换目录，或者在一个库里按子目录分——但它本身不区分“全局”和“工作区”。
- BBFF：天生 `$DSH_HOME/memory` + 每个工作区 `.dsh/memory`，还能按工作区做文件开关。

**这是 BBFF 唯一明确强于 dsh 的结构能力**：项目级记忆不需要换库。

### 2.4 写入哲学：协议 vs 工具

- dsh：模型直接改文件，靠 MEMORY.md 协议和 digest 提醒保证收尾写回；没有内置的写入预览/回滚 UI，回滚靠 git 自动提交留下的历史。
- BBFF：工具化写入，根会话限定、preview token、staging、历史/归档/回滚；Dreaming 可以主动重构。

如果你更怕“模型乱改 SOUL”，BBFF 的写入护栏更好；但前提是**别让它管 SOUL**。

### 2.5 主动行为：对话侧 vs 后台侧

- dsh：digest 提醒、主动追忆、周回顾、语气调节——都在**对话侧**，影响当前会话。
- BBFF：Dreaming 在**后台会话**里跑，改写存储；对话侧只有注入，没有 nudge。

两者同时开，会出现“一个催你写、一个自己改”的双重节奏。

---

## 3. 取舍决策表

| 你的主要目标 | 更适合 | 理由 |
|---|---|---|
| 人格/身份硬注入、SOUL 正本、铸魂 | dsh | BBFF 没有 SOUL 概念，只把文件当普通记忆 |
| 结构化 wiki（分类、互链、index、log、salience） | dsh | BBFF 扁平扫描，读不到子目录 |
| 记忆图谱、健康看板、checkup/lint | dsh | BBFF 没有这些 |
| 收尾 digest 提醒、主动追忆、周回顾、语气 | dsh | BBFF 没有对话侧主动性 |
| 单库打包/迁移/CLI | dsh | `pack`/`unpack`、`doctor`、`search` 都是 dsh 的 |
| 项目级记忆按工作区隔离 | BBFF | 全局 + 多工作区是它的原生模型 |
| 每次只注入相关记忆、省 token | BBFF | routed 模式 + token 预算 |
| 自动合并/重写/归档，且有历史 | BBFF | Dreaming + history/revert |
| 工具化读写、预览、回滚 | BBFF | memory_* + preview token |
| 同时要人格库和项目库 | 分域共存 | 两者各管一层，别互相指目录 |

**本机现状补充**：你的 boot 三件套约 13,357 字符，`bootMaxChars` 是 14,000，已经接近上限（SOUL 5,878 + MEMORY 3,601 + index 3,878 字符）。如果痛点只是“装不下”，先把 `bootMaxChars` 调到 18,000–20,000 或精简 index，比引入第二套记忆系统便宜得多。

---

## 4. 融合方案

### 方案 A：分域共存（推荐，改动最小）

**dsh 管人格与长期 wiki，BBFF 只管工作区项目记忆。**

配置：

1. 保留 `dsh-plugin-memory` 原样，`memoryDir = ~/.memory`。
2. 装 BBFF Memory 后：
   - `defaultMode = routed`（不要 full，避免把工作区所有笔记都灌进去）；
   - `workspaceMemoryDirs = [".dsh/memory"]`；
   - `dreamEnabled = false`（先关，确认流程后再开）；
   - 全局 `$DSH_HOME/memory` 保持空，**不要**把 `~/.memory` 复制进去。
3. 每个项目需要项目记忆时，在 `<workspace>/.dsh/memory/` 放扁平文件，frontmatter 至少写：

```yaml
---
name: project-foo-decisions
description: Foo 项目的关键决策与约束
---
```

4. 在项目 `AGENTS.local.md` 里写清边界：人格/长期事实在 `~/.memory`，项目记忆在 `.dsh/memory`；不要把 SOUL 内容写进 BBFF 工具。

优点：不碰正本，不遮蔽技能，不双写；BBFF 的 routed/预算只服务项目层。
缺点：两套提示层；要维护两套目录约定；BBFF 的 Dreaming 默认不用。

### 方案 B：导出检索层（想要 BBFF 的预算/路由，但不想双写）

**dsh 仍是唯一写入方，BBFF 只读一个“扁平导出目录”。**

1. 写一个小脚本（或会话收尾时手动）把 `~/.memory` 里选定的页面导出到 `<workspace>/.dsh/memory/`：
   - 只导出需要的页面（项目、决策、技能），不要把 SOUL/index/log 全量导出；
   - 每个导出文件加 `name` / `description` 别名，保留 `title`/`summary` 给人看；
   - 文件头写 `<!-- generated from ~/.memory; do not edit -->`。
2. BBFF：`defaultMode = routed`，`dreamEnabled = false`，`workspaceMemoryDirs = [".dsh/memory"]`。
3. 不做反向写回；wiki 仍是正本。

优点：单一写入方，无漂移；BBFF 的 token 预算和路由能用上；结构差异被导出层吸收。
缺点：导出有延迟；要维护脚本；导出内容不是实时。

### 方案 C：暂存 + 精炼（想要 Dreaming 的自动化）

**BBFF 当“收件箱/炼油厂”，dsh 当“正本”。**

1. 会话里学到的东西先写进 `<workspace>/.dsh/memory/`（BBFF 工具，带 preview）。
2. 开 Dreaming，让它定期合并、去重、改写这批扁平笔记。
3. 每隔一段时间（手动或让 agent）把沉淀下来的结论**提升**进 `~/.memory` 的分类页，更新 index 和 log。
4. Dreaming 只审工作区，不要让它看 `~/.memory`。

优点：利用 BBFF 的自动维护和历史回滚；正本仍受 dsh 协议保护。
缺点：多一个“提升”步骤；不做提升就会在扁平库里越堆越多；两套节奏。

### 方案 D：完全替换（不推荐）

把 `~/.memory` 根文件复制到 `$DSH_HOME/memory`，禁用 dsh-plugin-memory，改用 BBFF full 模式。

会发生什么：

- 子目录全部丢失（BBFF 不递归）；
- `index.md`/`log.md` 被当普通记忆整篇注入；
- `salience`/`summary`/`last_access`/图谱/健康检查/checkup 全部失效；
- Dreaming 可能把 SOUL 当普通记忆改写；
- 你现有的 digest/主动追忆/周回顾也没了。

只有在“我愿意把记忆简化成扁平文件，并放弃 wiki 工具链”时才考虑。

---

## 5. 如果选方案 A：落地清单

1. 先备份 `~/.memory`（整个目录）和 profile 的 `cordis.patch.yml`。
2. 装 `oh-my-bbff-widgets` + `oh-my-bbff-memory`；不要装整套 bundle（避免 Team/Superpowers 一起进来）。
3. BBFF 设置：
   - Default session mode：`routed`
   - Memory injection：开
   - Enable Dreaming：**关**
   - Budget window ratio：5%–10%
   - Workspace memory directories：只留 `.dsh/memory`
4. 确认 `$DSH_HOME/memory` 为空；确认 `~/.memory` 没有被 BBFF 工具写过。
5. 在项目里建 `.dsh/memory/`，每个文件写 `name` + `description`。
6. 在项目 `AGENTS.local.md` 写一句边界说明（见方案 A 第 4 条）。
7. 观察 1–2 周：
   - 系统提示里是否出现两段记忆；
   - token 使用是否明显上升；
   - routed 是否真的命中项目文件；
   - Dreaming 关闭时 BBFF 是否仍占后台。

## 6. 风险与护栏

| 风险 | 护栏 |
|---|---|
| 把 `~/.memory` 指给 BBFF | 不要。BBFF 全局目录固定为 `$DSH_HOME/memory`，不要复制/软链正本进去 |
| BBFF 改写 SOUL | Dreaming 关；不要让 `memory_write`/`agentsmd_write` 指向人格文件 |
| index/log 被当记忆注入 | 不要把 `index.md`/`log.md` 放进 BBFF 的目录 |
| routed 召回差 | 给导出/项目文件补 `name`/`description` |
| 双写漂移 | 每个 store 只允许一个写入方：wiki 归 dsh，项目层归 BBFF |
| 提示层重复 | 分域；不要两边都放同一批事实 |
| 指令预算重写 patch | 不要点 “Apply instruction budget”；保持原生 65536 |
| Windows 文件占用 | 遇到替换失败先重启 DSH（BBFF 的已知限制） |

## 7. 最终建议

- 如果你的核心诉求是**人格、wiki、图谱、digest**：保留 dsh-plugin-memory，BBFF Memory 不装；只把 `bootMaxChars` 从 14000 调到 18000–20000，或者精简 index。
- 如果你确实需要**按工作区的项目记忆**：选方案 A，BBFF 只做工作区、routed、Dreaming 先关。
- 如果你想要**自动维护**：选方案 C，但必须建立“提升到 wiki”的固定动作，否则知识会困在扁平层。
- 如果你只是想要**更省 token 的注入**：方案 B 比方案 A 更干净，因为只有一个写入方。

一句话：**dsh 是正本，BBFF 是工具。别让工具变成第二个正本。**

---

## 8. 证据

- dsh 注入：`C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/lib/index.js` L447（boot context）、L495（recent）、L517（skill）
- dsh 默认值：同一文件 L150（memoryDir）、L151–152（bootFiles / bootMaxChars）
- dsh 设计：`C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/docs/DESIGN.md`、同目录 `CONFIGURATION.md`
- BBFF 扫描：[`packages/oh-my-bbff-memory/lib/store.js:21`](../packages/oh-my-bbff-memory/lib/store.js#L21)
- BBFF 目录默认值：[`packages/oh-my-bbff-memory/lib/defaults.json:59`](../packages/oh-my-bbff-memory/lib/defaults.json#L59)
- BBFF 路由元数据：[`packages/oh-my-bbff-memory/lib/router.js:160`](../packages/oh-my-bbff-memory/lib/router.js#L160)
- BBFF 工具：[`packages/oh-my-bbff-memory/lib/memory-tools.js:21`](../packages/oh-my-bbff-memory/lib/memory-tools.js#L21)、[`dream-tools.js:3`](../packages/oh-my-bbff-memory/lib/dream-tools.js#L3)
- BBFF 说明：[`packages/oh-my-bbff-memory/README.md`](../packages/oh-my-bbff-memory/README.md)
- 本机实际大小：SOUL.md 5,878 字符 / MEMORY.md 3,601 / index.md 3,878；`bootMaxChars = 14000`

---

## 9. 补记：BBFF Memory 在 BBFF 家族里是什么角色

用 BBFF 自己的“公司”比喻：Widgets 是仪表盘，Team 是组织架构，Scope 是门禁，Superpowers 是方法论，**Memory 是档案室 + 自动归档员**。

它不只是“一个存 Markdown 的插件”，在家族里有四个制度性角色：

### 9.1 家族公民：把能力登记进 BBFF 的权限与 UI

Memory 启动时会向 `bbffFamily` 服务注册一个 descriptor（`packages/oh-my-bbff-memory/index.js` L38）：

- `id: memory`
- `ui.cards: ['memory', 'dreaming']`
- `settings: true`
- `tools: 8 个 memory_* + 7 个 dream_*`
- `toolTraits`：每个工具是 read 还是 write
- `permissionLayer`：给 Team 的角色权限面板提供“记忆层”
- `exclusiveTools`：7 个 dream_* 只属于梦境会话，别的角色不能拿

这些不是装饰：

- Widgets 的卡片是 Memory 的 client 自己注册的（`client.js` L286）；不装 Memory，面板里就没有 Memory / Dreaming 卡片和设置页。
- Team 的权限面板从 family descriptor 收集 `permissionLayers`（`team/index.js` L395），并用 `toolTraits` 判断工具效果（L380）。不装 Memory，Team 的角色配置里就没有记忆工具可授权。
- Scope 的 catalog 用 `exclusiveTools` 标记“只属于某模块”的工具（`scope/lib/catalog-ledger.js` L22–28）。不装 Memory，这层治理信息也没了。

### 9.2 团队共享上下文：成员也能拿到同一份根记忆

Memory 在 `agent/created` 时给**每个 agent** 挂 `agent/pre-step` 钩子（`index.js` L186；`injection.js` L196–202），注入时先解析**根会话**和 root cwd（`injection.js` L78），再把 global + workspace 记忆注入当前 agent。

这意味着：

- 根会话和 Team 成员看到的是**同一份根记忆**（受各自 token 预算裁剪）；
- 项目工作区的 `.dsh/memory` 对所有成员生效；
- 这是 BBFF Team 能做到“成员知道项目上下文”的底层机制之一。

dsh-plugin-memory 的注入是 `ctx.systemPrompt.context`，并且有两道门：用户说过话（`hasUserSpoken`）+ 只有最近活跃的根会话（`activity-tracker.js` L120–123）。子代理没有真实用户消息，通常不会命中；所以它**不提供团队共享记忆**。

### 9.3 自动维护者：Dreaming Resident

Dreaming 是 Memory 模块的后台角色：走 DSH 原生 schedule 唤醒，读人类增量，stage / discard / commit，保留历史、归档、回滚，并把状态暴露到 Dreaming 卡片。它对应“档案室里的归档员”：不是被动存储，而是会合并、改写、清理。

### 9.4 家族级指令预算（次要角色）

Memory 还能把原生 AGENTS.md 的 `maxBytes` 写进 profile patch，给整个家族（尤其是很长的 Team 教义 / 角色 brief）争取指令空间。这不是记忆本身，但属于 Memory 模块顺带承担的家族能力。

### 9.5 技术上可选，产品上是一个支柱

Widgets / Team / Scope / Superpowers 的代码**没有 import** oh-my-bbff-memory；它们只通过 family descriptor 发现它。所以拿掉 Memory，BBFF 其余部分照跑：

- Team 仍能组队、派活、角色权限仍能用，只是角色没有 memory_* 工具可授权；
- 面板少了 Memory / Dreaming 两张卡；
- 成员没有共享的项目记忆，只能靠 native AGENTS.md、角色 brief、Team report。

但按 BBFF 的产品叙事，Memory 是“组织能记住事”的那条腿；没有它，团队还是能干活，只是没有长期记忆。

---

## 10. 补记：dsh-plugin-memory 能取代 BBFF Memory 吗

分三层看，答案不一样：

| 层面 | dsh-plugin-memory 能否取代 | 说明 |
|---|---|---|
| 根会话的长期记忆内容 | **部分能，某些方面更强** | 人格、wiki、图谱、digest、主动追忆都是 BBFF 没有的；但它没有 token 预算/routed/工具化写入 |
| 工作区项目记忆 | **不能** | dsh 是单一 `memoryDir`，不区分 global/workspace，也没有 per-workspace 目录 |
| Team 成员共享记忆 | **不能** | dsh 只注入“说过话的活跃根会话”，子代理/成员拿不到；BBFF Memory 是 per-agent attach |
| BBFF 面板卡片/设置 | **不能** | dsh 不注册 family descriptor / bbffUi 卡片 |
| 工具与权限层 | **不能** | 没有 memory_* 工具、toolTraits、permissionLayer、exclusiveTools |
| Dreaming / 历史 / 回滚 | **不能** | dsh 只有 git 自动提交，没有后台改写与 revert UI |
| 预算化 routed 召回 | **不能** | dsh 是固定字符 boot 预算；BBFF 是 tokenizer 计量的 routed 注入 |

所以准确说法是：**dsh-plugin-memory 能替代“根会话记住东西”的一部分，不能替代“BBFF 里的记忆子系统”。**

如果你不用 BBFF Team / Dreaming / 面板卡片，只是想要根会话的长期记忆，那么拿掉 BBFF Memory 完全可行，BBFF 的 Widgets / Scope / Superpowers 照跑。

如果你要用 BBFF Team，拿掉 Memory 的代价是：

- 成员没有共享的项目记忆；
- 角色配置里没有记忆工具可授权；
- 面板没有 Memory / Dreaming 状态；
- 没有自动归档/改写。

### 三种处理方式

1. **双轨（推荐）**：dsh 管人格与长期 wiki；BBFF Memory 只管工作区项目记忆，routed 模式，Dreaming 先关。
2. **导出层**：dsh 仍是唯一写入方；把选定页面扁平导出到 `<workspace>/.dsh/memory`，让 BBFF Memory 作为“团队共享的项目记忆读取层”。这样 Team 成员也能拿到项目上下文，且不产生第二个写入方。
3. **直接拿掉 BBFF Memory**：如果不需要团队共享记忆，也不在乎卡片和 Dreaming。最省事，但 BBFF 的“组织记忆”这条腿就没了。

一句话收束：**dsh 是“我是谁、我记得什么”的正本；BBFF Memory 是“这个团队此刻共享什么、谁在维护它”的子系统。前者不能替代后者，后者也不该吞掉前者。**
