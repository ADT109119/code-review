# Code Review Agent · 通用平行化代碼審查

[English](README.md) | 繁體中文

![Code Review Agent Cover](assets/cover.png)

`code-review` 是一個為現代大型專案開發設計的**通用平行化代碼審查 Agent Skill**。它基於 AI Agent 的並行任務處理能力，能夠在極短的時間內對大規模代碼庫進行多維度分析，並輸出結構化、量化、行動導向的高質量代碼審查（Code Review）報告。

---

## 🌟 核心亮點

*   ⚡ **並行優先，效率翻倍**：自動將審查範圍拆分為多個互不干擾的子任務，並行分析多個模組/文件，最後於主上下文整合並去重，徹底擺脫傳統串行 AI 審查長文本限制與慢速問題。
*   🎯 **多維度全方位掃描**：覆蓋「安全、正確性、性能、可維護性、系統架構、單元測試」六大關鍵維度，確保代碼無死角審查。
*   📊 **量化質量指標評分**：引入加權評分公式，結合圈複雜度、認知複雜度、重複代碼率與測試覆蓋率等指標，生成直觀的質量評級（0-10 分）。
*   🔧 **行動導向，對比明確**：所有發現的問題均標註嚴重等級，並提供清晰的「問題位置」、「根本原因分析」、「Before/After 修復代碼對比」與「優先級代碼修復待辦事項 (P0/P1/P2)」。
*   🌐 **多語言支援**：為 JavaScript/TypeScript、Python、Go、Rust、Java/Kotlin 提供針對性的語言特定最佳實踐審查規則。

---

## 📂 專案目錄結構

本專案結構清晰，將審查指南、具體清單、度量標準與報告模板進行了模組化拆分：

```text
code-review/
├── README.md                  # 專案說明文件（預設英文）
├── README.zh-CN.md            # 專案說明文件（繁體中文 - 本檔案）
├── SKILL.md                   # 核心 Agent 引導提示詞與流程定義
├── project-structure.md       # 專案檔案架構與功能對照表
├── assets/
│   └── cover.png              # 專案視覺封面（裁切為 21:9）
├── examples/
│   └── sample-report.md       # 完整的審查報告輸出範例（Node.js/TS 專案）
└── references/
    ├── checklist.md           # 六大維度與多語言專屬代碼審查清單
    ├── metrics.md             # 代碼質量評分模型、指標閾值與計算公式
    └── report-template.md     # 標準詳細報告與 PR 審查報告模板
```

---

## 🛠️ 使用指南與 Prompt 範本

在支持該 Skill 的 AI Agent（如 Antigravity）環境中，您可以直接使用以下觸發詞或指令來啟用 Code Review 功能：

### 觸發關鍵詞
> `code review`, `代碼審查`, `代碼評審`, `PR review`, `代碼檢視`, `靜態分析`

### 1. PR/MR 變更審查 (PR/MR Review)
用於快速檢查 Pull Request 中的修改內容是否符合安全與質量標準。
```text
你幫我 review 這個 PR：<PR 鏈接或 diff 內容>
```

### 2. 全量代碼審查 (Full Repository Audit)
對整個專案進行全面健康檢查，深入排查潛在的架構與性能缺陷。
```text
幫我全面審查這個項目，重點關注安全和性能，並按照 references/report-template.md 格式輸出報告。
```

### 3. 安全專項審查 (Security Audit)
聚焦 OWASP Top 10 安全漏洞，排查密鑰洩露、SQL 注入、XSS 等安全隱患。
```text
做一次安全代碼審查，檢查 OWASP Top 10，特別是輸入驗證、認證機制與敏感數據暴露。
```

### 4. 性能專項審查 (Performance Audit)
排查資料庫 N+1 查詢、記憶體洩漏、未釋放資源與耗時演算法。
```text
審查項目的性能問題，特別是數據庫查詢效能和內存洩漏風險，給予優化前後代碼對比。
```

### 5. 模組化審查 (Modular / Directory Review)
針對特定子目錄或核心功能模組進行細緻化審查。
```text
審查 src/auth/ 和 src/api/ 兩個模組的代码質量，排查正確性與可維護性維度。
```

---

## 📐 評分機制與標準

審查報告會給出一個綜合質量評分（滿分 10 分），其計算法則基於以下加權模型：

$$\text{總體評分} = \frac{\text{安全} \times 3.0 + \text{正確性} \times 2.5 + \text{性能} \times 1.5 + \text{可維護性} \times 1.5 + \text{架構} \times 1.5 + \text{測試} \times 1.0}{10.0} + \text{加分項} (\text{上限 } 10.0)$$

*   🔴 **Critical 問題**：嚴重影響安全性或導致 Crash，每次扣除該維度 1.5 至 3.0 分。
*   🟠 **High 問題**：顯著功能缺陷或資源洩漏，每次扣除該維度 1.0 分。
*   🟡 **Medium 問題**：代碼重複、過長或輕微性能瓶頸，扣除 0.5 分。
*   🔵 **Low 問題**：命名不佳、魔法數字等，扣除 0.25 分。
*   ➕ **加分項**：測試覆蓋率 $>80\%$ ($+0.3$)、完整 CI 流程 ($+0.2$)、嚴格類型檢查啟用 ($+0.1$)、零 Critical/High 問題 ($+0.3$)。

詳細評分規則請參閱 [references/metrics.md](references/metrics.md)。

---

## 📝 審查報告範例

我們提供了一份針對 E-Commerce API 專案進行審查所產出的完整報告，展示了實際發現的 SQL 注入、未捕獲 Exception、N+1 查詢等問題的詳細報告格式，歡迎參考：
*   **👉 點擊查看：[範例報告 - sample-report.md](examples/sample-report.md)**

---

## ⚖️ 授權協議

本專案採用 **[MIT License](LICENSE)** 進行授權。
