# 更新日志

本文件记录 dsh-usage-dock 的正式版本。更早版本见 [GitHub Releases](https://github.com/SayrenLin/dsh-usage-dock/releases)。

## 1.6.0 — 2026-12-30

### 适配

- **DSH 0.4（实测 0.4.0-rc.2）**：宿主升级到 0.4 后，插件可直接加载，用量与余额显示正常；本轮补上两处行为变化。
- **会话快照不再带 `eventCount`**：0.4 的 JSONL `SessionPersistence.list()` 只返回 `revision`、`sizeBytes` 等字段。增量统计改以缓存里最后一个已折叠事件的指纹（`tailHash`）为锚，从 `consumed - 1` 读起校验前缀后再折叠尾部；探针为空或不匹配（截断、重写、冷启动）仍回退全量重读，避免长会话每次轮询都重读整段日志。
- **失败 attempt 的计数口径对齐 0.4 `dsh-token-meter`**：`assistant/attempt` 的 `stream` 含 `finish` chunk 时关闭 turn/step 的替换槽，下一次同一 turn/step 的尝试另加；`llm/retry-started` 行为不变。`assistant/chunk` 只保留为 0.2 旧日志兼容分支。
- 兼容声明窗口更新为 `>=0.2.1-rc.2 <0.5.0-0`（`engines.dsh` 与各 DSH peer）；测试环境升级到 React 19.3.1，与 0.4 客户端运行时一致。

### 说明

- 服务端改动（`index.js`、`usage.js`）需要重启 DSH 才生效。
- 离线测试全绿：15 balance / 22 usage / 28 server / 14 client / 44 e2e / 26 modern / 5 compat；另外用已安装的 0.4 `dsh-token-meter` 投影校验了普通结算与含 `finish` 的 attempt 折叠结果一致。

## 1.5.0 — 2026-12-20

### 新增

- **适配 2027 年法定节假日**：按《国务院办公厅关于 2027 年部分节假日安排的通知》（国办发明电〔2026〕10 号）补入 29 个放假日，峰谷计价与峰谷带都会把它们按全天谷时处理。
- **未定价模型可解释**：花费显示为 `—` 时，在花费数字 tooltip 与详情面板底部列出 `costMeta.unpriced` 中未匹配到单价的模型 ID。
- **峰谷日类型随数据下发**：用量接口新增 `peakDay` 字段（周末 / 法定节假日为 `false`），峰谷带在假日不再显示亮琥珀色高峰块。

### 修复

- **余额请求失败后面板卡在「获取余额中…」**：失败状态现在渲染错误块 + 重试按钮，不再被当成加载中。
- **侧栏折叠状态启动后 dock 宽度 / 位置错位**：尺寸观察改绑始终挂载的 `uiRoot`，并在 `wide` 切换后重新测量。
- **补填 API Key 后仍提示「无可用供应商」**：服务端 provider 列表在缓存为 `not-configured` 时重新校验凭据并失效旧缓存；前端空态补刷新按钮。
- **详情面板里的 `title` 悬浮提示仍走原生延迟**：接管监听同时绑定 sidebar root 与 body 浮层宿主。
- **挂机跨午夜后今日数据与热力图停在昨天**：新增 day key 状态并进入 `stats` / `heatData` 依赖（304 也能刷新），旧「今天」选中时自动切换到新一天。
- **壁纸 / 液态玻璃主题下暗色面板发灰、透底、文字对比度低**：插件浮层底色从 `--dsw-alias-bg-base`（壁纸引擎会在 `body` 上把它设为透明）改为 `--dsw-alias-bg-layer-1/2`，保留 `bg-base` 兜底。
- **官方消息泡泡被 dock 挡住**：持久 dock / rail 按钮 / scrim 的 `z-index` 从 30 / 25 降到 0（低于侧栏账户通知的 1）；body 浮层宿主从 900 降到 90（低于 DSH tooltip / menu 100、modal 1000、toast 1100）。
- 峰谷带刻度「9时…」改为走词典，英文界面显示 `9h…`。
- 清理重复 CSS：合并 4 处 `.u_balanceLine` 与 2 处 `.u_dockFrame` 规则。

### 说明

- 服务端改动（`index.js`、`usage.js`）需要重启 DSH 才生效；纯客户端改动硬刷新即可。
- 响应新增 `peakDay` 字段，旧客户端会忽略；客户端在旧服务端缺字段时回退到本地星期判断。
- 离线测试全绿：15 balance / 21 usage / 28 server / 14 client / 44 e2e / 25 modern / 5 compat（8 组测试脚本）。
- 下载资产请重命名为 `dsh-usage-dock.tgz` 安装（本页已按该名上传）。

## 1.4.3 — 2026-12-02

### 修复

- **侧栏里的悬浮卡与详情面板会溢出窗口、把整页顶出滚动条并抖动**：0.2.2 把侧栏滚动区改成了 size container，壁纸/视差插件也会在 UI 包装层上挂 `transform`、`backdrop-filter`。只要祖先链里任一层成为 `position: fixed` 的包含块，浮层就会改锚到该祖先——跑出窗口 → 撑出可滚动溢出 → 整页位移 → 指针离开触发点 → 浮层收起 → 位移回弹 → 再次触发，于是悬停提示根本出不来。
- 现在 4 类悬浮卡（今日花费精确金额、热力图格、会话行、`title` 接管卡）与详情面板统一挂到 `document.body` 的浮层宿主，位置一律按视口坐标计算并夹进视口：面板右侧优先、放不下自动翻到卡片左侧；侧栏展开/收起与窗口缩放时跟着卡片重算。

### 说明

- 纯客户端改动，刷新页面即可生效；服务端与数据口径无变化。
- `react-dom` 走宿主静态模块种子（与壁纸插件同一条路径），不加依赖、不加 `dsh.client.inject`，不会在 profile 里多装一份 React。
- 浮层宿主 `pointer-events: none`，只有面板恢复交互；`z-index` 取 900，压在侧栏之上、宿主模态与菜单之下。
- 离线测试全绿：15 balance / 21 usage / 27 server / 12 client / 36 e2e / 25 modern / 5 compat。

## 1.4.2 — 2026-11-19

### 修复

- **DSH 0.2.2 上「今日花费」与余额变成「—」**：0.2.2 把内置 DeepSeek 路由的 provider id 从 `deepseek-official` 换成了 `deepseek-account`，而 `balanceSchemeOf` 只认旧 id。`pricingFor` 因此不再走官方人民币价目表，catalog 兜底也拿不到价格，`costMeta.unpriced` 里出现 `deepseek-account/deepseek-flash`，整天花费一律 `null` —— 悬浮卡的「今日花费」和面板金额都显示成 `—`。
- **账户登录的余额被当成「无公开余额接口」**：账户登录返回的 `account.scheme` 是 `null`（宿主代签请求），客户端据此判定该供应商不支持余额，把宿主已经取回的余额丢掉了。现在 `mode === "account"` 不再因为 `scheme === null` 降级，与 `isUsableProvider` 的口径一致。

### 说明

- `deepseek-account` 归入 `deepseek` scheme：同一官方端点、同一份人民币价目表，峰谷五折照旧；余额仍由宿主的 account service 代答，不走公开余额接口。
- 服务端改动需重启 DSH 才生效，纯客户端部分硬刷新即可。
- 已在 0.2.2-rc.5 实测：`costMeta.unpriced` 回到 `[]`，当日花费正常出数。

## 1.4.1 — 2026-11-12

### 修复

- **市场卡片的「宿主依赖未知」**：插件此前只声明了 `engines.dsh`，而市场只从 `engines.dsh` 或「同版本线 `@deepseek-ai/dsh-*` peer」里读宿主需求，**未声明就保持未知**。现在把实际用到的宿主包全部写进 `peerDependencies`：`cordis`、`dsh-llm`、`dsh-credentials`、`dsh-session`、`dsh-session-persistence`、`dsh-settings`、`dsh-host-webserver`、`dsh-client-locale`、`dsh-client-ui-primitives`。
- **客户端 UI 基础包不再重复安装**：`@deepseek-ai/dsh-client-ui-primitives` 从 `dependencies` 移到仅 `peerDependencies`。客户端模块本来就由宿主按 `dsh.client.inject` 提供（`dsh-client-locale` 一直如此，从来不是硬依赖），把它写成硬依赖会在 profile 里多装一份——正是市场告警的「公共包重复」来源。

### 说明

- 无功能变更，运行时行为与 1.4.0 相同。
- 已安装用户重装即可让卡片读到新声明；不重装也不影响运行。

## 1.4.0 — 2026-11-12

### 新增

- **额度型供应商显示已用 / 总额度**：OpenRouter 这类只报 `total_credits` / `total_usage` 的供应商，余额卡现在补上「已用」「总额度」两行，不再是左边一个数字、右边一块空白。
- **账户登录模式在界面里真正可选**：1.3.0 加了账户余额，但客户端过滤只认 HTTP scheme，只用账户登录的用户看不到余额。现在 `scheme` 为 null 但 `mode=account` 也纳入可选，空态文案同时提示「或登录 DeepSeek 账户」。
- **用量响应走 ETag**：`/api/usage/usage` 带内容 ETag，客户端用 `If-None-Match`，未变化回 304 空响应——本地轮询不再重复传输与解析同一份数据。
- **供应商列表按需刷新**：打开详情面板会强制重新枚举供应商，登录账户或新加 API Key 后不必刷新页面就能看到余额。

### 修复

- **余额耗尽不再被说成「上游不可用」**：`isAvailable=false`（余额扣光 / 额度用尽）现在显示「余额不足」；悬浮卡的警示提示此前在这种情况会显示「正常」。
- **英文界面不再出现中文日期**：日明细与热力图月份改用 Intl，英文环境显示 `Oct 5` / `Oct`。
- **节假日覆盖范围可见**：法定节假日表只填到 2026 年；超出年份时 `costMeta.holidayCoverage` 标记为 `uncovered`，峰谷胶囊 tooltip 说明「假日会按高峰计价」，不再静默算高。
- **开发部署脚本漏发 `balance.js`**：deploy 的文件列表原为硬编码，改余额 scheme 时不会同步；现改为按 `lib/` 目录派生。

### 变更（对直接消费接口的脚本是破坏性的）

- 响应移除 `days[].models`、`days[].hours`、`updatedAt`（面板从不消费，约占 payload 30%）。
- `/api/usage/usage` 只回最近 63 天的逐日明细；`total` 仍是全量，面板底部累计不受影响。
- 直接 import `./usage` 的话：`renderUsage(byDay, now, options)`（原第二个参数 `byHour` 已删），`mergeHoursInto`、`zeroHours`、`hourOf`、`consumeEvents` 已移除。

### 内部

- 0.2 会话改为只读尾部增量折叠；每 20 次强制全量重折并比对 token 总量，不一致会告警。
- `usage-cache.json` 写盘改为 5 分钟节流（新增 / 删除会话立即落盘），超过 2 MB 告警一次。
- 死代码、死 CSS 类、死文案键、错位 JSDoc 清理；悬浮卡抬头改为真按钮，热力图补齐 ARIA row 结构，tooltip 监听收敛到组件根节点。

### 升级提示

服务端部分（响应窗口、ETag、增量折叠、缓存节流）需要重启 DSH 才生效；纯前端改动热重载即可。缓存版本仍为 v6，旧缓存可直接沿用——多出来的字段会被忽略，首次刷新时重写为瘦身后的形状。

> 资产下载后请重命名为 `dsh-usage-dock.tgz` 安装（本页已按该名上传）。

## 1.3.0 — 2026-11-11

### 新增

- **余额支持 DSH 账户登录**：DSH 里用 DeepSeek 账户登录（而不是填 API Key）时，余额改由 Host 的 `deepseekAccount` 服务读取 Platform 钱包，展示充值余额、赠送余额与合计。插件本身看不到授权 token，账户模式下也不会发起任何带密钥的请求。未登录时显示「未登录 DeepSeek 账户」并提示去设置里登录，而不是误报「未配置供应商」。

### 修复

- **峰谷计价认法定节假日**：填入 2026 年国务院公告（国办发明电〔2025〕7号）的 33 个放假日。此前工作日节假日会按峰时计价，累计花费偏高。调休补班的周末官方仍按谷时计费，保持不变。
- **官方价不再跨供应商**：人民币官方价只对 DeepSeek 自有路由生效。此前按裸 model 名匹配，`openrouter/deepseek-flash` 会被当成官方端点。
- **catalog 价不再套峰谷折扣**：非 DeepSeek 供应商的价目是平价，之前被乘了 0.5，金额系统性偏低。时段拆分仍然保留。
- **余额查询不再永久卡死**：上游响应中途断开或半截关闭时，`safeFetch` 之前永不 settle，该供应商的余额会卡到进程重启。现在补了 `aborted`/`error`/`close` 分支与独立硬超时。
- **热力图方向键**：网格是「7 个周几 × 8 周」，之前按每行 7 格算偏移，四个方向全部错位。现在 → 移动一周、↓ 移动一天。
- **React key 警告**：阵列 children 统一补索引 key，渲染时不再刷警告。

### 升级提示

服务端部分（余额、计价、断流加固）需要重启 DSH 才会生效；纯前端改动热重载即可。缓存版本升到 v6，首次启动会按新口径重算一遍。

安装：在 DSH 的 Market 里搜索 `dsh-usage-dock`，或下载下方 `dsh-usage-dock.tgz` 手动安装。
