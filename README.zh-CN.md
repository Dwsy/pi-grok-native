# Grok Build 原生 TUI × Pi Core

[English](README.md)

这个版本采用明确的前后端边界：

```text
xai-grok-pager-bin / grok-pi
        │
        ├─ xai-grok-pager              原生 Grok Build TUI
        ├─ xai-grok-pager-minimal      原生 minimal/scrollback 模式
        ├─ xai-grok-markdown           原生 Markdown 渲染
        └─ pi-grok-adapter              仅做 Pi JSONL RPC ↔ ACP 语义转换
                       │
                       └─ pi --mode rpc  Pi Agent 核心
```

**没有第二套 Ratatui 应用、没有 fallback renderer，也没有自制字符画界面。** `pi-grok-adapter` 是 library-only crate，不依赖 Ratatui、Crossterm 或任何终端渲染库。终端初始化、输入、PromptWidget、命令下拉、QuestionView、Markdown、工具卡片、diff、滚动、minimal/fullscreen 渲染模式和终端恢复全部由 Grok Build 的生产 Pager 执行。

## 目录

- `grok-build-main/`：接入 Pi 适配器的 Grok Build workspace。
- `pi-main/`：未修改的 Pi 源码，用于本地构建和 RPC 运行。
- `build.sh`：构建本地 Pi 与 `grok-pi`。
- `run-local.sh`：使用包内 Pi 源码运行。
- `run-installed.sh`：使用系统已安装的 `pi` 运行。
- `verify.sh`：执行架构、协议、mock、Rust 语法及可用时的 Cargo 验证。

## 构建

要求：Node.js 22.19+、npm、Rust/Cargo。

```bash
./build.sh
```

脚本会执行：

```bash
cd pi-main
npm install
npm run build

cd ../grok-build-main
cargo build -p xai-grok-pager-bin --bin grok-pi
```

## 运行

使用包内 Pi：

```bash
./run-local.sh /path/to/project --no-session
```

使用系统 Pi：

```bash
PI_BIN=pi ./run-installed.sh /path/to/project --no-session
```

`--no-session` 及其后的参数原样传递给 Pi。Grok 侧启动选项可通过环境变量控制：

```bash
GROK_PI_MINIMAL=1 ./run-local.sh /path/to/project
GROK_PI_FULLSCREEN=1 ./run-local.sh /path/to/project
GROK_PI_NO_ALT_SCREEN=1 ./run-local.sh /path/to/project
```

也可以直接调用：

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

## 斜杠命令策略

前端不再复制一套命令系统：

1. Grok Pager 原生命令注册表负责提示、筛选、补全和执行。
2. Pi 的 extension/prompt/skill 命令通过 `get_commands` 动态转换为 ACP `AvailableCommand`，由 Grok 原生命令下拉合并。
3. 名称冲突时保留 Grok 的本地 UI/ACP 命令，Pi 命令不会制造第二个重名入口。
4. 不暴露依赖 Grok 产品后端或 Grok session store 的命令，例如 `/history`、`/login`、`/plugins`、`/usage`。
5. 不增加 `/rpc`、`/diagnostics`、`/stats` 等适配器私有命令。

保留的 Grok 原生命令仅包括：

```text
/exit /help /new /compact /model /effort /rename
/copy /find /transcript /export /expand /queue
/multiline /compact-mode /vim-mode /theme /timestamps
/toggle-mouse-reporting
```

其中 `/new`、`/compact`、`/model`、`/effort`、`/rename`、直接 Bash 和排队行为均映射到 Pi；其余为纯 Grok TUI/本地 transcript 操作。`minimal/fullscreen` 渲染能力仍由 Grok 原生实现，但切换请在启动时使用 `GROK_PI_MINIMAL` / `GROK_PI_FULLSCREEN`；原版 `/minimal`、`/fullscreen` 依赖 Grok 自身的 re-exec/resume 参数，不能安全复用于 `grok-pi`，因此不暴露半失效命令。

## Extension UI

Pi RPC 暴露的 9 个方法映射到 Grok 原生组件：

| Pi 方法 | Grok 原生承载面 |
|---|---|
| `notify` | 原生 toast |
| `setStatus` | 原生 sticky status/banner |
| `setWidget` | 原生持久 banner surface |
| `setTitle` | 原生 terminal title |
| `set_editor_text` | 原生 PromptWidget |
| `select` | 原生 QuestionView + option list |
| `confirm` | 原生 QuestionView + Yes/No |
| `input` | QuestionView 复用原生 PromptWidget freeform row |
| `editor` | QuestionView 复用原生多行 PromptWidget |

对话框返回 Pi 要求的 `{value}`、`{confirmed}` 或 `{cancelled:true}`。Pi 的毫秒级 timeout 会撤销对应 QuestionView，避免超时后留下僵尸弹层。

## 当前边界

这里只实现 Pi RPC 实际暴露的能力。以下 Pi 交互扩展能力在 RPC 模式本身没有协议，因此不会在适配层伪造：

- raw terminal input hook；
- extension 自定义 component factory；
- extension 自定义 header/footer/editor component；
-同步读取当前 editor text；
- Pi TUI 内部 theme/component 对象。

Grok 的产品专属登录、云端 session picker、usage、plugin、voice、subagent 和 Grok.com 服务在 Pi profile 下关闭。Pi 的会话、扩展、模型、工具、重试和压缩仍由 Pi 核心拥有。

## 验证

```bash
./verify.sh
```

验证内容包括：

- 适配器不含终端依赖和渲染循环；
- `grok-pi` 确实进入 `xai-grok-pager` 生产 terminal/event-loop；
- 283 个 Grok renderer/input/Markdown 文件与上传的原始 Grok 源码 SHA-256 一致；
- 除声明的 17 个 ACP/状态/命令接缝外，其余 Grok 文件保持原样；
- Pi RPC 命令、事件和 9 个 Extension UI 方法与上传的 Pi 源码契约一致；
- mock Pi 完成 history、command catalog、stream、tool、Extension UI 和 `agent_settled` 联调；
- 所有修改的 Rust 文件通过 tree-sitter 语法解析；
- 环境具备 Cargo 时额外执行 `cargo check` 与相关测试。

详细矩阵见：

- [原生 Grok TUI 对齐](NATIVE_GROK_TUI_ALIGNMENT.md)
- [功能矩阵](FEATURE_MATRIX.md)
- [验证说明](VERIFICATION.md)
