# 企业采购询价比价下单平台

这是一个最小闭环全栈 Web 示例项目，用于演示企业采购从询价、供应商报价、比价决策到生成采购订单的主流程。项目不依赖外部数据库，后端用本地 JSON 文件保存数据，便于直接运行和验证刷新回显。

## 目录结构

- `backend/`：Go 后端服务，提供 REST API、静态资源服务和 JSON 持久化。
- `frontend/`：前端静态页面，包含采购申请、报价录入、比价和下单界面。

## 启动方式

进入后端目录后运行：

```powershell
cd backend
go build -ldflags='-H windowsgui' -o backend.exe .
.\backend.exe
```

服务默认监听：

```text
http://127.0.0.1:8331
```

浏览器打开该地址即可使用平台。

## 主要功能

- 创建采购询价单，录入采购物品、数量、预算、交期和备注。
- 为询价单录入多个供应商报价。
- 自动计算总价、交期和付款条件，按最低总价推荐供应商。
- 选择报价生成采购订单，订单编号自动生成。
- 订单、询价单和报价写入 `backend/data/store.json`，刷新页面后仍可查看。

## 数据库脚本

后端目录下提供 `schema.sql`，包含询价单、供应商报价和采购订单三张表的字段、主键、索引、约束和初始化数据。当前演示服务使用 JSON 持久化，SQL 脚本用于迁移到正式数据库时参考。

## 注意事项

- 自动化接口验证使用 ASCII 请求体，避免 PowerShell 中文 JSON 编码影响。
- 演示数据会保存在 `backend/data/store.json`。
- 这是最小闭环项目，重点覆盖创建、处理、查看、刷新回显和持久化链路。

---

# 主流程数据流向梳理

## 一、整体流程概览

```
用户操作          前端处理            后端API             持久化
──────────┬──────────────────┬──────────────────┬─────────────────
          │                  │                  │
创建询价单 │ 表单收集 → POST  │ POST /api/requests│ store.json
          │                  │  校验 + 生成ID    │ 写入 Requests
          │                  │                  │
录入报价  │ 表单收集 → POST  │ POST /api/requests│
          │                  │ /{id}/quotes      │ store.json
          │                  │  校验 + 绑定关联  │ 写入 Quotes
          │                  │                  │
刷新/展示 │ GET 全量数据     │ GET /api/overview │ 读取全部数据
(自动)    │                  │  计算总价 + 推荐  │ 快照返回
          │                  │                  │
比价下单  │ 点击按钮 → POST  │ POST /api/requests│
          │  传 quoteId      │ /{id}/orders      │ store.json
          │                  │  多重校验         │ 写入 Orders
          │                  │  生成订单号       │ 更新 Request
          │                  │  更新状态         │ status → ordered
```

---

## 二、各环节详细数据流

### 环节 1：创建询价单

**触发时机**：用户在"新建询价单"面板点击【创建询价单】按钮

#### 前端输入

