---
name: github-actions
description: >
  Generate high-quality, production-ready GitHub Actions CI/CD workflow YAML files.
  Use this skill whenever the user asks to create, write, generate, improve, or fix
  a GitHub Actions workflow, CI pipeline, CD pipeline, or .github/workflows file.
  Also trigger for requests like "set up CI for my repo", "automate my builds",
  "add a release pipeline", "dockerise my CI", or "add GitHub Actions to my project".
  Always use this skill even if the request seems simple - the patterns here produce
  significantly better workflows than naive generation.
---

# GitHub Actions Workflow Skill

This skill produces idiomatic, parallelised, well-cached GitHub Actions workflows
tailored to the repo's language and toolchain.

---

## Step 1 - Gather context

Before writing any YAML, determine the following. Check files in the repo if
available (look at package.json, Cargo.toml, go.mod, pyproject.toml, Makefile,
Dockerfile, .nvmrc, .tool-versions, etc.). Ask the user only for what you cannot
infer.

**Required context:**
- Primary language(s) and package manager
- Whether a Dockerfile exists (or should be created)
- Whether releases should push to a registry (GHCR, Docker Hub, etc.)
- Whether the repo uses submodules
- Target branch name (infer `main` unless evidence of `master` exists)

**Nice to have:**
- Test framework in use
- Lint/format tools in use (ESLint, Prettier, Clippy, golangci-lint, Ruff, etc.)
- Monorepo structure (workspaces, Cargo workspace, etc.)
- Any existing workflow files to replace or augment

---

## Step 2 - Workflow architecture

### Trigger block

Always support both `main` and `master` for push/PR triggers, plus semantic version
tags for release workflows:

```yaml
on:
  push:
    branches: [main, master]
    tags: ["v[0-9]+.[0-9]+.[0-9]+*"]
  pull_request:
    branches: [main, master]
```

### Job structure principles

- **Parallelise by default.** Lint, test, and build jobs should run concurrently
  where possible. Use `needs:` only when there is a genuine dependency.
- **One job per concern.** Don't bundle lint + test + build into one job.
- **Release jobs** gate on all CI jobs passing via `needs: [lint, test, build]`
  and run only on tag pushes: `if: startsWith(github.ref, 'refs/tags/v')`.

### Recommended job topology

```
lint ──┐
test ──┼──► docker-release (tags only)
build ─┘         └──► github-release (tags only)
```

For repos without Docker, omit `docker-release`.

---

## Step 3 - Standard job templates

### Checkout (use in every job)

```yaml
- name: 📥 Checkout
  uses: actions/checkout@v4
  with:
    fetch-depth: 0               # needed for tag-based versioning
    submodules: recursive        # omit if repo has no submodules
```

Only include `submodules: recursive` when the repo has submodules (a `.gitmodules`
file exists, or the user confirms it). `fetch-depth: 0` is always recommended for
accurate `git describe` versioning.

### Toolchain - always fetch latest stable

**Never hardcode toolchain versions in the workflow.** Instead:
- For Node.js: use `.nvmrc`, `.node-version`, or `package.json#engines` if present;
  otherwise use `node-version: 'lts/*'`.
- For Rust: use `toolchain: stable` with `dtolnay/rust-toolchain`.
- For Go: use `go-version-file: go.mod` with `actions/setup-go`.
- For Python: use `python-version-file: .python-version` or `pyproject.toml` with
  `actions/setup-python`; fall back to `python-version: '3.x'`.
- For Java/Kotlin: use `java-version: '21'` (latest LTS) unless `pom.xml` or
  `build.gradle` specifies otherwise.

---

## Step 4 - Language-specific patterns

Read the relevant section below for the detected language.

### Node.js / TypeScript

```yaml
- name: 📦 Setup Node
  uses: actions/setup-node@v4
  with:
    node-version: 'lts/*'        # or file: .nvmrc
    cache: 'npm'                 # or 'pnpm' / 'yarn'

- name: 📥 Install dependencies
  run: npm ci

- name: 🔍 Lint
  run: npm run lint

- name: 💅 Format check
  run: npm run format:check      # e.g. prettier --check .

- name: 🧪 Test
  run: npm test

- name: 🏗️ Build
  run: npm run build
```

**Cache key pattern:**
```yaml
cache-dependency-path: package-lock.json   # or pnpm-lock.yaml / yarn.lock
```

For pnpm, add a setup step:
```yaml
- uses: pnpm/action-setup@v4
  with:
    version: latest
```

### Rust

```yaml
- name: 🦀 Setup Rust
  uses: dtolnay/rust-toolchain@stable
  with:
    components: clippy, rustfmt

- name: 📦 Cache Rust
  uses: Swatinem/rust-cache@v2

- name: 🔍 Lint (Clippy)
  run: cargo clippy --all-targets --all-features -- -D warnings

- name: 💅 Format check
  run: cargo fmt --all -- --check

- name: 🧪 Test
  run: cargo test --all-features

- name: 🏗️ Build
  run: cargo build --release
```

