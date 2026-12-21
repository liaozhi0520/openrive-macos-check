# OpenRive CLI on macOS

[![macOS tests](https://github.com/liaozhi0520/openrive-macos-check/actions/workflows/mac-check.yml/badge.svg)](https://github.com/liaozhi0520/openrive-macos-check/actions/workflows/mac-check.yml)

This repository checks the portable animation CLI built from [OpenRive 0.2.6](https://github.com/UpstandPlatform/OpenRive/tree/55775067f358f85e30d2ffca7550e71a9bc17543). It uses the standard GitHub Actions macOS 15 and 26 runners for Apple Silicon and Intel. It is independent of the upstream project.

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

Maintainers can select 15 or 26 and rerun the workflow from [Actions](https://github.com/liaozhi0520/openrive-macos-check/actions/workflows/mac-check.yml). Tests do not run automatically on issues or pull requests. CI does not test Finder downloads, Gatekeeper launch prompts, Safari playback or other macOS versions.

OpenRive is MIT-licensed, copyright 2026 Upstand. See the licenses folder and assets/Rive-LICENSE.txt in each archive for notices.

## Observed results

[macOS 26.7.3](https://github.com/liaozhi0520/openrive-macos-check/actions/runs/50789180809) and [macOS 15.8.3](https://github.com/liaozhi0520/openrive-macos-check/actions/runs/50788325796) passed on arm64 and x86_64. All 54 sampled frames were byte-identical across OS versions on the same CPU architecture. Their Beacon Rive exports matched the Windows x64 reference byte-for-byte (SHA-256 `4d59331acf59502b20334c69b55734ae8a5e1dee711bb727ad6905712d5ea776`). On the 54 sampled 520 × 520 frames the Intel PNGs were byte-identical to Windows. Apple Silicon produced the same alpha values with a maximum difference of 2 out of 255 per premultiplied color channel. Editable exports had the same JSON structure and values after remapping generated object IDs and references.

