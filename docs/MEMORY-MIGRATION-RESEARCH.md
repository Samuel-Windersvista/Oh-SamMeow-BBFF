# BBFF Memory 与 dsh-plugin-memory 迁移研究

> 范围：只读检查当前仓库的 Oh-My-BBFF Memory 源码、README、SDK family contract，以及本机 dsh-plugin-memory 0.19.5 源码/docs；未安装插件、未执行插件命令、未读写安装配置。BBFF package 当前声明版本为 1.0.0，DSH 版本以本机 package.json 为准。本报告中“本机 lib/… / docs/…”行号均相对于源码根 C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/。

## 结论摘要

两者都用 Markdown，但不是同一套运行时或存储模型。dsh-plugin-memory 是以全局/可配置单库为中心的 wiki 工作流：保留用户维护的 SOUL、schema、index、层级页面和 git 格式，用 DSH systemPrompt.context() 做 boot 注入，并附带 last_access、CLI、图谱及 digest 提醒。oh-my-bbff-memory 是围绕 DSH Agent 执行链的预算化记忆插件：全局 + 当前 ROOT cwd 工作区目录、非递归文件扫描、full/routed 注入、模型工具、根会话写入权限，以及定时 Dreaming Resident 的证据增量审阅/暂存/提交/回滚。两套机制在“内容文件可读”层部分兼容，运行时、路径寻址、注入与自治写入不能直接互换。

推荐：保留 BBFF 的 DSH 执行/授权/预算/family 层，先为其增加可选的递归 Markdown Wiki 适配层（相对路径身份和安全边界优先），再按独立阶段加入 last-access、派生图谱 UI 和独立 digest nudge；不要把 DSH 的 systemPrompt 注入器或 DigestGuard 原样叠加在 BBFF 注入链上，也不要把 digest 提醒混作 Dreaming 自动改写。

## 功能对照（源码事实）

