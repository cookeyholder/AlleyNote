# Proposal

## Why

GitHub Actions 的 `Security Audit` 工作流程（run `50873264278`，job `157025400276`）在執行 `composer audit --format=json --no-dev` 時失敗（exit code 1），偵測到 `backend/composer.lock` 中 8 個生產相依套件存在已知安全漏洞（包含多項 High 嚴重性漏洞，如 SQL injection、CRLF command injection、YAML DoS、路徑逃逸、HTTP Proxy header 偽造等）。此外，失敗時產生報告的步驟使用了錯誤的 `jq` 路徑（`.advisories[]` 而非 `.advisories[][]`），導致報告腳本拋出 `Cannot index array with string "title"` 錯誤而無法正確列出 PHP 漏洞。

## What Changes

- 升級 `backend/composer.lock`（必要時同步調整 `backend/composer.json` 版本約束）中的 8 個受影響 PHP 相依套件至不含已知安全漏洞的版本：
  - `cakephp/database`（`5.3.7` → `>=5.3.9` 或 `>=5.4.5`）
  - `guzzlehttp/guzzle`（`7.15.2` → `>=7.19.1`）
  - `guzzlehttp/psr7`（`2.13.0` → `>=2.13.4`）
  - `predis/predis`（`v3.5.1` → `>=3.8.1`）
  - `symfony/config`（`v8.1.1` → `>=8.1.11`）
  - `symfony/filesystem`（`v8.1.0` → `>=8.1.11`）
  - `symfony/yaml`（`v8.1.9` → `>=8.1.11`）
  - `vlucas/phpdotenv`（`v5.6.4` → `>=5.8.1`）
- 修正 `.github/workflows/security.yml` 中 `Create security report` 步驟的 `jq` 查詢語法，由 `.advisories[]` 修正為 `.advisories[][]`，確保失敗報告能正確輸出每項漏洞。

## Capabilities

### New Capabilities

（無新增 capability）

### Modified Capabilities

- `security-performance-standards`: 補充 `Secure Dependencies (安全的相依套件)` 的驗證場景，確保 Composer `--no-dev` 安全稽核無已知漏洞，且 CI 安全報告能正確解析 `composer audit --format=json` 的巢狀結構。

## Impact

- 受影響檔案：`backend/composer.lock`、`backend/composer.json`（若需放寬約束）、`.github/workflows/security.yml`
- 受影響系統：後端 PHP 執行時期相依套件與 CI `Security Audit` 工作流程
- 相容性：全部為相依套件 patch/minor 安全升級，不預期有破壞性 API 變更；需透過完整測試套件（PHPUnit、PHPStan、PHP-CS-Fixer）驗證。
