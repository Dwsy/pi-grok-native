# Grok Build Native TUI × Pi Core

[中文文档](README.zh-CN.md)

This distribution has an explicit frontend/backend boundary:

```text
xai-grok-pager-bin / grok-pi
        │
        ├─ xai-grok-pager              Native Grok Build TUI
        ├─ xai-grok-pager-minimal      Native minimal/scrollback mode
        ├─ xai-grok-markdown           Native Markdown renderer
        └─ pi-grok-adapter              Pi JSONL RPC ↔ ACP semantic bridge only
                       │
                       └─ pi --mode rpc  Pi Agent core
```

**There is no second Ratatui application, fallback renderer, or custom ASCII UI.** `pi-grok-adapter` is a library-only crate with no dependency on Ratatui, Crossterm, or any terminal-rendering library. Terminal initialization, input, `PromptWidget`, command dropdowns, `QuestionView`, Markdown, tool cards, diffs, scrolling, minimal/fullscreen rendering modes, and terminal restoration are all handled by Grok Build's production Pager.

## Contents

- `grok-build-main/`: Grok Build workspace integrated with the Pi adapter.
- `pi-main/`: Unmodified Pi source used for local builds and RPC execution.
- `build.sh`: Builds local Pi and `grok-pi`.
- `run-local.sh`: Runs with the bundled Pi source.
- `run-installed.sh`: Runs with a system-installed `pi`.
- `verify.sh`: Runs architecture, protocol, mock, Rust syntax, and—when Cargo is available—Cargo checks.

## Build

Requirements: Node.js 22.19+, npm, and Rust/Cargo.

```bash
./build.sh
```

The script runs:

```bash
cd pi-main
npm install
npm run build

cd ../grok-build-main
cargo build -p xai-grok-pager-bin --bin grok-pi
```

## Run

Use the bundled Pi:

```bash
./run-local.sh /path/to/project --no-session
```

Use a system-installed Pi:

```bash
PI_BIN=pi ./run-installed.sh /path/to/project --no-session
```

`--no-session` and all subsequent arguments are passed through to Pi unchanged. Control Grok-side startup options with environment variables:

```bash
GROK_PI_MINIMAL=1 ./run-local.sh /path/to/project
GROK_PI_FULLSCREEN=1 ./run-local.sh /path/to/project
GROK_PI_NO_ALT_SCREEN=1 ./run-local.sh /path/to/project
```

You can also invoke it directly:

```bash
cargo run \
  --manifest-path grok-build-main/Cargo.toml \
  -p xai-grok-pager-bin \
  --bin grok-pi \
  -- \
  --pi-bin node \
  --pi-prefix-arg "$PWD/pi-main/packages/coding-agent/dist/cli.js" \
  --pi-cwd /path/to/project \
  -- --no-session
```

## Slash-command policy

The frontend does not duplicate a command system:

1. The Grok Pager native command registry owns prompting, filtering, completion, and execution.
2. Pi extension/prompt/skill commands are dynamically converted from `get_commands` into ACP `AvailableCommand`s and merged into Grok's native command dropdown.
3. When names collide, Grok-local UI/ACP commands take precedence; Pi commands do not create a second identically named entry.
4. Commands requiring Grok product backends or the Grok session store—such as `/history`, `/login`, `/plugins`, and `/usage`—are not exposed.
5. The adapter adds no private `/rpc`, `/diagnostics`, or `/stats` commands.

The retained Grok-native commands are:

```text
/exit /help /new /compact /model /effort /rename
/copy /find /transcript /export /expand /queue
/multiline /compact-mode /vim-mode /theme /timestamps
/toggle-mouse-reporting
```

`/new`, `/compact`, `/model`, `/effort`, `/rename`, direct Bash, and queued behavior are mapped to Pi; the rest are Grok-TUI/local-transcript operations. Grok still natively supports minimal/fullscreen rendering, but switch modes at startup with `GROK_PI_MINIMAL` or `GROK_PI_FULLSCREEN`. The original `/minimal` and `/fullscreen` depend on Grok's own re-exec/resume arguments, so `grok-pi` intentionally does not expose partially functional versions.

## Extension UI

The nine Pi RPC methods map to Grok-native components:

| Pi method | Grok-native surface |
|---|---|
| `notify` | Native toast |
| `setStatus` | Native sticky status/banner |
| `setWidget` | Native persistent banner surface |
| `setTitle` | Native terminal title |
| `set_editor_text` | Native `PromptWidget` |
| `select` | Native `QuestionView` with option list |
| `confirm` | Native `QuestionView` with Yes/No |
| `input` | `QuestionView` with a native `PromptWidget` freeform row |
| `editor` | `QuestionView` with a native multiline `PromptWidget` |

Dialogs return Pi's required `{value}`, `{confirmed}`, or `{cancelled:true}`. Pi's millisecond-level timeout removes the matching `QuestionView`, preventing stale dialogs after a timeout.

## Current boundary

Only capabilities actually exposed by Pi RPC are implemented. The following Pi interaction-extension capabilities have no RPC-mode protocol and are not fabricated by the adapter:

- raw terminal input hooks;
- extension custom component factories;
- extension custom header/footer/editor components;
- synchronous reads of the current editor text;
- Pi TUI internal theme/component objects.

Grok product-specific login, cloud session picker, usage, plugins, voice, subagents, and Grok.com services are disabled in the Pi profile. Pi core remains responsible for sessions, extensions, models, tools, retries, and compaction.

## Verification

```bash
./verify.sh
```

It verifies that:

- the adapter has no terminal dependencies or rendering loop;
- `grok-pi` enters the production `xai-grok-pager` terminal/event loop;
- 283 Grok renderer/input/Markdown files match the SHA-256 hashes of the supplied original Grok source;
- all Grok files except the declared 17 ACP/status/command seams are unchanged;
- Pi RPC commands, events, and all nine Extension UI methods match the supplied Pi source contract;
- mock Pi integration covers history, command catalog, streams, tools, Extension UI, and `agent_settled`;
- all modified Rust files pass tree-sitter syntax parsing;
- Cargo availability additionally enables `cargo check` and related tests.

For the detailed matrix, see:

- [Native Grok TUI Alignment](NATIVE_GROK_TUI_ALIGNMENT.md)
- [Feature Matrix](FEATURE_MATRIX.md)
- [Verification](VERIFICATION.md)