| 维度 | oh-my-bbff-memory | dsh-plugin-memory 0.19.5 |
|---|---|---|
| 存储形态 | $DSH_HOME/memory 全局目录 + ROOT cwd 下 .dsh/memory 工作区目录；.opencode/memory、.agent/memory 可作为只读兼容来源。工作区写入只落 .dsh/memory，旧来源用 tombstone 覆盖而不改原文件。（packages/oh-my-bbff-memory/README.md#L3-L8、#L54-L60；lib/directories.js#L5-L34） | 单个 memoryDir，默认 ~/.memory；可指向项目目录以隔离，但没有自动将全局库与当前工作区库合并的声明。（C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/lib/index.js#L43-L64；docs/CONFIGURATION.md#L5-L29；docs/DESIGN.md#L62-L70） |
| 发现与检索 | 逐目录、非递归：只读取每个指定目录的直接 .md 文件；目录项必须是普通文件且文件名非隐藏。全局目录及每个配置工作区目录分别扫描。routed 模式生成每个活动文件的路由索引，按最近真实用户输入确定性打分，取 top-K 文件注入，另有 read/search 工具。（packages/oh-my-bbff-memory/lib/store.js#L17-L47；lib/router.js#L160-L203、#L211-L260；docs/design.md#L333-L365） | Wiki 页面递归遍历指定分类目录；CLI 也递归扫描 .md 页面（跳过点目录和 .git），支持层级目录及相对路径页面。（C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/lib/pages.js#L42-L63；scripts/memory.mjs#L47-L64） |
| 注入 | full 注入所有启用文件但受 token/字节预算约束；routed 注入路由索引 + 本轮命中的全文。实际在 Agent agent/pre-step 规划，按组件签名去重/替换，并以 session event 的 post-commit 观察确认注入已发生。（README.md#L33-L40；lib/injection.js#L74-L90、#L95-L157、#L159-L189） | 通过 ctx.systemPrompt.context() 注册 boot block，不依赖模型主动调用 skill；runtime context projection 去重。默认注入 SOUL、MEMORY、index，recent log 另作为独立 context section；字符预算支持逐文件分配。（本机 lib/index.js#L445-L510；lib/boot.js#L20-L43、#L99-L123；docs/DESIGN.md#L25-L28） |
| 人格 / Wiki | BBFF 支持存储、工具读写、注入一般 Markdown；router 解析 name、description、首段/标题并造索引，不等于实现了 DSH 的 SOUL 铸魂、salience 衰减或 Markdown Wiki 维护协议。（packages/oh-my-bbff-memory/lib/router.js#L61-L85、#L160-L183；docs/design.md#L85-L104） | SOUL 是用户拥有的正文；管理块只编辑名字/称呼/简要人格，保持正文其他部分不动，BOOTSTRAP.md 状态用于首次铸魂流程。README/skill 定义 SOUL + MEMORY schema + index + 分类页 + log 工作流。（本机 lib/soul.js#L1-L16、#L25-L29、#L203-L234；lib/boot.js#L201-L243；README.md#L43-L52；skills/memory.md#L5-L21、#L30-L35） |
| 图谱 | 当前 Memory 包路由索引是文件元数据索引，不是关系图；所查 README 和 Memory 主实现没有 dsh 式图谱端点/卡片。此处仅指本包所查源码，不代表整个家族没有图形功能。 | buildMemoryGraph 遍历页面，以 Markdown 相对链接、共享 tags 和可选同 type 连边；节点保留 type/tags/salience/last_access，可给孤立页产出建议。建议是推断而非事实，CLI 明确只报告不自动写链接；3D graph 在插件 UI 展示。（本机 lib/graph.js#L107-L135、#L170-L233、#L253-L273；scripts/memory.mjs#L232-L260；docs/DESIGN.md#L51-L60） |
| Digest / 整理 | Dreaming 是独立的 LLM review 工作流：每 6 小时唤醒 Resident，读取 checkpoint 以来的用户文本增量和记忆库存，调用专用 dream_* 工具 stage，再 transaction commit；支持 history/revert。它不是“提醒模型写记忆”。（packages/oh-my-bbff-memory/README.md#L38-L42；docs/design.md#L106-L124；lib/dreaming/kernel.js#L53-L75、#L136-L152） | DigestGuard 是提醒，不是自动 digest/写入：ROOT Agent 到 agent/turn-stopping 且 idle 时检查 log.md / index.md 最新 mtime；超时后 agent.followup() 发 synthetic 用户提醒，带 index drift 提示、每会话上限/cooldown，并参与共享 proactive lock。同插件 weekly growth recap 是另一种主动对话输出：只从 log.md 标题和页面 mtime/birthtime 汇总近期变化，经 recall channel 最多按周发送、记 last delivery；它不写库，也不等于 digest nudge 或 Dreaming。（本机 lib/digest-guard.js#L27-L33、#L61-L73、#L83-L107、#L142-L204；lib/growth.js#L52-L70、#L94-L113、#L127-L151、#L181-L200；docs/DESIGN.md#L36-L45；docs/PROACTIVE-PROTOCOL.md#L15-L61） |
| last_access / CLI | 已查 BBFF Memory 扫描、工具和 README 未见 last_access 更新器或用户 CLI；package 声明 check-package / prepack 脚本，无 bin 字段。（packages/oh-my-bbff-memory/package.json#L27-L36、#L38-L51；lib/store.js#L17-L47） | 对 boot 实际交给模型的文件/引用，在首条真实用户消息且注入 gates 放行后更新 last_access；保留原换行且没有字段时不臆造。提供 dsh-memory init/search/touch/graph/checkup/index/lint/status/pack/unpack。（本机 lib/index.js#L574-L627；lib/pages.js#L80-L94、#L97-L145；scripts/memory.mjs#L1-L19） |
| 启用门控 | ROOT 解析失败时不注入；激活开关、每 ROOT session 的文件禁用/例外和模式开关影响规划，工作区以 ROOT cwd 为准。共享 bbffFamily.resolveRoot() 是 ancestry/cwd 来源；accepted writes 要 fresh root 证明，subagent 只能读或提交候选。（packages/oh-my-bbff-memory/lib/injection.js#L78-L91；lib/root-session.js#L21-L43；lib/root-access.js#L1-L10；lib/toggles.js#L55-L93；SDK CONTRACT.md#L848-L857） | 全局 enabled/autoInject、session override、disabledWorkspaces 控制库启用；deferUntilUserSpeaks 和 activeSessionOnly 两 gate 默认开启。active 是“最近收到真实用户消息的 live ROOT Agent”代理，不是浏览器焦点；同一 tracker 被 boot、digest、recall 共用。（本机 lib/session-gate.js#L9-L19、#L196-L210；lib/activity-tracker.js#L1-L16、#L38-L59、#L78-L123；lib/index.js#L164-L173、#L445-L462） |

