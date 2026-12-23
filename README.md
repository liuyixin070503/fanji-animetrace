<div align="center">

# 番迹 AnimeTrace

**把喜欢的动画，贴进自己的手帐。**

纯前端 · 零后端 · 数据只存在你自己的浏览器里

`Vue 3.5` · `Vite 5` · `Vue Router 4` · `Pinia` · `原生 CSS + CSS 变量`

**[快速开始](#快速开始)** · **[功能地图](#功能地图)** · **[路由表](#路由表)** · **[目录结构](#目录结构)** · **[关键文件速查](#关键文件速查)** · **[数据层](#数据层)** · **[角色分工](#角色分工)** · **[文档索引](#文档索引)** · **[部署](#部署github-pages)** · **[自检与验收](#自检与验收)** 

![登录页](docs/screenshots/login.jpg)

</div>

---

## 这是什么

一个「个人追番档案馆」：**番剧库检索 → 手帐记录 → 论坛交流 → 个人中心画像**。

- 不接后端、不做真实鉴权，所有数据（账号、手帐、帖子、评论）存在浏览器 `localStorage` 的单个键里；
- 刷新不丢，换浏览器/清缓存就是新账号；个人中心有一键「重置演示数据」回到初始种子；
- 5 人小组的课程作业，代码按「一人一间屋」切成 5 块目录，谁改哪块写在 [角色分工](#角色分工) 里。

![导航与背景](docs/screenshots/header.jpg)

## 快速开始

```bash
# 需要 Node >= 18
npm install
npm run dev        # http://localhost:5173
```

打开后用 `demo / demo1234` 登录；想从头看一遍种子数据，去「个人中心 → 重置演示数据」。

> 如果 `npm install` 卡在 postinstall（esbuild 之类的子进程被拦截），加参数再装一次：
> `npm install --cache ./.npm-cache --ignore-scripts`。

## 功能地图

| 模块 | 页面 | 负责人 | 内容 |
| --- | --- | --- | --- |
| 账号 | [/login](src/views/auth/LoginView.vue) · [/register](src/views/auth/RegisterView.vue) | A | 登录、注册、`?redirect=` 回跳、刷新保持登录、全局路由守卫 |
| 番剧库 | [/library](src/views/anime/AnimeLibraryView.vue) | B | 四张统计卡 · 搜索（标题/日文名/制作公司/标签，300ms 防抖 + 命中高亮）· 标签/状态/年份组合筛选 · 三种排序 · 8 条/页分页 · 海报墙/列表双视图 · 详情弹窗 · 收藏 |
| 手帐 | [/journal](src/views/journal/JournalView.vue) · [/journal/new](src/views/journal/JournalEditView.vue) · [/journal/:id](src/views/journal/JournalDetailView.vue) | C | 手帐墙（状态 tab 计数 / 排序 / 空态）· 新建/编辑表单（导入查重、进度夹取、0.5 步进评分）· 详情与二次确认删除 |
| 论坛 | [/forum](src/views/forum/ForumListView.vue) · [/forum/new](src/views/forum/PostCreateView.vue) · [/forum/:id](src/views/forum/PostDetailView.vue) | D | 板块 tab 计数与筛选 · 三种排序（最新回复 / 最热 / 最新发布，热度=赞×2+评×3）· 6 条/页分页与 URL 同步 · 发帖校验（标题 5–40 / 正文 10–500 / 关联番剧）· 帖子详情 · 评论实时追加 · 点赞防重 |
| 个人中心 | [/profile](src/views/profile/ProfileView.vue) | E · 李宏伟（2312627） | 资料编辑与头像配色 · 四张统计卡 · 状态环图 · 评分柱图 · 标签条形图 · 月度热力图 · 二次确认重置数据 |

## 手帐模块（C 交付说明）

- **三个视图**：`JournalView.vue`（墙 + 状态 tab + 最近更新/评分排序 + 空态）、`JournalEditView.vue`（新建/编辑复用，`route.meta.mode` 区分）、`JournalDetailView.vue`（直达/刷新、编辑、删除二次确认）。
- **五个组件**：`JournalCard`（按 id 哈希固定 ±2.5° 倾斜）、`JournalWall`（按 `STATUS_LIST` 分组）、`JournalForm`、`RatingInput`（0.5 步进）、`StatusTabs`；素材 `src/assets/journal/tape.svg`。
- **数据口径**：只调 `db.js` 的 `listAnime / getAnime / listJournal / getJournal / getJournalByAnime / saveJournal / removeJournal / currentUserId`；tab 计数用 `useStats().statusDistribution`，提示用 `useToast`，删除走公共件 `ConfirmDialog`，不复制别人的筛选逻辑。
- **关键行为**：`?animeId=` 导入时查重并跳已有详情；进度夹在 0–总集数，状态改「看过」自动补满；评分留空存 `null` 不计均分；短评 ≤200 / 金句 ≤60 / 心情最多 3；不存在的 id 显示空态而非白屏。
- **交互约定**：评分每颗星分左右两个热区——左半 = 0.5 档，右半 = 整数档，悬停会预览分数并显示 `x.5 / x` 提示；再点同一档取消评分。卡片「查看 / 编辑 / 删除」三个按钮常显且等宽，窄屏（≤767px）也不会溢出卡片；查看跳 `journal-detail`，编辑跳 `journal-edit`，均按路由 name 跳转。
- **自检**：`npm run lint && npm run verify && npm run build` 全绿后再提 PR。

## 番剧库模块（B 交付说明）

- **一个页面 + 四个组件**：`views/anime/AnimeLibraryView.vue`（页面与筛选状态机）＋ `components/LibraryStats`（四张统计卡）、`FilterBar`（搜索/下拉/标签 chips/视图开关）、`AnimeCard`（海报卡，墙与列表共用）、`AnimeDetailModal`（详情弹窗）。全部放在 `views/anime/` 屋内，没有动 A 的 `data/`、`styles/`、`components/ui/`。
- **数据口径**：只调 `listAnime / listJournal / getJournalByAnime / toggleFavorite`；统计卡一律走 `useStats()`，分页走 `usePagination()`，搜索防抖用 `utils/format.js` 的 `debounce(fn, 300)`，提示用 `useToast`，空态用 `EmptyState`，弹窗用 `BaseModal`。不碰 `localStorage`，不 import `seed.js`。
- **URL 契约**：`?q=&tags=&status=&year=&sort=&page=&view=`，刷新、回退、分享链接都能复现同一屏；`page` 越界（比如手改成 `?page=9`）一律纠正回第 1 页。
- **关键行为**：搜索多关键词取交集、命中词用 `<mark>` 高亮；标签之间取并集、标签/状态/年份/关键词之间取交集；排序为评分/年份/热度三维、各含升降序，同分按年份新→旧、热度高→低兜底，切换排序时顺序不跳；页面只有 10 部但保留 8 条/页，用来演示翻页与越界回退。
- **双视图**：海报墙与列表是同一份 DOM，只给容器加 `.is-list` 换排列，不重新取数、不销毁卡片。
- **收藏**：卡片星标、弹窗按钮两处同步，走 `db.toggleFavorite()`（返回 `{ favorite, entry }`）并即时刷新统计卡。
- **自检**：`npm run lint && npm run verify && npm run build` 全绿；1440/1024/768/390 四档实测无横向滚动，海报墙 4→3→2→1 列降级正常。

## 论坛模块（D 交付说明）

- **三个视图**：`ForumListView.vue`（薄荷色 Hero + 板块计数 tab + 最新回复/最热/最新发布三种排序 + 6 条/页分页 + 首屏骨架与空态）、`PostCreateView.vue`（发新帖表单页，支持 `?board=` / `?animeId=` 预填）、`PostDetailView.vue`（直达/刷新、保留换行正文、关联番剧快捷卡、点赞与评论区、不存在 id 友好空态）。
- **六个组件**：`src/components/forum/` 下的 `BoardTabs`（全部 + 四板块实时计数切换）、`PostCard`（作者头像/板块徽标/标题/两行摘要/关联番剧胶囊/点赞·评论·热度·最后回复）、`PostForm`（`useForm` 规则校验 + 失败自动定位聚焦字段）、`LikeButton`（基于 `likedBy` 防重切换，列表与详情共用）、`CommentList`（时间正序列表 + 发表框 1–200 字校验）、`CommentItem`（楼层号 + 楼主标识 + 保留换行）。
- **数据口径**：视图层只调 `db.js` 的 `listPosts / getPost / savePost / listComments / addComment / toggleLike / listAnime / getAnime / listUsers / getSession / currentUserId` 并订阅 `dbTick`；业务组件只收 props、抛 emit，不碰 `localStorage`、不 import `seed.js`。全量帖子与互动聚合仅在 `dbTick` 变化时计算一次，切换板块、切换排序、翻页均走内存派生，无重复查库。
- **URL 契约与热度公式**：`?board=&sort=&page=` 与地址栏双向同步，刷新、前进后退、分享链接均可复现同一状态，越界页码（如 `?page=99`）自动纠正回第 1 页；热度公式固定为 `热度 = 点赞数 × 2 + 评论数 × 3`，同分按发帖时间倒序兜底。
- **关键交互与边界**：标题严格校验有效字数 5–40 字、正文 10–500 字，失焦与提交双重校验，越界定位并聚焦首个错误字段；空评论严格拦截（1–200 字），发送后即时追加至末尾并清空输入框；同一用户靠 `likedBy` 数组天然防重，再点取消且刷新保留；关联番剧跳番剧库或写手帐均只走 URL query，零跨模块依赖。
- **自检**：`npm run lint && npm run verify && npm run build` 全绿；1440 / 768 / 375 多断点实测无横向滚动与遮挡。

## 个人中心模块（E 交付说明）

- **负责人**：李宏伟，学号 `2312627`；实现文件为 `src/views/profile/ProfileView.vue`，未越过角色 E 的目录边界修改公共数据契约或其他业务模块。
- **资料与概览**：展示头像、账号、昵称、简介、加入时间与手帐数；编辑弹窗支持昵称、40 字简介和六种头像配色，保存统一走 `db.updateUser()` 并同步 Pinia 会话。
- **统计口径**：四张数字卡及全部图表只消费 `useStats()`，包括追番总数、已看完、平均评分、论坛发帖，以及状态分布、评分分布、Top 6 标签偏好和当年 12×4 月度热力图，保证与番剧库、手帐页数字一致。
- **图表实现**：状态环图使用原生 SVG `circle` 与 `stroke-dasharray`，评分柱图、标签横条和热力图使用原生 CSS，不引入 UI 库或图表库；375 / 768 / 1024 / 1440 宽度下均会响应式降级。
- **数据重置**：危险操作通过公共 `ConfirmDialog` 二次确认，调用 `db.resetAll()` 恢复种子并清理会话，完成后回到登录页。
- **自检**：提交前运行 `npm run lint && npm run verify && npm run build`。

## 路由表

Hash 模式（`createWebHashHistory`），静态托管不需要 404 回退。

| 路径 | 名称 | 守卫 | 说明 |
| --- | --- | --- | --- |
| `/login` | login | guestOnly | 已登录访问会跳走 |
| `/register` | register | guestOnly | 同上 |
| `/library` | library | 公开 | 首页 |
| `/journal` | journal | 需登录 | 手帐墙 |
| `/journal/new` | journal-new | 需登录 | `meta.mode = 'create'` |
| `/journal/:id` | journal-detail | 需登录 | |
| `/journal/:id/edit` | journal-edit | 需登录 | `meta.mode = 'edit'` |
| `/forum` | forum | 需登录 | |
| `/forum/new` | forum-new | 需登录 | |
| `/forum/:id` | forum-detail | 需登录 | |
| `/profile` | profile | 需登录 | |

未匹配路径重定向 `/library`；番剧详情是弹窗，不占路由。路由模块按 `src/router/modules/*.js` 分文件，由 `import.meta.glob` 聚合。

## 目录结构

```
.
├─ index.html
├─ package.json
├─ vite.config.js              # base: './'，GitHub Pages / file 预览都不丢资源
├─ eslint.config.js            # flat config，要求 0 error
├─ public/
│  ├─ bg/sakura.jpg            # 全站背景照片（1280px 宽，薄纱浓度看 --veil）
│  └─ covers/a001–a010.jpg     # 作品海报（约 460×650，来源 AniList）
├─ docs/                       # 四份协作文档 + screenshots/
├─ scripts/
│  ├─ gen_covers.py            # 海报处理脚本（Pillow，可重生成/压缩）
│  └─ verify.mjs               # 无浏览器自检：SFC 编译 + 数据层冒烟
└─ src/
   ├─ main.js  App.vue
   ├─ router/                  # index.js + modules/{auth,anime,journal,forum,profile}.js
   ├─ styles/                  # tokens.css  base.css  utilities.css
   ├─ types/db.js              # 常量、枚举、实体字段说明（无业务数据）
   ├─ data/                    # db.js（唯一数据出入口）+ seed.js（种子常量）
   ├─ stores/session.js        # Pinia，只存登录态
   ├─ composables/             # useForm  useToast  usePagination  useStats
   ├─ utils/                   # format.js  hash.js
   ├─ assets/
   │  └─ journal/              # tape.svg（手帐卡胶带，C）
   ├─ components/
   │  ├─ ui/                   # 12 个基础件
   │  ├─ layout/               # AppHeader  AppFooter  AppLogo  MobileTabBar  AuthShell  PageStub
   │  ├─ journal/              # C：Card / Wall / Form / RatingInput / StatusTabs
   │  └─ forum/                # D：BoardTabs / PostCard / PostForm / LikeButton / CommentList / CommentItem
   └─ views/                   # auth / anime / journal / forum / profile
```

## 关键文件速查

| 想看什么 | 去哪 |
| --- | --- |
| 所有数据读写函数（25 个） | [src/data/db.js](src/data/db.js) · 契约详见 [docs/01-接口契约.md](docs/01-接口契约.md) |
| 10 部番剧 / 10 条手帐 / 8 帖 / 3 用户 的种子数据 | [src/data/seed.js](src/data/seed.js) |
| 状态枚举、板块、实体字段 | [src/types/db.js](src/types/db.js) |
| 颜色 / 字号 / 间距 / 阴影 token | [src/styles/tokens.css](src/styles/tokens.css) |
| 背景照片 + 薄纱（`--veil`） | [src/styles/base.css](src/styles/base.css) · [src/App.vue](src/App.vue) |
| 12 个基础组件 | [src/components/ui/](src/components/ui) |
| 导航 / 尾页 / 移动端 TabBar / 登录分栏 | [src/components/layout/](src/components/layout) |
| 路由与全局守卫 | [src/router/index.js](src/router/index.js) |
| 登录态 | [src/stores/session.js](src/stores/session.js) |
| 表单、Toast、分页、统计 | [src/composables/](src/composables) |
| 手帐模块（C）的实现与组件 | [src/views/journal/](src/views/journal) · [src/components/journal/](src/components/journal) |
| 论坛模块（D）的实现与组件 | [src/views/forum/](src/views/forum) · [src/components/forum/](src/components/forum) |

## 技术栈与硬性约束

| 层 | 选型 | 说明 |
| --- | --- | --- |
| 框架 | Vue 3.5（`<script setup>`） | 全量组合式 API，不写 Options |
| 构建 | Vite 5 | 开发服务器 + 构建，`base: './'` |
| 路由 | Vue Router 4（hash） | 静态托管免配置 |
| 状态 | Pinia | **只存登录态**，业务数据一律走 db.js |
| 样式 | 原生 CSS + CSS 变量 | 无 UI 库、无 Tailwind，组件内 `scoped` |
| 图表 | 手写 SVG / CSS | 无图表库，环图、柱图、条形图、热力图都是自己画的 |

验收会查的硬约束：**不引 UI 库、不引图表库、业务数据不绕过 db.js、ESLint 0 error、产物 gzip < 500KB、单张海报 < 120KB**。

## 数据层

- 存储：单键 `fanji.db.v1`，值形如 `{ version, users, session, journal, posts, comments }`。
- 番剧目录**不进存储**，来自 `src/data/seed.js` 常量，改目录只改 seed。
- 所有读写都过 `src/data/db.js`，页面不准直接碰 `localStorage`。
- 返回的都是副本，页面改了不污染库；写操作会让 `dbTick` 自增。
- 需要实时刷新的页面这样订阅：`computed(() => (db.dbTick.value, db.listJournal(uid)))`。
- `resetAll()` 清库重灌种子；`dump()` 导出整库快照（调试用）。
- 接口冻结日 **11-27**，之后改契约走 RFC，见 [docs/03-协作制度.md](docs/03-协作制度.md)。

## 角色分工

| 角色 | 负责 | 可改目录 |
| --- | --- | --- |
| **A 组长 · 架构** | 工程地基、数据层、公共件、登录注册、集成与部署 | `package.json` `vite.config.js` `router` `styles` `types` `data` `stores` `composables` `utils` `components/ui` `components/layout` `App.vue` `main.js` |
| **B · 番剧库** | 检索筛选排序分页、双视图、详情弹窗 | `views/anime` |
| **C · 手帐** | 手帐墙、编辑表单、详情 | `views/journal` `components/journal` `assets/journal` |
| **D · 论坛** | 列表、发帖、详情、评论点赞 | `views/forum` `components/forum` |
| **E · 个人中心（李宏伟，2312627）** | 资料编辑、四张统计卡、四图可视化、重置数据 | `views/profile` |

一句话规则：**一人一间屋**——B/C/D/E 只改自己 `views` 下的文件，公共件有需求找 A，不改别人的屋。

## 文档索引

| 文档 | 内容 |
| --- | --- |
| [01 接口契约](docs/01-接口契约.md) | `db.js` 全部函数签名、实体字段、校验规则、错误约定 |
| [02 设计系统](docs/02-设计系统.md) | 颜色/字号/间距/阴影 token、12 个基础件 props、composable 用法、背景与薄纱 |
| [03 协作制度](docs/03-协作制度.md) | 房间制、分支与合并节奏、周会与评审、RFC 流程、日志模板 |
| [04 验收清单](docs/04-验收清单.md) | 逐项验收表、答辩准备、提交材料清单 |


## 自检与验收

```bash
npm run lint
npm run verify
```

`scripts/verify.mjs` 用 `@vue/compiler-sfc` 把全部 `.vue` 编译一遍（语法/模板错误在这里就炸），再在内存 localStorage 桩上跑一遍数据层：注册、登录、手帐增删改、发帖、评论、点赞、收藏、重置、工具函数。**两个命令都绿了再提交**。

逐项验收表见 [docs/04-验收清单.md](docs/04-验收清单.md)。

## 部署（GitHub Pages）

`vite.config.js` 已设 `base: './'`，路由用 hash，静态托管不需要额外配置。

**方式一：GitHub Actions（推荐）**

仓库 Settings → Pages → Source 选 **GitHub Actions**，然后推送即自动构建部署；工作流在 [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml)，成功后地址是 `https://<用户名>.github.io/<仓库名>/`。

**方式二：手动推 gh-pages**

```bash
npm run build
npx gh-pages -d dist        # 或把 dist/ 手动推到 gh-pages 分支
```

再到 Settings → Pages 选 `gh-pages` 分支根目录。打开线上站点后，先去个人中心点一次「重置演示数据」，确保演示账号存在。

![尾页](docs/screenshots/footer.jpg)

## 分支与提交约定

- `main` 永远可运行；功能在自己分支上做，合并前必须 `npm run lint && npm run verify` 全绿。
- 提交信息：`feat(模块): 做了什么` / `fix(模块): 修了什么` / `docs: ...` / `chore: ...`。
- 每人一个分支：`feat/anime`、`feat/journal`、`feat/forum`、`feat/profile`；合并冲突只在 `router/modules` 里出现，改完记得本地跑一遍。
- 不提交 `node_modules`、`dist`、`.npm-cache`（见 [.gitignore](.gitignore)）。


## 已知限制

- 账号体系是**本地模拟**，密码只做不可逆摘要存在本地，不构成真实鉴权，登录页已写明。
- 数据只在本浏览器，换设备/清缓存即重置；不做多端同步。
- 番剧目录是 10 部固定种子，不支持用户新增番剧。
- 移动端只做了 TabBar 与响应式布局，未做 PWA / 离线缓存。

