<p align="center">
  <img src="docs/assets/nemcbridge-banner.png" alt="NEMCBridge：下界传送门连接网易版与国际版 Minecraft，玩家在同一个世界相遇" width="960">
</p>

<h1 align="center">NEMCBridge</h1>

<p align="center">让网易版与国际版 Bedrock 玩家，在同一个世界相遇。</p>

<p align="center">
  <a href="https://nemcbridge.ucket.top/">项目官网</a> ·
  <a href="https://nemcbridge.ucket.top/wiki/">中文文档</a> ·
  <a href="https://github.com/UCKETX/NEMCBridge/releases/latest">下载正式版</a> ·
  <a href="https://github.com/UCKETX/NEMCBridge/releases">全部版本</a> ·
  <a href="docs/compatibility.md">兼容范围</a> ·
  <a href="https://github.com/UCKETX/NEMCBridge/issues">问题反馈</a>
</p>

<p align="center">
  <a href="https://github.com/UCKETX/NEMCBridge/releases/latest"><img src="https://img.shields.io/github/v/release/UCKETX/NEMCBridge?color=8b5cf6" alt="最新正式版"></a>
  <a href="https://github.com/UCKETX/NEMCBridge/releases"><img src="https://img.shields.io/github/v/release/UCKETX/NEMCBridge?include_prereleases&label=pre-release&color=f59e0b" alt="最新预发布版"></a>
  <a href="https://github.com/UCKETX/NEMCBridge/releases"><img src="https://img.shields.io/github/downloads/UCKETX/NEMCBridge/total?color=35d3dc" alt="下载次数"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-22c55e" alt="MIT 许可证"></a>
</p>

---

## 选择版本

