# 额度星盘 · Quota Orbit for Mac

在 Mac 菜单栏查看 **Codex、Claude Code、Antigravity 和 Grok Build** 的剩余额度与恢复时间。把常看的额度固定在独立悬浮窗，也可以用热力图、折线图或柱状图回看有记录的 Token 用量。

[下载 Mac 试用版](https://github.com/koi-lee/quota-orbit/releases/latest) · [体验交互演示（示例数据）](https://www.starshoreai.com/quota-orbit/#demo) · [安装与首次使用](docs/INSTALL.md) · [Mac 官网](https://www.starshoreai.com/quota-orbit/) · [English](README_EN.md)

**公开试用版 1.4.0（227）** · Apple 芯片 · macOS 13 或更高版本。请在发布页下载 arm64 DMG。本仓库公开源码对应早期客户端。

想看今天有没有公开重置？[打开 Codex Reset](https://codexreset.fyi/)，无需安装。公开公告不代表个人额度已经恢复。

## 公开重置使用指南

- [个人额度恢复与公开重置有什么区别？](https://codexreset.fyi/codex-quota-reset)
- [怎样订阅 Codex 公开重置提醒](https://codexreset.fyi/codex-reset-alerts)
- [把公开消息接入工具：HTTP API、RSS 与 MCP](https://codexreset.fyi/codex-reset-api)

[全部指南](https://codexreset.fyi/guides) · [繁體中文](https://codexreset.fyi/guides.zh-TW) · [English](https://codexreset.fyi/guides.en) · [日本語](https://codexreset.fyi/guides.ja) · [한국어](https://codexreset.fyi/guides.ko)

网页指南说明公开消息与提醒；个人额度仍需在自己的账号或符合条件的 Mac 客户端中查看。

## 可选：把额度星盘带到 AI Passport

如果你已有 AI Passport 硬件，可以在小屏上查看公开重置消息；选装独立的 Mac 同步助手后，还能显示个人额度。个人同步需要 Mac 保持唤醒、登录 Codex，并与设备处于同一 Wi-Fi。只在 Mac 上使用额度星盘，无需安装这些配套内容。

| 你想做什么 | 需要哪个 | 下载与说明 |
|---|---|---|
| 在 Mac 菜单栏查看额度 | **Quota Orbit Mac主客户端**，不需要Passport | [Mac 公开试用版](https://github.com/koi-lee/quota-orbit/releases/latest) |
| 把 Mac 上的 Codex 个人额度同步到 AI Passport | **Passport Mac 同步助手**，独立于 Quota Orbit 主客户端 | [预发布 0.3.0（Apple 芯片）](https://github.com/koi-lee/quota-orbit-aipassport/releases/tag/passport-helper-v0.3.0) · [简体中文说明](https://github.com/koi-lee/quota-orbit-aipassport/releases/download/passport-helper-v0.3.0/README.zh_CN.md) · [繁體中文](https://github.com/koi-lee/quota-orbit-aipassport/releases/download/passport-helper-v0.3.0/README.zh_TW.md) · [English](https://github.com/koi-lee/quota-orbit-aipassport/releases/download/passport-helper-v0.3.0/README.en.md) |
| 给AI Passport硬件安装玩法 | **设备固件**，不是Mac安装包 | [社区安装](https://ai-passport.folotoy.cn/plays/1250/) |

[AI Passport 固件、设备指南与同步助手](https://github.com/koi-lee/quota-orbit-aipassport)

## 公开源码与发行版

本仓库提供早期 Mac 客户端的 AGPL-3.0 源码和测试。本地构建及 GitHub 自动生成的源码归档与 1.4.0 安装包不同。v1.1.3 及更早标签保留 MIT 许可。AI Passport 独立分发。

## 本地构建

需要 macOS 13+、Xcode Command Line Tools 和 Swift 5.9 或更高版本。此次在 Apple Silicon Mac 验证；Intel 尚未实机验证。

```sh
swift test --disable-sandbox
./build-local.sh
open "dist/Codex Meter Open Source.app"
```

构建脚本创建独立 Bundle ID 的本地 App，使用 ad-hoc 签名，不需要开发者证书。它不会安装或覆盖已有 App；重复构建请使用新的 `CODEX_BUILD_DIR`。公开源码版通过本机 Codex CLI 读取额度，需要自行安装并登录 Codex；不包含商店版捆绑的 CLI helper。首次打开按使用指南操作；通知由用户主动开启。

## 许可

本次及后续客户端项目代码采用 GNU Affero General Public License v3.0，见 [LICENSE](LICENSE)。既有 MIT 授权仍然有效，原声明保留于 [LICENSE-MIT-legacy](LICENSE-MIT-legacy)。第三方组件保留自己的许可，见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。项目名称与标识不表示 OpenAI 官方出品或背书。

## 验证边界

源码测试和本地构建已验证；真实通知横幅、不同系统/硬件及首次账号连接仍取决于使用环境。源码发布不替代签名、公证或商店审核。
