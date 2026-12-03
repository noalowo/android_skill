# 適用前提與限制

本範本以下列假設設計。複製到其他專案前先比對：

## 建置工具

- **Maven**，專案有 `mvnw`。Gradle 專案不適用：指令、plugin 設定與報告路徑都不同。

## 專案結構

- **單一 module**。artifact 路徑寫死 `target/...`。多 module 專案需改成 `**/target/...`，覆蓋率要用 `jacoco:report-aggregate` 合併後再算。
- build 產出單一可執行 JAR（`spring-boot-maven-plugin` 的 repackage）。打包成 WAR 的專案把 `build-jar` 的 artifact 路徑改成 `target/*.war`。

## 語言

- 範本針對 **純 Java** 專案。Checkstyle 只看 `.java`；加入 Kotlin 原始碼時另需 ktlint 與 detekt。

## 測試

- `test` stage 跑 `mvn verify`，surefire 的單元測試與 failsafe 的整合測試（`*IT`）都會執行。
- 測試要連的外部服務以 GitLab `services` 提供。用 Testcontainers 的專案需要 runner 能跑 Docker（gitlab.com 的共用 runner 要另外加 `docker:dind` service），範本未包含。

## 相容規則

版本號不寫在這裡——數字會腐化，規則不會。查證流程與推導步驟見 `references/version-check.md`。

| 元件 | 相依對象 | 規則 |
|---|---|---|
| CI image（`maven`）| 專案的 Maven wrapper 與 Java 版本 | tag = `<Maven 版本>-eclipse-temurin-<Java 版本>` |
| Checkstyle | 建置 JDK | 主版本有最低 JDK 需求。已知：10.x 需 Java 11+、13.x 需 Java 21 |
| spotbugs-maven-plugin | 專案的 Java 版本 | 帶的 SpotBugs 需讀得懂專案的 class 版本 |
| findsecbugs-plugin | SpotBugs | 取最新穩定版，以實跑能載入為準 |
| jacoco-maven-plugin | 建置 JDK | 取支援建置 JDK class 版本的最新版 |

> 升級準則：動 Java / Maven 任一個之前，先回頭比對這張表，並照 `references/version-check.md` 的 Step 4 實跑一次。

## 不涵蓋

- CD：建 Docker 映像、推 registry、部署。專案已有這類 stage 時接在 `build` 之後保留即可。
- SCA（第三方依賴漏洞掃描）。
- GitHub Actions。
