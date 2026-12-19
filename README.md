# 老角Hot 公开数据仓

供老角小程序通过 jsDelivr CDN 读取老角Hot 的公开数据（只读数据仓，由本机定时同步自动提交）。

CDN 基地址：

```
https://cdn.jsdelivr.net/gh/botfua111/laojiao-hot-data@main/
```

## 文件与更新频率

| 文件 | 内容 | 更新节奏 |
|---|---|---|
| `data/manifest.json` | 数据清单：各数据集路径、更新时间、条数 | 随其他文件更新 |
| `data/selected.json` | 最近 3 天精选列表 | 每 15 分钟 |
| `data/hot.json` | 当前热点榜（Top 10） | 每 15 分钟 |
| `data/reports/daily/index.json` | 最近 7 天日报索引 | 每天 07:00 |
| `data/reports/daily/<YYYY-MM-DD>.json` | 单期日报全文（保留最近 7 期） | 每天 07:00 |
| `data/reports/weekly/index.json` | 最近 7 周周报索引 | 每周一 07:00 |
| `data/reports/weekly/<YYYY-Www>.json` | 单期周报全文（保留最近 7 期） | 每周一 07:00 |
| `data/reports/monthly/index.json` | 最近 7 个月月报索引 | 每月 1 号 07:00 |
| `data/reports/monthly/<YYYY-MM>.json` | 单期月报全文（保留最近 7 期） | 每月 1 号 07:00 |

时间均为北京时间。数据内容没有变化时不会产生新的提交。

## JSON 结构

所有文件都带 `schemaVersion: 1` 和 `syncedAt`（本次同步入库时间，UTC ISO 8601）。

### `data/selected.json`

```json
{
  "schemaVersion": 1,
  "windowDays": 3,
  "count": 83,
  "items": [
    {
      "id": "…",
      "title": "…",
      "originalTitle": "…",
      "summary": "…",
      "source": { "name": "…" },
      "links": { "laojiao-hot": "…", "original": "…" },
      "publishedAt": "…",
      "discoveredAt": "…",
      "category": "ai-models",
      "score": 87,
      "selected": true,
      "reason": "…",
      "attribution": { "name": "老角Hot", "url": "…" }
    }
  ],
  "syncedAt": "…"
}
```

字段与老角Hot 公开 API `/api/v1/items?mode=selected` 一致。

### `data/hot.json`

```json
{
  "schemaVersion": 1,
  "count": 10,
  "items": [
    {
      "rank": 1,
      "id": "…",
      "storyPublicId": "…",
      "title": "…",
      "source": { "name": "…" },
      "links": { "laojiao-hot": "…", "original": "…", "story": "…" },
      "sourceCount": 4,
      "signalCount": 0,
      "participantCount": 4,
      "sourceNames": ["…"],
      "latestAt": "…"
    }
  ],
  "syncedAt": "…"
}
```

字段与老角Hot 公开 API `/api/v1/hot-topics` 一致（当前热点榜）。

### 报告索引与单期

索引（`data/reports/<kind>/index.json`）：

```json
{
  "schemaVersion": 1,
  "kind": "daily",
  "count": 7,
  "items": [
    {
      "date": "2026-12-19",
      "generatedAt": "…",
      "leadTitle": "…",
      "leadParagraph": "…",
      "links": { "laojiao-hot": "…" },
      "attribution": { "name": "老角Hot", "url": "…" },
      "file": "data/reports/daily/2026-12-19.json"
    }
  ],
  "syncedAt": "…"
}
```

- `daily` 的键是 `date`（`YYYY-MM-DD`），`weekly` 是 `week`（`YYYY-Www`），`monthly` 是 `month`（`YYYY-MM`）。
- 单期文件：`{ "schemaVersion": 1, "report": { …公开 API 单期返回的 report 对象… }, "syncedAt": "…" }`。
- 暂无月报时 `monthly/index.json` 的 `count` 为 0、`items` 为空数组。

## 缓存说明

jsDelivr 对同一 URL 有缓存。每次同步结束后（无论数据是否有变化），都会调用 `purge.jsdelivr.net` 刷新本次数据集全部文件与 `data/manifest.json` 的 CDN 缓存（被限流会自动重试）。小程序端读取时也可在 URL 后附加时间戳查询参数（如 `?t=…`）进一步避免命中旧缓存；`data/manifest.json` 里的 `datasets.*.syncedAt` 可用于判断数据新鲜度。

## 同步机制（本机运维）

脚本：`LaojiaoGO/scripts/hot-data-sync.mjs`（WSL 侧 `~/projects/LaojiaoGO/scripts/hot-data-sync.mjs`）

```bash
node scripts/hot-data-sync.mjs <selected|hot|daily|weekly|monthly|init>
```

- 数据来源：老角Hot 公开 API `http://127.0.0.1:3001`
- 写入方式：本机克隆 `~/.local/share/laojiao-hot-data`，先重置到远端 `main`，生成文件，仅在有变化时提交并推送；推送后清理 jsDelivr 缓存
- 鉴权：deploy key `~/.ssh/laojiao_hot_data_deploy`（仅此仓可写）
- 定时：WSL systemd user timers `laojiao-hot-data-{selected,hot,daily,weekly,monthly}.timer`
