# ErsatzTV fork of FFmpeg-Builds

This fork is not a standalone entry point and publishes no ffmpeg releases. It is the native build
recipe for [ErsatzTV-ffmpeg](https://github.com/ErsatzTV/ErsatzTV-ffmpeg), which pins it as a
submodule and supplies everything that makes a build ETV's: the ffmpeg patch set, the upstream
release commit, the locked dependency image digests and the version suffix. Get ETV ffmpeg builds
from the [ErsatzTV-ffmpeg releases](https://github.com/ErsatzTV/ErsatzTV-ffmpeg/releases).

What this fork adds on top of BtbN's recipes:

- `build.sh` release mode (`FFBUILD_RELEASE=1`): requires a digest-pinned dependency image, the
  expected upstream commit, an explicit patch directory (`FFMPEG_PATCHES_DIR`) and version suffix.
- `.github/workflows/deps.yml`: builds and publishes only the `gpl 9.1` dependency images for
  win64, linux64 and linuxarm64, and exports their digests as `images.lock.json`. There are no
  scheduled or release builds.
- Dependency changes: libva pinned to 2.20.0 (`scripts.d/50-vaapi/50-libva.sh`) so linux64 builds
  run on distros that ship libva 2.20, and a libvpl dispatcher patch
  (`patches/libvpl/`) that finds legacy Media SDK runtimes on an Intel GPU that is not the primary
  adapter (see [intel/libvpl#187](https://github.com/intel/libvpl/pull/187)).

Upstream's README follows; its auto-build and release sections do not apply to this fork.

# FFmpeg Static Auto-Builds

Static Windows (x86_64) and Linux (x86_64) Builds of ffmpeg master and latest release branch.

Windows builds are targetting Windows 7 and newer, provided UCRT is installed.
The minimum supported version is Windows 10 22H2, no guarantees on anything older.

Linux builds are targetting RHEL/CentOS 8 (glibc-2.28 + linux-4.18) and anything more recent.

## Auto-Builds

Builds run daily at 12:00 UTC (or GitHubs idea of that time) and are automatically released on success.

**Auto-Builds run ONLY for win(arm)64 and linux(arm)64. There are no win32/x86 auto-builds, though you can produce win32 builds yourself following the instructions below.**

### Release Retention Policy

- The last build of each month is kept for two years.
- The last 14 daily builds are kept.
- The special "latest" build floats and provides consistent URLs always pointing to the latest build.

## Package List

For a list of included dependencies check the scripts.d directory.
Every file corresponds to its respective package.

## How to make a build

### Prerequisites

* bash
* docker

### Build Image

* `./makeimage.sh target variant [addin [addin] [addin] ...]`

### Build FFmpeg

* `./build.sh target variant [addin [addin] [addin] ...]`

On success, the resulting zip file will be in the `artifacts` subdir.

### Targets, Variants and Addins

Available targets:
* `win64` (x86_64 Windows)
* `win32` (x86 Windows)
* `linux64` (x86_64 Linux, glibc>=2.28, linux>=4.18)
* `linuxarm64` (arm64 (aarch64) Linux, glibc>=2.28, linux>=4.18)

The linuxarm64 target will not build some dependencies due to lack of arm64 (aarch64) architecture support or cross-compiling restrictions.

* `davs2` and `xavs2`: aarch64 support is broken.
* `libmfx` and `libva`: Library for Intel QSV, so there is no aarch64 support.

Available variants:
* `gpl` Includes all dependencies, even those that require full GPL instead of just LGPL.
* `lgpl` Lacking libraries that are GPL-only. Most prominently libx264 and libx265.
* `nonfree` Includes fdk-aac in addition to all the dependencies of the gpl variant.
* `gpl-shared` Same as gpl, but comes with the libav* family of shared libs instead of pure static executables.
* `lgpl-shared` Same again, but with the lgpl set of dependencies.
* `nonfree-shared` Same again, but with the nonfree set of dependencies.

All of those can be optionally combined with any combination of addins:
* `4.4`/`5.0`/`5.1`/`6.0`/`6.1`/`7.0`/`7.1`/`8.0`/`8.1`/`9.0` to build from the respective release branch instead of master.
* `debug` to not strip debug symbols from the binaries. This increases the output size by about 250MB.
* `lto` build all dependencies and ffmpeg with -flto=auto (HIGHLY EXPERIMENTAL, broken for Windows, sometimes works for Linux)
