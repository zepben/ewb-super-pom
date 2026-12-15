## [0.58.0]
* Added the `integration-test-sources` profile, activated by the presence of `src/integrationTest/kotlin`. It compiles
  that directory with the test sources, marks it as a test source for IDEs and excludes the `integration` JUnit tag from
  Surefire. Projects without the directory are unaffected.
* Added the `integration-test` profile (`mvn -Pintegration-test verify`), which runs only the tests tagged `integration`
  with Failsafe, skipping unit tests and JaCoCo. It fails if no test is tagged `integration`. Tests read the Environment
  from `INTEGRATION_ENVIRONMENT`.

## [0.57.1]
* Updated `kotlin.version` to `2.4.21`
* Added `kotlin.reflect.jvm.useK1Implementation=true` surefire command line arg to prevent reflection issues in test
  code.

## [0.57.0]
* Updated `kotlin.version` to `2.4.20`, and matching `kotlin.language.version` to `2.4`.

## [0.56.0]
* Updated `sqlite-jdbc` to `3.53.4.0`, fixing a performance regression in table creation.

## [0.55.0]
* Upgrade `jts-core` to `1.20.0`.
* Added `jts.version` property so JTS modules are kept in sync with `jts-core`.
* Added `jts-io-common` to `dependencyManagement`, using `jts.version`.

## [0.54.0]
* Remove the maven profile for dev-nexus (added in 0.53.0) as no longer needed.

## [0.53.0]
* Add a new maven profile for dev-nexus server

## [0.52.0]
* Add a new plugin `git-commit-id-maven-plugin` to optionally include git information inside jar.

## [0.51.0]
* Upgrade `vertx` to `5.1.5`, also adding `vertx-web-graphql`.
* Upgrade `graphql-kotlin-schema-generator` and `graphql-kotlin-server` to `10.1.2`.
* Removed explicit import of `graphql-java`. We will now use the transitive version from
  `graphql-kotlin-schema-generator` to ensure they are in sync.
* Upgrade `graphql-java-extended-scalars` to `24.0`, the closest version to `graphql-java` from
  `graphql-kotlin-schema-generator`.

## [0.50.0]
* Added `org.apache.ssh` api dependency

## [0.49.0]
* Upgrade Kubernetes client to `26.0.0` in order to support Kubernetes 1.35
* Added slack api dependency
* Added azure resourcemanager dependency

## [0.48.0]
* Super POM now requires JVM 17, therefore projects that use this version will need JVM 17 to compile
* Upgrade AWS SDK to `2.42.18`
* Upgrade Azure SDK to `1.3.5`
* Update all Kotlin dependencies to 2.3.20
  * coroutines to 1.10
  * serialization to 1.19.0
  * io to 0.9.0
* Upgrade `mockito` to `5.23.0` and `mockito-kotlin` to `6.3.0`
* `mockito-inline` was renamed to `mockito-core`
* Rename `mockk` to `mockk-jvm` and upgrade to `1.14.9`
* Remove `kotlin-stdlib-common` and `kotlin-stdlin-jdk8` as these have been merged into `kotlin-stdlib` and are no
  longer necessary
* Upgrade `maven-compiler-plugin` to `3.14.1` and `error_prone_core` to `2.42.0`
* Upgrade kotlinx.datetime to `0.7.1`
* Upgrade hadoop dependencies to `3.4.2`
* Upgrade parquet dependencies to `1.17.0`
* Upgrade Avro to `2.10.0`

## [0.47.0]
* Updated Kotlin from `1.9.10` -> `1.9.24`.

## [0.46.2]
* Added `opentelemetry-sdk-testing` test dependency

## [0.46.1]
* Bump `org.testcontainers` dependencies to `1.21.4`, which supports Docker API version 1.44.

## [0.46.0]
* Added `opentelemetry-sdk` and `opentelemetry-instrumentation-annotations` dependencies

## [0.45.1]
* Removed `provided` scope from Ktor dependencies

## [0.45.0]
* Added `azure-sdk-bom` dependency

## [0.44.0]
* Added `jackson-core` dependency

## [0.43.0]
* Removed duplicated libraries from 0.40.0 migration

