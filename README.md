# Jottr

A lightweight, fast AI Agent native kanban app for macOS. Single-user and fully local: no account, no server, no network.

![Jottr board view](docs/screenshot.png)

## Install

Download the latest `.dmg` from [Releases](https://github.com/steojo/jottr/releases) (Apple Silicon only). Jottr isn't notarized yet, so macOS blocks the first launch: drag Jottr to Applications and open it, then go to System Settings → Privacy & Security and click Open Anyway.

## Agent-native

Jottr works with AI coding agents like Claude Code and Codex. The app doubles as a command line, so an agent can read your boards and notes, make tickets and move them along while it works. Changes appear in the open app within a second, and everything stays on your Mac.

```sh
/Applications/Jottr.app/Contents/MacOS/jottr help                     # every command
/Applications/Jottr.app/Contents/MacOS/jottr tickets "ENG/iOS Apps"   # a project's open tickets
/Applications/Jottr.app/Contents/MacOS/jottr update ENG-28 --status in_review
/Applications/Jottr.app/Contents/MacOS/jottr append-note ENG "Notes" "- an idea"
```

To use it from any project, give your agent a skill or instruction that points at this command and `jottr help`.

Going the other way, **Copy for agent** (`⌘⌥C`, or right-click a ticket) copies a prompt you can paste into your agent. It names the ticket and how to read it, and asks the agent to move the ticket along as it works.

## Performance

Measured on Jottr 0.1.0 on an M4 Pro Mac with macOS 27.2, with 146 tickets across 3 boards, a few minutes after launch, with nothing else changing Jottr's data:

| | |
|---|---|
| Memory | About 100–130 MB in total. Jottr itself uses 30–36 MB; the rest is the WebKit processes that draw its windows: the main window (36–58 MB), the hidden quick capture box (15 MB), graphics (14 MB) and networking (5 MB). |
| CPU at idle | Under 0.3% of one core |
| Download | 4.4 MB DMG, 7.6 MB installed |

Memory is each process's footprint, the figure Activity Monitor shows. Activity Monitor lists the WebKit processes separately, so Jottr alone looks smaller there. To measure it yourself, run `footprint` on `jottr` and the `com.apple.WebKit` processes that start when you open it.

## Develop

```sh
npm install
npm run tauri dev     # run the app with live reload
npm run tauri build   # build Jottr.app and a .dmg
npm run install-app   # build Jottr.app and install it in /Applications
```

Requires Xcode Command Line Tools, Node.js and Rust (`rustup`).

## License

Licensed under the [MIT License](LICENSE).
