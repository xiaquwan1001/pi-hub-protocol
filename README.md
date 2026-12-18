# pi-hub-protocol

pi-hub 的**契约包**：`protocol/endpoints.json`（端点 / SSE 事件 / 错误码，单一真源）+ 零依赖 Node 消费入口。
不自带快照——`import` 时从同目录读 `endpoints.json`，契约改一处，包自动跟到。

内容：79 个端点、38 个 SSE 事件、120 个错误码（计数随契约变动，以 `endpoints.json` 为准）。

包里还有 `fixtures/`：契约里每条事件 / 每个错误码 / 每个声明了字段面的端点的**共享负载样本**（decouple-r3，端点样本 = dispatch-r15），
三端单测直接喂它，不用各自编假帧。

## 安装与消费（Node）

```js
// 同仓内 / 已解包的 npm tarball
import {
  PROTOCOL_VERSION, contract, endpoints, endpointsByClient, endpoint,
  endpointPath, events, eventTypes, errors, errorCodes, validate, ENDPOINTS_BY_ID,
} from "pi-hub-protocol";

PROTOCOL_VERSION;                                  // 1（= /v1/health 回的 protocolVersion）
endpointPath("session-model", { id: "abc" });      // "/v1/sessions/abc/model"
endpointPath("session-model", {});                 // throw RangeError：缺占位参数 id
endpointsByClient("android");                      // android 面声明会调的端点
const { ok, fail } = validate();                   // 契约自检，不抛
```

- 作为 `pi-hub-server` 的依赖仓内引用：`import "pi-hub-server/protocol/index.mjs"`（根包无 `exports` 映射）。
- 也要原始 JSON：`import contractJson from "pi-hub-protocol/contract.json" with { type: "json" }`。
- 参数值会做 `encodeURIComponent`；占位符缺参 / 多余参数 / 未知 id 都是 `RangeError` 且消息带名字。
- `contract` 深冻结；`ENDPOINTS_BY_ID` 是冻结 `Map`；契约文件缺失或非法 JSON 时加载即抛（消息带绝对路径）。

## 浏览器端

本包是 **Node 侧**（用 `node:fs` 读盘），不能直接进浏览器。浏览器/打包器改用生成物：

- `web/protocol.generated.js`（由本包的生成器 `bin/gen.mjs` 从契约生成，纯 ESM、无 `node:` import）：
  `PROTOCOL_VERSION` / `CONNECTION` / `EVENT_TYPES` / `ERROR_CODES` / `EVENT_FIELDS` / `ENDPOINT_FIELDS` /
  `ENDPOINTS`。**勿手改**。
- 安卓：`ProtocolGenerated.kt`（`object ProtocolGenerated`，含字段 schema 的 `ProtoField` / `EndpointFields` /
  `EVENT_FIELDS` / `ENDPOINT_FIELDS`）+ 测试夹具快照 `app/src/test/resources/protocol-fixtures.json`。
- 两者与契约的一致性由 `node protocol/bin/gen.mjs --check`（包内 bin 名 `pi-hub-protocol-gen`）逐字节核对
  （0=同步 / 1=漂移 / 77=安卓仓缺席）。hub 仓的 `scripts/gen-protocol.mjs` 只是转发壳。

## 字段 schema（dispatch-r14 P-SCHEMA / dispatch-r15 P-PROTO）

契约除了名字还声明字段形状：`endpoints.json` 的 `events[].fields`（38 条事件全部声明，`data` 负载字段表，
必须含 `type:string`）与 `endpoints[].request|response.fields`（21 条端点：X13 只增字段面 4 条 +
客户端高频端点二期 17 条 —— `health`/`settings-get`/`settings-set`/`models`/`commands`/`subagents`/
`subagent-steer`/`session-detail`/`session-history`/`session-entries`/`session-prompt`/`session-abort`/
`session-name`/`session-model`/`session-compact`/`files`/`workspace`）。

- 方向语义：`response.fields` = 成功响应的 JSON body 顶层字段面（非 JSON 响应不声明 —— `files` 的响应是二进制流，
  所以它只有 `request`）；`request.fields` = 请求入参（POST = JSON body；GET/HEAD = 查询参数，线上均为 `string`）。
- 透传/动态结构用开放对象（`object` 不带 `fields`）：`session-entries.entries[]`、`subagents.states`、
  `models[].cost`、`session-history.messages[].usage`。条件出现的字段标 `required:false`。

字段描述项：`{ name, type, required?, nullable?, items?, fields? }`（缺省 `required=true` / `nullable=false`）。

