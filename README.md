# 重要讲话与最新提法数据库 · 北大青年纵横学习资料库

一个纯静态、可离线打开的政策文件与重要论述检索网站，面向共青团与青年工作学习场景。

| 板块 | 内容量 |
| --- | --- |
| 重要讲话与最新提法数据库 | 20 期、36 条著录 |
| 党和国家领导人论述库 | 42 条论述、12 篇重要文章、64 条青春寄语 |
| 特别贡献奖课题清单 | 25 个课题及申报材料下载 |

站点内容全部由 `source/` 下的原始资料（Word / PDF / Excel）经脚本自动解析生成，不需要手工录入。
`site/` 是成品网站，`tools/` 是解析、生成与自检脚本，`source/` 是数据源。

---

## 一、使用说明

### 1. 本地打开网站

```powershell
# 方式一：直接双击
site\index.html

# 方式二：本地服务（推荐）
# 在项目根目录执行，然后浏览器访问 http://127.0.0.1:8123/site/
python -m http.server 8123
```

注意事项：

- **不要只把 `index.html` 单独拿出来**——样式在 `site/assets/`、数据在 `site/data/`，单发一个文件会打开成白屏。
- **手机不能直接打开本地 html**，需要先部署到服务器或打开线上地址，见下文「线上部署」。
- 奖项页（`awards.html`）的「申报材料下载」链接指向 `../source/...`，所以本地浏览时 `site/` 和 `source/` 必须保持同级目录（即当前仓库结构），否则下载链接会失效。

### 2. 分发给别人（离线包）

分发时只需要打包 `site/`，对方**不需要** `tools/` 和 `source/` 的其余内容（那是维护用的）。
根据用途分两种包：

| 包型 | 打包内容 | 解压后的结构 | 适用场景 |
| --- | --- | --- | --- |
| 轻量包 | `site/` 里的全部文件 | 第一层直接是 `index.html` | 只浏览正文、检索、答辩展示 |
| 完整包 | `site/` + `source/` + `使用说明.txt` | `<包根>\site\index.html`、`<包根>\source\...` | 对方需要下载奖项申报材料 |

**重要**：完整包**不能把 `site` 压平**。奖项页链接是 `../source/...`，必须保留 `site/` 与 `source/` 的同级目录结构，否则下载会 404。

打包命令（PowerShell，在项目根目录执行）：

```powershell
Add-Type -AssemblyName System.IO.Compression.FileSystem

# 轻量包：解压后第一层即为 index.html
$tmp = "dist\_pack-light"
New-Item -ItemType Directory -Force $tmp | Out-Null
Get-ChildItem site -Force | Copy-Item -Destination $tmp -Recurse -Force
[IO.Compression.ZipFile]::CreateFromDirectory(
  (Resolve-Path $tmp), (Join-Path (Resolve-Path dist) "pku-youth-db-site.zip"))
Remove-Item $tmp -Recurse -Force

# 完整包：保留 site/ 与 source/ 同级结构（解压后入口为 site\index.html）
$tmp = "dist\_pack-full"
New-Item -ItemType Directory -Force "$tmp\site" | Out-Null
Get-ChildItem site -Force | Copy-Item -Destination "$tmp\site" -Recurse -Force
Copy-Item source "$tmp\source" -Recurse -Force
Copy-Item tools\share_readme.txt "$tmp\使用说明.txt"
[IO.Compression.ZipFile]::CreateFromDirectory(
  (Resolve-Path $tmp), (Join-Path (Resolve-Path dist) "北大青年纵横-学习资料库-网站.zip"),
  [IO.Compression.CompressionLevel]::Optimal, $false)
Remove-Item $tmp -Recurse -Force
```

> 这里不用 `Compress-Archive`，因为它会漏掉 `.nojekyll` 等隐藏文件，导致 GitHub Pages 下的行为不一致。

