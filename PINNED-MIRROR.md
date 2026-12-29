# 3x-ui SG

[![SG v3.11.0-sg1](https://img.shields.io/badge/SG-v3.11.0--sg1-168754)](https://github.com/ShiGuangDe/3x-ui-sg/releases/tag/v3.11.0-sg1) [![GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)](./LICENSE)

[简体中文](./README.md) · [English](./PINNED-MIRROR.md) · [Español](./README.es_ES.md) · [Русский](./README.ru_RU.md) · [العربية](./README.ar_EG.md) · [فارسی](./README.fa_IR.md)

**3x-ui SG** is a web panel for managing Xray servers, inbounds, clients, routing and subscriptions. The [v3.11.0-sg1 stable release](https://github.com/ShiGuangDe/3x-ui-sg/releases/tag/v3.11.0-sg1) is based on [3x-ui v3.11.0](https://github.com/MHSanaei/3x-ui/releases/tag/v3.11.0). SG removes ads from the login page and dashboard, opens Routing on the rules tab and puts advanced configuration in the sidebar.

If you installed the final pre-release package, you can keep it. To check an archived download, compare its SHA-256 digest with [SHA256SUMS](https://github.com/ShiGuangDe/3x-ui-sg/releases/download/v3.11.0-sg1/SHA256SUMS). Running the updater with the same version number refreshes the management scripts only.

## New Linux installation

Run as root with Bash and curl. The command pins both the installer and the panel to `v3.11.0-sg1`. New installations include Xray `v26.10.21`.

```bash
curl -fL https://raw.githubusercontent.com/ShiGuangDe/3x-ui-sg/v3.11.0-sg1/install.sh -o /root/3x-ui-sg-install.sh &&
  bash /root/3x-ui-sg-install.sh v3.11.0-sg1
```

Choose SQLite or PostgreSQL, set the port and configure TLS. Automatic certificate issuance requires inbound TCP port 80. Save the full access URL and credentials displayed at the end.

## Upgrade an existing Linux installation

For SG installations managed by systemd or OpenRC, back up your database, external certificates and custom configuration before upgrading. PostgreSQL users need `pg_dump` and `pg_restore`. Run as root and keep the terminal open. Expect a brief service interruption.

```bash
curl -fL https://raw.githubusercontent.com/ShiGuangDe/3x-ui-sg/v3.11.0-sg1/update.sh -o /root/3x-ui-sg-update.sh &&
  bash /root/3x-ui-sg-update.sh sg v3.11.0-sg1
```

The updater verifies the archive, backs up the application and database, and keeps your existing Xray core and geodata. Save the backup path printed at the end. Verify the version, panel login, subscriptions and client connections.

```bash
/usr/local/x-ui/x-ui -v
x-ui status
```

To roll back, restore the application and database together from the same pre-upgrade backup. Changes made after that backup will be lost. See the [upgrade and rollback guide in Chinese](./RELEASE-SG311.md).

For future updates, run `x-ui update`. The default channel tracks the latest stable SG release. Switching to upstream replaces the SG customizations.

## Downloads and source

- [Release assets](https://github.com/ShiGuangDe/3x-ui-sg/releases/tag/v3.11.0-sg1) include Linux builds for amd64, arm64, 386, armv5, armv6, armv7 and s390x, plus [Windows x64](https://github.com/ShiGuangDe/3x-ui-sg/releases/download/v3.11.0-sg1/x-ui-windows-amd64.zip). On Windows, extract the archive and run `x-ui.exe` or `3x-ui.exe`.
- To build this release, check out the [`v3.11.0-sg1` tag](https://github.com/ShiGuangDe/3x-ui-sg/tree/v3.11.0-sg1). Its README predates the stable announcement. The default branch retains the `v3.1.0-sg3` panel source and carries the current install, management and update scripts.

## Previous releases

[`v3.1.0-sg3`](https://github.com/ShiGuangDe/3x-ui-sg/releases/tag/v3.1.0-sg3) · [`v3.1.0-sg2`](https://github.com/ShiGuangDe/3x-ui-sg/releases/tag/v3.1.0-sg2) · [`v3.1.0-sg1`](https://github.com/ShiGuangDe/3x-ui-sg/releases/tag/v3.1.0-sg1) · [Legacy guide](https://github.com/ShiGuangDe/3x-ui-sg/blob/7c685cb1b5971ec602343496193dfbbf4e29c2be/README.md)

SG revision numbers restart with each upstream version. The old interactive version shortcuts and `XUI_VERSION` selector apply only to the legacy installer.

Based on [MHSanaei/3x-ui](https://github.com/MHSanaei/3x-ui) and distributed under [GPL-3.0](./LICENSE). For personal, lawful use. Production use is discouraged.
