# NvpwrControl

NVIDIA laptop GPU power unlock for RTX 40 & 50 series, with experimental support for RTX 20 & 30 series.

**Downloads and documentation: [www.nvpwrcontrol.site](https://www.nvpwrcontrol.site)**

## Buying safely

NvpwrControl is sold only at [www.nvpwrcontrol.site](https://www.nvpwrcontrol.site).

If you're not used to checking web addresses: anyone can get an address ending in `workers.dev`, `vercel.app`, `pages.dev`, `netlify.app` or `github.io` for free in a few minutes, without proving who they are. They're mostly used for hobby projects, uni assignments and new graduates' portfolios, not for serious commercial sales, unless it's a scam. That's also why scammers use them so often. Be very careful before paying on one of these addresses. An established business normally sells from a domain it owns.

![Google AI Overview answering "how likely it's scam if a workers.dev domain website asks for money": very high, treat it as a scam until you independently prove otherwise](docs/google-workers-dev-scam-risk.png)

*Google's AI Overview for "how likely it's scam if a workers.dev domain website asks for money". It cites security researchers at Fortra and Netskope, who reported sharp rises in phishing on `workers.dev` and `pages.dev`.*

## Source code

The source code is in this repository:

- `NvpwrControl_Blackwell_Universal_v2_4_2_beta_adaptive_ui`: v2.4.2 for RTX 50 series (Blackwell)
- `NvpwrControl_Asus_Scar16_4090_v2_4_3`: v2.4.3 for RTX 40 series
- `MsiAfterburnerSync`: reapplies your MSI Afterburner overclock profile when MSI Center switches power modes

Ready-to-run builds are not included here. Download them from [www.nvpwrcontrol.site](https://www.nvpwrcontrol.site).

## About this repository

This repository is a fork of [LevinAi-arch/Nvpwrcontrol](https://github.com/LevinAi-arch/Nvpwrcontrol), but NvpwrControl here is a separate app. It is not the same software as "NvpwrControl Pro" by LevinAI, and the two projects are not affiliated.

![Commit list of the main branch of LevinAi-arch/Nvpwrcontrol](docs/upstream-main-commits.webp)

*The `main` branch of LevinAi-arch/Nvpwrcontrol, which is no longer the repository's default branch.*

How the project developed, as GitHub recorded it:

- **14–15 Sep 2026:** LevinAI created the repository with a research README, and published the first NvpwrControl builds (up to v1.8.0) as zip files on its Releases page. His commits to the repository itself contain README files only.
- **18 Sep 2026:** I committed the v1.8.0 source code to the repository, together with my RTX 40 series support and a redesigned UI, in five commits.
- **19 Sep 2026:** LevinAI merged those commits as [pull request #15](https://github.com/LevinAi-arch/Nvpwrcontrol/pull/15). With 5 of the repository's 8 commits, GitHub listed me as its top contributor.
- **3 Dec 2026:** LevinAI's NvpwrControl Pro C98 was the first of his public releases to list RTX 40 series support, about 2½ months after I added it and sending him back the code. His earlier releases, v1.0 to v2.3.0, were for RTX 50 series laptops only.
- **4 Dec 2026:** LevinAI created a new branch with no shared history and made it the default, so GitHub's contributor list now shows only him. The full history, including my commits, is still on the repository's `main` branch.

### v1.8.0 and the current app

v1.8.0 relies on a test-signed kernel driver. Its own README says it needs Secure Boot turned off in UEFI and Windows test signing turned on. Many games with kernel-level anti-cheat, such as Valorant, refuse to run in that mode.

My RTX 40 series support isn't limited to v1.8.0. On 29 Sep 2026 I also added it to v2.4.2, the 2.x version that works with Secure Boot on, so games with kernel-level anti-cheat can still run. The current NvpwrControl (v2.4.x, the source in this repository) continues from there and doesn't install a kernel driver.

![Discord, 29 Sep 2026: I send v2.4.2 with RTX 40 series support added, and LevinAI asks "Did you add RTX 4000 support to version 2.4.2?"](docs/discord-2026-09-29-rtx40-v2.jpg)

*Discord, 29 Sep 2026. The download link has been removed.*

## December 2026: I won the DMCA, then Mark offered 50/50

I asked Mark for his consent before I started selling, and he agreed. He then filed a DMCA notice with Vercel against www.nvpwrcontrol.site, saying he never authorized me to sell. I easily proved that was false and won the DMCA. On 17 Dec 2026, Vercel closed the case: "no action is required from you". The site stayed up.

![Vercel Safety Team email, 17 Dec 2026: "We've closed this DMCA case, and no action is required from you."](docs/vercel-2026-12-17-dmca-closed.png)

*My email address has been removed.*

After I won the DMCA, I voluntarily asked him to discuss out of respect, although I didn't have to because he had already lost. On 18 Dec 2026, after discussion, Mark offered to keep selling together with a 50/50 profit split. I agreed and told him I would point the site to his once he gave the go. He never gave the go. Later that day he regretted it and said "neither party has accepted any proposals" and "All discussions were hypothetical". He even called his own proposal, the one I agreed to, hypothetical: "I confirm that my proposal was hypothetical".

![Discord, 18 Dec 2026: Mark's 50/50 offer, my reply, and his later messages calling it hypothetical](docs/discord-2026-12-18-levinai-offer.jpg)

*Discord, 18 Dec 2026.*
