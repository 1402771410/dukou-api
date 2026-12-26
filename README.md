# 渡口 DUKOU · API 集市与统一接口调用平台

[![Website](https://img.shields.io/badge/website-api.xwawl.cn-18e299?style=flat-square)](https://api.xwawl.cn/) [![Status](https://img.shields.io/badge/status-live-brightgreen?style=flat-square)](https://api.xwawl.cn/status)

**渡口 DUKOU**（渡口 API）是一个 API 集市与统一接口调用平台：发现、在线调试、订阅并调用优质 API，统一网关负责 API Key 鉴权、限流、排队与透明计费。

- 官网 / API 集市：<https://api.xwawl.cn/>
- API 接入指南：<https://api.xwawl.cn/api-guide>
- 服务状态：<https://api.xwawl.cn/status>
- 站点地图：<https://api.xwawl.cn/site-map> · <https://api.xwawl.cn/sitemap.xml>
- RSS 订阅：<https://api.xwawl.cn/feed.xml>

## 核心能力

- **API 集市**：按分类、计费方式或关键词检索已发布的 API，查看端点、参数、响应示例与健康状态。
- **在线调试**：在浏览器中直接向真实网关发起调用，查看请求与响应。
- **统一网关**：`https://api.xwawl.cn/gw/{api-slug}/...`，请求头 `Authorization: Bearer <API Key>`；公开免费 API 可匿名调用。
- **透明计费**：公开免费、登录免费、按次计费与包月套餐；调用日志与用量可查。
- **开发者接入**：数据 API（CSV/JSON）、代理 API（OpenAPI 3.0）与文件 API，版本化修订、审核与回滚。

## 已发布 API

| API | 说明 | 链接 |
|---|---|---|
| 随机一言 API | 24 个原创分句模板实时生成，组合空间超过 115 亿，支持四类筛选 | <https://api.xwawl.cn/api/random-yiyan> |
| 抖音视频照片去水印 API | 多平台视频/图集解析，返回清晰度档位、图集直链与推荐档位（纯 JSON） | <https://api.xwawl.cn/api/api-0e74615b> |

## 调用示例

```bash
curl "https://api.xwawl.cn/gw/random-yiyan/api/v1/quotes/random" \
  -H "Authorization: Bearer dk_live_你的完整Key"
```

## 关键词

渡口 · 渡口 API · 渡口 DUKOU · DUKOU API · API 集市 · 免费 API · API 在线调试 · API 网关 · 接口调用 · 随机一言 API · 抖音视频去水印 API
