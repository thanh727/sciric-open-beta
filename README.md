# SciRIC Open Beta

SciRIC is the Scientific Research and Innovation Center. This open-source
collection supports reproducible scientific software and communication.
The tools help researchers manage evidence, test local workflows, review
technical outputs, and create academic presentations using Codex.

[Read the Open Beta announcement](ANNOUNCEMENT.md).

## Published packages

| Package | Release | Purpose |
| --- | --- | --- |
| [Codex Resource Optimizer](https://github.com/thanh727/codex-resource-optimizer) | [0.2.5](https://github.com/thanh727/codex-resource-optimizer/releases/tag/v0.2.5) | Bounded context inspection, resource policy and local runtime observation. |
| [Continuous Evolution Engine](https://github.com/thanh727/continuous-evolution-engine-open-beta) | [0.3.3](https://github.com/thanh727/continuous-evolution-engine-open-beta/releases/tag/v0.3.3) | Scoped learning, evidence review, and skill and plugin Builders. |
| [Academic Presentation Studio](https://github.com/thanh727/academic-presentation-studio-open-beta) | [0.4.2](https://github.com/thanh727/academic-presentation-studio-open-beta/releases/tag/v0.4.2) | Academic storytelling, figures, presentation design and editable PowerPoint output. |
| [Bioinformatics Software Studio](https://github.com/thanh727/bioinformatics-software-studio-open-beta) | [0.6.2](https://github.com/thanh727/bioinformatics-software-studio-open-beta/releases/tag/v0.6.2) | Scientific software development, validation and lifecycle workflows. |
| [Editorial Board](https://github.com/thanh727/editorial-board) | [0.1.0](https://github.com/thanh727/editorial-board/releases/tag/v0.1.0) | Single-editor and multi-role editorial review. |
| [SciRIC Unified Core](https://github.com/thanh727/sciric-core) | [0.1.9](https://github.com/thanh727/sciric-core/releases/tag/v0.1.9) | Local registry, installer and native Codex handoff for 26 capabilities. |
| [SciRIC Control Panel](https://github.com/thanh727/sciric-control-panel) | [0.1.3 source](https://github.com/thanh727/sciric-control-panel/releases/tag/v0.1.3) | SwiftUI configuration and diagnostics for Unified Core. |

All seven packages are MIT Open Beta releases. Check included notices for
separately licensed dependencies. The initial public collection represents
the modules listed above. Native macOS verification covers these versions.
Windows native and Linux remain NOT_VERIFIED for the portable packages.
Control Panel is an Apple Silicon macOS 14+ source build. A signed and
notarized DMG remains pending.

## Get started

Choose the Core release for the combined profile or a standalone package
for a specific workflow. Download the release ZIP and its SHA-256 sidecar.
Verify the digest and follow the package README. The Core defaults to an
independent Open Beta profile. In that profile Codex owns native permissions.
Build Control Panel locally from its source release if you prefer the macOS UI.

Open an issue in the affected repository with the release tag, OS, Codex
version, minimal reproduction and synthetic sample data. Discuss changes
to accepted behavior in the issue before opening a pull request.
