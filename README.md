# zijren-announcements

梓人 AI 客户端公告栏专用公开仓。客户端通过后端代理匿名拉取本仓 `announcements.json`，**不含源码、不含任何凭据**。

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

## 提交规则

- 每次发布新公告，`revision` 在上一条基础上 **+1**，不得回退或复用。
- 正文一期用纯文本，不要内嵌 HTML / 外链图片 / 脚本（弹层为高权限上下文，防 XSS）。
- 本仓只放公告文本，禁止写入 Key、Token、内网地址、客户信息。
- 拉取失败、超时或 JSON 不合法时，客户端保留上次成功缓存；无缓存则隐藏公告按钮，不弹窗报错。
