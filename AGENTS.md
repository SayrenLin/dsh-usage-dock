# dsh-usage 项目规则

## 结构

| 文件 | 职责 |
| --- | --- |
| `lib/index.js` | 服务端 Cordis 插件：3 个回环 GET 端点、凭据 seam、5 分钟后台刷新 |
| `lib/usage.js` | token 折叠纯函数（按日/模型，同 turn/step 替换；retry-started 另算新尝试） |
| `lib/balance.js` | 余额 scheme 注册表（DeepSeek/OpenRouter/Moonshot/Z.ai） |
| `lib/safe-fetch.js` | 上游安全请求：HTTPS 强制、DNS 固定防 rebinding、1 MiB 上限 |
| `lib/client.js` | 客户端：无构建 `__ModuleLoader__` bundle（手写 jsx-runtime），悬浮卡 + 详情面板 |
| `scripts/test-*.mjs` | 离线测试（balance/usage/server/client/e2e/package/modern/compat） |
| `vendor/` | DSH 客户端加载器 fixture（MIT，供真实 loader 预演测试） |

## 红线

- 三个端点只接受回环 GET（peer socket 校验），绝不向公网/局域网开放。
- 凭据只经 Harness credentials seam 解析，永不进响应/缓存/日志。
- 客户端无构建步骤：禁止引入 JSX 构建器依赖；改 `lib/client.js` 手写 `react_jsx_runtime` 调用。
- `lib/client.js` 引用的非 DSH 基础前端包必须同时写入 `dependencies` 与 `dsh.client.inject`；发布前必须在无工作区 junction 的干净 hoisted profile 中安装最终包验证。
- 不要用 PowerShell 正则替换修改 `lib/` 源码（曾因此清空过文件）；一律用编辑工具逐段修改。
- 服务端改动必须重启 `dsh web` 才生效；纯客户端改动硬刷新即可。

## 常用命令

```bash
npm run check        # 全量语法检查
npm test             # 全部离线测试，全绿才可提交
npm run test:package # 发布依赖与 client inject 契约
npm run test:modern  # 26 项 0.2/0.4 契约回归；参数可指定安装目录和固定 SDK 的 node_modules
node deploy.mjs --check-only              # 安装副本是否落后于仓库（去掉参数才写盘）
npm run test:compat  # 5 项宿主兼容契约：events / snapshotEvents / ownEvents / 无 reader
node scripts/proxy-fetch.mjs <url>        # 沙箱内经 127.0.0.1:7890 代理拉取 https
node scripts/github-research.mjs          # GitHub 星数调研（走代理，带重试）
```

## 关键约定