- `dist/` 是打包输出目录，默认为空；压缩包不入库，可随时按需重新生成。
- 包内 `使用说明.txt` 的底稿是 `tools/share_readme.txt`，修改说明文字时改这个文件后重新打包即可。

### 3. 更新网站内容

前置环境：Python 3.10+，并安装 `python-docx`、`openpyxl`；如需从 PDF 重新提取摘要，另需 `pypdf`（当前 `.pylibs/` 已内置）。

```powershell
pip install python-docx openpyxl
```

**丢文件即入库，不需要改代码：**

| 要更新的内容 | 放文件的位置 |
| --- | --- |
| 重要讲话新一期 | `source\2.北大青年纵横\主文件\重要讲话与最新提法数据库-总第N期.docx`（命名与现有文件一致） |
| 领导人论述 / 重要文章 / 青年寄语 | 按原文件名替换 `source\1.党和国家领导人关于共青团及青年工作重要论述\` 下的文件 |
| 特别贡献奖课题与材料 | 更新 `source\特别贡献奖\特别贡献奖\特别贡献奖申报\理论研究室.xlsx`，申报材料放同级的 `理论研究室\` 目录 |

然后在项目根目录依次执行：

```powershell
python tools\extract.py     # 解析原始资料 -> site/data/content.json，并打印解析自检表
python tools\build.py       # 生成 site/data/db.js 与全部页面
```

刷新页面即可看到更新。

补充说明：

- 源材料变动后，如需要重新生成「观点速览」摘要，先执行 `python tools\extract_summaries.py`（依赖 `pypdf`、`openpyxl`；转换旧版 `.doc` 还需本机安装 LibreOffice，并在脚本顶部配置其路径）。日常只改主文件时不需要这一步。
- 更换校徽：替换 `source\北大校徽.png` 后执行 `python tools\prepare_logo.py`，会自动生成白色版、红色版、水印和 favicon，无需改 HTML/CSS。

### 4. 自检

```powershell
python tools\extract.py --check   # 只做解析自检，不写文件
python tools\build.py --check     # 只校验数据，不生成页面
node   tools\verify.js            # 站点渲染自检（逐页执行 app.js）
node   tools\verify-qa.js         # 首页问答窗口检索自检
python tools\check_workflow.py    # 校验 GitHub Actions 工作流配置
```

`tools\verify.js` 用一个内置的最小 DOM 实现真正执行 `site/assets/app.js`，检查：页面渲染是否报错、动态容器是否填充、带参页面（`issue.html?no=13`、`search.html?q=青年` 等）是否正常、文本里是否残留 `undefined` / `NaN`、数据数量与必填字段是否完整。

### 5. 线上部署

- **GitHub Pages**：`.github/workflows/deploy-pages.yml` 会在 `site/` 有改动时自动发布 `site/` 目录，执行 `tools\push-github.ps1` 推送即可。
- **自有服务器**：`tools\deploy.ps1`（域名/nginx 方案）或 `tools\deploy-by-ip.ps1`（IP + 443 自签名证书方案），详见 `DEPLOY.md`。
- 注意：以上两种方式默认都只发布 `site/`，`source/` 不随之上线，因此**线上站点的奖项材料下载不可用**。如需线上可下载，需把材料纳入 `site/` 并调整链接。
- 部署后可用 `python tools\verify_live.py <网址>` 检查线上页面是否正常。

---

## 二、站点页面一览

| 页面 | 文件 | 内容 |
| --- | --- | --- |
| 首页 | `index.html` | 首屏 + 数据统计 + 内容板块入口 + 最新期次 + 最近更新 + 高频关键词 + 问答窗口 |
| 重要讲话数据库 | `database.html` | 20 期总览，支持关键词检索、分类筛选、时间排序、分页加载 |
| 单期详情 | `issue.html?no=13` | 该期概览、逐条著录（标题/时间/来源/关键词/观点速览/原文链接）、上下一期翻页 |
| 领导人论述库 | `leaders.html` | 42 条论述表格（可检索、按领导人筛选排序）+ 12 篇重要文章 + 64 条青春寄语 |
| 特别贡献奖 | `awards.html` | 25 个课题介绍与申报材料下载 |
| 全库检索 | `search.html` | 覆盖全部 36 条著录的跨期检索，命中高亮，可跳转原文 |
| 关于本库 | `about.html` | 著录字段说明、数据质量核对结果、新增期次步骤、技术说明 |
| 404 | `404.html` | 找不到页面时的引导页 |

---

## 三、数据是怎么解析的

`tools\extract.py` 按源文件的固定版式解析，不需要手工录入：

| 源文件 | 版式 | 解析出的结构 |
| --- | --- | --- |
| `重要讲话与最新提法数据库-总第N期.docx` | 报头表格（日期+期号+概览）→ 章节 → 条目（标题/发布时间/发布来源/原文链接/关键词/观点速览）→ 页脚表格 | 每期一条记录 + 该期条目数组 |
| `3历届党和国家领导人关于共青团及青年工作重要论述.docx` | 5 列表格：领导人 / 时间 / 场合 / 性质 / 对应原句 | 42 条论述，自动填充合并单元格里的领导人名 |
| `1习近平总书记关于共青团与青年工作重要文章汇总.docx` | 封面 → 文章标题行 + 日期行 + 正文 | 12 篇文章全文 |
| `2习近平总书记对教育工作、青年群体的指示、寄语与回信.docx` | `一 寄语篇` → 主题 → 语录 + `——出处` | 64 条寄语，按主题分组 |
| `特别贡献奖申报\理论研究室.xlsx` + 同级 `理论研究室\` 材料 | Excel 课题清单 + PDF/DOCX 申报材料 | 25 个课题及材料下载链接 |

解析脚本自带自检，会逐期打印条目数与异常提示，并输出数据质量报告。

---

## 四、源文件里发现的数据问题（19 处，需人工确认）

解析过程中发现源 Word 文件本身存在期号不一致，脚本**没有做任何自动改写**，而是如实记录并在页面上标注。按严重程度分两级：

**需要处理（5 处，页面上打「期号待核」标记）**

1. **报头期号是占位符**——总第 3、4、5 期的报头写作「总第X期」（总第 4 期报头日期也是占位符），脚本改用文件名期号与条目日期。
2. **期号重复**——总第 17 期有两个文件（报头分别为 8月26日、8月28日）。
3. **期号跳号**——数据源中没有总第 6、18、20 期。

**仅登记、不影响使用（14 处，页面显示淡蓝色「源文件期号差异」小标）**

4. **报头期号与文件名期号相差 1**——共 16 期中的 14 期（如文件名为「总第6期」，报头写「总第7期」）。这属于源文件的系统性命名习惯，页面以报头期号为准，悬停可看到差异说明。

网站的「关于本库 → 数据质量核对」页会完整列出这 19 处。**建议在源 Word 文件里确认期号后重跑脚本**，这些问题会自动消失。

---

## 五、改配色 / 换校徽

所有视觉变量集中在 `site\assets\style.css` 顶部的 `:root` 里，改一处即全站生效：

```css
--navy-800: #0f1b33;   /* 深藏青：品牌主色、深色区块 */
--red-500:  #b11d24;   /* 团员红：强调、竖条、按钮 */
--gold-300: #d9b45b;   /* 金色：首屏点缀 */
--paper:    #f7f4ef;   /* 暖米白：页面底色 */
--font-serif: ...;     /* 标题衬线字体 */
--font-sans:  ...;     /* 正文无衬线字体 */
```

样式表按 27 个小节组织（变量 / 重置 / 布局 / 导航 / 首屏 / 卡片 / 表格 / 页脚 / 响应式 / 打印），每节都有中文注释。

**换校徽**：直接替换 `source\北大校徽.png` 后执行 `python tools\prepare_logo.py`，脚本会输出到 `site\assets\`：

| 输出文件 | 用途 |
| --- | --- |
| `pku-logo-white.png` | 导航栏、页脚（深色底必须用白色版） |
| `pku-logo.png` | 浅色区域备用（红色版） |
| `pku-emblem.png` | 首屏水印（CSS 以 13% 不透明度显示） |
| `favicon.png` | 浏览器标签图标 |

脚本会把白底抠成透明，避免校徽在深色导航栏上露出白色方块。

> 校徽属于学校标识，正式对外发布前建议按学校视觉标识管理规定确认使用方式与最小尺寸，并在页脚注明主办单位（当前页脚为「© 共青团北京大学委员会」）。

---

## 六、技术说明

- **零依赖**：HTML + CSS + 原生 JavaScript，不使用任何框架、构建工具或 CDN。
- **可离线**：数据内嵌在 `site\data\db.js`（`window.DSH_DB`），双击 `index.html` 即可浏览，不受 `file://` 跨域限制。
- **零外链**：不引用任何外部字体、图片或脚本；图标与 favicon 均为内联 SVG。
- **响应式**：桌面 / 平板 / 手机三档断点，移动端折叠导航、卡片单列。
- **可访问性**：语义标签、跳过导航链接、键盘焦点样式、表格表头作用域、`prefers-reduced-motion` 支持，以及打印样式。

