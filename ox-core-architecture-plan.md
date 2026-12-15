# 严肃 RP 服务器 · ox_core 技术架构规划

> 目标平台：FiveM + GTA V **Enhanced**（非 Legacy）
> 范围：架构规划与实施路线，不含代码实现。
> 基线：以本任务已关联仓库的实际代码/文档为准；`ox_core` 官方仓库尚未关联，按 `overextended/ox_core` 公开 API 设计，需改其代码时必须先提示用户关联仓库。

---

## 0. 结论摘要与事实基线

### 0.1 五条核心结论

1. **单一权威数据源 = MariaDB（由 oxmysql 承载）**。`ox_core` 落地在 MariaDB；`ox_lib`（新版 `ox` 仓库）自带一套内嵌 SQLite 用于 user/character/KVP/封禁，两者**不能同时作为业务事实源**，必须显式二选一（建议：业务全部走 MariaDB，`ox_lib` 仅作运行时库）。
2. **分层：平台 → 数据 → 框架 → 基础设施资源 → 玩法 → UI → 运维**。业务资源只允许通过 `exports` / 事件 / statebag 与下层交互，禁止跨资源直连数据库表。
3. **服务端权威是唯一安全边界**。客户端传来的金额、物品、坐标、实体、权限一律视为不可信；`ox_target` 的 `serverEvent`、`ox_inventory` 的 NUI 回调、`ox_banking` 的 `onClientCallback` 都必须二次校验。
4. **Enhanced 分支能力存在但覆盖不全**：`ox_lib` 已有 `isEnhanced` 探测，而 `anticheese`（事件频率/作弊告警）在 Enhanced 下**被直接跳过**，因此反作弊必须自建，不能依赖上游默认行为。
5. **可获得的上游资源已覆盖"框架 + 库存 + 交互 + 门锁 + 银行"，缺口集中在"车库/房产/生意/审计/管理后台"**，这四块是 MVP 阶段唯一必须自研的 TypeScript 资源。

### 0.2 事实基线（本次从关联仓库核实）

