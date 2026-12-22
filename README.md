# MultiApp

**在一台 Mac 上同时使用工作和个人账号。** MultiApp 支持飞书多开，也可试用 Codex 和 DeepSeek Harness 多开。

本仓库只提供安装包、使用说明、更新记录和问题反馈，**不提供应用源码**。源码与开发历史由作者私有维护。

[下载安装包](https://github.com/sunholdshen/multi-app/releases) · [首次打开图文指南](docs/first-launch.md) · [应用内更新](docs/updates.md) · [链接打开方式](docs/links.md) · [使用与维护](docs/usage.md) · [更新记录](CHANGELOG.md) · [反馈问题](https://github.com/sunholdshen/multi-app/issues)

当前预览版为 **[0.2.0-beta.2](https://github.com/sunholdshen/multi-app/releases/tag/v0.2.0-beta.2)**，需要 macOS 13 或更高版本。安装包采用本地签名，尚未经过 Apple 公证。原版飞书、Codex 或 DeepSeek Harness 需另行安装。

## 让 Agent 帮你安装

把下面这段复制给能操作你 Mac 的 Agent。可以把「飞书」换成「Codex」或「DeepSeek Harness」。如果只想安装管理器，删掉最后一行。

```text
请帮我在这台 Mac 上安装 MultiApp，先阅读项目主页和 Agent 安装指南。
https://github.com/sunholdshen/multi-app
https://github.com/sunholdshen/multi-app/blob/main/docs/agent-install.md

先检查系统、芯片和已有安装，能复用就不重复安装。
如需新装，请从该仓库 Releases 下载对应的预览版 ZIP，校验 SHA-256，校验失败就停止。
遇到 macOS 安全提示请解释原因并等我本人操作，不绕过系统保护。
安装后请检查飞书原版和已有副本，指导我打开第二个窗口，由我自己登录。
```

[Agent 安装与验收步骤](docs/agent-install.md) · [用户首次打开图文指南](docs/first-launch.md)

**系统认证和账号登录由你本人完成。** 密码、验证码和登录二维码请留在本机。遇到「将损坏你的电脑」、检测到恶意软件或单位策略限制时，请停止操作。

## 安装

1. 在 [Releases](https://github.com/sunholdshen/multi-app/releases) 中选择首页标注的当前预览版，下载对应芯片的 ZIP。M 系列选择 `arm64`，Intel 选择 `x86_64`。
2. 解压，将 `MultiApp.app` 拖入「应用程序」。需要 macOS 13 或更高版本。
3. 双击打开 MultiApp。若提示无法验证开发者，按下方图文指南完成首次打开。
4. 在左侧选择已安装的官方应用，点击「新建副本」。创建完成后点击「打开副本」，在新窗口中登录另一个账号。

日常使用无需 Python、Homebrew 或 Xcode。安装到「应用程序」或首次打开时，macOS 可能要求本机认证。发布包仅包含管理器，不含第三方客户端、聊天记录或账号数据。

Releases 自动生成的 **Source code (zip/tar.gz)** 仅包含本仓库的说明文档，不包含 MultiApp 程序源码。请下载以 `MultiApp-` 开头的安装包。

### 首次打开提示“无法验证开发者”？

先尝试打开 MultiApp。仅当出现未验证或未公证提示，且你确认来源并愿意打开时，才进入 ** → 系统设置 → 隐私与安全性 → 安全性 → 仍要打开**，按系统提示认证并确认打开。

[![MultiApp 首次打开操作流程图](docs/images/first-launch-flow.svg)](docs/first-launch.md)

**[查看完整图文操作指南 →](docs/first-launch.md)**（含 Apple 官方界面示例、“仍要打开”按钮位置及常见问题）

本指南适用于未验证／未公证提示。如果系统明确提示“已损坏”或检测到恶意软件，请先查看指南中的对应处理方式。无需关闭系统安全保护。

## 升级已有安装

- **0.1.0-beta.5 及以上** 可在「关于 MultiApp → 检查更新…」中下载安装。默认每天检查，也可开启「自动下载并在退出时安装」。
- **0.1.0-beta.4 及更早版本** 请手动下载新版，退出 MultiApp 后替换「应用程序」中的 `MultiApp.app`。

已有飞书副本无需重建，序号和账号数据会保留。详见 [软件更新说明](docs/updates.md)。

## 本版变化与副本启动提示

**程序坞序号自动恢复。** 从 MultiApp 启动带序号的 Codex 或 DeepSeek Harness 副本时，管理器会在启动前检查图标，自动恢复丢失或被替换的图标。

运行中的客户端仍可能自行更换图标。如果 Codex 副本卡片提示自选 Dock 图标冲突，请在该副本的「设置 → 外观 → 高级 → Dock 图标」中选回默认 ChatGPT 图标，彻底退出该副本后从 MultiApp 重新打开。管理器只读检查这项偏好。[查看恢复序号的步骤](docs/usage.md#程序坞序号消失了怎么办)

从 [0.2.0-beta.1](https://github.com/sunholdshen/multi-app/releases/tag/v0.2.0-beta.1) 起，可让 Codex 或 DeepSeek Harness 原版继续使用工作账号，给个人副本加上紫色 2，在两个窗口之间直接切换。每个副本单独保存配置和会话，程序坞里只占一个运行图标。

**这两款应用的副本完全退出后，请从 MultiApp 重新打开。** 运行时可以点击程序坞图标切换窗口。请勿固定副本图标作为启动入口，否则可能打开原账号。详见 [个人和工作账号的设置方法](docs/usage.md#codex-和-deepseek-harness)。

## 功能

- 创建多个副本，自定义名称与颜色，分别登录与同时运行。
- 保留原应用图标，在右下角内侧附加 1–99 的自定义序号，支持改色、预览和关闭。
- 在应用内检查新版、下载安装并重启管理器，支持自动检查及可选的退出时安装。
- 启动副本、查看运行状态、打开独立数据目录。
- 通过「链接打开方式」设置浏览器唤起飞书时每次选择或使用默认飞书，也可粘贴链接临时选择。
- 使用新版官方飞书重建飞书副本，保留副本数据。
- 移除受管副本时保留独立数据目录。
- 原版与识别到的外部副本支持启动与查看。

新建副本时可直接设置序号。**Codex 和 DeepSeek Harness** 可在「… → 名称与图标…」中调整，退出副本再从 MultiApp 启动时会应用新设置。带序号的图标要求原版应用和用户主目录位于同一 APFS 卷。无法创建时可关闭序号继续使用。

**已有飞书副本** 请先退出，再选择「… → 图标与序号…」。旧版副本不会自动改图标，关闭序号可恢复原图标。0.1.0-beta.3 用户可保持原序号重新应用一次以去除多余底板。详见 [图标与序号说明](docs/usage.md#图标与序号)。

![图标角标效果：关闭序号、蓝色 2、紫色 12、橙色 99](docs/images/icon-badges.png)

## 兼容性与验证

已在 Apple M5、macOS 26.6.2、飞书 8.5.3（构建 147.0.7727.149）上验证创建、启动到登录页、保留数据重建和移除。重建及移除后的 221 个测试数据文件逐一比对保持一致。核心测试覆盖旧配置兼容、图标恢复、签名验证与保存失败回滚。

在 Apple 芯片 Mac 上，已用 Codex 26.1215.40051 和 DeepSeek Harness 0.2.2-rc.1 验证原版与副本同时运行、独立数据目录、窗口切换和程序坞序号。双账号登录全流程、浏览器授权回跳和客户端自动更新仍需更多验证。

- Intel 安装包已交叉编译，尚未在 Intel Mac 实机验证。
- 微信、Lark 国际版和其他应用尚未适配。
- 尚未全面验证登录后的通知、会议、浏览器 SSO 和企业设备信任流程。
- 当前预览版采用本地临时签名，尚未经过 Apple 公证。首次打开请按 macOS「系统设置 → 隐私与安全性」提供的流程操作。MultiApp 不会关闭 Gatekeeper 或 SIP。
- 同一 macOS 用户下的多个窗口可能共享项目文件、环境变量和系统权限。
- 飞书副本自身自动更新已禁用，请通过管理器重建升级。Codex 和 DeepSeek Harness 请先更新官方原版，再从 MultiApp 重新打开副本。

## 许可与来源

从 0.1.0-beta.2 起，MultiApp 以闭源方式维护和发行，官方安装包可免费下载和运行，详见 [使用许可](LICENSE)。此前已公开的 0.1.0-beta.1 及其历史代码所授予的 MIT 许可不被追溯撤回，见 [历史许可](licenses/MIT-0.1.0-beta.1.txt)。

方法来源与第三方说明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。MultiApp 与所支持的应用及其权利人无隶属关系。
