# 常見問題

| 問題 | 原因 | 解法 |
|---|---|---|
| `Skipping JaCoCo execution due to missing execution data file`，`target/site/jacoco/` 沒產生 | 測試 JVM 沒寫出 `target/jacoco.exec`。常見三種：surefire 自訂的 `<argLine>` 蓋掉 agent；專案沒有任何測試；Windows 本機的專案路徑含中文等非 ASCII 字元 | 依序排查：`<argLine>` 改成 `@{argLine} ...`（見 `references/maven-setup.md`）；確認有測試在跑；路徑問題見下方「本機路徑含非 ASCII 字元」|
| `awk: cannot open file target/site/jacoco/jacoco.csv` | 同上，JaCoCo 報告沒產生 | 同上 |
| 覆蓋率不顯示在 MR | `coverage` regex 抓不到 | 確認 `unit-test` job log 有印 `Total coverage: NN%`，且與 `.gitlab-ci.yml` 的 `coverage:` regex 一致 |
| SpotBugs 沒有掃任何東西、報告為空 | 沒先編譯，`target/classes` 是空的 | 指令用 `mvn -B compile spotbugs:check`，不要只跑 `spotbugs:check` |
| SpotBugs 讀 class 時報 `Unsupported class file major version` | spotbugs-maven-plugin 帶的 SpotBugs 讀不懂專案的 Java 版本 | 依 `references/version-check.md` 改用支援該 Java 版本的 plugin |
| SpotBugs 大量 `EI_EXPOSE_REP` / `EI_EXPOSE_REP2` | 建構子注入、record 與 DTO 的集合欄位都會觸發 | 確認 `config/spotbugs/exclude.xml` 有從範本複製，且 `pom.xml` 的 `excludeFilterFile` 路徑正確 |
| SpotBugs false positive | 規則太嚴 | 在 `config/spotbugs/exclude.xml` 加 `<Match>` 排除 |
| Checkstyle 報 `UnsupportedClassVersionError` | Checkstyle 版本需要的 JDK 高於建置 JDK | 依 `references/version-check.md`，用建置 JDK 反推 Checkstyle 主版本上限 |
| Checkstyle 對較新的 Java 語法報解析錯誤 | 用到 plugin 內建的舊版 Checkstyle | 確認 `pom.xml` 有用 `<dependencies>` 覆寫 `com.puppycrawl.tools:checkstyle`；看 `target/checkstyle-result.xml` 開頭的版本 |
| Checkstyle 有違規但 job 是綠的 | 軟性門檻：`severity=warning` 不會讓指令失敗 | 這是預設行為，收緊方式見下方 ratchet |
| 測試在 CI 連不到資料庫 | 連線位址寫 `localhost`，或沒設 `services` | 依 `references/gitlab-setup.md` 的「測試用資料庫」，位址用 service 的 alias |
| Cache 每次 miss、每個 job 都重新下載依賴 | 本機 repository 不在專案目錄內，GitLab 無法 cache | `MAVEN_OPTS` 設 `-Dmaven.repo.local=$CI_PROJECT_DIR/.m2/repository` |
| pipeline 跑兩次 | branch 與 MR 同時觸發 | `workflow:rules` 照範本，保留 `$CI_COMMIT_BRANCH && $CI_OPEN_MERGE_REQUESTS` → `when: never` 那條 |
| image 拉不到 | tag 不存在或 digest 填錯 | 依 `references/version-check.md` Step 1 重新解析 |

## 本機路徑含非 ASCII 字元（Windows）

專案放在含中文的路徑（例如 `C:\Users\<name>\文件\...`）時，JaCoCo agent 的輸出路徑在測試 JVM 裡會變成亂碼，`jacoco.exec` 寫不出來，報告被略過。CI 的路徑是純英文，不受影響。

本機要看覆蓋率報告時，把執行資料檔指到任一純英文路徑：

```bash
./mvnw -B verify "-Djacoco.destFile=C:/Temp/jacoco.exec" "-Djacoco.dataFile=C:/Temp/jacoco.exec"
```

## 把品質門檻收緊（ratchet）

導入既有專案時用軟性門檻：Checkstyle `severity=warning`、SpotBugs `failOnError=false`。pipeline 會跑、會報告，但不擋合併。建議流程：

1. 先讓團隊看報告，分批修掉違規。
2. SpotBugs 清乾淨後把 `pom.xml` 的 `<failOnError>` 改成 `true`，變成硬性門檻。
3. Checkstyle 清乾淨後把 `checkstyle.xml` 的 `severity` 從 `warning` 改 `error`，讓新違規直接讓指令失敗。