- **日常开房**可使用 [v1.7.1 稳定版](https://github.com/UCKETX/NEMCBridge/releases/tag/v1.7.1)。
- **体验新功能**可选择 [v2.0.0-beta.2 测试版](https://github.com/UCKETX/NEMCBridge/releases/tag/v2.0.0-beta.2)。升级前请[备份数据目录](https://nemcbridge.ucket.top/wiki/upgrade/)，原有房间无需安装插件即可继续使用。

[Beta.2 更新说明](docs/releases/v2.0.0-beta.2.md) · [大厅召集](https://nemcbridge.ucket.top/wiki/gather/) · [导出脱敏诊断](https://nemcbridge.ucket.top/wiki/diagnostics/)

2.0 Beta 支持在网页控制台安装和热重载 JavaScript 插件。可从 [16 个示例](https://nemcbridge.ucket.top/wiki/plugins/examples/)中选择服规菜单、UID 白名单或 QQ 群聊天互通，也可为后端配置 [RCON](https://nemcbridge.ucket.top/wiki/rcon/) 并授权可信插件执行指令。新版还支持删除好友、管理主页留言，并改进了 [Geyser 下界显示和重生](https://nemcbridge.ucket.top/wiki/geyser/)。

[升级与回退](https://nemcbridge.ucket.top/wiki/upgrade/) · [插件安装指南](https://nemcbridge.ucket.top/wiki/plugins/guide/)

## 简介

**NEMCBridge** 通过 FGAuth 登录房主机器人，常驻创建网易《我的世界》「本地联机」房间，并将网易玩家连接实时转换并转发到你自己的 Bedrock（或 Geyser + Java）服务器。网易玩家搜索房间号即可进入，国际版 Bedrock 玩家直接连接同一台服务器，无需在客户端安装模组或插件。

```mermaid
flowchart LR
    N[网易版玩家] --> R[本地联机房间]
    R --> L["NEMCBridge<br/>WebRTC ↔ RakNet / NetherNet · 协议转换"]
    L --> B["Bedrock / Geyser 服务器<br/>同一个世界"]
    I[国际版 Bedrock 玩家] --> B
    F[FGAuth] -. 房主鉴权 .-> L
```

## 核心特性

### 互通与多服架构
- **原版跨端互通**：支持区块加载、方块破坏与放置、双向聊天、玩家皮肤与已适配 4D 装扮互显，以及按稳定网易账号隔离后端离线存档。
- **多房间与选服大厅**：不设房间和国际服数量上限；支持**选服大厅（单房多服）**与主城大厅，一个网易房间可接入 2–8 个国际服，支持局内 `.server` / `.hub` 与后端 `/transfer` 多跳切服。
- **正版验证联合签发（`online-mode=true`）**：支持按国际服开启本机 RS256 OIDC 联合签发并导出公钥 `jwks.json`，控制台内置「正版验证」一键配置向导与 Linux / Windows / macOS 脚本（默认本地 `18443` 代理，支持跨机离线单文件脚本）。详见[正版验证指南](docs/online-auth.md)。
- **大厅分流与自动转服（Beta）**：支持公网固定 UDP `19441` 网关自动转服与轻量入口，交接后自动释放网易大厅名额，多国际服共用单端口；超过 9 位访客同时在线尚未实测。详见[转服网关文档](docs/handoff.md)。
- **跨版本与自动外观**：实验性支持所列 `1.21.120–26.70`（协议 `859–2259`）后端及 Purpur / Paper + Geyser；按后端协议自动下载、SHA256 校验、缓存并下发兼容资源包，无需手动导入。见[多版本说明](docs/multiversion.md)与[适配清单](docs/compatibility-status-26.60.md)。

### 运维与安全能力
- **多平台通知、QQ 群公告与群指令**：内置独立「通知」管理页，支持 OneBot v11（QQ 群 / 私聊）、QQ 官方机器人（QQ 群 / 单聊 / 频道）、飞书、钉钉、企业微信、Discord、Telegram、Bark（iOS）与通用 JSON 共 9 大平台及 8 类事件，无需停房即时生效；支持选服大厅去重、按事件独立消息模板、QQ 群自动替换维护唯一一条最新房间号群公告，以及 OneBot 群指令（`查房` / `列表` / `开房` / `停房` / `重开`）。
- **好友自动化与原生进房邀请卡片**：支持玩家进入大厅房间时自动发送好友申请（跳过已有好友 + 24 小时去重）、手动按 UID 添加好友，以及单个/全部/开房自动发送网易官方可点击 `[分享] 房间邀请` 卡片（带 `0x0501` 回包确认与限流自动重试）。
- **玩家真实 IP 透传**：自动向后端 `Login` `ClientData` 写入防伪造的 `ClientIP` / `ClientPort`，同步原子更新 `logs/player_ips.json` 并在日志中记录来源地址；支持按国际服可选开启 **UDP HAProxy PROXY Protocol v2**（适配 Geyser 等兼容后端，无需改插件即可原生显示真实 IP）。
- **Web 管理控制台**：内置管理员登录（首次启动使用终端一次性初始化码），集中管理国际服、选服大厅、网易账号、好友申请与私信、实时概览及可筛选/搜索/轮转的运行日志。
- **签名校验一键更新**：支持在控制台自动检查、下载、校验 SHA256 与 Ed25519 发布签名并重启升级，GitHub 访问受限时自动切换内置加速镜像。
- **跨平台开箱即用**：提供 Windows、Linux、macOS 的 `amd64` / `arm64` 单文件发布包；Windows 凭据使用 DPAPI 加密，Linux/macOS 以 `0600` 权限保护。

---

## 快速开始

> 完整图文教程与运维手册请访问 **[中文 Wiki（nemcbridge.ucket.top）](https://nemcbridge.ucket.top/wiki/quick-start/)**。

### 1. 准备后端服务器

运行你自己的 Bedrock Dedicated Server（BDS）、Purpur / Paper + Geyser 或其他已验证的基岩服务端。网易侧固定使用协议 `898`，国际服侧推荐 **BDS `1.21.130.4`**，并实验性支持所列 **`1.21.120–26.70`** 构建。

在 BDS 的 `server.properties` 中设置：

```properties
online-mode=false
compression-algorithm=zlib
block-network-ids-are-hashes=true
```

> 默认离线模式下 NEMCBridge 会将玩家映射为稳定的后端离线身份，请合理配置防火墙和游戏权限；若需要后端开启 **`online-mode=true`** 正版校验，请开启国际服的「正版联合签发」并参考控制台「正版验证」页面或[正版验证指南](docs/online-auth.md)。

### 2. 下载并启动

前往 [Releases](https://github.com/UCKETX/NEMCBridge/releases/latest)（或 [全部版本](https://github.com/UCKETX/NEMCBridge/releases) 获取 Beta 预发布版）下载对应平台的压缩包：

| 系统 | 发布包 | 常见架构 |
| --- | --- | --- |
| Windows | `NEMCBridge_*_windows_*.zip` | 常规 PC 选 `amd64`，ARM 设备选 `arm64` |
| Linux | `NEMCBridge_*_linux_*.tar.gz` | x86_64 服务器选 `amd64`，ARM64 服务器选 `arm64` |
| macOS | `NEMCBridge_*_macos_*.tar.gz` | Apple Silicon 选 `arm64`，Intel 选 `amd64` |

Windows 解压后双击 `NEMCBridge.exe`；Linux / macOS 在解压目录执行：

```sh
chmod +x NEMCBridge
./NEMCBridge -data-dir ./data
```

### 3. 初始化并开房

1. 打开控制台（默认 `http://127.0.0.1:18321/`，终端会输出局域网地址），输入终端显示的一次性初始化码并创建管理员账号。
2. 在 **设置** 中确认 [FGAuth 验证服务器](https://fgauth.ucket.top) 地址（需支持安全开房与房间票据回传）。
3. 在 **国际服** 添加后端地址（同机 BDS 默认为 `127.0.0.1:19132`，BDS 26.60 NetherNet 填 `http://127.0.0.1:19132`）。
4. 在 **网易账号** 添加机器人令牌，在 **桥接** 绑定账号与国际服（或选服大厅），最后在 **概览** 点击 **启动房间**。
5. 网易玩家在「本地联机」搜索控制台显示的房间号即可进服；同一机器人账号请保持仅在此处登录。

---

## 兼容范围与文档导航

| 组件 | 推荐 / 已验证范围 |
| --- | --- |
| 网易客户端 | `3.10.5.301327`（协议 `898`） |
| 网易房间内核 | `1.21.130.0`（房间协议由 FGAuth 返回） |
| 官方 BDS | 推荐 `1.21.130.4`（`898`）；实验性覆盖所列 `1.21.120–26.70`（`859–2259`） |
| 其他服务端 | Purpur / Paper + [Geyser](https://nemcbridge.ucket.top/wiki/geyser/)（`859–2259`，含基岩版 26.71）、LeviLamina、Endstone、PocketMine-MP、PowerNukkitX、Nukkit / Nukkit-MOT、Allay、Cloudburst、Dragonfly |

- [官网与中文文档（推荐）](https://nemcbridge.ucket.top/wiki/)
- [部署指南](docs/setup.md)（含真实 IP 透传、PROXY Protocol v2、远程管理与升级校验）
- [正版验证指南（online-mode=true）](docs/online-auth.md)
- [自动转服与选服大厅](docs/handoff.md)
- [多版本支持](docs/multiversion.md) · [26.60 适配清单](docs/compatibility-status-26.60.md)
- [服务端兼容报告](docs/server-compatibility.md) · [完整兼容性边界](docs/compatibility.md)
- [资源包与材质说明](docs/resource-packs.md) · [更新日志](CHANGELOG.md)

---

## 反馈与安全

- **功能建议与故障反馈**：请前往 [GitHub Issues](https://github.com/UCKETX/NEMCBridge/issues)，提交前请先核对兼容范围，切勿贴出机器人令牌、`secrets.dat` 或未脱敏的私密日志。
- **安全漏洞报告**：请按 [SECURITY.md](SECURITY.md) 的私密渠道反馈。

## 致谢与声明

感谢 [nemc-tan-lobby-solver](https://github.com/Happy2018new/nemc-tan-lobby-solver)、[gophertunnel](https://github.com/Sandertv/gophertunnel)、[Pion](https://github.com/pion)、[neomega-admin](https://github.com/UCKETX/neomega-admin) 及相关协议研究。第三方组件各自保留原许可证，详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

本仓库用于发布 NEMCBridge 预编译安装包与用户文档；项目官网与中文文档位于 [nemcbridge.ucket.top](https://nemcbridge.ucket.top/)。

本项目为独立社区工具，与 Mojang、Microsoft 或网易无隶属、赞助或官方合作关系。Minecraft 及相关商标归各自权利人所有。
