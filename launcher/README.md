# SRT Router — desktop app

A small menu-bar desktop app for srt-router: pick a network interface + port,
Start/Stop the server, open the web UI, and run it from the macOS menu bar.
Built with [Tauri v2](https://tauri.app). The `srtrouter` server is **bundled
inside the app** — it's a single download, nothing to install or wire up.

![panel](docs/panel.png)

Download the `.dmg` from
[Releases](https://github.com/stoatworks-labs/srt-router/releases).

> The macOS build is Developer ID-signed and notarised, so it opens normally. The
> Windows installers are unsigned: [docs/UNSIGNED.md](../docs/UNSIGNED.md) has the
> one-time SmartScreen click-through.

On macOS the app asks for **Local Network** access the first time it opens. Say yes: without it,
the app can't receive from or send to SRT devices on your network. If it's off, the app says so
when it starts, and you can turn it on in System Settings > Privacy & Security > Local Network.

## What it does

- **Network interface** — every bindable IPv4 interface, plus "All interfaces (0.0.0.0)".
- **Port** — persisted between runs.
- **Start / Stop** — supervises the bundled `srtrouter` server process.
- **Open** — opens `http://<host>:<port>/` (the crosspoint web UI) in your browser.
- **Hide** to the menu bar; **Quit** stops the server and exits.

The panel is themed to match srt-router's own web UI. Host:port is injected by
patching srt-router's config (`[web] bind`); the server runs from a writable
app-data dir where it also persists routing state.

## Prefer the terminal / Docker?

The same server is a plain binary — `cargo run -p srtrouter -- --config …`
(see the repo root README), and the release also attaches the standalone
`srtrouter` binary.

## Building from source

The desktop build bundles the release `srtrouter` binary (git-ignored — it ships
in the Release), so fetch it first:

```bash
cd launcher
./scripts/prepare.sh          # builds srtrouter --release, copies it into src-tauri/bin/
npm install
npm run tauri build           # -> src-tauri/target/release/bundle/{macos,dmg}/
```

The panel/tray shell is a copy of the reusable
[av-launcher](https://github.com/stoatworks-labs/av-launcher) (`src/`,
`src-tauri/src/`, `src-tauri/crates/`, `Cargo.lock`), taken file for file at
av-launcher `86f7c69`; only `src-tauri/launcher.toml` (config + theme),
`tauri.conf.json`, `Info.plist`, the icon and the bundled binary are
app-specific. Refresh the shell by copying those files from a newer
av-launcher checkout, not by editing them here.