---

## 七、目录结构

```
pku-youth-db\
├─ site\                          成品网站（交付物）
│  ├─ index.html  database.html  issue.html  leaders.html
│  ├─ awards.html  search.html  about.html  404.html
│  ├─ assets\                     style.css  app.js  校徽与图标
│  ├─ data\                       content.json（中间数据）  db.js（页面使用的数据）
│  ├─ .nojekyll                    GitHub Pages 配置
│  └─ _headers                     静态托管响应头
├─ source\                        原始资料（数据源，重跑脚本前先更新这里）
│  ├─ 1.党和国家领导人关于共青团及青年工作重要论述\
│  │  ├─ 3历届党和国家领导人关于共青团及青年工作重要论述.docx
│  │  └─ 习近平总书记\
│  │     ├─ 1习近平总书记关于共青团与青年工作重要文章汇总.docx
│  │     └─ 2习近平总书记对教育工作、青年群体的指示、寄语与回信.docx
│  ├─ 2.北大青年纵横\主文件\       重要讲话与最新提法数据库-总第1~20期.docx
│  ├─ 特别贡献奖\                  课题清单 xlsx 与申报材料
│  └─ 北大校徽.png                 校徽源图
├─ tools\                         解析、生成、自检与部署脚本
│  ├─ extract.py                   解析原始资料 -> content.json
│  ├─ build.py                     生成 db.js 与全部页面
│  ├─ extract_summaries.py         从源文件提取摘要 -> summaries.json
│  ├─ prepare_logo.py              校徽处理与 favicon 生成
│  ├─ verify.js                    站点渲染自检
│  ├─ verify-qa.js                 问答窗口检索自检
│  ├─ check_workflow.py            校验 GitHub Actions 配置
│  ├─ verify_live.py               线上站点检查
│  ├─ deploy.ps1  deploy-by-ip.ps1 服务器部署
│  ├─ push-github.ps1              推送到 GitHub 触发 Pages 发布
│  ├─ share_readme.txt             分发包内「使用说明.txt」底稿
│  ├─ filter-list.txt              条目收录规则（默认关闭过滤）
│  └─ summaries.json               已生成的摘要数据
├─ dist\                          分发包输出目录（默认空，按需生成，不入库）
├─ .github\workflows\             GitHub Pages 自动部署
├─ README.md                      本文件
├─ DEPLOY.md                       部署详细步骤
└─ VERIFY.md                       验收与自检清单
```

> `.pylibs\` 是脚本使用的本地依赖目录（当前内置 `pypdf`），不入库；`.gitignore` 已排除 `source/`、`dist/` 等资料目录，避免原始材料被推到公网。
