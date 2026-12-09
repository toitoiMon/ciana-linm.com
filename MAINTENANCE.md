# 网站维护手册

核实日期：2026-12-09。

## 项目与唯一维护入口

- 名称：CIANA LIN MENG。
- 网站：https://ciana-linm.com/
- 技术：Hugo、PaperMod、本地模板覆盖、Markdown、原生 CSS / JavaScript。
- 真实项目根目录：`/Users/ciana/Nutstore Files/ciana-linm-site`。
- 符号链接：`/Users/ciana/Nutstore Files/.symlinks/坚果云/ciana-linm-site` 指向上述根目录，不是项目副本。
- GitHub：https://github.com/toitoiMon/ciana-linm.com ，远程名称 `origin`，日常发布分支 `main`。
- 已通过 GitHub Pages API 确认：`build_type: legacy`，来源为 `main:/docs`，自定义域名 `ciana-linm.com`。
- GitHub Pages 发布提交到 `docs/` 的静态文件；远端没有替你运行 Hugo。修改源文件后，必须先在本地正式构建。

## 目录用途

| 路径 | 用途 |
| --- | --- |
| `config.toml` | 网址、主题、菜单、params、Goldmark、tags 配置 |
| `content/posts/` | Works 作品 Markdown |
| `content/carnet/` | Carnet 文章 Markdown |
| `content/fragments/` | Fragments 条目和栏目首页元数据 |
| `content/about.md` | About 介绍、教育和奖项 |
| `layouts/` | 覆盖主题的模板及公共 partials |
| `assets/css/extended/custom.css` | 内页 CSS，通过 PaperMod 资源管线打包 |
| `static/css/custom.css` | 首页 CSS，直接复制到站点 |
| `static/projet-*/` | Works 图片 |
| `static/carnet/` | Carnet 图片 |
| `static/fragments/`、`static/images/` | Fragments 图片、首页字形 |
| `static/CNAME` | 自定义域名源文件，正式构建复制为 `docs/CNAME` |
| `themes/PaperMod/` | 当前使用的主题，文件实际由主仓库跟踪 |
| `themes/PaperMod-backup/` | 历史主题备份，未确认可删除，暂保留；不是当前配置主题 |
| `docs/` | 唯一正式发布目录，自动生成且纳入 Git |
| `public/` | Hugo 默认输出路径；旧副本已移除并加入忽略规则，避免再次提交重复构建 |
| `archive/legacy-public-assets/` | 从旧 public 保留的 15 张独有图片，不参与部署；用途未完全确认 |
| `archetypes/` | 新内容模板 |
| `data/`、`i18n/` | 数据与翻译扩展目录，保留 |
| `.claude/` | 忽略的本地工具设置，非网站源文件 |
| `MAINTENANCE.md`、`CHANGELOG.md` | 维护说明与更新日志，纳入 Git，不作为网页发布 |

旧 `docs/` 与 `public/` 均曾纳入 Git，且不是相同快照。清理前已按 SHA-256 比对图片：docs 图片均可在 static 找到同路径同内容；public 中存在 15 张 static 内没有相同内容的图片，已保留原相对路径归档。其余 public 生成文件可由源码重建，历史版本仍可通过 Git 查看。

## 内容编写

### Works

- 在 `content/posts/<slug>.md` 新建作品，在 `static/projet-<name>/` 放图片。
- 当前示例：`content/posts/yuqiao.md` 与 `static/projet-poster-yuqiao/`。
- YAML front matter 使用 `title`、`date`、`draft: false`、`cover.image`、`description`、`year`；`medium` 为可选列表。
- 封面例：`cover.image: "/projet-poster-yuqiao/cover.png"`，嵌套字段在文件中按 YAML 正确缩进。
- 双语介绍使用 `description: |` 的多行文本，法语在前、英语在后，中间保留空行；每个文本行保持相同缩进，渲染为两个段落。
- 正文图片例：`![](/projet-poster-yuqiao/5.jpg)`。建议新图片填写合适的 alt 文本。
- 日期影响 Works 列表倒序排列；未来日期和 `draft: true` 默认不会正式发布。
- Works 列表自动读取作品；首页竖排 Works 菜单则在 `layouts/index.html` 手动维护，两者不会自动同步。

### Carnet

- 文件位于 `content/carnet/`，图片放在 `static/carnet/<name>/`。
- front matter 包含 `title`、带时区的 `date`、`draft`、`tags`。
- 当前筛选标签是 `lumieres-et-ombres`、`kanji`、`carnet-de-voyage`，定义于 `layouts/carnet/list.html`。
- 普通文本段落之间保留空行，正文图片使用以 `/carnet/` 开头的 URL。

### Fragments

- `content/fragments/*.md` 用 `date` 和 `image` 指定顺序和图片；`_index.md` 用于栏目元数据。
- `layouts/fragments/list.html` 按日期倒序展示 `image` 字段，不展示条目正文。
- 当前内容引用 SVG；不要因文件名相似而把归档中的旧 JPG 自动替换回站点。

### About

- 直接维护 `content/about.md`，保留现有 `hideTitle`、`hideMeta` 设置。
- 空行用于 Markdown 分段；`<br>` 用于同段换行，现有 `&nbsp;` 和分隔线用于当前版式。
- 邮箱采用 Markdown mailto 链接；最终点击行为还受现有样式影响。

## 模板、样式与交互

