# Entrega 1 · Funciones de los servicios de Windows Server

> Estado: **tarea 2 completada** · Última actualización: 2026-11-30
> Esta tarea es de análisis: no modifica el servidor.

Documento de la **tarea 2** de la Entrega 1: explicar las funciones de AD DS, DNS, DHCP, GPO, SMB, Hyper-V, Windows LAPS, administración remota, copias de seguridad y monitorización, aplicadas a la empresa del proyecto. Sigue el guion obligatorio de seis apartados.

---

## 1. Necesidad de la empresa y resultado esperado

La empresa tiene **una única sede en Alcoi** con cinco departamentos: Dirección, Administración, Comercial, Producción y SAT. Su Windows Server está encendido, pero no gestiona identidades, equipos ni recursos. La gerencia necesita:

- que cada empleado tenga **una cuenta única** y entre en su ordenador con ella;
- que los equipos se **configuren desde un solo punto**, sin ir máquina por máquina;
- que cada departamento acceda **solo a sus archivos**;
- que el sistema **no dependa de un único servidor** y se pueda **recuperar** si algo falla;
- que se pueda **vigilar** que todo funciona.

**Resultado esperado:** entender qué hace cada servicio, qué aporta a esta empresa en concreto, cómo se relacionan entre sí y en qué entrega del proyecto se utiliza cada uno.

---

## 2. Explicación técnica, requisitos y alternativas

### 2.1 Vista general

| Servicio | Qué hace, dicho sencillo | Qué aporta a la empresa de Alcoi | Dónde se usa en el proyecto |
|---|---|---|---|
| **AD DS** | Guarda la lista central de usuarios, equipos, grupos y permisos | Una cuenta por empleado y control central | Entrega 2 (se instala) |
| **DNS** | Traduce nombres a direcciones IP | Los equipos encuentran los servidores y el dominio | Entrega 2 (se instala con AD DS) |
| **DHCP** | Reparte direcciones IP automáticamente | Los ordenadores se conectan sin configurar la red a mano | Solo se explica |
| **GPO** | Aplica reglas a muchos equipos a la vez | Configuración y seguridad uniformes | Entrega 3 (tres GPO) |
| **SMB** | Comparte carpetas por la red | Carpetas por departamento con permisos | Entrega 3 |
| **Hyper-V** | Crea máquinas virtuales dentro del servidor | Aislar servicios y hacer pruebas | Solo se explica |
| **Windows LAPS** | Da a cada equipo una contraseña de administrador local distinta y la rota | Evita una contraseña de administrador compartida | Entrega 3 |
| **Administración remota** | Gestionar servidores desde otro equipo | El SAT administra sin sentarse delante | Entregas 2 a 4 |
| **Copias de seguridad** | Guardar el estado del servidor para recuperarlo | Poder volver atrás tras un fallo | Entrega 4 |
| **Monitorización** | Vigilar el estado y los errores del sistema | Detectar problemas antes de que paren el trabajo | Entregas 3 y 4 |

### 2.2 Active Directory Domain Services (AD DS)

**Qué es.** AD DS es un sistema que proporciona autenticación (comprobar quién eres), aplicación de políticas y administración centralizada de usuarios y equipos. Se implementa en servidores Windows que actúan como **controladores de dominio**. Su estructura es jerárquica: un **bosque** contiene **dominios**, y dentro de cada dominio hay **unidades organizativas (OU)**, que son carpetas donde se ordenan usuarios y equipos. Cualquier cambio en el directorio se **replica** a todos los controladores de dominio.

**En la empresa.** Cada empleado tendrá una cuenta; los usuarios se agruparán por departamento en OU y grupos; los ordenadores se unirán al dominio. Sin AD DS, cada PC tendría sus propias cuentas locales y habría que crearlas y cambiarlas una a una.

**A tener en cuenta.**
- La documentación de Microsoft recomienda que un controlador de dominio no aloje otros roles, salvo DNS. Con solo dos servidores en el laboratorio, dónde colocar los recursos compartidos es una decisión de diseño que se justificará en la tarea 5.
- Que los cambios se repliquen tiene una consecuencia: **un borrado accidental también se replica**. Por eso tener dos controladores no sustituye a las copias de seguridad (apartado 2.9).
- Alternativas: servicios de directorio en la nube (como Microsoft Entra ID) o de terceros. Quedan fuera del alcance del proyecto.

