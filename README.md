# 大模型 Token 羊毛福利站（全球大模型免费额度地图）

## 1. 项目简介

- **线上地址**：<https://qiqi.loc.cc>
- **GitHub 仓库**：`Qiqi-Cici/qiqi-token-site`
- **定位**：一个面向中文开发者、独立开发者、AI 爱好者与学生的免费大模型 API Token 额度导航与核验清单。逐家标注**永久免费层 / 一次性赠金 / 限时试用**以及**旗舰模型限特定人群路线**，写清核实状态（已核实可领 / 手动领 / 待核实）、最后核实日期、到期规则、领取门槛与避坑提示，不夸大、敢写风险。
- **技术形态**：**纯静态、零构建、零外部依赖**。没有 `package.json`、没有打包工具、不请求任何外部 CDN 脚本 / 样式 / 字体；所有 CSS、业务 JS 和列表数据（`DATA` 44 条主榜 + `FLAGSHIP` 12 条旗舰路线）均内嵌在单个 `index.html` 中，连微信二维码也是内嵌 base64 图片，直接双击离线打开即可使用。

## 2. 功能特性

- **品牌视觉与双主题**：回归仓库原生品牌「暖纸底 `#f7f7f2` + 深林绿 `#0e4d33` + 暖麦金 `#f5c542` + 墨色正文 `#15221b`」；通过 CSS 自定义属性设计令牌与 `@media (prefers-color-scheme: dark)` 完整支持**深林墨绿暗色主题**，`<meta name="color-scheme" content="light dark">` 与 `theme-color` 同步声明；`404.html` 与首页共用同一套视觉语言。徽章与 `mark` 高亮在浅色/深色下均满足 WCAG AA 文字对比度，状态色辅以圆点/空心圆/方块图形区分，不仅靠颜色。
- **关键词搜索与别名匹配**：
  - 支持空格分隔多关键词 **AND** 匹配、`ALIAS` 别名映射（如 `ds` ↔ `deepseek`、`智谱` ↔ `glm`、`免绑卡` ↔ `免卡` 等）、Unicode `NFKC` 归一化与去符号紧凑匹配（`_hay` / `_hayC`）。
  - 输入 **150ms 防抖**实时检索；命中词在标题与额度中以 `<mark>` 高亮。
  - 快捷键：`/` 或 `Ctrl/⌘+K` 聚焦搜索框并全选（输入框聚焦时不劫持 `/`）；`Enter` 立即检索并 `pushState` 写入历史；`Esc` 清空关键词、更新结果并失焦；搜索框右侧 `×` 按钮一键清空。
  - 有搜索词时，候选池自动扩展到 `DATA + FLAGSHIP` 全集（`ALL`），旗舰路线同样能被搜到。
- **多维筛选与动态计数**：
  - 下拉筛选：难度（`diffSel`：易·免绑卡 / 中·需实名绑卡）、免费类型（`typeSel`：永久免费层 / 一次性赠金 / 限时试用 / 旗舰特定人群）、核实状态（`statusSel`：已核实可领 / 手动领 / 待核实）。各选项计数按当前其它筛选条件动态计算，0 结果的非当前选中项自动 `disabled`。
  - 等级 chips：全部等级 / S 级 / A 级 / B 级（`data-tier`），以及互斥于等级 chips 的「旗舰路线」（`flagBtn`）与可叠加的「只看国内直连」（`chinaBtn`）；支持 `aria-pressed` 状态播报。0 结果的 chip（`.chip.dim`）用虚线边框表示而非压低透明度，仍可点击看空状态说明。
  - 一键重置（`resetBtn`）与空状态双按钮（`clearQBtn` 只清除关键词、`clearBtn` 清除全部筛选）。
- **多维排序**：`sortSel` 支持推荐顺序（原始数据序）、最近核实优先（`verified`）、难度易到难（`easy`）、按等级 S→B（`tier`）、到期临近优先（`expiry`）。
- **已选标签与 URL 分享 / 历史恢复**：
  - 已选条件以可移除标签（`activeTags`）展示，可单个 `×` 移除（含排序条件）。
  - 通过 `history.pushState` / `replaceState` 同步 URL 查询参数：`q`、`diff`、`type`、`st`（状态）、`sort`、`tier`、`cn=1`（国内直连）、`flag=1`（旗舰路线）；支持带参数链接分享、浏览器前进/后退（`popstate`）恢复筛选状态；在 `file://` 或沙箱限制下自动 `try/catch` 降级不影响页面内筛选。
