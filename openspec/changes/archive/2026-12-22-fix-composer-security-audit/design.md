# Design

## Context

詳見 `proposal.md` 的 Why 說明。目前 `backend/composer.lock` 鎖定的 8 個生產相依套件皆在 `composer audit --format=json --no-dev` 的漏洞報告中：

| 套件 | 目前版本 | 直接/間接相依 | 最低修復版本需求 |
|---|---|---|---|
| `cakephp/database` | `5.3.7` | 間接（透過 `robmorgan/phinx`） | `>=5.3.9` 或 `>=5.4.5` |
| `guzzlehttp/guzzle` | `7.15.2` | 直接（`^7.15.1`） | `>=7.19.1` |
| `guzzlehttp/psr7` | `2.13.0` | 間接（透過 `guzzlehttp/guzzle`） | `>=2.13.4` |
| `predis/predis` | `v3.5.1` | 直接（`^3.4`） | `>=3.8.1` |
| `symfony/config` | `v8.1.1` | 間接（透過 `robmorgan/phinx`） | `>=8.1.11` |
| `symfony/filesystem` | `v8.1.0` | 間接（透過 `robmorgan/phinx` 等） | `>=8.1.11` |
| `symfony/yaml` | `v8.1.9` | 間接（透過 `robmorgan/phinx` 等） | `>=8.1.11` |
| `vlucas/phpdotenv` | `v5.6.4` | 直接（`^5.6`） | `>=5.8.1` |

所有受影響套件的 `composer.json` 約束（`^7.15.1`, `^3.4`, `^5.6`）皆允許透過 `composer update --with-all-dependencies` 升級至無漏洞版本，無須變更主版本號。

另外，`.github/workflows/security.yml` 的 `Create security report` 步驟使用：
`composer audit --format=json | jq -r '.advisories[] | "- **\(.packageName)** (\(.affectedVersions)): \(.title)"'`
由於 Composer 的 JSON 格式為 `{"advisories": {"<pkg>": [{...}, ...]}}`，`.advisories[]` 回傳的是陣列而非物件，導致 `jq` 報錯。

## Goals / Non-Goals

**Goals:**
- 將上述 8 個 PHP 生產相依套件升級至安全版本，使 `composer audit --format=json --no-dev` 與 `composer audit` 皆通過。
- 修正 `.github/workflows/security.yml` 中 `jq` 解析 `.advisories[][]` 的錯誤。
- 維持最小 diff，不無故升級與本次漏洞無關的主版本套件。

**Non-Goals:**
- 不修改商業邏輯程式碼（除非相依套件升級導致測試/靜態分析不相容）。
- 不調整 Node.js/npm 相依套件（此次失敗發生在 Composer 步驟，npm 步驟被跳過）。
- 不修改 CI workflow 的其他步驟（例如 `actions/checkout@v4` 的 Node 20 deprecation 警告）。

## Decisions

1. **以 Docker 執行 `composer update` 與驗證**
   - 本機環境未安裝 `php` 與 `composer`，但具備 Docker；使用 `composer:2`（搭配 PHP 8.4）容器執行精準的 `composer update`、`composer audit` 與後續檢查。
   - 替代方案：手動編輯 `composer.lock` — 風險過高且無法保證 `content-hash` 與相依圖一致，故不採用。

2. **針對 8 個受影響套件執行精準升級，並視需要提高 `composer.json` 下限約束**
   - 先執行：
     `composer update cakephp/database guzzlehttp/guzzle guzzlehttp/psr7 predis/predis symfony/config symfony/filesystem symfony/yaml vlucas/phpdotenv --with-all-dependencies --no-interaction`
   - 若直接相依套件升級後無衝突，保持 `composer.json` 最小變動或更新下限避免回退；若發生約束衝突再視實際輸出調整。

3. **修正 `.github/workflows/security.yml` 的 `jq` 查詢**
   - 將 `.advisories[]` 改為 `.advisories[][]`，使每個套件底下多筆漏洞都能逐一格式化輸出。

## Risks / Trade-offs

- **[Risk] 套件 patch/minor 升級可能改變內部行為或觸發 PHPStan Level 10 型別提示變化** → 升級後於 PHP 8.4 環境執行 `composer check-all`（PHPStan + PHP-CS-Fixer + PHPUnit）驗證。
- **[Risk] `composer.lock` 更新時可能連帶更新部分間接相依套件** → 僅對目標 8 個套件執行 `composer update` 搭配 `--with-all-dependencies`，並在完成後檢視 `git diff --stat`。
- **[Risk] `composer audit --no-dev` 通過但完整 `composer audit` 仍有 dev 漏洞** → 兩者皆執行確認。
