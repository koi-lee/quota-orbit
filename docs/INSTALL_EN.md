# Install Quota Orbit for Mac

1.4.0 (227) · Apple silicon · macOS 13+ · [简体中文](INSTALL.md) · [README](../README_EN.md)

For public announcements only, visit [Codex Reset](https://codexreset.fyi/en). The [Mac app](https://www.starshoreai.com/quota-orbit/mac-en.html) reads personal quota from tools on your Mac.

## Install

1. Open [the latest release](https://github.com/koi-lee/quota-orbit/releases/latest). Download the arm64 DMG and SHA256SUMS from the same release. Compare the digest from `shasum -a 256 /path/to/file.dmg` with the matching entry. Stop if they differ.
2. Quit any existing copy and retain its installer. Avoid downgrading. Drag Quota Orbit to Applications and launch it there. Keep macOS security protections enabled.
3. Open Quota Orbit from the menu bar. Follow the included setup guide for the tools you use.

## Connect a tool

- **Codex** — sign in to Codex CLI with ChatGPT under the same macOS user.
- **Claude Code** — configure the status line. Readings update when a session reports quota.
- **Antigravity** — sign in to its CLI on this Mac.
- **Grok Build** — sign in to the CLI. The app shows plan quota without guessing a weekly window when the cycle is unknown.

## Codex CLI setup

Open Terminal and check whether the CLI is installed.

```sh
codex --version
```

If a version appears, the CLI is available in your terminal. Otherwise follow the [official OpenAI CLI guide](https://learn.chatgpt.com/docs/codex/cli). Its standalone macOS installation command is:

```sh
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

This downloads and runs OpenAI's installation script. Reopen Terminal, then check `codex --version` again. If the command is still missing, follow the installer's path instructions rather than repeatedly reinstalling.

Run `codex`, choose **Sign in with ChatGPT** when prompted, and finish sign-in in the official browser page. If already signed in with ChatGPT, keep that session. Consult the [official authentication guide](https://learn.chatgpt.com/docs/auth) for sign-in problems. You do not need to submit a coding task to connect Quota Orbit.

## Verify your setup

Check the selected tool and account in the menu bar. You can pin a reading to a floating window. Missing or stale values do not indicate zero quota or a reset. Check your connection and sign-in, then refresh. Token charts cover recorded activity only.

For [support](https://github.com/koi-lee/quota-orbit/issues), include the app and macOS versions, steps and a redacted screenshot. Never share credentials, auth.json or session logs.
