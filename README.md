<img width="100%" src="https://github.com/user-attachments/assets/cc2ef335-8ecb-4510-8962-adc03ac2821b" alt="lakshaya sharma header"/>

<p align="center">
  <em>ai infrastructure · agent harnesses · evals · inference engineering</em>
</p>

### what i do

i build ai systems that reason from evidence. retrieval is the easy part. my work sits in the seams: harnesses that hold models accountable, agents with bounded agency, evals that catch failure modes before they ship, and inference paths that run where they matter.

security roots. editorial eye. accuracy over speed.

### stack

`python` `typescript` `rust` `c++` `go` `c` `bash` `lua`

`pytorch` `llama.cpp` `vllm` `opencv` `docker` `aws` `cloudflare` `linux`

### hermes plugins

built for [hermes agent](https://github.com/NousResearch/hermes-agent). the first three are merged into its plugin catalog.

| plugin | what it does |
|---|---|
| [hermes-pilot](https://github.com/LangerSword/hermes-pilot) · [catalog pr](https://github.com/NousResearch/hermes-agent/pull/153787) | a real interactive tty: drive ssh, vim, htop, fzf, installers and repls, with human takeover. |
| [hermes-klieg](https://github.com/LangerSword/hermes-klieg) · [catalog pr](https://github.com/NousResearch/hermes-agent/pull/157717) | dcc bridge: detached, artefact-verified render jobs across blender, houdini, nuke, c4d, after effects and resolve. |
| [hermes-igni](https://github.com/LangerSword/hermes-igni) · [catalog pr](https://github.com/NousResearch/hermes-agent/pull/159369) | witcher-inspired card games for hermes: gwent rows, arena mana duel, pixel-art cards, tui and desktop tables. |
| [mosaic](https://github.com/LangerSword/mosaic) · [catalog pr](https://github.com/NousResearch/hermes-agent/pull/159726) <sub>open</sub> | design references in, original web systems out, with a measured visual gate. |

### selected work

| project | what it does | stack |
|---|---|---|
| [docket](https://github.com/LangerSword/docket) · [live](https://langersword.github.io/docket/) | release gates for flagsmith experiments. audits the wiring and refuses to ship what it can't verify. | python |
| [smelt](https://github.com/LangerSword/smelt) | oracle-first python to rust porting. speedup claims need a verified oracle. | python, rust |
| [gitone](https://github.com/LangerSword/gitone) · [live](https://gitone.langersword.in) | github profiles rendered as f1 driver cards. deterministic scoring, no model in the rating path. | typescript |
| [bahia-rosa](https://github.com/LangerSword/bahia-rosa) · [live](https://bahia.langersword.in) | in-browser portrait pipeline. segmentation, palette and compositor run locally. the photo never leaves the page. | typescript, mediapipe |

more at [langersword.in](https://langersword.in).

### merged upstream

fixes in code i don't own, checked merged on 2026-11-28:

| repo | pr | fix |
|---|---|---|
| [agno-agi/agno](https://github.com/agno-agi/agno/pull/11724) | #11724 | `Neo4jTools` returned `[]` on failure. it now surfaces the error. |
| [OpenPrinting/cups](https://github.com/OpenPrinting/cups/pull/1827) | #1827 | guard a NULL filetype in `print_job()` and `send_document()`. |
| [webadderallorg/Recordly](https://github.com/webadderallorg/Recordly/pull/1218) | #1218 | linux export prefers a system ffmpeg for hardware encoding. |

open: [rust-analyzer #23671](https://github.com/rust-lang/rust-analyzer/pull/23671), [bernstein #8207, #8209](https://github.com/sipyourdrink-ltd/bernstein/pulls?q=author%3ALangerSword), [ryoku](https://github.com/Ryoku-dev/ryoku/pulls?q=author%3ALangerSword), [dots-hyprland #3778](https://github.com/end-4/dots-hyprland/pull/3778).

### proof

as of 2026-11-28:

- 1,464 commits and 41 PR reviews in the last year.
- 3 plugins merged into the hermes-agent catalog, 1 pending, 3 merged fixes in other maintainers' repos, 18 more PRs open across 8 repos.
- live badges below count every merged PR, including my own repos.

### how i work

trace, reproduce, isolate, fix, verify. the test comes before the patch. when i touch a system, i read the current code, prove the failure, and leave the diff small enough to defend.

### find me

[website](https://langersword.in) · [linkedin](https://linkedin.com/in/langersword) · [x](https://x.com/langersword) · [github](https://github.com/LangerSword) · [email](mailto:lakshayasharma695@gmail.com)

### space shooter

<div align="center">

<!-- metrics:start -->
[![merged PRs](https://img.shields.io/badge/merged%20PRs-42-2ea043?style=for-the-badge)](https://github.com/search?q=author%3ALangerSword+is%3Apr+is%3Amerged&type=pullrequests) [![issues closed](https://img.shields.io/badge/issues%20closed-10-8250df?style=for-the-badge)](https://github.com/search?q=author%3ALangerSword+is%3Aissue+is%3Aclosed&type=issues) [![reviews / year](https://img.shields.io/badge/reviews%20%2F%20year-41-1f6feb?style=for-the-badge)](https://github.com/search?q=reviewed-by%3ALangerSword+is%3Apr&type=pullrequests)
<!-- metrics:end -->

</div>

<div align="center">

![space shooter](space-shooter.gif)

</div>
