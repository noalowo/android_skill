# 版本查證（套用前必做）

規則留下，數字刪掉：本文教的是「怎麼推導」本專案當下相容的版本與 image，不列出建議版本號。任何版本號寫進 `pom.xml` 或 `.gitlab-ci.yml` 之前，一律走完下面的推導鏈（Step 0 → 4）。

## Step 0：讀專案硬限制

這些決定其他工具版本的上限，一律從專案本身讀：

| 限制 | 來源 |
|---|---|
| Java 版本 | `pom.xml` 的 `<java.version>`（或 `maven.compiler.release`）|
| Maven 版本 | `.mvn/wrapper/maven-wrapper.properties` 的 `distributionUrl` |

## Step 1：決定 CI image

Docker Hub 官方 `maven` image 的 tag 由 Maven 與 Java 版本組成：

- image = `maven:<Maven 版本>-eclipse-temurin-<Java 版本>`

CI 用 image 內的 `mvn`，tag 的 Maven 版本與 wrapper 一致，本機 `./mvnw` 與 CI 的行為才會相同。

解析 digest（鎖 digest，避免上游覆蓋 tag）：

```bash
token=$(curl -s "https://auth.docker.io/token?service=registry.docker.io&scope=repository:library/maven:pull" | sed -E 's/.*"token":"([^"]+)".*/\1/')
curl -sI -H "Authorization: Bearer $token" \
  -H "Accept: application/vnd.oci.image.index.v1+json" \
  "https://registry-1.docker.io/v2/library/maven/manifests/<TAG>" | grep -i docker-content-digest
```

回 404 代表該 tag 不存在，改查 Docker Hub 上實際有的 tag。填入 `.gitlab-ci.yml` 時寫成 `maven@sha256:<digest>`，並在上一行註解留下原本的 tag 方便日後升級。

## Step 2：依相容規則推導工具版本

`spring-boot-starter-parent` 不管理這幾個 plugin 的版本，都要自己指定。最新版一律從 Maven Central 查，路徑是 groupId 的 `.` 換成 `/` 再接 artifactId：

```bash
curl -s https://repo1.maven.org/maven2/<groupId 路徑>/<artifactId>/maven-metadata.xml | grep '<release>'
```

| 工具 | groupId:artifactId | 相容規則 |
|---|---|---|
| maven-checkstyle-plugin | `org.apache.maven.plugins:maven-checkstyle-plugin` | 取最新穩定版 |
| Checkstyle | `com.puppycrawl.tools:checkstyle` | 主版本有最低 JDK 需求。已知：10.x 需 Java 11+、13.x 需 Java 21。取建置 JDK 跑得動的最新版。plugin 內建的 Checkstyle 較舊，跟不上新的 Java 語法，一律用 `<dependencies>` 覆寫 |
| spotbugs-maven-plugin | `com.github.spotbugs:spotbugs-maven-plugin` | 版本號前三碼就是它帶的 SpotBugs 版本。取最新穩定版，需讀得懂專案的 Java class 版本 |
| findsecbugs-plugin | `com.h3xstream.findsecbugs:findsecbugs-plugin` | 取最新穩定版。它針對的 SpotBugs 版本通常比 plugin 帶的舊，一般仍可載入；以 Step 4 實跑時有載入、掃得出安全類規則為準，載入失敗才把 spotbugs-maven-plugin 退到它針對的主.次版 |
| jacoco-maven-plugin | `org.jacoco:jacoco-maven-plugin` | 取支援建置 JDK class 版本的最新版 |

決策順序：Step 0 定 Java / Maven（專案既有，通常不動）→ Step 1 定 image → 依 Java 版本定 Checkstyle、SpotBugs、JaCoCo → 取 find-sec-bugs 最新版。

## Step 3：離線 / 查不到 web 時的 fallback

不憑印象填版本號。

- **既有專案**：以 `pom.xml` 裡已經在用、且確認能跑的版本為起點，套用 Step 2 的相容規則判斷是否需要調整。
- **全新專案**：先查本機 `~/.m2/repository` 內已下載過的版本，靠 Step 4 實跑驗證是否成立。

## Step 4：實跑驗證（硬性 gate，不是建議）

版本相容不等於一定跑得起來，Step 2 推出的版本組合必須實跑通過才算數：

```bash
./mvnw -B checkstyle:check
./mvnw -B compile spotbugs:check
./mvnw -B verify
./mvnw -B package -DskipTests
```

四個都 exit 0，且符合下列條件才算推導完成：

- `target/checkstyle-result.xml` 開頭的 `checkstyle version` 是 Step 2 指定的版本（確認覆寫有生效）。
- SpotBugs 的 log 有下載或載入 `findsecbugs-plugin`，且沒有 plugin 載入錯誤。
- `target/site/jacoco/jacoco.csv` 有產生。

測試要連資料庫時，先在本機起一個資料庫再跑 `verify`。跑不過時的錯誤對照見 `references/troubleshooting.md`。
