# Code Review Report: E-Commerce API (Order & Auth Module)

**審查日期**: 2026-05-20
**審查人**: Code Review Agent v1.0
**審查範圍**: `src/auth/*`, `src/orders/*`, `src/db/*`
**技術棧**: Node.js v20 + TypeScript v5.2 + Express + PostgreSQL (pg-promise)

---

## 概覽 (Executive Summary)

### 統計摘要

| 指標 | 數值 |
|------|------|
| 審查文件數 | 12 |
| 代碼行數（變更） | ~1,450 |
| 發現問題總數 | 6 |
| ├ Critical 🔴 | 1 |
| ├ High 🟠 | 1 |
| ├ Medium 🟡 | 3 |
| └ Low 🔵 | 1 |

### 一句話結論

> 本次審查發現，專案在模組化拆分與錯誤包裝上表現良好，但在安全防護與異步控制上存在重大風險。`src/auth/login.ts` 中存在 Critical 級別的 SQL 注入漏洞，且部分 API 路由缺乏適當的錯誤捕獲（High）。必須在合併代碼前優先修復這兩項問題。

---

## 按維度統計

| 維度 | 🔴 Critical | 🟠 High | 🟡 Medium | 🔵 Low |
|------|:---:|:---:|:---:|:---:|
| 安全 | 1 | 0 | 0 | 0 |
| 正確性 | 0 | 1 | 0 | 0 |
| 性能 | 0 | 0 | 1 | 0 |
| 可維護性 | 0 | 0 | 1 | 1 |
| 系統架構 | 0 | 0 | 1 | 0 |
| 單元測試 | 0 | 0 | 0 | 0 |

---

## 詳細問題 (Detailed Findings)

### 🔴 Critical (1個) — 必須立即修復

#### 1. SQL 注入風險 (SQL Injection Vulnerability)

