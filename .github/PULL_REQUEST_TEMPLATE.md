<!-- Thanks for contributing. Please fill out the checklist below so we can review quickly. -->

## Summary

<!-- What does this PR change and why? One paragraph is fine. -->

## Checklist

- [ ] Code builds locally (`./gradlew buildPlugin`)
- [ ] Unit tests pass (`./gradlew test`)
- [ ] New user-facing strings go through `SopsBundle.message(...)` with a matching entry in `SopsBundle.properties`
- [ ] `CHANGELOG.md` updated under `## [Unreleased]`
- [ ] No secrets, decrypted content or full command lines added to log calls
- [ ] Plugin verifier is clean (`./gradlew verifyPlugin`), only needed if you touched `plugin.xml` or platform APIs (CI does not run it)
- [ ] If AI did a meaningful part of the work, I said so above and reviewed the result.

## Breaking changes

<!-- Does this change affect existing users? Settings migration, action shortcuts,
     persistent state format, etc. If no breaking changes, leave "None". -->

None.
