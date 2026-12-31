# FastCodeEdit

The code editor of the Fast apps (FastEdit, FastDB, FastApiClient), as two crates in one workspace.

| Crate | What it is |
|---|---|
| `code-edit` | The editor without a window: text, caret, selection, undo/redo, soft wrap, highlighting (syntect), JSON/XML formatting. No Slint, so core crates depend on it alone. |
| `code-edit-markdown` | The Markdown extension: shortcuts and actions for formatting text, links, lists, callouts and tables. Apps install its `MARKDOWN` extension or layer their own policy over it. |
| `code-edit-slint` | The Slint side: `ui/editor.slint` (draws the rows in view, selection and caret), `ui/host.slint` (several editors in one app), and the Rust that turns Slint keys into editor calls. Re-exports `code_edit`. |

Why the surface is built this way (Rust owns the text, Slint only draws, a hidden 1 px `TextInput` takes the keyboard):
FastEdit's `AGENTS.md`, "The editor surface".

## Using it in an app

`Cargo.toml` (an app's `crates/app`, and `crates/core` for `code-edit` alone):

```toml
[dependencies]
code-edit-slint = { git = "https://github.com/evandro777/FastCodeEdit", tag = "v0.1.2" }

[build-dependencies]
code-edit-slint = { git = "https://github.com/evandro777/FastCodeEdit", tag = "v0.1.2", default-features = false }
```

- `build.rs` gives `code_edit_slint::UI_DIR` to `slint_build::CompilerConfiguration::with_library_paths` as the library `code-edit`.
- One editor wired by hand (FastEdit, FastDB): import `@code-edit/editor.slint`, feed it from `Editor::frame`, `frame_view!` and `keys::handle_key`.
- Several (FastApiClient): re-export `EditorHost, EditorView, KeyReply, Span, SelRect, GutterRow` from `@code-edit/host.slint` in the root file, place `HostedEditor { slot: n; }`, and call `host!(&ui, count)`. It returns the `Host`: `set_text`, `text`, `set_language`, `replace` (one undo step), `find` (select and highlight matches), `selection` (selected byte range), `listen`.
- Slint compiles the shared files inside each app, so the app owns the generated types: shared Rust that names them can only be a macro.
- The surface's own strings are in the gettext context `Editor`, so every app's `.po` table needs them. An app with `custom-menu` shows none of them.

## Working on it next to the apps

The apps pin a tag, but an untracked `.cargo/config.toml` in each app (listed in its `.git/info/exclude`, so CI never sees it) patches the crates to the
sibling `FastCodeEdit/` folder. It is per app: a patch in the parent folder warns in every app that does not use the crates. An edit here shows up in all three apps at once, with no push.

## Releasing a change

1. `cargo fmt && cargo clippy --all-targets -- -D warnings && cargo test` here, then build and test FastEdit, FastDB and FastApiClient.
2. Bump `version` in `Cargo.toml`, `cargo check`, commit with `Cargo.lock`, push, tag `vX.Y.Z`, push the tag.
3. In each app: change `tag` in its three `Cargo.toml` entries and in `flatpak/cargo-config.toml`, then
   `cargo update -p code-edit -p code-edit-slint` (with the override above moved aside) and commit `Cargo.lock`.
   When updating FastEdit, use a FastMarkdown release that pins the same FastCodeEdit tag so both share one `code-edit` crate.
