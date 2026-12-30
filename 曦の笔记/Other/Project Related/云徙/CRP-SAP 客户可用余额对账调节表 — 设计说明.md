# CRP-SAP 客户可用余额对账调节表 — 设计说明

| 项 | 内容 |
| --- | --- |
| 业务模板 | `CRP-SAP 客户可用余额对账调节表.xlsx`（22 列明细 + 合计） |
| 涉及仓库 | `yundt-boot-center-account-agg`、`yundt-boot-center-report-agg`、`yundt-boot-ui-tob-mgmt-web`、`x-patch` |
| 核心表 | `ac_account_reconcile_daily`（物理在 account；report 经 `syncTables` 只读） |
| 菜单 / 路由 | 报表中心 → CRP-SAP客户可用余额对账调节表 / `/reportCenterMgmt/accountBalanceReconcileReport` |
| 作业码 | `reconcileDailyScheduled`（默认 cron `0 15 23 * * ?`，调度中心可改） |

---

## 1. 总体方案

按 **客户编码 × 交易单元（shop_code）** 对齐 CRP 与 SAP 可用余额：先算毛差异，再按在途业务做调节，得到调节后差异与是否平账。

报表不走实时联查，采用 **定时落日表 → 报表只读日表**：

```text
写路径（account-agg）
  CRP 业务库（account / maindata / trade）
  SAP（SapBalanceProvider → ChannelSapBalanceProvider 等）
  调节项 Provider（账单 / 订单 / 划拨等）
                │
                ▼
     ReconcileDailyScheduled（默认 23:15）
     ReconcileDailyGenerator
     · 分页取主数据 + 调节项 + 串行拉 SAP
     · ReconcileCalculator 算派生列
     · 先写新 data_time，成功后再删旧批
                │
                ▼
     account.ac_account_reconcile_daily
                │
读路径（report + 前端）
     x-patch syncTables → report 侧可见同表
                │
                ▼
     report-agg：MAX(data_date) + 当日 MAX(data_time) 锚定最新批
     query / export
                │
                ▼
     tob-mgmt-web 报表页（筛选 / 列表 / 导出中心）
```

| 模块 | 职责 |
| --- | --- |
| account-agg | 调度写数：取数、算公式、写入日表；分布式锁防多实例重入 |
| report-agg | 查数与导出：只读日表；分页明细 + 同条件全量合计；导出走导出中心 |
| tob-mgmt-web | 列表、筛选、页头元信息、导出按钮 |
| x-patch | 建表 DDL；`config.yml` → `syncTables` 登记日表 |

### 日粒度约定

- 快照粒度：自然日 `data_date`；`data_time` 为本次任务**实际执行时刻**（`LocalDateTime.now()`）。
- 唯一键：`(data_date, data_time, customer_no, shop_code)`。同一天允许短暂并存新旧两个 `data_time`（先写后删）。
- 同一天重跑：新 `data_time` 全量写成功后，删除该日其它 `data_time`。
- 查询：取最近有数的 `data_date`，SQL 内 `data_time = (SELECT MAX(…))` 锚定最新批（勿用 Java 时间字面量与虚谷做等值匹配）。

---

## 2. 库表设计

表名：`ac_account_reconcile_daily`  
归属：account 库；report 经 syncTables 只读（勿手写跨库 VIEW：环境库名带 suffix，硬编码逻辑库名易 1146）。

脚本：`x-patch/sql/v2.99.99/yundt_boot_center_account/013-reconcile-daily-ddl.sql`  
（一步 CREATE，唯一键已含 `data_time`。）  
`x-patch/sql/config.yml` → `yundt_boot_center_account.syncTables` 含 `ac_account_reconcile_daily`。

