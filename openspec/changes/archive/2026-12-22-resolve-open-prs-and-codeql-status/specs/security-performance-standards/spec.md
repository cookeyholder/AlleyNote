## ADDED Requirements

### Requirement: Independent CI and CodeQL Execution (獨立的 CI 與 CodeQL 執行)
CI/CD 工作流程（`Continuous Integration`、`E2E Tests`、`Security Audit`）MUST NOT 在失敗時取消同一個 commit 的其他獨立工作流程（包含 `CodeQL` 自動掃描），以避免產生誤導性的掃描失敗狀態。

#### Scenario: E2E failure does not cancel CodeQL
- **WHEN** `E2E Tests` 工作流程在某個 PR 或 `main` 分支上執行失敗
- **THEN** 工作流程不得呼叫 `gh run cancel` 中斷其他正在執行的工作流程，`CodeQL` 與 `Continuous Integration` 必須能夠完整執行並回報各自的真實狀態

#### Scenario: Least-privilege workflow permissions
- **WHEN** 檢視 `ci.yml`、`e2e-tests.yml`、`security.yml` 的 `permissions` 設定
- **THEN** 這些工作流程不得包含僅為跨工作流程取消而存在的 `actions: write` 權限

### Requirement: E2E Browser Compatibility on CI Runners (E2E 瀏覽器與 CI Runner 相容性)
`tests/e2e/package.json` 與 `tests/e2e/package-lock.json` 中的 Playwright 版本 MUST 與根目錄保持一致並支援目前 GitHub `ubuntu-latest` runner 環境（Ubuntu 26.04）。

#### Scenario: Install Playwright Chromium on ubuntu-latest
- **WHEN** CI 的 `E2E Tests` 工作流程在 `ubuntu-latest` 上執行 `npx playwright install --with-deps chromium`
- **THEN** 指令必須成功安裝 Chromium 與相依套件，不得回報 OS 不支援錯誤
