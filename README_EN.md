# Quota Orbit for Mac

Check remaining quota and reset times for **Codex, Claude Code, Antigravity and Grok Build** in the menu bar. Pin a quota to a floating window or explore recorded token usage in a heatmap, line chart or bar chart.

[Download for Mac](https://github.com/koi-lee/quota-orbit/releases/latest) · [Try the demo (Chinese, sample data)](https://www.starshoreai.com/quota-orbit/mac-en.html#demo) · [Installation](docs/INSTALL_EN.md) · [Mac app](https://www.starshoreai.com/quota-orbit/mac-en.html) · [简体中文](README.md)

**Public trial 1.4.0 (227)** · Apple silicon · macOS 13 or later. Download the arm64 DMG from Releases. The public source below covers an earlier client.

Looking for public reset news? [Open Codex Reset](https://codexreset.fyi/en) in your browser. Public announcements do not confirm your personal quota has recovered.

## Public reset guides

- [Personal quota and public resets explained](https://codexreset.fyi/codex-quota-reset.en)
- [Subscribe to Codex public reset alerts](https://codexreset.fyi/codex-reset-alerts.en)
- [Connect public updates to your tools: HTTP API, RSS and MCP](https://codexreset.fyi/codex-reset-api.en)

[All guides](https://codexreset.fyi/guides.en)

These web guides cover public announcements and alerts. Check personal quota in your own account or a Mac client with the required local setup.

## Optional: take Quota Orbit to AI Passport

If you own AI Passport hardware, its small screen can show public reset announcements. Add the separate Passport Mac Sync Assistant to display personal quota. Personal sync requires an awake Mac signed in to Codex on the same Wi-Fi as the device. None of these companion components are required to use Quota Orbit on your Mac.

| Goal | Product | Download |
|---|---|---|
| View quota in the Mac menu bar | **Main Quota Orbit Mac client**, no Passport required | [Mac public trial](https://github.com/koi-lee/quota-orbit/releases/latest) |
| Sync Codex personal quota from Mac to AI Passport | **Passport Mac Sync Assistant**, separate from the Quota Orbit desktop app | [0.3.0 pre-release (Apple silicon)](https://github.com/koi-lee/quota-orbit-aipassport/releases/tag/passport-helper-v0.3.0) · [简体中文](https://github.com/koi-lee/quota-orbit-aipassport/releases/download/passport-helper-v0.3.0/README.zh_CN.md) · [繁體中文](https://github.com/koi-lee/quota-orbit-aipassport/releases/download/passport-helper-v0.3.0/README.zh_TW.md) · [English](https://github.com/koi-lee/quota-orbit-aipassport/releases/download/passport-helper-v0.3.0/README.en.md) |
| Install a play on AI Passport hardware | **Device firmware**, not a Mac installer | [Community installation](https://ai-passport.folotoy.cn/plays/1250/) |

[AI Passport firmware, device guides and sync assistant](https://github.com/koi-lee/quota-orbit-aipassport)

## Public source and releases

This repository contains an earlier AGPL-3.0 Mac client and its tests. Building this tree or downloading GitHub’s automatic source archives does not reproduce the 1.4.0 DMG. Legacy tags through v1.1.3 retain their MIT license. AI Passport is distributed separately.

## Local build

With Xcode Command Line Tools and Swift 5.9+, run `swift test --disable-sandbox` then `./build-local.sh`. This produces an ad-hoc signed local app using a separate bundle ID. Set CODEX_BUILD_DIR to a fresh output path for another build.

`build-release.sh` builds the arm64 distribution app; release signing requires the developer's authorized Developer ID. Signing alone is not notarization. The release process notarizes and staples the app and DMG separately before upload.

See [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Verification limits

Source tests and local builds have been verified. Real notification banners, other hardware and systems, and first-time account connections depend on the user's environment. Source publication does not replace signing, notarization or store review. Quota Orbit is independent and is not an official OpenAI product or endorsement.
