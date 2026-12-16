# kite-build-actions

Reusable GitHub Actions workflows shared by [kite-official/kite](https://github.com/kite-official/kite)
and Kite extension repositories (such as the template repository
[kite-official/kite-ext-color](https://github.com/kite-official/kite-ext-color)).

All workflows run on `windows-latest` with a **pinned Rust toolchain
(`1.100.0-x86_64-pc-windows-msvc`)**. Kite extensions are native `cdylib` DLLs
linked against the same `kite-sdk` and `gpui` crates as the launcher, so they
must be compiled with the same compiler, profile and workspace as the launcher.
The workflows therefore check out the Kite workspace at a chosen ref, drop the
extension crate into `kite/extensions/ext-under-test`, register it as a
workspace member (Kite itself ships no bundled extensions, so its `members`
array only lists `crates/*` and excludes `extensions/`), and build both from the
same Cargo workspace.

## Workflows

### `build-extension.yml` — build a Kite extension DLL

```yaml
permissions:
  contents: write

jobs:
  build:
    uses: kite-official/kite-build-actions/.github/workflows/build-extension.yml@main
    with:
      kite_ref: v0.1.0          # Kite tag/branch/commit providing the matching SDK (default: main)
      extension_path: "."       # extension crate directory in your repo
      run_tests: true           # run `cargo test --release -p <package>`
      publish_release: true     # on tags, publish <package>-windows-x64.zip as a GitHub Release asset
```

Outputs: `package_name`, `dll_name`, `artifact_name`.
The workflow uploads a workflow artifact named
`kite-ext-<package>-windows-x64` containing `<package>-windows-x64.zip` (the
DLL at the archive root). When triggered from a tag and `publish_release` is
true, the same zip is attached to a GitHub Release for that tag.

### `build-launcher.yml` — build `kite.exe`

```yaml
permissions:
  contents: write

jobs:
  build:
    uses: kite-official/kite-build-actions/.github/workflows/build-launcher.yml@main
    with:
      run_tests: true
      build_setup: true          # also build installer/*.iss into KiteSetup-<version>.exe
      publish_release: true      # on tags, publish the zip (and setup) as GitHub Release assets
```

Runs `cargo test --release -p kite-core`, `cargo build --release --workspace`
and `python tools/package.py` from the Kite repository, producing
`kite-windows-x64.zip` containing `kite.exe`, `README.md` and `LICENSE`.
The launcher ships **without extensions** — every extension lives in its own
repository (built by `build-extension.yml`) and is installed from
设置 → 扩展商店.

Outputs: `zip_name`, `artifact_name`, `setup_name` (empty when no setup was built).

#### Setup installer (`build_setup: true`)

When the caller repository contains `installer/*.iss`, the workflow compiles the
first script with Inno Setup 6 (`ISCC.exe`, installed with Chocolatey when the
runner image does not ship it) and uploads `KiteSetup-<version>.exe` as the
`kite-setup` artifact — plus a Release asset on tag builds. Repositories without
an `installer` directory simply skip this step.

The version comes from the tag (leading `v` stripped) on tag builds, otherwise
from the root `Cargo.toml`. The script is compiled with these preprocessor
defines (all paths absolute — ISCC resolves relative paths against the script
directory):

| Define | Value |
| --- | --- |
| `MyAppVersion` | e.g. `0.3.0` |
| `SourceDir` | `<repo>\dist\kite-windows-x64` (the unpacked package) |
| `OutputDir` | `<repo>\dist` |
| `OutputBaseFilename` | `KiteSetup-<version>` |
| `IconFile` | `<repo>\dist\kite.ico`, only when `tools/make_ico.py` and `assets/icon.png` exist |

`python tools/make_ico.py <png> <out.ico>` converts a PNG into a multi-size
Windows icon (pure standard library, no Pillow required).

## Notes

- GPUI's D3D11 shaders are precompiled in `kite/assets/shaders` and wired via
  `kite/.cargo/config.toml` (`GPUI_SHADERS_DIR`), so no Windows SDK `fxc.exe`
  is required during the build.
- Binaries built by these workflows on `windows-latest` are MSVC builds.
  A locally built launcher/extension pair must come from the same local
  workspace and toolchain; do not mix locally built DLLs with Release
  downloads.