| # | 事实 | 证据位置 |
|---|---|---|
| 1 | `ox` 仓库即 **Ox Framework**（`package.json` 名 `ox_lib` v3.42.2），提供运行时、RemoteClass、session、states、anticheese、内嵌 SQLite | [package.json](file:///workspace/ox-ln7lkzj0/package.json)、[src/server.ts](file:///workspace/ox-ln7lkzj0/src/server.ts) |
| 2 | Enhanced 判定：客户端 `IsGameEnhancedVersion()`，服务端 `GetConvar('gamename') == 'gta5enhanced'` | [init.lua](file:///workspace/ox-ln7lkzj0/init.lua#L13)、[package/common/index.ts](file:///workspace/ox-ln7lkzj0/package/common/index.ts#L21) |
| 3 | `anticheese` 在 Enhanced 下直接 `return`（不自带该环境的作弊告警） | [src/anticheese/server/advisories.ts](file:///workspace/ox-ln7lkzj0/src/anticheese/server/advisories.ts#L15) |
| 4 | 框架适配表：`ox_core → characters.charId`，并会自动给该表加 `uuid CHAR(36) UNIQUE` 列 | [src/framework/common.ts](file:///workspace/ox-ln7lkzj0/src/framework/common.ts#L1)、[src/framework/server.ts](file:///workspace/ox-ln7lkzj0/src/framework/server.ts#L20) |
| 5 | `ox_core` 表结构可从 `ox_banking` 的 SQL 反推：`accounts` / `accounts_access` / `accounts_invoices` / `accounts_transactions` / `characters(charId,fullName)` / `character_groups(charId,name,grade)` / `ox_groups` / `ox_group_grades(group,grade,accountRole)` | [ox_banking src/server/index.ts](file:///workspace/ox_banking-lkaswp8s/src/server/index.ts#L25) |
| 6 | `ox_inventory` 依赖 `oxmysql` + `ox_lib` + `/onesync` + `/server:6116`，框架由 convar `inventory:framework` 决定，**默认值是 `esx`** | [fxmanifest.lua](file:///workspace/ox_inventory-hosd3hm8/fxmanifest.lua)、[init.lua](file:///workspace/ox_inventory-hosd3hm8/init.lua#L17) |
| 7 | `ox_inventory` 玩家库存表 `character_inventory(charid, inventory)`，容器表自动建 `ox_inventory(owner,name,data,lastupdated)`，车辆表 `vehicles`（列 `id`）会在运行期按需追加 `trunk` / `glovebox` 列 | [modules/mysql/server.lua](file:///workspace/ox_inventory-hosd3hm8/modules/mysql/server.lua#L4) |
| 8 | `ox_inventory` 对 ox_core 的桥接要求 `ox_core >= 0.21.3`，货币为 `money` 物品 | [modules/bridge/ox/server.lua](file:///workspace/ox_inventory-hosd3hm8/modules/bridge/ox/server.lua#L1) |
| 9 | `ox_target` 选项字段含 `distance/bones/offset/groups/items/canInteract/menuName`，动作优先级 `onSelect > export > event > serverEvent > command`；服务端仅以 netId 反查实体 | [TargetOptions.mdx](file:///workspace/overextended.github.io-rcxgt8sg/content/docs/ox_target/TargetOptions.mdx)、[server/main.lua](file:///workspace/ox_target-utlrz0u8/server/main.lua#L9) |
| 10 | `oxmysql` 连接池基于 mysql2，事务默认隔离级别 `READ COMMITTED`（`mysql_transaction_isolation_level=2`），慢查询阈值 convar 默认 200ms | [src/config.ts](file:///workspace/oxmysql-p2bspc5k/src/config.ts#L1)、[src/database/pool.ts](file:///workspace/oxmysql-p2bspc5k/src/database/pool.ts#L6) |
| 11 | `ox_banking` 服务端直接调用 `@overextended/ox_core/server` 的 `CreateAccount/GetAccount/GetCharacterAccount/GetPlayer`，并用客户端回调做权限入口 | [src/server/index.ts](file:///workspace/ox_banking-lkaswp8s/src/server/index.ts#L1) |
| 12 | `ox_doorlock` 门权限内嵌在门数据 JSON 中（`groups: {"police":0}`），管理命令绑定 ace `group.admin` | [sql/community_mrpd.sql](file:///workspace/ox_doorlock-e2lm9mfk/sql/community_mrpd.sql#L6)、[config.lua](file:///workspace/ox_doorlock-e2lm9mfk/config.lua#L1) |

### 0.3 需要提前拍板的 5 个架构决策

| 决策 | 建议 | 理由 |
|---|---|---|
| D1 事实源 | MariaDB 唯一权威；`ox_lib` 内嵌 SQLite 不进业务链路 | 避免玩家/角色/封禁双写不一致 |
| D2 封禁体系 | 统一走 `ox_core` 的 `Ox.BanUser/IsUserBanned/UnbanUser` | `ox_lib` 的 token 封禁与 ox_core 并存会造成"封了还能进" |
| D3 角色生命周期 | 使用 `ox_core` 内置 `ox:characterSelect` + `deathSystem`，MVP 不自研选角 | 内置能力已覆盖，自研只做 UI 美化 |
| D4 车库/房产/生意 | 自研 TS 资源，账户挂在 `ox_core` 的 group account / 角色账户上 | `ox_core` 无原生房产/生意模型 |
| D5 上游改造 | 不 fork `ox_inventory/ox_target/ox_doorlock`，只用配置 + `RegisterShop/RegisterStash/寄存器钩子` 扩展 | 三者仍为 Lua，fork 后升级成本极高 |

---

## 1. 总体架构与资源分层

### 1.1 分层视图

```
┌───────────────────────────────────────────────────────────────┐
│ L6 运维层   txAdmin / 备份 / 监控 / CI 发布 / 审计查询台        │
├───────────────────────────────────────────────────────────────┤
│ L5 UI 层    React+Vite NUI（ox_banking 模式）/ ox_lib interface │
├───────────────────────────────────────────────────────────────┤
│ L4 玩法层   自研 TS：garage / properties / businesses / jobs    │
│             / police-mdt / audit / admin                       │
├───────────────────────────────────────────────────────────────┤
│ L3 基础设施 ox_inventory · ox_target · ox_banking · ox_doorlock │
├───────────────────────────────────────────────────────────────┤
│ L2 框架层   ox_core（玩家·角色·账户·载具·分组·许可·状态）        │
│             ox_lib / Ox Framework（运行时·状态袋·回调·UI）       │
├───────────────────────────────────────────────────────────────┤
│ L1 数据层   MariaDB 11.4+（oxmysql 连接池）· 对象存储（备份）    │
├───────────────────────────────────────────────────────────────┤
│ L0 平台层   FXServer(Enhanced) · OneSync · convars · 资源清单   │
└───────────────────────────────────────────────────────────────┘
```

### 1.2 各层职责与边界

| 层 | 职责 | 允许依赖 | 禁止行为 |
|---|---|---|---|
| L0 平台 | 服务端 artifacts、OneSync、convar 配置、gamebuild | — | 资源内硬编码 convar 默认值 |
| L1 数据 | MariaDB、连接池、备份、迁移 | — | 资源绕过 oxmysql 自建连接 |
| L2 框架 | 身份/角色/账户/载具/分组/许可/状态 的唯一权威 | L1 | 业务资源持有玩家可变状态副本 |
| L3 基础设施 | 库存、交互、门锁、银行 | L1、L2 | 直接写他人域的表 |
| L4 玩法 | 具体玩法与业务规则 | L2、L3（仅 exports/事件） | 跨层直连表、信任客户端 |
| L5 UI | 展示与输入采集 | 本资源 server | NUI 内做任何权威判定 |
| L6 运维 | 部署、备份、审计、监控 | 全部（只读） | 与业务共用数据库账号 |

### 1.3 Enhanced（非 Legacy）专项注意

| 项 | 现状 | 规划动作 |
|---|---|---|
| 环境识别 | `ox_lib` 已提供 `isEnhanced`，服务端用 `gamename=gta5enhanced` 判定 | 保留该判定，所有自研资源统一读取同一标志，禁止各自判断 |
| 反作弊 | `anticheese` 在 Enhanced 下不生效（见基线 #3） | **MVP 必须自建服务端校验层**（见 §4） |
| 事件与实体 | 仍需 OneSync；`ox_inventory` 显式依赖 `/onesync` | 服务端统一 `netId → NetworkGetEntityFromNetworkId` 反查，不接收客户端实体句柄 |
| 资源兼容 | 上游 Lua 资源在 Enhanced 下可用，但第三方地图/载具/脚本兼容性需逐个验证 | 建立"资源准入清单"，新增资源先过兼容性冒烟 |
| 待确认 | 具体 artifacts 版本下限、Enhanced 对 `use_experimental_fxv2_oal` / `nui_callback_strict_mode` 的支持范围 | 列入 §7 待确认项，由压测环境验证后回填 |

---

## 2. ox_core 数据模型与模块边界

### 2.1 领域模型（实体与关系）

```
User(license) 1 ── N Character(charId, stateId, uuid)
Character 1 ── N Vehicle(vin, plate, stored)
Character N ── N Group(ox_groups) via character_groups(grade) ── N GroupGrade(accountRole)
Character 1 ── N Account(owner)          Account N ── N Character via accounts_access(role)
Group     1 ── 1 Account(group)          Account 1 ── N Invoice / Transaction
Character 1 ── 1 Inventory(ox_inventory)  Vehicle 1 ── 1 容器(trunk/glovebox)
```

> 说明：`ox_core` 文档中 `OxPlayer` 暴露 `userId / charId / stateId / username`，而 `ox_inventory` 桥接只认 `charId`、`ox_banking` 只认 `charId`。**业务资源一律使用 `charId` 作为角色主键，`stateId` 仅用于对玩家展示与外部检索**（文档明确 `GetCharIdFromStateId` 会查库、不应频繁调用）。

### 2.2 模块边界表

| 域 | 归属资源（权威） | 权威端 | 关键数据 | 对外接口（只读优先） |
|---|---|---|---|---|
| 身份 User | `ox_core` | 服务端 | license、封禁 | `Ox.GetPlayerFromUserId`、`Ox.BanUser/IsUserBanned/UnbanUser` |
| 角色 Character | `ox_core` | 服务端 | charId/stateId/groups/licenses/statuses/metadata | `Ox.GetPlayer/GetPlayerFromCharId`、`player.getGroups/getLicense/getStatus` |
| 账户 Account | `ox_core` | 服务端 | balance/type(personal/shared/group)/role | `Ox.GetAccount/GetCharacterAccount/GetGroupAccount/CreateAccount`、`account.addBalance/removeBalance/transferBalance/createInvoice` |
| 物品 Item | `ox_inventory` | 服务端 | 槽位、count、metadata、durability | `exports.ox_inventory:AddItem/RemoveItem/GetItemCount/CanCarryItem` |
| 载具 Vehicle | `ox_core` | 服务端 | vin/plate/stored/owner/group/properties | `Ox.CreateVehicle/SpawnVehicle/GetVehicleFromVin`、`vehicle.setStored/setOwner/setGroup` |
| 房产/生意 | **自研** `ox_properties` / `ox_businesses` | 服务端 | 产权、租金、库存、雇员 | 自有 exports；余额/库存分别调 `OxAccount`、`ox_inventory` |
| 组织 Group | `ox_core` | 服务端 | name/label/type/grades/permissions | `Ox.CreateGroup/GetGroup/SetGroupPermission/GetGroupActivePlayers` |
| 日志/审计 | **自研** `ox_audit` | 服务端 | 资金、物品、权限、管理操作 | 单一 `Audit.log()` 写入；其他资源只写不读 |
| 门禁 | `ox_doorlock` | 服务端 | 门坐标/groups/lockpick | 配置 + `groups` 过滤，不引入自有权限系统 |

**边界铁律**

- 库存数量变化只能由 `ox_inventory` 的 exports 完成；任何资源不得直接 `UPDATE character_inventory`。
- 余额变化只能由 `OxAccount` 方法完成；`ox_banking` 已按此实现，自研资源必须复用。
- 分组与许可只能由 `ox_core` 修改；业务资源读取 `player.getGroups()`/`getLicense()` 后只做判断。
- 审计写入必须是"业务动作成功后"的同事务或紧随其后的补偿写，不允许先写日志后改数据。

### 2.3 与四个上游资源的集成方式

**ox_core ↔ ox_inventory**

- 框架开关：`setr inventory:framework ox`（**默认 `esx`，不设会静默走错适配层**，见基线 #6）。
- 库存持久化：玩家 → `character_inventory(charid, inventory)`；容器 → `ox_inventory(owner,name,data)`；车辆 → `vehicles(id, ...)` + `glovebox` 列。
- 分组同步：`ox:setGroup` 事件触发后 `ox_inventory` 会刷新 `inventory.player.groups`（见 [bridge/ox/server.lua](file:///workspace/ox_inventory-hosd3hm8/modules/bridge/ox/server.lua#L7)），因此**在线玩家的组织变更必须走 `ox_core` 的 `setGroup`**，直接改表不会同步。
- 许可购买：`server.buyLicense` 已在桥接里用 `money` 物品扣款 + `player.addLicense`，自研驾照/证件玩法应复用而非重写。
- 扩展点：`RegisterShop`、`RegisterStash`、`registerHook`（`createItem/buyItem/sellItem/swapItems/...`）用于商店、房产储物柜、物品行为拦截。

**ox_core ↔ ox_target**

- 客户端只负责"显示"，服务端负责"裁决"。选项必须显式给出 `distance`（建议 2.0–2.5，交互类不超 3.0）、`groups` / `items` 过滤，避免全量扫描。
- 服务端事件只接受 `netId`：在服务端 `NetworkGetEntityFromNetworkId(netId)` → 校验实体存在 → 校验玩家与实体距离 ≤ 配置值 → 再执行业务（与 [server/main.lua](file:///workspace/ox_target-utlrz0u8/server/main.lua#L9) 同构）。
- 高价值交互（开银行、开房产门、载具改装）必须走 `serverEvent` 而非 `event`（`event` 是客户端事件，可被伪造触发链）。

**ox_core ↔ oxmysql**

- 所有 SQL 参数化；禁止字符串拼接与 `multipleStatements`（`oxmysql` 启动时会明确告警该选项的注入风险）。
- 资金类操作用 `oxmysql.transaction` / `startTransaction`，隔离级别沿用默认 `READ COMMITTED`，并在事务内对目标账户行做 `SELECT ... FOR UPDATE`。
- 高频读（角色信息、载具归属）走上游缓存 + `ox_core` 对象，禁止每帧查库。

**ox_core ↔ ox_banking**

- 账户来源统一：`GetCharacterAccount(charId)`（个人默认账户）、`GetGroupAccount(group)`（组织账户）、`CreateAccount` + `setShared`（共享账户）。
- 权限模型直接复用 `OxAccount.playerHasPermission` 与 `GlobalState.accountRoles` / `accountRole.<role>`（客户端 `setupUi` 即从此读取），自研 UI 不得自定义一套权限枚举。
- 现金 ↔ 存款边界：现金是 `ox_inventory` 的 `money` 物品，账户余额是 `accounts.balance`；`depositMoney/withdrawMoney` 是唯一合法换乘点，必须在同一业务流程内做"扣物品 + 加余额"的补偿（失败回滚）。
- 发票：`account.createInvoice` / `Ox.DeleteAccountInvoice` / `player.payInvoice` 已覆盖，法庭/罚单系统直接调用即可。

---

## 3. MVP 资源清单与依赖图

### 3.1 依赖图

```mermaid
graph TD
  subgraph L0[平台]
    FX[FXServer Enhanced + OneSync]
  end
  subgraph L1[数据]
    DB[(MariaDB 11.4+)]
  end
  subgraph L2[框架]
    OX[ox_core]
    LIB[ox_lib / Ox Framework]
  end
  subgraph L3[基础设施·现成]
    MYSQL[oxmysql]
    INV[ox_inventory]
    TGT[ox_target]
    BANK[ox_banking]
    DOOR[ox_doorlock]
  end
  subgraph L4[玩法·自研 TS]
    GAR[ox_garages]
    PROP[ox_properties]
    BIZ[ox_businesses]
    JOB[ox_jobs 警察/EMS]
    AUD[ox_audit]
    ADM[ox_admin]
    HUD[ox_hud]
  end
  FX --> MYSQL --> DB
  FX --> LIB
  LIB --> MYSQL
  OX --> LIB
  OX --> MYSQL
  INV --> OX
  INV --> MYSQL
  TGT --> LIB
  TGT --> OX
  BANK --> OX
  BANK --> INV
  BANK --> MYSQL
  DOOR --> OX
  GAR --> OX
  PROP --> OX
  PROP --> INV
  BIZ --> OX
  BIZ --> BANK
  JOB --> OX
  JOB --> INV
  JOB --> TGT
  AUD --> MYSQL
  ADM --> OX
  HUD --> OX
```

### 3.2 MVP 资源清单（必需）

| 资源 | 来源 | 关键配置/落地要点 | 备注 |
|---|---|---|---|
| `oxmysql` | 现成 | `mysql_connection_string`、`mysql_slow_query_warning=200`、单库单账号 | 唯一 DB 通道 |
| `ox_lib`（Ox Framework） | 现成 | 仅作运行时；**关闭/不使用其 USER_SYSTEM 业务链路** | 版本 3.x 线 |
| `ox_core` | 现成（**未关联，需先关联**） | `ox:characterSelect=true`、`ox:deathSystem=true`、`ox:characterSlots`、`ox:plateFormat`、`ox:defaultVehicleStore` | 需先关联仓库改代码 |
| `ox_inventory` | 现成（Lua） | `setr inventory:framework ox`；`inventory:clearstashes`；`data/items.lua` 按团队 schema 维护 | 商店/储物柜用其 exports 扩展 |
| `ox_target` | 现成（Lua） | 选项必填 `distance`；`serverEvent` 优先 | 交互统一入口 |
| `ox_banking` | 现成（TS） | `data/config.json`（取款档位、`UseOxTarget`、ATM 点）、依赖 `ox_core>=1.1.0` | 直接复用账户/发票 |
| `ox_doorlock` | 现成（Lua） | `sql/ox_doorlock.sql`；`Config.CommandPrincipal='group.admin'`；`LockpickItems` | 门权限用 `groups` 内嵌 |
| `ox_garages` | **自研 TS** | 存/取车走 `Ox.Vehicle.setStored` + `setStored('impound')`；按 `stored` 字段分车库 | `ox_core` 无车库 UI |
| `ox_properties` | **自研 TS** | 产权表 + `RegisterStash` 储物柜 + `OxAccount` 收租 | 缺口最大的一块 |
| `ox_audit` | **自研 TS** | 资金/物品/权限/管理四类事件统一落表 | 严肃 RP 刚需 |
| `ox_admin` | **自研 TS**（或 txAdmin + 只读查询台） | 封禁统一调 `Ox.BanUser`；操作全量入 `ox_audit` | 与 D2 一致 |

### 3.3 后续阶段（第二梯队）

| 资源 | 来源 | 说明 |
|---|---|---|
| `ox_businesses` | 自研 | 生意 = 组织账户 + 库存 + 雇员 + 营业时间，依赖 `ox_banking` |
| `ox_police_mdt` | 自研 | 依赖 `character_groups`、`accounts_invoices`、罚单 |
| `ox_jobs`（扩展） | 自研 | 白名单在 `ox_core` 分组，结算走 `OxAccount` |
| `ox_hud` | 自研 | 只读 `player.getStatuses()` + `status.<name>` 全局状态 |
| `ox_fuel` | 现成（文档站有目录） | 与 `ox_inventory` 物品、载具属性联动 |
| `npwd`、`illenium-appearance` | 现成（官方推荐） | 手机与外观，注意与 Enhanced 兼容性验证 |
| `ox_crafting` / 房产拍卖 / 法庭 | 自研 | 依赖前面三块的稳定 API |

### 3.4 自研 vs 现成的判定规则

1. `ox_core` 已提供对象/方法 → **只用，不改**（改代码属阻塞项，需先关联仓库）。
2. 上游以 Lua 提供且导出点足够（`ox_inventory` hooks/exports、`ox_target` options、`ox_doorlock` 数据 JSON）→ **只做配置与扩展，不 fork**。
3. 上游无对应域（车库、房产、生意、审计、管理后台）→ **自研 TS**，且必须定义清晰的 exports 契约，避免被玩法资源直连表。

---

## 4. 服务端权威、安全、反作弊与数据校验

### 4.1 权威边界（三层校验模型）

| 层 | 内容 | 落地要求 |
|---|---|---|
| 入口校验 | 事件/回调/NUI 是否允许该玩家调用 | 每个入口声明 `requireGroup` / `requireItem` / `requireLicense`；`ox_lib` 客户端的 `serverNuiCallback` 必须校验 `GetInvokingResource()` 与玩家状态 |
| 语义校验 | 参数类型、范围、枚举、业务前置条件 | TypeScript 侧统一 `zod` schema；金额必须为正整数、物品名必须存在于物品表、`charId` 必须属于当前玩家 |
| 上下文校验 | 距离、实体归属、状态 | 服务端 `GetEntityCoords` 计算距离阈值（交互 ≤ 3.0，门 ≤ 2.5）、实体必须是服务端已知的 `netId`、载具必须同车或已授权 |

### 4.2 反作弊策略

1. **自建事件频率限制**：按 `(playerId, eventName)` 令牌桶，超限记录并断连；不依赖 `anticheese`（Enhanced 下失效）。
2. **NUI 单向信任**：NUI 只负责提交"意图"（例如"我要转 100 到账户 X"），服务端重新推导一切金额与权限；`ox_banking` 的 `onClientCallback` 模式即为此范式，自研 UI 不得例外。
3. **实体反查**：服务端只接受 `netId`/`entity` 数值，并用 `NetworkGetEntityFromNetworkId` + `DoesEntityExist` + 归属校验（`GetEntityModel` 白名单）。
4. **状态袋只写不读客户端**：服务端通过 `player.sets()`/`entity.state` 写入，客户端写入的 statebag 一律不作为判定依据。
5. **封禁闭环**：统一 `Ox.BanUser`（token/identifier 级），并在登录前拦截；`ox_lib` 的 `user_bans` 体系不参与（见 D2）。
6. **管理面收敛**：`ox_doorlock` 管理命令绑定 ace `group.admin`；`ox_target` 调试选项在 production 关闭；`ox_lib` 的 `ox:debug` 生产必须 `false`（它会放宽标识符唯一性校验）。

### 4.3 资金与物品的并发安全

- 双花防护：`accounts.balance` 更新必须在事务内 `SELECT balance ... FOR UPDATE`，或使用条件更新 `UPDATE accounts SET balance = balance - ? WHERE id = ? AND balance >= ?` 并检查 `affectedRows`。
- 幂等：转账/发票/取车等写操作携带客户端生成的 `requestId`，服务端建 `ox_idempotency(requestId, resource, createdAt)` 唯一索引，重复请求直接返回上次结果。
- 现金与余额跨域：`withdrawMoney` = 扣余额 + `AddItem('money')`；`AddItem` 失败（背包满/超重）必须回滚余额，且回滚本身要幂等。
- 物品与载具：`setStored` 与库存清空顺序须固定（先落库再 despawn），避免载具消失但后备箱库存被覆盖。

### 4.4 数据库与 Web 面

- 全参数化，禁 `multipleStatements`；DDL 只走迁移脚本，禁止运行时 `ALTER`（`ox_inventory` 的 `glovebox` 列要在迁移中预先创建，见 §5）。
- 业务读账号与迁移/备份账号分离；`oxmysql` 连接串用环境变量注入，不入库、不进仓库。
- NUI：React 默认转义，禁用 `dangerouslySetInnerHTML`；NUI 只渲染服务端下发的 DTO，不下发内部 ID 之外的管理字段。
- 日志脱敏：license/ip 不明文入审计表，使用哈希 + 可回溯映射表（仅运维可查）。

---

## 5. 数据库 schema 方向、迁移与备份

### 5.1 表结构方向（可核实部分 + 规划补充）

| 表 | 关键列（可核实） | 归属 | 索引/约束建议 |
|---|---|---|---|
| `characters` | `charId`(PK)、`fullName`、`uuid`、`stateId` | ox_core | `UNIQUE(uuid)`、`UNIQUE(stateId)`、`INDEX(userId)` |
| `character_groups` | `charId`、`name`、`grade` | ox_core | `PK(charId,name)`、`INDEX(name,grade)` |
| `ox_groups` | `name`、`label`、`type`、`hasAccount` | ox_core | `PK(name)`、`INDEX(type)` |
| `ox_group_grades` | `group`、`grade`、`label`、`accountRole` | ox_core | `PK(group,grade)` |
| `accounts` | `id`、`owner`、`group`、`type`、`balance`、`isDefault`、`label` | ox_core | `INDEX(owner)`、`INDEX(group)`、`CHECK(balance>=0)`（如支持） |
| `accounts_access` | `accountId`、`charId`、`role` | ox_core | `PK(accountId,charId)`、`INDEX(charId)` |
| `accounts_invoices` | 发票号、`toAccount`、`amount`、`message`、`dueDate`、状态 | ox_core | `INDEX(toAccount,状态)` |
| `accounts_transactions` | 账户、方向、`amount`、`message`、`note`、`actorId`、时间 | ox_core | `INDEX(accountId,createdAt)` |
| `vehicles` | 已核实：`id`、`plate`、`trunk`、`glovebox`；据 `OxVehicle` 文档推断：`model`、`owner`、`group`、`vin`、`stored`、`properties` | ox_core | `UNIQUE(vin)`、`UNIQUE(plate)`、`INDEX(owner)`、`INDEX(group,stored)` |
| `character_inventory` | `charid`、`inventory` | ox_inventory | `PK(charid)` |
| `ox_inventory` | `owner`、`name`、`data`、`lastupdated`（上游会自动建表） | ox_inventory | `UNIQUE(owner,name)`、`INDEX(lastupdated)` |
| `ox_doorlock` | `id`、`name`、`data`(JSON) | ox_doorlock | `PK(id)` |
| `ox_properties` | `id`、`ownerCharId`、`group`、`coords`、`stashId`、`price`、`rent` | 自研 | `INDEX(ownerCharId)`、`UNIQUE(stashId)` |
| `ox_businesses` | `id`、`group`、`accountId`、`type`、`openState` | 自研 | `UNIQUE(group)` |
| `ox_audit` | `id`、`category`、`actorCharId`、`target`、`payload`(JSON)、`createdAt` | 自研 | `INDEX(category,createdAt)`、`INDEX(actorCharId,createdAt)`；按月分区/归档 |
| `ox_idempotency` | `requestId`、`resource`、`result`、`createdAt` | 自研 | `PK(requestId)`、TTL 清理 |
| `schema_migrations` | `version`、`name`、`checksum`、`appliedAt` | 自研 | `PK(version)` |

**规划要点**

- 字符集 `utf8mb4` / `utf8mb4_unicode_ci`，引擎 `InnoDB`；金额统一整数最小单位（推荐 `BIGINT` 分），避免浮点累加误差（**与 ox_core 现有 `balance` 类型需核对，属待确认项**）。
- `properties`/`metadata`/`data` 一类 JSON 列用 `JSON` 类型并加生成列索引，避免全表扫。
- `characters.uuid`：`ox_lib` 会在首次启动时自动 `ALTER TABLE characters ADD uuid CHAR(36) NULL UNIQUE`（基线 #4）。**迁移脚本应预先建好该列**，避免运行期 DDL 造成锁表与权限问题。
- `vehicles.trunk` / `vehicles.glovebox`：`ox_inventory` 运行期按需 `ALTER TABLE`（并会自建 `ox_inventory` 表，见基线 #7）。同理预先建列建表，并给业务库账号收回 DDL 权限。

### 5.2 迁移策略

1. 迁移文件集中放置（如 `sql/migrations/0001_init.sql`、`0002_accounts.sql`），**只增不改**，已应用文件禁止编辑。
2. Runner 用 TS 脚本（bun 执行）：按版本号排序 → 校验 `checksum` → 事务内执行 → 写 `schema_migrations`；失败整笔回滚并中止发布。
3. 上线前在影子库（生产备份的最近还原）完整跑一遍，记录耗时与锁等待。
4. 与上游资源升级绑定：升级 `ox_inventory`/`ox_core` 前先读其 SQL 变更，纳入同一迁移批次。
5. 回滚以"备份还原"为主、SQL 反向脚本为辅；禁止在生产执行不可逆 DDL（`DROP`/`MODIFY` 需双人复核）。

### 5.3 备份与恢复

| 项 | 方案 |
|---|---|
| 全量 | `mariadb-dump --single-transaction --routines --triggers --events`，每日低峰一份 |
| 增量 | 开启 binlog，按小时归档，支持 PITR |
| 保留 | 全量 14 天 + 周备 8 周；审计表按月归档到冷存储（保留期按合规要求确定） |
| 异地 | 加密后推对象存储（不同可用区），密钥与数据分离 |
| 演练 | 每月一次还原演练到演练库，校验行数、关键表校验和、资金总额一致性 |
| 监控 | 备份失败/耗时异常/体积突降告警；`oxmysql` 慢查询日志与 `mysql_slow_query_warning` 联动 |

---

## 6. TypeScript 工程结构（fivem-ts）与构建/发布

### 6.1 仓库与目录组织

自研资源统一采用 `ox_banking` 已验证的三端结构（client / server / common / web），产物与源码分离：

```
ox_properties/
├─ fxmanifest.lua              # 声明依赖、入口、files、ui_page
├─ package.json                # bun 管理；@overextended/* 依赖
├─ tsconfig.json
├─ tsconfig.client.json        # types: @citizenfx/client
├─ tsconfig.server.json        # types: @citizenfx/server, node
├─ scripts/build.js            # esbuild/tsdown 构建 + 产物拷贝
├─ src/
│  ├─ client/index.ts          # NUI 打开、target 注册、交互
│  ├─ server/index.ts          # 回调、业务、SQL、审计
│  ├─ common/
│  │  ├─ index.ts              # 共享常量/配置
│  │  ├─ typings/              # DTO、NUI 消息类型
│  │  └─ locales/              # 多语言
│  └─ web/                     # React + Vite + Tailwind NUI
├─ data/config.json            # 运行期可调配置（坐标、价格）
└─ sql/migrations/*.sql        # 该资源的表结构与迁移
```

### 6.2 关键工程约束

| 项 | 约定 |
|---|---|
| 类型来源 | `@overextended/ox_core/server`、`@overextended/ox_lib/server`、`@overextended/oxmysql`；`@citizenfx/client`/`@citizenfx/server` 提供原生类型 |
| 构建 | client 打成 IIFE（浏览器平台），server 打成 ESM/CJS（node 平台），与上游 `ox` 的 tsdown 配置同构（[tsdown.config.ts](file:///workspace/ox-ln7lkzj0/tsdown.config.ts)） |
| 产物 | `dist/client.js`、`dist/server.js`、`dist/web/`；`fxmanifest.lua` 只引用产物，不引用 `src` |
| 资源间调用 | 只通过 `exports` / 事件 / statebag；禁止 `import` 另一个资源的源码 |
| 校验 | 入口统一 `zod` schema；DTO 类型放 `src/common/typings`，client/server/web 共用 |
| 代码规范 | `oxlint` + `oxfmt`（上游同款，见 [package.json](file:///workspace/ox-ln7lkzj0/package.json)）；web 侧 `prettier` + `prettier-plugin-tailwindcss` |
| 版本 | 语义化版本；依赖上游时用 `lib.checkDependency('ox_core', 'x.y.z')` 显式声明下限（`ox_banking` 已有范式） |

### 6.3 构建与发布流水线

```
开发:  bun i  →  bun run watch（tsdown/esbuild watch + vite build --watch）
       本地 FXServer 挂载 dist，turn on ox:debug
校验:  oxlint → tsc --noEmit（client/server 两份 tsconfig）→ 迁移脚本 dry-run
发布:  git tag vX.Y.Z → CI: bun i --frozen-lockfile → bun run build
       → 打包 zip（仅 fxmanifest + dist + data + locales + sql，排除 src/node_modules）
       → GitHub Release + 变更说明（含迁移文件与回滚说明）
部署:  txAdmin 拉取 release → 先跑迁移 → 再重启资源 → 冒烟脚本
回滚:  保留上一版本 zip 与迁移前备份；资源级回滚 + 库级还原
```

发布检查单（每次必过）：依赖版本下限已声明、迁移已幂等、无 `console.log` 泄漏敏感信息、NUI 产物已更新、`ox:debug` 默认 `false`、审计表已覆盖新增资金/物品操作。

### 6.4 关于 fivem-ts

团队基准为 `overextended/fivem-ts`，但该仓库**当前未关联**。规划上按"类型与工程约定基准"使用：类型优先取 `@overextended/*` npm 包与 `@citizenfx/*`，`fivem-ts` 关联后统一替换/补充类型来源，避免先写一套自定义类型再返工。此项列入 §7 待确认。

---

## 7. 分阶段实施计划、风险与待确认项

### 7.1 阶段划分（以退出条件为界，不设时长）

| 阶段 | 目标 | 交付物 | 退出条件 |
|---|---|---|---|
| P0 基座 | 环境与数据可信 | MariaDB + 备份/还原演练 + 迁移 Runner + `oxmysql` 参数化基线 + CI 骨架 | 备份可还原、慢查询有告警、CI 能出 zip |
| P1 框架 | 身份/角色/库存/交互闭环 | `ox_core` + `ox_lib` + `ox_inventory`（`framework=ox`）+ `ox_target` + 内置选角/死亡 | 新玩家可建角色、物品可交易、交互全部走服务端校验 |
| P2 经济 | 资金与资产闭环 | `ox_banking` + `ox_garages`（自研）+ `ox_audit`（自研） | 存取/转账/发票/取存车全链路有审计，无双花 |
| P3 组织与执法 | 权限与门禁 | `Ox.CreateGroup` 分级 + `ox_doorlock` + `ox_jobs`（警察/EMS）+ 罚单 | 组织账户、门禁、罚单与账户流水一致 |
| P4 玩法扩展 | 房产/生意/手机 | `ox_properties`、`ox_businesses`、`npwd`/外观、`ox_fuel` | 房产储物、租金、生意营业与账目可用 |
| P5 硬化 | 安全与性能 | 自建反作弊（限频/实体校验/审计告警）、压测报告、回滚演练 | 压测达标、攻击面清单逐项关闭 |

**阶段依赖**：P0 → P1 → P2；P3、P4 可并行但都依赖 P2 的账户与审计；P5 跨阶段持续，不做"最后再补安全"。

### 7.2 风险清单

| 风险 | 影响 | 缓解 |
|---|---|---|
| Enhanced 下上游反作弊不生效（基线 #3） | 事件伪造/刷钱无告警 | P1 即落地自建限频与入口校验，不等 P5 |
| `ox_core` 仓库未关联 | 无法改框架代码，需求被阻塞 | 任何涉及 `ox_core` 改动的需求先暂停并提示关联 |
| 双存储（SQLite/MariaDB）混淆 | 玩家/角色/封禁数据不一致 | 决策 D1/D2；`ox_lib` 仅作运行时，业务不读其 SQLite |
| 上游 Lua 资源版本矩阵 | 升级即破（`ox_banking→ox_core>=1.1.0`、`ox_inventory→ox_core>=0.21.3`） | 锁版本 + CI 依赖校验 + 升级前跑影子库 |
| 运行时 DDL（`uuid`、`glovebox`） | 锁表、权限报错 | 迁移预建列（§5.1） |
| 资金浮点/类型不一致 | 对账误差、审计不可信 | 统一整数最小单位，落地前核对 `accounts.balance` 实际类型 |
| 自研面过大（车库/房产/生意/审计） | 工期与一致性风险 | 每个资源先定 exports 契约与表结构，再实现 UI |
| 许可合规 | 分发受限 | `ox_lib`/`oxmysql` 为 LGPL-3.0，`ox_banking` 为 MIT；保留 `NOTICE.md`/`LICENSE`，不闭源分发衍生 |
| 第三方地图/载具在 Enhanced 下兼容性 | 崩溃/贴图丢失 | P0 建资源准入清单，逐个冒烟 |

### 7.3 待确认项（需用户/团队拍板）

| # | 待确认 | 影响 |
|---|---|---|
| 1 | 是否授权关联 `overextended/ox_core`（及 `overextended/fivem-ts`） | 阻塞所有框架级改动与类型基准 |
| 2 | FXServer artifacts 版本下限与 Enhanced 支持范围 | P0 环境基线 |
| 3 | `accounts.balance` 实际类型与货币单位（元 / 分） | P2 资金正确性 |
| 4 | 是否保留 `ox_lib` 的 USER_SYSTEM / BAN_SYSTEM | 决策 D1/D2 |
| 5 | 房产/生意的产权模型：挂角色还是挂组织账户 | P4 数据模型 |
| 6 | 审计日志保留期与是否含 IP/license | 合规与存储成本 |
| 7 | 是否允许 npwd / illenium-appearance 等第三方资源 | P4 范围与兼容性 |
| 8 | 是否允许 fork 上游 Lua 资源（默认不建议） | 长期维护成本 |
| 9 | 服务器规模目标（峰值 CCU）与 DB 规格 | 连接池/索引/压测基线 |

### 7.4 下一步（最小动作集）

1. 关联 `overextended/ox_core` 与 `overextended/fivem-ts`（阻塞项）。
2. 在 `overextended.github.io` 文档站核对 `ox_core` 的 SQL 初始化脚本与 `characters`/`accounts` 列定义，回填 §5.1 中标注"推断"的部分。
3. 定稿 §0.3 的 D1–D5 决策，作为 P0 的输入。
4. 输出 `ox_garages` / `ox_properties` / `ox_audit` 三份 exports 契约草案（接口先于实现）。

---

## 附录：证据索引

| 主题 | 位置 |
|---|---|
| Ox Framework / ox_lib 运行时与构建 | [src/server.ts](file:///workspace/ox-ln7lkzj0/src/server.ts)、[tsdown.config.ts](file:///workspace/ox-ln7lkzj0/tsdown.config.ts)、[package.json](file:///workspace/ox-ln7lkzj0/package.json) |
| Enhanced 判定与 anticheese 行为 | [init.lua](file:///workspace/ox-ln7lkzj0/init.lua#L13)、[advisories.ts](file:///workspace/ox-ln7lkzj0/src/anticheese/server/advisories.ts#L15) |
| ox_core 适配与 uuid 列 | [framework/common.ts](file:///workspace/ox-ln7lkzj0/src/framework/common.ts#L1)、[framework/server.ts](file:///workspace/ox-ln7lkzj0/src/framework/server.ts#L20) |
| 内嵌 SQLite 与 KVP | [database/server/sqlite.ts](file:///workspace/ox-ln7lkzj0/src/database/server/sqlite.ts#L109) |
| 封禁（token 匹配） | [classes/user/server.ts](file:///workspace/ox-ln7lkzj0/src/classes/user/server.ts#L142) |
| ox_core API（玩家/账户/载具/函数/状态/事件） | [OxPlayer.mdx](file:///workspace/overextended.github.io-rcxgt8sg/content/docs/ox_core/Classes/Server/OxPlayer.mdx)、[OxAccount.mdx](file:///workspace/overextended.github.io-rcxgt8sg/content/docs/ox_core/Classes/Server/OxAccount.mdx)、[OxVehicle.mdx](file:///workspace/overextended.github.io-rcxgt8sg/content/docs/ox_core/Classes/Server/OxVehicle.mdx)、[Functions/server.mdx](file:///workspace/overextended.github.io-rcxgt8sg/content/docs/ox_core/Functions/server.mdx)、[States.mdx](file:///workspace/overextended.github.io-rcxgt8sg/content/docs/ox_core/States.mdx)、[Events/server.mdx](file:///workspace/overextended.github.io-rcxgt8sg/content/docs/ox_core/Events/server.mdx) |
| ox_core 表结构线索 | [ox_banking server](file:///workspace/ox_banking-lkaswp8s/src/server/index.ts#L25) |
| ox_inventory 配置/表/桥接/导出 | [fxmanifest.lua](file:///workspace/ox_inventory-hosd3hm8/fxmanifest.lua)、[init.lua](file:///workspace/ox_inventory-hosd3hm8/init.lua#L17)、[modules/mysql/server.lua](file:///workspace/ox_inventory-hosd3hm8/modules/mysql/server.lua#L4)、[bridge/ox/server.lua](file:///workspace/ox_inventory-hosd3hm8/modules/bridge/ox/server.lua#L1) |
| ox_target 选项与服务端模式 | [TargetOptions.mdx](file:///workspace/overextended.github.io-rcxgt8sg/content/docs/ox_target/TargetOptions.mdx)、[server/main.lua](file:///workspace/ox_target-utlrz0u8/server/main.lua#L9)、[client/framework/ox.lua](file:///workspace/ox_target-utlrz0u8/client/framework/ox.lua#L1) |
| oxmysql 连接池/事务/慢查询 | [src/config.ts](file:///workspace/oxmysql-p2bspc5k/src/config.ts#L1)、[src/database/pool.ts](file:///workspace/oxmysql-p2bspc5k/src/database/pool.ts#L6) |
| ox_banking 服务端集成与配置 | [src/server/index.ts](file:///workspace/ox_banking-lkaswp8s/src/server/index.ts#L1)、[data/config.json](file:///workspace/ox_banking-lkaswp8s/data/config.json) |
| ox_doorlock 配置与门数据 | [config.lua](file:///workspace/ox_doorlock-e2lm9mfk/config.lua#L1)、[sql/community_mrpd.sql](file:///workspace/ox_doorlock-e2lm9mfk/sql/community_mrpd.sql#L6) |