- **核实与临期信息透明化**：
  - 筛选计数与摘要分离：`updateCounts()`（在 `render()` 内调用）按当前筛选上下文动态计算各等级 chip、「旗舰路线」「只看国内直连」chip 及难度/类型/状态下拉框计数；`paintStats()` 只负责 `flagSummary` 特定人群免费渠道条数、`snapshotLabel` 核查快照日期（`核查快照 YYYY-MM-DD`）、临期 `expiryAlert` 与 `[data-expires]` 文案。首屏已移除右侧统计卡片区，Hero 为单栏紧凑布局。
  - 卡片徽章顺序清晰：首位人群徽章（`badge-audience` 或反代标识，详见下条）→ 临期天数徽章（剩余 ≤120 天提示、≤30 天提醒、≤7 天「临期」警示）→ 非重复 `tag`（`badge-c`）→ 超 30 天未复核角标（`isStale`）→ 核实状态（`statusClass`）→ 等级（`tierClass`，旗舰不加「级」）。下方另有最后核实日期（`YYYY-MM` 自动标注「（具体日期未公布）」）与到期规则。
  - **特定人群高亮徽章与去重**：当 `it.audience` 非空且不为 `'通用'`、`'反代路线'` 时，在 `.badges` 第一位渲染实心麦金胶囊 `.badge-audience`（背景 `var(--accent)` `#f5c542`、深墨字 `#1d1700`、`font-weight:800`，亮/暗主题均高对比），文案为 `特定人群 · X`（具体人群直接取 `audience`；`audience==='限特定人群'` 时按 `tag`/`name` 含「组织」→ `合资格组织`、含「新号」→ `云新号`、兜底 `限资格` 映射）。当 `it.audience === '反代路线'` 时首位显示砖红 `badge-c` 的 `反代路线` 徽章（不加人群金标）。同时删除旧的灰色 `旗舰路线 · xx` 徽章，并过滤与人群徽章纯重复的 `tag`（`tag === '限'+audience` 或 `'限符合资格的组织'`），保留带额外地域/限制信息的 `tag`（如 `限学生 · 仅美国`、`订阅附赠 · 官方`、`新号一次性 · 有坑`）。
  - 初始化时自动按 `it.expires` 过滤已到期条目（`new Date(it.expires) <= Date.now()` 下架）；若未来配置 `EXPIRY_EVENTS`（当前为 `[]`），7 天内到期事件会触发顶部 `expiryAlert` 提醒。
- **API Base URL 一键复制与 Toast 反馈**：带 `baseUrl` 的卡片显示代码框与「复制基址」按钮。优先使用 `navigator.clipboard.writeText`，失败或不可用时回退 `document.execCommand('copy')` 并**严格检查返回值为 `true`**；成功与失败（需手动复制）使用不同样式的 Toast 提示，按钮文字与 `.copied` 状态同步恢复，连续点击会清理上一次恢复定时器。Toast 带弹性推入过渡（`cubic-bezier(.22,1.25,.36,1)`）与底部自动消失进度线（`.toast-bar`，与当前成功 2.4s / 警示 3.6s 计时同步，`prefers-reduced-motion` 下静止显示），在弹窗内触发时自动将 `#toast` 挂入 `<dialog>` 顶层渲染层确保不被遮罩挡住。
- **描述展开/收起与状态保持**：纯文本超过 170 字的描述默认 4 行折叠，点击展开后状态按条目名称（`it.name`）记忆，切换搜索 / 排序 / 筛选重渲染后**展开状态不丢失**，`aria-expanded` 与按钮文案同步。
- **旗舰路线与反代折叠区**：原生 `<details>` 折叠展示（`flagFold` 摘要为「特定人群免费渠道（N 条）」、`proxyFold` 摘要为「反代路线 · 有封号风险」并附精简风险提示免责声明）。反代路线常驻于下方 `proxyFold` 折叠区（`#proxyGrid` 初始即渲染，页面加载后即可手动展开查看并附风险提示）；在上方开启「旗舰路线」chip（`flagBtn`，`state.flag=true`）、类型选「旗舰 / 特定人群」（`typeSel` 选 `flagship`，`type=flagship`），或有搜索关键词（`q` 非空且未被非空 `tier` 或 `china=true` 限定到主榜 `DATA` 池）命中时，也会进入主列表结果并带明确徽章与风险提示。
- **指南性内容区块与说明折叠**：Google Gemini 重点拆解（`#big3`）、三种免费模式对比表（`#compare`，移动端转为带 `data-label` 标签的纵向条目卡片，不横向溢出）、推荐薅法路线 4 步（`#route`）、以及页面底部单个默认收起的原生折叠块「等级与标签说明」（`<details class="fold" id="legendFold">`，内部为 5 条 `.legend-list` 精简说明，涵盖 S/A/B 等级、核实状态、特定人群徽章、收录门槛与邀请链接披露）。全页静态文案已做去废话精简（删除各 section 冗余副标题与旁白句）。
- **全量列表与精简卡片信息**：卡片全量展示、**不分页**（以搜索 + 多维筛选直接定位，避免翻页把命中项藏起来）；卡片聚焦额度、门槛、到期与核实信息，**不展示来源脚注**（`src` 仅保留在数据与搜索索引中；`extraLinks` 参考链接仍显示在卡片底部 `.extra-links`）。
- **「一起交流」模态弹窗（原底部微信大区块已改为弹窗）**：使用原生 `<dialog>`，桌面端居中弹性浮入 + 背景压暗与毛玻璃模糊遮罩，移动端（≤640px）变为底部上滑抽屉样式（顶部圆角、把手横条、内部限高滚动）。打开入口为**顶部公告条右侧金色按钮 `.announce-cta`** 与**页脚极简链接区的「一起交流」文字链接**（均带 `data-open-wechat` 与 `href="#wechat"`，顶栏仅保留 4 个目录项、不含弹窗链接）。弹窗文案精简为：标题「一起交流，互相学习」、一句副标题「互通新福利与避坑经验，交流 API 接入心得。」、3 条无副描述的短要点（`.wechat-benefits li`）、备注「「羊毛站」」行（含「复制备注」一键复制按钮）与单行图注「手机端长按识别 · 电脑端微信扫码」。支持 `Esc`、点击遮罩、右上角 × 关闭，Tab 焦点在弹窗内严格循环，关闭后焦点归还触发按钮，打开期间锁定背景滚动且不改写 URL hash；直接访问带 `#wechat` 的旧链接会自动弹出并清理地址栏 hash，无 JS 时通过 `:target` 纯 CSS 降级实现弹出与关闭。
- **响应式与移动端体验**：
  - 桌面端单栏紧凑首屏（`.hero` 仅含 eyebrow 核查快照标签 + `h1` + 一句话 `.lead`，无右侧统计区）+ 紧凑吸顶工具条（1024–1440px 下顶栏 + 筛选栏吸顶总高实测约 146px；`.chips-row` 在吸顶分支 `flex-wrap:nowrap`，空间不足时 `.chips-scroll` 容器内横向滚动（仅溢出时加 `.is-overflow` 右侧柔和渐隐 mask 提示，支持鼠标悬停滚轮横滑、滚到尽头交还页面纵向滚动），`#resetBtn` 与 `#count` 固定同行可见不折行；已选条件标签条 `#activeTags` 在桌面（>900px）且筛选栏贴住顶栏吸顶时（`.controls.is-docked`）以浮层卡片展示避免撑高吸顶高度（锚点落点通过 `setScrollPad()` 自动补偿浮层高度）；未吸顶的自然流状态下 `.controls` 无 `is-docked` 类，标签条正常 `position:static` 在文档流内占位、把卡片往下推而不遮挡首行卡片（切换只改底部标签条定位、不改变筛选栏自身顶边位置，因此不会引发滚动状态振荡）；≤900px `.controls` 为非吸顶静态布局，chips 与已选标签均自然换行），首屏更早露出更多首批卡片。
  - 平板与手机端（≤900px）筛选面板改为静态文档流，吸顶仅保留顶部导航（4 个目录项在 390px 宽度下自然横排完整展示；`.top-links` 保留 `overflow-x:auto` 横向滚动容器规则以防 320px 等超窄屏溢出、触控高度 ≥44px）；滑过筛选区后左下角浮出轻量「筛选 · N 条」返回按钮，一键平滑回到筛选面板。
