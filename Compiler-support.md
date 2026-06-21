CP2K follows the Fortran 2008 standard. Compiler support depends on the compiler version, platform,
MPI implementation, build mode, enabled optional libraries, and accelerator backend.

The [CP2K Dashboard](https://dashboard.cp2k.org/) provides the current status of individual test
configurations, along with regarding commits. This page summarizes project-level support status and
known compiler-specific limitations.

## Status legend

| Status                                 | Meaning                                                                                                     |
| -------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| 🟢 **Supported**                       | Continuously tested in a representative CP2K configuration and suitable for normal use.                     |
| 🟡 **Supported with known limitation** | CP2K is usable, but a tracked limitation affects a particular platform, build mode, or feature combination. |
| 🔴 **Unsupported**                     | Known not to build or work reliably with current CP2K.                                                      |

## Current compiler support

| Compiler / platform      | Version(s)                         | Status                                 | Recommended use                                                    | Known limitations and notes                                                                                                                                                                                                                                                          |
| ------------------------ | ---------------------------------- | -------------------------------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| GNU GCC on Linux x86_64  | **9–15**                           | 🟢 **Supported**                       | **Recommended default compiler family for Linux CPU builds.**      | GCC is CP2K's primary compiler family and receives broad continuous coverage.                                                                                                                                                                                                        |
| GNU GCC on Linux x86_64  | **16**                             | 🟡 **Supported with known limitation** | Suitable for normal use and local builds.                          | The Fedora Rawhide debug build currently fails because a GCC 16 deprecation warning is promoted to an error by `-Werror`. Normal builds and use are unaffected; this is a source-cleanliness and CI-policy issue, not a general compiler, runtime, or numerical-correctness problem. |
| GNU GCC on Linux aarch64 | Tested Linux configurations        | 🟢 **Supported**                       | Suitable for Linux ARM64 systems matching Dashboard coverage.      | Optional-library and accelerator coverage is narrower than for Linux x86_64.                                                                                                                                                                                                         |
| GNU GCC on macOS arm64   | Tested Homebrew GCC configurations | 🟡 **Supported with known limitation** | Suitable for local development and supported macOS configurations. | ELPA and LIBXSMM are not supported in the tested Homebrew GCC configuration; verify the intended MPI and dependency combination.                                                                                                                                                     |
| GNU GCC                  | < 9                                | 🔴 **Unsupported**                     | Do not use.                                                        | Too old for current CP2K language requirements and modern dependency stacks.                                                                                                                                                                                                         |
| Intel oneAPI             | Current releases                   | 🔴 **Unsupported**                     | Do not use.                                                        | Incomplete Fortran standards support; newer `ifx` releases also have unresolved compiler and regression issues.                                                                                                                                                                      |
| LLVM Flang               | Current releases                   | 🔴 **Unsupported**                     | Do not use.                                                        | Current LLVM Flang rejects source constructs used by CP2K under its standard-conformance checks, so CP2K does not currently build successfully. Older Flang variants had additional compiler and language-support issues.                                                            |

Regarding older information, see https://www.cp2k.org/dev:compiler_support.