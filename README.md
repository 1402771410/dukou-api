# 渡口 DUKOU · API 集市与统一接口调用平台

> 让好接口，有桥可渡。线上站点：<https://api.xwawl.cn>

渡口 DUKOU 是面向开发者与 API 提供方的 API 集市和统一网关：发现接口、在线调试、订阅并调用优质 API。平台统一处理 API Key 鉴权、限流、排队、计费与调用日志。当前已发布 **34 个公开免费 API 工具**，全部可匿名调用并支持在线调试。

## 核心入口

| 入口 | 链接 | 说明 |
|---|---|---|
| API 集市首页 | <https://api.xwawl.cn/> | 搜索、筛选、在线调试与真实网关调用 |
| API 工具大全 | <https://api.xwawl.cn/tools> | 按分类汇总全部 34 个已发布 API 工具 |
| 热门搜索专题 | <https://api.xwawl.cn/hot> | 热点搜索词对应的 API 工具与站内搜索入口 |
| API 接入指南 | <https://api.xwawl.cn/api-guide> | 获取 API Key、网关调用、计费与错误处理 |
| 服务状态 | <https://api.xwawl.cn/status> | 各服务组件运行状态与事件公告 |
| 站点地图 | <https://api.xwawl.cn/site-map> · <https://api.xwawl.cn/sitemap.xml> | HTML 与 XML 站点地图 |
| RSS 订阅 | <https://api.xwawl.cn/feed.xml> | 最新 API 与接入指南 |
| 面向 AI 的站点说明 | <https://api.xwawl.cn/llms.txt> · <https://api.xwawl.cn/llms-full.txt> | llms.txt 与完整 API 参考 |

## 已发布 API 工具

### 生活服务 API 工具（4 个）

分类页：<https://api.xwawl.cn/category/life>

