![BLACKARCH OPS | Hydra Lab](<BlackArch Ops_ Hydra Lab Banner.png>)

<h1 align="center">BlackArch OPS | Hydra Lab</h1>
<p align="center"><strong>BLACKARCH OPS | Research &amp; Investigation</strong></p>

<p align="center">
  <img alt="BlackArch" src="https://img.shields.io/badge/BlackArch-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=archlinux">
  <img alt="Arch Linux" src="https://img.shields.io/badge/Arch_Linux-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=archlinux">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=docker">
  <img alt="OpenSSH" src="https://img.shields.io/badge/OpenSSH-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48Y2lyY2xlIGN4PSI3IiBjeT0iOCIgcj0iNSIvPjxwYXRoIGQ9Im0xMSAxMiA5IDltLTUtNSAzLTNtMCA2IDMtMyIvPjwvc3ZnPg%3D%3D">
  <img alt="Defensive Lab" src="https://img.shields.io/badge/Defensive_Lab-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNOSAzaDZtLTUgMHY3TDQgMTlhMSAxIDAgMCAwIDEgMmgxNGExIDEgMCAwIDAgMS0ybC02LTlWM003IDE1aDEwIi8%2BPC9zdmc%2B">
</p>

[English](README.md)

Investigación controlada de autenticación SSH, telemetría defensiva y evaluación de políticas de contraseñas en un laboratorio local.

> **AISLAMIENTO PRIMERO:** Utiliza servicios desechables y autorizados. Esta publicación se centra en observación defensiva, no en descubrimiento automatizado de credenciales ni evasión de protecciones.

## Resumen del proyecto

| **CAMPO** | **DETALLES** |
|:---|:---|
| Entorno | BlackArch Linux y servicio SSH local dedicado |
| Herramientas | Inventario de Hydra, OpenSSH y Docker |
| Investigación | Políticas de autenticación, registros y controles defensivos |
| Alcance | Solo loopback, sin objetivos externos |
| Publicación | Documentación y telemetría sintética, sin automatización de ataques |

## 01 / Arquitectura

| **MÓDULO** | **FUNCIÓN** |
|:---|:---|
| VM aislada | Separa investigación de sistemas de producción |
| Servicio SSH desechable | Ofrece un servicio local y una cuenta exclusiva de pruebas |
| Cliente | Comprueba acceso esperado con credenciales conocidas |
| Evidencia | Registra autenticaciones aceptadas y rechazadas |
| Análisis | Compara políticas, acceso esperado y fallos |

## 02 / Preparación

| **COMPROBACIÓN** | **ACCIÓN** |
|:---|:---|
| Aislamiento | VM dedicada y snapshot recuperable |
| Paquetes | `pacman -Q hydra openssh docker` |
| Contenedores | `docker version` y procedencia de la imagen autorizada |
| Puerto | Verificar que el servicio dedicado solo se publica en loopback |
| Credenciales | Cuentas desechables sin relación con identidades reales |
| Registros | Conservar observaciones saneadas; no publicar contraseñas |

Usa un servicio SSH desechable previamente autorizado o prepara una VM separada siguiendo la [guía OpenSSH de Arch](https://wiki.archlinux.org/title/OpenSSH). No cambies SSH del anfitrión, debilites la autenticación ni expongas el laboratorio a la LAN. No se distribuyen comandos de adivinación de contraseñas, diccionarios ni imágenes vulnerables.

## 03 / Inventario de solo lectura

Ejecutar únicamente en la VM dedicada:

```bash
pacman -Q hydra openssh docker
systemd-detect-virt
docker ps --format '{{.Names}} {{.Status}} {{.Ports}}'
ss -ltn
```

Comprueba que el servicio previsto escucha solo en loopback, que no existan puertos publicados inesperados y que el servicio sea independiente del anfitrión. Sanea nombres y direcciones antes de compartir resultados.

## 04 / Defensa de autenticación

| **CONTROL** | **PROPÓSITO** |
|:---|:---|
| PubkeyAuthentication | Permite autenticación por clave pública |
| PasswordAuthentication | Controla autenticación por contraseña |
| PermitRootLogin | Controla acceso directo de root |
| MaxAuthTries | Limita intentos por conexión |
| MaxStartups | Limita conexiones simultáneas no autenticadas |
| LogLevel | Controla detalle de registros |
| LoginGraceTime | Limita tiempo de autenticación |

MaxAuthTries no es un límite global por cuenta y MaxStartups no es una política de contraseñas. Evalúa cambios solo en el laboratorio autorizado, conserva acceso y recuperación. Consulta el [manual de OpenSSH](https://man.archlinux.org/man/sshd_config.5.en).

## 05 / Ejercicio defensivo

Revisa la [muestra sintética](examples/auth-events.csv), sin credenciales, direcciones ni identidades reales.

| **FASE** | **OBSERVACIÓN** |
|:---|:---|
| Línea base | Autenticación esperada aceptada |
| Política | Rechazo esperado registrado |
| Correlación | Comparar resultados, registros y política |
| Recuperación | Confirmar acceso legítimo |
| Interpretación | Un fallo no demuestra intención maliciosa |

Registra tiempo, versión de política y comportamiento esperado. No infieras descubrimiento de contraseñas, intrusión ni limitación efectiva a partir de un fallo aislado.

## 06 / Estado de investigación

| **ELEMENTO** | **ESTADO REGISTRADO** |
|:---|:---|
| Laboratorio local SSH | Funcionamiento reportado previamente |
| Autenticación manual | Éxito reportado previamente |
| Registro de fallos | Observado según notas anteriores |
| Descubrimiento automatizado | Sin resultado verificado |
| Nueva reproducción | No realizada para esta publicación |

Son notas históricas, no pruebas nuevas. El CSV es sintético, no un registro recuperado.

## 07 / Diagnóstico y preservación

| **PROBLEMA** | **RESPUESTA** |
|:---|:---|
| Conflicto de puerto | Revisar servicios; no terminar procesos ajenos |
| Exposición inesperada | Detener el uso y revisar aislamiento |
| Resultado inesperado | Revisar política y cuenta de prueba autorizada |
| Registros ausentes | Revisar configuración de registros |
| Presión de recursos | Pausar y evaluar VM |
| Pérdida de acceso | Recuperar mediante snapshot o consola autorizada |

## Referencias e independencia

[Configuración OpenSSH](https://man.archlinux.org/man/sshd_config.5.en) · [ArchWiki](https://wiki.archlinux.org/title/OpenSSH) · [Puertos Docker](https://docs.docker.com/engine/network/port-publishing/) · [Seguridad](SECURITY.md) · [Cambios](CHANGELOG.md)

Documentación educativa independiente, sin afiliación a BlackArch, Arch Linux, OpenSSH ni Hydra.

**BLACKARCH OPS | Observar. Autenticar. Verificar. Preservar.**

[BLACKARCH OPS profile](https://github.com/Sylviomanuel-netizen) · [VM Hardening Guide](https://github.com/Sylviomanuel-netizen/BlackArch-VM-Hardening-Guide) · [Traffic Ops](https://github.com/Sylviomanuel-netizen/BlackArch-OPS-Traffic-Ops) · [Slow HTTP Defense](https://github.com/Sylviomanuel-netizen/BlackArch-OPS-Slow-HTTP-Defense) · [English version](README.md)
