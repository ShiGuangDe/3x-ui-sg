# 3x-ui SG

[![SG v3.11.0-sg1](https://img.shields.io/badge/SG-v3.11.0--sg1-168754)](https://github.com/ShiGuangDe/3x-ui-sg/releases/tag/v3.11.0-sg1) [![GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)](./LICENSE)

[简体中文](./README.md) · [English](./PINNED-MIRROR.md) · [Español](./README.es_ES.md) · [Русский](./README.ru_RU.md) · [العربية](./README.ar_EG.md) · [فارسی](./README.fa_IR.md)

**3x-ui SG** 是基于 [3x-ui](https://github.com/MHSanaei/3x-ui) 定制的 Xray 管理面板。你可以在同一个面板中查看多台服务器的运行状态，管理入站和客户端，设置流量限额与到期时间，配置路由并生成订阅链接和二维码。

**当前正式版 [v3.11.0-sg1](https://github.com/ShiGuangDe/3x-ui-sg/releases/tag/v3.11.0-sg1)** 基于上游 [v3.11.0](https://github.com/MHSanaei/3x-ui/releases/tag/v3.11.0)。已安装本次测试阶段最终发布包的用户**无需重装**。[如何核对安装包](./RELEASE-SG311.md#如何核对测试阶段下载的安装包)

[Linux 全新安装](#linux-全新安装) · [旧版升级](#linux-原地升级) · [手动下载](#手动下载) · [升级与回退指南](./RELEASE-SG311.md) · [正式版源码](https://github.com/ShiGuangDe/3x-ui-sg/tree/v3.11.0-sg1)

## SG 版有哪些变化

- **界面**　移除登录页和系统状态页的广告、赞助商入口及相关请求。精简桌面和手机端菜单，保留多语言、主题切换和侧栏固定功能。
- **菜单**　打开「路由」就能看到「路由规则」。侧栏可直接进入「高级配置」，旧链接仍然可用。
- **更新**　面板与 Xray 内核分别显示版本。Linux 用户可以选择 SG 或上游官方更新渠道。跨版本升级 SG 面板时，脚本会校验安装包的 SHA-256，备份程序和数据库，并在替换或启动失败时尝试自动恢复。
- **协议修复**　本版包含上游对 Hysteria2 的修复，指纹选择 `None` 后可以正常保存。

### 常用功能在哪里

| 要做的事 | 简体中文菜单 |
| --- | --- |
| 查看各台服务器的在线状态、资源占用和流量 | 「服务器」（原「节点」） |
| 创建 VLESS、VMess、Trojan、Shadowsocks、Hysteria2 等入站 | 「入站」 |
| 设置流量上限和到期时间，批量管理客户端 | 「客户端」和「分组」 |
| 为同一个入站指定订阅中显示的地址和端口 | 「订阅主机」（原「主机」） |
| 配置出口、编辑分流规则、测试路由结果 | 「出站」和「路由」 |

## Linux 全新安装

在新服务器上以 `root` 身份运行。下面的命令使用 `v3.11.0-sg1` 的脚本安装同版本面板，随包提供 Xray `v26.10.21`。

```bash
curl -fL https://raw.githubusercontent.com/ShiGuangDe/3x-ui-sg/v3.11.0-sg1/install.sh -o /root/3x-ui-sg-install.sh &&
  bash /root/3x-ui-sg-install.sh v3.11.0-sg1
```

1. **选择数据库。** 默认使用 SQLite，也可以安装本地 PostgreSQL 或连接已有实例。
2. **设置端口和证书。** 可使用随机端口或指定端口。脚本支持申请域名证书或 IP 证书，也可以使用已有证书。自动申请时，服务器的 TCP 80 端口需允许公网访问。
3. **首次登录。** 妥善保存安装结果中的 `Access URL`、用户名和密码。打开完整地址，保留端口和路径。若跳过证书配置，请通过 SSH 隧道或提供 HTTPS 的反向代理访问面板。

## Linux 原地升级

从 `v3.1.0-sg3` 等旧版升级时，**无需卸载**。请先另行备份数据库、外部证书和自定义配置，预留短暂停机时间。使用 PostgreSQL 时请先安装 `pg_dump` 和 `pg_restore`。

在使用 systemd 或 OpenRC 管理面板的服务器上，以 `root` 身份运行并保持终端连接。通过 SSH 操作时也可选择[后台升级](./RELEASE-SG311.md#后台升级)，两种方式任选一种。

```bash
curl -fL https://raw.githubusercontent.com/ShiGuangDe/3x-ui-sg/v3.11.0-sg1/update.sh -o /root/3x-ui-sg-update.sh &&
  bash /root/3x-ui-sg-update.sh sg v3.11.0-sg1
```

请记下脚本输出的**更新前备份目录**。升级保留账号、入站、端口、访问路径、现有 Xray 内核和地理数据文件。完成后确认面板版本为 `3.11.0-sg1`，检查服务状态，再验证面板登录、订阅刷新和客户端连接。

```bash
/usr/local/x-ui/x-ui -v
x-ui status
```

> [!IMPORTANT]
> 回退到 `v3.1.0-sg3` 需要同时恢复这次升级前的程序和数据库。请按[完整回退步骤](./RELEASE-SG311.md#回退到升级前的版本)操作，避免让旧程序读取新版数据库。

## 手动下载

| 平台 | 安装包 |
| --- | --- |
| Linux x86-64 | [x-ui-linux-amd64.tar.gz](https://github.com/ShiGuangDe/3x-ui-sg/releases/download/v3.11.0-sg1/x-ui-linux-amd64.tar.gz) |
| Linux ARM64 | [x-ui-linux-arm64.tar.gz](https://github.com/ShiGuangDe/3x-ui-sg/releases/download/v3.11.0-sg1/x-ui-linux-arm64.tar.gz) |
| Linux 其他架构 | [386](https://github.com/ShiGuangDe/3x-ui-sg/releases/download/v3.11.0-sg1/x-ui-linux-386.tar.gz) · [armv5](https://github.com/ShiGuangDe/3x-ui-sg/releases/download/v3.11.0-sg1/x-ui-linux-armv5.tar.gz) · [armv6](https://github.com/ShiGuangDe/3x-ui-sg/releases/download/v3.11.0-sg1/x-ui-linux-armv6.tar.gz) · [armv7](https://github.com/ShiGuangDe/3x-ui-sg/releases/download/v3.11.0-sg1/x-ui-linux-armv7.tar.gz) · [s390x](https://github.com/ShiGuangDe/3x-ui-sg/releases/download/v3.11.0-sg1/x-ui-linux-s390x.tar.gz) |
| Windows x64 | [x-ui-windows-amd64.zip](https://github.com/ShiGuangDe/3x-ui-sg/releases/download/v3.11.0-sg1/x-ui-windows-amd64.zip) |

下载后请对照 [SHA256SUMS](https://github.com/ShiGuangDe/3x-ui-sg/releases/download/v3.11.0-sg1/SHA256SUMS) 或[发布页](https://github.com/ShiGuangDe/3x-ui-sg/releases/tag/v3.11.0-sg1)中对应的 `.sha256` 文件核验安装包。Windows 用户请完整解压，再运行 `x-ui.exe` 或 `3x-ui.exe`。

## Linux 常用命令

| 命令 | 用途 |
| --- | --- |
| `x-ui` | 打开管理菜单 |
| `x-ui settings` | 查看当前面板设置 |
| `x-ui status` / `x-ui log` | 查看运行状态或日志 |
| `x-ui restart` | 重启面板 |
| `x-ui update` | 选择更新渠道，默认获取 SG 最新正式版 |

选择「官方」渠道会切换到 [MHSanaei/3x-ui](https://github.com/MHSanaei/3x-ui)，SG 定制功能将被替换。

## 源码与历史版本

编译本版请检出 [`v3.11.0-sg1` 标签](https://github.com/ShiGuangDe/3x-ui-sg/tree/v3.11.0-sg1)。`main` 已同步安装、管理和更新脚本，面板源码仍为 `v3.1.0-sg3`。标签中的说明保留了发布前的文字，当前发布状态以 [Releases](https://github.com/ShiGuangDe/3x-ui-sg/releases) 为准。

`sg1` 表示基于上游 `v3.11.0` 的第一次 SG 发布。比较版本时先看上游版本号，因此 `v3.11.0-sg1` 比 `v3.1.0-sg3` 更新。[查看旧版文档](https://github.com/ShiGuangDe/3x-ui-sg/blob/7c685cb1b5971ec602343496193dfbbf4e29c2be/README.md)

## 致谢与开源协议

本项目基于 [MHSanaei/3x-ui](https://github.com/MHSanaei/3x-ui) 二次开发，遵循 [GPL-3.0](./LICENSE) 协议。特别感谢 [alireza0](https://github.com/alireza0/) 以及路由规则项目 [Iran v2ray rules](https://github.com/chocolate4u/Iran-v2ray-rules)（GPL-3.0）和 [Russia v2ray rules](https://github.com/runetfreedom/russia-v2ray-rules-dat)（GPL-3.0）。

本项目仅供个人学习和合法使用，不建议用于生产环境。