### 2.3 DNS

**Qué es.** El servidor DNS aloja la información que permite a los equipos traducir nombres (`servidor.empresa.local`) a las direcciones IP que usan para comunicarse. Es como la guía telefónica de la red. Toda conexión de red se configura con la IP de al menos un servidor DNS.

**Por qué es imprescindible para AD.** Los controladores de dominio publican en DNS unos registros (llamados SRV) que indican **dónde están los servicios del dominio**. Un equipo que quiere iniciar sesión pregunta al DNS dónde está el controlador. Si el DNS falla, el dominio «desaparece» aunque el servidor esté encendido.

**En la empresa.** Al crear un bosque y un dominio nuevos, DNS se instala automáticamente junto con Active Directory. Los clientes deben usar el DNS interno de la empresa, no uno público.

**Requisitos y detalles.**
- El servidor DNS necesita una **IP estática**.
- Se recomienda configurar los clientes Windows con **más de un servidor DNS**. Esto cobra sentido cuando exista DC02 (entrega 3).
- Error típico: un cliente apuntando a un DNS público no encuentra el dominio.

### 2.4 DHCP

**Qué es.** Protocolo cliente/servidor que proporciona automáticamente a un equipo su dirección IP y otros datos de red, como la máscara de subred y la puerta de enlace. El servidor reparte las direcciones de un **ámbito (scope)**: el rango de IP que puede prestar a los clientes.

**En la empresa.** Los ordenadores de los empleados obtendrían su IP solos; los servidores llevarían IP fija. Puede instalarse en cualquier Windows Server, incluido un controlador de dominio.

**Decisión para el proyecto.** El enunciado pide **conservar el direccionamiento ya asignado** y no incluye DHCP entre las tareas de implantación, solo entre las funciones a explicar. Por tanto no se implanta.

**Alternativa:** direccionamiento estático manual (válido en un laboratorio pequeño, poco escalable) o el DHCP de un router.

### 2.5 Directivas de grupo (GPO)

**Qué es.** Group Policy permite gestionar configuraciones de usuarios y equipos en Windows Server y en clientes Windows. Las reglas se guardan en **objetos de directiva (GPO)**; en un GPO nuevo todo viene como «No configurado», y solo al activar o desactivar un ajuste cambia algo. Un GPO se **vincula** a un contenedor de Active Directory; la OU es el contenedor más bajo al que se pueden asignar. El orden de aplicación es local, sitio, dominio y OU.

**En la empresa.** Un cambio hecho una vez llega a todos los equipos del departamento correspondiente. Ejemplos: bloqueo automático de pantalla en todos los equipos, o restricciones solo para Producción. Los tres GPO concretos se decidirán en la entrega 3.

**Herramientas.** `gpresult` muestra qué directivas se han aplicado a un equipo o usuario; `gpupdate` fuerza la actualización.

**Buena práctica.** Probar primero en una OU de pruebas, como exige el enunciado.

**Alternativa:** gestión de dispositivos con Intune u otras soluciones MDM, útil para equipos que no se unen al dominio (por ejemplo, Windows 11 Home).

### 2.6 SMB (recursos compartidos)

**Qué es.** SMB es un protocolo de red para compartir archivos. El **servidor SMB** comparte recursos (archivos, impresoras) y responde a las peticiones de los clientes. Windows, Linux y macOS pueden acceder a recursos SMB, según el material de clase.

**En la empresa.** Una carpeta compartida por departamento, de modo que cada grupo vea solo la suya. El acceso a un recurso compartido se controla en **dos capas**: los permisos del recurso compartido y los permisos NTFS del sistema de archivos. El detalle se trabaja en la entrega 3.

**Seguridad.** SMB admite cifrado, que se puede activar para todo el servidor o solo para recursos concretos; entonces únicamente acceden clientes con SMB 3.x.

**Alternativas:** NFS (habitual en Linux) o Samba (implementación libre de SMB).

### 2.7 Hyper-V

**Qué es.** Hyper-V es la tecnología de virtualización de Microsoft, incluida en Windows Server y en Windows. Permite crear y ejecutar una versión software de un ordenador, una **máquina virtual**, que se comporta como un equipo completo con su sistema y sus programas. Se incluye en Windows Server sin coste de licencia de hipervisor aparte.

