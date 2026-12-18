# Stride dependencies

The third-party libraries that [Stride](https://github.com/stride3d/stride) uses but doesn't build with the engine.
Each one is built by a `Dep: ...` workflow, `.github/workflows/dep-<name>.yml`, which you start by hand.

`dxtwrapper`, `msdfgen` and `vhacd` hold the C++ wrappers through which Stride calls DirectXTex, msdfgen and V-HACD:
each one builds into a single library with the library it wraps.

## Two kinds of dependencies

- **Packages**: `spirv-tools`, `spirv-cross`, `spirv-to-dxil`, `lavapipe`, `llvm-windows` and `assimp` hold the
  project or the `.nuspec` of a `Stride.Dependencies.*` package, and the patches of the build; `dep-gettext.yml` packs
  `Stride.GNU.Gettext` and `Stride.GNU.Getopt` from stride3d/gettextnet. The workflow builds and packs it, signs it
  and publishes it to nuget.org once a maintainer approves the `production` environment (`dep-publish.yml`).
  `sources/Directory.Packages.props` of stride3d/stride pins the version that Stride uses.
- **Committed binaries**: the other workflows (astcenc, bullet, celt, dxtwrapper, ffmpeg, freetype, moltenvk,
  msdfgen, nativepath, vhacd) build libraries that stride3d/stride commits in its `deps/<name>` folders, in Git LFS. To update one, run its
  workflow, copy the files of its artifact there, and commit them. The `VERSION.txt` (or `README.md`) of the folder
  names the version, the source, its commit and the run that built it.

## Versions

Every build has a version: the official version of what it builds, plus a build number. `2026.2.1` is the first build
of SPIRV-Tools v2026.2. The build metadata names the commit, `+g96545708d0`, with the owner first for a fork:
`+stride3d.g<commit>`. `.github/scripts/dep-version.ps1` computes it, and fails when it can't read the official version
from the sources. A package has it as its version, and committed binaries in the `Version:` line of their `VERSION.txt`.

The build number counts the `deps/<name>/<version>` tags of the symbols releases, here and in stride3d/stride (the
builds made before the move), and the versions of its packages on nuget.org. A dependency that moves from committed
binaries to a package keeps its numbering. Build 0 is a build from before the workflow numbered its builds: its
`Version:` line was written by hand.

To rebuild a dependency for Stride 4.4, use the `master-4.4` branch, which holds its recipes. For another older
release, create a branch here from the tag of the build it used.

## Testing a package before it is published

A pull request of stride3d/stride can test a package in all of its CI before a maintainer approves the publish: it
pins the version in `sources/Directory.Packages.props` and lists the URL of the run of this repository in
`deps/unpublished-packages.txt`. CI downloads the package from the artifacts of the run. Its gate fails until the file
is removed, once the package is on nuget.org.

## Debug files

The libraries that Stride ships have no debug info and no local symbols: ELF files are stripped
with `objcopy --strip-unneeded`, Mach-O dylibs with `strip -S -x`, static archives with `strip -S`
(`.github/scripts/dep-split-debug.sh`), and the `.pdb` of a DLL isn't shipped. Only the exported functions keep their
names.

The workflow keeps the debug files as a GitHub release of this repository named `deps/<name>/<version>`
(`dep-symbols.yml`), where `<name>` is the one of its `dep-<name>.yml`: the `Debug files:` line of the `VERSION.txt`
links to it. Every workflow that builds native code does this. FFmpeg's does it for the libraries that games load, not
for its `ffmpeg` command line, which is built without debug info. LLVM.Windows repackages upstream's release, which has
no debug files. Binaries built before a workflow did this have no release.

To debug with them, download the zip of the platform from the release:

- Windows: add the folder of the `.pdb` to the symbol path of the debugger (in Visual Studio, Tools > Options >
  Debugging > Symbols), or put it next to the DLL.
- macOS and iOS: put the `.dSYM` next to the `.dylib`, or load it in lldb with `target symbols add <file>`.
- Linux and Android: put the `.so.debug` next to the `.so`: its `.gnu_debuglink` names it, so gdb and lldb load it. Or
  load it in lldb with `target symbols add <file>`, or look up an offset with `llvm-symbolizer --obj=<file> <offset>`.
- Static archives (`.a`, linked into iOS and macOS apps): the game's `.dSYM` names the function of a frame and the
  offset in it, but has no file and line. The release has the `.a` with DWARF.
  `ZERO_AR_DATE=1 strip -S -o shipped.a libfreetype.a` gives the shipped archive byte for byte, and
  `libfreetype.a.sha256` is its checksum. Take the object file of the function out of it (`ar x`), find the address of
  the function in it (`nm`), add the offset minus 1, and look up that address with
  `llvm-addr2line -e <object file> <address>`.

## Forks

A fork builds every dependency, and keeps the debug files as releases of the fork. It doesn't publish: only this
repository has the `production` environment. Its build metadata names its owner.
