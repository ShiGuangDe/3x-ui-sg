# 3x-ui SG v3.11.0-sg1 正式版

[项目首页](./README.md) · [下载安装包](https://github.com/ShiGuangDe/3x-ui-sg/releases/tag/v3.11.0-sg1) · [源码](https://github.com/ShiGuangDe/3x-ui-sg/tree/v3.11.0-sg1) · [构建记录](https://github.com/ShiGuangDe/3x-ui-sg/actions/runs/40934931252) · [自动化测试](https://github.com/ShiGuangDe/3x-ui-sg/actions/runs/40934946280)

本版基于 [MHSanaei/3x-ui v3.11.0](https://github.com/MHSanaei/3x-ui/releases/tag/v3.11.0)。SG 版移除了登录页和系统状态页的广告，调整了简体中文菜单，并提供 SG 和上游官方两种更新渠道。[查看界面变化与常用功能](./README.md#sg-版有哪些变化)

## 需要升级吗

| 你目前的情况 | 建议操作 |
| --- | --- |
| 新服务器，尚未安装面板 | 按[全新安装步骤](./README.md#linux-全新安装)操作。随包提供 Xray `v26.10.21` |
| 已使用本次测试阶段的最终发布包 | 无需重装。若还保留安装包，可对照正式版的 [SHA256SUMS](https://github.com/ShiGuangDe/3x-ui-sg/releases/download/v3.11.0-sg1/SHA256SUMS) 确认文件是否一致 |
| 已安装 `v3.1.0-sg3` 等旧版 SG 面板 | 按下文原地升级。保留现有 Xray 内核与地理数据文件 |
| 在 Windows x64 上使用 | 参阅[手动下载](./README.md#手动下载)。Linux 升级脚本不适用于 Windows |

### 如何核对测试阶段下载的安装包

测试版和正式版可以显示相同的版本号。在原安装包所在目录运行对应命令，将结果与 [SHA256SUMS](https://github.com/ShiGuangDe/3x-ui-sg/releases/download/v3.11.0-sg1/SHA256SUMS) 中同名文件的值比较。请校验原始压缩包，其他架构请替换文件名。

| 系统 | 示例命令 |
| --- | --- |
| Linux x86-64 | `sha256sum x-ui-linux-amd64.tar.gz` |
| Windows x64（PowerShell） | `Get-FileHash .\x-ui-windows-amd64.zip -Algorithm SHA256` |

校验值相同表示两个包内容一致。若没有保留原包，单看版本号无法确认是哪次构建。**同版本更新只同步管理菜单**，不会替换面板程序、重启服务或生成完整数据库备份。

## 升级前准备

以下步骤适用于由 systemd 或 OpenRC 管理的 Linux 安装。Docker 部署请按所用镜像的流程更新容器。命令以 `root` 身份执行，示例使用默认路径。

1. **单独备份。** 保存数据库、程序目录之外的证书和自定义配置，并确认服务器有足够空间存放升级前的程序目录与数据库副本。备份中可能含有敏感数据，请限制访问。
2. **核对数据库。** SQLite 默认路径为 `/etc/x-ui/x-ui.db`。PostgreSQL 需要 `pg_dump` 和 `pg_restore`。若通过自定义服务环境变量指定数据库，建议先启动旧面板，便于脚本确认实际配置。
3. **安排短暂停机。** 下载和校验期间服务照常运行。脚本在备份数据库、替换程序时会暂停服务。建议保留独立的 SSH 连接，以便查看日志。

## 后台升级

通过 SSH 操作时，可以用 `nohup` 在后台完成升级。若已执行[首页的前台升级命令](./README.md#linux-原地升级)，请直接跳到[检查升级结果](#检查升级结果)。

```bash
if curl -fL https://raw.githubusercontent.com/ShiGuangDe/3x-ui-sg/v3.11.0-sg1/update.sh -o /root/3x-ui-sg-update.sh; then
  nohup bash /root/3x-ui-sg-update.sh sg v3.11.0-sg1 >> /root/sg311-update.log 2>&1 < /dev/null &
fi
```

查看后台任务的最新输出。日志采用追加方式，请确认完成提示对应本次操作。

```bash
tail -n 80 /root/sg311-update.log
```

脚本会核对安装包的 SHA-256 和面板版本，备份旧程序、管理脚本及数据库，再替换面板和管理脚本。它会保留原有账号、入站、证书、端口和访问路径，按需补充缺少的 MTProto 配套程序。若替换或启动检查失败，脚本会尝试恢复升级前的程序和数据库。

## 检查升级结果

1. **核对完成提示。** 跨版本升级成功时，输出包含「SG 覆盖更新完成」和「更新前备份」。请保存完整目录路径，默认位于 `/var/backups/x-ui-sg/` 下。若看到「已恢复更新前状态」，说明本次升级未完成，请先检查日志。
2. **确认版本和服务。** 默认路径下，以下第一条命令应显示 `3.11.0-sg1`。原先运行的面板应恢复运行，原先停止的面板会保持停止。

   ```bash
   /usr/local/x-ui/x-ui -v
   x-ui status
   ```

3. **验证实际使用。** 用原地址登录，核对入站与客户端，刷新一次订阅并用客户端测试连接。若某项功能依赖新版 Xray，请确认客户端兼容后再单独更新内核。

## 回退到升级前的版本

> [!WARNING]
> 回退将用备份时的数据库覆盖当前数据。升级后新增的客户端和配置改动不会出现在恢复后的数据库里。操作前请另存需要保留的数据。切勿只替换旧程序并让它读取新版数据库。

### 1. 确认备份来源

使用本次跨版本升级日志中记录的**完整备份目录**。例如，要回到 `v3.1.0-sg3`，需要当初从它升级时创建的备份。`menu-` 开头的目录只包含管理脚本，`before-rollback-` 开头的目录是回退前的安全副本。全新安装的服务器没有旧版备份，无法用此方法恢复旧版。

把下方路径换成真实目录，在同一终端中先查看版本记录，再执行下一步。

```bash
backup='/var/backups/x-ui-sg/请替换为本次升级的完整备份目录名'
cat "$backup/versions"
```

从 `v3.1.0-sg3` 升级的备份应显示 `from=3.1.0-sg3` 和 `to=v3.11.0-sg1`。请确认安装路径和数据库仍与升级时一致。若使用 PostgreSQL，还要核实当前连接指向原数据库。

### 2. 恢复程序和数据库

确认版本记录无误后再运行。这里使用指定版本的更新脚本，适用于通过菜单或命令行升级的用户。

```bash
if [ -n "$backup" ] && [ -f "$backup/versions" ] && [ -d "$backup/installation" ] &&
   curl -fL https://raw.githubusercontent.com/ShiGuangDe/3x-ui-sg/v3.11.0-sg1/update.sh -o /root/3x-ui-sg-update.sh; then
  nohup bash /root/3x-ui-sg-update.sh rollback "$backup" >> /root/sg311-rollback.log 2>&1 < /dev/null &
else
  echo '未启动回退，请检查备份路径和脚本下载结果。'
fi
```

### 3. 核对恢复结果

```bash
tail -n 80 /root/sg311-rollback.log
```

等待日志显示「已恢复升级前版本」，然后检查版本、服务、登录及客户端连接。

```bash
/usr/local/x-ui/x-ui -v
x-ui status
```

恢复前脚本会另存当前程序和数据库的安全副本。如果恢复过程中报错，服务可能保持停止。请保留日志中列出的两个备份目录，核对错误后再处理。

## 后续更新

运行 `x-ui update` 打开渠道菜单。默认的 SG 渠道跟随[本仓库最新正式版](https://github.com/ShiGuangDe/3x-ui-sg/releases/latest)。选择上游官方渠道并确认后，将由上游脚本接管更新，SG 定制功能会被替换。