Use `Swatinem/rust-cache@v2` - it caches `~/.cargo/registry`, `~/.cargo/git`,
and `target/` with smart key invalidation.

### Go

```yaml
- name: 🐹 Setup Go
  uses: actions/setup-go@v5
  with:
    go-version-file: go.mod
    cache: true

- name: 📥 Download modules
  run: go mod download

- name: 🔍 Lint
  uses: golangci/golangci-lint-action@v6
  with:
    version: latest

- name: 🧪 Test
  run: go test ./... -race -coverprofile=coverage.out

- name: 🏗️ Build
  run: go build ./...
```

### Python

```yaml
- name: 🐍 Setup Python
  uses: actions/setup-python@v5
  with:
    python-version: '3.x'        # or python-version-file: .python-version
    cache: 'pip'

- name: 📥 Install dependencies
  run: pip install -e ".[dev]"   # adjust for your project structure

- name: 🔍 Lint
  run: ruff check .              # or flake8 / pylint

- name: 💅 Format check
  run: ruff format --check .     # or black --check .

- name: 🧪 Test
  run: pytest --cov

- name: 🏗️ Build
  run: python -m build
```

### Java / Kotlin (Maven or Gradle)

```yaml
- name: ☕ Setup Java
  uses: actions/setup-java@v4
  with:
    java-version: '21'
    distribution: 'temurin'
    cache: 'maven'               # or 'gradle'

- name: 🔍 Lint & Format check
  run: mvn checkstyle:check      # or ./gradlew checkstyleMain

- name: 🧪 Test
  run: mvn test                  # or ./gradlew test

- name: 🏗️ Build
  run: mvn package -DskipTests   # or ./gradlew build -x test
```

---

## Step 5 - Docker build job

Use only when a Dockerfile exists or Docker release is desired.

```yaml
docker:
  name: 🐳 Docker build
  runs-on: ubuntu-latest
  needs: [lint, test]
  permissions:
    contents: read
    packages: write

  steps:
    - name: 📥 Checkout
      uses: actions/checkout@v4
      with:
        fetch-depth: 0

    - name: 🔑 Login to GHCR
      if: startsWith(github.ref, 'refs/tags/v')
      uses: docker/login-action@v3
      with:
        registry: ghcr.io
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}

    - name: 🏷️ Docker metadata
      id: meta
      uses: docker/metadata-action@v5
      with:
        images: ghcr.io/${{ github.repository }}
        tags: |
          type=semver,pattern={{version}}
          type=semver,pattern={{major}}.{{minor}}
          type=sha,prefix=sha-

    - name: 🛠️ Set up Docker Buildx
      uses: docker/setup-buildx-action@v3

    - name: 🐳 Build (and push on tag)
      uses: docker/build-push-action@v6
      with:
        context: .
        push: ${{ startsWith(github.ref, 'refs/tags/v') }}
        tags: ${{ steps.meta.outputs.tags }}
        labels: ${{ steps.meta.outputs.labels }}
        cache-from: type=gha
        cache-to: type=gha,mode=max
```

The `push` condition ensures that CI builds on PRs/branches build the image to
catch Dockerfile errors, but only tagged releases actually push.

---

## Step 6 - GitHub release job

```yaml
release:
  name: 🚀 GitHub Release
  runs-on: ubuntu-latest
  if: startsWith(github.ref, 'refs/tags/v')
  needs: [lint, test, build, docker]   # drop docker if not applicable
  permissions:
    contents: write

  steps:
    - name: 📥 Checkout
      uses: actions/checkout@v4
      with:
        fetch-depth: 0

    - name: 📦 Download build artifacts
      uses: actions/download-artifact@v4
      with:
        path: dist/

    - name: 📝 Generate release notes
      id: notes
      uses: orhun/git-cliff-action@v4    # auto-generates from conventional commits
      with:
        config: cliff.toml               # omit if no config; falls back to defaults
        args: --latest --strip header

    - name: 🚀 Create GitHub Release
      uses: softprops/action-gh-release@v2
      with:
        body: ${{ steps.notes.outputs.content }}
        files: dist/**/*
        draft: false
        prerelease: ${{ contains(github.ref_name, '-') }}  # e.g. v1.2.0-rc.1
```

For simpler setups without git-cliff, replace the notes step with:
```yaml
    - name: 🚀 Create GitHub Release
      uses: softprops/action-gh-release@v2
      with:
        generate_release_notes: true    # uses GitHub's built-in note generation
```

---

## Step 7 - Caching strategy summary

| Language   | Cache action                          | Key input                        |
|------------|---------------------------------------|----------------------------------|
| Node/npm   | `actions/setup-node` (built-in)       | `package-lock.json`              |
| Node/pnpm  | `actions/setup-node` + pnpm setup     | `pnpm-lock.yaml`                 |
| Rust       | `Swatinem/rust-cache@v2`              | `Cargo.lock` + toolchain hash    |
| Go         | `actions/setup-go` (built-in)         | `go.sum`                         |
| Python/pip | `actions/setup-python` (built-in)     | `requirements*.txt` / `pyproject`|
| Docker     | `type=gha` in `build-push-action`     | Dockerfile + context hash        |
| Maven      | `actions/setup-java` (built-in)       | `pom.xml`                        |
| Gradle     | `actions/setup-java` (built-in)       | `build.gradle*`                  |