**En la empresa.** Permitiría alojar varios servidores (por ejemplo, DC01 y DC02) en un mismo equipo físico, aislar servicios entre sí y hacer pruebas sin riesgo.

**Decisión para el proyecto.** El enunciado no pide instalar el rol Hyper-V; solo explicarlo. Las máquinas del laboratorio ya existen como máquinas virtuales.

**Alternativas:** otros hipervisores como VirtualBox, VMware o Proxmox.

### 2.8 Windows LAPS

**Qué es.** Windows LAPS (Local Administrator Password Solution) gestiona y guarda automáticamente la contraseña de una cuenta de administrador local en equipos unidos a Active Directory o a Microsoft Entra. Rota la contraseña de forma periódica y la guarda en el directorio. Puede hacer lo mismo con la cuenta de recuperación de los controladores de dominio (DSRM). Está disponible en Windows Server 2019 y posteriores y en Windows 10 y 11 compatibles.

**El problema que resuelve.** Sin LAPS, muchas organizaciones usan una única contraseña de administrador local en todos los equipos. Si alguien la descubre en uno, accede a todos. Con LAPS cada equipo tiene la suya, y esto protege frente a ataques de tipo *pass-the-hash* y de movimiento lateral.

**En la empresa.** Cada Windows 11 tendría una contraseña de administrador local distinta. Solo el personal autorizado del SAT podría recuperarla, con permisos limitados. Las evidencias del proyecto no deben mostrar esos secretos.

**Requisitos.** Por defecto gestiona la cuenta de administrador local integrada, si no se configura otra. Se puede forzar una rotación inmediata con el cmdlet `Reset-LapsPassword`.

### 2.9 Administración remota

**Qué es.** Un conjunto de herramientas para gestionar servidores sin estar sentado delante de ellos.

| Herramienta | Qué es | Detalle |
|---|---|---|
| **Server Manager** | Consola central de Windows Server | Instala y quita roles, gestiona servidores y servicios |
| **RSAT** | Herramientas de administración remota, para instalar en un cliente Windows | Incluye Server Manager, consolas, módulos de PowerShell y herramientas de línea de comandos |
| **Windows Admin Center** | Aplicación web para administrar servidores | Funciona en el navegador, sin coste adicional; no sustituye a RSAT sino que la complementa |
| **PowerShell** | Línea de comandos y automatización | Permite administrar y automatizar tareas, también de forma remota |
| **WinRM** | Servicio que lleva las órdenes remotas | Windows Admin Center usa PowerShell remoto y WMI sobre WinRM |

**En la empresa.** El SAT podría administrar los controladores desde un equipo cliente. Es imprescindible si algún servidor se instala en **Server Core** (sin escritorio), que se gestiona de forma remota.

**Requisitos.** RSAT necesita conectividad con los servidores y permisos de administrador. En un cliente Windows 11 se instala en ediciones Pro o Enterprise. Cuándo requieren configuración adicional se analiza en la entrega 3.

### 2.10 Copias de seguridad

**Qué es.** Windows Server Backup permite copiar un servidor completo, volúmenes concretos o el **estado del sistema**, y recuperar volúmenes, carpetas, archivos, algunas aplicaciones y el estado del sistema. Funciona con consola, línea de comandos (`wbadmin`) y PowerShell. El estado del sistema es el conjunto de datos críticos del servidor; en un controlador de dominio incluye el directorio.

**Tres ideas clave.**
1. **Redundancia no es copia.** Tener DC02 protege frente a la caída de un servidor, pero un error replicado en uno se replica al otro. Para eso hace falta una copia.
2. **Una instantánea (snapshot) de la VM no es una copia de seguridad completa.** Se guarda junto a la propia máquina y se pierde con ella. Sirve como punto de retorno rápido, no como sustituto.
3. **Hay que probar la restauración.** Una copia que nunca se ha restaurado no demuestra nada. El enunciado exige al menos una restauración real en un laboratorio aislado (entrega 4).

**Precaución.** Para recuperar el estado del sistema o el sistema completo, hay que usar una copia hecha con la misma versión de Windows.

**Alternativas:** Azure Backup, que permite guardar el estado del sistema en la nube, o productos de terceros.

