# Video Compressor · FFmpeg engine sources

## Video Compressor 1.0.1 (version code 7)

[Download the complete engine source ZIP](https://github.com/ibardawil/VideoCompressor-Engine-Sources/releases/download/ffmpeg-6.0-c7e210e5-98d33c48/ffmpeg-6.0-c7e210e5-98d33c48.zip) · [Release details and executable hashes](https://github.com/ibardawil/VideoCompressor-Engine-Sources/releases/tag/ffmpeg-6.0-c7e210e5-98d33c48)

The ZIP contains the sources, FFmpeg 6.0 repair patch, build scripts, notices and replacement instructions for the two ARM64 programs. Check the file size of 27,388,799 bytes and SHA-256 `305341f0e337acf4ba7f0f1c67e4cba203adf1e02bea413da0bc04d2c629476f`. Extract the ZIP and follow its README. The automatically generated repository snapshots contain only this guide.

## Earlier edition for Video Compressor 1.0.0

[Download the complete engine source archive (ZIP, 25.9 MiB)](https://github.com/ibardawil/VideoCompressor-Engine-Sources/releases/download/ffmpeg-6.0-07580c76-44882051/ffmpeg-6.0-07580c76-44882051.zip)

This edition corresponds to the two FFmpeg 6.0 command-line programs built for Video Compressor 1.0.0 (version code 1), Android ARM64, API 24 and later. The filename suffix `.so` is used for Android packaging. Each program runs as its own process. The second supports additional input formats and decoders.

Choose **ffmpeg-6.0-07580c76-44882051.zip** under [release assets](https://github.com/ibardawil/VideoCompressor-Engine-Sources/releases/tag/ffmpeg-6.0-07580c76-44882051). GitHub’s automatically generated repository snapshots contain only this guide. The linked asset is available without payment, registration or additional terms.

## Identify and verify the download

| Item | Value |
|---|---|
| Bytes | 27,142,058 |
| SHA-256 | `b10409d737fbe325f8609a63251e894b5aa913501f4a7fe54c65774460c15775` |
| libmedia_core.so SHA-256 | `07580c761829678184001064e576a501f126d3c183d1f718b3628d5bd549a68c` |
| libmedia_fallback.so SHA-256 | `44882051a51211d14e49f882ab65baef95b87acbf62096cfc9bf7d524afc2b03` |

```sh
set -eu
file=ffmpeg-6.0-07580c76-44882051.zip
printf '%s  %s\n' b10409d737fbe325f8609a63251e894b5aa913501f4a7fe54c65774460c15775 "$file" | shasum -a 256 -c -
mkdir engine-07580c76
unzip -q "$file" -d engine-07580c76
cd engine-07580c76
shasum -a 256 -c SHA256SUMS
```

## What is included

The archive includes the eight source packages below, 14 notice files, modification information, the build script, the Arm-derived math helper, installation instructions and a program replacement tool. The path `app/src/main/assets/licenses/` contains notice texts only. The archive covers the engine. The Android application, server and signing keys are separate.

The two modified FFmpeg programs are distributed under **GNU GPL version 3 or later**, without warranty to the extent permitted by law. You may copy, modify and redistribute the covered programs under those terms. See `NOTICE.txt` and `app/src/main/assets/licenses/FFmpeg-GPL-3.0.txt` inside the archive. The underlying components retain their licenses, copyrights and individual file notices.

| Component | Source licensing and references inside the component |
|---|---|
| [FFmpeg](https://ffmpeg.org/legal.html) 6.0 | Primarily LGPL-2.1-or-later. This configuration enables GPL and version 3. See LICENSE.md and the COPYING files. |
| x264 eaa68fad9e5d201d42fde51665f2d137ae96baf0 | GPL-2.0-or-later under x264.h and COPYING. |
| x265 3.4 | GPL-2.0-or-later under source/x265.h and COPYING. |
| [LAME](https://lame.sourceforge.io/) 3.100 | GNU Library GPL version 2 or later for the encoder. See include/lame.h, COPYING and LICENSE. The decoder is disabled. |
| libaom 3.6.1 | BSD-2-Clause. See LICENSE and the separate Alliance for Open Media Patent License 1.0 in PATENTS. |
| libvpx 1.13.1 | BSD-3-Clause. See LICENSE and the separate WebM grant in PATENTS. |
| OpenCORE AMR 0.1.6 | Apache-2.0. See LICENSE and the PacketVideo notices. |
| Opus 1.4 | BSD-3-Clause. See COPYING and the [Opus license and patent information](https://opus-codec.org/license/). |
| [Arm optimized-routines](https://github.com/ARM-software/optimized-routines/tree/6af9c3ffa027a5095cea10cc920a969bffd93ba2/math/scalar) | Adapted sine-window coefficients and evaluation under the MIT option. See arm-window.txt and tools/vc_window.h. |

The unchanged upstream packages include documentation, tests and auxiliary files. Preserve their file-specific notices. These include BSD, MIT, ISC and other terms in third-party subdirectories. Patent grants have their own scope. This distribution makes no representation of patent clearance or rights to other software.

## Build the programs

Use a clean path without spaces on macOS or Linux. Install Bash, Make, CMake, a C/C++ host toolchain, pkg-config, tar with xz and gzip, standard Unix tools and both Android NDK versions shown below. Set ANDROID_HOME to your Android SDK directory. From the verified extraction directory run

```sh
mkdir -p bin
bash tools/build_media_core.sh "$ANDROID_HOME/ndk/28.2.13676358" "$PWD/sources" "$PWD/bin/libmedia_core.so" true "$ANDROID_HOME/ndk/25.2.9519653"
shasum -a 256 bin/*.so
```

The offline build uses the included source archives. The script applies the Android and linker settings, codec selection, AAC window modification and libvpx compiler adjustment. See `reference/media-programs.md` for reference hashes. Host differences and local modifications can change the output. To relink a modified library, apply your changes after extraction in a working copy of the build script and rebuild both commands.

## Test and replace

The enclosed README explains how to run each command independently on ARM64 and how to prepare an installation with replaced programs. Use a clean test device or emulator. Keep the original installation and its data intact. With Python 3.10 or newer, put your matching universal APK or complete ARM64 split set in an empty original/ directory and run

```sh
python3 tools/replace_programs.py bin unsigned original/*.apk
```

The helper verifies the original program hashes and writes unsigned copies. Follow the enclosed steps to align them for 16 KiB, sign all APKs with the same personal test key, verify them and install the full set. A different certificate cannot update the original installation in place. Signature-dependent services may be unavailable. No publisher key is required for a standalone build or a locally signed test copy.