## BBFF 的扫描、路由与注入边界

1. collectMemory.scan() 用 readdirSync(dir) 后只过滤直接 entry.isFile() 的 .md，没有对目录递归；因此 DSH 常见的 identity/、user/、projects/ 等嵌套页面，直接指向 BBFF 目录时不会被 Memory inventory、search 或 routed index 发现。该结论来自实现，不是 README 对 Markdown 的概括。（packages/oh-my-bbff-memory/lib/store.js#L17-L47）
2. routed 索引候选来源是 frontmatter 简单标量 name/description、一级 # 标题与文件名；prompt 输出一行含 key/scope/file/name/description/headings/bytes。匹配对名称、描述、标题、文件名分别赋权 3、2、2、1.5，中文做 CJK bigram，使用 IDF 排序；选中文件按路由预算注入全文。它不会因为 DSH index.md 的链接天然获得图谱或递归索引。（packages/oh-my-bbff-memory/lib/router.js#L61-L85、#L160-L183、#L211-L229、#L271-L291）
3. 注入不是静态拼接一段 boot block：规划先解析 ROOT、扫描/去重、读取 toggle、算模型上下文预算，再在 pre-step 注入不同组件；候选是否被 host 接受从后续真实事件确认。若另加 DSH systemPrompt.context() 注入同一文件，会形成第二个注入来源；两插件没有共同的 projection/dedup 状态。（packages/oh-my-bbff-memory/lib/injection.js#L74-L90、#L134-L157、#L159-L189；本机 docs/DESIGN.md#L25-L28）

## ROOT / workspace 与 BBFF family 集成

- BBFF Memory resolveMemoryDirectories() 把全局根定为 $DSH_HOME/memory，工作区路径必须是 ROOT cwd 下相对路径，拒绝绝对路径、盘符与 .. 越界；.dsh/memory 是写目录，其他配置目录 read-only。文件身份包含 workspace:<directory>/<name>，可识别同名 legacy source 的 shadow/tombstone。（packages/oh-my-bbff-memory/lib/directories.js#L5-L34、#L36-L55）
- Memory 的 FAMILY_DESCRIPTOR 声明 id=memory、locale、API、ui.cards=['memory','dreaming']、settings=true、owned tools + toolTraits、permission layer、Dreaming exclusive tools，并在 host 注册；client 通过 bbffUi 注册两张卡和设置区。Widget root 负责 chrome、布局、拖拽/折叠/尺寸/持久化；模块必须用 SDK family/UI 注册，不应向 root 私有源码耦合。（packages/oh-my-bbff-memory/index.js#L36-L38、#L178-L180；client.js#L280-L286；SDK CONTRACT.md#L1016-L1043、#L1056-L1071）
- Team 与 Memory 的互操作点是声明的 tool effect/requiredTools 及 family catalog，不是让 Team 拥有用户记忆写权限。SDK 明示 Team 的 read-only role 用 toolTraits 判定 BBFF 工具的 write/delegate，requiredTools 是依赖声明；Team 从 family catalog 读取权限目录。Memory 普通接受写入仍要 ROOT 授权，子 Agent 经 memory_candidate 提议；Resident 的 7 个 dream tools 单独 exclusive。（packages/oh-my-bbff-sdk/CONTRACT.md#L830-L846；packages/oh-my-bbff-team/index.js#L114-L123；packages/oh-my-bbff-memory/docs/design.md#L87-L104；lib/root-access.js#L3-L10；index.js#L38）
- Scope 使用 family 提供的 resolveRoot() 而非竞争实现 ancestry walker，并消费 catalog/descriptor 做 workspace scope policy；因此移植时必须保留 BBFF root resolver 与准确 toolTraits，不要把 DSH 的 session ID/workspace override 模型硬塞成另一套 root 链。（SDK CONTRACT.md#L848-L857；packages/oh-my-bbff-scope/lib/engine.js#L88-L112、#L164-L180；packages/oh-my-bbff-scope/lib/catalog.js#L11-L18、#L49-L57）