- **滚动与无障碍细节**：顶部目录 scrollspy 高亮（顶栏共 4 项 `order=['all','big3','flagship','route']`，基于当前滚动位置的单一计算源同步 `.active` 与 `aria-current="location"`，程序平滑滚动期间锁定高亮不漂移、结束或手动接管后按真实位置重算；Hero 与主列表区间高亮「搜索福利」，进入 `big3`/`flagship`/`route` 区间时高亮对应项，到达页面底部（距底 ≤48px）时高亮「薅法路线」`#route`，`#compare` 等非目录区块按最近经过的目录锚点判定）、顶部阅读进度条（`transform: scaleX` 驱动）、回到顶部按钮（`opacity`/`transform`/`visibility` 过渡，隐藏时 `tabindex="-1"` 不可聚焦）、自定义页内平滑滚动（准确扣除吸顶高度，连续点击自动取消前次动画，滚轮/触摸/滚动键手动操作、浏览器前进后退（`popstate`）及外部脚本 `scrollTo` 位置跳变也会立即终止进行中的动画；纯筛选参数变化的历史前进后退保持当前滚动位置不动，`prefers-reduced-motion: reduce` 下全部即时跳转）。
- **SEO 与无 JS 降级**：完整 `<title>`、`description`、`canonical`、Open Graph、Twitter Card、`application/ld+json`（ItemList）、`sitemap.xml`、`robots.txt`、`<link rel="icon" href="favicon.svg">`，以及 `<noscript>` 无脚本静态条目清单。禁用 JavaScript 时，`<head>` 内的 `<noscript><style>` 会自动隐藏交互搜索筛选面板、空卡片占位、浮动按钮与弹窗内的 JS 关闭按钮（改显 `.dlg-close-noscript` 链接），直接清爽呈现 56 条静态清单；无 JS 下点击公告条金按钮或页脚「一起交流」链接可通过 `:target` 打开弹窗。邀请链接披露收在「等级与标签说明」折叠块内，反代风险说明在 `proxyFold` 折叠块与相关卡片 `warn` 中。
- **顶部滚动公告条**：页面最上方有一条非吸顶的品牌绿公告条（文案：「本站定期核查更新 · 到期活动自动下架清理 · 免费政策与额度以各平台官方实时页面为准 · 欢迎一起交流最新福利与避坑经验」），采用纯 CSS `transform` 匀速无缝滚动、不占常驻吸顶高度；鼠标悬停或聚焦时暂停滚动方便阅读，右侧配有固定的「一起交流 →」按钮（`data-open-wechat`）用于打开交流弹窗（无 JS 时通过 `href="#wechat"` 触发纯 CSS `:target` 弹窗）；屏幕阅读器仅播报一次 `.sr-only` 静态文本，开启 `prefers-reduced-motion: reduce` 时自动退化为以 `·` 分隔的静止换行全文展示。
- **自定义 404 页**：`404.html` 与首页同一品牌视觉（支持深浅色、焦点环、降低动效），提供「回到福利站首页」（`/`）主按钮与「直达搜索榜单」（`/?#all`）次链接。

## 3. 运行与使用方式

### 3.1 本地预览

本项目无需安装任何依赖或执行构建命令。

