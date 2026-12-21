# OpenRive CLI on macOS

[![macOS tests](https://github.com/liaozhi0520/openrive-macos-check/actions/workflows/mac-check.yml/badge.svg)](https://github.com/liaozhi0520/openrive-macos-check/actions/workflows/mac-check.yml)

This repository checks the portable animation CLI built from [OpenRive 0.2.6](https://github.com/UpstandPlatform/OpenRive/tree/55775067f358f85e30d2ffca7550e71a9bc17543). It uses the standard GitHub Actions macOS 15 runners for Apple Silicon and Intel. It is independent of the upstream project.

The [test release](https://github.com/liaozhi0520/openrive-macos-check/releases/tag/test-v1.2) contains a separate archive for each processor. Each contains one CLI, the architecture selector, review templates, dependency notices and an original geometric test fixture. The binaries are ad hoc signed test builds without Apple Developer ID signing or notarization.

| Target | Native binary SHA-256 |
| --- | --- |
| arm64 | `619bbf0eb8f23b32baa7600d54fe95844afefcb3c4a79fb2889cc0615641405d` |
| x64 | `0d2a4fd004a93d859ef26f00487618ceb0facc8c20949978232fa9b3c9d0badc` |

## Test coverage

1. Check the runner CPU, archive digest, extracted permissions, executable digest and native signature.
2. Invoke the launcher from a path containing spaces and non-ASCII characters. Check the reported version and architecture.
3. Limit PATH to macOS system directories, import an SVG and build the Beacon demo.
4. Check six timelines, all 30 directed transitions, a full automatic cycle and 54 sampled poses. Render one additional PNG using the standalone render command.
5. Save the reports, frames, exported files and offline review page as workflow artifacts for three days.

Maintainers can rerun the workflow from [Actions](https://github.com/liaozhi0520/openrive-macos-check/actions/workflows/mac-check.yml). Tests do not run automatically on issues or pull requests. CI does not test Finder downloads, Gatekeeper launch prompts, Safari playback or other macOS versions.

OpenRive is MIT-licensed, copyright 2026 Upstand. See the licenses folder and assets/Rive-LICENSE.txt in each archive for notices.
