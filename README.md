# tv-test-packages

Authorized **test packages** for the TerraGlyph TV app's package pipeline
(WP-085 in [barefootbetters/terraglyph-engine](https://github.com/barefootbetters/terraglyph-engine)).
A test build of the app downloads a package from a URL in a manifest, refuses
it unless its size and SHA-256 match, extracts it (game data only, never code)
and adds it to ScummVM's library. The manifest format is documented in
terraglyph-engine's `docs/reference/tv-package-manifest.md`.

**Game data lives only on this repo's
[Releases](https://github.com/barefootbetters/tv-test-packages/releases), never
in git.** Only freely redistributable data is hosted here. Anything licensed is
hosted elsewhere, behind access control.

## Release `packages-2026-11-26`

| Asset | Size (bytes) | SHA-256 | What it is |
|---|---|---|---|
| `bass-cd-1.2.zip` | 69,377,781 | `53209b9400eab6fd7fa71518b2f357c8de75cfeaa5ba57024575ab79cc974593` | *Beneath a Steel Sky*, CD talkie, freeware, unmodified (the file ScummVM distributes) |
| `bass-cd-1.2.1.zip` | 69,391,078 | `1576aae92766f5f07c860c199597db9d6badee7117e21ddd79374ba074c23197` | **Modified version**: the same game files plus `WP-085-update-marker.txt`, so it hashes differently. Used to test a game-data update |
| `neg-wrong-hash.zip` | 199 | `0d1c9c751d3000488ed1c09f5c02b0c3fe2b093346b8bdbee7dab732b7c1d220` | Negative test: the manifest lists a deliberately wrong SHA-256 (last digit `1`) |
| `neg-zip-slip.zip` | 361 | `d18c2717e8ef0ca05c8b271f5d34239e794d0aedb735c9094b213d1babf8f545` | Negative test: an entry (`../../escaped.txt`) that escapes the package folder |
| `neg-elf.zip` | 186 | `105ad767608ba83ed0728770cb3ce2bf4b2aadbe419b7481fc8898aa5f9aa080` | Negative test: a file that starts with the ELF magic number |
| `neg-so.zip` | 144 | `d49bb19ff6f053bee94e3d1798e5944f0108df8ff3eff619604ca56c2053fbda` | Negative test: a file named `.so` |
| `manifest.json` | | | BASS 1.2 plus the four negative tests, all hosted here |
| `manifest-mirror.json` | | | BASS 1.2 from a second host, `downloads.scummvm.org` (the host-independence test) |
| `manifest-update.json` | | | BASS 1.2.1 (the update test) |

The manifests are also in [manifests/](manifests/) for review.

## Beneath a Steel Sky license

*Beneath a Steel Sky* is © Revolution Software Ltd, released as freeware in
2003. Its `readme.txt`, kept intact inside both zips, allows free distribution
provided the readme and all copyright notices and disclaimers stay intact, no
fee is charged for the game itself, and a modified version carries a prominent
notice that it's modified. `bass-cd-1.2.1.zip` is such a modified version: it
adds one text file and changes nothing else, and this README and the file
itself say so. The ScummVM engine is © The ScummVM Team.