```sql
CREATE TABLE IF NOT EXISTS `ac_account_reconcile_daily`
(
    `id`                          bigint(20)    NOT NULL AUTO_INCREMENT COMMENT 'id',
    `data_date`                   date          NOT NULL COMMENT '数据日期',
    `data_time`                   datetime      NOT NULL COMMENT '数据时点，任务实际执行时刻',
    `customer_no`                 varchar(50)   NOT NULL DEFAULT '' COMMENT '客户编码',
    `customer_name`               varchar(100)           DEFAULT NULL COMMENT '客户名称',
    `area_id`                     varchar(64)            DEFAULT NULL COMMENT '业务区域ID',
    `area_code`                   varchar(64)            DEFAULT NULL COMMENT '业务区域编码',
    `area_name`                   varchar(255)           DEFAULT NULL COMMENT '业务区域名称',
    `area_index_path`             varchar(512)           DEFAULT NULL COMMENT '业务区域层级路径',
    `shop_code`                   varchar(100)  NOT NULL DEFAULT '' COMMENT '交易单元编码',
    `shop_name`                   varchar(255)           DEFAULT NULL COMMENT '交易单元名称',
    `trade_relation_code`         varchar(128)           DEFAULT NULL COMMENT '交易关系编码',
    `currency`                    varchar(50)   NOT NULL DEFAULT 'CNY' COMMENT '币种',
    `sap_available_balance`       decimal(24, 6)         DEFAULT NULL COMMENT 'SAP可用余额',
    `disposable`                  decimal(24, 6) NOT NULL DEFAULT '0.000000' COMMENT 'CRP可用余额',
    `gross_diff`                  decimal(24, 6)         DEFAULT NULL COMMENT '毛差异',
    `sap_adjust_subtotal`         decimal(24, 6)         DEFAULT NULL COMMENT 'SAP侧调节小计',
    `unpaid_amount`               decimal(24, 6)         DEFAULT NULL COMMENT '客户信用账单',
    `voucher_pending_amount`      decimal(24, 6)         DEFAULT NULL COMMENT '费控未推凭证',
    `return_order_pending_amount` decimal(24, 6)         DEFAULT NULL COMMENT '销售退货单',
    `debit_credit_amount`         decimal(24, 6)         DEFAULT NULL COMMENT '借贷项订单',
    `sales_order_amount`          decimal(24, 6)         DEFAULT NULL COMMENT '销售订单',
    `transfer_amount`             decimal(24, 6)         DEFAULT NULL COMMENT '账户划拨单',
    `amount`                      decimal(24, 6)         DEFAULT NULL COMMENT '账户扣减单',
    `crp_adjust_subtotal`         decimal(24, 6)         DEFAULT NULL COMMENT 'CRP侧调节小计',
    `adjusted_diff`               decimal(24, 6)         DEFAULT NULL COMMENT '调节后差异',
    `balanced`                    tinyint(4)             DEFAULT NULL COMMENT '是否平账：1平 0不平',
    `sap_pending_count`           int(11)                DEFAULT NULL COMMENT 'SAP侧未达笔数',
    `crp_pending_count`           int(11)                DEFAULT NULL COMMENT 'CRP侧未达笔数',
    `remark`                      varchar(1024)          DEFAULT NULL COMMENT '备注/异常说明',
    `data_synced`                 tinyint(4)    NOT NULL DEFAULT '0' COMMENT '关键数据是否齐全',
    `degraded_filters`            varchar(1024)          DEFAULT NULL COMMENT '降级说明，分号分隔',
    `dr`                          tinyint(4)    NOT NULL DEFAULT '0' COMMENT '逻辑删除标志',
    `create_time`                 datetime               DEFAULT CURRENT_TIMESTAMP COMMENT '插入时间',
    `update_time`                 datetime      NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '更新时间',
    PRIMARY KEY (`id`),
    UNIQUE KEY `uk_daily_customer_shop` (`data_date`, `data_time`, `customer_no`, `shop_code`),
    KEY `idx_daily_customer` (`data_date`, `customer_no`),
    KEY `idx_daily_data_time` (`data_date`, `data_time`),
    KEY `idx_daily_area` (`data_date`, `area_id`)
) ENGINE = InnoDB
  DEFAULT CHARSET = utf8mb4 COMMENT = 'CRP-SAP客户可用余额对账调节表每日数据';
```

### 字段与 Excel A～V

列表 / 导出表头用「短名」：