- 首页 `layouts/index.html` 是独立 HTML 文档，自带 head、导航及首页交互，加载 `static/css/custom.css`，不使用内页 base。
- 内页 `layouts/_default/baseof.html` 调用主题 `head.html`、本地 `header.html` 和 `extend_footer.html`；各页面以 `define "main"` 填充正文。
- `layouts/partials/extend_head.html` 加载 Google Fonts Inter；内页主题 head 将 `assets/css/extended/custom.css` 合并到带哈希的 CSS。
- Works 使用 `layouts/posts/single.html`；列表有 `layouts/posts/list.html` 和 `section.html`。About 和 Carnet 详情使用 `layouts/_default/single.html`。
- 字体变量为 `--font-latin` 和 `--font-chinese-kai`；当前拉丁字体为 Inter，中文使用本机 KaiTi 系列回退。
- Works 介绍段落规则 `.work-desc p` 的底部间距为 `2em`，最后一段有独立清零规则。
- `layouts/partials/extend_footer.html` 实现 Lightbox 与返回顶部。图片选择器为 `.page-content img, .work-body img`，涵盖 Carnet / 普通内页与 Works 正文。
- Lightbox 支持点击打开、图片缩放、前后按钮、方向键、Escape 和点击遮罩关闭；返回顶部按钮在滚动超过 300px 时显示。
- Carnet 标签筛选脚本位于 `layouts/carnet/list.html`，只筛选当前已渲染页的条目。

## 图片规则

- 网页资源放在 `static/`，Markdown URL 不带 `static` 前缀；文件名大小写必须与磁盘一致。
- 优先使用小写 ASCII 目录名和明确的数字序号；保留已有有效路径，避免无必要重命名。
- 照片和复杂画面使用 JPG / JPEG；需透明或精确图形时使用 PNG / SVG。
- 不将 HEIC、原始设计文件、临时备份或 Finder 的 `.DS_Store` 发布到网站。
- 转换时核对方向、ICC 色彩配置和文字细节；不要重复压缩已经确认的成品。
- 当前自定义模板直接使用 static 图片，没有 Hugo 自动生成的多尺寸图；CSS 缩放不会减少下载体积。
- yuqiao 当前包含 `1.jpg`、`2.jpg`、`3.jpeg`、`4.png`、`5.jpg`、`6.jpg`、`7.jpg`、`cover.png`。

## 预览、构建与发布

在真实根目录执行，先确认分支和改动：

```sh
cd "/Users/ciana/Nutstore Files/ciana-linm-site"
git status --short --branch
git fetch origin
git rev-list --left-right --count main...origin/main
hugo version
```

若远端存在新提交，先检查并合并，不能强制推送覆盖。

本地预览写入临时目录，避免污染 docs 或重新生成项目内 public：

```sh
hugo server --bind 127.0.0.1 --port 1313 --baseURL http://localhost:1313/ --destination /tmp/ciana-site-preview --cacheDir /tmp/ciana-hugo-cache
```

访问 `http://localhost:1313/`；退出用 Ctrl+C。端口占用时先确认已有预览进程，或使用其他端口和对应 baseURL。

正式构建必须以 production 环境输出到 docs；不要在 docs 手动保存独有内容：

```sh
hugo --environment production --destination docs --cleanDestinationDir --cacheDir /tmp/ciana-hugo-cache
find docs -name .DS_Store -type f -delete
git diff --check
git diff --stat
git status --short
```

检查 CNAME、作品封面和详情、About，以及本次变更范围。以下是本次更新对应的明确暂存路径；未来按实际修改调整：

```sh
git add -- .gitignore MAINTENANCE.md CHANGELOG.md content/about.md content/posts/yuqiao.md assets/css/extended/custom.css layouts/partials/extend_footer.html static/projet-poster-yuqiao archive/legacy-public-assets docs
git diff --cached --stat
git commit -m "Publish yuqiao work and update site content"
git push origin main
gh api repos/toitoiMon/ciana-linm.com/pages/builds/latest
gh api repos/toitoiMon/ciana-linm.com/pages
```

确认 Pages 最新 build 对应目标提交且 `status` 为 `built`，再访问正式域名核对内容。仅收到 git push 成功不代表 Pages 已部署完成。

## 手动修改边界与保留项

- 日常手动修改：`content/`、`static/`、两份维护文档；调整视觉或交互时再修改 `assets/`、`layouts/`、`config.toml`。
- 自动生成：`docs/`、临时预览目录、构建缓存及 `.hugo_build.lock`。docs 需要随源码一起提交，但不要直接编辑其 HTML / CSS。
- `.gitmodules` 有 PaperMod 声明，但当前主题文件为普通跟踪文件，并非 Git 的 160000 子模块条目；此次未改变主题管理机制。
- 已清除两个失效的 Claude worktree 登记；历史分支保留，`.claude/worktrees/quizzical-faraday/.claude/settings.local.json` 仍保留。
- 本次检查的 `~/.codex/worktrees` 不存在，坚果云根目录没有第二份同名站点；不对未检查位置作全盘保证。
- Cursor / Claude 的项目历史和工具设置不是已确认可删除的网站副本，未删除。
- `themes/PaperMod-backup/`、历史 Claude 分支及 Nutstore 冲突命名分支均保留，不合并或删除未知历史。
- 已知未处理：手机端页头导航文字换行拆字；首页与内页导航和 CSS 分别维护；现有 Works 两个列表模板重复。此次不作重构。
- 已删除 `yuqiao-originals-backup`；原始设计文件由站点作者自行保留。
