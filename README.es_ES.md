# 3x-ui SG

[![SG v3.11.0-sg1](https://img.shields.io/badge/SG-v3.11.0--sg1-168754)](https://github.com/ShiGuangDe/3x-ui-sg/releases/tag/v3.11.0-sg1) [![GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)](./LICENSE)

[简体中文](./README.md) · [English](./PINNED-MIRROR.md) · [Español](./README.es_ES.md) · [Русский](./README.ru_RU.md) · [العربية](./README.ar_EG.md) · [فارسی](./README.fa_IR.md)

**3x-ui SG** es un panel web para gestionar servidores Xray, clientes, rutas y suscripciones. La versión estable [v3.11.0-sg1](https://github.com/ShiGuangDe/3x-ui-sg/releases/tag/v3.11.0-sg1) se basa en [3x-ui v3.11.0](https://github.com/MHSanaei/3x-ui/releases/tag/v3.11.0). SG elimina los anuncios de la página de inicio de sesión y del panel de estado, y añade un acceso directo a la configuración avanzada en la barra lateral.

[Descargas](https://github.com/ShiGuangDe/3x-ui-sg/releases/tag/v3.11.0-sg1) · [SHA256SUMS](https://github.com/ShiGuangDe/3x-ui-sg/releases/download/v3.11.0-sg1/SHA256SUMS) · [Código fuente](https://github.com/ShiGuangDe/3x-ui-sg/tree/v3.11.0-sg1) · [Guía de actualización y restauración en chino](./RELEASE-SG311.md)

> [!IMPORTANT]
> Este proyecto es solo para uso personal y comunicación, por favor no lo use para fines ilegales, por favor no lo use en un entorno de producción.

## Instalación en un servidor Linux nuevo

Ejecuta el siguiente comando como `root`. El instalador permite elegir entre SQLite y PostgreSQL. Guarda la URL completa y las credenciales de acceso.

```bash
curl -fL https://raw.githubusercontent.com/ShiGuangDe/3x-ui-sg/v3.11.0-sg1/install.sh -o /root/3x-ui-sg-install.sh &&
  bash /root/3x-ui-sg-install.sh v3.11.0-sg1
```

## Actualización de una instalación SG en Linux

Si ya instalaste el último paquete de la fase de pruebas y coincide con el de la versión estable, no necesitas reinstalarlo. En versiones anteriores con systemd u OpenRC, haz una copia de la base de datos, los certificados externos y la configuración personalizada. Para PostgreSQL necesitas `pg_dump` y `pg_restore`. Ejecuta el comando como `root` y mantén abierta la sesión.

```bash
curl -fL https://raw.githubusercontent.com/ShiGuangDe/3x-ui-sg/v3.11.0-sg1/update.sh -o /root/3x-ui-sg-update.sh &&
  bash /root/3x-ui-sg-update.sh sg v3.11.0-sg1
```

El proceso conserva el núcleo Xray instalado. Guarda la ruta de la copia de seguridad. Para volver a la versión anterior, restaura el programa y la base de datos de la misma copia.

## Un Agradecimiento Especial a

- [alireza0](https://github.com/alireza0/)

## Reconocimientos

- [Iran v2ray rules](https://github.com/chocolate4u/Iran-v2ray-rules) (Licencia: **GPL-3.0**): _Reglas de enrutamiento mejoradas para v2ray/xray y v2ray/xray-clients con dominios iraníes incorporados y un enfoque en seguridad y bloqueo de anuncios._
- [Russia v2ray rules](https://github.com/runetfreedom/russia-v2ray-rules-dat) (Licencia: **GPL-3.0**): _Este repositorio contiene reglas de enrutamiento V2Ray actualizadas automáticamente basadas en datos de dominios y direcciones bloqueadas en Rusia._

## Herramientas de la Comunidad

Herramientas e integraciones construidas por la comunidad alrededor de 3x-ui.

- [terraform-provider-3x-ui](https://github.com/batonogov/terraform-provider-threexui) (Licencia: **MIT**): _Gestiona inbounds, clientes, configuración del panel y configuración de Xray como código con Terraform / OpenTofu._

## Apoyar el proyecto original MHSanaei/3x-ui

**Si este proyecto te es útil, puedes darle una**:star2:

<a href="https://www.buymeacoffee.com/MHSanaei" target="_blank">
<img src="./media/default-yellow.png" alt="Buy Me A Coffee" style="height: 70px !important;width: 277px !important;" >
</a>

<br>
<a href="https://nowpayments.io/donation/hsanaei" target="_blank" rel="noreferrer noopener">
   <img src="./media/donation-button-black.svg" alt="Crypto donation button by NOWPayments">
</a>

## Historial de estrellas del proyecto original

[![Stargazers over time](https://starchart.cc/MHSanaei/3x-ui.svg?variant=adaptive)](https://starchart.cc/MHSanaei/3x-ui)
