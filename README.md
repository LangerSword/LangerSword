<img width="100%" src="https://github.com/user-attachments/assets/cc2ef335-8ecb-4510-8962-adc03ac2821b" alt="lakshaya sharma header"/>

<p align="center">
  <em>ai infrastructure · agent harnesses · evals · inference engineering</em>
</p>

<p align="center">
  <a href="https://gitone.langersword.in/LangerSword">
    <img width="560" src="https://gitone.langersword.in/api/licence/LangerSword" alt="LangerSword — GitOne driver licence"/>
  </a>
</p>

### what i build

the unglamorous half of agent systems: the tools that let an agent touch a real machine, and the checks that stop it from claiming work it did not do. each project below started from a failure i hit, not from an idea i liked. i run [hermes agent](https://github.com/NousResearch/hermes-agent) every day, so most of it is plugins for the gaps i kept falling into.

### hermes plugins

**[pilot](https://github.com/LangerSword/hermes-pilot)** · merged in the catalog ([#153787](https://github.com/NousResearch/hermes-agent/pull/153787))
hermes runs one command through a pipe. `ssh` logins, `vim`, `htop`, installers and `gh auth login` die there, and the usual workarounds are `-y` flags and `expect` scripts. pilot gives the agent a private tmux server, one session per task. it reads the screen as text, types keys, waits for a pattern, and keeps the session alive across tool calls. you can attach to the same pane and take over.

**[klieg](https://github.com/LangerSword/hermes-klieg)** · merged in the catalog ([#157717](https://github.com/NousResearch/hermes-agent/pull/157717))
an agent can describe an animation but cannot make one. klieg renders kinetic type, transitions and logo stings to mp4 locally, and drives blender, houdini, nuke, c4d, after effects and resolve as detached jobs. a job counts as done only when its output file is newer than the job start. the exit code is not trusted.

**[igni](https://github.com/LangerSword/hermes-igni)** · merged in the catalog ([#159369](https://github.com/NousResearch/hermes-agent/pull/159369))
two witcher-style card games, gwent and arena, against an opponent with a hidden hand. the engine is plain python with no model calls, and it validates every move. the agent is the referee, not the player: it asks for your move, relays it exactly, and shows the board.

**[mosaic](https://github.com/LangerSword/mosaic)** · catalog pr [open](https://github.com/NousResearch/hermes-agent/pull/159726)
turns a studied design reference into an original web direction instead of a copy. it ships a visual gate that renders a page in chromium and fails it on contrast, overlap, focus and reduced-motion problems.

### fixes in other people's code

- **[agno](https://github.com/agno-agi/agno/pull/11724)**: `Neo4jTools` caught every exception and returned `[]`, so an agent could not tell a broken query from an empty graph. it now returns the error.
- **[cups](https://github.com/OpenPrinting/cups/pull/1827)**: a print job whose document type could not be resolved crashed the scheduler on a NULL log argument. i reproduced it under gdb on a clean v2.4.20 build, then added one guard in two functions.
- **[recordly](https://github.com/webadderallorg/Recordly/pull/1218)**: on linux, export picked a bundled ffmpeg built without hardware encoders, so the gpu sat idle. it now prefers the system ffmpeg and takes an override variable.

open now: [rust-analyzer](https://github.com/rust-lang/rust-analyzer/pull/23671), [bernstein](https://github.com/sipyourdrink-ltd/bernstein/pulls?q=author%3ALangerSword), [ryoku](https://github.com/Ryoku-dev/ryoku/pulls?q=author%3ALangerSword), [dots-hyprland](https://github.com/end-4/dots-hyprland/pull/3778).

### other work

[docket](https://github.com/LangerSword/docket) refuses to ship a flagsmith experiment it cannot verify. [smelt](https://github.com/LangerSword/smelt) ports a slow python function to rust only against a verified oracle. [gitone](https://gitone.langersword.in) rates a github profile as an f1 driver card with no model in the scoring. [bahia-rosa](https://bahia.langersword.in) runs a portrait pipeline in the browser, so the photo never leaves the page. more at [langersword.in](https://langersword.in).

### how i work

trace, reproduce, isolate, fix, verify. i read the current code, prove the failure before touching it, and keep the diff small enough to defend. when an ai agent helped, the pr says so.

<div align="center">

<!-- metrics:start -->
[![merged PRs](https://img.shields.io/badge/merged%20PRs-338-2ea043?style=for-the-badge)](https://github.com/search?q=author%3ALangerSword+is%3Apr+is%3Amerged&type=pullrequests) [![issues closed](https://img.shields.io/badge/issues%20closed-14-8250df?style=for-the-badge)](https://github.com/search?q=author%3ALangerSword+is%3Aissue+is%3Aclosed&type=issues) [![reviews / year](https://img.shields.io/badge/reviews%20%2F%20year-45-1f6feb?style=for-the-badge)](https://github.com/search?q=reviewed-by%3ALangerSword+is%3Apr&type=pullrequests)
<!-- metrics:end -->

![space shooter](space-shooter.gif)

</div>

[website](https://langersword.in) · [linkedin](https://linkedin.com/in/langersword) · [x](https://x.com/langersword) · [email](mailto:lakshayasharma695@gmail.com)