1. **直接双击打开**：在文件管理器中双击 `index.html`（通过 `file://` 协议即可完整浏览、搜索与筛选；剪贴板 `navigator.clipboard` API 在非安全上下文受限时会自动走 `execCommand` 回退）。
2. **本地 HTTP 服务预览（推荐，行为最接近线上且可使用剪贴板 API）**：在仓库目录 `qiqi-token-site/` 下执行任一命令：
   - Python（系统已安装 Python 3 时）：
     ```bash
     python -m http.server 8080
     ```
     然后浏览器访问 <http://localhost:8080>。
   - Node / npx（本机装有 Node.js 时）：
     ```bash
     npx --yes serve .
     ```

### 3.2 用户使用说明

- **搜索**：在顶部搜索框输入厂商、模型或场景关键词（占位提示为「搜厂商 / 模型 / 关键词（如 AWS、ds、免绑卡）」，桌面端完整显示不截断）。支持空格分隔多词（需同时满足），支持别名：例如 `ds` 命中 DeepSeek 相关条目、`智谱` 命中 GLM 与智谱条目、`免绑卡` / `免卡` 互通、`千问` 命中通义/百炼/Qwen。
  - 快捷键：`/`（未聚焦输入框时）或 `Ctrl+K` / `⌘+K` 快速定位并全选搜索词；`Enter` 提交并记入浏览器历史；`Esc` 清空并退出焦点。
- **筛选**：用「难度 / 类型 / 状态」下拉框组合筛选；点击 `全部等级 / S / A / B` 切换等级；点击「旗舰路线」只看特定人群计划（与 S/A/B 等级互斥）；点击「只看国内直连」筛出无需海外网络环境的平台。当前条件会显示在下方「已选条件」标签中，可单独移除或点「重置筛选」清空。
- **排序**：右侧排序下拉可选「最近核实优先」「难度易到难」「按等级 S→B」「到期临近优先」。
- **查看详情与复制**：榜单为无分页全量列表；卡片带有金色「特定人群 · X」徽章即表示该福利仅限对应身份人群领取（具体条件看卡片「门槛」行）。描述较长的卡片点击「展开详情 ▾」查看完整说明；带有 API Base URL 代码框的卡片点击「复制基址」即可粘贴到客户端 / Magpie 等工具中使用；点击绿色「去领取 / 去申请」按钮在新窗口打开对应官网或活动页。页面底部的「等级与标签说明」默认收起，需要了解等级口径时可手动展开。
- **分享筛选结果**：筛选后地址栏 URL 会带有 `?q=...&tier=...` 等参数，直接复制链接发给朋友即可还原同一组筛选条件；浏览器的后退/前进也能在筛选历史间切换。
- **目录跳转与打开交流弹窗**：顶部吸顶目录栏只有 4 个入口（搜索福利、重点拆解、旗舰路线、薅法路线），超窄屏可左右横向滑动；打开交流弹窗请点击**顶部公告条右侧金色「一起交流 →」按钮**或滚动到页脚点击**「一起交流」链接**（手机端弹窗为底部抽屉样式，可长按二维码识别或点「复制备注」一键复制「羊毛站」备注）。在页面深处点击左下角「筛选 · N 条」胶囊可快速回到筛选面板；右下角圆形按钮随时回到页面顶部。

### 3.3 部署方式（GitHub Pages）

1. 将仓库推送到 GitHub（默认分支 `main`）。
2. 在仓库页面打开 **Settings → Pages → Build and deployment**：
   - **Source** 选择 `Deploy from a branch`；
   - **Branch** 选择 `main`、目录选择 `/ (root)`，保存。
3. 仓库根目录已包含 `CNAME`（内容为 `qiqi.loc.cc`），GitHub Pages 会自动绑定自定义域名 `qiqi.loc.cc`。同时需在域名 DNS 服务商处为 `qiqi.loc.cc` 配置解析（如 CNAME 指向 `<用户名>.github.io` 或 A 记录指向 GitHub Pages 官方 IP），并在 Pages 设置中启用 `Enforce HTTPS`。
4. 自定义域名根目录部署下，`404.html` 中的根路径链接 `/`、`/favicon.svg` 与跳转链接 `/?#all` 均可正常生效（详见注意事项第 5 点）。

## 4. 目录结构

### 4.1 仓库文件清单

仓库刻意保持精简，仅包含以下 8 个文件：

```text
qiqi-token-site/
├── index.html      # 站点主页面（唯一核心文件：SEO head、内嵌 CSS、静态 HTML 区块、DATA/FLAGSHIP 数据、交互 JS、base64 微信二维码）
├── 404.html        # GitHub Pages 自定义 404 页面（同品牌浅/深色视觉，提供回首页与直达搜索榜单入口）
├── favicon.svg     # 品牌图标（深林绿圆角方块 #0e4d33 + 暖黄圆 #f5c542 + 字母 T），被 index.html 与 404.html 引用
├── og.png          # 社交分享预览图（1200×630，Open Graph / Twitter Card 引用）
├── CNAME           # GitHub Pages 自定义域名绑定文件（内容：qiqi.loc.cc）
├── robots.txt      # 爬虫协议（允许全部抓取并指向线上 sitemap.xml）
├── sitemap.xml     # 站点地图（列出首页 URL、lastmod、changefreq 与 priority）
└── README.md       # 本说明文档
```

