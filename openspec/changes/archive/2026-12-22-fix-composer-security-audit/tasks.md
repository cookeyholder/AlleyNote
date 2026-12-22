# Tasks

## 1. 升級受影響的 Composer 相依套件

- [x] 1.1 使用 Docker（`composer:2`）於 `backend/` 對 8 個受影響套件執行 `composer update cakephp/database guzzlehttp/guzzle guzzlehttp/psr7 predis/predis symfony/config symfony/filesystem symfony/yaml vlucas/phpdotenv --with-all-dependencies --no-interaction`，並確認 `backend/composer.lock` 中各套件皆已升級至安全版本（`cakephp/database >=5.3.9`、`guzzlehttp/guzzle >=7.19.1`、`guzzlehttp/psr7 >=2.13.4`、`predis/predis >=3.8.1`、`symfony/config >=8.1.11`、`symfony/filesystem >=8.1.11`、`symfony/yaml >=8.1.11`、`vlucas/phpdotenv >=5.8.1`）
- [x] 1.2 執行 `composer audit --format=json --no-dev` 與 `composer audit`，確認兩者皆以 exit code 0 結束且無任何未修復漏洞

## 2. 修正 Security Audit 工作流程報告解析

- [x] 2.1 將 `.github/workflows/security.yml` 中 `Create security report` 步驟的 `jq` 路徑由 `.advisories[]` 修正為 `.advisories[][]`，並以模擬的 Composer audit JSON 輸出執行該 `jq` 表達式驗證可正確輸出漏洞清單且無錯誤

## 3. 回歸與靜態分析驗證

- [x] 3.1 於 `composer:2`（PHP 8.5.11）Docker 環境執行後端檢查（`composer analyse`、`composer cs-check`、`composer test`），確認升級後的相依套件未造成靜態分析、程式碼風格或測試迴歸（並已確認 `backend/composer.lock` 中所有套件皆相容 PHP 8.4）
- [x] 3.2 檢視 `git diff --stat` 與 `openspec validate fix-composer-security-audit --strict`，確認變更範圍最小且 OpenSpec 規格驗證通過
