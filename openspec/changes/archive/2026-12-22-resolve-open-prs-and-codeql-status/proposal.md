## Why

目前 GitHub 倉庫仍有 8 個未合併的 Dependabot PR（#171–#175、#184–#186）與 CodeQL 自動設定狀態頁面上的 `javascript-typescript` 執行錯誤（`unsuccessful execution, exit code: 0`）。經查證：

1. **Dependabot PRs（8 個）**：包含前端開發工具（`@playwright/test`、`playwright`、`prettier`）與後端 Composer 相依套件（`guzzlehttp/guzzle`、`ezyang/htmlpurifier`、`firebase/php-jwt`、`predis/predis`、`ramsey/uuid`）。其中 #174（`predis/predis` 3.7.0）已被 `main` 的 `v3.8.2`（PR #187）涵蓋；#171 將 `guzzlehttp/guzzle` 從 `7.x` 升至 `8.3.1` 需確認相容性。
2. **CodeQL 狀態錯誤與 E2E 失敗根因**：CodeQL 本身沒有任何未修復告警（16 筆歷史告警皆為 `fixed`）。錯誤源自 `tests/e2e/package-lock.json` 仍鎖定在 Playwright `1.56.0`，在 GitHub `ubuntu-latest`（Ubuntu 26.04）runner 上無法安裝 Chromium 導致 E2E Tests 失敗；而 `.github/workflows/e2e-tests.yml`（以及 `ci.yml`、`security.yml`）中存在跨工作流程取消邏輯（`Cancel other workflows on failure`），且在 `e2e-tests.yml` 中重複定義了兩次，導致 E2E 失敗時直接取消進行中的 CodeQL 與 CI 掃描，使 CodeQL 上傳 `codeql-failed-run.sarif` 並在狀態頁面顯示失敗。

本變更旨在以單一 PR 一次解決上述所有問題。

## What Changes

- **升級根目錄 npm 開發相依套件**（對應 PR #184、#185、#186）：
  - `@playwright/test`：`^1.64.0`（locked `1.64.1`）→ `^1.66.0`
  - `playwright`：`^1.64.0`（locked `1.64.1`）→ `^1.66.0`
  - `prettier`：`^3.9.10` → `^3.10.3`
  - 以 Prettier 3.10.x 驗證並修正必要的格式差異。
- **升級 `tests/e2e` Playwright 版本**（修正 Ubuntu 26.04 E2E Chromium 安裝失敗）：
  - `tests/e2e/package.json`：`@playwright/test` 從 `^1.40.0`（locked `1.56.0`）升級至 `^1.66.0`，並同步更新 `tests/e2e/package-lock.json`。
- **整合並處理後端 Composer 相依套件 PR**（對應 PR #171、#172、#173、#174、#175）：
  - `guzzlehttp/guzzle`（#171）：`^7.15.1`（locked `7.19.1`）→ 評估並升級至 `^8.3.1`（含 `guzzlehttp/psr7`、`guzzlehttp/promises`）。若發現與現有套件或測試不相容，將於 PR 說明中明確記錄原因並保留最新 `7.x` 安全版本。
  - `ezyang/htmlpurifier`（#172）：`v4.19.0` → `v4.19.1`（或最新 `4.19.x`）
  - `firebase/php-jwt`（#173）：`v7.1.0` → `v7.2.1`（或最新 `7.x`）
  - `predis/predis`（#174）：`main` 已是 `v3.8.2`（高於 PR 的 `3.7.0`），不降版，記錄於 PR 說明中供關閉。
  - `ramsey/uuid`（#175）：`4.9.3` → `4.9.4`（或最新 `4.9.x`）
- **移除跨工作流程取消邏輯**（修正 CodeQL 被中斷導致狀態頁面錯誤）：
  - 移除 `.github/workflows/e2e-tests.yml` 中重複的兩個 `Cancel other workflows on failure` 步驟與不必要的 `actions: write` 權限。
  - 移除 `.github/workflows/ci.yml` 與 `.github/workflows/security.yml` 中的 `Cancel other workflows on failure` 步驟與 `actions: write` 權限，確保單一工作流程失敗不會中斷 CodeQL 或其他獨立檢查。

## Capabilities

### New Capabilities

（無新增能力）

### Modified Capabilities

- `security-performance-standards`: 新增 CI/CD 獨立執行與 CodeQL 不被其他工作流程中斷的規範，確保安全掃描狀態準確反映實際程式碼狀態。

## Impact

- `package.json`, `package-lock.json`
- `tests/e2e/package.json`, `tests/e2e/package-lock.json`
- `backend/composer.json`, `backend/composer.lock`
- `.github/workflows/e2e-tests.yml`, `.github/workflows/ci.yml`, `.github/workflows/security.yml`
- 受影響的 GitHub PR：#171、#172、#173、#174、#175、#184、#185、#186
- CodeQL 自動設定掃描狀態（`javascript-typescript`）