- Desktop 宿主实测为 0.4.0-rc.2（0.2.1 线仍在支持范围内）；engines.dsh 与 DSH peers 的范围是 `>=0.2.1-rc.2 <0.5.0-0`（`-0` 用来在 includePrerelease 语义下也挡住 0.5 的预发布版）。开发候选保留 client.platform=web。桌面包管理只能用桌面自带 CLI 与 desktop profile。升级提示按 dsh-app: 区分环境，不把网页端的更新与重启指令给桌面用户；离线通过不等于真实桌面验收。
- 客户端设置持久化于 localStorage `dsh-usage:settings:v1`；`defaultSettings()` 即产品预设，改动需同步 e2e 断言。
- 服务端缓存版本变更必须同步升 `CACHE_VERSION`（usage-cache.json 当前 v6），旧缓存自动失效重算。
- 单条会话读取/关闭失败不得拖垮其他用量；失败记录清除旧折叠缓存且下次重试，API 必须返回 coverage（宿主列出的 totalSessions/countedSessions/skippedSessions，附 per-session reason）。partial 显示精确的可读小计 + 可展开告警，数值不加「≥」前缀；全部为 `unsupported-format`（旧格式遗留）时告警降级为静默样式，其他原因才显示警示点；unavailable 的 total=null、界面为「—」，不可当成零或宣称完整统计；会话列表整体失败仍为错误。只经官方 read handle，不降级解压/改写真实历史日志。
- 宿主兼容：实时会话按 events / snapshotEvents / ownEvents 顺序探测，认不出则该会话计入 skipped（reason unsupported-session-api），绝不让整条端点 500；持久化日志按 open(0.2) / readFrom(0.1.x) 探测，都没有时 skipped（reason unsupported-host）。新增宿主形状必须补 test-compat 用例。
- 0.2/0.4 会话经 persistence.list/open('read')/read(from)/finally close：同一进程内、日志只增长且 fork 继承前缀不变时只读增量并折叠到缓存。0.4 的 JSONL 快照不再带 eventCount（只有 revision/sizeBytes），此时以缓存里最后事件的 `tailHash` 为锚，从 `consumed - 1` 读起，校验该事件指纹一致且返回序列连续后才折叠尾部；探针为空或不匹配（重写/截断/冷启动、revision 未记录）一律全量重算。fork 继承前缀不重复计费，opaque revision 只留内存且按 service identity 隔离。旧 events/readFrom 分支保留，但候选包的整套旧宿主 GUI 尚未复验。
- 用量折叠对齐 0.4 token-meter：`assistant/attempt` 的 `data.stream` 含 `finish` chunk 时关闭 turn/step 替换槽，下一个同 (turn, step) 的 attempt 另加；`llm/retry-started` 仍然会关闭替换槽。`assistant/chunk` 在 0.4 已不再写入日志，只作为 0.2 旧日志的兼容分支保留；测试夹具应与真实 `@deepseek-ai/dsh-token-meter` 投影对比（`test-modern.mjs` 第 3 个参数）。
- 隔离验收必须设 config.balanceEnabled=false（禁止解析凭据与上游请求）；不能把离线桩测试写成真实账号验收。
- 测试字典从插件 `apply()` 捕获，禁止在测试里维护字典副本。
- 悬浮窗仅余额用主题色；其余信息用中性色阶。
- `/api/usage/usage` 带内容 ETag，客户端用 `If-None-Match`，未变化返回 304 空响应；payload 不含时间戳字段，否则 ETag 永远变。
- `usage-cache.json` 是会话日志的物化视图：内容变化受 `CACHE_WRITE_INTERVAL_MS`（5 分钟）写窗口节流，**新增/删除会话立即落盘**；丢缓存最多多一次全量重折。
- 尾部增量折叠每 `MODERN_EXTENSION_LIMIT`（20 次）强制全量重折一次并比较 token 总量，不一致会 `logger.warn`——这是「日志只增长」假设的安全网，不要关掉。
- `/api/usage/usage` 只回最近 `USAGE_WINDOW_DAYS`（63 天）的逐日明细，`total` 仍是全量；响应里不再有 `models` / `hours` 数组（面板不画模型/小时维度），加维度前先确认前端真的要用。
- 宿主侧依赖只写 `peerDependencies`（`@deepseek-ai/cordis` + 实际注入的 `@deepseek-ai/dsh-*`）；市场卡片的「符合宿主要求」只按这个声明展示，只写 `engines.dsh` 会显示「宿主依赖未知」。新增注入的服务要同步补 peer。
- 发版：`package.json` 版本与 git tag 必须一致（裸版本号 + annotated tag）；市场按 tag 读取仓库里的 `package.json` 校验版本，`npm pack` 产物需重命名为 `dsh-usage-dock.tgz` 再挂到该 tag 的 release，与 catalog 的 floating asset 名保持一致。
- 峰谷计价口径集中在 `lib/usage.js`：`PEAK_HOLIDAYS` 是唯一节假日表，`holidayCoverageAt` 负责报告表覆盖不到的年份，跨年补表时同步更新它。当前表覆盖 2026（国办发明电〔2025〕7号）与 2027（国办发明电〔2026〕10号，2026-11-05 发布）；调休补班周末不必列入（周末分支本就空闲）。
- 浮层（花费卡 / 热力格 / 会话行 / `title` 接管卡 + 详情面板）必须经 `portal()` 挂到 `document.body` 的 `data-dsh-usage-overlay` 层，坐标一律视口坐标并夹进视口。禁止把 `position: fixed` 浮层留在侧栏子树里：宿主或壁纸/视差插件只要在祖先上引入包含块（`contain` / `container-type` / `transform` / `backdrop-filter`），浮层就改锚到该祖先，撑出可滚动溢出 → 整页位移 → 指针离开触发点 → 收起回弹 → 再触发，形成抖动环。面板位置由 dock 的 `getBoundingClientRect()` 计算：右侧优先，放不下翻左侧；浮层宿主 `pointer-events: none`，只有面板恢复 `auto`。
- 层叠口径（宿主实测）：侧栏账户菜单的官方通知卡 `.notifications` 是 `z-index: 1`，所以持久 dock / rail 按钮 / rail 遮罩固定用 `z-index: 0`；body 浮层宿主用 `z-index: 90`，低于 DSH 自带 tooltip / menu / hovercard（100）、modal（1000）、toast（1100），仍高于侧栏抽屉（71）。禁止再把宿主调回 900、dock 调回 30，否则官方 1214 模型更新公告会被 dock 盖住。
- 浮层底色禁止用 `--dsw-alias-bg-base`：wallpaper engine 在 `body[data-we-wallpaper]` 上把它设为 `transparent !important`，插件面板会透出壁纸、灰雾、文字对比度下降（暗色/玻璃下尤其明显）。面板、dock、rail 按钮、hover tip 用 `var(--dsw-alias-bg-layer-1, var(--dsw-alias-bg-base))`，内嵌控件/错误原文用 `layer-2` 兜底；玻璃插件的可读性下限正是接管 layer 令牌。
- 峰谷带：`payload.peakDay` 是「今天是否适用工作日峰谷窗口」的唯一口径（服务端用同一张 `PEAK_HOLIDAYS` 计算）；客户端 `weekday` 只在首帧/旧服务端兜底。跨午夜时今天的 key 必须进 `stats` / `heatData` 的依赖，不能只依赖 `usage` 引用（304 时引用不变）。
- `title` 接管监听必须同时绑在 `uiRootRef` 和 body 浮层宿主上：详情面板/悬浮卡在 portal 里，事件不会冒泡回侧栏子树。
- 供应商 id 口径：DeepSeek 官方路由在 0.2.2 起是 `deepseek-account`（账户登录，`mode: "account"`、`account.scheme` 为 null），0.2.1 及更早是 `deepseek-official`。两者都必须在 `balanceSchemeOf` 里映射到 `deepseek`，否则 `pricingFor` 的「只给官方路由套人民币价目表」守卫会跳过它（`costMeta.unpriced` 出现该 model key，整天花费一律 `null`），账户余额也会被客户端当成「无公开余额接口」。宿主新增或改名路由时，同步改映射 + 补 test-balance 与 test-e2e 断言。

## 深入文档

- 安装与外部使用：`README.md`
- 设计迭代与回退点：`git log`（关键检查点均带描述性 commit message）
