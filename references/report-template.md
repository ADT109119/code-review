# Code Review Report Template · 标准化报告格式

## 使用说明

复制以下模板，根据实际审查情况填充。每个部分按需展开，可省略无内容的章节。

---

```markdown
# Code Review Report: <项目/PR名称>

**审查日期**: YYYY-MM-DD
**审查人**: <你的名字或Agent标识>
**审查范围**: <文件列表 / 目录 / PR链接>
**技术栈**: <语言 + 框架 + 版本>

---

## 概览 (Executive Summary)

### 统计摘要

| 指标 | 数值 |
|------|------|
| 审查文件数 | X |
| 代码行数（变更） | ~X,XXX |
| 发现问题总数 | Y |
| └ Critical 🔴 | A |
| └ High 🟠 | B |
| └ Medium 🟡 | C |
| └ Low 🔵 | D |

### 一句话结论

> <用1-2句话概括本次审查的核心发现和建议。例如："代码整体结构清晰，但存在3个安全相关的高风险问题需要立即修复，以及若干性能优化空间。">

---

## 按维度统计

| 维度 | 🔴 Critical | 🟠 High | 🟡 Medium | 🔵 Low |
|------|:---:|:---:|:---:|:---:|
| 安全 | X | X | X | X |
| 正确性 | X | X | X | X |
| 性能 | X | X | X | X |
| 可维护性 | X | X | X | X |
| 架构 | X | X | X | X |
| 测试 | X | X | X | X |

---

## 详细问题 (Detailed Findings)

> 以下按严重等级排序。同一等级内按文件路径字母序排列。

### 🔴 Critical (X个) — 必须立即修复

#### 1. <问题标题>

- **位置**: `src/auth/login.ts:42-48`
- **维度**: 安全 > 注入攻击
- **描述**: SQL查询使用字符串拼接，存在SQL注入风险
- **根因**: 用户输入的 username 直接拼接到 SQL 语句中，未使用参数化查询
- **代码示例**:
  ```typescript
  // ❌ 有问题的代码
  const query = `SELECT * FROM users WHERE username = '${username}'`;
  db.execute(query);
  
  // ✅ 修复方案：使用参数化查询
  const query = 'SELECT * FROM users WHERE username = ?';
  db.execute(query, [username]);
  ```
- **影响**: 攻击者可通过构造恶意输入读取/修改/删除数据库任意数据

#### 2. <问题标题>...

### 🟠 High (X个) — 应该在本迭代修复

#### 1. <问题标题>

- **位置**: `src/api/users.ts:156`
- **维度**: 正确性 > 错误处理
- **描述**: Promise rejection 未被捕获，可能导致进程崩溃
- **根因**: async函数中的异步操作缺少 try-catch
- **修复建议**: ...
- **影响**: ...

### 🟡 Medium (X个) — 建议修复

#### 1. <问题标题>

- **位置**: `src/utils/format.ts:23-67`
- **维度**: 可维护性 > 函数过长
- **描述**: formatUserData 函数包含89行，职责过多
- **根因**: 格式化、验证、数据转换逻辑耦合在同一函数中
- **修复建议**: 拆分为 formatName()、formatAddress()、validateEmail() 等独立函数
- **影响**: ...

### 🔵 Low (X个) — 可选优化

#### 1. <问题标题>

- **位置**: `src/config/database.ts:5`
- **维度**: 可维护性 > 命名
- **描述**: 变量名 dbConn 不够清晰，无法表达其用途
- **修复建议**: 改为 databaseConnectionPool 或 dbPool
- **影响**: 代码可读性

---

## Keep（做得好的）

> 肯定团队在以下方面的优秀实践：

1. **清晰的模块划分** — `src/auth/` 目录下的认证逻辑职责单一，JWT签发、验证、刷新分离为独立函数 ✅
2. **完善的错误处理** — API层统一使用 AppError 类包装业务异常，包含错误码和HTTP状态码 ✅
3. **TypeScript严格模式** — 全局启用 strict: true，noImplicitAny 有效拦截了类型隐患 ✅

---

## Improvements（改进建议，按优先级）

> 综合所有发现的问题，给出可执行的改进路线：

### P0 - 本迭代必须完成

1. [ ] 修复 SQL注入漏洞 (`src/auth/login.ts`) — 🔴 Critical
2. [ ] 添加未捕获的 Promise rejection handler (`src/api/users.ts`) — 🟠 High

### P1 - 下迭代前完成

3. [ ] 重构 formatUserData 函数，拆分为职责单一的子函数 — 🟡 Medium
4. [ ] 为所有 API路由添加输入验证中间件 — 🟡 Medium

### P2 - 持续改进

5. [ ] 为核心业务逻辑补充单元测试（当前覆盖率约35%）— 🟡 Medium
6. [ ] 建立 CI pipeline 集成 ESLint + TypeScript check + 单元测试 — 🔵 Low

---

## 综合评分 (Scoring)

> 基于 `references/metrics.md` 的评分标准：

| 维度 | 评分 | 说明 |
|------|:----:|------|
| **安全** | X/10 | <简要说明评分理由> |
| **正确性** | X/10 | ... |
| **性能** | X/10 | ... |
| **可维护性** | X/10 | ... |
| **架构** | X/10 | ... |
| **总体** | **X/10** | **加权平均（安全×3 + 正确性×2.5 + 其他各×1.5）** |

### 评分参考

- **9-10**: 优秀，行业标杆水平
- **7-8**: 良好，有改进空间但整体健康
- **5-6**: 一般，存在需要关注的问题
- **3-4**: 较差，建议全面重构
- **0-2**: 危险，存在严重安全隐患

---

## 附录 (Appendix)

### 审查工具辅助信息（如有）

```bash
# 运行过的静态分析命令
npx eslint src/ --max-warnings=0
npx tsc --noEmit
npm audit
```

### 参考链接

- [OWASP Top 10 2024](https://owasp.org/www-project-top-ten/)
- [项目编码规范文档](./CONTRIBUTING.md)
- [相关 Issue / Ticket](<链接>)
```

---

## 快速报告模式（PR Review 精简版）

当审查 PR/MR 时，可使用以下精简格式：

```markdown
## Code Review: <PR标题>

**变更文件**: X个 | **代码行数**: +XXX / -YYY

### 🔴🟠 High Priority Issues (必须解决才能合并)

1. **[安全] SQL注入风险** — `src/auth/login.ts:42`
   - 字符串拼接SQL查询 → 改为参数化查询
   
2. **[正确性] Promise未捕获** — `src/api/users.ts:156`
   - 缺少 try-catch，可能导致进程崩溃

### 🟡 Medium Issues (建议修复)

3. **[可维护性] 函数过长** — `src/utils/format.ts:23-67`（89行）
4. **[测试] 缺少边界条件覆盖** — `src/utils/validate.ts`

### ✅ Good Practices

5. TypeScript strict mode 使用得当
6. API错误处理统一规范

### Verdict

> 🟢 **Approve with comments** (修复🔴🟠后可合并)
> 🔴 **Request changes** (存在必须修复的问题)
> 💬 **Discuss** (有架构层面的疑问需要讨论)
```
