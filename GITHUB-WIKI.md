# SigmaOS desktop environment — repository Wiki fallback

This page is the repository-hosted documentation because the dedicated GitHub Wiki is not initialized. It describes the current code, not the broader future desktop roadmap.

## Current status

- The Rust library provides a deterministic desktop configuration builder and renderer.
- Supported configuration operations include general options, monitor entries, keybinds, and startup commands. Invalid fields and duplicate keybinds return typed errors.
- The renderer uses ordered storage for general options and preserves insertion order for monitor, bind, and startup entries.
- The binary currently provides only a small start/stop state example; it is not a running compositor, panel, or complete desktop session.
- Nine tests pass across the library, binary, and integration target. Formatting and clippy with warnings denied pass in CI.

## Architecture and API

`DesktopConfig` owns configuration state and validates values at its public methods. `Keybind` represents one binding, `DesktopError` reports invalid inputs, and `render()` produces deterministic text. Keep display-server, input, panel, and session processes behind explicit interfaces; this crate does not yet launch or manage them.

## Connections

- Fleet registry and shell integration: [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS).
- The component contract is [`COMPONENT.toml`](COMPONENT.toml); implementation details are in `src/lib.rs`.
- Registry dependencies should match actual runtime/API use; do not infer a runtime dependency solely from the desktop roadmap.

## Rules for future agents

1. Read `AGENTS.md`, `COMPONENT.toml`, and this page before changing public configuration behavior.
2. Keep parsing and validation separate from runtime policy; return typed errors for invalid configuration.
3. Preserve deterministic output and test ordering, duplicates, malformed monitor values, and empty command fields.
4. Keep event loops responsive. Move blocking I/O out of UI and input paths when runtime integration is added.
5. Keep accessibility, input, display, and session interfaces independently replaceable.
6. Do not claim compositor, panel, accessibility, audio, or hardware support until working code and CI evidence exist.
7. Use Arrange–Act–Assert tests; preserve `#![forbid(unsafe_code)]`, secure defaults, and stable APIs.
8. Update the manifest, status, changelog, connector registry, and this page together when contracts or dependencies change.
9. Preserve GPL-3.0-or-later and one remote `main` branch; merge feature branches only after their CI passes.

## Development roadmap

1. Connect the configuration API to a real SigmaOS session/runtime boundary.
2. Replace the example binary lifecycle with meaningful session management or remove it if it is unnecessary.
3. Add integration tests for config loading, runtime startup failure, reload behavior, keyboard navigation, and accessibility once those interfaces exist.

## Verification evidence

The merged desktop CI repair passed formatting, clippy with warnings denied, and nine tests (five library, three binary, one integration).