## 移植评估：直接复用 / 需重构 / 不可直接移植

### SOUL 与子代理隔离：默认拒绝共享

SOUL 是身份/关系/边界等高敏感内容，不应因它是 Markdown 就默认进入所有 Agent 的共享记忆。当前 BBFF 的写权限是 ROOT-only，但读权限不是：memory_list/read/search 仅调用 context(exec)，而 context 只在 write=true 时调用 authorizeRootAgent；注入规划检查的是 resolved ROOT 与 activation，不检查当前 Agent 是否 ROOT。于是一个可解析 ancestry 的子代理在 ROOT 激活允许时，不能假设看不到全局 SOUL：它可能经 full/routed 注入，且也可经只读 memory tools 查询。这里区分“子代理不能接受写入”和“子代理不能读取人格”，后者不是现有默认保证。（packages/oh-my-bbff-memory/lib/memory-tools.js#L29-L60、#L81-L103；lib/injection.js#L78-L91、#L97-L130；lib/root-access.js#L3-L10）

迁移默认采用 deny-by-default 的内容 audience：SOUL/关系/私密人格页不放进会对普通子代理开放的 shared global bucket；增加明确的 root-only / selected-role visibility metadata，注入和 memory_read/search 都执行同一 policy，Dreaming、Team 子代理另设明示允许范围。仅隐藏 router index 不够，因为 read/search 仍能取回；仅限制 write 也不够。至少要有 fixture 验证 root 可见、默认 child 不可见、授权角色可见、受限页不可被 child 读取或通过 candidate proposal 复制/外传。

### 可直接复用（数据与规范层）

- 将 SOUL.md、MEMORY.md、BOOTSTRAP.md、index.md、log.md 及层级 Markdown 页作为内容迁移，保留 frontmatter、链接、tags、salience、来源和 Git 历史；不要把 DSH 插件安装目录/运行态当作数据库。dsh 设计文档明确格式由用户拥有、插件管理 workflow；BBFF 读普通 Markdown。（本机 docs/DESIGN.md#L3-L4、#L72-L74；README.md#L45-L52；BBFF README.md#L3-L8）
- 迁移既有 SOUL 正文可行；保留 SOUL 手写部分，不要只搬 managed profile 三字段，也不要把人格自动压缩进 BBFF 新模板。管理 UI 的写入代码不能原样复用。（本机 lib/soul.js#L1-L16、#L203-L234）
- last_access、graph 节点/边定义、CLI 的 index/checkup 思路可作规格参考；两个包均声明 MIT，但复制源码须保留许可证及第三方组件 notices，尤其 tokenizer/YAML/前端依赖。（本机 package.json#L1-L8；BBFF package.json#L1-L7；BBFF THIRD_PARTY_NOTICES.md）

### 需要重构（有价值的能力）

