# OAuth for Agent 繁體中文入門指南與互動網頁

本專案收錄 OAuth for Agents 相關概念、IETF 標準草案與情境導覽的繁體中文整理，包含清晰寫作文件、架構圖解，以及可離線執行的單頁互動式 HTML 網頁。

## 檔案總覽

### 文件與圖解
- [oauth_for_agent.md](./oauth_for_agent.md) — OAuth for Agent 核心概念、具體例子與角色／名詞／協議整理（依 ASD-STE100 清晰寫作原則撰寫）
- [oauth_for_agent_diagram.jpg](./oauth_for_agent_diagram.jpg) — OAuth for Agent 五大元件與流程運作圖
- [doc.md](./doc.md) — 原始參考標準與文件連結清單

### 單頁互動教學網頁（離線單一 `.html` 檔）
- [oauth_for_agent_explainer.html](./oauth_for_agent_explainer.html) — OAuth for Agent 總覽、角色／名詞／協議分類與外洩風險模擬器
- [transaction_tokens_explainer.html](./transaction_tokens_explainer.html) — Transaction Tokens（交易憑證）與內部接力風險模擬器
- [id_jag_explainer.html](./id_jag_explainer.html) — Identity Assertion JWT Authorization Grant（ID-JAG）跨系統授權與治理模擬器
- [agent_as_itself_explainer.html](./agent_as_itself_explainer.html) — Scenario 00：代理人以自身身分執行（Agent as Itself）
- [scenarios_00_01_explainer.html](./scenarios_00_01_explainer.html) — Scenario 00 與 Scenario 01 對照（代表自己 vs 代表使用者）
- [unknown_service_explainer.html](./unknown_service_explainer.html) — Scenario 02：連上從未註冊過的陌生服務（RFC 9728 / RFC 8414 / Client ID Metadata / SSRF & Mix-up 防禦）
- [saying_what_it_will_do_explainer.html](./saying_what_it_will_do_explainer.html) — Scenario 03：清楚說明它要做什麼（RFC 9396 Rich Authorization Requests）