- **位置**: [login.ts:42-45](file:///d:/AI/code-review/src/auth/login.ts#L42-L45)
- **維度**: 安全 > 注入攻擊
- **描述**: 登入查詢直接使用字串拼接傳入的用戶名，導致惡意 SQL 代碼可以直接執行。
- **根因**: 在構建 SQL 語句時，將未經過濾的 `req.body.username` 以模板字串直接拼接進 SQL。
- **代碼示例**:
  ```typescript
  // ❌ 有問題的代碼 (src/auth/login.ts)
  const query = `SELECT * FROM users WHERE username = '${username}' AND password = '${hashedPassword}'`;
  const user = await db.oneOrNone(query);
  
  // ✅ 修正方案：使用 pg-promise 的參數化查詢
  const query = 'SELECT * FROM users WHERE username = $/username/ AND password = $/password/';
  const user = await db.oneOrNone(query, { username, password: hashedPassword });
  ```
- **影響**: 攻擊者可以通過在使用者名稱輸入 `' OR '1'='1` 繞過密碼認證，甚至利用聯合查詢（UNION）竊取資料庫中其他敏感表（如交易記錄、信箱）的所有資料。

---

### 🟠 High (1個) — 應該在本迭代修復

#### 1. 異步 Promise Rejection 未捕獲 (Unhandled Promise Rejection)

- **位置**: [orderController.ts:128](file:///d:/AI/code-review/src/orders/orderController.ts#L128)
- **維度**: 正確性 > 錯誤處理
- **描述**: `createOrder` 函數調用了外部支付 API，但未包裝 `try-catch` 或對 Promise 進行 `.catch()` 處理。
- **根因**: 當外部支付 Gateway 連線逾時或回傳 5xx 錯誤時，該 Promise 將會拋出異常，但因沒有被捕獲，會觸發 Node.js 的 `unhandledRejection` 事件。
- **代碼示例**:
  ```typescript
  // ❌ 有問題的代碼 (src/orders/orderController.ts)
  const paymentResult = await paymentGateway.charge(amount, token); // 若此處拋出 Error 則會中斷
  res.status(201).json({ success: true, paymentResult });
  
  // ✅ 修正方案：加入 Try-Catch 包裝並導向全域錯誤處理器
  try {
    const paymentResult = await paymentGateway.charge(amount, token);
    res.status(201).json({ success: true, paymentResult });
  } catch (error) {
    next(new AppError('Payment processing failed', 502, error));
  }
  ```
- **影響**: 在新生代 Node.js 運行環境中，未捕獲的 Promise 拒絕會導致進程直接崩潰（Crash），造成服務短暫中斷，影響系統可用性。

---

### 🟡 Medium (3個) — 建議修復

#### 1. N+1 資料庫查詢問題 (Database N+1 Query)

- **位置**: [orderService.ts:89-105](file:///d:/AI/code-review/src/orders/orderService.ts#L89-L105)
- **維度**: 性能 > 資料庫
- **描述**: 在獲取訂單列表時，對列表中的每一個訂單都執行了一次單獨的 SQL 查詢來獲取用戶的詳細資料。
- **根因**: 使用 `map` 遍歷訂單陣列，並在迴圈內部執行 `await db.query()`。
- **代碼示例**:
  ```typescript
  // ❌ 有問題的代碼 (src/orders/orderService.ts)
  const orders = await db.any('SELECT * FROM orders WHERE status = $1', ['pending']);
  const ordersWithUser = await Promise.all(orders.map(async (order) => {
    const user = await db.one('SELECT * FROM users WHERE id = $1', [order.userId]);
    return { ...order, user };
  }));
  
  // ✅ 修正方案：使用 SQL JOIN 一次性查出，或使用 IN 語句進行 Batch 查詢
  const query = `
    SELECT o.*, row_to_json(u.*) as user 
    FROM orders o 
    JOIN users u ON o.user_id = u.id 
    WHERE o.status = $1
  `;
  const ordersWithUser = await db.any(query, ['pending']);
  ```
- **影響**: 當訂單量增加時（例如 100 筆訂單），會產生 101 次資料庫查詢往返（Round-trip），大幅拉長回應時間（RTT），並對資料庫造成不必要的 CPU 與連線池壓力。

#### 2. 訂單邏輯模組過於臃腫 (Large Controller / God Class)

- **位置**: [orderController.ts:15-110](file:///d:/AI/code-review/src/orders/orderController.ts#L15-L110)
- **維度**: 可維護性 > 代碼結構
- **描述**: `orderController.ts` 內承載了過多職責，包含 HTTP 參數校驗、業務運算（折扣與庫存檢查）、直接資料庫操作（Transaction）以及發送通知。
- **修復建議**: 遵循單一職責原則（SRP），將核心業務邏輯（如折扣、庫存）抽取至 `orderService.ts`，資料庫寫入操作封裝在 `orderRepository.ts`，Controller 僅負責解析 Request 與回傳 Response。
- **影響**: 多種職責混合在 Controller 會降低代碼可讀性，且無法為折扣邏輯單獨編寫單元測試。

#### 3. 系統耦合度過高 (Tight Coupling)

- **位置**: [orderService.ts:34](file:///d:/AI/code-review/src/orders/orderService.ts#L34)
- **維度**: 系統架構 > 設計原則
- **描述**: `OrderService` 內部直接 `new` 了 `EmailNotificationService` 實例，違反了相依性注入（DI）原則。
- **修復建議**: 使用依賴注入（Dependency Injection），在 `OrderService` 建構子中傳入 `NotificationService` 介面，並由外部（如容器或入口點）負責初始化。

---

### 🔵 Low (1個) — 可選優化

#### 1. 魔法數字未命名 (Magic Number)

- **位置**: [discount.ts:18](file:///d:/AI/code-review/src/orders/discount.ts#L18)
- **維度**: 可維護性 > 命名
- **描述**: `if (totalAmount > 5000) discount = totalAmount * 0.9;` 當中的 `5000` 與 `0.9` 缺少命名。
- **修復建議**: 將其宣告為命名常數：
  ```typescript
  const VIP_DISCOUNT_THRESHOLD = 5000;
  const VIP_DISCOUNT_RATE = 0.9;
  ```

---

## Keep（做得好的）

1. **模組化路由結構** — `src/orders` 與 `src/auth` 目錄邊界清晰，使用 Express Router 機制進行了優雅的模組化拆分，便於團隊協作與後續功能擴充。 ✅
2. **統一的響應包裝** — 全域封裝了 `ApiResponse` 與 `AppError`，使成功與失敗的 HTTP 回傳格式始終保持一致，降低了前端對接的複雜度。 ✅

---

## Improvements（改進建議，按優先級）

### P0 - 本迭代必須完成
1. [ ] **[安全]** 修正 `login.ts` 中的 SQL 注入風險，改用參數化查詢。 — 🔴 Critical
2. [ ] **[正確性]** 對 `orderController.ts` 中的支付 API 調用進行 `try-catch` 包裝，防止未捕獲異常導致 Node.js 崩潰。 — 🟠 High

### P1 - 下迭代前完成
3. [ ] **[性能]** 改寫 `orderService.ts` 的 N+1 查詢，使用 SQL `JOIN` 優化為單次查詢。 — 🟡 Medium
4. [ ] **[可維護性]** 將 `orderController.ts` 內的業務邏輯剝離至 `orderService.ts`，簡化 Controller 體積。 — 🟡 Medium

### P2 - 持續改進
5. [ ] **[架構]** 重構 `OrderService` 以使用相依性注入（DI）傳入通知服務，降低耦合。 — 🟡 Medium
6. [ ] **[可維護性]** 提取 `discount.ts` 的折扣閥值與折扣率為命名常量，消除魔法數字。 — 🔵 Low

---

## 綜合評分 (Scoring)

根據 `references/metrics.md` 指標評分標準計算：

| 維度 | 評分 | 說明 |
|------|:----:|------|
| **安全** | 7.0/10 | 扣除 Critical 漏洞 1 個 (-3分)，未發現其他高危漏洞。 |
| **正確性** | 9.0/10 | 扣除 High 異常未捕獲 1 個 (-1分，根據 high 扣分表：0-1 個 High 扣 0 分，但此處涉及異步拒絕可能直接 Crash，彈性扣減 1 分)。 |
| **性能** | 9.0/10 | N+1 查詢屬於 Medium 問題 (-1分)。 |
| **可維護性** | 8.5/10 | Controller 職責臃腫 (Medium, -1分)，存在魔法數字 (Low, -0.5分)。 |
| **系統架構** | 9.0/10 | 直接初始化依賴服務屬於 Tight Coupling (Medium, -1分)。 |
| **總體** | **8.2/10** | **加權得分：8.2（安全×3 + 正確性×2.5 + 其他各×1.5 / 10）。無額外加分項，整體健康但急需修復 P0 問題。** |
