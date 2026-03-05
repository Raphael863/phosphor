# Phosphor — Architecture

## Overview

Phosphor follows a layered architecture separating Git logic (C++ libraries) from presentation (QML/Qt Quick). The C++ backend exposes types and models to QML via Qt's property/signal system and `QAbstractListModel`, keeping the frontend declarative and the backend testable.

## Dependency Graph

```
app-bin
  ├── core-lib       (libgit2, Qt::Core)
  ├── diff-lib        (core-lib, libgit2, Qt::Core)
  ├── graph-lib       (core-lib, libgit2, Qt::Core)
  └── remote-lib      (Qt::Core, Qt::Network)
```

## Libraries

### core-lib

The foundational wrapper around libgit2. Key classes:

- **Repository** — owns the `git_repository` handle; open, init, clone, close.
- **BranchManager** — CRUD for branches + checkout.
- **CommitManager** — staging, committing, amend, revert, stash.
- **RemoteManager** — fetch, push, force-push, remote management.
- **Credential** — pluggable authentication callback for HTTPS / SSH.

All libgit2 pointers use RAII wrappers (`GitRepositoryPtr`, etc.) defined in `types.h`.

### diff-lib

Produces structured diffs using libgit2's diff API:

- **DiffGenerator** — static methods to diff worktree-to-index, index-to-HEAD, or commit-to-commit.
- **DiffModel** — `QAbstractListModel` that holds `DiffLine` entries with roles for line type, content, and line numbers. The QML DiffView binds directly to this model.

### graph-lib

Walks commit history and assigns visual lanes:

- **GraphModel** — `QAbstractListModel` of `GraphNode` entries. Each node carries commit metadata plus column/lane information for rendering the graph view.

### remote-lib

REST API client for Git forges (GitHub, GitLab):

- **ApiClient** — abstract base with `fetchMergeRequests()` and `fetchComments()`. Concrete subclasses (`GitHubClient`, `GitLabClient`) implement forge-specific JSON parsing.

## Frontend (app-bin)

QML files live under `app-bin/qml/` and are bundled as Qt resources. The main structure:

- `Main.qml` — root `ApplicationWindow` with a sidebar and `StackView`.
- `theme/Theme.qml` — singleton with the colour palette and typography constants.
- `components/` — reusable pieces: `SideBar`, `StatusBar`, `FileList`.
- `views/` — full-page views: `WelcomeView`, `RepositoryView`, `DiffView`, `GraphView`.

## Testing Strategy

Each library has a corresponding test directory under `tests/`. Tests use Qt Test (`QTest`) and run in CI on every push. Integration tests that require a real Git repository use `QTemporaryDir` to create ephemeral repos.

## CI/CD

GitHub Actions with a matrix build (Windows MSVC + Linux GCC). Tagged releases produce portable zip/tar.gz packages via `windeployqt` / manual bundling.
