# BBFF Memory Persona / SOUL 设计规格

> 文档状态：设计决策已由用户逐节批准；本规格交用户审阅。用户审阅前不启动实施规划。
>
> 事实标记：**[现状]** 表示被所引源码/契约证实的当前行为；**[设计]** 表示本规格要求的新契约，不能误读为现有实现。

## 1. 摘要、范围与非目标

**[设计]** 增加一个可选的 BBFF Persona/SOUL 模块，为 DSH 提供由 BBFF Memory 统一治理的人格上下文、快速设置与首次引导。该模块首期不加入 `oh-my-bbff` meta-bundle。Family descriptor 只发布模块身份、版本、UI/API 等元数据；SOUL 正文通过 Memory 所有、带版本的 Persona provider 接缝交付。Memory 是唯一的 ROOT/准入、提示注入、总预算和拒绝处理所有者，Persona 模块不得再安装自己的 DSH `systemPrompt` 注入器。[SDK family descriptor 契约](../../../packages/oh-my-bbff-sdk/CONTRACT.md#L184-L244)；[Memory 扩展研究 §7–10](../../BBFF-MEMORY-EXTENSION-ARCHITECTURE-RESEARCH.md#L75-L100)

首期包括：BBFF 自有 Persona 源、三字段快速设置、条件式 BOOTSTRAP 对话、低强度默认语气指南、固定路径且可审阅的写入、严格 ROOT/audience 门控、单一预算化注入、切换旧插件 SOUL 能力的交接条件及其验证要求。

明确不包括：SPT 或其他外部知识库集成；Wiki、Graph、Digest、Recall、Growth 的 BBFF 重写；把 Persona 加进普通 Memory 文件库存储、检索或 Dreaming；复制旧插件的独立 prompt 注入器；导入 `BOOTSTRAP.md`；旧 SOUL 文件的持续同步；现在执行文件复制、修改 Profile/代码或提交变更。旧 `dsh-plugin-memory` 的非 Persona Wiki/Graph/Digest/Recall/Growth 能力须在交接后继续可用。[迁移研究 §7、§9](../../MEMORY-MIGRATION-RESEARCH.md#L18-L21)；[Memory 扩展研究 §7–8](../../BBFF-MEMORY-EXTENSION-ARCHITECTURE-RESEARCH.md#L75-L90)

## 2. 已定决策

1. **唯一注入者与预算主权。** Memory 决定 Persona 是否可见、何时注入、在 `full` / `routed` 模式下如何纳入预算，以及失败时如何拒绝 ROOT 模型步骤。Persona 不得直接写 system prompt、绕过 Memory 总预算或形成第二份独立 SOUL 注入。[现状：Memory 在 `agent/pre-step` 规划、插入并跟踪组件；旧插件注册 `systemPrompt.context()`，两者不是共同的注入/预算状态。](../../../packages/oh-my-bbff-memory/lib/injection.js#L74-L90)；[旧插件 boot 注入](<C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/lib/index.js#L445-L490>)
2. **数据所有权与隔离。** 正式交接时，从 `~/.memory/SOUL.md` 将完整、当前的手写 SOUL 一次性种入 `$DSH_HOME/persona/SOUL.md`。旧文件保持原样，不建立同步或运行时回退。开发与验证只用隔离 fixture，不读取或复制用户 SOUL。Persona 路径在 `$DSH_HOME/memory` 之外，不属于普通 Memory inventory、`memory_list/read/search`、generic Memory cache 或 Dreaming。
3. **阶段切换。** 开发和验证期间，旧插件仍是线上 SOUL 注入所有者。正式交接前，必须能关闭旧插件的 SOUL 注入与 quick-setup/editor API，同时保留旧插件的 Wiki、Graph、Digest、Recall、Growth。若无法落实并验证该专属 gate，不交接、不启用 BBFF Persona。
4. **唯一可管理字段。** 快速设置只编辑 `agentName`、`userName`、`summary`。已有 managed 或 legacy 值应从 SOUL 动态回显；不得硬编码人格名或用户资料。没有可识别的已有字段时，显示通用 fallback，但必须由用户明确审阅并确认后方可保存。其他正文及其换行字节保持不变。现有旧插件也采用三字段 managed block、回显旧值和保留文件换行的模式；这里要求以 BBFF 自有路径和更严格的固定路径写入契约重新实现，不调用旧编辑 API。[旧插件字段读取与 fallback](<C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/lib/soul.js#L32-L50>)；[managed/legacy 字段读取](<C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/lib/soul.js#L84-L149>)；[旧插件 managed block 与 CRLF 写回](<C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/lib/soul.js#L160-L234>)
5. **首次引导与语气。** 仅当 BBFF Persona 自身状态为 pending，且当前是通过所有门控的 ROOT 会话时，才在首条真实用户消息之后启动引导；一次只问一个问题，每次写入前均要对该项明确确认。完整复制来的非空 SOUL 是已填充种子，不能误判为空人格、触发无意义的空白引导。不得导入旧 `BOOTSTRAP.md`。语气指南默认开启、强度 `low`，可设为 `medium` 或 `off`。
6. **写入与拒绝。** 模型介导的 Persona 写入只允许经 Memory 固定路径操作且须 ROOT 授权；不得接受任意路径或写回旧 SOUL。先显示精确 diff 与 token 影响，再等用户确认；随后原子更新并保留备份/历史。超预算或 token 计数基础不可靠时不截断、不省略 SOUL、不超 cap，而是 fail closed，阻止该 ROOT 模型步骤并给出突出、非折叠、可执行的告警。
7. **全局开关服从 Memory。** 全局 `injectEnabled=false`、ROOT 检查失败、当前 actor 不是已授权 ROOT、Memory 激活 gate 关闭或不可判定，均抑制 Persona；不存在 Persona 专属绕过开关。[现状：注入 eligibility 受 `injectEnabled`、ROOT resolution 与 activation 可读性约束；当前写入授权要求新鲜 ROOT 证明。](../../../packages/oh-my-bbff-memory/lib/injection.js#L78-L91)；[ROOT 写入检查](../../../packages/oh-my-bbff-memory/lib/root-access.js#L1-L10)

## 3. 模块、接口与责任边界

### 3.1 当前代码事实

- **[现状]** `bbffFamily` descriptor 暴露 `id/title/version/packageName/apiBase/ui` 等模块描述；family root 通过注册表发现模块，不要求 root 枚举或特判模块。该注册表不是业务内容 provider，也没有 SOUL 正文调用契约。[SDK CONTRACT](../../../packages/oh-my-bbff-sdk/CONTRACT.md#L184-L244)；[SDK README](../../../packages/oh-my-bbff-sdk/README.md#L7-L20)
- **[现状]** Memory 使用 `$DSH_HOME/memory` 和 ROOT workspace 的配置目录；扫描器只遍历这些根目录中的直接 `.md` 子项。Memory 的 `full` / `routed` 逻辑在 `lib/injection.js` 中组装组件；generic memory 工具也会扫描这些目录。普通 Memory 写入采用 ROOT 授权、预览 token、stage/commit 与 history 事务。[目录解析](../../../packages/oh-my-bbff-memory/lib/directories.js#L5-L34)；[普通文件扫描](../../../packages/oh-my-bbff-memory/lib/store.js#L17-L47)；[Memory 工具及预览写入](../../../packages/oh-my-bbff-memory/lib/memory-tools.js#L42-L60)；[preview token 与 history commit](../../../packages/oh-my-bbff-memory/lib/memory-tools.js#L105-L113)；[Memory 扩展研究 §2、§8](../../BBFF-MEMORY-EXTENSION-ARCHITECTURE-RESEARCH.md#L26-L32)
- **[现状]** Memory 现有注入 eligibility 只确认 ROOT 可解析、Memory 开关和 activation 状态；它并未保证当前调用的 agent 自身是 ROOT。写入时的 `authorizeRootAgent()` 才检查 agent 身份、subagent 属性及新鲜 ROOT resolution。因此 Persona 必须增加当前 actor 自身的 ROOT 门控，不能把“ROOT 已解析”当成“当前 agent 是 ROOT”。[注入 eligibility](../../../packages/oh-my-bbff-memory/lib/injection.js#L78-L91)；[ROOT 写入授权](../../../packages/oh-my-bbff-memory/lib/root-access.js#L1-L10)；[迁移研究 §SOUL 子代理隔离](../../MEMORY-MIGRATION-RESEARCH.md#L39-L44)
- **[现状]** Memory TokenCounter 在 tokenizer 不可用/失败时会返回 heuristic 计数；其 model basis 也可能标记模型不匹配。当前客户端 Memory diagnostics 位于折叠 `<details>` 中，不满足本规格的阻断告警可见性要求。[TokenCounter fallback 与 basis](../../../packages/oh-my-bbff-memory/lib/token-counter.js#L10-L49)；[当前折叠诊断 UI](../../../packages/oh-my-bbff-memory/client.js#L261-L277)
- **[现状]** DSH `pre-step` 对 `reject` 会结束本轮并记录 `blocked`，该路径不会把自定义阻断原因写进 `turn/end`。[DSH agent pre-step 与 reject](<C:/Users/Winde/AppData/Local/Programs/DeepSeek Harness/resources/app.asar/dsh/node_modules/@deepseek-ai/dsh-agent-loop/src/agent.ts#L289-L318>)；[blocked turn end](<C:/Users/Winde/AppData/Local/Programs/DeepSeek Harness/resources/app.asar/dsh/node_modules/@deepseek-ai/dsh-agent-loop/src/agent.ts#L332-L359>)

### 3.2 提议的责任模块

| 部件 | 责任与禁止事项 |
|---|---|
| 可选 Persona family module | 提供 Persona 设置 UI、快速设置交互、引导状态呈现、语气设置及 family descriptor。首期独立发布，不加入 meta-bundle。可以声明 UI/API 元数据；不能自行注入 prompt、决定 ROOT 准入或重新计算 Memory cap。 |
| BBFF Memory Persona provider seam | **Memory 所有、版本化（v1）**的内容与固定路径操作接缝。Persona 模块经此向 Memory 提供当前 SOUL 帧、版本/hash、profile/setup 状态和固定路径预览/应用操作。Family descriptor registry 仅登记模块 metadata，不承载或复制 SOUL 内容。 |
| Memory injection planner | 在统一 admission/ROOT gates 后，从 provider 取 Persona 数据，构成一个名为 `persona` 的 Memory-owned 专用组件；计入 Memory 总 cap，跟踪 revision/signature 和实际准入。Persona 源不加入 generic Memory files 列表、索引、搜索或通用文件 cache。 |
| Memory write coordinator | 负责 actor ROOT 验证、固定目标、预览 token、用户确认、原子提交及历史记录；provider 不接收调用方任意路径，也不成为独立的通用文件写入工具。 |
| Memory UI 状态面 | 展示 pending/setup 状态，以及无法安全注入时的高优先级告警。告警不是折叠 diagnostics 的一项；须明确指出原因和用户可执行的下一步，不展示 SOUL 正文。 |

### 3.3 Provider v1 契约

**[设计]** Memory 对外/对模块提供明确版本标识（Persona provider contract v1），加载与写操作只能由 Memory orchestrator 调用。v1 至少满足：

- `load` 返回有限的结构化状态：`ready | pending | missing | invalid`、来源 revision/hash、完整 UTF-8 SOUL 文本、是否存在可回显的三字段资料，以及有效的 pending 状态。错误状态只带安全原因码，不附正文。
- `previewProfile` 只接受三个允许字段及 expected revision；路径不是参数。结果包含规范化后的精确 diff、before/after hash、完整 framed component 的 token 数与当前 cap 余量，以及只能由 Memory 校验的短时 preview token。
- `applyProfile` 只接受 preview token 与明确的人类确认信号；Memory 重新检查 ROOT/actor 与当前 hash、token 基础、目标路径和 activation。任何变更都使 token 失效。成功时原子替换固定目标、记录历史，并返回新 revision；失败不产生半写入。
- Memory 决定是否注入、组件名称、框架文本、budget allocation、mode 和 ROOT audience；provider 不能要求“无论开关如何均注入”，也不能调用 DSH systemPrompt API。
- Persona provider 内容不得透传到 Memory `collectMemory()` 的 generic inventory、Dreaming session、`memory_list/read/search`、一般路由索引或 memory 文件 cache。普通 Memory 的目录扫描是平面 Markdown 文件集合，不能把 Persona 放入其中再指望 audience 隔离。[扫描行为](../../../packages/oh-my-bbff-memory/lib/store.js#L17-L47)；[Dreaming 文件清单](../../../packages/oh-my-bbff-memory/lib/dreaming/changes.js#L77-L92)

以上是新接口要求，不表示当前 SDK 已有 Persona provider API。Family descriptor 的现有 API/UI 服务与此 provider seam 必须保持概念及数据流分离。[SDK CONTRACT](../../../packages/oh-my-bbff-sdk/CONTRACT.md#L184-L244)；[架构研究 §7–8](../../BBFF-MEMORY-EXTENSION-ARCHITECTURE-RESEARCH.md#L75-L90)

## 4. 种子数据、运行时与交接数据流

### 4.1 开发与验证

**[设计]** 开发阶段只读取专用 fixture；不得打开、读取、拷贝、解析或写入当前 `~/.memory/SOUL.md`。旧插件继续独占生产 SOUL 注入与设置入口，BBFF Persona 的开发启用状态不得影响该生产所有权。

### 4.2 正式交接时的种子复制

**[设计]** `$DSH_HOME/persona/SOUL.md` 是唯一 BBFF live source。一次性 handoff 按固定目标执行，不支持把路径作为模型/用户写入参数：

1. 检查旧插件有可验证的专属 gate，能够关闭旧 SOUL 注入和旧 quick-setup/editor API；同时确认 Wiki、Graph、Digest、Recall、Growth 的非 Persona 功能仍启用。先证明 gate 可执行，不能把通用 `enabled=false` 当作满足条件，因为那会牺牲旧功能。
2. 仅在正式 handoff 读取 `~/.memory/SOUL.md`：必须是存在的普通文件、有效 UTF-8；记录字节长度和内容 hash。检查固定目标不存在，目标若已存在即冲突并终止，不自动覆盖或合并。
3. 向用户呈现目标、源 hash、目标冲突状态及计划操作；hash/预览确认后，先建立 BBFF Persona 的可恢复备份/历史副本，再以原始字节写入固定目标。源文件不被改动。写后重新读取并验证 hash 与源一致；失败则不启用 BBFF provider。
4. 在隔离 fixture、provider 未设为 live 的状态下完成注册与授权、注入、预算及 UI smoke checks；随后关闭旧插件的 SOUL 注入和旧编辑 API，再将 BBFF Memory provider 切换为 live。任何步骤的 gate、源文件校验、hash/preview、备份或 provider 注册失败，都中止交接；不得让 BBFF 在运行时回退读取旧文件。
5. 交接完成后，BBFF 只读写 `$DSH_HOME/persona/SOUL.md` 及其 BBFF-owned history；旧 `~/.memory/SOUL.md` 保持原样且不再同步。若中止并恢复交接前状态，由旧插件继续作为既有 live owner；这不是 BBFF 的旧源 fallback。

此流程是数据所有权与安全不变量，不是当前已实现的迁移命令。旧插件当前通过 `ctx.systemPrompt.context()` 提供 boot 注入，并有 SOUL GET/POST 路由；交接 gate 必须分别控制这两条 Persona 通道，且不能误关其他功能。[旧插件 boot hook](<C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/lib/index.js#L445-L490>)；[旧插件 SOUL API](<C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/lib/index.js#L943-L995>)；[旧插件配置及非 Persona 功能说明](<C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/README.md#L43-L56>)

## 5. Persona、快速设置、BOOTSTRAP 与 tone

### 5.1 注入行为

- **[设计]** Persona source 是专用的完整 SOUL 内容；Memory 在 `full` 与 `routed` 两种 mode 下都将其纳入同一个专用 `persona` baseline component，不经关键词路由挑选，不按普通 memory 文件截断或省略。该组件可附带 tone guide 扩展，但其内部预算将完整 SOUL 作为必需核心、tone 作为低优先级可选段。
- ROOT 会话第一次通过门控且内容 revision 未注入时，注入一份该 component；同一 session 中内容或配置发生有效变化时，沿用 Memory component signature/replacement 机制更新，不重复堆叠旧版本。Persona provider 不是第二个 injector。
- 普通记忆继续使用 Memory 当前 full/routed 的路由与一般预算规则，只取得 Persona 和必要框架开销之后的剩余 cap。
- 人格名、用户称呼、简介及 setup 状态均从 BBFF Persona 文件动态读取；示例名、fallback 文案或文档中的样例不得变成运行时硬编码身份。

**[现状]** Memory `full` 与 `routed` 都在 `plan()` 中构造组件并于 `agent/pre-step` 注入；组件按签名跟踪。新增 Persona 必须进入该流程，而不能从另一个 DSH 注入点旁路。[Memory plan 与 mode 分支](../../../packages/oh-my-bbff-memory/lib/injection.js#L74-L157)；[Memory pre-step 与 component receipt](../../../packages/oh-my-bbff-memory/lib/injection.js#L159-L189)

### 5.2 Quick setup

- 用户必须主动打开 Persona quick setup；不得在后台自动保存或导入。
- UI 仅管理 `agentName`、`userName`、`summary`，字段限制与校验归 Memory-owned 固定路径操作。读取时优先回显 managed block，再回显能从 legacy SOUL 识别的既有值。
- 若一个可识别字段都没有，显示通用 fallback，并要求用户显式确认“这是我希望写入的内容”后才可预览/保存。不能因显示 fallback 就当成用户授权。若仅部分字段可识别，则回显已知字段，其他字段留待用户填写；不可用通用 fallback 覆盖现有正文。
- 写入只替换目标文件中的唯一、格式正确的 Persona managed block；若 block 不存在，则按既定位置插入。除 block 外的全部原始字节保持逐字节不变，包含 frontmatter、手写正文及 LF/CRLF 行结束符。
- marker 缺失时可以插入；marker 重复、只有 start 无 end、只有 end、次序错误或边界歧义时，拒绝写入并提示人工检查。不得“修复”或重排未知正文。
- preview 显示准确 before/after diff、token 变化、当前 Memory cap 余量与源 revision。提交前再次读取 hash；源文件、profile 值、actor、cap/token basis 任一变化，preview token 作废，需重新预览确认。写入采用临时文件加原子替换，保留可恢复历史。

旧插件源码展示了 managed marker、legacy 值回显、fallback 和 CRLF 保持等既有交互参考；本设计进一步要求写入边界是 BBFF 固定路径，且不改 managed block 外的任何字节。[旧字段回显](<C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/lib/soul.js#L84-L149>)；[旧 marker 与写入实现](<C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/lib/soul.js#L160-L234>)

### 5.3 BOOTSTRAP 与 tone guide

- Persona 的 pending 状态由 BBFF 自身的 Persona state 决定，不读旧 `BOOTSTRAP.md`。完整、非空的 handoff seed 初始化为 ready；不能因它尚无 BBFF managed block 或独立 bootstrap 文件就判为空白灵魂。
- 只有 BBFF Persona 明确为 pending、Memory 注入开启、ROOT/actor/activation gates 全通过，且首条真实用户消息已到达后，才开始引导。一次只问一个问题；每次变更分别展示并要求确认后才走固定路径预览/写入。确认某一项不代表授权其它未展示项。
- `toneGuide` 默认 `enabled=true`、`intensity=low`；支持 `medium`、`off`。tone 由 Persona component 承载并计入同一总预算；不建立额外 system prompt provider，也不超过 SOUL 已有的语气边界。

旧插件当前把首条真实用户消息、active session gate、SOUL bootstrap 判定和 tone 文本接入自己的 boot block；这是现状参考，不是 BBFF 可直接复用的 hook。[旧 gate 与 tone boot](<C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/lib/index.js#L445-L490>)；[旧 bootstrap pending 规则](<C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/lib/boot.js#L237-L255>)；[旧 bootstrap directive](<C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/lib/boot.js#L201-L222>)

## 6. 安全边界与 audience

1. **注入 audience：ROOT-only。** 每次读取/注入都核实当前 agent 自身身份与 session header，要求 fresh ROOT resolution，并确认不是 child/subagent。仅仅能解析出一个 ROOT、来自 ROOT 的 ancestry、UI 上选择了某角色，均不足以授权。cached/stale/缺失或自相矛盾的 root 状态拒绝访问。子 Agent 不得通过通用 Memory read/search、Persona API、bootstrap、preview、history 或缓存读取 SOUL。
2. **统一 activation gates。** `injectEnabled=false`、Memory 当前 ROOT activation/session gate 关闭或不可用、agent 非 ROOT、权限不确定，均不调用 Persona load、不把 Persona 内容送入模型。Persona 不能自行恢复注入。Memory 当前 planner 已把 activation 不可读与 ROOT 未解析视为 ineligible；新实现需对 Persona 加上 actor-root 判断。[Memory eligibility](../../../packages/oh-my-bbff-memory/lib/injection.js#L78-L91)；[ROOT actor 验证](../../../packages/oh-my-bbff-memory/lib/root-access.js#L3-L10)
3. **写入与人类确认。** 模型介导写入只在经过 fresh ROOT 验证的 ROOT Agent 中成立；subagent 不能写 accepted Persona，也不能提交能绕过 audience 的候选。快速设置是用户显式动作，但仍须展示精确预览并由用户确认。任何“用户已确认”状态不得仅凭模型文字或请求体自称成立。
4. **固定目标。** 模型可提交三个字段，不可提供文件名、目录、绝对路径、旧插件路径或任意 service URL。Seed handoff 是单独受控的一次性流程，目标始终是 `$DSH_HOME/persona/SOUL.md`。
5. **错误最小披露。** UI、日志、diagnostics、拒绝原因和异常只输出状态码及安全原因（如 `root-unverified`、`persona-source-invalid`、`tokenizer-degraded`、`persona-over-budget`、`preview-stale`）。不得写入或回显 SOUL 正文、字段值、diff 内容到日志或不可信工具输出；正文只可出现在获授权 ROOT 的必要 prompt 与用户确认界面。
6. **无第二安全边界假设。** SDK family descriptor / UI 注册是发现与呈现 metadata，不是数据授权；普通 Memory 的 read/write 行为也不能作为 SOUL audience 保证。[SDK descriptor 契约](../../../packages/oh-my-bbff-sdk/CONTRACT.md#L198-L244)；[Memory 扩展研究 §5、§8](../../BBFF-MEMORY-EXTENSION-ARCHITECTURE-RESEARCH.md#L61-L67)；[迁移研究 §SOUL 子代理隔离](../../MEMORY-MIGRATION-RESEARCH.md#L39-L44)

## 7. 总预算、错误语义与用户告警

### 7.1 预算分配

**[设计]** Memory 是唯一总 cap owner。Token 计算对象包括完整 framed SOUL component（正文与框架/escape/metadata）以及启用的 tone component，而不只是文件裸文本。预算优先保证完整、不可截断/省略的 SOUL；接着计入启用的 tone guide，再把剩余 cap 分给普通 Memory。若 SOUL 本身无法完整装入 cap，则 fail closed；若 SOUL 可装入但 tone guide 放不下，只可省略 tone guide，并向用户呈现非阻断状态，不得影响完整 SOUL 准入。Persona 不可在 `routed` 模式省略，也不能以“已计入旧插件 boot block”抵扣 Memory cap；任何单组件与累计组件数均不得超过现有 Memory context cap。

**[现状]** Memory budget resolver 根据当前模型与配置求取 token window/cap，injection planner 会对实际 render 的组件调用 TokenCounter；通用 `renderBaseline` 在预算不足时会截断或省略普通 Memory 文件。这套普通文件行为不能套用于 Persona，Persona 需在 planner 中作为不可拆分的高优先级组件处理。[budget resolver](../../../packages/oh-my-bbff-memory/lib/budget.js#L1-L71)；[TokenCounter batch 计数](../../../packages/oh-my-bbff-memory/lib/token-counter.js#L39-L49)；[普通 Memory 截断/省略逻辑](../../../packages/oh-my-bbff-memory/lib/store.js#L79-L111)；[现有注入计数](../../../packages/oh-my-bbff-memory/lib/injection.js#L134-L155)

### 7.2 fail-closed 条件

出现下列任一情况，不得注入不完整 SOUL，也不得继续该 ROOT 模型步骤：

- 完整、已 framing 的必需 SOUL component 在现有总 Memory cap 下无法容纳；
- tokenizer 计数使用 heuristic/fallback、不可用、model 不匹配，或其它明确标记为 degraded/unreliable 的计数基础；
- Memory 无法取得可用的总 cap，或 Persona 实际计数与计划值不一致；
- source invalid、读取不完整、revision 在确认/准入间变化、provider contract 版本不兼容。

完整 SOUL 优先后没有剩余空间时，普通 Memory 可按其既有预算策略被省略；不得为了给普通 Memory 腾空间而截断 SOUL。若 tone guide 放不下，可省略 tone 并显示状态，随后普通 Memory 使用剩余额度。tokenizer basis 不可靠时，不能以 UTF-8 字节估算代替可接受的 SOUL token 证明。**[设计]** 仅计数 basis 被标为可靠、完整 SOUL 可装入既有 cap 且 root/audience 均有效时才准许继续模型调用。

### 7.3 拒绝与告警

DSH `pre-step` reject 会将 turn 标为 blocked，但并不携带本设计所需的用户可读原因；仅记录 Memory 内部诊断或把原因塞入 collapsed diagnostics 不足以告知用户。[DSH reject 结果](<C:/Users/Winde/AppData/Local/Programs/DeepSeek Harness/resources/app.asar/dsh/node_modules/@deepseek-ai/dsh-agent-loop/src/agent.ts#L332-L359>)；[Memory 当前折叠 diagnostics](../../../packages/oh-my-bbff-memory/client.js#L261-L277)

**[设计]** Memory 在拒绝模型步骤的同时写入脱敏的结构化错误状态，并在 Memory/Persona UI 显示醒目、默认展开且不可折叠隐藏的 actionable alert。告警至少说明具体状态、为何当前不能继续、一个不暴露 SOUL 的建议动作（例如缩减上下文占用、切换到有可靠 token basis 的模型或检查 Persona 源）及重试方式。该 alert 必须与 `pre-step` reject 的结果绑定显示；不能假设被阻断的模型能自行解释原因。不得以继续不完整 prompt、静默省略 Persona、超 cap 或仅写日志代替。

## 8. 迁移与 handoff 条件

### 8.1 双 owner 禁止与旧功能保留

- 旧插件在开发/验证阶段继续作为 live SOUL owner；BBFF 只能使用 fixture。
- 正式切换时，旧插件的 SOUL boot injection 与 quick-setup/editor GET/POST 写入口必须同时被 gate；BBFF 新 provider 才能成为 live Persona 唯一来源。禁止两边同时注入，禁止只关 UI 却保留可写 editor API，也禁止只关 API 却保留旧 boot injection。
- 旧插件 Wiki、Graph、Digest、Recall、Growth 的非 Persona 功能须继续运行；交接测试必须逐项确认。不得通过关闭整个旧插件来替代专属 SOUL gate。[旧插件功能清单](<C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/README.md#L43-L56>)；[旧 SOUL route](<C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/lib/index.js#L943-L995>)；[旧 boot injection](<C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/lib/index.js#L445-L490>)
- BBFF 运行期间绝不回读 `~/.memory/SOUL.md`，包括 source target 缺失、损坏或 provider 错误时；提供可见错误，停止 Persona 注入/模型步骤，不能悄悄回退。

### 8.2 中止条件

以下任何一项成立即中止 handoff，不启用 BBFF live provider：

1. 找不到或无法验证旧插件 SOUL 专属 gate；或 gate 会影响 Wiki/Graph/Digest/Recall/Growth；
2. 源不是有效 UTF-8 的普通文件，或读取不完整；
3. `$DSH_HOME/persona/SOUL.md` 已存在、目标路径不安全或目标不符合固定目录边界；
4. 源 hash、preview 或再次读取结果在确认前后变化；
5. BBFF history/rollback backup 写入、验证失败；
6. Memory-owned provider 注册、contract version 检查、ROOT/audience、注入或预算验证失败；
7. 无法证明旧/新 SOUL 注入单一所有权，或旧非 Persona 功能未保留。

错误仅公开失败状态及原因，不显示 SOUL 内容。中止后恢复 handoff 前既有 owner；不允许以旧文件作为 BBFF runtime fallback。此节定义交接安全不变量，不包含实现排期或实现步骤计划。

## 9. 验证矩阵

在 Memory package 新增专用 test suite。当前 `packages/oh-my-bbff-memory/package.json` 只有 `check-package` 与 `prepack` 脚本、未声明 package-local `test` 命令；测试需建立本包明确可执行的入口。[Memory package scripts](../../../packages/oh-my-bbff-memory/package.json#L27-L36)

| 验证主题 | 测试场景 | 必须满足 |
|---|---|---|
| Seed copy / handoff | 隔离 fixture 模拟正式种子；验证 hash、目标冲突、source 变化、有效/无效 UTF-8、普通文件检查、备份失败、provider 注册失败 | 复制成功后目标 bytes/hash 与 fixture 精确相同；fixture/源字节未改；任何 gate 失败均 abort；不发生同步或运行时旧源 fallback。 |
| Generic Memory 排除 | Persona 路径位于 `$DSH_HOME/persona`；运行 inventory、list/read/search、Dreaming 收集与 generic cache 检查 | Persona 不被普通 Memory 发现、读出、搜索、注入或 Dreaming 处理；可见性只经 Persona provider。 |
| managed block 安全 | 无 marker 首次插入、合法 marker 更新、legacy 字段回显、CRLF、混合/保留行尾、重复/单边/错序 marker | 仅三个受管字段变化；managed block 外逐字节保持；CRLF 保持；不完整/歧义 marker 拒绝写入且源不变。 |
| ROOT / audience | fresh ROOT、默认 child、伪造 root header、cached root、stale/缺失 resolver、非 root actor | 仅已验证当前 ROOT 读/注入；child、伪造、cached/stale/未知状态均拒绝，且无 API、缓存或普通工具旁路。 |
| 注入 mode 与去重 | `full`、`routed`、mode 切换、同 session 重复 step、SOUL revision 变化 | 两种 mode 都含同一个完整 Persona baseline；同 revision 单次呈现；变化时 replace 而非叠加；没有第二 injector。 |
| 全局开关 | `injectEnabled=false`、activation off/unreadable、ROOT resolution failure | Persona provider 不将内容交给模型；不得有模块级绕过。 |
| Token/cap | 带完整 framing 的 SOUL 恰好适配、tone 放不下、普通 Memory 争抢余量、SOUL 超 cap、精确 tokenizer、heuristic/unmatched/不可用 tokenizer | SOUL 总是先分配且完整；tone 放不下时仅省略 tone 并提示；普通 Memory 使用余量；SOUL 超 cap 或不可靠 basis 触发 reject；总用量不超 cap。 |
| 可见 fail-closed | 分别触发 over-budget、tokenizer degraded、source invalid、provider error | ROOT step 被阻断；出现非折叠、可操作、无正文泄露的醒目告警；不能只留 collapsed diagnostics 或静默 omit。 |
| Preview / commit | preview 后正文/hash/actor/cap/token basis 改变；确认 token 重放；写入过程模拟中断 | 旧 token 失效；只允许固定目标；应用需明确用户确认；原子写入；失败无半写入；成功有历史/备份。 |
| 单一 injector 与旧功能 | 旧 gate 打开/关闭组合、旧 SOUL injection/API 检查、新 provider 注册、旧非 Persona 功能 smoke check | 任何时刻最多一个 live SOUL injector；gate 失败不 handoff；Wiki/Graph/Digest/Recall/Growth 在关闭旧 Persona 能力后仍工作。 |

## 10. 风险与实施前门槛

### 风险

- **旧插件未能局部退让：**若 gate 只能停掉整个插件，就与旧非 Persona 功能保留要求冲突；不可接受以双注入或破坏性关闭作为折中。
- **ROOT 语义误用：**当前 Memory injection 以 ROOT resolution 作为一项条件，但一般不要求当前 actor 是 ROOT；Persona 若复用普通 Memory eligibility 会向子代理泄露身份/关系材料。[Memory 扩展研究 §5、§8](../../BBFF-MEMORY-EXTENSION-ARCHITECTURE-RESEARCH.md#L61-L67)；[迁移研究 §SOUL 子代理隔离](../../MEMORY-MIGRATION-RESEARCH.md#L39-L44)
- **预算行为误套：**普通 Memory renderer 可按 byte cap 截断/省略；Persona 的完整性要求不同，必须独立于普通 memory allocation 顺序验证。[Memory renderer](../../../packages/oh-my-bbff-memory/lib/store.js#L79-L111)
- **数据源漂移与敏感错误：**一次性 copy 后不再 sync，源/目标会独立变化；目标 revision/hash 和确认 token 必须成为 preview 与审计依据，日志不包含正文。
- **拒绝无法解释：**DSH pre-step reject 不携带业务原因，若 UI 不实现专门显眼的告警，用户只会看到阻断而不知道如何恢复。[DSH agent loop](<C:/Users/Winde/AppData/Local/Programs/DeepSeek Harness/resources/app.asar/dsh/node_modules/@deepseek-ai/dsh-agent-loop/src/agent.ts#L332-L359>)

### 实施前门槛（均为必须满足，不是待用户选择的产品问题）

1. 能够局部关闭旧插件 SOUL 注入与 quick-setup/editor API，并验证 Wiki、Graph、Digest、Recall、Growth 持续工作。
2. Memory 有已版本化的 Persona provider v1 接缝；普通 Family descriptor 仍只作为 metadata 注册。
3. Memory 的当前 actor ROOT 检查为 fail-closed，且对 cached/stale/child 情形有测试；全局 Memory 开关和 activation gates 对 Persona 同样有效。
4. 完整 framed Persona 能参与现有总 cap，可靠 token basis 可验证；超限与 degraded basis 都能在模型调用前 reject 并触发非折叠告警。
5. 固定路径 preview/hash、用户确认、原子更新、备份/history、managed block 字节保留，以及 no-source-fallback 均有测试。
6. 正式 handoff 使用受控的有效 UTF-8 源与无冲突目标，且 seed/hash/backup/provider 注册全部通过；否则保持旧 owner，不复制、不切换。

这些门槛验证已批准设计能否安全落地，不授权现在执行 handoff，也不构成实现计划。