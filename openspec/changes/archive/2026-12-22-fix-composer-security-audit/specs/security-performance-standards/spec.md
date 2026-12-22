# Spec Delta

## MODIFIED Requirements

### Requirement: Secure Dependencies (安全的相依套件)
系統絕對不能 (MUST NOT) 使用含有已知「高 (High)」或「極高 (Critical)」嚴重性漏洞的相依套件。

#### Scenario: Vulnerability scan (漏洞掃描)
- **WHEN (當)** CI/CD 流程執行相依套件掃描時
- **THEN (則)** 必須通過測試，且未回報任何高或極高嚴重性的漏洞

#### Scenario: Composer production dependency audit (Composer 生產相依套件稽核)
- **WHEN** CI/CD 的 `Security Audit` 工作流程執行 `composer audit --format=json --no-dev` 時
- **THEN** 指令必須以 exit code 0 結束，且 `advisories` 物件為空，無任何受影響的 PHP 生產相依套件漏洞

#### Scenario: Security report generation parses nested advisories (安全報告正確解析巢狀漏洞陣列)
- **WHEN** `Security Audit` 工作流程在失敗時執行 `Create security report` 步驟並解析 `composer audit --format=json` 輸出
- **THEN** `jq` 必須遍歷 `.advisories[][]` 以輸出每筆漏洞的套件名稱、受影響版本與標題，不得因索引陣列而發生錯誤