[app.js](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/frontend/app.js#L43-L62) 中 `createRequest()` 函数收集以下字段：

| 字段 | 类型 | 说明 | 前端转换 |
|------|------|------|----------|
| `itemName` | string | 采购物品名称 | `trim()` |
| `quantity` | number | 采购数量 | `Number()` |
| `unit` | string | 计量单位 | `trim()` |
| `budgetCents` | number | 预算金额（分） | `toCents()` → 元×100 取整 |
| `requiredDate` | string | 需求日期（YYYY-MM-DD） | 直接传递 |
| `requester` | string | 申请人 | `trim()` |
| `note` | string | 备注 | `trim()` |

请求方式：`POST /api/requests`，Content-Type: `application/json`

#### 后端处理

[handleRequests()](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/backend/main.go#L142-L177) 函数：

1. **校验阶段**（[validateRequest](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/backend/main.go#L369-L389)）：
   - `itemName` 非空
   - `quantity > 0`
   - `unit` 非空
   - `budgetCents >= 0`
   - `requiredDate` 非空
   - `requester` 非空

2. **字段补全**（服务端生成，客户端无法指定）：
   ```go
   input.ID = "req-" + randomID()       // 如 req-a1b2c3d4e5f6
   input.Status = "quoting"             // 初始状态：报价中
   input.CreatedAt = now.RFC3339
   input.UpdatedAt = now.RFC3339
   ```

3. **持久化**：追加到 `a.data.Requests` → `saveLocked()` 原子写入 `store.json`

#### 输出与状态

- 返回 `201 Created`，包含完整数据快照
- 询价单状态：`(无)` → `quoting`

---

### 环节 2：录入供应商报价

**触发时机**：用户在"录入供应商报价"面板选择询价单后，点击【保存报价】按钮

#### 前端输入

[createQuote()](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/frontend/app.js#L64-L87) 函数：

| 字段 | 类型 | 说明 | 前端转换 |
|------|------|------|----------|
| `supplierName` | string | 供应商名称 | `trim()` |
| `unitPriceCents` | number | 单价（分） | `toCents()` |
| `freightCents` | number | 运费（分） | `toCents()` |
| `leadDays` | number | 交期天数 | `Number()` |
| `paymentTerms` | string | 付款条件 | `trim()` |
| `validUntil` | string | 报价有效期 | 直接传递 |
| `remark` | string | 报价备注 | `trim()` |

**前端前置校验**：必须先选择询价单（`requestId` 非空），否则阻断并提示。

请求方式：`POST /api/requests/{requestId}/quotes`

#### 后端处理

[createQuote()](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/backend/main.go#L197-L231) 函数：

1. **校验阶段**（[validateQuote](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/backend/main.go#L391-L411)）：
   - `supplierName` 非空
   - `unitPriceCents > 0`
   - `freightCents >= 0`
   - `leadDays > 0`
   - `paymentTerms` 非空
   - `validUntil` 非空

2. **存在性校验**：`requestId` 对应的询价单不存在则返回 `404`

3. **字段补全**：
   ```go
   input.ID = "quote-" + randomID()     // 服务端生成
   input.RequestID = requestID          // 从 URL 路径绑定
   input.CreatedAt = now.RFC3339
   ```

4. **持久化**：追加到 `a.data.Quotes` → 原子写入 `store.json`

#### 输出与状态

- 返回 `201 Created`，包含完整数据快照
- 询价单状态保持 `quoting`，报价无独立状态字段

---

### 环节 3：报价推荐计算

#### 触发时机

**每次后端返回数据快照时自动计算**，由 [snapshotLocked()](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/backend/main.go#L301-L340) 完成。触发场景：

- 创建询价单成功后返回快照
- 录入报价成功后返回快照
- 用户点击【刷新】按钮调用 `GET /api/overview`
- 下单成功后返回快照

即：**任何写操作成功后，以及主动刷新的读操作，都会触发推荐重算**。

#### 计算方

**后端（Go）**。前端不参与推荐逻辑，仅通过 `quote.isRecommended` 字段渲染"推荐"标签。

#### 计算算法

```
对每个询价单下的所有报价：
  1. 计算总价：totalCents = unitPriceCents × quantity + freightCents
     （quantity 从关联的询价单中获取）
  2. 找出该询价单下总价最低的报价，标记 isRecommended = true
```

#### 实际代码（逐行对应）

```go
// 1. 建立询价单ID → 数量的映射
quantityByRequest := map[string]int{}
for _, req := range a.data.Requests {
    quantityByRequest[req.ID] = req.Quantity
}

// 2. 遍历所有报价，找出每个询价单下总价最低的报价ID
bestByRequest := map[string]string{}
bestTotal := map[string]int{}
for _, quote := range result.Quotes {
    quantity := quantityByRequest[quote.RequestID]
    total := quote.UnitPriceCents*quantity + quote.FreightCents
    if _, ok := bestTotal[quote.RequestID]; !ok || total < bestTotal[quote.RequestID] {
        bestTotal[quote.RequestID] = total
        bestByRequest[quote.RequestID] = quote.ID
    }
}

// 3. 为每个报价填充 TotalCents 和 IsRecommended
for i := range result.Quotes {
    quantity := quantityByRequest[result.Quotes[i].RequestID]
    result.Quotes[i].TotalCents = result.Quotes[i].UnitPriceCents*quantity + result.Quotes[i].FreightCents
    result.Quotes[i].IsRecommended = bestByRequest[result.Quotes[i].RequestID] == result.Quotes[i].ID
}
```

> **注意**：步骤 2 中的 `!ok` 判断不可或缺——Go 中访问 map 不存在的键返回零值（int 为 0），若省略此判断，第一个报价的 total（正数）与 0 比较永远为 false，将导致没有任何报价被标记为推荐。

#### 推荐规则说明

- **唯一推荐**：每个询价单仅标记一个推荐报价（总价最低者）
- **平局处理**：当多个报价总价相同时，由于使用严格小于 `<`，先遍历到的报价优先成为推荐
- **排序辅助**：同询价单的报价按 `TotalCents` 升序排列，推荐者自然排在首位
- **不持久化**：`TotalCents` 和 `IsRecommended` 是快照计算字段，不写入 `store.json`，仅在返回前端时动态计算

#### 种子数据验算

以项目自带的种子数据为例（[seedData](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/backend/main.go#L413-L458)）：

| 报价 | 单价 | ×数量(24) | +运费 | =总价 | 推荐 |
|------|------|----------|-------|-------|------|
| Northwind Supply | 37,200 | 892,800 | 3,500 | **896,300** | |
| Apex Devices | 36,500 | 876,000 | 5,200 | **881,200** | ✅ |

Apex Devices 总价更低（881,200 < 896,300），被标记为推荐。

---

### 环节 4：生成采购订单

**触发时机**：用户在"比价与采购订单"面板点击某报价的【生成订单】按钮

#### 前端输入

[createOrder()](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/frontend/app.js#L89-L96) 函数：

| 字段 | 类型 | 说明 |
|------|------|------|
| `quoteId` | string | 选中的报价ID |

请求方式：`POST /api/requests/{requestId}/orders`

**前端约束**：若询价单已有订单，按钮置灰禁用（`disabled`）。

#### 后端校验规则（按执行顺序）

[createOrder()](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/backend/main.go#L233-L299) 函数：

| 序号 | 校验项 | 校验逻辑 | 失败返回 |
|------|--------|----------|----------|
| 1 | **HTTP 方法** | 必须是 POST | `405 Method Not Allowed` |
| 2 | **请求体格式** | JSON 解析成功 | `400` + "invalid json body" |
| 3 | **quoteId 必填** | `TrimSpace(quoteId) != ""` | `400` + "quoteId is required" |
| 4 | **询价单存在** | `findRequestLocked(requestID) != nil` | `404` + "request not found" |
| 5 | **报价存在且归属匹配** | `quote != nil && quote.RequestID == requestID` | `404` + "quote not found for request" |
| 6 | **幂等性** | 该询价单尚未生成订单 | 已有订单则返回 `200 OK`（静默成功） |

> **幂等设计**：校验 6 防止重复下单——重复调用接口不会创建新订单，而是直接返回当前快照。这保护了前端重复点击或网络重试场景。

#### 字段计算（校验通过后）

```go
// 1. 基于存储数据重新计算总价（不信赖前端传入）
total := quote.UnitPriceCents * req.Quantity + quote.FreightCents

// 2. 生成订单ID
order.ID = "po-" + randomID()

// 3. 生成业务订单号：PO-YYYYMMDD-当日序号，如 PO-20260620-001
order.OrderNo = fmt.Sprintf("PO-%s-%03d", now.Format("20060102"), len(a.data.Orders)+1)

// 4. 计算预计到货日期：当前日期 + 交期天数
order.ExpectedDeliveryDate = now.AddDate(0, 0, quote.LeadDays).Format("2006-01-02")

// 5. 初始状态
order.Status = "created"
order.CreatedAt = now.Format(time.RFC3339)
```

#### 状态更新与持久化

创建订单的同时，**原子更新**询价单状态并一起写入：

```go
a.data.Requests[i].Status = "ordered"
a.data.Requests[i].UpdatedAt = now.Format(time.RFC3339)
a.data.Orders = append(a.data.Orders, order)
a.saveLocked()   // 单次原子写入，包含 Orders 和 Requests 两项变更
```

#### 输出与状态

- 首次创建：`201 Created`，返回完整快照
- 重复调用（幂等）：`200 OK`，返回完整快照
- 询价单状态：`quoting` → `ordered`
- 订单状态：`(无)` → `created`

---

## 三、前后端协作边界

### 数据模型对应关系

| 数据实体 | 前端状态 | 后端存储 | 数据库表（参考） |
|----------|----------|----------|------------------|
| 询价单 | `state.requests[]` | `StoreData.Requests[]` | `purchase_requests` |
| 供应商报价 | `state.quotes[]` | `StoreData.Quotes[]` | `supplier_quotes` |
| 采购订单 | `state.orders[]` | `StoreData.Orders[]` | `purchase_orders` |

### 字段分工

| 字段 | 计算方 | 持久化 | 说明 |
|------|--------|--------|------|
| `quote.totalCents` | 后端 | ❌ | 快照动态计算，不存储 |
| `quote.isRecommended` | 后端 | ❌ | 快照动态计算，不存储 |
| `order.orderNo` | 后端 | ✅ | 业务订单号，存储 |
| `order.totalCents` | 后端 | ✅ | 下单时重新计算后存储 |
| `order.expectedDeliveryDate` | 后端 | ✅ | 基于交期计算后存储 |
| 所有 `ID` | 后端 | ✅ | 服务端生成，确保唯一 |
| 所有时间戳 | 后端 | ✅ | 服务端时钟，避免客户端时间不一致 |
| 金额 `*Cents` 字段 | 前端输入×100 | ✅ | 前端元转分，后端以分存储避免浮点 |

### API 一览

| 方法 | 路径 | 功能 | 前端触发 |
|------|------|------|----------|
| GET | `/api/overview` | 获取全量数据快照 | 页面加载、刷新按钮 |
| GET | `/api/requests` | 获取全量数据（同 overview） | - |
| POST | `/api/requests` | 创建询价单 | 【创建询价单】按钮 |
| POST | `/api/requests/{id}/quotes` | 录入报价 | 【保存报价】按钮 |
| POST | `/api/requests/{id}/orders` | 生成订单 | 【生成订单】按钮 |

---

## 四、持久化节点总结

系统使用 `backend/data/store.json` 作为唯一持久化存储，持久化发生在以下三个写操作节点：

| 节点 | 触发操作 | 写入内容 | 原子性 |
|------|----------|----------|--------|
| 1 | 创建询价单 | 追加 1 条 `Request` | ✅ 单文件原子替换 |
| 2 | 录入报价 | 追加 1 条 `Quote` | ✅ 单文件原子替换 |
| 3 | 生成订单 | 追加 1 条 `Order` + 更新 1 条 `Request` 状态 | ✅ 单文件原子替换 |

**持久化机制**：

1. `json.MarshalIndent` 序列化完整数据
2. 写入临时文件 `store.json.tmp`
3. `os.Rename` 原子替换 `store.json`
4. 全程 `sync.Mutex` 互斥锁，确保并发安全

---

## 五、关键设计洞察

### 1. 后端主导计算

总价、推荐、订单号、预计到货日期等所有业务计算均在后端完成，前端仅做展示和输入收集。这确保了数据一致性，避免前端逻辑篡改。

### 2. 快照式数据返回

所有写操作成功后，均返回完整数据快照（[snapshotLocked()](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/backend/main.go#L301-L340)），前端只需 `applyState()` 替换本地状态，无需做增量更新，简化了前端逻辑。

### 3. 幂等性设计

下单接口的"询价单已有订单则静默返回"设计，天然支持前端重试和重复点击，无需额外的防抖或状态锁。

### 4. 金额整数存储

所有金额以"分"为单位的整数存储，彻底避免浮点精度问题。前端负责元↔分的转换（[toCents](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/frontend/app.js#L221-L223) / [formatCents](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/frontend/app.js#L217-L219)）。

### 5. 推荐计算的时机选择

推荐逻辑放在快照返回时而非报价录入时，有以下优势：

- 无需额外存储推荐标记，节省存储空间
- 新增报价后，历史报价的推荐标记自动更新
- 推荐算法变更无需数据迁移，只需修改计算逻辑

---

## 六、核心代码索引

| 功能 | 文件 | 位置 |
|------|------|------|
| 创建询价单 | [main.go](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/backend/main.go) | [L142-L177](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/backend/main.go#L142-L177) |
| 录入报价 | [main.go](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/backend/main.go) | [L197-L231](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/backend/main.go#L197-L231) |
| 生成订单（含校验） | [main.go](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/backend/main.go) | [L233-L299](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/backend/main.go#L233-L299) |
| 报价推荐计算 | [main.go](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/backend/main.go) | [L301-L340](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/backend/main.go#L301-L340) |
| 询价单校验 | [main.go](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/backend/main.go) | [L369-L389](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/backend/main.go#L369-L389) |
| 报价校验 | [main.go](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/backend/main.go) | [L391-L411](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/backend/main.go#L391-L411) |
| 前端创建询价单 | [app.js](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/frontend/app.js) | [L43-L62](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/frontend/app.js#L43-L62) |
| 前端录入报价 | [app.js](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/frontend/app.js) | [L64-L87](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/frontend/app.js#L64-L87) |
| 前端生成订单 | [app.js](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/frontend/app.js) | [L89-L96](file:///d:/project/work/work-r/rw-procure-quote-代码理解-25/rw-procure-quote-代码理解-25/frontend/app.js#L89-L96) |