### 4.2 `index.html` 内部结构分区

`index.html` 单文件自上而下分为 5 个区域（行数随维护变化，按标记定位）：

1. **`<head>` SEO 与元信息**：`charset` / `viewport` / `color-scheme` / `theme-color`、`<title>`、`description`、`canonical`、Open Graph / Twitter Card、`favicon.svg` 图标、`application/ld+json`（ItemList 结构化数据）。
2. **内嵌 `<style>` 与 `<noscript><style>`**：`:root` 浅色暖纸令牌 + `@media (prefers-color-scheme: dark)` 深林墨绿暗色令牌（覆盖背景、表面、文字、边框、品牌色、徽章、状态色、`mark`、提示框、阴影与焦点环）→ 基础排版与无障碍焦点样式 → 顶部公告条 `.announce`（含无缝滚动与 reduce 降级规则） / 吸顶顶栏 / 单栏紧凑首屏 `.hero`（无 `.stats` 统计卡样式） / 搜索筛选栏 / 卡片与徽章（含实心麦金人群徽章 `.badge-audience`） / 代码复制框 / 折叠区（含 `.legend-list` 说明列表） / 表格 / 路线步骤 / 交流弹窗 `dialog.wechat-dialog`（含 `:target` 无 JS 降级与移动端底部抽屉规则） / 带消失进度条的 Toast / 极简页脚 `.foot-nav` / 回到顶部 / 移动端筛选浮钮 → `prefers-reduced-motion` 与 1100px、900px、640px 三档响应式断点；紧随 `</style>` 后的 `<head><noscript><style>` 仅在无 JS 时生效，隐藏 `.controls`、`#grid` 空占位、浮动按钮与弹窗内的 JS 关闭按钮（改显无 JS 链接关闭项）并调整 `scroll-padding-top`。
3. **静态页面区块（`<body>` 内、主 `<script>` 之前）**：阅读进度条、非吸顶滚动公告条 `.announce`（位于 `.topbar` 外部上方，正常文档流，不改变吸顶偏移计算；右侧含 `data-open-wechat` 的 `.announce-cta`）、吸顶 `.topbar`（含内联 SVG T 标志与 4 个普通文字目录链接：搜索福利 `#all`、重点拆解 `#big3`、旗舰路线 `#flagship`、薅法路线 `#route`）、单栏首屏 `.hero`（`.eyebrow` 内 `#snapshotLabel` + `h1#page-title` + 精简 `.lead`）、`#expiryAlert`、吸顶筛选区 `<section class="controls" id="all">`（所有筛选控件 ID 均固定在此）、榜单容器 `#grid` 与 `#empty` 空状态、`<noscript>` 无脚本静态列表、Google `$300` 避坑提示 `.alert`、`#big3`（`section-head` 仅标题）、`#flagship`（`flagFold` / `proxyFold`）、`#compare` 对比表、`#route` 4 步路线、单个默认收起的 `<details class="fold" id="legendFold">`（`<summary>等级与标签说明</summary>` + 5 条 `.legend-list`）、极简 `<footer>`（`.foot-nav` 内仅「回到顶部」`href="#top"` 与「一起交流」`href="#wechat" data-open-wechat` 两个链接）、`</main>` 之后独立的 `<dialog id="wechat">` 交流弹窗（含内嵌 base64 二维码 `<span class="qr-box">`，不在主文档流占高度）、回到顶部按钮 `#backTop`、移动端筛选浮钮 `#filterJump` 与 `role="status" aria-live="polite"` 的 `#toast`（含 `#toastMsg` 与进度条 `.toast-bar`）。
4. **内嵌数据**：主 `<script>` 开头的 `var DATA=[...]`（44 条主榜）与 `var FLAGSHIP=[...]`（12 条旗舰路线），紧随其后的 `DATA.filter` / `FLAGSHIP.filter` 按 `expires` 自动下架过期条目，合并为 `ALL`。
5. **交互逻辑（同一 `<script>` 下半部）**：常量（`EXPIRY_EVENTS`、`SNAPSHOT_DATE`、`expandedNames`）→ 工具函数与 `ALIAS` 搜索别名表 → `audienceBadgeText()` 与 `cardHTML()` 卡片模板（生成首位人群/反代徽章并做 `tag` 去重） → `paintStats()`（只更新 `flagSummary`、`snapshotLabel`、`expiryAlert` 与 `[data-expires]`）与 `paintFlagship()`（填充 `#flagGrid` / `#proxyGrid`）→ `state` / `haystack` / `matches` / `poolFor` / `baseTotal` / `updateCounts`（动态计算 chip 与下拉计数）/ `render` / `syncURL` / `readURL` 搜索筛选状态机 → 各控件事件监听与展开状态同步 → `setScrollPad` / `ResizeObserver` / `computeAnchorY` / 自定义 `animateScrollTo` 与基于 `computeSpyTargetId`（`order=['all','big3','flagship','route']`）/ `markNavActive` 的 scrollspy → 弹窗控制 `openWechatModal` / `closeWechatModal` / `cleanupWechatModal`（焦点循环、遮罩与 `cancel` 拦截、关闭后焦点归还与 `#toast` 层级挂接） → 进度条与回到顶部、移动端 `#filterJump` → 剪贴板复制与 Toast → 末尾初始化调用 `paintStats(); paintFlagship(); readURL(); render(); updateScrollUI(); updateSpyFromPosition();`（`render()` 内部会调用 `updateCounts()` 完成初始 chip 计数）及初始 `#wechat` hash 自动弹窗兼容处理。