| Excel | 字段 | 短名（表头） | 说明 |
| --- | --- | --- | --- |
| A | customer_no | 客户编码 | |
| B | customer_name | 客户名称 | |
| C | area_name | 业务区域 | 另存 area_id / code / index_path 供筛选 |
| D | shop_name | 交易单元 | 另存 shop_code |
| E | trade_relation_code | 交易关系编码 | |
| F | sap_available_balance | SAP可用余额 | |
| G | disposable | CRP可用余额 | 现款 + 授信可用 |
| H | gross_diff | 毛差异 | |
| I | sap_adjust_subtotal | SAP侧调节小计 | |
| J | unpaid_amount | SAP授信已还款 / CRP未冲减 | 客户信用账单 |
| K | voucher_pending_amount | 在途预折上账 / SAP未核销 | 费控未推凭证 |
| L | return_order_pending_amount | 在途已审批未退款 | 销售退货单 |
| M | debit_credit_amount | 借贷项订单 | 借项；待审核 / 执行中；`baseDocType=JXDD` |
| N | sales_order_amount | 销售订单 | 待审核 / 待复核 / 待发货，且无 SAP 单号；金额取 `real_pay_amount` |
| O | transfer_amount | 资金划拨预占 | 账户划拨单 |
| P | amount | 账户扣减预占 | 账户扣减单 |
| Q | crp_adjust_subtotal | CRP侧调节小计 | J～P 合计 |
| R | adjusted_diff | 调节后差异 | |
| S | balanced | 是否平账 | 列表：平 / 否；导出：平 / 不平；空为 `-` |
| T | sap_pending_count | SAP侧未达笔数 | |
| U | crp_pending_count | CRP侧未达笔数 | |
| V | remark | 备注/异常说明 | |

金额 `null` 与真实 `0` 区分；前端 `null` 展示为 `-`。

---

## 3. 接口设计

Base（report-agg）：`/v1/accountBalanceReconcileReport`  
前端：`/api/{report}/v1/accountBalanceReconcileReport/query|export`

### 3.1 查询 `POST /query`

**入参**（`AccountBalanceReconcileReportReqDto`）

| 字段 | 说明 |
| --- | --- |
| balanced | true 只看平 / false 只看不平 / null 全部；SQL：`balanced = ?` |
| areaId | 业务区域 ID（向下包容：`area_id = ? OR area_index_path 包含 ?`） |
| areaCode | 业务区域编码 |
| tradeRelationCode | 交易关系编码（**精确**匹配 `trade_relation_code`） |
| customerNo | 客户编码（精确） |
| customerName | 客户名称（模糊） |
| pageNum / pageSize | 默认 1 / 20，pageSize 上限 200 |

无 dataDate / dataTime 入参；服务端固定取最近一批。  
查询区需同时提供客户编码与客户名称两个条件，不可只靠名称框兼输编码。

**出参要点**（`AccountBalanceReconcileReportRespDto`）

| 字段                           | 说明                           |
| ---------------------------- | ---------------------------- |
| 分页字段                         | total = 客户 × 交易单元行数          |
| dataDate / dataTime          | 最近任务数据日期与执行时刻（展示用）           |
| currency / tolerance         | 币种、平账容差（元，配置默认 `0.20`）       |
| dataSynced / degradedFilters | 数据是否齐全、降级说明（分号拆成数组）          |
| list                         | 当前页明细（A～V）                   |
| summary                      | **与明细同筛选条件的全量**合计（非当前页），含平账率 |

无日表数据时：查询返回空分页结果（不抛错）。

### 3.2 导出 `POST /export`

入参同查询（忽略分页）。走导出中心；Excel 列与模板 A～V 一致，末行「合计 + 平账率」。  
无日表数据时抛业务异常；行数超过 `exportMaxRows`（默认 **10000**）时拒绝导出并提示缩小筛选。

前端 `templateKey`：`report:AccountBalanceReconcileReportApiImpl:export`。

---

## 4. 核心逻辑

### 4.1 写数（account-agg）