### 2.11 Monitorización

**Qué es.** Recoger y analizar datos del servidor para detectar problemas: rendimiento, servicios y registros de eventos.

| Herramienta | Para qué sirve |
|---|---|
| **Visor de eventos** (Event Viewer) | Registro de eventos del sistema, avisos y errores, incluidos los de seguridad |
| **Monitor de rendimiento** (Performance Monitor) | Recoge, mide y analiza datos de rendimiento; ayuda a localizar cuellos de botella |
| **Monitor de recursos y Administrador de tareas** | Vista rápida de la carga actual |
| **Monitor de confiabilidad** | Historial de estabilidad del sistema |

**En la empresa.** El SAT puede detectar a tiempo, por ejemplo, intentos fallidos de inicio de sesión, errores de replicación o falta de memoria. En el proyecto se usarán `dcdiag` y `repadmin` para la salud de la replicación (entrega 3) y el visor de eventos para los incidentes. Microsoft publica una lista de eventos recomendados para monitorizar en Active Directory.

**Alternativas:** Azure Monitor y herramientas de terceros.

### 2.12 Cómo encajan entre sí

Hay un orden lógico, porque unos servicios dependen de otros:

1. **Red y direcciones IP fijas** en los servidores. DHCP puede encargarse de los clientes.
2. **DNS**: sin él los equipos no encuentran nada.
3. **AD DS**: la lista central de usuarios y equipos, apoyada en DNS.
4. **Unir equipos al dominio**: a partir de aquí funcionan el inicio de sesión único, las GPO, los recursos compartidos con permisos por grupo y LAPS.
5. **Transversales**: administración remota, copias de seguridad y monitorización.
6. **Hyper-V** es la base sobre la que pueden ejecutarse los propios servidores como máquinas virtuales.

---

## 3. Estado anterior, decisiones y configuración aplicada

**No se ha aplicado ninguna configuración.** Esta tarea es de análisis y el servidor no se modifica.

Decisiones que se desprenden del análisis:

| Servicio | Decisión | Motivo |
|---|---|---|
| AD DS y DNS | Se implantan (entrega 2) | Son la base de identidad y nombres |
| GPO, SMB, LAPS | Se implantan (entrega 3) | Los exige el enunciado |
| Copias y restauración | Se implantan (entrega 4) | Los exige el enunciado |
| Administración remota y monitorización | Se usan como herramientas durante el proyecto | Necesarias para administrar y comprobar |
| DHCP | Solo se explica | El enunciado pide conservar el direccionamiento asignado |
| Hyper-V | Solo se explica | Las máquinas ya existen; no se pide instalar el rol |

---

## 4. Pruebas positivas, negativas e incidencias

Esta tarea no modifica el sistema, por lo que no genera pruebas técnicas. Cada servicio se verificará cuando se implante, con pruebas positivas y negativas, en la entrega indicada en el apartado 2.1.

**Incidencias:** ninguna.

---

## 5. Procedimiento de retorno, riesgos y limitaciones pendientes

**Retorno:** no hay cambios en el sistema, así que no hace falta.

**Limitaciones y por qué existen:**
- **Algunas fuentes describen versiones anteriores de Windows Server** (2008 R2, 2012, 2016 a 2022). Los conceptos fundamentales de cada servicio no cambian, pero detalles como funciones concretas o recomendaciones pueden variar en Windows Server 2025. Por eso cada fuente indica su versión y fecha de consulta, y los detalles se contrastarán en la entrega donde se implante cada servicio.
- **Algunas explicaciones son interpretación propia** y no una cita literal: la comparación entre redundancia y copia, y la diferencia entre instantánea y copia de seguridad.
- **Las alternativas citadas** (Entra ID, Intune, VirtualBox, VMware, Proxmox, Samba, NFS) se mencionan a título informativo y no se han evaluado en profundidad.

---

## 6. Fuentes oficiales, URL, versión y fecha de consulta

Consultadas el **2026-11-30**. Entre paréntesis, la versión de Windows Server a la que se refiere la página cuando figura.

