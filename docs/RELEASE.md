# Release Process

Releases follow a two-phase flow: one or more **release candidates (RC)** are
published first, then the **final release** is cut once the RC is validated.

---

## Phase 1 - Release Candidate

### 1. Bump the version to an RC

Run `npm version prerelease` to bump the version, create the commit, and create the RC tag (configured via `.npmrc`).

```sh
npm version prerelease
```

### 2. Push the branch and RC tag

Tags must follow the `v*.*.*` pattern (the publish workflow is triggered by
this pattern).

```sh
git push origin main
git push origin $(git describe --tags --abbrev=0)
```

Pushing the tag triggers the [publish workflow](../.github/workflows/publish.yml),
which creates a GitHub pre-release and publishes the package to npm under the
`rc` dist-tag.

---

## Phase 2 - Final Release

### 1. Copy the auto-generated changelog from GitHub

After the RC tag is pushed, GitHub auto-generates release notes for that tag.
Open the draft/pre-release on GitHub, copy the generated notes, and paste them
as a new entry at the top of [`CHANGELOG.md`](../CHANGELOG.md).

### 2. Bump the version to the final release

Stage `CHANGELOG.md`, then run `npm version release` to convert the RC to the final release, commit the changes, and create the release tag.

```sh
git add CHANGELOG.md
npm version release --force
```

### 3. Push the branch and tag

```sh
git push origin main
git push origin $(git describe --tags --abbrev=0)
```

Pushing the tag triggers the [publish workflow](../.github/workflows/publish.yml),
which creates the GitHub release and publishes the package to npm.
