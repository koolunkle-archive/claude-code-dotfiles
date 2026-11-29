---
name: deploy-check
description: Runs a pre-deploy readiness check on the current project — verifies git status, secrets/config, and build/test/lint before shipping. Use whenever the user asks to deploy, ship, release, publish to Play Store, or push to production, or asks "is this ready to deploy?", even without naming the skill. Covers Android (Gradle), Flutter, Spring Boot (Gradle/Maven) and Node.js/React (npm/pnpm/yarn) projects.
---

## What this does

Checks the three things that silently break releases — uncommitted or unpushed work, missing config or leaked secrets, and code that does not build/test/lint clean — and reports a checklist. It never performs the deploy itself.

## Step 1: Detect the project

Prefer commands documented in **CLAUDE.md**. Otherwise, use whichever of these exist (a repository can have several, e.g. `backend/` and `frontend/`):

- **Android** (`com.android.application` in `app/build.gradle(.kts)`): `./gradlew lintRelease testReleaseUnitTest assembleRelease` (or `bundleRelease` when releasing an AAB).
- **Flutter** (`pubspec.yaml` with a `flutter:` dependency): `flutter analyze`, `flutter test`, `flutter build appbundle --release` (or `apk`). Check this before plain Android — a Flutter project also has `android/app/build.gradle`.
- **Spring Boot, Gradle** (`org.springframework.boot` plugin): `./gradlew clean build` (runs tests).
- **Spring Boot, Maven** (`pom.xml`): `./mvnw clean verify`.
- **Node.js / React** (`package.json`): `scripts` for `build`, `lint`, `typecheck`, `test`, run with the package manager the lockfile implies (`pnpm-lock.yaml`, `yarn.lock`, `package-lock.json`). Run tests in non-watch mode (`CI=true`).

Always use the wrapper (`./gradlew`, `./mvnw`) instead of a global install so the project's pinned version runs. If nothing is found, say so instead of guessing — a wrong command reads as a false failure.

## Step 2: Git status

`git status --porcelain`, `git branch --show-current`, `git rev-list --left-right --count HEAD...@{upstream}`:

- Uncommitted or untracked changes (not in the deploy unless committed).
- The branch that actually gets deployed (infer from CLAUDE.md or CI config, don't assume).
- Unpushed commits, or behind the remote.

## Step 3: Secrets and config

- `.env.example` vs `.env`: compare variable names only (`sed 's/=.*//' .env`) so secret values never enter the conversation; flag names missing from `.env`. Only `.env.example` → config must be set on the target environment.
- `.gitignore` must cover `.env*`, `local.properties`, `*.jks`, `*.keystore`, `keystore.properties`, `key.properties` (Flutter). Run `git ls-files` for those patterns — a tracked keystore or secret is a ❌, not a nit.
- Spring: check that production values (`application-prod.yml`, DB URL, JWT secret) come from environment variables (`${DB_PASSWORD}`), not literals.
- Android: `versionCode` increased since the last release tag (`git diff <last-tag> -- app/build.gradle*`); release `signingConfig` reads from properties/env, not hardcoded passwords; `isMinifyEnabled` matches what the project expects; no `debuggable true` or cleartext-traffic flags in release.
- Flutter: the build number after `+` in `pubspec.yaml` `version: 1.2.0+12` is the Android `versionCode`; check it increased since the last release tag.
- React and Flutter: no secret keys in `--dart-define` values or in `VITE_*` / `REACT_APP_*` / `NEXT_PUBLIC_*` variables — those are bundled into the client.
- Skim `git diff HEAD` for added credentials, API keys or connection strings.

## Step 4: Build / test / lint

Run the Step 1 commands (build → lint → test unless the tooling chains them). Include enough failure output to act on, not just pass/fail.

Only run commands that produce local artifacts. Never run a publish or deploy command (`npm publish`, `./gradlew publish`, Play Console upload tasks, `docker push`, `make deploy`, ...) as part of this check.

## Step 5: Report

One checklist grouped by category, each item ✅ / ⚠️ / ❌ with a one-line reason and fix for anything not ✅. End with one verdict: ✅ ready / ⚠️ ready with caveats / ❌ not ready.

```
## Deploy Check

### Git
✅ No uncommitted changes, `main` up to date with origin

### Secrets / Config
❌ `app/release.jks` is tracked by git
⚠️ `versionCode` unchanged since `v1.4.0`

### Build / Test / Lint
✅ `./gradlew lintRelease` passed
❌ `testReleaseUnitTest` — 2 failures in `LoginViewModelTest`

### Verdict
❌ Not ready — untrack the keystore, bump versionCode, fix the failing tests.
```

If everything passed, keep the report short.
