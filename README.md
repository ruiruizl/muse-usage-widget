# Muse 用量数据

小组件可通过 HTTP GET 读取 [JSON 数据源](https://raw.githubusercontent.com/ruiruizl/muse-usage-widget/main/data/muse_usage.json)。本仓库只存放数据。刷新时间以 `updated_at` 为准。

| 字段 | 含义 |
| --- | --- |
| `plan` | 套餐 |
| `percent_used` | 已用百分比 |
| `resets_at` | 重置时间 |
| `additional_tokens` | 额外额度 |

[查看 Muse 网关](https://github.com/ruiruizl/muse-go-gw)
