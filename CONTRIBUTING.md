# Contributing to Beatles

Thank you for helping improve **Beatles**. We welcome documentation updates, bug reports, tests, and pull requests that keep the codebase clean and consistent.

## Development Setup

1. **JDK**: JDK 17+ (Temurin JDK recommended).
2. **Android SDK**: Android SDK Platform matching `compileSdk` in `app/build.gradle.kts`.
3. **Clone & Build**:
   ```bash
   git clone https://github.com/Minato-The-Yellow-Flash/Beatles.git
   cd Beatles
   ./gradlew assembleDebug --no-daemon
   ```

## Running Tests

Run unit tests before submitting changes:

```bash
./gradlew testDebugUnitTest --no-daemon
```

## Issue & PR Templates

- Use the [Bug Report](.github/ISSUE_TEMPLATE/bug_report.md) or [Feature Request](.github/ISSUE_TEMPLATE/feature_request.md) templates when opening issues.
- Fill out the [Pull Request Template](.github/PULL_REQUEST_TEMPLATE.md) before requesting review.

## Pull Request Checklist

- Keep commits focused and descriptive (`feat:`, `fix:`, `docs:`, `chore:`, `test:`).
- Ensure formatting follows `.editorconfig` rules (4-space indentation for Kotlin/Java, 2-space for XML/JSON/YAML).
- Update `CHANGELOG.md` or `README.md` if adding user-facing capabilities or configuration changes.
- Verify unit tests pass locally before opening a PR.