- AD DS, información general (Microsoft, Windows Server 2008): https://technet.microsoft.com/en-us/library/cc540101.aspx
- AD DS, estructura jerárquica (Microsoft, Windows Server 2008): https://technet.microsoft.com/library/cc731053.aspx
- Visión general de AD DS (Microsoft Learn, 2016 a 2022): https://learn.microsoft.com/windows-server/security/group-managed-service-accounts/active-directory-domain-services-overview
- AD DS y recomendación de no alojar otros roles (Microsoft, 2012): https://technet.microsoft.com/en-us/hh831484
- Visión general de DNS (Microsoft Learn): https://learn.microsoft.com/windows-server/networking/dns/dns-overview
- Registros SRV de los controladores de dominio (Microsoft, 2008): https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-r2-and-2008/dd197495(v=ws.10)
- Inicio rápido de DNS Server (Microsoft Learn): https://learn.microsoft.com/en-us/windows-server/networking/dns/quickstart-install-configure-dns-server
- Consultas DNS (Microsoft Learn): https://learn.microsoft.com/en-us/windows-server/networking/dns/queries-lookups
- DHCP en Windows Server (Microsoft Learn): https://learn.microsoft.com/windows-server/networking/technologies/dhcp/dhcp-top
- Instalar y configurar el rol DHCP (Microsoft Learn): https://learn.microsoft.com/en-us/training/modules/deploy-manage-dynamic-host-configuration-protocol/3-install-configure-dynamic-host-configuration-protocol
- Visión general de directivas de grupo (Microsoft Learn): https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview
- Definir GPO (Microsoft Learn): https://learn.microsoft.com/en-in/training/modules/implement-group-policy-objects/2-define-gpos
- Visión general de SMB (Microsoft Learn): https://learn.microsoft.com/is-is/windows-server/storage/file-server/file-server-smb-overview
- Seguridad de SMB y cifrado (Microsoft Learn): https://learn.microsoft.com/windows-server/storage/file-server/smb-security
- Hyper-V en Windows Server y Windows (Microsoft Learn): https://learn.microsoft.com/windows-server/virtualization/hyper-v/overview
- Introducción a Hyper-V (Microsoft Learn): https://learn.microsoft.com/virtualization/hyper-v-on-windows/about
- Hyper-V en Windows Server (Microsoft Learn): https://learn.microsoft.com/sv-SE/windows-server/virtualization/hyper-v/hyper-v-on-windows-server
- Windows LAPS, visión general (Microsoft Learn): https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview
- Windows LAPS (Microsoft Learn): https://learn.microsoft.com/en-au/windows-server/identity/laps/laps
- Windows LAPS con Active Directory (Microsoft Learn): https://learn.microsoft.com/windows-server/identity/laps/laps-scenarios-windows-server-active-directory
- Describir LAPS (Microsoft Learn): https://docs.microsoft.com/en-us/learn/modules/harden-windows-server/2-describe-local-administrator-password-solution
- Herramientas de administración remota RSAT (Microsoft Learn): https://learn.microsoft.com/en-us/windows-server/remote/remote-server-administration-tools
- Windows Admin Center, qué es (Microsoft Learn): https://learn.microsoft.com/windows-server/manage/windows-admin-center/understand/what-is
- Windows Admin Center, visión general (Microsoft Learn): https://learn.microsoft.com/windows-server/manage/windows-admin-center/overview
- Administrar Windows Server (Microsoft Learn): https://learn.microsoft.com/en-us/windows-server/administration/manage-windows-server-old
- Copias de seguridad de Windows Server (Microsoft, 2008 R2 y 2012): https://technet.microsoft.com/en-us/library/cc753528.aspx
- Windows Server Backup, visión general (Microsoft, 2008 R2): https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/cc772523(v=ws.11)
- Recuperación de volúmenes y estado del sistema (Microsoft, 2008 R2): https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/dd364827(v=ws.10)
- Copia del estado del sistema a Azure (Microsoft Learn): https://learn.microsoft.com/azure/backup/backup-azure-system-state
- Usar el Monitor de rendimiento (Microsoft Learn): https://learn.microsoft.com/en-us/training/modules/monitor-windows-server-performance/2-use-performance-monitor-to-identify-performance-problems
- Monitorización del rendimiento en Windows Server 2025 (IONOS, fuente no oficial): https://www.ionos.com/help/server-cloud-infrastructure/monitoring/monitoring-server-performance-windows-server-2025/

**Uso de IA:** se ha utilizado la IA para fines de documentación.
