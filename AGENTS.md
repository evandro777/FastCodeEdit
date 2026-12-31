# AGENTS.md: FastCodeEdit

The shared editor of the Fast apps. Read `README.md` for the available crates and how an app uses them; the design
notes (why the surface only draws, the sink, wrapping, macros) are in FastEdit's `AGENTS.md`, "The editor surface".

See [FastEdit’s ownership note](../FastEdit/AGENTS.md#shared-code-ownership) for the repository boundaries and publication order.

## Rules

- After editing Rust: `cargo fmt && cargo clippy --all-targets -- -D warnings && cargo test`. Use the Edit tool, not sed or heredocs.
- **A change here can break FastEdit, FastDB and FastApiClient**: build and test all three (they pick this folder up
  through each app's untracked `.cargo/config.toml`) before tagging. FastApiClient and FastDB use `code_edit::format` and the
  `ProblemKind` numbers; FastEdit's tests read `ui/editor.slint` through `UI_DIR` (the `SYNTAX` table).
- The crate knows nothing of any app: an app feature goes through `Editor::ext` (`Extension`), not a call beside the editor.
- Dependencies stay few and light; every one lands in three apps. After changing them run `cargo audit`.
- Comments explain why, not what. `rustfmt` max_width 120.
- Never commit or push on the owner's behalf. Tags are `vX.Y.Z` and apps pin them; never move a tag that an app uses.
