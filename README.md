# 范卓轩 · 个人主页

纯静态网站，不需要构建，放到 GitHub Pages 就能访问。英文版是默认首页，中文版在 `/zh/`。

- 英文：<https://funskii55.github.io/>
- 中文：<https://funskii55.github.io/zh/>

## 文件结构

```text
index.html          英文主页（默认）
zh/index.html       中文主页
404.html            找不到页面时显示
assets/site.css     两个语言共用的样式（布局参考 academicpages，字体参考 Minimal Light）
assets/site.js      滚动时高亮顶部导航的当前板块；项目短视频滚到屏幕上才播放
assets/*.jpg|png    头像、论文配图、专利缩略图、项目图片、FUNSKII 标志
assets/*-render.webp 产品卡片用的透明背景渲染图（放在深色底上，和 funskii.com 一致）
assets/partner-*     「合作高校与企业」滑动条里的校徽和企业标志
assets/*.mp4        项目卡片里的短视频（静音循环，约 12 秒、3–4 MB），每个配一张同名 -poster.jpg 封面
.nojekyll           让 GitHub 原样发布，不经过 Jekyll 处理
```

## 怎么改

- **改文字**：直接编辑 `index.html`（英文）和 `zh/index.html`（中文）。**两份要一起改**，否则中英文内容会不一致。
- **加一条动态**：在 `<ul class="news">` 最上面复制一行 `<li>…</li>`。
- **加一篇论文**：复制一个 `<article class="pub">…</article>`，换掉图片、标题、作者、简介。论文发表后，把「coming soon」改成 PDF / Code 链接。
- **加一个项目**：复制一个 `<article class="card">…</article>`。图片最好是横图，会裁成 16:10。想放视频就照可微物理（diffphys）那张卡片写 `<video class="clip" …>`，视频尽量控制在 5 MB 以内（Mac 上可以用 `avconvert -p Preset640x480 --start 秒 --duration 秒` 截一段）。
- **加一个合作单位**：在 `index.html` 和 `zh/index.html` 的 `<div class="partners">` 里挑一排加（上排 `<div class="track right">` 从左往右，下排 `<div class="track">` 从右往左）。这一排的两组 `<div class="set">` 都要加同一个 `<div class="org">…</div>`（第二组用来无缝循环）；两排长度尽量接近，滚动速度才一致，加得多了就把 `site.css` 里 `marquee 38s` 调大，`<ul class="sr-only">` 里也加上名字。校徽用 `class="emblem"`（圆形），文字标志用 `class="wordmark"`（白色长条）。
- **换头像**：替换 `assets/avatar.jpg`（正方形或接近正方形最好）。
- **改配色或字体**：只改 `assets/site.css` 顶部的颜色变量和 `body` 的 `font`，两个语言会一起变。
- **改了 `site.css` 或 `site.js` 之后**：把两个页面里 `site.css?v=…` 和 `site.js?v=…` 的版本号改成新的（比如当天日期）。GitHub Pages 让浏览器把这两个文件缓存 10 分钟，不改版本号的话，访客可能拿到新页面配旧样式，排版会乱。

页面不走任何 CDN，国内访问不会因为加载 Google 字体而卡住。只有「合作高校与企业」滑动条里的单位名称用霞鹜文楷（LXGW WenKai，OFL 开源许可，许可证在 `assets/lxgw-wenkai-OFL.txt`），字体文件只含这些名称用到的字，约 16 KB。

### 加了新的合作单位以后

新单位名称里如果有字体里没有的字，那几个字会用系统楷体显示。补字的方法：下载完整字体，按现有的单位名称重新裁剪，覆盖 `assets/lxgw-wenkai-partners.woff2`，再把 `site.css` 里 `woff2?v=` 的版本号加一。

```bash
python3 -m venv /tmp/fontenv && /tmp/fontenv/bin/pip install fonttools brotli
gh release download v1.530 -R lxgw/LxgwWenKai -p 'LXGWWenKai-Medium.ttf' -D /tmp/lxgw
grep -h -o '<div class="org"><img [^>]*><span>[^<]*' index.html zh/index.html | sed 's/.*<span>//' > /tmp/lxgw/names.txt
/tmp/fontenv/bin/pyftsubset /tmp/lxgw/LXGWWenKai-Medium.ttf --text-file=/tmp/lxgw/names.txt --flavor=woff2 --layout-features='*' --no-hinting --desubroutinize --output-file=assets/lxgw-wenkai-partners.woff2
```

## 本地预览

在本目录运行下面的命令，然后用浏览器打开 <http://localhost:8000>：

```bash
python3 -m http.server 8000
```

## 部署到 GitHub Pages

第一次部署（仓库名必须是 `FUNSKII55.github.io`，并且要设为 Public）：

```bash
git init -b main
git add .
git commit -m "Personal homepage"
gh repo create FUNSKII55.github.io --public --source=. --push
```

推送后约 1–2 分钟，打开 <https://funskii55.github.io> 即可。如果没有自动开启 Pages，到仓库 **Settings → Pages**，Source 选 *Deploy from a branch*，分支 `main`，目录 `/ (root)`。

以后每次修改：

```bash
git add . && git commit -m "Update homepage" && git push
```
