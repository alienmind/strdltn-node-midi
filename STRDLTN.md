# strdltn fork of node-midi

This is a fork of [Julusian/node-midi](https://github.com/Julusian/node-midi) (`@julusian/midi`, MIT). The
[strdltn](https://github.com/alienmind/strdltn) VS Code extension ships the native addon built here, so every binary
it loads is built from source we can see, by GitHub Actions, with a build provenance attestation.

The branch `strdltn` is upstream's tag `v3.9.0` with three changes and no change to the library's source:

- `.gitmodules` points `vendor/rtmidi` at [alienmind/strdltn-rtmidi](https://github.com/alienmind/strdltn-rtmidi),
  at the same commit upstream pins (`7e31b5b`, rtmidi 6.1.0, tagged `strdltn-6.1.0-7e31b5b` there).
- `.github/workflows/strdltn-release.yml` builds and publishes the binaries.
- This file.

Upstream's own workflows (`node.yaml`, `release-please.yaml`) are kept unchanged. `node.yaml` runs on a push to this
branch as a plain CI build; it publishes nothing, because it publishes only on `v*` tags.

## Releases

A tag `strdltn-v<upstream version>-<build>` (for example `strdltn-v3.9.0-1`) starts the workflow. It builds on a
native runner for each platform, loads the binary with Node and asks an input and an output for their port count,
and then makes a GitHub Release of the tag with:

| Asset | Content |
|---|---|
| `midi-win32-x64.tar.gz` | `prebuilds/midi-win32-x64/node-napi-v7.node` |
| `midi-win32-arm64.tar.gz` | `prebuilds/midi-win32-arm64/node-napi-v7.node` |
| `midi-darwin-x64.tar.gz` | `prebuilds/midi-darwin-x64/node-napi-v7.node` |
| `midi-darwin-arm64.tar.gz` | `prebuilds/midi-darwin-arm64/node-napi-v7.node` |
| `midi-linux-x64.tar.gz` | `prebuilds/midi-linux-x64/node-napi-v7.node` |
| `midi-linux-arm64.tar.gz` | `prebuilds/midi-linux-arm64/node-napi-v7.node` |
| `SHA256SUMS` | sha256 of each archive |

The Linux binaries are built in Debian bullseye, as upstream's are. Measured on `strdltn-v3.9.0-1`, they need
glibc 2.14 (x64) or 2.17 (arm64) and libstdc++ `GLIBCXX_3.4.21`, plus `libasound.so.2` at run time.

The layout and file names are those of the npm package's `prebuilds/` folder, so `load-native.js` (through
`pkg-prebuilds`) finds them in place. Each archive and each `.node` file has an attestation:

    gh attestation verify midi-win32-x64.tar.gz --repo alienmind/strdltn-node-midi

Not built: win32-ia32, linux-arm (32 bit) and linux musl, which upstream publishes and strdltn does not use.

## Update to a new upstream version

1. `git fetch upstream --tags` (upstream is `https://github.com/Julusian/node-midi.git`).
2. On `strdltn`: `git merge <upstream tag>`, keep our `.gitmodules` URL. If upstream moved `vendor/rtmidi`, tag that
   commit in `alienmind/strdltn-rtmidi` as `strdltn-<rtmidi version>-<sha7>` first and push the tag.
3. `git submodule sync && git submodule update --init`, check `git -C vendor/rtmidi rev-parse HEAD`.
4. Push, then tag `strdltn-v<new version>-1` and push the tag. A rebuild of the same upstream version takes the
   next build number (`-2`).
5. Copy the new tag and the lines of `SHA256SUMS` into the strdltn repository.