## 5. 注意事项

### 5.1 数据时效与口径

- 免费政策变动频繁且常不预告，页面上的「待核实」条目表示**未做真实注册 / 到账实测**（仅为社区线索或页面价格核查），务必以各厂商**官方控制台与实际到账**为准。
- 「还剩约 X 天」临期徽章、「超30天未复核」角标与 `expires` 自动下架均基于**访问者本机时钟**（`Date.now()`）计算；若用户系统时间不准确，剩余天数与下架判断会有偏差。首屏角标 `#snapshotLabel` 的「核查快照」日期与卡片上的「最后核实」日期反映人工核查时间。

### 5.2 邀请链接披露与合规边界

- 部分领取链接为**站长本人的邀请链接**（保留原有 `aff` / `ref` 等参数，通过它注册双方可能获得奖励）；第三方 / 社区线索链接已去除 `invite` / `ref` / `aff` / `referral_code` / `icode` 等邀请参数。页面目前把邀请披露浓缩为「等级与标签说明」折叠块（`#legendFold`，默认收起）中的一条「邀请说明」向用户明示，维护时请勿混淆两类链接的标注。
- **页脚披露已移除提醒**：页脚长段免责声明、邀请/合规说明与核查日期已按站长要求彻底移除（`<footer>` 仅保留「回到顶部」「一起交流」两个链接），页面上也不再直接展示「不提供绕过地区限制 / 账号交易 / 代充」字样（仅保留在本 README 中作维护约定）。对外分享或调整合规文案时，请维护者自行确认是否需要补充披露；页面反代风险说明保留在 `#proxyFold` 免责声明与相关卡片 `warn` 中。
- 本站**不提供**绕过地区限制的方法，不提供账号交易、代充或共享账号服务（维护运营约定，见上条说明）。
- 「反代路线」不走官方 API 免费档，借其它产品免费额度接入模型，相关工具明确提示**可能违反服务条款、账号可能被限流或封禁**，务必保留 `#proxyFold` 与相关卡片 `warn` / `alert` 字段中的风险提示。

### 5.3 数据与文案维护同步点（重要）

修改 `DATA` / `FLAGSHIP` 后，**卡片列表（含人群徽章与 `tag` 去重）、各筛选 chip 与下拉框计数（`updateCounts()`）、`flagSummary` 特定人群渠道条数（`paintStats()`）、已选标签计数会自动更新**，但以下内容写在静态 HTML 中，**不会随 JS 数据自动变化，必须人工同步检查**：

| 位置 | 说明 |
| --- | --- |
| `<script type="application/ld+json">` | `ItemList.itemListElement` 中的条目名称、位置序号（`position`）、简介与 URL 是静态写死的（建议与主榜前若干条保持对应） |
| `<noscript>` 内的 `<ul class="noscript-list">` | 无脚本版静态清单（当前共 56 个 `<li>`，涵盖主榜与旗舰路线条目，格式为 `<strong>名称</strong> — 额度`），增删条目后需同步增删 `<li>` |
| `<meta name="description">` 与 `og:description` | 当前未写死具体数量，但修改了免费模式口径或核实规则时，需同步更新描述文案 |
| 快照核查日期常量 `SNAPSHOT_DATE` | 位于主 `<script>` 顶部（当前 `var SNAPSHOT_DATE='2026-12-27';`）。修改它后，`paintStats()` 会自动同步首屏角标 `#snapshotLabel`（显示格式为 `核查快照 YYYY-MM-DD`）。HTML 中 `#snapshotLabel` 的初始静态文本（`核查快照 2026-12-27`）供无 JS 读取与首屏防闪烁，改常量时建议顺手把 HTML 初始值也改掉保持一致（页脚不再展示核查日期，无需同步） |
| `#big3` 区块静态日期 | 如「最后核实 `2026-12-22`」及正文中模型发布日期等写死文本 |
| 静态避坑与路线段落中的日期与口径 | 如避坑提示中的 `2026-11-16`、`#route` 中的「年底到期优先」与 `DATA` 文案中的腾讯 TokenHub `2026年12月31日`、阶跃试用天数等（若改写日期格式如「12月31日」也请一并核对） |
| `sitemap.xml` 的 `<lastmod>` | 当前为 `2026-12-16`，内容有较大更新时按需改为本次修改日期 |

另外，`paintStats()` 现在只依赖 `flagSummary`、`snapshotLabel`、`expiryAlert` 这几个元素 ID（chip 与下拉计数由 `updateCounts()` 负责，另依赖 `chinaBtn`、`flagBtn` 与 `[data-tier]`），修改 HTML 结构时**不要改动这些 ID**，也不要改动筛选控件的 ID（`q`、`qClear`、`diffSel`、`typeSel`、`statusSel`、`sortSel`、`resetBtn`、`activeTags`、`count`、`empty`、`emptyText`、`clearQBtn`、`clearBtn`、`grid`）。人群徽章文案由 `cardHTML()` 根据 `audience` / `tag` / `name` 自动生成，无需手工维护卡片 HTML。部分条目若配置了 `expires`（当前初始数据未设置，但代码支持），浏览器打开页面时会自动下架已过期条目。

### 5.4 `DATA` 常用字段说明

