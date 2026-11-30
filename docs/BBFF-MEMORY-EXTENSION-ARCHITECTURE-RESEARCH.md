# BBFF Memory 扩展包架构研究

> 研究性质：静态源码与契约阅读；未改代码/配置、未安装插件、未调用 MCP、未做性能基准。仓库结论以 Oh-My-BBFF 当前源码/SDK 契约为准；本机 dsh-plugin-memory 源码用于确认其具体行为。以下“建议”是架构选项，不代表已有实现。

## 结论摘要

**优先做成可选的 BBFF family module，而不是把所有 Wiki/MCP 知识复制进一个总索引，也不是把现有 Memory 的扁平文件路由器扩成全库扫描器。** 模块负责自有 Wiki、少量源描述与权限策略、轻量路由和结果呈现；每个外部知识库仍由其维护者与原生索引拥有，查询走其原生 provider/MCP。Family SDK 适合承载模块发现、声明、卡片/设置和工具效果元数据；当前契约没有知识源查询/调用的共享 provider。

## 1. 当前已经有的扩展接缝

- **包形态与 family root：**家族是普通 DSH 插件包组成，Widgets 是 root；Team、Memory、Scope 等独立模块经 SDK family/UI 注册。root 不枚举或特判具体模块，已注册模块自动显示；Meta bundle 目前只固定安装五个现有模块。[README.md#L64-L76](../README.md#L64-L76)；[SDK README#L7-L19](../packages/oh-my-bbff-sdk/README.md#L7-L19)；[oh-my-bbff/README.md#L3-L13](../packages/oh-my-bbff/README.md#L3-L13)
- **Host half：**bbffFamily 提供模块描述、list/get/subscribe、可选 API route 元数据等；缺 root 时模块仍可单独工作，注册有 disposer，重复/错误 descriptor 有诊断。[SDK CONTRACT.md#L184-L239](../packages/oh-my-bbff-sdk/CONTRACT.md#L184-L239)
- **Client half：**bbffUi.registerCard() 与 registerSettingsSection() 可注册侧栏卡和设置区；root 管理卡片布局、持久化、排序与主题，不应复制 root UI chrome。card id 必须在 host descriptor 的 ui.cards 声明。包需从首版就带 dsh.client，否则 Loader 缓存可能要求 Host 重启后才发现 client half。[SDK CONTRACT.md#L964-L1054](../packages/oh-my-bbff-sdk/CONTRACT.md#L964-L1054)
- **工具治理：**模块可声明精确 tools、toolTraits（read/write/delegate）、requiredTools、exclusiveTools。这些是归属/效果/依赖/可见性说明，不是数据访问授权；SDK 明说 requiredTools 只是依赖，Scope 警告不自动覆盖用户规则。[SDK CONTRACT.md#L264-L309](../packages/oh-my-bbff-sdk/CONTRACT.md#L264-L309)；[SDK CONTRACT.md#L355-L395](../packages/oh-my-bbff-sdk/CONTRACT.md#L355-L395)；[SDK CONTRACT.md#L830-L846](../packages/oh-my-bbff-sdk/CONTRACT.md#L830-L846)

### DSH MCP 主动调用：条件性可用，不是“当前 Agent”快捷通道

SDK 的 bbffFamily.catalog v1.6 明确标为 implementation pending；它描述 tool/MCP/skill 的发现与归属，不执行知识查询或注册工具。[SDK CONTRACT.md#L397-L424](../packages/oh-my-bbff-sdk/CONTRACT.md#L397-L424) 本机 DSH 0.2.2-rc.5 的 MCP 客户端会把动态 MCP definitions 注册到 ToolRuntime。[DSH dsh-mcp-client/src/tools.ts#L126-L188](<C:/Users/Winde/AppData/Local/Programs/DeepSeek Harness/resources/app.asar/dsh/node_modules/@deepseek-ai/dsh-mcp-client/src/tools.ts#L126-L188>) ToolsService.execute(input) 会按 input.agent 选 executor 并转交 batch；BatchInput 的 agent、toolSet、log 都可选，所以它不自动推断“当前 Agent/当前模型步骤已准入”。[DSH dsh-tools/src/index.ts#L357-L376](<C:/Users/Winde/AppData/Local/Programs/DeepSeek Harness/resources/app.asar/dsh/node_modules/@deepseek-ai/dsh-tools/src/index.ts#L357-L376>)；[DSH dsh-tools/src/executor.ts#L19-L46](<C:/Users/Winde/AppData/Local/Programs/DeepSeek Harness/resources/app.asar/dsh/node_modules/@deepseek-ai/dsh-tools/src/executor.ts#L19-L46>)

**Built-in Native 的条件路径已证实：**工具执行上下文的 toolSet 表示当前步骤准入集合；agent-loop 将 Agent、signal、decision.toolSet 传给 ToolsService.execute，再由 Native executor 进入共享 pipeline 执行 admission、Agent-scoped pre-execute、approval（若 policy 要求）、guards、取消及结果处理。[ToolRunContext 与 toolSet](<C:/Users/Winde/AppData/Local/Programs/DeepSeek Harness/resources/app.asar/dsh/node_modules/@deepseek-ai/dsh-tools/src/contracts.ts#L127-L137>)；[agent-loop 执行](<C:/Users/Winde/AppData/Local/Programs/DeepSeek Harness/resources/app.asar/dsh/node_modules/@deepseek-ai/dsh-agent-loop/src/agent.ts#L289-L319>)；[ToolsService.execute](<C:/Users/Winde/AppData/Local/Programs/DeepSeek Harness/resources/app.asar/dsh/node_modules/@deepseek-ai/dsh-tools/src/index.ts#L369-L377>)；[Native executor](<C:/Users/Winde/AppData/Local/Programs/DeepSeek Harness/resources/app.asar/dsh/node_modules/@deepseek-ai/dsh-tool-executor-native/src/index.ts#L8-L20>)；[shared pipeline](<C:/Users/Winde/AppData/Local/Programs/DeepSeek Harness/resources/app.asar/dsh/node_modules/@deepseek-ai/dsh-tools/src/pipeline.ts#L191-L230>)

**PTC 有额外限制，不能沿用上述结论：** PTC executor 对非 run_code 的嵌套调用要求 parent marker；PTC 自己的内部调度会传 exec.token，但公开 ToolBatchInput 没有 parent 字段。因此即便 Agent、signal、toolSet 都传对，也不能声称插件经 ToolsService.execute 的 MCP 嵌套调用已在 PTC 下得到支持。[PTC executor 检查 parent](<C:/Users/Winde/AppData/Local/Programs/DeepSeek Harness/resources/app.asar/dsh/node_modules/@deepseek-ai/dsh-tool-executor-ptc/src/index.ts#L39-L45>)；[PTC 内部传 parent](<C:/Users/Winde/AppData/Local/Programs/DeepSeek Harness/resources/app.asar/dsh/node_modules/@deepseek-ai/dsh-tool-executor-ptc/src/ptc.ts#L523-L529>)。本机 desktop 的 default selected preset 是 ptc。[desktop profile](<C:/Users/Winde/.dsh/profiles/desktop/cordis.patch.yml#L134-L140>)

**尚未证实：** 插件 host hook 是否能获得当前模型步的确切 toolSet；自定义 executor 是否实现相同 pipeline；调用是否严格落在对应的当前 turn/admission 中。PTC 下应使用 Agent/程序执行器正常发出的嵌套工具调用，或明确降级到可见的 native tool 交互；不可直接调 MCP definition.execute、伪造 parent/approval 或构造旁路 client。若要让扩展在 PTC 会话里自动查询，须先设计并验证有 parent 关系的公开 seam；否则不得宣称支持。

## 2. Memory 当前能力与不应误认的能力

- 当前 BBFF Memory 是预算化 Markdown 存储：全局 $DSH_HOME/memory + ROOT workspace 下工作区目录，支持 full/routed、工具读取与 Dreaming；工作区写入目录为 .dsh/memory，其他兼容目录只读。[Memory README#L3-L9](../packages/oh-my-bbff-memory/README.md#L3-L9)；[Memory README#L31-L60](../packages/oh-my-bbff-memory/README.md#L31-L60)
- 当前扫描器逐目录仅收直接子级的非隐藏 .md 文件，不递归；路由索引依据 frontmatter name/description、一级标题、文件名建词项，再按当前查询窗口打分、top-K 并受字节/Tokenizer 预算约束。[store.js#L17-L47](../packages/oh-my-bbff-memory/lib/store.js#L17-L47)；[router.js#L160-L203](../packages/oh-my-bbff-memory/lib/router.js#L160-L203)；[router.js#L207-L260](../packages/oh-my-bbff-memory/lib/router.js#L207-L260)
- 这适合作为小型本地文件路由参考，不等于已有递归 Wiki：路径身份、相对链接、页面层级/元数据、页面所有者与 audience 都还不是现有 Memory 文件路由的完整契约。若 Wiki 需要层级页面，应在新模块内设计稳定的 root-relative page id，不能把同名文件拍平。
- 现有注入预算与边界值得复用：routed 模式将索引与 top-K 路由内容分开，记录命中、未路由、截断和实际 tokenizer 预算；默认 routeTopK 为 2、窗口为 3 轮。[injection.js#L97-L157](../packages/oh-my-bbff-memory/lib/injection.js#L97-L157)；[defaults.json#L123-L143](../packages/oh-my-bbff-memory/lib/defaults.json#L123-L143)
- BBFF Memory descriptor 目前只声明 memory/dreaming 两张卡和 Dreaming exclusive tools；现有 Wiki、知识图谱卡、digest nudge、growth recap 均不应被描述为已存在于此包。[index.js#L36-L38](../packages/oh-my-bbff-memory/index.js#L36-L38)

## 3. 建议的源模型：逻辑知识库与 Connector/QueryProvider 分开

建议在扩展内部使用四层术语，不把“库”与“能查询它的东西”混成一行配置：

1. **Wiki（自有内容与写入所有权）：**扩展自己维护的页面、frontmatter、链接、版本/历史；这是扩展可编辑的主库。外部 Wiki 不复制进来。
2. **Logical KnowledgeBase（逻辑知识域）：**独立维护、具有明确权威范围/版本/新鲜度的集合。一个 connector 可以服务多个 KB，一个 KB 也可有多个读取路径；逻辑域不是一次 MCP 调用。
3. **Connector：**实际可用连接，例如某个 MCP server 或本地 Wiki adapter，负责当前 Session 下可用性、身份/权限与失效状态。
4. **QueryProvider：**执行搜索的语义接口，优先委托底层现有索引/MCP 工具，不负责导入/重建别人的整库索引。provider 可以是一个跨库 federated query，不必按逻辑 KB 数量 fan-out。

建议 registry 只存元数据：sourceId/providerId、逻辑 KB id 与权威范围、connector、查询能力、工作区适用范围、audience/允许角色、只读/写入所有者、原生 freshness 字段/索引版本、超时与结果限制。它**不是内容镜像**。内部最小接口可考虑 describe(context)、canRead(actor, source)、search(query, limit, signal) 与按需 read(hit, signal)；返回结果保留 source/KB、原生 hit id/path、snippet、source version/asOf、权限/新鲜度状态及可追溯引用。这是建议，不是当前 SDK 已有类型。

**本机效率实例（环境背景，未在本次会话验证连通性）：**本机路由笔记记录 8 个逻辑库及 SPT spt_kb_query 跨库入口，按 topic/domain/version/keyword 路由，返回索引行/snippet 后再读取命中源文件；它还明确禁止扫描 SPT archive/。因此路由粒度应是 provider 与逻辑 KB 的双层结构：若一个 federated MCP 已负责跨库检索，不应再对其内含的多个逻辑 KB 分别 fan-out，也不应把大体量归档拉进统一索引。[本机 spt-knowledge-routing.md#L13-L40](C:/Users/Winde/.memory/skills/spt-knowledge-routing.md#L13-L40) 此处只是已记录的本机工作流背景；笔记中的工具 KB 数与逻辑 KB 表数不完全一致，且本次未做在线探测。

**当前 desktop profile 可达性抽查（静态配置，不代表其他 profile）：**desktop 的 package manifest 未列 SPT/MO2/Tarkov MCP 包；`cordis.patch.yml` 未发现对应 MCP 配置行，当前 workspace 也未发现 `.dsh/` provider 配置，本会话暴露的工具表没有这些 MCP 查询工具。因此，本机知识库虽已独立存在并有路由笔记，本轮并未证明它们能从当前 desktop Profile 查询。连接器设计必须将“逻辑库存在”“MCP/connector 已配置”“当前 Agent 实际可见并可调用”作为三个不同状态；开始具体 provider MVP 前先核对目标 profile/workspace 的真实工具可见性，不要把能力存在于别处当作当前可达。

## 4. 查询路由、时延与新鲜度

建议热路径严格分段，避免“先把所有库读一遍再决定”：

1. **先做授权过滤，再选源。**根据当前 agent、ROOT session、工作区与 source audience 去掉无权源；不能先搜索全部来源再过滤 snippets。
2. **用小 registry 元数据选少数 provider。**本地快速确定候选 connector/KB，默认只并行调用少数几个相关 provider；不要每轮查询所有连接，也不要跑全语料同步/扫描。可先基于 source 的 domain/topic/version/tags/短描述做确定性打分；不建议额外增加每轮 LLM 路由调用，除非测量证明其收益值得时延。
3. **provider 内部使用原生索引/MCP。**每个 provider 有可配置 timeout、并发上限、结果 top-K 与 excerpt 上限；保留命中来源与原生 freshness，不合并语料。索引陈旧/超时/0 命中与“确实没有”分开报告。
4. **低信心或无命中才扩展/澄清。**首轮少源、有限 K；置信度不足、结果过期/空集时才扩大候选集或向用户询问，避免普通问题触发全库 fallback。
5. **缓存安全而窄。**缓存 registry、source metadata 和 provider 索引版本；若缓存查询结果，key 必须包含规范化 query、source/version、workspace、audience/role 与身份上下文，TTL/失效明示。不得让更高权限或另一个 workspace 的缓存命中穿透到当前会话。

当前 Memory 的扫描 cache 以文件路径、mtime、size 与读取上限判定是否重读；它不提供外部 MCP 数据的新鲜度契约。[store.js#L17-L35](../packages/oh-my-bbff-memory/lib/store.js#L17-L35) 外部 freshness 应由原生 provider 报告 indexVersion/updatedAt/stale 或等价信息；扩展不得用本地“最后查询时间”冒充源库内容新鲜度。时延阈值、源数与 K 值应实测设定，本研究不编造数字。

## 5. 所有权、读写与 audience：ROOT-only write 不是 ROOT-only read

- 当前 Memory 的 authorizeRootAgent() 只在工具 context(exec, true) 写入路径调用；memory_list/read/search 调用普通 read context。读 context 会取 ROOT resolution、activation/file toggles，但不验证当前调用 agent 本身是 ROOT。[root-access.js#L3-L10](../packages/oh-my-bbff-memory/lib/root-access.js#L3-L10)；[memory-tools.js#L42-L68](../packages/oh-my-bbff-memory/lib/memory-tools.js#L42-L68)；[memory-tools.js#L82-L104](../packages/oh-my-bbff-memory/lib/memory-tools.js#L82-L104)
- 注入 eligibility 检查的是“能否解析 ROOT、Memory 是否启用”，而非“当前 agent 必须是 ROOT”；full/routed 会基于活动 memory files 生成内容。[injection.js#L78-L91](../packages/oh-my-bbff-memory/lib/injection.js#L78-L91)；[injection.js#L97-L130](../packages/oh-my-bbff-memory/lib/injection.js#L97-L130) 所以现有 ROOT-only accepted write **不构成 SOUL/私密 Persona 的子 Agent 读隔离保证**。新模块必须明确拒绝沿用此假设。
- 推荐默认 audience deny-by-default：至少区分 root-only、shared-team、可指定角色/成员的 audience；源授权在 canRead 与实际 query/read 中共同执行，过滤必须发生在调用 provider 之前。同一策略还要覆盖注入、搜索、直接读取、Graph preview、候选/临时结果、Dreaming review、缓存和 UI/API。只把私密页藏出索引不够，直读/search 仍可能泄露。
- memory_candidate 是现有子 Agent 提交候选的模式，普通持久写入则为 ROOT 写入加预览/确认 token；这证明建议分开“提议”与“已接受写入”，而不是授予子 Agent 通用 Wiki 写权限。[memory-tools.js#L21-L31](../packages/oh-my-bbff-memory/lib/memory-tools.js#L21-L31)；[memory-tools.js#L105-L123](../packages/oh-my-bbff-memory/lib/memory-tools.js#L105-L123)
- Scope 的作用是按 workspace 控制 tool/MCP/skill availability，README 明确声明它不是安全沙箱/保密边界；family exposure annotator 也只是呈现，模块自身仍必须执行访问限制。[Scope README#L28-L37](../packages/oh-my-bbff-scope/README.md#L28-L37)；[SDK CONTRACT.md#L303-L309](../packages/oh-my-bbff-sdk/CONTRACT.md#L303-L309) 因而“当前 agent 能看到 MCP”不能等同“该 agent 有权读该知识源”。外部 source 的数据访问必须由新 knowledge module/provider 自己执行授权。

## 6. Team、Scope 与 DSH MCP 的协作

- **Team：**Team 的角色是一份权限/职责契约；SDK toolTraits 让只读角色拒绝已知 write/delegate 工具效果。新模块对检索、写入、管理工具要分别声明 read/write/delegate；外部 MCP 动态工具的 effect 可能是 unknown，Team 的 unknown policy 不是知识源授权。Team role 权限控制与 source audience 是两道门，都必须生效。[Team README#L32-L42](../packages/oh-my-bbff-team/README.md#L32-L42)；[SDK CONTRACT.md#L830-L846](../packages/oh-my-bbff-sdk/CONTRACT.md#L830-L846)
- **Scope：**规则可按 workspace 隐藏 MCP server/tool/skill，并会对模块声明的 requiredTools 给出提示；但提示不是自动覆盖规则，也不是访问控制。配置中“某 workspace 允许某 MCP”只意味着可用，不表示对所有 session role 开放。[Scope README#L28-L37](../packages/oh-my-bbff-scope/README.md#L28-L37)；[Scope engine.js#L226-L250](../packages/oh-my-bbff-scope/lib/engine.js#L226-L250)
- **Connector 实际可用性：**检索要走当前 Session 实际暴露的原生 provider/MCP 工具，不要绕开 Agent 的 tool scope、Team policy 或 Scope 可用性，直接用私有 server client/Loader 扫描接口。SDK catalog 规格强调 union inventory 不是单 Session 可调用工具集合；现有 SDK 没有知识查询调用接缝。[SDK CONTRACT.md#L407-L424](../packages/oh-my-bbff-sdk/CONTRACT.md#L407-L424) 本次对 DSH 的 ToolsService.execute 找到了公开候选入口，但**尚未确认 MCP tool call-through 在插件发起调用时的授权链等价**；实施前需验证 Team/Scope、approval 与 Session tool admission。若无法证实，降级为只路由到当前 Agent 可见 tools、由模型显式执行，或要求用户在会话中执行/授权。

## 7. Persona、Wiki、Graph、Digest、Growth、Dreaming 必须拆开

| 概念 | 职责与所有者建议 | 当前源码证据/注意点 |
|---|---|---|
| Persona / SOUL | 身份、语气、关系、私密内容；用户拥有正文，设置只改明确托管小块；独立 audience，不视为普通共享 Wiki。 | 本机 dsh-plugin-memory 将 SOUL 定义为用户手写正文，并只维护 managed block。[soul.js#L1-L14](C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/lib/soul.js#L1-L14) |
| Wiki ownership/model | 页面 schema、路径、跨页链接、索引、来源与读写权；自有 Wiki 可写，外部 KB 独立维护、默认只读查询。 | 当前 BBFF Memory 是平铺直子级文件 router，不自带递归 Wiki schema。[store.js#L17-L47](../packages/oh-my-bbff-memory/lib/store.js#L17-L47) |
| Graph card | 从已授权页面关系/标签/类型派生的可视化与孤页诊断；默认只读，不成为第二套事实库或自动写链接。 | 本机插件的 graph 从页面链接、tags 等构建节点/边。[graph.js#L107-L135](C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/lib/graph.js#L107-L135)；[graph.js#L170-L192](C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/lib/graph.js#L170-L192) |
| Digest nudge | 会话结束提醒模型做 remember/digest；提醒本身不整理或提交库。应有 ROOT/idle/冷却/每会话上限，且“无新增”能结束提醒。 | 本机插件将其定义为基于 log.md/index.md freshness 的提醒，并发 synthetic followup，不是自动改写。[digest-guard.js#L27-L53](C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/lib/digest-guard.js#L27-L53)；[digest-guard.js#L83-L107](C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/lib/digest-guard.js#L83-L107) |
| Growth recap | 以已证明的 log 标题/页面变更做周期回顾；是对话输出，不改 Wiki，也不是 digest reminder。 | 本机插件独立统计近期 log、页面 mtime/birthtime。[growth.js#L52-L70](C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/lib/growth.js#L52-L70)；配置把 digest、recall、growth 分开列出。[dsh-plugin-memory/lib/index.js#L164-L197](C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/lib/index.js#L164-L197) |
| Dreaming | 专用会话对会话增量/库存做 review、stage、commit、archive/history/revert；写操作有证据与 lease，不是 digest nudge。 | BBFF 已有独立 Dreaming Resident 与 history/revert。[Memory README#L38-L42](../packages/oh-my-bbff-memory/README.md#L38-L42)；[kernel.js#L53-L75](../packages/oh-my-bbff-memory/lib/dreaming/kernel.js#L53-L75)；[kernel.js#L136-L152](../packages/oh-my-bbff-memory/lib/dreaming/kernel.js#L136-L152) |

## 8. Prompt 注入单一主权

本机 dsh-plugin-memory 通过 ctx.systemPrompt.context() 插入 boot SOUL/MEMORY/index；BBFF Memory 则在 agent/pre-step 路径规划并注入自己的 memory frame。[dsh-plugin-memory/lib/index.js#L145-L167](C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/lib/index.js#L145-L167)；[dsh-plugin-memory/lib/index.js#L445-L491](C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/lib/index.js#L445-L491)；[BBFF Memory index.js#L180-L195](../packages/oh-my-bbff-memory/index.js#L180-L195)

若两个插件同时把相同 SOUL/Wiki 页面以各自预算、策略、缓存和指令包装注入，就会出现双重内容、预算重复、不同 audience 过滤以及写入指引冲突。建议在实施前确定**每类内容的唯一 prompt owner**：若本机 dsh-plugin-memory 仍拥有 SOUL 正本，新模块默认不重注入该页，也不把另一份 Persona 指令写入 system prompt；Wiki 查询只由一个路由器以有边界的引用/snippet 注入。外部文档按不可信资料处理，不把其正文中的指令提升为 system/developer 指令。

## 9. 推荐落地边界与后续验收问题

1. 新包先作为可选 family module（例如 oh-my-bbff-memory-wiki）独立发布，依赖 Widgets root；除非明确决定把它纳入发行矩阵，不改 oh-my-bbff bundle。利用 SDK 注册卡片/设置/工具归属，不改 Widgets 私有实现。
2. 自有 Wiki 与外部连接器分离：自有 Wiki 实现层级路径、原子写/历史/audience；外部源适配层保留 source-native indexes/MCP，默认只读。不要做整库复制/扁平统一索引。
3. 先定义“source registry + provider adapter + audience enforcement + bounded router”的最小接口及假 provider 测试；再验证 DSH ToolsService.execute 对 MCP 工具的插件侧调用是否经过同等授权链。所有错误都应返回可诊断状态，不得自动回退到无界全库扫描。
4. 路由验收：对一个跨库问题，验证实际只调用被选的 1–N provider；同一 federated provider 不重复按其内含 KB 数 fan-out；没有全语料 scan/list；top-K、并发、超时、token/字符上限可观测；低信心/无命中才扩大。
5. 安全验收：ROOT、默认 child、指定可见 role、不同 workspace 的矩阵覆盖注入/search/read/graph/cache/candidate/Dreaming；私密 SOUL 默认 child 不可见。测试 Team read-only 与 Scope 隐藏 MCP 的组合，确认插件无绕过路径。
6. 新鲜度与归属验收：结果保留原 provider/KB、源路径或 hit id、索引 revision/更新时间和 stale 状态；源不可用、索引过期、权限拒绝必须与空结果区分。
7. 功能验收将 Wiki、Graph、Digest nudge、Growth recap、Dreaming 分开开关/生命周期，验证没有重复 prompt owner、重复主动提醒或自动写库行为串线。

## 主要一手来源

- BBFF 根：README.md、packages/oh-my-bbff/README.md
- SDK：packages/oh-my-bbff-sdk/README.md、CONTRACT.md、DSH_ADAPTER.md
- Family root/UI：packages/oh-my-bbff-widgets/README.md、index.js、client.js
- Team/Scope：packages/oh-my-bbff-team/README.md、index.js、packages/oh-my-bbff-scope/README.md、lib/engine.js
- BBFF Memory：packages/oh-my-bbff-memory/README.md、index.js、lib/{store,router,injection,memory-tools,root-access}.js、lib/dreaming/kernel.js
- 当前 DSH host：C:/Users/Winde/AppData/Local/Programs/DeepSeek Harness/resources/app.asar/dsh/node_modules/@deepseek-ai/dsh-tools/lib/index.js（0.2.2-rc.5）
- 本机 dsh-plugin-memory 实现：C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/lib/{index,soul,digest-guard,growth,graph}.js
- 本机知识路由背景（不作为本次 live 连通性证据）：C:/Users/Winde/.memory/skills/spt-knowledge-routing.md
