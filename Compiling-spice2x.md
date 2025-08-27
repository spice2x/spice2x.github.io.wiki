### Recommended method - Docker

Use Docker scripts included with source (`build_docker.sh` / `build_docker.bat`). The Docker image is based on Arch. This is the method used to produce release packages and in continuous integration.

If you notice that the Docker method stopped compiling, please file a bug. Occasionally the images on Docker repository get updated and break the build.

If you fork the repo, you will also inherit Github Actions configuration that will run the Docker build scripts as part of CI.

### Arch

See [`README.md`](https://github.com/spice2x/spice2x.github.io/blob/main/src/spice2x/README.md) included in the source file for more details on compiling on Arch Linux.

If you're on Windows, WSL with Arch should also work in theory.

### Ubuntu

Setting up the environment in Ubuntu: https://github.com/spice2x/spice2x.github.io/issues/58

If you're on Windows, WSL with Ubuntu should also work in theory.

### Other environments and compilers

Not supported; specifically, MSVC on Windows is not supported due to incompatibility and cost of maintenance. We do occasionally accept PRs that fix compilations in such environments, but don't expect every release to build in unsupported environments.

### Compiling for WinXP

Unfortunately, due to upstream toolchain changes, it has become extremely cumbersome to maintain a consistent & reproducible compilation environment that can produce binaries for Windows XP. Additionally, the project has accumulated code over time that do not compile on XP.

While we understand that many arcade cabs are still running Windows XP, it has become a lower priority requirement for spice2x due to additional cost. Please stick to bemanitools or older versions of spicetools.

Details: this is due to MinGW dropping support for it. In theory, if you recompiled MinGW with the correct flags set for XP compatibility, remove some of the new code that fail to compile, it would work in theory. [Issue 109](https://github.com/spice2x/spice2x.github.io/issues/109)

## Help! spice2x suddenly stopped compiling!

Most likely, this is due to some upstream change in MinGW. This is the unfortunate result of relying on Arch tool chain. Please report a bug or file a PR.

