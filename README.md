# oam-toolchain-blobs

Byte-identical, sha256-verified copies of the prebuilt toolchain blobs a
`V8_FROM_SOURCE` build of rusty_v8 v150.0.0 downloads from Google, so oam's
V8 builds can fetch them from GitHub instead. Nothing here is built or
modified by YawLabs; every file is the upstream object unchanged.

## Layout

Each Google platform folder is one release, so the download URL keeps
Google's layout `<base>/<platform>/<file>`:

| release | contents | upstream |
|---|---|---|
| `Linux_x64`, `Mac`, `Mac_arm64`, `Win` | `clang-llvmorg-23-init-10931-g20b6ec66-11.tar.xz` and `rust-toolchain-4c4205163abcbd08948b3efab796c543ba1ea687-4-llvmorg-23-init-10931-g20b6ec66.tar.xz` | `https://commondatastorage.googleapis.com/chromium-browser-clang/<platform>/<file>` |
| `cipd` | `gn-<cipd-platform>-<sha256>.zip`, `ninja-<cipd-platform>-<sha256>.zip` | CIPD `gn/gn/<platform>` @ `git_revision:3357c4f51b1a9e676378c695dd9c7e9911c35ee6`, `infra/3pp/tools/ninja/<platform>` @ `version:3@1.12.1.chromium.4` |
| `sysroots` | Debian bullseye amd64 sysroot, named by its sha256 like upstream | `https://commondatastorage.googleapis.com/chrome-linux-sysroot/<sha256>` |
| `manifest` | `SHA256SUMS`, `provenance.tsv` | - |

There is no `gn/gn/windows-arm64` CIPD package; Windows arm64 uses the
`windows-amd64` gn (as Chromium does) with the native `windows-arm64` ninja.

## Use

    CDS_CLANG_BUCKET_OVERRIDE=https://github.com/YawLabs/oam-toolchain-blobs/releases/download

makes `tools/clang/scripts/update.py` fetch clang from here. The rust
toolchain URL is hardcoded in rusty_v8's `tools/rust_toolchain.py` and needs
the oam patch. Verify every download against `SHA256SUMS` in the `manifest`
release; `provenance.tsv` records each file's upstream URL and the
upstream-published hash it was checked against (v8/DEPS `sha256sum`,
`sysroots.json` `Sha256Sum`, or the CIPD instance id).

## License

The blobs are Chromium/LLVM/Rust/gn/ninja/Debian build outputs, redistributed
unchanged under their own upstream licenses, which ship inside each archive.
