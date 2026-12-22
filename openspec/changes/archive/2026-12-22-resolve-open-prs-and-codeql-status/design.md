## Context

目前 `main` 分支（commit `7a2c70d`）已合併 PR #187（Composer 安全漏洞修正與 jq 報告解析修正），但 GitHub 上仍有：
1. 8 個開啟中的 Dependabot PR（#171–#175、#184–#186）
2. CodeQL 自動設定狀態頁面顯示 `javascript-typescript` 的 `unsuccessful execution, exit code: 0` 錯誤

經由 GitHub API 與 Actions logs 確認：
- CodeQL 本身沒有任何未解決的告警（16 筆歷史告警皆為 `fixed`）。
- 造成 CodeQL 錯誤的連鎖反應為：
  1. `tests/e2e/package-lock.json` 鎖定 Playwright `1.56.0`，在 `ubuntu-latest`（Ubuntu 26.04）上執行 `npx playwright install --with-deps chromium` 直接失敗。
  2. `e2e-tests.yml` 失敗時執行了重複兩次的 `Cancel other workflows on failure` 步驟，取消了進行中的 `CodeQL` 與 `Continuous Integration` 工作流程。
  3. `CodeQL` 被強制中斷後上傳 `codeql-failed-run.sarif`，導致狀態頁面顯示異常。

## Goals / Non-Goals

**Goals:**
- 以單一 PR 處理全部 8 個開啟中的 Dependabot PR 對應版本（或說明已由 `main` 涵蓋）。
- 升級 `tests/e2e` 的 Playwright 至 `^1.66.0`，修正 Ubuntu 26.04 runner 上的 Chromium 安裝失敗。
- 移除 `e2e-tests.yml`、`ci.yml`、`security.yml` 中的跨工作流程取消邏輯與 `actions: write` 權限，確保 `CodeQL` 不再被其他工作流程中斷。
- 確認本機與 CI 工具（Prettier、Composer audit、PHPStan、PHP-CS-Fixer、PHPUnit）皆可通過或明確記錄環境限制。

**Non-Goals:**
- 不修改與相依套件升級無關的商業邏輯或架構。
- 不啟用或停用 GitHub CodeQL Default Setup 本身；只需消除被 E2E 取消導致的假失敗，讓下次 push / PR 的 CodeQL 正常完成即可。

## Decisions

### 1. 前端 / E2E npm 升級策略
- 根目錄 `package.json`：將 `@playwright/test` 與 `playwright` 升至 `^1.66.0`（對應 PR #184、#186），`prettier` 升至 `^3.10.3`（對應 PR #185），並重新產生 `package-lock.json`。
- `tests/e2e/package.json`：將 `@playwright/test` 從 `^1.40.0`（locked `1.56.0`）升至 `^1.66.0`，並重新產生 `tests/e2e/package-lock.json`，徹底解決 Ubuntu 26.04 不支援 Playwright 1.56.0 的問題。
- 執行 `npm run lint`（若有 Prettier 3.10.x 格式差異則執行 `npm run lint:fix`）。

### 2. 後端 Composer 升級策略
- 針對 5 個 Composer Dependabot PR：
  - `ezyang/htmlpurifier`（#172）：升級至 `4.19.1`（或最新 `4.19.x`）
  - `firebase/php-jwt`（#173）：升級至 `7.2.1`（或最新 `7.x`）
  - `predis/predis`（#174）：`main` 已是 `v3.8.2`（高於 PR 的 `3.7.0`），維持現狀不降版
  - `ramsey/uuid`（#175）：升級至 `4.9.4`（或最新 `4.9.x`）
  - `guzzlehttp/guzzle`（#171）：先確認 `composer` 在 Docker PHP 8.4 環境下是否能安全升級至 `^8.3.1`（會連帶將 `guzzlehttp/psr7` 升至 `^3.2`、`guzzlehttp/promises` 升至 `^3.1`）。本專案直接使用 `GuzzleHttp\Client`、`GuzzleHttp\Exception\RequestException`、`GuzzleHttp\Psr7\Response`、`GuzzleHttp\Psr7\UploadedFile`、`GuzzleHttp\Psr7\ServerRequest`。升級後透過 PHPStan Level 10、PHP-CS-Fixer、PHPUnit 與 Composer audit 驗證相容性。
- 本機未安裝 PHP/Composer CLI，因此使用 `docker run` 搭配官方 PHP 8.4 / Composer 映像執行更新與檢查（若無快取或網路問題則清楚記錄）。

### 3. CI/CD 工作流程修正
- 移除 `.github/workflows/e2e-tests.yml` 中重複的 `Cancel other workflows on failure (E2E)`（lines 161-167）與 `Cancel other workflows on failure`（lines 231-237），並移除 `permissions.actions: write`。
- 移除 `.github/workflows/ci.yml` 中的 `Cancel other workflows on failure (audit)` 與 `permissions.actions: write`。
- 移除 `.github/workflows/security.yml` 中的 `Cancel other workflows on failure` 與 `permissions.actions: write`。
- 保留各工作流程自身的 `concurrency.cancel-in-progress: true`（只會取消同一個工作流程、同一個 ref 的舊執行，不會誤殺 CodeQL）。

## Risks / Trade-offs

- **`guzzlehttp/guzzle` 8.x 主版本升級**：連帶升級 `guzzlehttp/psr7` 3.x 與 `guzzlehttp/promises` 3.x，若 PHPStan Level 10 或其他相依套件回報簽章不相容，需視情況調整型別或退回 `7.x` 並在 PR 中說明。
- **Prettier 3.10.x 格式變化**：升級後可能產生少量檔案格式差異，以 `npm run lint:fix` 保持最小變更。
- **Playwright 1.66.0**：在 CI 上首次跑會重建 Playwright cache，且需實際由 GitHub Actions `E2E Tests` 與 `CodeQL` 確認全綠。
