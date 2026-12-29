**v3.11.0-sg1 正式版** 基于 [3x-ui v3.11.0](https://github.com/MHSanaei/3x-ui/releases/tag/v3.11.0)。已使用本次预发布最终安装包的用户无需重装。旧版用户请先备份，再按下方步骤升级。

## 主要变化

- 移除登录页和系统状态页广告、赞助商页面及相关请求，精简桌面和手机菜单。
- 路由页默认打开「路由规则」。「高级配置」移到侧栏，原链接仍可用。
- 简体中文界面将「节点」改为「服务器」，将「主机」改为「订阅主机」。面板和 Xray 分别显示版本。
- 保留多语言、主题和侧栏固定功能，包含 Hysteria2 指纹设为 None 时的保存修复。
- 支持 SG 和官方两个更新渠道。SG 更新会校验安装包、备份程序和数据库，替换或启动失败时尝试自动恢复。

## 下载安装包

Linux 提供 amd64、arm64、386、armv5、armv6、armv7 和 s390x。Windows x64 用户请选择 `x-ui-windows-amd64.zip`，解压后运行 `x-ui.exe` 或 `3x-ui.exe`。手动下载时请对照 `SHA256SUMS` 核验文件。

## Linux 全新安装

以 root 身份运行，按提示完成初始配置。已有面板请直接使用下一节的升级命令。

```bash
curl -fL https://raw.githubusercontent.com/ShiGuangDe/3x-ui-sg/v3.11.0-sg1/install.sh -o /root/3x-ui-sg-install.sh && bash /root/3x-ui-sg-install.sh v3.11.0-sg1
```

全新安装使用官方 v3.11.0 配套的 Xray v26.10.21。安装后请用实际客户端验证连接。

## Linux 原地升级

无需卸载。请先单独备份重要数据和外部证书。使用 PostgreSQL 时需要安装 `pg_dump` 和 `pg_restore`。以下命令在后台执行，SSH 断开后仍会继续：

```bash
if curl -fL https://raw.githubusercontent.com/ShiGuangDe/3x-ui-sg/v3.11.0-sg1/update.sh -o /root/3x-ui-sg-update.sh; then
  nohup bash /root/3x-ui-sg-update.sh sg v3.11.0-sg1 > /root/sg311-update.log 2>&1 < /dev/null &
fi
```

查看结果：

```bash
tail -n 80 /root/sg311-update.log
/usr/local/x-ui/x-ui -v
systemctl is-active x-ui
```

更新期间会短暂重启面板。原有账号、节点、证书、端口与路径保留；原有 Xray 内核及地理文件不覆盖，缺失的 MTProto 配套程序按需补充。需要新版内核的协议功能，应在完成客户端兼容测试后再通过面板单独升级内核。

备份保存在日志显示的 `/var/backups/x-ui-sg/v3.11.0-sg1-日期.随机字符` 目录。备份包含程序、管理脚本、数据库及原程序目录中的文件；外部证书和自定义路径不移动。

## 回退到升级前的 SG3

必须使用**本次从 SG3 升级时生成的完整备份**，不能只装回 SG3 二进制并继续使用新版数据库。把下面目录替换为更新日志中对应的备份目录：

```bash
nohup bash /root/3x-ui-sg-update.sh rollback /var/backups/x-ui-sg/v3.11.0-sg1-日期.随机字符 > /root/sg311-rollback.log 2>&1 < /dev/null &
```

```bash
tail -n 80 /root/sg311-rollback.log
/usr/local/x-ui/x-ui -v
systemctl is-active x-ui
```

回退会恢复升级前的程序和数据库，因此升级后新增或修改的数据不会出现在旧数据库中。执行恢复前还会保存当前状态的安全备份。全新安装此版本的服务器没有旧版数据库备份，无法用此方法回退到 SG3。

## 后续更新

运行 `x-ui update`，选择 SG 渠道可获取本仓库最新正式版。切换到官方渠道会替换 SG 定制功能。

[对应源码](https://github.com/ShiGuangDe/3x-ui-sg/tree/v3.11.0-sg1) · [构建记录](https://github.com/ShiGuangDe/3x-ui-sg/actions/runs/40934931252) · [自动化测试](https://github.com/ShiGuangDe/3x-ui-sg/actions/runs/40934946280)