## [0.42.0]
* Removed Microsoft SQL Server JDBC authentication driver (`com.microsoft.sqlserver.mssql-jdbc_auth`)

## [0.41.0]
* Removed Oracle JDBC Driver (`redist.com.oracle.ojdbc`)

## [0.40.0]
* Migrated miscellaneous dependencies from downstream repositories into Super POM. See diff for full breakdown

## [0.39.4]
* Bump `central-publishing-maven-plugin` to 0.8.0

## [0.39.3]
* Enable auto-publish and wait until done

## [0.39.2]
* Fix github workflows to use proper Maven Central profile.

## [0.39.1]
* Fix github workflows to use proper Maven Central credentials.

## [0.39.0]
* Migrate OSSRH repository to Maven Central

## [0.38.0]
* Updated to protobuf `4.30.2` and gRPC `1.71.0`
* Removed protobuf compilation plugin - now handled in ewb-grpc repo only

## [0.37.0]
* Update `azure-bom` property to `1.2.30` to fix workload identity authentication loop
* Update `vertx` to `4.5.11` to fix compatiblity issue with `azure-bom` transitive `netty` dependency

## [0.36.6]
* Change from using `s3` SDK dependency directly to use AWS SDK BOM

## [0.36.5]
* Added `s3` to `dependencyManagement`.

## [0.36.4]
* Fix to run dokka as part of the package process as deploy doesn't seem to run pre-site.

## [0.36.3]
* Generate docs pre-site and specify extra necessary goals for javadocs and sources jars

## [0.36.2]
* Upgrade dokka as 1.4.10 has gone missing from central repos

## [0.36.1]
* Fix gpg login from new issue that only arose on debian

## [0.36.0]
* Added `org.testcontainers.postgresql` to `dependencyManagement`

## [0.35.2]
* Downgrade version of Ktor to `2.1.0` to solve issue with Netty and HTTP2,
  see [KTOR-1516](https://youtrack.jetbrains.com/issue/KTOR-6151/Request-hangs-on-Firefox-with-Netty-HTTPS-and-Compression)

## [0.35.1]
* Updated version of Ktor to `2.3.8`.

## [0.35.0]
* Added `lucene-analysis-common` to `dependencyManagement`.
* Updated version of Apache Lucene to `9.9.2`.

## [0.34.1]
* Updated version of gRPC dependencies to `1.59.1`.
* Updated version of GraphQL-Kotlin dependencies to `6.5.6`. From version `7.0.0` onwards, [GraphQL-Kotlin is only
  supported on Java 17+](https://github.com/ExpediaGroup/graphql-kotlin/releases/tag/7.0.0).
* Updated `sqlite-jdbc` to `3.44.1.0`, fixing an issue with running certain tests on Windows involving
  round trips for floating-point values.
* Updated `slf4j-api` to `2.0.9`, which is compatible with the new logback version (`1.4.11`)

## [0.34.0]
* The following dependencies have been moved to a different group ID:
  * `unirest-java` moved from `com.mashape.unirest` to `com.konghq`
  * `dom4j` moved from `dom4j` to `org.dom4j`
* Updated vulnerable dependencies to their latest version:
  * Vert.x packages (`3.9.6` to `4.4.6`)
  * GraphQL packages (`19.2` to `21.3`)
  * Ktor packages (`2.1.0` to `2.3.5`)
  * `logback-classic` (`1.2.1` to `1.4.11`)
  * `kotlin-wiremock` (`1.0.1` to `2.0.2`)
  * `guava` (`24.1-jre` to `32.1.3-jre`)
  * `commons-io` (`2.5` to `2.15.0`)
  * `commons-collections4` (`4.2` to `4.4`)
  * `commons-text` (`1.6` to `1.11.0`)
  * `jackson-datatype-jsr310` (`2.6.1` to `2.15.3`)
  * `rest-assured` (`3.2.0` to `5.3.2`)
  * `unirest-java` (`1.4.9` to `3.14.5`)
  * `sqlite-jdbc` (`3.36.0.3` to `3.43.2.2`)
  * `java-jwt` (`3.18.2` to `4.4.0`)
  * `dom4j` (`1.6.1` to `2.1.4`)

## [Pre 0.34.0]
* Lost to the sands of time. That or I couldn't be bothered figuring it out.
