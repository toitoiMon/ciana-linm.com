# 更新日志

## 2026-12-09

### 内容与关键变更

- 新增 `content/posts/yuqiao.md`：The Spatio-Temporal Conception of Sinograms，法语介绍在前、英语在后，以两个独立段落显示。
- 新增 `static/projet-poster-yuqiao/`：封面与七张正文图片。5–7.heic 已转换为 JPG，保留 1920×1080 尺寸和 Display P3 配置；1.jpg、2.jpg 已在保留原分辨率下优化。本轮整理未再次压缩图片。
- `assets/css/extended/custom.css`：`.work-desc p` 的 margin 从 `0 0 10px 0` 改为 `0 0 2em 0`。
- `layouts/partials/extend_footer.html`：Lightbox 选择器由 `.page-content img` 扩展为 `.page-content img, .work-body img`。
- `content/about.md`：更新邮箱链接，增加精简教育与获奖经历。
- 整理阶段仅清除 About 文件末尾多余空行，未修改已确认的文案或版式。
- 新增 `MAINTENANCE.md` 与本日志，记录实际维护入口和发布方式。

### 清理与保留

- 确认真实根目录为 `/Users/ciana/Nutstore Files/ciana-linm-site`；坚果云中的站点路径是符号链接，不是副本。
- GitHub Pages API 确认部署来源为 `main:/docs`；docs 是发布产物，不是维护文档目录。
- 比对旧 docs、public 与 static 的图片内容后，移除旧 public 构建副本，并在 `.gitignore` 忽略后续 public 输出；原有提交历史保留。
- public 中源目录没有相同内容的 15 张图片，经 SHA-256 校验后归档到 `archive/legacy-public-assets/`：`carnet/kanji-611/06.jpg`、`6.jpg` 及 `fragments/glyph-001.jpg` 至 `glyph-013.jpg`。用途未完全确认，不部署、不丢弃。
- 删除 static 根目录及 static/carnet 下空的「未命名文件夹」「未命名文件夹 2」；public 下对应空目录随旧构建目录删除。
- 按作者要求删除网站外的 `/Users/ciana/Nutstore Files/yuqiao-originals-backup`。
- 清除两个失效的 Git worktree 登记，不删除关联分支或提交。残余工具设置、历史分支及 `themes/PaperMod-backup/` 暂保留。
- 检查位置未发现另一份 Codex worktree；`~/.codex/worktrees` 不存在。不删除编辑器项目历史或未经确认的目录。

### 构建与发布

- 使用 Hugo v0.157.0+extended+withdeploy，执行 production 构建到 docs，44 个页面、4 个 aliases；构建通过。
- 正式站点来源：`https://github.com/toitoiMon/ciana-linm.com` 的 main 分支 docs 目录。
- 发布提交：`429d93b96852f8f5d025328d1b863acae64b599f`，标题为 `Publish yuqiao work, update About and clean site maintenance structure`，已成功 push 到 `origin/main`。
- GitHub Pages API 返回该提交 `status: built`、无错误；完成时间为 2026-12-09 17:21（Asia/Shanghai，API 为 09:21 UTC）。
- 正式详情页 `https://ciana-linm.com/posts/yuqiao/` 返回 HTTP 200，已确认标题、法语、英语及扩展后的 Lightbox 选择器存在。
- 本结果在部署成功后以独立文档提交补记，避免在发布前预写成功状态；该补记不改变 docs 发布产物。
- 源文件空白检查通过；完整检查仅报告 Hugo 生成 HTML 中的尾部空格，未手工修改自动生成文件。

### 暂未处理

- 移动端导航文字换行拆字。
- 首页独立模板与内页分别维护导航和 CSS，Works 两个列表模板仍重复。
- 历史归档图片、主题备份及工具设置的长期用途尚待确认。
- 本轮不重新设计页面、不改变既有部署机制、不进行额外重构。

### 移动端适配与首页调整

- 移动端导航改为两行布局，解决文字拆行问题。
- 移动端 Works 直接进入作品列表，桌面端保留竖排目录。
- 竖排目录新增「十：汉字的时空观」，保留原有排版参数。
- 首页三个 SVG 字形增加对应作品链接。
- 移动端字形采用纵向排列，容器宽度为 34%，间距为 3vh，保留原始视觉比例。
- 首页最小高度采用 100svh，调整页脚留白。
- 清理不再使用的历史图片归档。
- 电脑及 iPhone 局域网预览检查通过。
