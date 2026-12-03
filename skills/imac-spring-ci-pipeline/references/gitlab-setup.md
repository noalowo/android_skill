# GitLab 設定

## 分支保護

Settings → Repository → Protected branches：

- `main` / `develop`：Allowed to push = No one；Allowed to merge = Maintainers

## Merge Request 守門

Settings → Merge requests：

- 啟用 **Pipelines must succeed**：pipeline 失敗無法 merge
- 啟用 **All threads must be resolved**：review 留言需全部解決
- 不啟用 **Squash commits**：保持線性歷史與作者歸屬

## 何時會跑 pipeline

範本的 `workflow:rules` 行為：

- 分支 push 會跑 branch pipeline。
- 分支已開 MR 時只跑 MR pipeline，不會同一個 commit 跑兩次。

Free tier 的 CI 分鐘有限。只想在 MR 與預設分支跑時，把最後一條 rule 改成 `if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH`，並拿掉中間那條 `when: never`。

## 測試用資料庫

測試要連真的資料庫時，在 `unit-test` job 加 `services`，並用變數把連線位址指到 service 的 alias（不是 `localhost`）。以 PostgreSQL 為例：

```yaml
unit-test:
  stage: test
  services:
    - name: postgres:<版本>
      alias: postgres
  variables:
    POSTGRES_DB: <資料庫名>
    POSTGRES_PASSWORD: ci-password
    SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/<資料庫名>
    SPRING_DATASOURCE_PASSWORD: ci-password
```

- `postgres` image 的版本與正式環境一致，從專案的 `docker-compose.yml` 或部署設定讀。
- `SPRING_DATASOURCE_*` 會覆蓋 `application.properties` 的對應設定。專案若用自訂的環境變數帶密碼（例如 `${DB_PASSWORD}`），改設那個變數。
- 這組帳密只存在於 job 的臨時容器，直接寫在 `.gitlab-ci.yml` 即可，不需要設成 CI/CD Variable。
- 測試用 H2 等內嵌資料庫或 Testcontainers 時不需要這段；Testcontainers 需要 runner 提供 Docker，另見 `references/limitations.md`。

## Free tier 的 SAST 行為

本 skill 的 SAST 由 `spotbugs` job（SpotBugs + find-sec-bugs）提供，純 Maven 執行，不受 GitLab tier 限制，會在 pipeline 產出報告 artifact。

GitLab 另有內建 SAST template，但 Free tier 的差異要先讓團隊知道：

| 功能 | Free | Ultimate |
|---|---|---|
| SAST 掃描 job 執行、產出 JSON artifact | 會跑 | 會跑 |
| MR 上顯示「本次新增哪些漏洞」widget | 看不到 | 看得到 |
| Security Dashboard / 漏洞管理 / Advanced SAST | 無 | 有 |

結論：Free tier 用 find-sec-bugs 當 SAST 最實際，報告以 artifact 形式下載查看。若日後升級 Ultimate，再加 `Security/SAST.gitlab-ci.yml` template 取得 MR widget。

## Secret Detection（選用）

GitLab Secret Detection 在 Free tier 完整可用，可在 pipeline 加：

```yaml
include:
  - template: Security/Secret-Detection.gitlab-ci.yml
```

## CI/CD Variables

本 skill 的四個階段不需要任何 CI/CD Variable。正式環境的資料庫密碼、JWT secret 等屬於部署（CD）範圍，不要放進這條 pipeline。