字段取值与页面渲染逻辑对照（`cardHTML()` / `matches()` / `paintStats()`）：

| 字段 | 类型 / 取值约定 | 含义与渲染规则 |
| --- | --- | --- |
| `name` | 字符串 | 厂商 / 产品名（卡片主标题，参与搜索高亮；同时作为描述展开状态的稳定记忆键 `expandedNames[it.name]`，同一名称建议唯一） |
| `sub` | 字符串 | 副标题（标题下方小字；当 `china:true` 时自动追加 ` · 国内直连`） |
| `tier` | `'S'` / `'A'` / `'B'`（`FLAGSHIP` 用 `'旗舰'`） | 等级标记：S = 永久免费层、A = 大额一次性赠金、B = 小额赠金或限时试用。主榜徽章显示「X 级」，`scope==='flagship'` 时显示「旗舰」不加「级」；S/A 卡片顶部边框色带分别用品牌绿/麦金区分 |
| `diff` | `'easy'` / `'medium'` | 领取难度：3 格圆角短条（每格 16×7px，`.diff i`）按难度点亮前两格或 1 格——`'easy'` 显示「易」并点亮第 1 格（`on-e`，品牌绿），`'medium'` 显示「中」并点亮前 2 格（第 2 格 `on-m`，浅色主题为深金棕 `--accent-ink` `#6b4e00`，暗色主题为亮麦金 `#f5c542`）；对应筛选标签分别为「易 · 免绑卡」与「中 · 需实名/绑卡」 |
| `type` | `'free'` / `'once'` / `'trial'`（旗舰为 `'flagship'`） | 免费类型：永久免费层 / 一次性赠金 / 限时试用 / 旗舰特定人群，对应 `#typeSel` 筛选（选 `'flagship'` 时还会清空等级与 `flag` 并从 `FLAGSHIP` 池筛选） |
| `status` | `'已核实可领'` / `'手动领'` / `'待核实'` | 核实状态徽章（分别配实心圆点绿、方块蓝、空心圆金样式），对应 `#statusSel` 筛选 |
| `amount` | 字符串 | 卡片核心额度标题（醒目大字显示，参与搜索高亮），如「永久免费层 · 免绑卡」 |
| `desc` | 字符串（允许内联 HTML） | 详情描述（可含 `<strong>`、`<span class='mono'>` 等安全内联标签，直接插入模板）；去标签纯文本长度 > 170 字时默认 4 行折叠并提供展开/收起按钮 |
| `expiry` | 字符串 | 「到期」行展示的到期规则说明文案（如「未公布截止…」「领后 30 天」等）；`expiryDateOf()` 还会尝试从中提取 `YYYY-MM-DD` 用于临期计算与排序 |
| `expires` | 可选，ISO 时间字符串 | 精确到期时间。页面初始化时若 `new Date(it.expires) <= Date.now()` 则整条自动下架；未过期时优先用于「还剩约 X 天」临期徽章（≤7 天「临期」红标、≤30 天黄标、≤120 天普通提示）和「到期临近优先」排序 |
| `verified` | `'YYYY-MM-DD'` 或 `'YYYY-MM'` | 最后核实日期；长度为 7（`YYYY-MM`）时页面显示「YYYY-MM（具体日期未公布）」；距今超过 30 天自动出现「超30天未复核」徽章；「最近核实优先」按此日期倒序 |
| `req` | 字符串（允许内联 HTML） | 「门槛」行内容（渲染时原样插入 HTML，填写时请保证标签闭合与内容可信） |
| `warn` | 字符串（可空字符串） | 黄色避坑提示框（自动加前缀「注意：」，文本经 HTML 转义输出）；为空则不显示该框 |
| `url` | 字符串 URL（可空） | 「去领取」外链地址（保留原样含邀请参数，输出时 HTML 转义），链接固定带 `target="_blank" rel="noopener"` 与无障碍 `aria-label` |
| `urlLabel` | 可选字符串 | 自定义 CTA 文案（缺省「去领取」）；若文案中不含「领取」也不含「申请」，会自动包装为 `去领取（文案）` |
| `baseUrl` | 可选字符串 | OpenAI/Anthropic 兼容 API Base URL，渲染 `<code>` 框与「复制基址」按钮 |
| `china` | 布尔值 `true` / `false` | 是否国内直连；计入 `updateCounts()` 计算的「只看国内直连（N）」chip；开启国内直连筛选时候选池限定为 `DATA` 主榜 |
| `scope` | `'main'` / `'flagship'` | 池归属标记：`render()` 据此把结果数拆成「（主榜 X · 旗舰 Y）」文案，`scope==='flagship'` 时等级徽章显示「旗舰」不加「级」（人群徽章由 `audience` 字段驱动，不再由 `scope` 生成灰标） |
| `audience` | 字符串（如 `'通用'`、`'学生'`、`'反代路线'`） | 适用人群。`'反代路线'` 会被 `paintFlagship()` 放进 `#proxyGrid` 折叠区，并在卡片徽章首位渲染砖红 `反代路线` 徽章（不加人群金标）；`audience` 非空且不为 `'通用'`、`'反代路线'` 时，`cardHTML()` 在徽章首位渲染金色 `.badge-audience`（`特定人群 · X`：`audience==='限特定人群'` 时按 `tag`/`name` 正则 `/组织/`→`合资格组织`、`/新号/`→`云新号`、兜底 `限资格`；否则直接用 `audience` 值，如 `特定人群 · 学生`），不再显示旧的灰色 `旗舰路线 · xx` 徽章。`flagSummary` 计数为 `audience !== '反代路线'` 的条目数（显示为「特定人群免费渠道（N 条）」） |
| `tag` | 可选字符串 | 小角标（砖红系 `badge-c` 样式）。在 `cardHTML()` 中会做去重：当已显示人群徽章（`hasAudience`）且 `tag` 为纯重复值（`tag === '限'+audience`，如「限学生」「限开源维护者」，或 `'限符合资格的组织'`）时**跳过不渲染**；带额外信息的 `tag`（如「限学生 · 仅美国」「订阅附赠 · 官方」「新号一次性 · 有坑」及反代卡的「A 级 · 可薅（反代）」）仍正常渲染在人群/临期徽章之后。数据字段本身不改 |
| `alert` | 可选字符串 | 高风险警示框（`.ban-warn`，带 `role="note"` 和文字转义），如模型不可用于该 API 等强提醒 |
| `purpose` | 可选字符串 | 用途简述（`用途：…`），显示在额度下方 |
| `extraLinks` | 可选 HTML 字符串 | 额外参考链接（如官网文档 / 仓库链接，原样插入在 CTA 下方，建议自带 `target="_blank" rel="noopener"`） |
| `keywords` | 可选字符串 | 额外检索词（加入搜索索引 `_hay` / `_hayC`，不在卡片上直接显示） |
| `src` | 字符串 | 信息来源备注（保留在 `DATA` 中并参与搜索索引 `_hay`，当前卡片界面**不再展示来源脚注**，增删条目维护数据时可继续填写备查） |
| `noEntry` | 可选字符串 | 无 `url` 时的替代说明框（当前数据均有链接，模板保留支持） |

