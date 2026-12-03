# Maven 設定

把 Checkstyle、SpotBugs + find-sec-bugs、JaCoCo 接進 `pom.xml`。`<...>` 是佔位符，版本號依 `references/version-check.md` 推導後填入。

## 1. 版本集中在 properties

```xml
<properties>
    <maven-checkstyle-plugin.version><CHECKSTYLE_PLUGIN_VERSION></maven-checkstyle-plugin.version>
    <checkstyle.version><CHECKSTYLE_VERSION></checkstyle.version>
    <spotbugs-maven-plugin.version><SPOTBUGS_PLUGIN_VERSION></spotbugs-maven-plugin.version>
    <findsecbugs-plugin.version><FINDSECBUGS_VERSION></findsecbugs-plugin.version>
    <jacoco-maven-plugin.version><JACOCO_VERSION></jacoco-maven-plugin.version>
</properties>
```

## 2. 在 `<build><plugins>` 加三個 plugin

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-checkstyle-plugin</artifactId>
    <version>${maven-checkstyle-plugin.version}</version>
    <dependencies>
        <dependency>
            <groupId>com.puppycrawl.tools</groupId>
            <artifactId>checkstyle</artifactId>
            <version>${checkstyle.version}</version>
        </dependency>
    </dependencies>
    <configuration>
        <configLocation>config/checkstyle/checkstyle.xml</configLocation>
        <consoleOutput>true</consoleOutput>
    </configuration>
</plugin>
<plugin>
    <groupId>com.github.spotbugs</groupId>
    <artifactId>spotbugs-maven-plugin</artifactId>
    <version>${spotbugs-maven-plugin.version}</version>
    <configuration>
        <excludeFilterFile>config/spotbugs/exclude.xml</excludeFilterFile>
        <htmlOutput>true</htmlOutput>
        <failOnError>false</failOnError>
        <plugins>
            <plugin>
                <groupId>com.h3xstream.findsecbugs</groupId>
                <artifactId>findsecbugs-plugin</artifactId>
                <version>${findsecbugs-plugin.version}</version>
            </plugin>
        </plugins>
    </configuration>
</plugin>
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>${jacoco-maven-plugin.version}</version>
    <executions>
        <execution>
            <goals>
                <goal>prepare-agent</goal>
                <goal>report</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

## 各 plugin 的行為

| Plugin | 何時執行 | 報告位置 | 門檻 |
|---|---|---|---|
| Checkstyle | 只在 `mvn checkstyle:check` 時跑，不綁生命週期 | `target/checkstyle-result.xml` | 只有 `error` 等級的違規會讓指令失敗；`checkstyle.xml` 預設 `severity=warning`，所以只報告不擋路 |
| SpotBugs | 只在 `mvn spotbugs:check` 時跑，掃的是 class 檔，前面要先 `compile` | `target/spotbugsXml.xml`、`target/reports/spotbugs.html` | `failOnError=false` 時只報告不擋路 |
| JaCoCo | 綁在生命週期：`prepare-agent` 在測試前掛 agent，`report` 在 `verify` 產報告 | `target/site/jacoco/`（`index.html`、`jacoco.csv`、`jacoco.xml`）| 無門檻，只產報告 |

Checkstyle 與 SpotBugs 不綁生命週期，所以 `mvn package`（含 Dockerfile 內的建置）不會因為違規或缺少 `config/` 而失敗。

## 注意事項

- **surefire 的 `argLine`**：JaCoCo 的 agent 是透過 `argLine` 這個 property 傳給測試 JVM。`pom.xml` 若自己在 maven-surefire-plugin 設了 `<argLine>`，要寫成 `<argLine>@{argLine} 原本的參數</argLine>`，否則 agent 會被蓋掉、覆蓋率報告不會產生。
- **只掃正式程式碼**：Checkstyle 與 SpotBugs 預設都不含 `src/test`。
- **排除誤報**：`config/spotbugs/exclude.xml` 預設排除 `EI_EXPOSE_REP` / `EI_EXPOSE_REP2`，建構子注入與 record、DTO 的集合欄位會大量觸發這兩條。其他誤報在同一個檔加 `<Match>`。
- **覆蓋率數字**：GitLab 從 job log 用 regex 抓覆蓋率，`.gitlab-ci.yml` 的 `unit-test` job 用 `awk` 加總 `jacoco.csv` 的 instruction 欄位後印出 `Total coverage: NN%`。

## 首次驗證

接完後照 `references/version-check.md` 的 Step 4 實跑一次，確認四個階段都跑得起來、報告位置與上表一致。