- `type` ∈ `string | number | integer | boolean | object | array | any`；
  `object` 带 `fields` 时递归核对（不带 = 开放对象）；`array` 带 `items` 时核对元素（`{type,nullable?,items?,fields?}`）。
- 判定实现只有一份：本包 `bin/schema.mjs`（生成器 / `fixtures.test.mjs` / hub 的 `check-protocol.mjs` 共用）。
- `node fixtures.test.mjs` 逐字段对照夹具（必填缺席 / 类型不符 / `null` 违反 `nullable` / 未声明键 = FAIL），
  `--selftest` 含坏样本阴控（改类型 / 加未声明键 / 契约删 `fields` / 契约非法 `type` 必红）。
- 生成物：web `EVENT_FIELDS`（事件 type → 字段数组）/ `ENDPOINT_FIELDS`（端点 id → `{request, response}`）；
  安卓 `ProtoField` / `EndpointFields` + `EVENT_FIELDS` / `ENDPOINT_FIELDS`。
  与契约一致性由 `bin/gen.mjs --check` 逐字节核对；`scripts/check-protocol.mjs` 另核结构与漂移。
- 契约 diff（`bin/diff.mjs`）：字段路径新增 = 只增；同路径 `type`/`required`/`nullable` 改了或字段/整段 schema
  被删 = 破坏（`protocolVersion` 必须 +1）。

## 夹具（`fixtures/`）

```
fixtures/sse/<event-type>.json    {"frame":"event"|"live"|"gap","event":"message"|"", "data":{...}}
fixtures/errors/<code>.json       {"http":409,"body":{"error":"...","code":"<code>"}}
fixtures/connection/<name>.json   {"frame":"live"|"gap"|"comment","data":{...},"why":"..."}
fixtures/endpoints/<id>.json      {"why":"...","request":{...},"response":{...}}（声明了哪侧就有哪侧）
```

- 覆盖口径：契约 `events[]` 里 `clients` 非空的每一条、`errors[]` 的每一条、声明了 `request`/`response` 字段面的端点每一条
  都必须有样本（缺=FAIL、多=FAIL）。
- 字段对照：每条事件样本的 `data` / 端点样本的 `request`·`response` 逐字段对照契约字段 schema
  （必填/类型/nullable/未声明键，见上节）。
- 校验：`node protocol/fixtures.test.mjs [--fixtures <dir>] [--contract <json>]`（0=全绿 / 1=有红），
  `--selftest` 跑阴控（坏样本必红）。
- `frame`：普通 data 事件 = `event`（`event:"message"`）；边界帧 = 契约 `resume.boundaryFrame`；
  缺口帧 = `replay.gapFrame`；`connection/comment-ping.json` 的 `frame:"comment"` 是 `: ping` 注释帧（无 data）。

## 版本与弃用

包版本（`version`）与协议版本（`protocolVersion`）是两件事：后者只在**破坏性**变更时 +1，只增字段不算。
端点/事件的 `status` 取 `stable` / `legacy` / `internal`（错误码无 `internal`），`legacy` = 保留但新客户端不要用。
完整口径见 `docs/PROTOCOL.md`「版本与弃用策略」，逐代矩阵见 `docs/PROTOCOL-COMPAT.md`；
门禁：`node protocol/test.mjs`（含夹具）、`node protocol/fixtures.test.mjs`、`node scripts/check-protocol.mjs --root ..`、
`node protocol/bin/gen.mjs --check`、`node protocol/diff.test.mjs`、`node scripts/check-protocol-diff.mjs`。

## 独立包形态（decouple-r4）

本目录是独立发布包 `pi-hub-protocol@1.x`（`tag v*` 的 CI 里 `npm pack ./protocol` 并附 Release）：

- `exports`：`.`（Node 消费入口）、`./gen`（生成器，`--write`/`--check`）、`./diff`（契约差异判定）、
  `./contract.json`、`./fixtures/*`。
- `bin`：`pi-hub-protocol-gen`、`pi-hub-protocol-diff`（装了本包就能直接跑，不必拿到 hub 仓）。
- 生成器默认落点按「包在哪」推：并排独立仓布局 = `../pi-hub-web/` + `../pi-hub-android/`；旧 hub 仓内 = `../web/` + `../pi-hub-android/`；单独安装时用 `--web-out` / `--android <dir>` 显式指定，缺席的侧报 SKIP（77），不是假绿。
- 客户端 vendoring：`protocol.lock.json`（`packageVersion` / `protocolVersion` / `contractSha256`），
  与生成物一起由 `--write` 写出、`--check` 逐字节核对。
