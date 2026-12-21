# PT5 Discord Dropshipping 线索数据接入说明

本公开仓库为系统提供 Discord Dropshipping 社群合作线索。初始批次为 2026-12-21 的 147 条存量；之后按北京时间发布每日实际增量，允许零条。人数和在线人数来自公开信息快照，合作优先级用于人工联系排序。

## 1. 数据地址

| 用途 | URL |
| --- | --- |
| 仓库 | https://github.com/A00A12/pt5-discord-leads |
| 批次列表（GitHub Contents API） | https://api.github.com/repos/A00A12/pt5-discord-leads/contents/daily?ref=main |
| 初始存量 147 条 | https://raw.githubusercontent.com/A00A12/pt5-discord-leads/main/daily/2026-12-21.json |
| 每日增量 | `https://raw.githubusercontent.com/A00A12/pt5-discord-leads/main/daily/YYYY-MM-DD.json` |

`daily/YYYY-MM-DD.json` 为系统接入文件；同日期 `.md` 为人工浏览摘要。UTF-8 编码。公开读取不需要 GitHub 账号，批次列表接口受 GitHub API 限流约束，可由系统使用自己的只读访问凭证或缓存。

## 2. JSON 格式

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `schema_version` | integer | 数据协议版本，目前为 `1` |
| `date` | string | 批次日期，`YYYY-MM-DD`，北京时间 |
| `batch_type` | string | `initial` 表示首次存量，`incremental` 表示每日增量 |
| `source` | string | 固定为 `discord`，供线索来源识别 |
| `record_count` | integer | 本批次条数，首次为 147，增量可以为 0 |
| `validation` | object | 包含 `status`、条数、优先级分布、服务器 ID 数量、缺失数及重复数 |
| `leads` | array | 线索数组，零新增时为 `[]` |

`validation.status` 为 `PASS` 表示通过发布结构、条数、来源和重复键检查。`validation.priority_counts` 存储 A、B、C 数量；`duplicate_count` 为 0。公开快照的实际时效及邀请可用情况请结合每条 `activity` 和来源判断。

## 3. 单条线索字段

| JSON 字段 | 系统显示建议 | 类型 | 说明 |
| --- | --- | --- | --- |
| `lead_id` | 外部线索 ID | string | 稳定唯一键，格式 `PT5-DC-` + 24 位十六进制字符 |
| `name` | 社群名称 | string | 公开 Discord 社群名称 |
| `community_url` | 社群链接 | string | 公开邀请链接或目录加入入口 |
| `category` | 主题分类 | string | 固定为 `Dropshipping` |
| `community_description` | 社群简介 | string | 公开主题或业务简介 |
| `member_count` | 成员数（约） | integer | 公开成员规模快照 |
| `online_count` | 在线人数（约） | integer / null | 公开在线人数快照，缺失为 `null` |
| `server_id` | Discord 服务器 ID | string / null | Discord Snowflake ID，必须使用字符串保存，缺失为 `null` |
| `language` | 群组语言 | string | 公开可确认语言 |
| `market` | 主要国家／市场 | string | 公开可确认市场或国家 |
| `activity` | 公开活跃情况 | string | 公开快照时效、活跃证据、邀请核验情况等 |
| `member_profile` | 成员画像 | string | 公开卖家或学习者画像 |
| `partnership_info` | 已公开的供应商及合作信息 | string | 公开 Affiliate、供应商、合作入口或待核验信息 |
| `entry_threshold` | 免费／付费加入门槛 | string | 公开入群门槛 |
| `priority` | 合作优先级 | string | `A`、`B`、`C` |
| `source_url` | 信息来源 URL | string | 信息出处，供人工查阅 |
| `discovered_date` | 发现及核验日期 | string | `YYYY-MM-DD`，北京时间 |

未确认的文本字段可能为空字符串或含“待核验”等说明。`null` 表示缺失的服务器 ID 或在线人数；请保留缺失值。社群链接可能直接指向 Discord，也可能指向公开目录的加入入口。A 为匹配度高的成熟创作者或教育社群，B 为有合作潜力的相关社群，C 为规模较小、合作证据有限或已有工具/供应服务的相关社群。

## 4. 导入与去重规则

1. 首次读取 `daily/2026-12-21.json`，导入 147 条存量，再按日期顺序导入已发布增量。
2. 后续可定时读取批次目录，查找尚未处理的 JSON（含补发的历史日期），或按当天北京时间查询对应日期。记录成功批次的日期和文件内容哈希。
3. 导入前校验 `schema_version === 1`、`source === "discord"`、`validation.status === "PASS"`、`record_count === leads.length`，以及 `lead_id` 唯一、`validation.duplicate_count === 0`。每条记录的 `discovered_date` 与所属批次日期一致。
4. 使用 `(source, lead_id)` 作为系统唯一键，事务内幂等写入。已知 `server_id` 作为同一 Discord 社群的辅助唯一标识；缺失时可通过规范化邀请链接及社群名称进行重复核查。服务器 ID 冲突时暂停该条并核查。
5. 对相同批次重复读取时，已导入的线索不重复进入公海。新线索进入 Discord 独立来源；人工认领、联系、跟进、退回公海、失效处理等业务状态由系统维护。
6. 当日文件未发布或 HTTP 404 时等待下一轮读取；已发布零条批次为合法结果，记录成功后结束本次导入。遇到 403/429、网络失败或校验失败时保留待重试状态。

## 5. 接入验收

- 初始批次成功导入 147 条，A 16、B 71、C 60。
- 141 条带已知 Discord 服务器 ID，6 条 ID 缺失；6 条在线人数缺失。
- 重复导入同批次后，线索数量保持 147，已存在的业务跟进状态保持原值。
- 正确处理可变条数的增量、零新增、缺失值、中文及其他语言字符和字符串类型的服务器 ID。
- 2026-12-22 至 2026-12-27 为每日增量观察期，计划北京时间每天 09:00 开始搜索，完成校验后发布。观察期后根据业务决定执行频率。

## 6. 示例读取代码（JavaScript）

```js
const date = '2026-12-21';
const url = `https://raw.githubusercontent.com/A00A12/pt5-discord-leads/main/daily/${date}.json`;
const response = await fetch(url);
if (!response.ok) throw new Error(`HTTP ${response.status}`);
const batch = await response.json();
if (batch.schema_version !== 1 || batch.source !== 'discord' ||
    batch.validation.status !== 'PASS' || batch.validation.duplicate_count !== 0 ||
    batch.record_count !== batch.leads.length ||
    new Set(batch.leads.map(lead => lead.lead_id)).size !== batch.record_count) {
  throw new Error('数据校验未通过');
}
// 系统在数据库事务中按 (source, lead_id) 幂等写入 batch.leads。
```

GitHub 接口文档：[Repository contents](https://docs.github.com/en/rest/repos/contents#get-repository-content)。
