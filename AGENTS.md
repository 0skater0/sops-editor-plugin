# AGENTS.md

SOPS Editor is a JetBrains IDE plugin (Kotlin, IntelliJ Platform) that shows SOPS-encrypted files decrypted in a split editor and re-encrypts them on save. Instructions for AI coding tools. [CONTRIBUTING.md](CONTRIBUTING.md) is the source of truth for everything not listed here, including the full file map.

## Layout

- `src/main/kotlin/dev/ott/sops/editor/` plugin code (`SopsEditor`, `SopsService`, `SopsWrapper` for the `sops` CLI, `SopsLog`, subpackages `diff/`, `notifications/`, `settings/`).
- `src/main/resources/META-INF/plugin.xml` manifest, `src/main/resources/messages/SopsBundle.properties` UI strings.
- `src/test/kotlin/` JUnit 5 tests.

## Commands

JDK 21, Git, and the `sops` binary on `PATH`. CI runs the first two:

```bash
./gradlew buildPlugin    # must pass
./gradlew test           # must pass
./gradlew runIde         # sandbox IDE, for manual checks
./gradlew verifyPlugin   # not in CI, needed if you touch plugin.xml, sinceBuild or new platform APIs
```

`SopsWslIntegrationTest` and `SopsAcceptanceTest` are opt-in (env vars, see CONTRIBUTING) and modify a WSL distribution. Do not run them unless asked.

## Code style

- No formatter is configured: match the surrounding code, 4-space indentation.
- Naming is `snake_case` for functions, properties and local variables, in new files too. This is deliberate, do not "fix" it to Kotlin camelCase.
- Exceptions: overrides of IntelliJ Platform or Kotlin members keep their platform name (`actionPerformed`, `getName`, `isModified`). Classes and objects are `PascalCase`, constants `UPPER_SNAKE_CASE`. Test method names are plain sentences in backticks, test helpers use `snake_case`.
- Comments in English, explain why rather than what.
- Log only through `SopsLog.info/warn/error/debug`, never `Logger.getInstance()`. Never log decrypted content, user-data stack traces, uncontrolled paths or environment maps.
- Every user-facing string goes through `SopsBundle.message("key")` with an entry in `SopsBundle.properties`. The plugin is English-only, do not add locales.
- Keep pure logic free of IntelliJ platform dependencies so plain JUnit can test it.

## Do not

- Bump `pluginVersion` in `gradle.properties`, edit `<change-notes>` in `plugin.xml`, or touch `.github/workflows/`. Releases are the maintainer's job.
- Edit `build/`, `.gradle/` or `.intellijPlatform/`.
- Read, decrypt or commit real secrets or age keys, and do not touch `~/.config/sops/age/keys.txt`. Use test keys and dummy values.
- Add `Co-Authored-By` trailers to commits.

## Before opening a PR

`./gradlew buildPlugin` and `./gradlew test` pass. Add a line under `## [Unreleased]` in `CHANGELOG.md` for user-visible changes. Branch from `master`, keep the PR small, fill in the template. The description names the AI tool and what it did, see [AI-assisted contributions](CONTRIBUTING.md#ai-assisted-contributions). Write the description and review replies yourself.
