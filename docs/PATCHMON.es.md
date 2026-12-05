# Integración con PatchMon

[English](PATCHMON.md) · [www.vulneraos.com](https://www.vulneraos.com/es/)

VulneraOS detecta qué hosts son vulnerables y qué paquetes los corrigen. [PatchMon](https://patchmon.net) es una plataforma de
gestión de parches de código abierto, con su propio agente que instala las actualizaciones. Juntos, la consola puede parchar un host vulnerable
desde la misma pantalla donde muestra el problema y luego verificar que las vulnerabilidades desaparecieron.

PatchMon es un producto aparte, con su propia instalación. Puede correr **en el mismo servidor que VulneraOS o en otro**;
VulneraOS solo necesita llegar a su URL.

## Cómo funciona

1. Un escaneo (o el inventario de un agente) muestra un host como **Vulnerable** o en **Advertencia**: tiene vulnerabilidades con corrección disponible.
2. Presionas **Parchar ahora** (o termina un escaneo con el parchado automático habilitado).
3. Si el último análisis del host tiene más de 24 horas, VulneraOS primero pide a su agente un inventario nuevo, para nunca
   parchar sobre resultados desactualizados. El parche se envía solo si el host sigue vulnerable.
4. VulneraOS pide a PatchMon que actualice ese host: solo los paquetes vulnerables, o todas las actualizaciones pendientes, según elijas.
5. El agente de PatchMon instala las actualizaciones. VulneraOS sigue la ejecución (en cola, esperando aprobación, parchando, parchado, falló)
   y si se requiere un reinicio.
6. VulneraOS ejecuta un **escaneo de verificación** e informa si cada vulnerabilidad parchada está corregida, corregida solo después de un
   reinicio, o sigue presente.

Un host se puede parchar solo cuando ejecuta **ambos agentes**: el agente de VulneraOS (activo) y el agente de PatchMon.

## Requisitos

- PatchMon **2.x** con el módulo de parchado, accesible desde la consola de VulneraOS (se recomienda HTTPS).
- El agente de PatchMon instalado en los hosts que quieres parchar.
- El agente de VulneraOS instalado en esos mismos hosts (ver [Instalación](INSTALL.es.md#instalar-los-agentes)).
- En VulneraOS, un usuario con el permiso **Configuración del sistema** para configurar la integración y el permiso **Parchar** para
  parchar.

## Preparar PatchMon

1. **Token API** (se usa para listar hosts): en PatchMon abre *Settings → Integrations* y crea un token de tipo **API** con el
   alcance `host:get`. Copia la clave y el secreto.
2. **Usuario de servicio** (se usa para enviar instrucciones de parche): crea un usuario de PatchMon con el permiso **manage patching** y
   **sin MFA**. Úsalo solo para VulneraOS.
3. Decide cuánta cautela quieres al principio: PatchMon puede dejar las ejecuciones **pendientes de aprobación**, y cada host puede tener una
   ventana de política de parches.

## Configurar VulneraOS

En la consola abre **Configuración → Integraciones → PatchMon**:

| Opción | Qué hace |
|---|---|
| Habilitar integración con PatchMon | Activa la integración. |
| URL de PatchMon | Dirección de PatchMon, por ejemplo `https://patchmon.example.local`. Con HTTP sin cifrar se muestra una advertencia: las credenciales viajarían sin cifrar. |
| Clave / secreto del token API | El token con alcance `host:get`. |
| Usuario de servicio / contraseña | El usuario con "manage patching". |
| Parchar automáticamente al terminar cada escaneo | Envía instrucciones de parche para cada host vulnerable cuando termina un escaneo. |
| Qué parchar | Solo los paquetes vulnerables, o todas las actualizaciones pendientes. |
| Severidad mínima | Ignora los hosts cuyas vulnerabilidades están todas por debajo de esta severidad. |
| No reenviar a un host antes de (horas) | Evita ejecuciones repetidas en el mismo host. |
| Ejecutar de inmediato | Ignora la ventana de la política de parches del host en PatchMon. |
| Crear la ejecución pendiente de aprobación en PatchMon | Alguien debe aprobar cada ejecución en PatchMon antes de que comience. |

Presiona **Probar conexión**: muestra cuántos hosts tiene PatchMon y comprueba el usuario de servicio. Los secretos se guardan cifrados.

> Parchar modifica sistemas productivos y puede reiniciar servicios. Empieza con aprobación o con la ventana de la política del host hasta
> confiar en el flujo.

## Vínculos de hosts

Cada agente de VulneraOS se vincula una vez a un host de PatchMon, mediante el ID de host propio de PatchMon. Desde entonces solo este vínculo decide
qué máquina se parchea, nunca una suposición por dirección IP o nombre. Los agentes se vinculan automáticamente cuando su hostname coincide
con exactamente un host de PatchMon. En **Configuración → Integraciones → Vínculos de hosts** puedes ver cada vínculo y definir o cambiar uno a mano
(por ejemplo cuando dos máquinas comparten un nombre).

## Dónde puedes parchar

- **Activos → Inventario**: por host (**Parchar ahora** o **Reanalizar y parchar**), los hosts seleccionados, o todos los hosts vulnerables
  a la vista. El filtro **VulneraOS + PatchMon** muestra los hosts que se pueden parchar.
- La página de un host: panel de parchado con las últimas ejecuciones, el estado de reinicio y el resultado de la verificación.
- La pestaña **Hosts** de un escaneo: **Parchar todos los hosts**.
- Automáticamente: la opción **Parchar automáticamente con PatchMon al terminar el escaneo** de un escaneo o una programación, o la opción
  global de arriba.

Cuando un host no se puede parchar, la consola dice por qué: integración deshabilitada, sin escanear, sin agente activo, no registrado en
PatchMon, sin paquetes vulnerables con corrección, PatchMon inaccesible, coincidencia ambigua, o aún sin vincular.

## Notificaciones

Agrega el evento **Parche enviado a PatchMon** a un canal de Slack, Microsoft Teams o Telegram (*Configuración → Notificaciones*) para
recibir un aviso cada vez que VulneraOS pide a PatchMon parchar un host, automáticamente o a mano, y cuando una solicitud falla.
