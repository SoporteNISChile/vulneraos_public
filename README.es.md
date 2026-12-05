<p align="center"><img src="assets/logo.svg" alt="VulneraOS" width="300"></p>

# VulneraOS

[English](README.md) · [www.vulneraos.com](https://www.vulneraos.com/es/)

VulneraOS encuentra las vulnerabilidades de tu red y tus equipos, gratis. Compara lo que está instalado en cada equipo
con inteligencia pública de vulnerabilidades (NVD, CISA KEV, EPSS, los avisos de cada distribución Linux y las
actualizaciones de Microsoft), te dice qué equipos son vulnerables y qué los corrige, y te avisa por Slack, Microsoft
Teams o Telegram. Conectado a [PatchMon](https://patchmon.net), en el mismo servidor o en otro, también puede aplicar
las actualizaciones por ti.

Este repositorio contiene los **instaladores y la documentación**. El software es de uso gratuito según la
[licencia](LICENSE.txt); su código fuente no se publica.

## Descargar

La última versión siempre está en la [página de Releases](https://github.com/SoporteNISChile/vulneraos_public/releases/latest) — el comando de instalación de abajo siempre la descarga.

| | |
|---|---|
| Consola (Ubuntu 22.04 / 24.04 / 26.04, amd64 o arm64) | `install.sh` + `vulneraos_0.42.7_amd64.deb` (o `_arm64.deb`) |
| Agente Linux | `.deb` (Debian/Ubuntu), `.rpm` (RHEL/Rocky/AlmaLinux), `.apk` (Alpine) |
| Agente Windows | `.msi` (GPO / Intune / SCCM) o `.exe` |
| Verificación | `SHA256SUMS`, `SHA256SUMS.sig`, `vulneraos-release-linux-amd64` |

## Instalar la consola

```bash
cd ~
curl -fLO https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/install.sh
curl -fLO https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/vulneraos_0.42.7_amd64.deb
sudo bash install.sh
```

Luego abre `https://<servidor>/`, inicia sesión como `admin` con la contraseña que muestra el instalador y enrola
agentes desde **Activos → Inventario → Nuevo token de enrolamiento**. Guía completa: [docs/INSTALL.es.md](docs/INSTALL.es.md).

## Guías

- [Instalación](docs/INSTALL.es.md): requisitos, consola, agentes, avisos de antivirus/SmartScreen, verificación de descargas
- [Integración con PatchMon](docs/PATCHMON.es.md): parchado automático
- [Arquitectura y referencia de la consola](https://www.vulneraos.com/es/docs/)
- [Telemetría](https://www.vulneraos.com/es/telemetry/): desactivada salvo que un administrador la acepte; solo un ID de instalación, la versión, la cantidad de agentes y el país

## Verificar una descarga

Cada versión está firmada con la clave de releases de VulneraOS ([`release-public-key.txt`](release-public-key.txt)):

```bash
./vulneraos-release-linux-amd64 verify SHA256SUMS
```

## Fuentes de datos

- **NVD** (NIST): Catálogo CVE y CVSS
- **CISA KEV** (CISA): Explotadas activamente
- **EPSS** (FIRST.org): Probabilidad de explotación
- **OSV.dev** (Google / OpenSSF): Avisos de Ubuntu, Debian, Red Hat, Rocky, Alma, Alpine
- **MSRC** (Microsoft): Actualizaciones de Windows por CVE
- **Nuclei templates** (ProjectDiscovery): Verificación activa
- **SCAP Security Guide** (ComplianceAsCode): Líneas base de cumplimiento

Este producto usa la API del NVD, pero el NVD no lo respalda ni lo certifica. Cada fuente conserva su propia licencia.

## Soporte

- Preguntas y reportes de errores: [formulario de contacto](https://www.vulneraos.com/es/contact/) o [issues de GitHub](https://github.com/SoporteNISChile/vulneraos_public/issues)
- Problemas de seguridad: ver [SECURITY.md](SECURITY.md)
- VulneraOS es gratuito. Si te sirve, puedes [aportar por PayPal](https://www.paypal.com/ncp/payment/WZK93KUZ6MEVG).
