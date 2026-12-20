# SigmaOS-desktop-environment Component Wiki

Polyglot desktop environment, compositor, shell, panels, menus, and window-management glue

## Overview

SigmaOS-desktop-environment is a SigmaOS component. **Tier:** 3

**Contracts:** `desktop-environment-core` · `workspace-switcher` · `panel-bridge`

**License:** GPL-3.0-or-later · **Maturity:** Implemented

**Test evidence:** 6 tests (5 unit + 1 integration) passing with cargo test --offline

## Architecture

The desktop environment provides the full visual shell for SigmaOS:

- **Compositor** — window compositing and display management
- **Shell** — desktop shell with panels and menus
- **Panel bridge** — integrates applets, notifications, and system indicators
- **Workspace switcher** — multi-workspace management and window placement

## Engineering principles

SigmaOS components follow fleet-wide rules: single responsibility,
fail-fast errors, secure defaults, SOLID/GRASP, DRY/KISS/YAGNI,
AAA + FIRST testing, SigmaOS identity only, GPL-3.0-or-later, and
`#![forbid(unsafe_code)]` outside kernel/driver modules.

## Development & verification

Run the build/test/lint gates before committing:

```sh
cargo build
cargo test
cargo clippy -- -D warnings
cargo fmt --check
```

See `AGENTS.md` and `COMPONENT.toml` for the full contract and agent rules.

## Roadmap

**Next milestone:** Hardware and runtime integration

## See Also

- [Home](Home.md)
- [SigmaOS connector](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet registry and hub

---

*This page summarizes registry metadata; implementation details are established from the component repository's source, CI, and release evidence.*
