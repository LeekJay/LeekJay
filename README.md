<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
  <img alt="LeekJay, 让重复的工作消失" src="./assets/header-light.svg" width="840" />
</picture>

I build Rust quality-gate CLIs, Claude Code mods, and offline TypeScript tools, and upstream edge-case fixes I hit along the way.

#### Selected work

- [ub-tools-rs](https://github.com/LeekJay/ub-tools-rs), 5-crate Rust 2024 (`#![forbid(unsafe_code)]`) CLIs (`bouncer`, `crapper`, `dryer`, `mutator`) with kernel locks, in-memory Vitest schemata, and `5.25x to 7.75x` warm-cache speedups vs `--no-cache`.
- [carbon-replay-viewer](https://github.com/LeekJay/carbon-replay-viewer), zero-dep TS and Canvas 2D Carbon League replay core shipping an MV3 extension ([v1.0.0](https://github.com/LeekJay/carbon-replay-viewer/releases/tag/v1.0.0)), local workbench, and CSP-safe single-file HTML embed with E2E checks.
- [session-translator](https://github.com/LeekJay/session-translator), Claude Code bilingual hook mod for prompt rewriting, streaming redraw, CJK wide-table fallback, `AskUserQuestion`, and `/goal` (9 test suites).

#### Merged upstream PRs

- [oh-my-openagent#1254](https://github.com/code-yeongyu/oh-my-openagent/pull/1254), bounded `maxDepth = 2` recursive skill discovery with prefixed names in `opencode-skill-loader`.
- [oh-my-codex#1128](https://github.com/Yeachan-Heo/oh-my-codex/pull/1128), `realpath()` comparison fixing `omx doctor` symlink false positives across Windows and POSIX.
- [unocss/unocss#3437](https://github.com/unocss/unocss/pull/3437), conditional `--un-*-opacity` emission in `preset-mini` for `oklch` CSS-variable color tokens.
- [CPAPro#1](https://github.com/CuzTeam/CPAPro/pull/1) and [#2](https://github.com/CuzTeam/CPAPro/pull/2), Radix `Slot` crash fix, Fast Refresh decoupling, and `<Select>` sentinel mapping.

Rust · TypeScript · [leekjay@foxmail.com](mailto:leekjay@foxmail.com)