- 入口：`ReconcileDailyScheduled`（`@SchedulerExecutor` code = `reconcileDailyScheduled`）
- 开关：`yundt.boot.center.account.agg.reconcile.daily-enabled`（默认 true）
- 核心：`ReconcileDailyGenerator.generate(dataDate, heartbeat)`
- 锁：`RECONCILE_DAILY_GENERATE_KEY`，TTL **7200s**；`setIfAbsent` 抢锁失败则跳过；批间 heartbeat 续期；结束缩短 TTL 释放
- 辅助：`ReconcileDailyInflightTracker` / `ReconcileDailyZombieGuard` / `ReconcileDailyTaskFeedback`，避免调度长期「运行中」

流程：

1. `data_time = now()`；按需触发 `AutoRepayTrigger` 等前置。
2. 评估 `data_synced` / `degraded_filters`。
3. 分页拉主数据（批 **100**）；跨库表经 `AccountSchemaResolver` 加 maindata / trade schema 前缀。
4. 按批加载调节项（chunk **500**）+ **串行**拉取 SAP（`SapBalanceProvider`）。
5. `ReconcileCalculator` 计算派生列，分批 INSERT（chunk **100**）。
6. 全部成功后：`DELETE … WHERE data_date=? AND data_time<>?`。
7. 中途失败：已写入新批保留，旧批不删；报表按 `MAX(data_time)` 可见已完成部分。

整表约三千行时，串行 SAP 耗时可达约 40 分钟级，任务窗口内不宜滚动重启 account。

### 4.2 公式（`ReconcileCalculator`，生成时落库）

account / report 各有同名计算器；**行级派生值以 account 写入为准**，report 查询不重算 S，合计金额对日表做 SUM，平账率用 `SUM(balanced=1)/行数`。

| 列           | 公式                             | 约定                                         |
| ----------- | ------------------------------ | ------------------------------------------ |
| H 毛差异       | F − G                          | F 为 null → H / R / S 均为 null；G 为 null 时按 0 |
| Q CRP 侧调节小计 | J+…+P                          | 全 null → Q 为 null；有值求和，null 不计入            |
| R 调节后差异     | H − I − Q（等价 F − I − (G + Q)）  | 仅 H 缺失时 R 为 null；I / Q 为 null 时按 0         |
| S 是否平账      | $\|R\| \le tolerance$ （默认 0.2） | R 为 null → S 为 null；R &lt; 0 或超出容差为不平      |
| 平账率         | `SUM(balanced=1) / 总行数`        | 总行数 0 为 `-`                                |

金额经 `AccountBalanceCalculator.scale` 统一小数位。

### 4.3 读数（report-agg）

- `AccountBalanceReconcileReportService`：`buildCond` 取 `selectLatestDataDate`；列表过滤在 Mapper `dailyWhere` 内用 `latestDataTimeSubquery`。
- 明细 / count / summary / export 共用 `ReconcileQueryCond`。
- 区域：`area_id = ? OR area_index_path 包含 ?`。
- 是否平账：读落库字段 `balanced`（下推 SQL）。

### 4.4 取数源（account-agg）

主维度与调节项均按 **客户编码 × 交易单元（shop_code）** 聚合。

| 列 | 实现 | 主要来源 |
| --- | --- | --- |
| 主维度 / G | `AccountBalanceReconcileMapper.selectMainPage` | `ac_account` + maindata 客户关系（合作中）/ 店铺 |
| F / I / T | `SapBalanceProvider`（运行时注入；有开放平台 Bean 时为 `ChannelSapBalanceProvider`） | 渠道开放平台 SDI013；交易关系编码映射后逐条查询 |
| J | `CreditBillDueProvider` | 信用账单及相关账户流水 |
| K | `VoucherPendingProvider` | 费控核销上账与凭证任务 |
| L | `ReturnOrderPendingProvider` | trade 售后单 |
| M | `DebitOrderProvider` | 交易中心借贷项查询 API（借项） |
| N | `SalesOrderHoldProvider` | trade 履约单：指定状态且无 `sap_order_no` |
| O | `TransferHoldProvider` | 账户划拨单 |
| P | `DeductionHoldProvider` | 账户扣减单（剔除配置的账务调整类型） |
| U | 调节项 pending 笔数合计 | 已取到的调节项笔数之和 |

