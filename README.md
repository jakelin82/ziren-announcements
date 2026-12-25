# ziren-announcements

梓人 AI 客户端公告栏专用**公开仓**。客户端通过后端代理匿名拉取本仓 `announcements.json`，**不含源码、不含任何凭据**。

## 仓库定位

- 面向梓人 AI 桌面 / 客户端的公告与版本提示下发入口。
- 只承载公告文本与版本匹配条件，不存放产品源码、二进制、密钥、Token、内网地址或客户信息。
- 结构稳定、字段契约简单，便于客户端长期低版本兼容。

## 目录结构

| 路径 | 说明 |
|---|---|
| `announcements.json` | 运行时公告数据，客户端直接拉取的唯一入口 |
| `examples/announcement-sample.json` | 完整公告样例，供接入与联调参考 |
| `LICENSE` | 开源许可证（MIT） |
| `README.md` | 本说明 |

## 拉取地址

`https://raw.githubusercontent.com/jakelin82/ziren-announcements/main/announcements.json`

## 字段契约

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `revision` | 整数 ≥0 | 是 | 单调递增，前端已读标记与变更判定；无公告填 `0` |
| `announcement` | object \| null | 是 | `null` 表示无公告，客户端隐藏公告按钮 |
| `announcement.id` | string | 建议 | 公告唯一 id，便于运维与日志 |
| `announcement.title` | string | 是 | 公告标题 |
| `announcement.body` | string | 是 | 正文，一期按纯文本显示（分段用空行、条目用 `•`） |
| `announcement.publishedAt` | ISO 8601 string | 是 | 发布时间，`Date.parse` 必须有效 |
| `announcement.minVersion` | string | 否 | 最低适用客户端版本（如 `"1.6.0"`），低于不显示 |
| `announcement.maxVersion` | string | 否 | 最高适用版本（含），高于不显示 |
| `announcement.channel` | string | 否 | `"stable"` / `"nucleus"`，与客户端发行通道匹配 |
| `announcement.url` | string | 否 | 查看详情链接（二期可加） |

## 一条公告示例

```json
{
  "revision": 1,
  "announcement": {
    "id": "20261224-ziren-1",
    "title": "梓人 1.6.1 版本更新公告",
    "body": "各位工程师、合作伙伴大家好：\n\n本次更新……\n\n• 公告栏改为从 GitHub 拉取，更新后客户端自动显示。",
    "publishedAt": "2026-12-24T08:00:00+08:00",
    "minVersion": "1.6.0",
    "channel": "stable"
  }
}
```

完整样例另见 [`examples/announcement-sample.json`](./examples/announcement-sample.json)。

## 维护与发布流程

1. 准备公告正文（一期纯文本，分段空行、条目用 `•`）。
2. 在上一条 `revision` 基础上 **+1**，不得回退或复用。
3. 更新 `announcements.json`，提交到 `main`。
4. 发布后核对 raw 地址可匿名访问、JSON 合法。

## 备份与镜像

- GitHub 主源：`jakelin82/ziren-announcements`。
- Gitee 异地镜像：`mayzihome/ziren-announcements`，由主源单向一比一同步，仅在主源更新后复制，不在镜像侧单独加料。
- GitHub 不可达时，后端 / 代理可改从 Gitee 镜像拉取兜底。

## 安全边界

- 正文一期用纯文本，不要内嵌 HTML / 外链图片 / 脚本（弹层为高权限上下文，防 XSS）。
- 本仓只放公告文本，禁止写入 Key、Token、内网地址、客户信息。
- 拉取失败、超时或 JSON 不合法时，客户端保留上次成功缓存；无缓存则隐藏公告按钮，不弹窗报错。

## 许可证

本仓内容以 MIT 许可证发布，详见 [LICENSE](./LICENSE)。
