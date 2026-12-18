# Package receipt: Elytra Contrails 0.1.1

| field | value |
|---|---|
| version | `0.1.1` |
| file | `elytra_contrails-0.1.1.hmod` |
| bytes | 92,942 |
| sha256 | `e23a1f627acf6d7117bd8d37461e274c2248bc958ce4d1ebbb0c9ac7068396d3` |
| source | tag `v0.1.1`: the tree there is the source that produced the archive |
| game | 26.3 |
| horizon | `8c402229c92778294e2a729623355f8427372a3c` |
| horizon-mixins | `e59da9094f0c2fdda6c627fe9eff22dec6a906f0` |

## Verification

- Built with `cargo horizon-mod build` against the SDK of the pinned Horizon build, on Windows 11, 2026-12-18. The mod uses only the SDK, so it ships no Cargo.lock.
- `cargo horizon-mod check` on this file passes: native-mod, native-1, portable.
- The unit tests of the game-independent modules `config`, `presets`, `geom`, `twirl` and `trail` pass (27 tests).
- In-game testing of 0.1.1 is pending.