约定：某调节项本批取数成功且该客户无单据 → 补 **0**；取数失败或未就绪 → 保持 **null**（禁止失败静默写成 0）。  
`syncTables` 只服务 report 只读；account 跨库查询必须带 schema 前缀。

---

## 5. 异常与降级

| 场景 | 行为 |
| --- | --- |
| 单客户 SAP 失败 / 无明细 | 跳过该客户，F 等 SAP 相关列 null，不阻断整批 |
| 整批 SAP 加载异常 | 捕获后继续写 CRP 与调节项 |
| 调节项某 chunk 失败 | 跳过该 chunk；若该列本批从未成功则保持 null |
| 任务中途被杀 | 已写新批保留；旧批未删则仍在；报表见 `MAX(data_time)` |
| 多实例 | 抢锁失败则跳过本次生成 |
| 导出超限 | 超过 `exportMaxRows` 拒绝导出 |

生成时写入 `degraded_filters`（分号分隔）与行级 `remark`。  
查询拆成 `degradedFilters` 数组；前端页头展示对账时点、币种、容差及降级信息（个别历史降级文案可在前端过滤后不展示）。

---

## 6. 前端约定

落点：`ui-tob-mgmt-web` → `overrides/reportCenterMgmt/accountBalanceReconcileReport/AccountBalanceReconcileReportList`

- 筛选：是否平账（平/否）、交易业务区域（树选，`type:1`）、交易关系编码（远程下拉）、客户编码、客户名称（无日期条件）。
- 页头 Alert：对账时点、币种、容差文案「容差 ≤{tolerance} 元视为平账」+ 降级说明。
- 表头：上表短名；平账列展示 平 / 否 / `-`；底部合计行金额取 `summary`，客户编码列展示平账率。
- 导出：`YxExportBtn`，`domainCode=report`，`templateKey=report:AccountBalanceReconcileReportApiImpl:export`。
- 路由：`src/config/routes_reportCenterMgmt.ts` → `/reportCenterMgmt/accountBalanceReconcileReport`。
- API：`src/services/center/report` → `queryAccountBalanceReconcileReportApi`。

---

## 7. 配置要点

| 配置前缀 / 键 | 默认 | 说明 |
| --- | --- | --- |
| account `….reconcile.daily-enabled` | true | 是否注册日表生成调度 |
| account / report `….reconcile.tolerance` | 0.20 | 平账容差（元） |
| report `….reconcile.export-max-rows` | 10000 | 导出行数上限 |

---

## 8. 代码索引

```text
account-agg
  scheduler/
    ReconcileDailyScheduled          # 作业入口 / 锁
    ReconcileDailyInflightTracker
    ReconcileDailyZombieGuard
    ReconcileDailyTaskFeedback
  biz/service/account/balancereconcile/
    ReconcileDailyGenerator
    ReconcileCalculator
    AccountSchemaResolver
    AutoRepayTrigger / ReconcileRemarkBuilder
    provider/*                         # J～P 调节项
    provider/sap/
      SapBalanceProvider               # 接口
      ChannelSapBalanceProvider        # @Primary + ConditionalOnBean
      NoopSapBalanceProvider
  resources/mapper/
    AccountBalanceReconcileMapper.xml
    ReconcileDailyMapper.xml           # 日表写删

report-agg
  api/account/IAccountBalanceReconcileReportApi
  api/dto/request|response/account/AccountBalanceReconcileReport*
  biz/apiimpl/account/AccountBalanceReconcileReportApiImpl
  biz/service/account/balancereconcile/AccountBalanceReconcileReportService
  biz/config/ReconcileReportProperties
  resources/mapper/ReconcileDailyMapper.xml   # dailyWhere + latestDataTimeSubquery

ui-tob-mgmt-web
  overrides/.../AccountBalanceReconcileReportList/index.tsx
  services/center/report（queryAccountBalanceReconcileReportApi）
  config/routes_reportCenterMgmt.ts

x-patch
  sql/v2.99.99/yundt_boot_center_account/013-reconcile-daily-ddl.sql
  sql/config.yml  syncTables: ac_account_reconcile_daily
```