### 5.5 剪贴板、图片资产与根路径部署

- **剪贴板安全上下文**：`navigator.clipboard.writeText` 仅在安全上下文（HTTPS、`http://localhost` / `127.0.0.1`）可用；`file://` 或部分受限浏览器会走 `document.execCommand('copy')` 回退。若两者都失败（例如 `execCommand` 返回 `false`），页面会显示暖金警示 Toast 提示手动复制，按钮短暂显示「请手动复制」，不会误报「已复制」。
- **微信二维码替换**：二维码位于 `index.html` 内 `<dialog class="wechat-dialog" id="wechat">` 交流弹窗的 `<span class="qr-box"><img src="data:image/jpeg;base64,..." ...></span>`。替换时需将新二维码图片压缩为清晰正方形 JPG（原图约 480×480 像素），转成 base64 后完整替换 `src` 的 `data:image/jpeg;base64,...` 部分（可保留 `width="480" height="480"` 属性，页面 CSS 会按桌面 204px、移动端 180px 显示）。`.qr-box` 刻意保持纯白 `#fff` 背景以保证扫码识别率，请勿改成深色底。base64 字符串会让 `index.html` 增大上百 KB，属正常现象。
- **社交分享图 `og.png` 替换**：建议尺寸 1200×630 PNG；替换图片文件本身即可（URL 在 `<meta property="og:image">` 与 `twitter:image` 中写死为 `https://qiqi.loc.cc/og.png`）。若文件名或域名变更，需同步修改这两个 meta 标签。`favicon.svg` 与页眉内联 SVG 标志保持同一套「绿方块 + 金圆 + T」视觉。
- **`404.html` 根路径依赖**：`404.html` 中 favicon 为 `/favicon.svg`、回首页为 `/`、直达榜单为 `/?#all`，这些根路径写法依赖站点部署在**域名根目录**（当前 GitHub Pages 自定义域名 `qiqi.loc.cc` 根部署满足条件）。如果未来改为部署在 `https://<用户名>.github.io/<仓库名>/` 这类**子路径**下，需把 `404.html` 的 `/` 与 `/favicon.svg` 改为对应子路径前缀，同时 `index.html` 的 `canonical` / `og:url` 以及 `sitemap.xml` / `robots.txt` 也需一并检查。

### 5.6 保持零依赖纯静态约定

本仓库刻意不引入任何构建产物、`package.json`、`node_modules` 或外部 CDN 依赖（包括第三方字体、图标库、JS 框架）。提交代码时请只修改上述 8 个文件（或按同样零依赖原则维护），确保用户保存单个 `index.html` 或离线双击即可完整运行。页内平滑滚动、吸顶高度计算均基于原生 `requestAnimationFrame` 与 `ResizeObserver`（含降级保护），无需 polyfill。

### 5.7 动效设计灵感致谢

「一起交流」弹窗的背景压暗模糊景深与移动端底部抽屉形态、Toast 的弹性推入与自动消失进度反馈、筛选按钮的弹簧按压曲线，在交互思路上参考了开源项目 [xiaxia-motion-library（夏夏的 AI 灵感动效库）](https://github.com/xiaxia-motion/xiaxia-motion-library)（MIT License）中演示的 Vaul / Sonner / Motion 交互范式。以上效果均由本站使用原生 CSS 与原生 JavaScript 独立实现并适配本站配色令牌，**未复制、未引入该仓库的任何运行代码、字体、媒体文件或第三方依赖**，弹窗无障碍行为基于浏览器原生 `<dialog>` 实现。
