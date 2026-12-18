# 变更记录（pi-hub-protocol）

> 一个 tag = 一个可安装版本；`v*` tag 触发 CI `npm pack` 并挂到 GitHub Release
> （资产名 `pi-hub-protocol-<version>.tgz`）。`package.json` 的 `version` 是唯一真源；
> `protocolVersion` 是线缆形状代际（契约目前仍是 1），与包版本号是两件事。
> 发版顺序：**先改 version，再打同名 tag**；npm 发布人工走 `npm-pub publish`。

## v1.9.0 — 2026-12-18（dispatch-r15：端点字段 schema 二期 + 稳定错误码补齐）

> 计划与复核：套件根 `.pi/plans/dispatch-r15/`（四子仓总门 50 PASS / 0 FAIL / rc=0；独立复核 PASS-WITH-NOTES）；
> 本仓 lane 报告 `.pi/plans/dispatch-r15/LANE-P-PROTO.md`。**`protocolVersion` 仍 1**——只增字段/错误码/夹具，不改既有语义。

- **端点字段 schema 二期（17 条高频端点）**：`endpoints.json` 给 `health`、`settings-get`、`settings-set`、`models`、`commands`、
  `subagents`、`subagent-steer`、`session-detail`、`session-history`、`session-entries`、`session-prompt`、`session-abort`、
  `session-name`、`session-model`、`session-compact`、`files`、`workspace` 补 `request`/`response.fields`（共 257 个字段节点；
  加上 r14 的 4 条共 21 条端点声明了字段面）；方向语义写进 `bin/schema.mjs` 与 `README.md`（`files` 响应是二进制流 ⇒ 不声明 response）；
  `bin/schema.mjs#REQUIRED_ENDPOINT_SCHEMA` 扩到 21 条（删任一条的 `request.fields`/`response.fields` 都红）；未覆盖的 58 条端点已登记。
- **稳定错误码补齐（+13，只增）**：`body_too_large`(413)、`commands_unavailable`(503)、`empty_body`(400)、`entries_failed`(500)、
  `export_path_invalid`(500)、`fork_failed`(500)、`invalid_enabled`(400)、`invalid_json`(400)、`invalid_level`(400)、
  `invalid_model`(400)、`invalid_session_name`(400)、`invalid_ui_answer`(400)、`models_unavailable`(503)；`errors[]` 107 → 120，
  既有 107 条逐字未变。
- **夹具与校验**：新增 `fixtures/endpoints/*.json`（21 个）与 `fixtures/errors/*.json`（13 个）——端点 21/21、错误码 120/120 全覆盖；
  `fixtures.test.mjs` 允许 `endpoints/` 目录并逐字段对照 + 7 组阴控；`test.mjs` 增 17 端点字段面覆盖 / 新错误码 / 3 组坏样本。
- **消费侧**：`bin/gen.mjs --write` 重写 web `protocol.generated.js`（`ENDPOINT_FIELDS` 21 / `ERROR_CODES` 120）、
  `ProtocolGenerated.kt`、`protocol-fixtures.json` 与两份 `protocol.lock.json`（`packageVersion` = 1.9.0，契约 sha256 未变）。

## v1.8.0 — 2026-12-17（dispatch-r13/r14：global-events + 字段 schema 首期 + session-entries clients 补 web）

- 新增端点 `GET /v1/events` 全局 SSE（`global-events`）；`session-entries.clients` 补 `web`。
- 字段 schema 首期：38 事件 `fields` + `sessions-list`/`workspaces`/`workspaces-inactive`/`session-inactive` 的 `request`/`response.fields`。
