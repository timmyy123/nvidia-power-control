# NvpwrControl

NVIDIA laptop GPU power unlock for RTX 40 & 50 series, with experimental support for RTX 20 & 30 series.

**Downloads and documentation: [www.nvpwrcontrol.site](https://www.nvpwrcontrol.site)**

## Open source

NvpwrControl is now open source under the [MIT License](LICENSE). The source code is in this repository:

- `NvpwrControl_Blackwell_Universal_v2_4_2_beta_adaptive_ui`: v2.4.2 for RTX 50 series (Blackwell)
- `NvpwrControl_Asus_Scar16_4090_v2_4_3`: v2.4.3 for RTX 40 series
- `MsiAfterburnerSync`: reapplies your MSI Afterburner overclock profile when MSI Center switches power modes

Ready-to-run builds are not included here. Download them from [www.nvpwrcontrol.site](https://www.nvpwrcontrol.site).

## About this repository

This repository is a fork of [LevinAi-arch/Nvpwrcontrol](https://github.com/LevinAi-arch/Nvpwrcontrol), but NvpwrControl here is a separate app. It is not the same software as "NvpwrControl Pro" by LevinAI, and the two projects are not affiliated.

How this project started, as GitHub recorded it:

- **14 Sep 2026:** LevinAI created the original repository, then named `rtx-5070ti-laptop-160w-power-limit`. It held two commits: a research README about one RTX 5070 Ti laptop, with no app code.
- **17 Sep 2026:** I forked it and added the NvpwrControl app, RTX 40 and 50 series support, and the NvpwrControl name.
- **19 Sep 2026:** LevinAI merged that work into his repository as [pull request #15](https://github.com/LevinAi-arch/Nvpwrcontrol/pull/15): 115 files changed, 15,636 lines added. Before this, his repository contained no app code.
- **4 Dec 2026:** his repository's history was rewritten to a single commit, so those contributions no longer appear in its commit list. They remain in this fork's history.
