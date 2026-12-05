# Instalación

[English](INSTALL.md) · [www.vulneraos.com](https://www.vulneraos.com/es/)

VulneraOS tiene dos partes: la **consola** (un servidor Ubuntu, con su propia base de datos PostgreSQL e interfaz web) y los
**agentes** (uno por cada host que quieras evaluar con precisión). La consola también puede escanear hosts por la red sin agente.

## Requisitos

| | Consola | Agente Linux | Agente Windows |
|---|---|---|---|
| Sistema operativo | Ubuntu 22.04, 24.04 o 26.04 LTS | Ubuntu, Debian, RHEL, Rocky Linux, AlmaLinux, Alpine | Windows 10/11, Windows Server 2016 o posterior |
| Arquitectura | amd64 o arm64 | amd64 o arm64 | x64 o ARM64 |
| Recursos | 2 vCPU, 4 GB de RAM, 20 GB de disco (más para redes grandes) | unos pocos MB de RAM, corre sin privilegios | unos pocos MB de RAM |
| Red | HTTPS 443/tcp para los usuarios, 8443/tcp para los agentes; HTTPS saliente para los datos de vulnerabilidades | 8443/tcp saliente solo hacia la consola | 8443/tcp saliente solo hacia la consola |

Los agentes nunca abren un puerto en escucha: se conectan hacia la consola con TLS mutuo.

## Descargas

Versión actual: **0.42.7**. Cada archivo aparece en `SHA256SUMS`, firmado con la llave de publicación de VulneraOS
(ver [Verificar las descargas](#verificar-las-descargas)). Todas las versiones: [GitHub](https://github.com/SoporteNISChile/vulneraos_public/releases).

| Archivo | Para |
|---|---|
| [`install.sh`](https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/install.sh) | Instalador de la consola (Ubuntu) |
| [`vulneraos_0.42.7_amd64.deb`](https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/vulneraos_0.42.7_amd64.deb) · [`arm64`](https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/vulneraos_0.42.7_arm64.deb) | Paquete de la consola |
| [`vulneraos-agent_0.42.7_amd64.deb`](https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/vulneraos-agent_0.42.7_amd64.deb) · [`arm64`](https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/vulneraos-agent_0.42.7_arm64.deb) | Agente Linux, Debian/Ubuntu |
| [`vulneraos-agent_0.42.7_amd64.rpm`](https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/vulneraos-agent_0.42.7_amd64.rpm) · [`arm64`](https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/vulneraos-agent_0.42.7_arm64.rpm) | Agente Linux, RHEL/Rocky/AlmaLinux |
| [`vulneraos-agent_0.42.7_amd64.apk`](https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/vulneraos-agent_0.42.7_amd64.apk) · [`arm64`](https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/vulneraos-agent_0.42.7_arm64.apk) | Agente Linux, Alpine |
| [`vulneraos-agent_0.42.7_amd64.msi`](https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/vulneraos-agent_0.42.7_amd64.msi) | Agente Windows, MSI para GPO / Intune / SCCM |
| [`vulneraos-agent_0.42.7_amd64.exe`](https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/vulneraos-agent_0.42.7_amd64.exe) · [`arm64`](https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/vulneraos-agent_0.42.7_arm64.exe) | Agente Windows, ejecutable |
| [`SHA256SUMS`](https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/SHA256SUMS) · [`SHA256SUMS.sig`](https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/SHA256SUMS.sig) · [`vulneraos-release-linux-amd64`](https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/vulneraos-release-linux-amd64) | Sumas de verificación, firma y herramienta de verificación |

No necesitas descargar los agentes a mano: la consola los entrega y te da un comando de instalación listo para usar
(ver [Instalar los agentes](#instalar-los-agentes)). Los paquetes de arriba son para despliegues sin conexión o gestionados.

## Instalar la consola

En un servidor Ubuntu recién instalado, como un usuario con `sudo`, un solo comando fijo instala siempre la última versión:

```bash
curl -fsSL https://github.com/SoporteNISChile/vulneraos_public/releases/latest/download/install.sh | sudo bash
```

¿Prefieres revisar el script antes de ejecutarlo? Descárgalo junto con el paquete y córrelo a mano:

```bash
cd ~
curl -fLO https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/install.sh
curl -fLO https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/vulneraos_0.42.7_amd64.deb   # o _arm64.deb
sudo bash install.sh
```

El instalador:

1. comprueba la versión de Ubuntu y la arquitectura;
2. instala PostgreSQL desde Ubuntu y crea la base de datos con un rol dedicado, que no es superusuario (seguridad a nivel de fila en cada tabla);
3. instala el paquete: el servicio `vulneraos`, su configuración en `/etc/vulneraos/` y sus datos en `/var/lib/vulneraos/`;
4. aplica las migraciones de la base de datos e inicia el servicio;
5. abre 443/tcp y 8443/tcp en UFW si UFW está activo;
6. muestra la dirección de la consola y la **contraseña inicial de `admin`, que se muestra una sola vez**.

Abre `https://<server-address>/` (al principio el certificado es autofirmado; instala el tuyo en
*Configuración → Seguridad*). Inicia sesión como `admin`: la consola te pide configurar un **segundo factor** (app de autenticación o passkey)
y muestra diez códigos de recuperación. Luego:

1. **Espera los datos de vulnerabilidades.** La primera sincronización (NVD, CISA KEV, EPSS, avisos de las distribuciones, Microsoft)
   descarga todo el historial de CVE, por lo que es la más lenta con diferencia: considera **unos 30 minutos** la primera vez
   sin una API key de NVD (las siguientes son incrementales y rápidas). Hasta que termine, los escaneos no encontrarán nada.
   El avance se ve en *Vulnerabilidades → Inteligencia de vulnerabilidades*, donde también puedes agregar una API key de NVD
   gratuita para acelerarla.
2. **Define el alcance de escaneo autorizado** en `/etc/vulneraos/config.yaml` (`scan.allowed_ranges`) y reinicia el servicio:
   `sudo systemctl restart vulneraos`. La consola solo escanea direcciones dentro de ese alcance.
3. **Crea usuarios** en *Configuración → Usuarios* y, si hace falta, roles personalizados en *Configuración → Roles*.

### Actualización

El mismo comando fijo instala la versión más nueva sobre una instalación existente — siempre apunta a la última versión:

```bash
curl -fsSL https://github.com/SoporteNISChile/vulneraos_public/releases/latest/download/install.sh | sudo bash
```

O, con un paquete específico que hayas descargado:

```bash
cd ~
curl -fLO https://github.com/SoporteNISChile/vulneraos_public/releases/download/v0.42.7/vulneraos_0.42.7_amd64.deb
sudo apt install ./vulneraos_0.42.7_amd64.deb
```

Antes de reiniciar, el paquete escribe un respaldo de la base de datos en `/var/lib/vulneraos/backups/`. Los CVE ya descargados
se conservan, y los agentes siguen funcionando y se actualizan solos desde la consola.

### Respaldo

- Base de datos: `sudo -u postgres pg_dump -Fc vulneraos > vulneraos.dump`
- Archivos: `/etc/vulneraos/` y `/var/lib/vulneraos/` (contiene la CA de los agentes y `secrets/master.key`; sin la llave maestra
  no se pueden descifrar las credenciales guardadas).

## Instalar los agentes

Los agentes dan una evaluación exacta: leen los paquetes instalados y los comparan con los avisos de la propia distribución
del host, de modo que las correcciones de seguridad que el fabricante aplicó por backport no se reportan como vulnerabilidades.

En la consola abre **Activos → Inventario → Nuevo token de enrolamiento**. Elige cuántos hosts pueden usar el token y por cuánto tiempo.
La consola muestra entonces los comandos de abajo con la dirección de tu consola, el token y el pin de la llave de la consola ya completados.

### Linux

Ejecuta en el host, como root, a través de una sesión SSH:

```bash
curl -fsSk --pinnedpubkey 'sha256//<pin>' https://<console>/agent/install.sh | sudo bash -s -- --token <token>
```

El script descarga el agente desde tu consola (verificando la llave de la consola, no una CA pública), instala el paquete
para la distribución, enrola el host e inicia el servicio `vulneraos-agent`. El agente corre como un usuario sin privilegios; un pequeño
ayudante root solo se ejecuta cuando la consola pide una actualización del agente o una tarea de cumplimiento.

Con el paquete ya instalado (por ejemplo desde las descargas de arriba, o desde tu propio repositorio):

```bash
sudo apt install ./vulneraos-agent_0.42.7_amd64.deb        # Debian/Ubuntu
sudo dnf install ./vulneraos-agent_0.42.7_amd64.rpm        # RHEL/Rocky/AlmaLinux
sudo apk add --allow-untrusted ./vulneraos-agent_0.42.7_amd64.apk   # Alpine
sudo vulneraos-agent enroll -server <console>:8443 -token <token> -pin 'sha256//<pin>'
```

### Windows

En PowerShell **como administrador**, pega el comando que muestra la consola. Descarga `install.ps1` desde tu consola,
comprueba su SHA-256 e instala el agente como servicio de Windows, además de un ícono de estado en el área de notificación para cada usuario.

Para un despliegue masivo usa el MSI en modo silencioso (script de inicio de GPO, Intune, SCCM):

```powershell
msiexec /i vulneraos-agent_0.42.7_amd64.msi SERVER=<console>:443 PIN=sha256//<pin> TOKEN=<token> /qn
```

Las actualizaciones conservan el enrolamiento: `SERVER`, `PIN` y `TOKEN` solo se necesitan la primera vez.

> El agente de Windows aún no está firmado con Authenticode. SmartScreen puede advertir sobre un editor desconocido cuando el archivo
> se descarga con un navegador; el comando de PowerShell y el MSI no se ven afectados. Verifica el archivo con `SHA256SUMS`, y revisa
> [Avisos de antivirus, antimalware y SmartScreen](#avisos-de-antivirus-antimalware-y-smartscreen) si un producto de seguridad lo bloquea.

### Comprobar un agente

El host aparece en **Activos → Inventario** en menos de un minuto, con su primer inventario. En el host:

```bash
sudo vulneraos-agent status     # Linux
```

En Windows el ícono de estado está verde cuando el agente está conectado y no hay nada pendiente, ámbar o rojo cuando quedan
vulnerabilidades con corrección, y gris cuando no se puede contactar a la consola.

## Avisos de antivirus, antimalware y SmartScreen

Algunos productos de seguridad marcan o bloquean el agente de VulneraOS aunque no es malicioso. El agente es un programa
nuevo que **aún no está firmado digitalmente**, instala un servicio, lee el software instalado y los puertos en escucha,
y se actualiza solo: comportamientos que los motores de reputación y heurística miran con desconfianza hasta que un
archivo es ampliamente conocido. Los escaneos de red de la consola también pueden generar alertas en un IDS/IPS o EDR,
como cualquier escáner de vulnerabilidades.

**Antes de permitir nada, comprueba que el archivo es auténtico.** Descárgalo solo desde los
[releases de GitHub](https://github.com/SoporteNISChile/vulneraos_public/releases) o desde tu propia consola, y [verifícalo](#verificar-las-descargas) contra el
`SHA256SUMS` firmado. Si la firma o la suma no coinciden, no lo permitas: bórralo y avísanos por el
[formulario de contacto](https://www.vulneraos.com/es/contact/).

Permite solo lo necesario: el archivo o la carpeta exactos que se indican abajo, nunca un disco completo, y nunca
desactivando la protección.

### SmartScreen de Windows

Cuando el `.exe` o el `.msi` se descarga con un navegador, SmartScreen puede mostrar "Windows protegió su PC":

- elige **Más información → Ejecutar de todas formas**; o
- antes de ejecutarlo, clic derecho sobre el archivo → **Propiedades** → marca **Desbloquear** → **Aceptar**; o, en
  PowerShell, `Unblock-File .\vulneraos-agent_0.42.7_amd64.msi`.

El comando de instalación de PowerShell y la instalación silenciosa del MSI (GPO, Intune, SCCM) no activan SmartScreen.
En un dominio, agregar la dirección de la consola a la zona *Intranet local* por GPO también evita el aviso.

### Microsoft Defender

Si Defender puso el agente en cuarentena:

1. Abre **Seguridad de Windows → Protección antivirus y contra amenazas → Historial de protección**.
2. Selecciona el elemento de VulneraOS, comprueba que la ruta sea
   `C:\Program Files\VulneraOS Agent\vulneraos-agent.exe` y elige **Acciones → Permitir en el dispositivo** (o
   **Restaurar**).

Para que no vuelva a ocurrir, excluye solo el proceso del agente, en PowerShell como administrador:

```powershell
Add-MpPreference -ExclusionProcess "C:\Program Files\VulneraOS Agent\vulneraos-agent.exe"
```

Para muchos equipos, define la misma exclusión de forma central (directiva de grupo *Antivirus de Microsoft Defender →
Exclusiones*, o una directiva de antivirus de Intune). La carpeta `C:\Program Files\VulneraOS Agent\` solo la pueden
modificar los administradores.

### Otros antivirus y EDR

En la consola de administración de tu producto, permite el agente por su **hash SHA-256** (de `SHA256SUMS`), que es más
seguro que una ruta: un archivo modificado deja de coincidir. El hash cambia en cada versión, así que actualiza la regla
cuando los agentes se actualicen, o permite la ruta `C:\Program Files\VulneraOS Agent\vulneraos-agent.exe` (Windows) o
`/usr/bin/vulneraos-agent` (Linux) si tu producto solo admite reglas por ruta.

### Reportar un falso positivo

Reportar la detección ayuda a todos los usuarios: envía el archivo a
[Microsoft](https://www.microsoft.com/es-es/wdsi/filesubmission) o al formulario de falsos positivos de tu proveedor, y
avísanos por el [formulario de contacto](https://www.vulneraos.com/es/contact/) para darle seguimiento. La firma Authenticode del
agente de Windows está planificada y eliminará la mayoría de estos avisos.

### Escaneos de red e IDS/IPS

Los escaneos de red sondean puertos y servicios, y en los niveles L2–L3 envían cargas de prueba. Los sistemas de
detección de intrusos los notarán. Avisa a tu equipo de seguridad antes de escanear y, si están de acuerdo, marca la
dirección de la consola como escáner autorizado en el IDS/IPS para que las alertas reales no queden ocultas. Los
escaneos con agente no envían tráfico a los hosts.

## Verificar las descargas

Cada versión incluye `SHA256SUMS` y su firma Ed25519 `SHA256SUMS.sig`. La llave pública de publicación es:

```
PsIFQipJeEAv1Ek+pO+xWJ6gnvsZzOIMEWuJv0boVc0=
```

Con la herramienta de verificación junto a los archivos descargados:

```bash
chmod +x vulneraos-release-linux-amd64
./vulneraos-release-linux-amd64 verify SHA256SUMS
```

Comprueba la firma y cada archivo de la lista que esté presente. Sin la herramienta, `sha256sum -c --ignore-missing SHA256SUMS` solo
comprueba la integridad. Las actualizaciones automáticas de los agentes se verifican automáticamente con la misma llave.

## Conectar PatchMon

VulneraOS encuentra lo que es vulnerable; [PatchMon](https://patchmon.net) aplica las actualizaciones. Con la integración habilitada, la
consola puede pedir a PatchMon que parche un host vulnerable, a mano o automáticamente después de cada escaneo. PatchMon puede correr en el
mismo servidor que VulneraOS o en otro. Ver la [guía de integración con PatchMon](PATCHMON.es.md).
