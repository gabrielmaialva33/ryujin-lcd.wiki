# Development

Start with [`AGENTS.md`](https://github.com/gabrielmaialva33/ryujin-lcd/blob/main/AGENTS.md): it holds the architecture, the code style and the safety rules.

## Build and check

```sh
cargo build --workspace
cargo test --workspace              # simulated cooler, no hardware or display needed
cargo clippy --workspace --all-targets
cargo fmt --all --check
cargo test cooler::tests::an_upload_matches_the_captured_sequence   # one test
```

Rust 1.91+ builds the CLI; 1.95+ builds the app and the workspace checks.

Every command except `ryujin config` talks to the real cooler, and `upload` and `delete` change what it stores.
Validate changes with the tests, not by running the binaries against your cooler.

## Layout

| Path | What it is |
|---|---|
| `src/transport.rs` | Finding the cooler through sysfs; HID and USB bulk pipes |
| `src/protocol.rs` | Pure byte builders and parsers, no I/O |
| `src/cooler.rs` | Every command, uploads and their cleanup, and the `Fake` cooler used by tests |
| `src/daemon.rs` | `ryujin run`: thermostat and display |
| `src/sensors.rs`, `src/media.rs`, `src/config.rs` | Readings, image conversion, configuration |
| `src/pending.rs`, `src/copies.rs`, `src/lock.rs` | Unfinished uploads, kept copies, one daemon per user |
| `app/src/main.rs` | Window, pages, preview and apply, shortcuts |
| `app/src/mirror.rs`, `gallery.rs`, `theme.rs` | Panel drawing, slot thumbnails, palette and fonts |
| `app/src/worker.rs`, `settings.rs`, `tray.rs` | Device thread, configuration form, tray icon |
| `contrib/` | udev rule, systemd units, desktop entry, icon, default configuration |
| `docs/protocol.md` | Wire protocol |

## Testing approach

- `cooler::fake::Fake` simulates the cooler with its measured quirks: lost or duplicated events, stale
  acknowledgements, a disconnection mid-upload, a busy bulk interface.
- Changes to a handshake get a `Fake` scenario. Byte builders and parsers get tests in `protocol.rs`.
- Under `cfg!(test)` the event and refresh timeouts shrink and the retry pause is zero.

## Conventions

- Rust 2024, default `rustfmt`. `unsafe_code = "forbid"`, `unused_must_use = "deny"`, `clippy::all = "warn"`.
- Errors use `anyhow` with messages that tell the user what to do next.
- Comments record firmware behaviour as measured. Keep them when refactoring, and add one when a change depends on
  measured behaviour.
- `contrib/config.toml` is what `ryujin config` prints: keep it in step with `Config::default()`.
- Product ids live in both `protocol::model_name` and `contrib/60-ryujin.rules`.
- Follow [[Safety]].

## Contributing

Open an issue or pull request. Include `cargo test --workspace` and `cargo clippy` results. For hardware
behaviour, say which model and firmware you measured on.
