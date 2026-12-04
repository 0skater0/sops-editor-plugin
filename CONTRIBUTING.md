# Contributing to SOPS Editor

Thanks for considering a contribution. This document covers how to set the project up, where the code lives, what it is expected to look like and how to get a change merged.

## Code of Conduct

Everyone taking part in this project is expected to follow the [Code of Conduct](https://github.com/0skater0/.github/blob/master/CODE_OF_CONDUCT.md).

## Ways to contribute

- **Bug reports:** use the *Bug report* issue template.
- **Feature requests:** use the *Feature request* issue template.
- **Code changes:** see below. For anything larger than a small fix, open an issue first so we can agree on the approach.
- **Translations:** the plugin is English-only on purpose, see [User-facing strings](#user-facing-strings). Open an issue before starting one.

## Development setup

You need:

- JDK 21 (Temurin, Zulu, Corretto or whatever your package manager ships)
- Git
- A JetBrains IDE for testing. IntelliJ IDEA Community is fine.
- The [`sops`](https://github.com/getsops/sops/releases) binary on your `PATH`
- An age key file at `~/.config/sops/age/keys.txt` if you want to run the plugin end-to-end in the sandbox

Clone the repo and run:

```bash
./gradlew buildPlugin    # produce a distributable zip under build/distributions/
./gradlew test           # run unit tests
./gradlew runIde         # launch a sandbox IDE with the plugin loaded
./gradlew verifyPlugin   # run the JetBrains plugin verifier
```

The first run downloads the IntelliJ Platform dependencies, which takes a few minutes. Subsequent runs are cached.

`verifyPlugin` downloads every IDE listed under `pluginVerification` in `build.gradle.kts` (about 500 MB each) and needs a lot of disk space. CI doesn't run it, the maintainer runs it before each release. Run it yourself if you touch `plugin.xml`, `sinceBuild` or use a new IntelliJ Platform API.

## Project layout

```
src/
├── main/
│   ├── kotlin/dev/ott/sops/editor/
│   │   ├── SopsEditor.kt              # Split-view editor implementation
│   │   ├── SopsEditorProvider.kt      # Registers the editor for SOPS files
│   │   ├── SopsDetector.kt            # Detects SOPS-encrypted files by format
│   │   ├── SopsFormat.kt              # Format enum (ENV, YAML, JSON, INI, BINARY)
│   │   ├── SopsService.kt             # Async encrypt/decrypt orchestration
│   │   ├── SopsWrapper.kt             # Low-level sops CLI wrapper
│   │   ├── SopsThreading.kt           # Write-action and cancellable blocking helpers
│   │   ├── SopsLog.kt                 # Sanitizing dual logger
│   │   ├── SopsBundle.kt              # Loads the UI strings
│   │   ├── SopsEncryptAction.kt       # "Encrypt with SOPS" context action
│   │   ├── SopsDecryptAction.kt       # "Decrypt with SOPS" context action
│   │   ├── SopsNewFileAction.kt       # "New → SOPS Encrypted File" action + dialog
│   │   ├── SopsSaveListener.kt        # Auto-encrypt on save hook
│   │   ├── SopsStdin.kt               # sops version parsing and stdin arguments
│   │   ├── SopsWslCommand.kt          # Runs sops inside WSL for files stored there
│   │   ├── diff/                      # "SOPS: decrypted" diff viewer
│   │   ├── notifications/             # Editor banner and balloon notifications
│   │   └── settings/                  # Persistent settings and the settings page
│   └── resources/
│       ├── META-INF/plugin.xml        # Plugin manifest
│       ├── META-INF/pluginIcon*.svg   # Marketplace icons
│       └── messages/SopsBundle.properties  # English UI strings
└── test/
    └── kotlin/dev/ott/sops/editor/    # JUnit 5 unit tests and the opt-in WSL and acceptance tests
```

## Code style

Kotlin is the target language. Java interop code uses the IntelliJ platform Java APIs and is kept thin. There is no formatter or linter configured (no `.editorconfig`, ktlint or detekt), so match the surrounding code, including its 4-space indentation.

The project uses `snake_case` for functions, properties and local variables. This is an intentional deviation from the usual Kotlin style to match the author's other codebases. When you edit an existing file, match the surrounding style. When you add a new file, use `snake_case` too. These names stay as the platform defines them:

- Overrides of IntelliJ Platform or Kotlin members (`actionPerformed`, `getName`, `createComponent`, `isModified` and so on), because the name is part of the interface.
- Classes, objects and interfaces are `PascalCase`, constants are `UPPER_SNAKE_CASE`.
- Test method names are plain sentences in backticks, helper functions in tests use `snake_case`.

Comments are English. Explain why, not what. Skip comments that just paraphrase the code.

All logging goes through `SopsLog.info/warn/error/debug`, not `Logger.getInstance()` directly. The messages pass through `LogSanitizer.sanitize()` so new secret patterns only need to be added in one place.

When you add a new log call, ask yourself whether it could include decrypted content, a stack trace containing user data, a command line with a file path you do not control, or an environment map. When in doubt, log less.

## User-facing strings

Every user-facing string goes through `SopsBundle.message("some.key")` with a matching entry in `src/main/resources/messages/SopsBundle.properties`. The plugin is English-only for now, so there is exactly one bundle file. If you want to add another language, open an issue first. A language switch in IntelliJ settings dialogs cannot repaint existing labels without a full IDE restart, so reintroducing a locale setting means reintroducing that restart requirement in the UX.

## Commit conventions

Write commits for someone who is reading the diff six months from now without any of your current context.

- Short title, 70 characters or fewer, imperative mood, no trailing period.
- Body explains why, not what. The diff already says what.
- No `Co-Authored-By` trailers, no emoji in titles.
- Reference the GitHub issue number in the title when applicable: `Fix #42 ...`.

Example:

```
Tighten filename validation in new-file dialog

The previous regex accepted any non-blank name, which allowed "../evil.env"
and similar path traversal attempts to escape the target directory. The
whitelist now accepts letters, digits, dots, underscores and dashes only.
```

## Testing

Unit tests live under `src/test/kotlin/` and run with `./gradlew test`. CI runs `./gradlew buildPlugin` and `./gradlew test` on every push and pull request. Pure-Kotlin logic like `LogSanitizer` and `validate_new_filename` is deliberately kept free of IntelliJ platform dependencies so it can be tested with plain JUnit. Anything that touches `VirtualFile` or the `Application` instance needs a test that extends `BasePlatformTestCase` from the test framework.

`SopsWslIntegrationTest` checks the WSL route against a real distribution on Windows. It is skipped unless `SOPS_WSL_E2E=1` is set and needs a prepared distro, described in the class comment. Run it once per launch route, since the IDE starts WSL processes through its IJent agent by default and falls back to `wsl.exe`:

```bash
SOPS_WSL_E2E=1 SOPS_WSL_E2E_MODE=ijent ./gradlew test --rerun --tests 'dev.ott.sops.editor.SopsWslIntegrationTest'
SOPS_WSL_E2E=1 SOPS_WSL_E2E_MODE=wslexe ./gradlew test --rerun --tests 'dev.ott.sops.editor.SopsWslIntegrationTest'
```

The test changes the distribution while it runs and restores everything at the end: it appends lines to `~/.profile`, temporarily moves the default age key `~/.config/sops/age/keys.txt` to `~/k2.txt`, rewrites `secrets/a.yaml`, and places a short-lived wrapper script in `~/.sops-e2e-backup` that pretends to be an old `sops`. If the run is killed halfway, check these before using the distribution for real work. Use a test key, not your real one.

`SopsAcceptanceTest` drives the plugin at editor level against a real `sops`: stdin encryption without temporary files, the temporary-file fallback for `sops` older than 3.10, saving by hand with *Encrypt with SOPS* while automatic re-encryption is off, *New SOPS Encrypted File* with a failing and a matching `.sops.yaml` rule, and the decrypted diff viewer on two Git revisions including switching to the ciphertext viewer, the setting turned off and a side that cannot be decrypted. It is skipped unless `SOPS_ACCEPT=1` is set. It creates its own throwaway Git repository with dummy values and deletes it at the end.

For the native route it needs a scratch directory outside the repository and `APPDATA` pointing inside it, so `sops` never sees your real Windows age key; the test generates a fresh key with `age-keygen` (defaults `C:\tools\sops.exe` and `C:\tools\age-keygen.exe`, override with `SOPS_ACCEPT_SOPS` and `SOPS_ACCEPT_AGE_KEYGEN`). For the WSL route it uses the distribution prepared for `SopsWslIntegrationTest`, takes the recipient from `~/sops-e2e/.sops.yaml` and works in `~/sops-accept-<timestamp>`:

```bash
APPDATA="$SCRATCH/appdata" SOPS_ACCEPT=1 SOPS_ACCEPT_TARGET=native SOPS_ACCEPT_NATIVE_DIR="$SCRATCH" ./gradlew test --rerun --tests 'dev.ott.sops.editor.SopsAcceptanceTest'
SOPS_ACCEPT=1 SOPS_ACCEPT_TARGET=wsl SOPS_WSL_E2E_MODE=ijent ./gradlew test --rerun --tests 'dev.ott.sops.editor.SopsAcceptanceTest'
SOPS_ACCEPT=1 SOPS_ACCEPT_TARGET=wsl SOPS_WSL_E2E_MODE=wslexe ./gradlew test --rerun --tests 'dev.ott.sops.editor.SopsAcceptanceTest'
```

The acceptance test extends the platform's JUnit 3 style `FileEditorManagerTestCase`, so the build puts the JUnit 4 jar that ships with the IDE distribution on the test classpath.

You don't need the WSL and acceptance tests for a typical contribution. If your change touches how the plugin calls `sops`, saves files or handles WSL paths, run the relevant one or say in the PR that you couldn't.

## Pull requests

1. Fork the repo and create a branch from `master`.
2. Make your change. `./gradlew buildPlugin` and `./gradlew test` must pass, CI runs both.
3. Add a line to `CHANGELOG.md` under `## [Unreleased]` for user-visible changes.
4. Open the PR and fill in the template. Describe *what* changed and *why*, and reference any related issue.
5. Keep PRs small and focused, they are easier to review than large ones.

## AI-assisted contributions

AI tools are welcome here. Use whatever helps you write better code, issues or pull requests. Two things matter:

- **You stay responsible.** Only submit what you understand and can explain in your own words. Review and test AI output before you send it.
- **Say when AI did a meaningful part of the work.** A short note in the pull request description is enough, for example which tool you used and for what. It doesn't count against you.

Write issues, pull request descriptions and replies to review comments yourself. Using AI to fix grammar or translate is fine. Pull requests that look like unreviewed AI output will be closed.

## Release process

For maintainers.

1. Bump `pluginVersion` in `gradle.properties`.
2. Update `CHANGELOG.md` under a new version heading with the release date.
3. Update the `<change-notes>` block in `plugin.xml` with the highlights.
4. Run `./gradlew verifyPlugin` locally, CI doesn't.
5. Commit and push to `master`.
6. Tag the commit `vX.Y.Z` as an annotated tag. CI builds the plugin, creates a GitHub release with the ZIP attached, and uploads to the JetBrains Marketplace if the `JETBRAINS_MARKETPLACE_TOKEN` secret is configured (the workflow exposes it to Gradle as the `PUBLISH_TOKEN` environment variable).

## Security

Please don't report security problems in a public issue. Follow [SECURITY.md](SECURITY.md).

## License

By contributing you agree that your work will be released under the [MIT License](LICENSE).
