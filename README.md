# 3x-ui SG

[![正式版](https://img.shields.io/github/v/release/ShiGuangDe/3x-ui-sg?label=SG&color=168754)](https://github.com/ShiGuangDe/3x-ui-sg/releases/tag/v3.11.0-sg1) [![许可证](https://img.shields.io/badge/license-GPL--3.0-blue)](./LICENSE)

3x-ui SG 是基于 [3x-ui](https://github.com/MHSanaei/3x-ui) 定制的 Xray 管理面板。你可以在浏览器里管理服务器、入站和客户端，配置路由与订阅，查看流量和运行状态。

**当前正式版 [v3.11.0-sg1](https://github.com/ShiGuangDe/3x-ui-sg/releases/tag/v3.11.0-sg1)** 基于上游 v3.11.0。版本末尾的 `sg1` 表示这个上游版本的第一次 SG 发布。它比 `v3.1.0-sg3` 新。

[下载与发布说明](https://github.com/ShiGuangDe/3x-ui-sg/releases/tag/v3.11.0-sg1) · [升级及回退](./RELEASE-SG311.md) · [本版源码](https://github.com/ShiGuangDe/3x-ui-sg/tree/v3.11.0-sg1) · [历史版本](https://github.com/ShiGuangDe/3x-ui-sg/releases)

## 新版变化

- **界面更简洁**　移除登录页、系统状态页广告和赞助商入口，保留主题切换、多语言和侧栏固定功能。
- **常用设置更容易找**　路由页默认显示「路由规则」，「高级配置」可直接从侧栏打开。简体中文菜单中的「节点」和「主机」分别改名为「服务器」和「订阅主机」。
- **更新更清晰**　面板与 Xray 分别显示版本。SG 更新会校验 SHA-256，备份程序和数据库，替换或启动失败时尝试恢复。也可以切换到官方渠道，切换后会失去 SG 定制功能。

## Linux 全新安装

在新服务器上以 root 身份运行以下命令，按提示完成配置。命令固定安装本次正式版。

```bash
curl -fL https://raw.githubusercontent.com/ShiGuangDe/3x-ui-sg/v3.11.0-sg1/install.sh -o /root/3x-ui-sg-install.sh &&
  bash /root/3x-ui-sg-install.sh v3.11.0-sg1
```

## 已有面板升级

**无需卸载。** 先备份重要数据和外部证书，并安排短暂停机。已使用本次预发布最终安装包的用户无需重装。

```bash
curl -fL https://raw.githubusercontent.com/ShiGuangDe/3x-ui-sg/v3.11.0-sg1/update.sh -o /root/3x-ui-sg-update.sh &&
  bash /root/3x-ui-sg-update.sh sg v3.11.0-sg1
```

升级后执行 `/usr/local/x-ui/x-ui -v` 确认版本，并检查面板登录、订阅和客户端连接。原有 Xray 内核及地理文件会保留。后续可运行 `x-ui update` 选择更新渠道。

> [!IMPORTANT]
> 请保存更新日志中的备份目录。回退到 SG3 时必须同时恢复升级前的程序和数据库。只替换旧版程序可能导致数据不兼容。详见[后台升级和完整回退步骤](./RELEASE-SG311.md)。

## 手动下载

| 系统 | 在[发布页](https://github.com/ShiGuangDe/3x-ui-sg/releases/tag/v3.11.0-sg1)选择的文件 |
| --- | --- |
| Linux x86-64 | `x-ui-linux-amd64.tar.gz` |
| Linux ARM64 | `x-ui-linux-arm64.tar.gz` |
| Linux 其他架构 | 按架构选择 386、armv5、armv6、armv7 或 s390x 包 |
| Windows x64 | 解压 `x-ui-windows-amd64.zip`，运行 `x-ui.exe` 或 `3x-ui.exe` |

下载后请用同一发布页的 `SHA256SUMS` 或对应的 `.sha256` 文件核对完整性。

## 源码与旧版

编译本版请检出 [`v3.11.0-sg1` 标签](https://github.com/ShiGuangDe/3x-ui-sg/tree/v3.11.0-sg1)。主分支保留旧版面板源码，安装和更新脚本已同步到本次正式版。使用旧版的用户可查阅 [v3.1.0 系列文档](https://github.com/ShiGuangDe/3x-ui-sg/blob/7c685cb1b5971ec602343496193dfbbf4e29c2be/README.md)和[版本说明](./PINNED-MIRROR.md)。

本项目仅供个人学习和合法使用，不建议用于生产环境。
## 致谢与开源协议

- 本项目基于 [MHSanaei/3x-ui](https://github.com/MHSanaei/3x-ui)（GPL-3.0）二次开发，遵循 **GPL-3.0** 协议开源。
- 特别感谢 [alireza0](https://github.com/alireza0/)。
- 路由规则致谢：[Iran v2ray rules](https://github.com/chocolate4u/Iran-v2ray-rules)（GPL-3.0）、[Russia v2ray rules](https://github.com/runetfreedom/russia-v2ray-rules-dat)（GPL-3.0）。