1. 递归 Wiki 文件索引是首要工作，而且这是根本路径模型改造，不是给 scan() 加递归就结束。当前工具 schema 把 file 定义为 safe plain Markdown filename，ensureMemoryFile 明确拒绝目录分隔符；resolveMemoryTarget 只 join(memoryRoot, basename)，listMemoryFiles 只列每个配置根的直接子项；workspace toggle key 中的 slash 当前用于区分配置 memory directory 与 basename，不是任意嵌套页面路径。Dreaming stage/change/history 同样以 scope、file、configured directory 识别目标。要新增 store-relative POSIX relPath，并同步改造 list/read/write/delete/search、inventory key、toggle 文档/版本迁移、dedup/legacy-shadow、Dreaming stage manifest/history/archive/revert、路由链接解析和 UI；每个读取/写入均校验 realpath 仍在所属 global 或 ROOT workspace root 内。不能只把所有页面拍平成 basename：不同目录可能同名，且相对链接会断。routed 可继续用现有生成式 index，但让它扫描新 PageCatalog，额外读取 title/summary/tags/salience；保留 DSH index.md 的编辑用途，不把它当作唯一自动生成索引。（packages/oh-my-bbff-memory/lib/memory-tools.js#L24-L27、#L82-L89；lib/dreaming/changes.js#L13-L34、#L42-L68、#L77-L92；lib/store.js#L17-L47；lib/toggles.js#L10-L21；lib/directories.js#L49-L55）
2. last_access：根据实际上被接受的 injection receipt 标页，FULL 标实际 included files，ROUTED 只标该轮实际注入命中，避免仅计划/仅在目录中发现就更新。复用 DSH frontmatter 约定，但写回纳入 BBFF file identity、history/atomic write 与 ROOT 权限；不要在注入 callback 内做副作用。DSH 的实现也把写入放在首条 user event、gates 之后。（BBFF lib/injection.js#L159-L189；DSH lib/index.js#L574-L627）
3. 图谱：将 DSH graph 的 explicit Markdown links + shared tags（type edge 默认关闭）作为派生只读 API/数据模型；再用 BBFF widgets 增设独立 family card。建议链接须标“推断/建议”，不能自动写入当事实。复用算法概念，不照搬 DSH React/Canvas UI；UI service 要求模块只用 BbffUiKit 且不依赖 root 内部样式。（DSH lib/graph.js#L170-L233、#L253-L260；SDK CONTRACT.md#L1024-L1043）
4. digest nudge：若保留 DSH 的会话末记忆沉淀提醒，应是与 Dreaming 分离的 ROOT-only 机制，使用 host 已有 activity/session gates、真实 store mtime、quiet/turn boundary、max/cooldown 和 proactive speech floor；由模型通过受限 memory_* 工具决定写什么。不能以“文件未变”自动推断无内容，也不能直接调用 Dreaming commit。DSH nudge 本身只 followup 提醒，不执行写入。（DSH lib/digest-guard.js#L161-L204；BBFF docs/design.md#L106-L124）
5. CLI：为 BBFF 新建独立、显式路径/DSH_HOME-aware 的只读优先 CLI（如 status/search/lint/graph/export）；写操作与 BBFF 同一安全校验、archive/history 语义，不能把 dsh-memory 命令指向 BBFF 目录就当完成移植。（DSH scripts/memory.mjs#L1-L19；BBFF package.json#L27-L36）

### 不可原样移植 / 不建议耦合

- DSH boot hook：ctx.systemPrompt.context() 与 BBFF 的 agent/pre-step 组件式注入是不同 host hook、缓存与准入语义。双开同一库可能把 SOUL/索引/页面注入两次、预算超限，且 BBFF routed 模式的按轮更新与 DSH boot snapshot/live 不一致。迁数据，不迁第二套注入器。（DSH lib/index.js#L445-L510；BBFF lib/injection.js#L159-L189）
- DSH SessionGate 与 BBFF ROOT toggles：前者按 session ID override + disabledWorkspaces cwd path boundary；后者按共享 ROOT session ID、ROOT cwd、逐文件/模式 toggle，并从 family resolver 获取 root。状态不可简单映射，不能用子 agent cwd 或 DSH gate 覆盖 BBFF policy。（DSH lib/session-gate.js#L9-L19、#L196-L210；BBFF lib/root-session.js#L21-L43、lib/toggles.js#L55-L93）
- SOUL 编辑 API、DigestGuard 的 Agent hooks、dsh-memory CLI 和原 UI 均绑定 DSH 插件内部服务/路由/客户端，不是 SDK 可复用接口；可重写功能，不是调用 BBFF family contract 就能获得。（DSH lib/index.js#L123-L143、#L944-L996；docs/DESIGN.md#L6-L23；BBFF SDK CONTRACT.md#L964-L1043）
- Dreaming Resident 与 DSH digest 不是同一模块的不同名字：前者从 session persistence 增量读取用户文本、维护 checkpoint、基于证据 stage/commit；后者只在 idle turn-stopping 边界提醒。并行移植而不设优先级会造成两类提醒或重复写入。（BBFF lib/dreaming/sessions.js#L19-L37、#L54-L103；lib/dreaming/kernel.js#L136-L152；DSH lib/digest-guard.js#L1-L17、#L161-L204）

