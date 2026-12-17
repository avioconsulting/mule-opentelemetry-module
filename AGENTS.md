# Repository guidance

This Mule 4 extension instruments Mule applications with OpenTelemetry traces, metrics, and logs.

## Build and focused verification

- Use JDK 8 for the baseline build; retain Java 8 source/API compatibility. `OpenTelemetryExtension` declares runtime support for Java 8, 11, and 17.
- Run commands from the repository root with `./mvnw` (pins Maven 3.9.9; `.sdkmanrc` selects Maven 3.9.4 for direct `mvn` calls).
- EE batch dependencies require Maven credentials for server ID `mulesoft-ee-releases`. See `.github/workflows/github-pages.yml` for the CI settings setup.
- Full local build/install: `./mvnw clean install`. Format and verify: `./mvnw spotless:apply verify`; formatter rules come from `eclipse-formatter.xml` and inherited Spotless configuration.
- Before submitting a fix, run `./mvnw --batch-mode --no-transfer-progress verify` under JDK 8. The `Build-Maven` job in `.github/workflows/build.yml` compiles and verifies the full reactor with the Mule EE repository enabled; a focused test is useful during development but doesn't replace that check.
- Focus a module and its reactor dependencies: `./mvnw -pl mule-module -am test`.
- Focus a test: `./mvnw -pl mule-module -am test '-Dtest=MuleCoreFlowsTest#testRootSpanStatus_OnError' -Dsurefire.failIfNoSpecifiedTests=false`. The last flag allows upstream modules with no matching test; omit `#methodName` for a whole class.
- Benchmarks are opt-in and expensive: `./mvnw clean install -Pbenchmark` runs JMH during `integration-test` with 10 warmup and 10 measurement iterations.

## Module boundaries and wiring

- The 2.13.x line targets Mule 4.6.5 as documented in the root POM. The reactor builds `api`, `batch-runtime-adapter`, and `mule-module`; `examples/` is outside the reactor.
- `mule-module` inherits **a separate external parent**, `avio-mule-modules-parent` (currently 1.6.5), not the root POM. Root dependency/plugin changes do not automatically apply there; inspect both POMs and their parents.
- `api/` contains shared instrumentation SPIs. The deployable `mule-extension` and its configuration/exporter APIs live in `mule-module/`; an `api` Java package does not necessarily belong to the `api` Maven module.
- `batch-runtime-adapter` compiles against the Mule 4.6.5 EE batch API and registers `OtelBatchNotificationListener` via `META-INF/services`. `batch-legacy-adapter` remains in the tree for the 2.12.x line and is excluded from the 2.13.x reactor.
- Under `mule-module/src/main/java/com/avioconsulting/mule/opentelemetry/`, start with `internal/OpenTelemetryExtension.java` for DSL types/exports and `internal/config/OpenTelemetryExtensionConfiguration.java` for lifecycle and notification registration. Tracing uses both `internal/interceptor/` and notification listeners; inspect both for span-lifecycle changes.
- New connector handlers extend `AbstractProcessorComponent` and must be registered in `mule-module/src/main/resources/META-INF/services/com.avioconsulting.mule.opentelemetry.api.processor.ProcessorComponent`. `ProcessorComponentService` uses the first matching SPI provider and caches it by component identifier. Check `internal/interceptor/InterceptorProcessorConfig.java` and its `intercept-components.txt` resource when interception coverage changes.
- Preserve fail-open tracing behavior: instrumentation failures must not interrupt Mule flow execution.

## Public API and compatibility

- Treat the published `opentelemetry` XML DSL and configuration defaults, Java types exported by `OpenTelemetryExtension`, and the batch and processor SPIs as compatibility surfaces.
- Review XML names, defaults, and Java signatures when changing the extension model. Removing an export, changing a signature, or adding an abstract method to a shipped SPI can break existing apps or providers.
- Keep EE classes in the batch adapter and honor `provided` scopes in the POMs so runtime classes stay out of the packaged dependency set.

## Test harness gotchas

- Artifact tests use **JUnit 4** (`org.junit.Test`), despite the root's `junit-jupiter.version` property. Extend `AbstractMuleArtifactTraceTest`; Mule XML fixtures are in `mule-module/src/test/resources/` and selected through `getConfigFile()`.
- The artifact runner isolates classloaders. Test-visible extension classes and shared libraries, including `batch-runtime-adapter`, are explicitly listed in `AbstractMuleArtifactTraceTest`'s `@ArtifactClassLoaderRunnerConfig`; account for this when adding cross-classloader assertions.
- Span export is asynchronous; use the existing Awaitility/`spanQueue` pattern. Base teardown waits for a nonempty span queue, so tests intentionally producing no spans must override `clearSpansQueue()`.
- The artifact harness expects `SERVER` spans for flows it runs directly, including the root error flows in `MuleCoreFlowsTest` and `init-db` in `MuleOpenTelemetryDBTest`.
- Surefire disables unconfigured metrics/log exporters to avoid contacting a default collector. The POM also has deliberate classloading workarounds (explicit OkHttp, `xml-apis`, and batch EE in `provided` scope); read their comments before changing scopes or removing dependencies.
- Keep the scheduler service's GraalJS exclusion for Java 8 tests. Surefire selects the JDK's `DocumentBuilderFactory` because EE license initialization runs outside the connector classloader that provides Xerces.

## Generated docs and versions

- Edit user docs in `mule-module/src/docs/asciidoc/`. `verify` produces the Pages payload at `mule-module/target/docs/` (not root `target/docs/`).
- Compilation runs `SystemPropertyExtractor`, which **rewrites a source-tree file**, `mule-module/src/docs/asciidoc/system-properties-reference.adoc`. Document `mule.otel.*` constants with Javadoc descriptions and `@default`; change those sources rather than hand-editing the generated reference.
- For an authorized local version change, use `sh update-version.sh <new-version>`; it passes `-DprocessAllModules=true` to cover the independently parented extension. Check versions separately in the excluded legacy adapter and example apps. `CONTRIBUTING.adoc` notes that Anypoint Studio caches modules by version.

## AI issue triage

- Classify unexpected behavior as `bug`, feature requests as `enhancement`, and usage questions as `question`. Add `need information` when the report lacks evidence needed to diagnose it.
- Suggest `processor-support` for connector instrumentation, `APM` for backend-specific behavior, and `OpenTelemetry` for SDK, propagation, or export topics as possible follow-up labels. Link the existing issue when suggesting `duplicate`.
- Ask for the module, Mule runtime, Java, and affected connector versions; note the deployment target and Mule edition when relevant. Ask whether the behavior started after an upgrade and for the last known working version.
- Request the smallest sanitized Mule XML flow and extension configuration that show the behavior, with a synthetic input, repeatable steps, and expected versus actual results.
- For processor spans, identify the affected component; for batch issues, include the relevant batch phase and any concurrency needed to see it.
- For missing or malformed telemetry, ask for the affected signal, exporter and OTLP protocol, Collector or APM backend and version, and a small sanitized span, metric, or log example.
- For runtime errors, ask for the relevant excerpt and stack trace. Use placeholders for tokens, headers, credentials, customer payloads, and internal endpoints.
- For a fix, add coverage in the affected module. Use artifact tests for Mule flow behavior and runtime adapter tests for EE batch changes; run the focused test and the full CI-equivalent verification above.
- Update the AsciiDoc configuration reference when user-facing settings or behavior change.

## Reviews

- Follow the branch and pull request guidance in `CONTRIBUTING.adoc`. `CODEOWNERS` requests review from the AVIO MuleSoft frameworks team.