- [抖音视频照片去水印](https://api.xwawl.cn/api/douyin-media-parser) — 多平台视频/图集解析，返回清晰度档位、图集直链与推荐档位（纯 JSON）
- [社交公开资料查询 API](https://api.xwawl.cn/api/social-profile) — 只读查询 QQ、抖音、微博、哔哩哔哩的公开头像、昵称、简介与公开统计字段；只保留已实测可查询的公开平台。
- [趣味运势与心理自评](https://api.xwawl.cn/api/fortune-api) — 星座运势、生肖趣谈、塔罗抽牌与原创压力自评，全部仅供娱乐。
- [快递单号承运商规则识别](https://api.xwawl.cn/api/express-parse-api) — 离线规则识别顺丰、圆通、京东、EMS 及纯数字快递单号的候选承运商。

### 文本处理 API 工具（4 个）

分类页：<https://api.xwawl.cn/category/text>

- [随机一言](https://api.xwawl.cn/api/random-yiyan) — 用 24 个原创分句模板实时生成随机一言，组合空间超过 115 亿，支持四类筛选，可选回退 72 条精选数据。
- [文本工具箱](https://api.xwawl.cn/api/text-tools-api) — JSON/YAML/CSV 互转、Markdown 安全渲染、正则测试、diff、统计、敏感词、去重、SimHash、全半角转换。
- [中华语料库](https://api.xwawl.cn/api/chinese-corpus-api) — 随机抽取与检索成语、古诗词、歇后语、谜语、对联、字典条目和原创文案。
- [拼音与汉字工具](https://api.xwawl.cn/api/pinyin-api) — 汉字转拼音（tone/tone3/plain/first_letter，多音字可选）、简繁转换、单字笔画与部首查询。

### 其他 API 工具（8 个）

分类页：<https://api.xwawl.cn/category/other>

- [图片处理工具箱](https://api.xwawl.cn/api/image-tools-api) — 本地图片水印、圆角、旋转、EXIF、主色、ASCII 字符画与九宫格工具集
- [海报生成微接口](https://api.xwawl.cn/api/poster-api) — 本地生成二维码海报、引言卡片与大字表情包，返回 PNG Base64 JSON
- [PDF 工具微接口](https://api.xwawl.cn/api/pdf-tools-api) — PDF 合并、拆分、压缩、水印、图片合成/渲染与 PDF 信息查询。
- [网页截图与 OG 图微接口](https://api.xwawl.cn/api/web-screenshot-api) — 公开网页/HTML 截图（严格 SSRF 防护）与 1200×630 OG 分享图生成。
- [程序化头像、壁纸与占位图](https://api.xwawl.cn/api/random-avatar-api) — 根据种子确定性生成 identicon、几何或首字母头像，以及 SVG/PNG 壁纸和占位图。
- [虚构数据与占位图](https://api.xwawl.cn/api/fake-data-api) — Faker 生成虚构人物资料（zh_CN/en_US）与自包含 SVG 占位图；全部为虚构或程序生成的数据。
- [图片压缩微接口](https://api.xwawl.cn/api/image-compress-api) — 本地压缩 JPG/PNG/WebP/AVIF 图片，可等比例限宽高并返回 Base64
- [二维码与条形码识别](https://api.xwawl.cn/api/code-recognition-api) — 上传单张 PNG/JPEG/WebP/BMP/GIF，离线识别其中的二维码与常见条形码，支持一图多码。

### 开发者工具 API 工具（9 个）

分类页：<https://api.xwawl.cn/category/devtools>

- [编码、哈希与密码学工具箱](https://api.xwawl.cn/api/codec-toolbox-api) — 离线编解码、哈希/HMAC、JWT HS256、AES-256-GCM、RSA-OAEP 与 RSA-PSS。
- [安全随机数与雪花 ID 生成](https://api.xwawl.cn/api/random-generator-api) — 本地生成 UUIDv4/v7、强密码、随机字符串、随机颜色与 64 位雪花 ID，结果不落盘。
- [单位、进制与金额大写工具](https://api.xwawl.cn/api/unit-convert-api) — 离线单位换算、进制转换、人民币大写、罗马数字转换与支持单位目录。
- [二维码生成与内容解析](https://api.xwawl.cn/api/qr-code-api) — 本地生成 PNG/SVG 二维码，离线解析 URL、Wi-Fi、邮件、电话、坐标与 vCard 内容。
- [颜色转换、对比度与调色板](https://api.xwawl.cn/api/color-tools-api) — 颜色格式转换、WCAG 对比度、可复现配色方案与随机颜色。
- [图形验证码生成与一次性校验](https://api.xwawl.cn/api/captcha-api) — 生成去混淆字母的图形验证码 PNG，提供一次性、可过期、限次数的服务端校验。
- [User-Agent 解析与请求信息检查](https://api.xwawl.cn/api/ua-parser-api) — 本地 User-Agent 解析、机器人启发式标记与白名单请求头检查。
- [短链接生成、点击统计与二维码](https://api.xwawl.cn/api/shortlink-api) — 生成可过期短链，统计累计与近 30 天点击并输出二维码 PNG；附本地 /r/{code} 跳转。
- [一维条形码生成](https://api.xwawl.cn/api/barcode-api) — 本地生成 Code128、Code39、EAN-13、EAN-8、UPC-A 一维条形码，输出 PNG/SVG 的 Base64。

### 数据洞察 API 工具（6 个）

分类页：<https://api.xwawl.cn/category/data-insights>

- [中国行政区划与话区查询](https://api.xwawl.cn/api/china-region-api) — 离线查询中国行政区划、城市级邮编区号与省级车牌简称。
- [精准金融与健康计算](https://api.xwawl.cn/api/finance-calc-api) — Decimal 精确贷款摊销、BMI/体脂、月度个税估算与比例尺换算，仅供估算。
- [IPv4 归属地查询](https://api.xwawl.cn/api/ip-geo-api) — 离线查询 IPv4 的国家、省/州、城市、ISP 与国家代码近似归属。
- [银行卡 BIN 离线识别](https://api.xwawl.cn/api/bankcard-bin-api) — 离线执行银行卡 Luhn 校验，按 BIN 最长前缀匹配发卡行、卡种与参考长度并脱敏返回。
- [手机号段归属地查询](https://api.xwawl.cn/api/phone-geo-api) — 离线查询中国大陆手机号的号段归属、运营商、城市邮编与区号，返回脱敏号码。
- [身份证号离线解析](https://api.xwawl.cn/api/idcard-parse-api) — 离线校验并解析 18 位身份证号的校验位、出生日期、年龄、性别与地区，返回脱敏号。

### 日历假期 API 工具（3 个）

分类页：<https://api.xwawl.cn/category/calendar>

- [节假日与天文时间工具](https://api.xwawl.cn/api/holiday-tools-api) — 2025–2027 官方节假日与调休、工作日统计、世界时钟及日出日落。
- [时间换算与 Cron 推算](https://api.xwawl.cn/api/time-tools-api) — 本地查询时区时间、转换 Unix/ISO8601、计算时间差，并推算 5 段 cron 的下一次触发时刻。
- [农历日历与八字排盘](https://api.xwawl.cn/api/lunar-calendar-api) — 查询农历、干支、生肖、节气、节日与宜忌，生成月历并进行传统八字排盘。

## 快速调用

公开免费接口可匿名调用；登录免费与付费接口需要 API Key（请求头 `Authorization: Bearer <API Key>` 或 `X-API-Key`）。网关前缀为 `/gw/{api-slug}`：

```bash
curl "https://api.xwawl.cn/gw/random-yiyan/api/v1/quotes/random"
```

更多参数、端点、响应示例与计费说明见各工具详情页与 <https://api.xwawl.cn/api-guide>。

## 文档与 SEO 基础设施

- `robots.txt`：<https://api.xwawl.cn/robots.txt>（声明 sitemap，屏蔽控制台与内部接口）
- `sitemap.xml`：<https://api.xwawl.cn/sitemap.xml>（首页、工具大全、热门搜索、6 个分类页、34 个 API 详情页、接入指南、服务状态、站点地图，共 46 个 URL）
- `feed.xml`：<https://api.xwawl.cn/feed.xml>（RSS 2.0）
- `opensearch.xml`：<https://api.xwawl.cn/opensearch.xml>（浏览器站内搜索描述）
- 结构化数据：WebSite + SearchAction、Organization、WebPage、ItemList、CollectionPage、SoftwareApplication + Offer、FAQPage、BreadcrumbList、TechArticle

---

更新日期：2026-12-30
