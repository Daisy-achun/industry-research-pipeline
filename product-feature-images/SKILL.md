---
name: product-feature-images
description: "为产品研究报告搜集核心功能的说明图片：按功能点建图单，多源找图（官网/应用商店/Product Hunt/媒体评测/Wayback），下载预检、真伪定级、命名入库并生成 manifest，最终供飞书文档配图使用。用户要“给产品配功能图 / 找功能截图 / 产品体验图片”时使用。"
---

# 产品核心功能图片搜索

目标：给报告里**每个核心功能配一张对得上的产品界面截图**（每款产品按功能条数，通常 3–6 张），让没用过的小白看图 + 文字就能理解功能怎么用、效果如何。全部存本地副本并留出处，最终插进飞书文档（配合 feishu-report-layout skill）。某个功能确实找不到对应界面时如实标注缺图，不拿无关图充数。没有现成开源 skill 能做这件事，本 skill 是多源流水线；发现层可用系统 skill `image-search`（只返回 URL，不下载不校验）。

## 流水线

### A. 先建图单
从报告大纲的核心功能分点生成图单：每个功能点一行——产品 / 功能点 / 期望画面 / 中英关键词各一。没有图单不许先漫无目的搜图。

### B. 多源找图（按级降级，命中对得上功能点的图即停）
1. **官网 / 官方博客 / press kit**：正文图与 og:image（可直抓页面或用 Microlink API 取元数据）。注意 og:image 常是品牌横幅，不一定是功能界面，逐张看。
2. **应用商店**（有移动 App 才有）：苹果走 iTunes Search/Lookup API（免 key，取 `screenshotUrls`，mzstatic 直链末段尺寸参数可换高分辨率档，换后必须预检）；安卓走 google-play-scraper 取 `screenshots`。
3. **Product Hunt 图库**：API v2 查 post 的 media（需 developer token，免费、不过期；没有 token 时先跳过这一级，不要为它卡住全流程）。
4. **截图库（Lazyweb / Mobbin）**：只作定位与交叉验证（确认功能界面长什么样、核对其他来源真伪），默认不直接入稿；入稿前必须核对当前套餐条款是否允许再发布。
5. **媒体评测 / 发布会图**：搜评测文取正文配图，图注强制署名（媒体名 + 文章链接）；不用带水印图，不整组搬运同一篇文章的全部配图。
6. **Wayback Machine**：CDX/Availability API 找存档页与图（`web.archive.org/web/<时间戳>im_/<原图URL>` 取原图），用于旧版界面、已下线功能。
7. **通用图搜兜底**：image-search 按 §查询模板发现候选，必须保留 `page_url` 溯源。

### C. 下载与预检（复用 image-search skill 的预检规范）
带跨源 Referer 的 curl 预检：只收 2xx、content-type 与文件 magic 均为图片；拒绝防盗链、过期签名、带水印、尺寸不达标的 URL。签名 URL（如 Lazyweb 365 天）命中后立刻下载本地副本，不许只存链接。格式 PNG/JPEG 优先，WEBP 可收，HEIC 转 JPEG，避开 AVIF。

### D. 校验定级（核心关卡）
逐张定级并写入 manifest，四级：`实测/评测截图`、`官方功能图`、`商店宣传图`、`官网渲染图`。
- 真截图信号：系统状态栏/浏览器 chrome、真实数据、原生控件、轻微不完美。
- 营销合成信号（降级为宣传图）：设备框 + 大字卖点 + 渐变背景、示意文案、多界面拼贴。
- 渲染/AI 图信号：图标畸变、文字乱码、结构与官方图对不上 → 弃用。
- 功能对应校验：图里必须真的出现图单上的功能点，对不上回 B 换源。
- **宣传图不冒充实测图**，图注按定级如实写来源。

### E. 分辨率门槛
桌面/Web 图宽 ≥1200px（优选 ≥1600px）；手机图宽 ≥750px；场景照片 ≥1200px。不达标：先换更高尺寸档 → 换源 → 实在沒有标 `低清-已尽力`，不用 AI 放大图冒充原图。单张 ≤5MB，超了转 JPEG 质量 85，不裁切界面内容。

### F. 命名、存放、manifest
- 存放：报告目录下 `images/<product-slug>/`。
- 命名：`<product-slug>__<feature-slug>__<source-tag>__<YYYYMMDD>.<ext>`；source-tag 取值：official、official-blog、appstore、gplay、producthunt、mobbin、lazyweb、media-<媒体名>、x-official、wayback、websearch。
- 同目录 `images-manifest.csv`，每图一行，字段必填：文件名 | 产品 | 功能点 | 定级 | 源图URL | 来源页URL | 来源名 | 抓取日期 | 分辨率 | 图注文案 | 版权备注。缺字段不入稿。manifest 同时是飞书文档图注的数据源。

## 查询模板

```text
"{P}" {F} screenshot
"{P}" {F} interface UI
"{P}" {功能点中文} 截图 界面
site:{官网域名} {F}
site:producthunt.com "{P}"
"{P}" review hands-on {F} screenshots
```

## 硬规则
- 每张入稿图必须有来源与抓取日期（manifest 强制），无出处不入稿。
- 入飞书一律用本地副本，不外链 CDN 图。
- 社区 mobbin-cli（会话 cookie 批量下载，ToS 灰色）禁止接入。
- 待用户决策项（不要自作主张开）：注册 Product Hunt developer token、试用 Lazyweb 免费层、Mobbin 付费套餐——先用免费的 1/2/5/6 级跑通，缺口汇总后再问用户。
