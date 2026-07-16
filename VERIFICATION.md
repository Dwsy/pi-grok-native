# Grok Native TUI × Pi 验证报告

验证日期：2026-07-16  
交付版本：`pi-grok-native-v4.0.0`

## 结论

当前交付已经通过**架构完整性、Pi 协议契约、mock JSONL RPC 联调和 Rust 语法解析**。这些检查确认当前入口确实使用 Grok Build 的生产 Pager，而不是独立 Ratatui/fallback/字符画前端。

当前执行环境缺少真实 `cargo`/`rustc`，且 Node.js 为 `v22.16.0`，低于包内 Pi 声明的 `>=22.19.0`。因此这里**不能声称 Rust 编译、Rust 单元测试或本地 Pi 构建已经通过**。交付脚本已加入 Node 版本门禁；在满足环境要求的机器上应继续执行本页列出的 Cargo 验证。

## 已执行结果

| 验证层 | 结果 | 说明 |
|---|---:|---|
| 原生 Grok 架构审计 | PASS | `grok-pi` 位于 `xai-grok-pager-bin`，进入 `xai_grok_pager::app::run_external` |
| 自绘/fallback 排除 | PASS | adapter 为 library-only，无 Ratatui/Crossterm/terminal loop；旧 `pi-grok-tui` 不存在 |
| Grok 原生源码完整性 | PASS | 原始树中 2698 个文件保持 SHA-256 一致；仅 17 个声明的组合/ACP/状态/命令接缝变化 |
| Renderer/Input/Markdown 完整性 | PASS | 283 个核心文件与上传的 Grok 源码逐字节一致 |
| Pi RPC 命令契约 | PASS | 适配器使用的 13 个 RPC 命令均存在于包内 Pi `rpc-types.ts` |
| Pi 事件契约 | PASS | 映射的 20 类 lifecycle/stream/tool/queue/compaction/retry/UI 事件均可在 Pi 源码中定位 |
| Extension UI | PASS | Pi RPC 暴露的 9 个方法均有原生 Grok UI 路由 |
| Mock JSONL RPC | PASS | 27 条交互覆盖 bootstrap、history、commands、stream、tool、UI response 与 `agent_settled` |
| Rust tree-sitter 解析 | PASS | 19 个新增/修改 Rust 文件均可解析 |
| Shell 脚本语法 | PASS | `build.sh`、`run-local.sh`、`run-installed.sh`、`verify.sh` 通过 `bash -n` |
| 补丁可应用性 | PASS | 对上传的原始 Grok 树执行 `patch --dry-run -p1`，29 个源码/manifest 文件全部可应用 |
| `cargo check` | NOT RUN | 当前环境没有 Cargo |
| Rust 单元测试 | NOT RUN | 当前环境没有 Cargo |
| 本地 Pi npm build | NOT RUN | 当前 Node.js `v22.16.0`，Pi 要求 `>=22.19.0` |

机器可读报告：

- `grok-build-main/crates/codegen/pi-grok-adapter/docs/native-grok-verification.json`
- `grok-build-main/crates/codegen/pi-grok-adapter/docs/mock-pi-contract.json`
- `grok-build-main/crates/codegen/pi-grok-adapter/docs/rust-syntax-verification.json`
- `verification-logs/cargo-status.json`
- `verification-logs/environment-status.json`
- `verification-logs/patch-status.json`

## 关键架构证据

### 生产 Grok Pager 入口

`crates/codegen/xai-grok-pager-bin/src/bin/grok-pi.rs` 只执行组合工作：

1. 启动 `pi --mode rpc`；
2. 将 Pi JSONL RPC 转为 ACP；
3. 构造 `AcpConnection::external`；
4. 调用 `xai_grok_pager::app::run_external`。

该文件不创建 Ratatui `Terminal`、`Frame` 或 Widget，也不读取 Crossterm input。

### 原生组件复用

`run_external` 继续使用 Grok 的：

- terminal init/restore 与 writer thread；
- production event loop；
- PromptWidget 与键盘输入；
- slash `CommandRegistry`、suggestion/dropdown；
- Markdown/code/diff/tool rendering；
- scrollback、find、copy、transcript、export；
- QuestionView；
- toast、sticky banner、terminal title；
- fullscreen、inline、minimal renderer。

### 修改边界

Grok 侧修改限制为：

- 增加 external ACP connection/profile；
- external backend 的产品功能 gate；
- Pi Extension UI 通知进入现有 Grok surface；
- QuestionView 增加 `initialText`/`noFreeform` 语义提示；
- 动态 Pi command 与被允许的 Grok builtin 合并；
- `/compact <instructions>` 参数透传；
- `grok-pi` composition binary。

Renderer、input engine、Markdown engine、tool renderer 和 minimal renderer 本体没有被重写。

## 在具备工具链的机器上必须执行

要求：

- Rust toolchain `1.92.0`（见 `rust-toolchain.toml`）；
- Node.js `>=22.19.0`；
- npm；
- 可安装 workspace 依赖。

执行：

```bash
./verify.sh
```

或者逐项执行：

```bash
cd grok-build-main
cargo check -p xai-grok-pager-bin --bin grok-pi
cargo test -p pi-grok-adapter
cargo test -p xai-grok-pager --lib \
  external_builtin_filter_accepts_aliases_and_omits_product_commands
cargo test -p xai-grok-pager --lib \
  slash_compact_with_context_enqueues_command
```

再构建完整运行链路：

```bash
cd ..
./build.sh
./run-local.sh /path/to/project --no-session
```

## 运行验收清单

构建成功后，至少手工验证：

1. 画面、PromptWidget、命令下拉、Markdown 和 tool cards 与 Grok Build Pager 一致；
2. `/help` 只显示允许的 Grok 本地命令，并合并 Pi 动态命令；
3. Pi extension `notify`/`setStatus` 不再生成 fallback 文本消息；
4. `select`、`confirm`、`input`、`editor` 使用 Grok QuestionView；
5. `/model` 与 `/effort` 实际修改 Pi model/thinking level；
6. active turn 中普通提交进入 Pi follow-up，send-now 进入 steer；
7. `!command` 使用 Pi `bash` RPC并渲染为 Grok tool card；
8. `/new`、`/compact instructions`、`/rename` 生效；
9. 重启已有 Pi session 时历史、reasoning、图片和工具结果恢复；
10. minimal/fullscreen 通过启动参数选择，终端退出后正确恢复。
