# smartdns-rules

把 [flyzstu/sing-box-rules](https://github.com/flyzstu/sing-box-rules) 的 geosite
（sing-box rule-set JSON）转成 [smartdns](https://github.com/pymumu/smartdns) 的
`domain-set` 纯文本列表，供路由器做 DNS 分流（国内直连 / 境外经代理解析）。

每日由 GitHub Actions 定时构建并发布。

## 产物

| 文件 | 内容 |
|---|---|
| `cn.lst` | 国内域名（来自 `geosite-cn` + `geosite-tld-cn`），一行一域名 |
| `not-cn.lst` | 非国内域名（来自 `geosite-geolocation-!cn` + 手动补充 `manual-not-cn.txt`） |
| `apple.lst` | Apple 服务域名（来自 `geosite-apple`，1665 个），供 smartdns 以 domestic 组解析（高优先级，和 cn.lst 相同策略） |
| `google-cn.lst` | 可直连的 Google 服务域名（来自 `geosite-google-cn`，112 个），domestic 组解析，紧跟 apple.lst |
| `domestic.lst` | **推荐消费的合并国内列表** = `apple ∪ google-cn ∪ cn` 去重排序（union 后 11 万+；gateway smartdns 用单条规则加载它，替代 apple/google-cn/cn 三条） |
| `geosite-category-ads-all.lst` | 全网广告拦截域名（来自 `geosite-category-ads-all`） |
| `regex-*.txt` | 源里的 `domain_regex`（仅归档；smartdns 不支持正则域匹配，未纳入 `.lst`） |
| `manifest.json` | 行数、sha256、来源、构建时间 |
| `*.lst.sha256` | 校验和 |

## 获取

- 分支（滚动）：
  - `https://raw.githubusercontent.com/wx2020/smartdns-rules/data/cn.lst`
  - `https://raw.githubusercontent.com/wx2020/smartdns-rules/data/domestic.lst`（apple+google-cn+cn 合并，推荐）
  - `https://raw.githubusercontent.com/wx2020/smartdns-rules/data/not-cn.lst`
  - `https://raw.githubusercontent.com/wx2020/smartdns-rules/data/geosite-category-ads-all.lst`
- Release（最新）：
  - `https://github.com/wx2020/smartdns-rules/releases/latest/download/cn.lst`
  - `https://github.com/wx2020/smartdns-rules/releases/latest/download/geosite-category-ads-all.lst`

## 转换规则

- 取 rule-set 的 `domain` 与 `domain_suffix`：`domain_suffix` 去掉前导点，
  统一作为 smartdns 后缀匹配行（smartdns 采用域名后缀匹配）。
- 归一化：小写、去空白、丢弃含 `*()^$[]?\+|` 等非法字符的条目；保留 punycode。
- 去重 + 排序，输出确定性（内容不变则无差异）。
- `domain_regex` 无法用纯文本表达 → 单独存 `regex-*.txt`，不计入 `.lst`。

## 手动补充规则

上游 geosite 里缺失、但需要纳入分流的域名，维护在 `main` 分支的独立列表
里，不直接改 `data` 分支的 `.lst`（会被每日 CI 覆盖）：

| 文件 | 合并到 | 当前条目 |
|---|---|---|
| `manual-not-cn.txt` | `not-cn.lst` | `maven.org`（覆盖 `*.maven.org`） |

- 格式：每行一个域名；空行、`#` 开头的行及行内 `#` 之后的内容忽略。
- 条目与上游数据共用同一归一化/校验逻辑，去重后一起排序输出；因此每天
  同步上游时，`not-cn.lst` 始终是「上游 + 手动补充」的合集。
- 在 `sources.json` 对应 job 上加 `"extra_file": "<文件名>"` 即启用；
  配置了但文件缺失/不可读会中止构建，避免静默发布漏掉手动规则的列表。
- `manifest.json` 里记录 `extra_file` 与 `extra_count` 便于核对。

## 守卫

- `cn.lst` 行数 `< min_lines`（默认 10000）→ 中止不发布。
- 行数 `< 上次 count * ratio_guard`（默认 0.5）→ 中止（防上游改版/抓取失败）。

## 本地运行

```sh
python convert.py --out-dir dist --sources sources.json
```

## 许可 / 来源

- 数据来自 [flyzstu/sing-box-rules](https://github.com/flyzstu/sing-box-rules)，
  其 geosite 数据衍生自 [v2fly/domain-list-community](https://github.com/v2fly/domain-list-community)。
- 本项目仅做格式转换，遵循上游许可；请遵循上游仓库的许可与使用条款。
