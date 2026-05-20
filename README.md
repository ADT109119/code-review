# Code Review Agent · Parallelized Code Review

English | [繁體中文](README-zh.md)

![Code Review Agent Cover](assets/cover.png)

`code-review` is a **parallelized code review agent skill** designed for modern large-scale project development. Utilizing the parallel task processing capabilities of AI Agents, it analyzes large-scale codebases in a very short time across multiple dimensions, outputting structured, quantified, and actionable high-quality code review reports.

---

## 🌟 Key Highlights

*   ⚡ **Parallel First, Double the Efficiency**: Automatically breaks the review scope into multiple independent sub-tasks, reviewing multiple modules/files in parallel. Results are merged and deduplicated in the main context, bypassing the input context limits and speed constraints of traditional serial AI reviews.
*   🎯 **Multi-Dimensional Scanning**: Covers six critical dimensions: "Security, Correctness, Performance, Maintainability, System Architecture, and Unit Testing" to ensure no blind spots.
*   📊 **Quantified Scoring Model**: Introduces a weighted scoring formula combined with metrics like cyclomatic complexity, cognitive complexity, duplication rate, and test coverage to generate an intuitive quality rating (0-10 scale).
*   🔧 **Actionable & Clear Comparisons**: All findings are labeled with severity levels, accompanied by precise "file locations," "root cause analysis," "Before/After code diffs," and a prioritized remediation list (P0/P1/P2).
*   🌐 **Multi-Language Support**: Tailored best-practice review rules for JavaScript/TypeScript, Python, Go, Rust, and Java/Kotlin.

---

## 📂 Project Directory Structure

The project has a modular structure separating guidelines, checklists, metrics, and templates:

```text
code-review/
├── README.md                  # Project documentation (English default - this file)
├── README.zh-CN.md            # Project documentation (Traditional Chinese)
├── SKILL.md                   # Core Agent prompt guidelines and workflow definitions
├── project-structure.md       # Project architecture and file description map
├── assets/
│   └── cover.png              # Project cover artwork (cropped to 21:9)
├── examples/
│   └── sample-report.md       # Sample code review report (Node.js/TS project)
└── references/
    ├── checklist.md           # Multi-dimensional and language-specific checklist
    ├── metrics.md             # Code quality scoring formulas, thresholds, and metrics
    └── report-template.md     # Standardized detailed and PR review templates
```

---

## 🛠️ Usage Guide & Prompt Templates

In any AI Agent environment that supports this skill (e.g. Antigravity), you can trigger the Code Review function using these keywords or commands:

### Trigger Keywords
> `code review`, `代码审查`, `代码评审`, `PR review`, `代码检视`, `静态分析`

### 1. PR/MR Change Review
For checking modified code in a Pull Request for safety and quality.
```text
Please review this PR: <PR link or diff content>
```

### 2. Full Repository Audit
For a comprehensive health scan of the entire project to detect architectural and performance bottlenecks.
```text
Please audit this project comprehensively, focusing on security and performance, and format the output according to references/report-template.md.
```

### 3. Security Audit
Focusing on the OWASP Top 10 vulnerabilities, credential leaks, SQL injections, XSS, etc.
```text
Conduct a security code review checking OWASP Top 10, especially input validation, authentication, and sensitive data exposure.
```

### 4. Performance Audit
To identify database N+1 queries, memory leaks, unreleased resources, and CPU-intensive algorithms.
```text
Review the project for performance bottlenecks, especially database query efficiency and memory leaks, and provide optimization code diffs.
```

### 5. Modular / Directory Review
To conduct a granular review on specific subdirectories or modules.
```text
Review the code quality of src/auth/ and src/api/, checking correctness and maintainability.
```

---

## 📐 Scoring Mechanism & Standards

The review report generates a comprehensive quality score (out of 10), computed using the following weighted model:

$$\text{Overall Score} = \frac{\text{Security} \times 3.0 + \text{Correctness} \times 2.5 + \text{Performance} \times 1.5 + \text{Maintainability} \times 1.5 + \text{Architecture} \times 1.5 + \text{Testing} \times 1.0}{10.0} + \text{Bonus Points} (\text{max } 10.0)$$

*   🔴 **Critical Issues**: High security risk or potential system crashes, deducting 1.5 to 3.0 points from the corresponding dimension.
*   🟠 **High Issues**: Functional bugs or resource leaks, deducting 1.0 point.
*   🟡 **Medium Issues**: Code duplication, excessive length, or minor performance bottlenecks, deducting 0.5 points.
*   🔵 **Low Issues**: Poor naming conventions, magic numbers, etc., deducting 0.25 points.
*   ➕ **Bonus Points**: Test coverage $>80\%$ ($+0.3$), complete CI pipeline ($+0.2$), strict type checking enabled ($+0.1$), zero Critical/High issues ($+0.3$).

Refer to [references/metrics.md](references/metrics.md) for full scoring details.

---

## 📝 Sample Review Report

A complete sample report checking an E-Commerce API is available, illustrating findings like SQL injections, unhandled exceptions, and N+1 queries:
*   **👉 View Sample Report: [examples/sample-report.md](examples/sample-report.md)**

---

## ⚖️ License

Licensed under the **[MIT License](LICENSE)**.
