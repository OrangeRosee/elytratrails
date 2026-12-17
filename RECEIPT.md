# Package receipt: Elytra Contrails 0.1.0

| field | value |
|---|---|
| version | `0.1.0` |
| file | `elytratrails-0.1.0.hmod` |
| bytes | 92,678 |
| sha256 | `51bcefe33a8abfe12bb4b8f346723c65d2503529ebc817f7d03bb3c328737442` |
| source | tag `v0.1.0`: the tree there is the source that produced the archive |
| game | 26.3 |
| horizon | `8c402229c92778294e2a729623355f8427372a3c` |
| horizon-mixins | `e59da9094f0c2fdda6c627fe9eff22dec6a906f0` |

## Verification

- Built with `cargo horizon-mod build` against the SDK of the pinned Horizon build, on Windows 11, 2026-12-17. The mod uses only the SDK, so it ships no Cargo.lock.
- `cargo horizon-mod check` on this file passes: native-mod, native-1, portable.
- The unit tests of the game-independent modules `config`, `presets`, `geom`, `twirl` and `trail` pass (27 tests).
- The source also type-checks against the prebuilt API of the 7ec3f5b Nightly.
- In game: built in the Horizon Launcher on the 7ec3f5b Nightly and tried in singleplayer by the author.