Always prefer the built-in cache support in setup actions over manual
`actions/cache` steps - they handle key construction correctly and are maintained
by the action authors.

---

## Step 8 - Permissions and security

Always set the minimum required permissions. Add a top-level default:

```yaml
permissions:
  contents: read
```

Then override per-job as needed:
- Release jobs: `contents: write`
- Docker jobs pushing to GHCR: `packages: write`
- Jobs reading PR metadata: `pull-requests: read`

Use `${{ secrets.GITHUB_TOKEN }}` for GHCR login - no extra secret needed.

---

## Step 9 - Emoji reference

Use these consistently so pipelines are scannable at a glance:

| Step type              | Emoji |
|------------------------|-------|
| Checkout               | 📥    |
| Install / setup tool   | 📦    |
| Lint                   | 🔍    |
| Format check           | 💅    |
| Test                   | 🧪    |
| Build / compile        | 🏗️    |
| Docker build           | 🐳    |
| Docker login           | 🔑    |
| Docker metadata/tags   | 🏷️    |
| Release                | 🚀    |
| Upload artifact        | 📤    |
| Download artifact      | 📥    |
| Cache                  | ⚡    |
| Generate notes         | 📝    |
| Deploy                 | 🌍    |

---

## Step 10 - Full example (Node.js/TypeScript)

Below is a complete example showing the full parallel topology for a TypeScript
repo with Docker and GitHub releases. Adapt as needed.

```yaml
name: CI/CD

on:
  push:
    branches: [main, master]
    tags: ["v[0-9]+.[0-9]+.[0-9]+*"]
  pull_request:
    branches: [main, master]

permissions:
  contents: read

jobs:
  lint:
    name: 🔍 Lint & Format
    runs-on: ubuntu-latest
    steps:
      - name: 📥 Checkout
        uses: actions/checkout@v4

      - name: 📦 Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 'lts/*'
          cache: 'npm'

      - name: 📥 Install dependencies
        run: npm ci

      - name: 🔍 Lint
        run: npm run lint

      - name: 💅 Format check
        run: npm run format:check

  test:
    name: 🧪 Test
    runs-on: ubuntu-latest
    steps:
      - name: 📥 Checkout
        uses: actions/checkout@v4

      - name: 📦 Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 'lts/*'
          cache: 'npm'

      - name: 📥 Install dependencies
        run: npm ci

      - name: 🧪 Test
        run: npm test

  build:
    name: 🏗️ Build
    runs-on: ubuntu-latest
    steps:
      - name: 📥 Checkout
        uses: actions/checkout@v4

      - name: 📦 Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 'lts/*'
          cache: 'npm'

      - name: 📥 Install dependencies
        run: npm ci

      - name: 🏗️ Build
        run: npm run build

      - name: 📤 Upload build artifact
        uses: actions/upload-artifact@v4
        with:
          name: dist
          path: dist/

  docker:
    name: 🐳 Docker
    runs-on: ubuntu-latest
    needs: [lint, test]
    permissions:
      contents: read
      packages: write
    steps:
      - name: 📥 Checkout
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: 🔑 Login to GHCR
        if: startsWith(github.ref, 'refs/tags/v')
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: 🏷️ Docker metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ghcr.io/${{ github.repository }}
          tags: |
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=sha,prefix=sha-

      - name: 🛠️ Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: 🐳 Build and push
        uses: docker/build-push-action@v6
        with:
          context: .
          push: ${{ startsWith(github.ref, 'refs/tags/v') }}
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  release:
    name: 🚀 Release
    runs-on: ubuntu-latest
    if: startsWith(github.ref, 'refs/tags/v')
    needs: [lint, test, build, docker]
    permissions:
      contents: write
    steps:
      - name: 📥 Checkout
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: 📥 Download artifacts
        uses: actions/download-artifact@v4
        with:
          path: dist/

      - name: 🚀 Create GitHub Release
        uses: softprops/action-gh-release@v2
        with:
          generate_release_notes: true
          files: dist/**/*
          prerelease: ${{ contains(github.ref_name, '-') }}
```

---

## Common mistakes to avoid

- **Don't** use `actions/checkout@v3` or older - always use `@v4`.
- **Don't** pin toolchain versions to a specific number unless the repo requires it
  - use `lts/*`, `stable`, `go-version-file`, etc.
- **Don't** add `submodules: recursive` unless the repo actually has submodules.
- **Don't** use `on: push: branches: [main]` only - always include `master` too.
- **Don't** run Docker push on every commit - gate it behind the tag condition.
- **Don't** skip `fetch-depth: 0` on release jobs - it's needed for tag metadata.
- **Don't** combine lint+test+build into one job - parallelism speeds up feedback.
- **Don't** use `softprops/action-gh-release@v1` - use `@v2`.
