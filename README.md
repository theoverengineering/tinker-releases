# tinker-releases

Prebuilt helper programs for the Tinker app for macOS. Tinker plugins download them automatically, so there is nothing to install by hand.

| Program | Used for |
| --- | --- |
| `image-worker` | Image previews and conversion |
| `computer-use-worker` | Controlling the computer on the user's request |
| `tinyasr-worker` | Local speech recognition |

- Platform: macOS on Apple Silicon (arm64).
- Each program version has its own [release](https://github.com/theoverengineering/tinker-releases/releases). Published files are never replaced: a fix always gets a new version.
- Every release contains `SHA256SUMS.txt`, `THIRD_PARTY_LICENSES.txt` and `COPYRIGHT-library.html` (Rust standard library notices).
- Speech models are not hosted here. Tinker downloads them from [dkaraush/tinyasr](https://github.com/dkaraush/tinyasr).

This repository contains no source code.
