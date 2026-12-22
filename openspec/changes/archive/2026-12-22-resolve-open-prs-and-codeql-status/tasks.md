## 1. 建立分支與前置確認

- [x] 1.1 由最新 `main` 建立新分支（例如 `fix/resolve-open-prs-and-codeql`）

## 2. 修正 CI/CD 工作流程與 CodeQL 被中斷問題

- [x] 2.1 移除 `.github/workflows/e2e-tests.yml` 中重複的兩個 `Cancel other workflows on failure` 步驟與 `actions: write` 權限
- [x] 2.2 移除 `.github/workflows/ci.yml` 與 `.github/workflows/security.yml` 中的 `Cancel other workflows on failure` 步驟與 `actions: write` 權限

## 3. 升級前端與 E2E npm 相依套件（PR #184、#185、#186）

- [x] 3.1 升級根目錄 `package.json` 的 `@playwright/test`、`playwright` 至 `^1.66.0` 與 `prettier` 至 `^3.10.3`，並更新 `package-lock.json`
- [x] 3.2 升級 `tests/e2e/package.json` 的 `@playwright/test` 至 `^1.66.0`，並更新 `tests/e2e/package-lock.json`（修正 Ubuntu 26.04 Playwright Chromium 安裝失敗）
- [x] 3.3 執行 `npm run lint` 檢查格式；若有 Prettier 3.10.x 格式差異則執行 `npm run lint:fix` 並確認通過

## 4. 升級後端 Composer 相依套件（PR #171–#175）

- [x] 4.1 確認 `predis/predis`（#174）在 `main` 已是 `v3.8.2`（高於 PR 的 `3.7.0`），維持現狀不降版
- [x] 4.2 升級 `ezyang/htmlpurifier`（#172）、`firebase/php-jwt`（#173）、`ramsey/uuid`（#175）至目標安全版本並更新 `backend/composer.lock`
- [x] 4.3 評估並升級 `guzzlehttp/guzzle`（#171）至 `^8.3.1`（或依相容性檢查結果決定保留最新 `7.x`），並更新 `backend/composer.json` / `backend/composer.lock`
- [x] 4.4 透過 Docker PHP 8.4 / Composer 環境執行 `composer audit`、`composer analyse`（PHPStan Level 10）、`composer cs-check` 與 `composer test`（依本機環境驗證結果記錄）

## 5. 驗證與交付準備

- [x] 5.1 檢查 `git status` 與 `git diff` 確認變更範圍僅涵蓋上述修正與 OpenSpec 文件
- [x] 5.2 確認 `openspec validate resolve-open-prs-and-codeql-status` 通過
- [x] 5.3 彙整各 Dependabot PR（#171–#175、#184–#186）與 CodeQL 狀態根因處理結果
