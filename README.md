<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LeekJay/LeekJay/main/assets/masthead-m2-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LeekJay/LeekJay/main/assets/masthead-m2-light.svg" />
  <img alt="LeekJay" src="https://raw.githubusercontent.com/LeekJay/LeekJay/main/assets/masthead-m2-light.svg" width="840" />
</picture>

I replace slow local checks with Rust CLIs, build standalone TypeScript tools, and send bug fixes upstream.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LeekJay/LeekJay/main/assets/showcase-dual-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LeekJay/LeekJay/main/assets/showcase-dual-light.svg" />
  <img alt="ub-tools-rs cold scan benchmark and carbon-replay-viewer tactical replay preview" src="https://raw.githubusercontent.com/LeekJay/LeekJay/main/assets/showcase-dual-light.svg" width="840" />
</picture>

**Selected work**

- [ub-tools-rs](https://github.com/LeekJay/ub-tools-rs), 5-crate Rust 2024 rewrite of crapper, dryer, bouncer, and mutator (`#![forbid(unsafe_code)]`) with kernel locks and Vitest mutant schemata, cutting scans from 25.3s to 1.2s (crapper) and >60s to 2.1s (dryer) vs Python.
- [carbon-replay-viewer](https://github.com/LeekJay/carbon-replay-viewer), zero-dependency TypeScript and Canvas 2D Carbon League replay viewer, shipped as a Chrome/Edge MV3 extension ([v1.0.0](https://github.com/LeekJay/carbon-replay-viewer/releases/tag/v1.0.0)), local workbench, and single-file strict-CSP HTML embed (Chinese README).
- [session-translator](https://github.com/LeekJay/session-translator), Claude Code bilingual hook plugin for prompt rewriting, streaming redraw, CJK wide-table fallback, AskUserQuestion round-trips, and `/goal` triggers (Chinese README).

**Merged upstream PRs**

- [oh-my-openagent#1254](https://github.com/code-yeongyu/oh-my-openagent/pull/1254), bounded recursive skill discovery (`maxDepth = 2`) with prefixed names for nested skill packs.
- [oh-my-codex#1128](https://github.com/Yeachan-Heo/oh-my-codex/pull/1128), `realpath()` comparison eliminating omx doctor symlink false positives on Windows and POSIX.
- [unocss/unocss#3437](https://github.com/unocss/unocss/pull/3437), conditional `--un-*-opacity` emission in preset-mini for oklch CSS-variable color tokens.
- [CPAPro#1](https://github.com/CuzTeam/CPAPro/pull/1) and [#2](https://github.com/CuzTeam/CPAPro/pull/2), Radix Slot multi-child crash fix, Fast Refresh decoupling, and sentinel mapping for empty `<Select>` defaults.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LeekJay/LeekJay/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LeekJay/LeekJay/output/github-snake.svg" />
  <img alt="GitHub contribution grid snake animation" src="https://raw.githubusercontent.com/LeekJay/LeekJay/output/github-snake.svg" width="840" />
</picture>

Rust · TypeScript · [leekjay@foxmail.com](mailto:leekjay@foxmail.com)
