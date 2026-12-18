# Stride 4.4 dependencies

The recipes of the third-party libraries as Stride 4.4 (the `master-4.4` branch of
[stride3d/stride](https://github.com/stride3d/stride)) uses them. For the current ones, see `master`.

To build one, start its `Dep: ...` workflow by hand with **Use workflow from: master-4.4**.

- **Packages**: `dep-spirv-tools.yml`, `dep-spirv-cross.yml`, `dep-lavapipe.yml`, `dep-llvm-windows.yml` and
  `dep-gettext.yml` build and pack a package, then publish it to nuget.org once a maintainer approves the `production`
  environment (`dep-publish.yml`). Give the package version as an input: left empty, it is the date (`2026.12.18`),
  which sorts above the builds of `master`. Assimp has only its recipe here: `dep-assimp.yml` of `master` builds it.
- **Committed binaries**: the other workflows build libraries that stride's `master-4.4` commits in its `deps/<name>`
  folders, in Git LFS. Copy the files of the artifact there, and commit them.

These workflows come from before the build numbers and the symbols releases of `master`: they don't compute their
version and keep no debug files.