## 推荐架构与实施顺序

1. 先定唯一事实源与迁移映射：保留 DSH Markdown/Wiki 为导入来源，备份后按 global / 每个 workspace root 区分目标；相对链接按迁移后的根重写或报告失效链接。避免将一个全局 SOUL 无意复制到每个 workspace；跨 workspace 可见性需用户决定。
2. 数据层适配：增加递归安全 PageCatalog（scope + relativePath + sha/version + frontmatter），供所有 Memory API 与 Dreaming 共用；不改变既有 ROOT resolver、工作区读写安全和 tombstone 规则。
3. 保持一个注入 owner：在 BBFF 现有 full/routed injection 中完成 DSH Wiki 页的发现/路由，不启用 DSH 插件对相同文件的第二次 boot injection。明确 boot/routed 规则和 token 预算。
4. 后加派生能力：先 last_access（基于 accepted receipts），然后 read-only graph API + bbffUi card，最后在确认需求后另加 digest nudge。Dreaming 继续独立负责有证据的定时整理、history/revert。
5. family / policy 验收：descriptor 继续声明准确工具及 read/write/delegate traits、exclusive Dreaming 工具和 permission layer；Team read-only roles 不能获得 root write；Scope 对 ROOT workspace 的路径规则一致；widget 缺失时 host Memory 仍 standalone。用 SDK contract 验证注册/注销与 module unload 的 UI 生命周期。

## 主要风险与验收条件

- 页面不可见/索引退化：递归层级被现有 BBFF scan 静默漏掉；验收需用双层目录、同 basename、跨层相对链接、CJK metadata 做扫描和路由 fixture。
- 误注入和 token 放大：双插件共用路径会重复注入；full 模式规模会远大于 DSH bootFiles 内容，routed 索引字段不足也会错路由。分别验证 token 预算、索引压缩和 mode transition。
- workspace 混写/越界：DSH 单库与 BBFF ROOT/workspace scopes 不同；验收 ROOT cwd、不以子 Agent cwd 定位、读取目录只读、路径 traversal/symlink 逃逸、旧来源 shadow/tombstone 与同名页面。
- 身份/权限越权：SOUL、人格及用户事实可能跨项目泄漏；Dreaming/Team 子 Agent 不应获 accepted writes。验收 root-only fresh ancestry、subagent proposal-only、Dreaming 专属工具及 Team read-only trait 执行。
- 错误的图谱事实或误触 last_access：标签边和建议边是弱关系/推断；被扫描、路由候选不等于已注入，不能因此刷新访问时间。
- 提醒噪声/自动修改冲突：Digest 需遵守已有 speech floor 与会话 gates；“无新增”也应能解除提醒。Dreaming commit 继续依赖 stage/evidence/history/lease，不借 digest 提醒绕过。

## 主要一手来源索引

- BBFF：packages/oh-my-bbff-memory/README.md；lib/store.js；lib/router.js；lib/injection.js；lib/directories.js；lib/root-session.js；lib/root-access.js；lib/dreaming/{sessions,kernel,schedule,resident}.js；index.js；client.js；docs/design.md；packages/oh-my-bbff-sdk/CONTRACT.md；packages/oh-my-bbff-team/index.js；packages/oh-my-bbff-scope/lib/{engine,catalog}.js。
- 本机 DSH：C:/Users/Winde/.dsh/profiles/desktop/node_modules/dsh-plugin-memory/package.json；lib/{index,boot,soul,pages,activity-tracker,session-gate,digest-guard,graph}.js；scripts/memory.mjs；docs/{CONFIGURATION,DESIGN,PROACTIVE-PROTOCOL}.md；skills/memory.md。
