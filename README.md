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

[Español](README.es.md)

Controlled SSH authentication-security research, defensive telemetry and password-policy evaluation in a dedicated local laboratory.

> **ISOLATION FIRST:** Use only disposable, authorized fixtures. This publication focuses on defensive observation, not automated credential discovery, password guessing against services or bypassing authentication protections.

## Project at a glance

| **FIELD** | **DETAILS** |
|:---|:---|
| Environment | BlackArch Linux, dedicated local SSH fixture |
| Tooling | Hydra inventory, OpenSSH, Docker |
| Research focus | Authentication policy, event logging and defensive controls |
| Scope | Loopback-only fixture; no external targets |
| Publication | Documentation and synthetic telemetry; no attack automation |

## 01 / Laboratory architecture

| **MODULE** | **FUNCTION** |
|:---|:---|
| Isolated guest | Separates the research environment from production workloads |
| Disposable SSH service | Provides a local authentication fixture with a test-only account |
| Authentication client | Verifies expected access with known test credentials |
| Audit evidence | Records accepted and rejected authentication events |
| Defensive analysis | Compares policy behavior, expected access and failures |

## 02 / Environment preparation

| **CHECK** | **ACTION** |
|:---|:---|
| Guest isolation | Use a dedicated VM and a recoverable snapshot |
| Packages | Inspect installed tools with `pacman -Q hydra openssh docker` |
| Container support | Check `docker version` and the approved lab image provenance |
| Listener | Verify the dedicated fixture is published only on loopback |
| Credentials | Use disposable accounts unrelated to any real identity |
| Logs | Retain sanitized observations; never publish passwords |

Use an already approved, disposable SSH fixture or prepare a separate VM using the [Arch OpenSSH guide](https://wiki.archlinux.org/title/OpenSSH). Do not alter host SSH configuration, weaken authentication or expose the lab to a LAN. This repository does not distribute a password-guessing command, wordlist or vulnerable container image.

## 03 / Read-only laboratory inventory

Run only in the dedicated laboratory guest:

```bash
pacman -Q hydra openssh docker
systemd-detect-virt
docker ps --format '{{.Names}} {{.Status}} {{.Ports}}'
ss -ltn
```

Check that the intended listener is on loopback, that no unintended published ports exist and that the test fixture is distinct from any host service. Inventory output may reveal internal names or addresses; sanitize before sharing.

## 04 / Authentication defense

| **CONTROL** | **DEFENSIVE PURPOSE** |
|:---|:---|
| PubkeyAuthentication | Supports public-key authentication |
| PasswordAuthentication | Controls whether password authentication is permitted |
| PermitRootLogin | Controls direct root login |
| MaxAuthTries | Bounds attempts within one connection |
| MaxStartups | Bounds concurrent unauthenticated connections |
| LogLevel | Controls logging detail |
| LoginGraceTime | Limits the time allowed to authenticate |

These controls have different purposes. MaxAuthTries is not a global per-account rate limit, and MaxStartups is not a password policy. Evaluate changes only in an authorized fixture, preserve working access, and retain a recovery path. See the [OpenSSH server manual](https://man.archlinux.org/man/sshd_config.5.en).

## 05 / Defensive evidence exercise

Review the [synthetic authentication sample](examples/auth-events.csv). It contains no real credentials, addresses or user identities.

| **PHASE** | **OBSERVATION** |
|:---|:---|
| Baseline | Expected authentication accepted |
| Policy check | Expected rejection recorded |
| Correlation | Compare outcomes with local service logs and policy |
| Recovery | Confirm legitimate access remains available |
| Interpretation | A failed login alone does not establish malicious intent |

Record timestamps, policy version and expected behavior. Do not infer a discovered password, successful intrusion or effective rate limit solely from a failure event.

## 06 / Research checkpoint

| **ITEM** | **RECORDED STATUS** |
|:---|:---|
| Local SSH laboratory | Previously reported operational |
| Manual authentication | Previously reported successful |
| Failed authentication logging | Previously reported observed |
| Automated credential discovery | No verified result available |
| New reproduction | Not performed for this publication |

These are historical project notes, not fresh test evidence. The CSV is explicitly synthetic and is not a recovered production or laboratory log.

## 07 / Troubleshooting and preservation

| **ISSUE** | **RESPONSE** |
|:---|:---|
| Port conflict | Inspect listeners; do not terminate unrelated services |
| Unexpected interface exposure | Stop using the fixture and review isolation |
| Unexpected authentication result | Review effective policy and authorized test-account state |
| Missing logs | Review the fixture's logging configuration |
| Resource pressure | Pause testing and assess VM health |
| Lost access | Recover through the snapshot or approved local console |

## References and independence

[OpenSSH server configuration](https://man.archlinux.org/man/sshd_config.5.en) · [ArchWiki OpenSSH](https://wiki.archlinux.org/title/OpenSSH) · [Docker port publishing](https://docs.docker.com/engine/network/port-publishing/) · [Security](SECURITY.md) · [Changelog](CHANGELOG.md)

Independent educational documentation; not affiliated with BlackArch, Arch Linux, OpenSSH or Hydra.

**BLACKARCH OPS | Observe. Authenticate. Verify. Preserve.**

[BLACKARCH OPS profile](https://github.com/Sylviomanuel-netizen) · [VM Hardening Guide](https://github.com/Sylviomanuel-netizen/BlackArch-VM-Hardening-Guide) · [Traffic Ops](https://github.com/Sylviomanuel-netizen/BlackArch-OPS-Traffic-Ops) · [Slow HTTP Defense](https://github.com/Sylviomanuel-netizen/BlackArch-OPS-Slow-HTTP-Defense) · [Versión en español](README.es.md)
