# 额度星盘安装与首次使用

1.4.0（227）· Apple 芯片 · macOS 13 或更高版本 · [English](INSTALL_EN.md) · [返回首页](../README.md)

只看公开消息可直接打开 [Codex Reset](https://codexreset.fyi/)。查看个人额度请安装 [Mac 客户端](https://www.starshoreai.com/quota-orbit/)。

## 安装

1. 前往[最新发布页](https://github.com/koi-lee/quota-orbit/releases/latest)，下载同一版本的 arm64 DMG 和 SHA256SUMS。在终端输入 `shasum -a 256`，加一个空格，拖入 DMG 后回车。与校验文件中同名条目比对，不一致时请勿运行。
2. 退出已有版本并保留旧安装包，避免降级覆盖。打开 DMG，将 Quota Orbit 拖入「应用程序」，从那里启动。请保留系统安全保护。
3. 从菜单栏打开额度星盘。按包内《额度接入说明》配置你使用的工具。

## 按需连接

- **Codex** — 在同一 macOS 用户下用 ChatGPT 账号登录 Codex CLI。
- **Claude Code** — 配置状态行，等会话返回额度后更新。
- **Antigravity** — 在本机登录对应 CLI。
- **Grok Build** — 登录对应 CLI 后查看套餐额度。周期未知时不推算周额度。

## 配置 Codex CLI

打开 macOS「终端」，先检查：

```sh
codex --version
```

看到版本号说明终端可以找到 CLI。尚未安装时，按照 [OpenAI 官方 Codex CLI 指南](https://learn.chatgpt.com/docs/codex/cli)安装。官方 macOS 独立安装方式为：

```sh
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

这条命令会下载并运行 OpenAI 的安装脚本。安装后重新打开终端，再运行 `codex --version`，应显示版本号；若仍提示找不到命令，按安装输出检查路径，不要反复安装。

运行 `codex`，在首次登录提示中选择 **Sign in with ChatGPT**，在官方浏览器页面完成登录后返回终端。已使用 ChatGPT 账号登录的用户无需退出重登；遇到账号问题先查看[官方认证说明](https://learn.chatgpt.com/docs/auth)。不需要为了连接额度星盘提交编码任务。

## 验证读数

在菜单栏核对所选工具和账号，可把选中的额度固定在独立悬浮窗。无数据或读数过期时，请检查网络和登录状态后刷新，不能据此判断额度为零或已恢复。Token 图表仅覆盖有记录的用量。

[反馈问题](https://github.com/koi-lee/quota-orbit/issues)时请附应用版本、系统版本、复现步骤和脱敏截图。不要上传账号凭据、auth.json 或完整会话日志。
