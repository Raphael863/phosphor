# Phosphor

**A modern, cross-platform Git GUI built with Qt 6 and libgit2.**

Phosphor aims to be a clean, fast, and intuitive alternative to existing Git GUIs — with a dark aesthetic, coloured diffs, an interactive commit graph, and seamless branch management. No installer required: just download, extract, and run.

---

## Features (planned)

- Clone repositories from GitHub, GitLab, or any Git remote
- Branch management — create, rename, delete, checkout
- Staging area with individual file, hunk, and line-level control
- Coloured unified and side-by-side diffs
- Interactive commit graph with branch lanes
- Commit, amend, revert, cherry-pick, stash
- Rebase (including interactive rebase)
- Push, force-push, fetch, pull
- Merge conflict resolution
- Merge request / pull request comments from GitHub and GitLab
- Keyboard shortcuts and right-click context menus throughout

## Screenshots

*Coming soon — the project is in early development.*

---

## Building from Source

### Prerequisites

| Tool       | Version       |
|------------|---------------|
| Qt         | 6.10.2+       |
| CMake      | 3.30+         |
| Ninja      | 1.12+         |
| vcpkg      | latest        |
| MSVC 2022  | (Windows)     |
| GCC 13+    | (Linux)       |

### Steps

```bash
# 1. Clone the repository.
git clone https://github.com/your-username/phosphor.git
cd phosphor

# 2. Make sure VCPKG_ROOT is set.
export VCPKG_ROOT=/path/to/vcpkg   # or set in your environment

# 3. Configure (pick your platform preset).
cmake --preset linux-debug          # or windows-debug

# 4. Build.
cmake --build build/linux-debug --parallel

# 5. Run.
./build/linux-debug/bin/phosphor-bin

# 6. (Optional) Run tests.
ctest --test-dir build/linux-debug --output-on-failure
```

### CLion Setup

1. Open the `phosphor/` folder as a CMake project.
2. In **Settings → Build → CMake**, add a profile that uses one of the presets from `CMakePresets.json` (e.g. `windows-debug`).
3. Make sure `VCPKG_ROOT` is set in the CMake environment variables.
4. CLion will auto-detect the Ninja generator and MSVC/GCC toolchain.

---

## Project Structure

```
phosphor/
├── app-bin/          Main executable + QML frontend
├── libs/
│   ├── core-lib/     libgit2 wrapper (clone, branch, commit, push…)
│   ├── diff-lib/     Diff parsing and models
│   ├── graph-lib/    Commit graph DAG and layout
│   └── remote-lib/   GitHub / GitLab REST API client
├── tests/            Unit tests (Qt Test)
├── docs/             Architecture documentation
└── .github/          CI/CD workflows
```

See [docs/architecture.md](docs/architecture.md) for a detailed design overview.

---

## Contributing

Contributions are welcome! Please open an issue to discuss your idea before submitting a PR.

## License

[MIT](LICENSE)
