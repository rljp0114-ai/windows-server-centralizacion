# Entrega 1 · Funciones de los servicios de Windows Server

> Estado: **tarea 2 completada** · Última actualización: 2026-11-30
> Esta tarea es de análisis y no modifica el servidor.

Este documento corresponde a la **tarea 2** de la Entrega 1: describir las funciones de AD DS, DNS, DHCP, GPO, SMB, Hyper-V, Windows LAPS, administración remota, copias de seguridad y monitorización, y valorar su aplicación a la empresa del proyecto. Sigue el guion obligatorio de seis apartados.

---

## 1. Necesidad de la empresa y resultado esperado

La empresa dispone de una única sede en Alcoi, con cinco departamentos: Dirección, Administración, Comercial, Producción y SAT. El servidor Windows existente está operativo, pero no gestiona identidades, equipos ni recursos. La gerencia requiere:

- una **cuenta única por empleado**, con autenticación centralizada;
- la **configuración centralizada** de los equipos, sin intervenir en cada uno;
- el **acceso restringido** de cada departamento a sus propios recursos;
- **continuidad del servicio** ante la caída de un servidor y capacidad de **recuperación** ante fallos;
- capacidad de **supervisión** del estado del sistema.

**Resultado esperado:** una descripción técnica de cada servicio, su utilidad concreta para la empresa, las relaciones de dependencia entre ellos y la entrega del proyecto en la que se utiliza cada uno.

---

## 2. Explicación técnica, requisitos y alternativas

### 2.1 Visión general

| Servicio | Función | Aplicación en la empresa | Entrega |
|---|---|---|---|
| **AD DS** | Servicio de directorio: almacena y gestiona usuarios, equipos, grupos y permisos, y autentica | Cuenta única por empleado y administración centralizada | 2 (implantación) |
| **DNS** | Resolución de nombres a direcciones IP | Localización de los controladores de dominio y de los servidores | 2 (con AD DS) |
| **DHCP** | Asignación automática de configuración de red | Configuración de red de los equipos cliente | Solo explicación |
| **GPO** | Aplicación centralizada de configuración a usuarios y equipos | Configuración y seguridad homogéneas | 3 (tres GPO) |
| **SMB** | Protocolo de recursos compartidos de archivos | Carpetas departamentales con permisos | 3 |
| **Hyper-V** | Virtualización de servidores | Consolidación y aislamiento de servicios | Solo explicación |
| **Windows LAPS** | Gestión y rotación de la contraseña del administrador local | Contraseña de administrador local única por equipo | 3 |
| **Administración remota** | Gestión de servidores desde otro equipo | Administración por parte del SAT sin acceso físico | 2 a 4 |
| **Copias de seguridad** | Copia y restauración del servidor y del directorio | Recuperación ante fallos | 4 |
| **Monitorización** | Supervisión de rendimiento y registros de eventos | Detección temprana de incidencias | 3 y 4 |

### 2.2 Relación entre Active Directory, AD DS, dominio, OU, GPO y grupos

Estos conceptos se encuentran anidados o relacionados entre sí, y conviene distinguirlos con precisión.

| Concepto | Naturaleza | Función |
|---|---|---|
| **Active Directory (AD)** | Conjunto de tecnologías de identidad de Microsoft | Marco general; engloba varios servicios |
| **AD DS** | Servicio principal de AD | Autenticación, aplicación de políticas y administración centralizada de usuarios y equipos |
| **Dominio** | Unidad administrativa del directorio | Conjunto de objetos (usuarios, equipos, grupos) bajo una misma autoridad de seguridad |
| **Controlador de dominio (DC)** | Servidor que ejecuta AD DS | Almacena el directorio y autentica |
| **Unidad organizativa (OU)** | Contenedor dentro del dominio | Organiza objetos y determina el ámbito de aplicación de las GPO |
| **GPO** | Objeto de configuración | Conjunto de ajustes que se aplica a los usuarios y equipos de los contenedores a los que se enlaza |
| **Grupo** | Objeto del directorio | Agrupa usuarios o equipos para asignar permisos sobre recursos |

Estructura jerárquica:

```
Active Directory
└── AD DS
    └── Dominio (p. ej. empresa.local)
        ├── OU Dirección
        │     ├── usuarios
        │     └── equipos
        ├── OU Producción
        │     ├── usuarios
        │     └── equipos
        └── ...

GPO ── se enlaza a ──► OU
```

Puntos que deben quedar claros:

- Una **OU** organiza y delimita el alcance de las GPO. **No concede permisos** sobre recursos; esos se asignan mediante grupos.
- Una **GPO** no contiene usuarios ni equipos. Es un objeto independiente que se **enlaza** a una OU (o al dominio o sitio) y afecta a los objetos que ésta contiene.
- Un **grupo** responde a la pregunta «¿quién puede acceder a este recurso?», una **OU** a «¿dónde se ubica este objeto?» y una **GPO** a «¿qué configuración se aplica?».
- Mover un usuario o equipo de una OU a otra modifica el conjunto de GPO que recibe.

### 2.3 Active Directory Domain Services (AD DS)

**Descripción.** AD DS proporciona autenticación, aplicación de políticas y administración centralizada de usuarios y equipos. Se implementa en servidores Windows que actúan como controladores de dominio. El directorio es una estructura jerárquica que almacena información sobre los objetos de la red. La jerarquía lógica comprende el **bosque**, los **dominios** que contiene y las **OU** de cada dominio. Los cambios en los datos del directorio se **replican** a todos los controladores del dominio.

**Aplicación en la empresa.** Cada empleado dispondrá de una cuenta en el directorio; los usuarios se organizarán por departamento mediante OU y grupos; los equipos cliente se unirán al dominio. Sin directorio centralizado, cada equipo mantendría cuentas locales independientes, con la consiguiente carga administrativa.

**Consideraciones.**
- La documentación de Microsoft recomienda que los controladores de dominio no alojen otros roles, con la excepción de DNS. Con dos servidores disponibles, la ubicación de los recursos compartidos es una decisión de diseño que se justificará en la tarea 5.
- La replicación propaga también los errores: un borrado accidental se replica a todos los controladores. Por ello, la redundancia de controladores **no sustituye** a las copias de seguridad (apartado 2.10).
- Alternativas: servicios de directorio en la nube (como Microsoft Entra ID) o soluciones de terceros, fuera del alcance de este proyecto.

### 2.4 DNS

**Descripción.** El servidor DNS aloja la información que permite a los equipos resolver nombres a las direcciones IP con las que se comunican. Toda conexión de red se configura con la dirección de, al menos, un servidor DNS.

**Relación con AD DS.** Los controladores de dominio registran en DNS registros de tipo SRV que indican la ubicación de los servicios del dominio. Un cliente que inicia sesión consulta el DNS para localizar un controlador. Un fallo de DNS impide por tanto el funcionamiento del dominio, aunque los controladores estén operativos.

**Aplicación en la empresa.** Al crear un nuevo bosque y dominio, DNS se instala automáticamente junto con Active Directory. Los clientes deben utilizar el servidor DNS interno y no uno público.

**Requisitos y consideraciones.**
- El servidor DNS requiere dirección IP estática.
- Se recomienda configurar los clientes Windows con más de un servidor DNS, lo que será aplicable al disponer de DC02 (entrega 3).
- Error frecuente: un cliente configurado con un DNS público no localiza el dominio.

### 2.5 DHCP

**Descripción.** Protocolo cliente/servidor que proporciona automáticamente a un equipo su dirección IP y otros parámetros, como la máscara de subred y la puerta de enlace. Las direcciones se asignan desde un **ámbito** (scope): el rango de direcciones IP que el servidor puede ceder a los clientes de una subred.

**Aplicación en la empresa.** Los equipos de los empleados obtendrían su configuración de red de forma automática; los servidores utilizarían direccionamiento estático. El rol puede instalarse en cualquier Windows Server, incluido un controlador de dominio.

**Decisión para el proyecto.** El enunciado exige conservar el direccionamiento ya asignado y no incluye DHCP entre las tareas de implantación. Se describe pero no se implanta.

**Alternativas.** Direccionamiento estático manual (viable en un laboratorio reducido, poco escalable) o el servicio DHCP de un router.

### 2.6 Directivas de grupo (GPO)

**Descripción.** Group Policy permite gestionar la configuración de usuarios y equipos en Windows Server y en clientes Windows. Los ajustes se almacenan en **objetos de directiva de grupo (GPO)**; en un GPO nuevo todos los ajustes figuran como «No configurado», y solo se modifica el comportamiento de los ajustes que se habilitan o deshabilitan. Un GPO se **vincula** a un contenedor de Active Directory; la OU es el contenedor de nivel más bajo al que pueden asignarse. El orden de aplicación es: local, sitio, dominio y OU.

**Aplicación en la empresa.** Un cambio de configuración definido una vez se aplica a todos los equipos del ámbito correspondiente, por ejemplo el bloqueo automático de pantalla en toda la empresa o restricciones específicas para Producción. Los tres GPO concretos se definirán en la entrega 3.

**Herramientas.** `gpresult` muestra las directivas aplicadas a un equipo o usuario; `gpupdate` fuerza su actualización.

**Buena práctica.** Validar cada GPO en una OU de pruebas antes de aplicarlo, tal como exige el enunciado.

**Alternativa.** Gestión de dispositivos mediante Intune u otras soluciones MDM, útil para equipos que no se unen al dominio.

### 2.7 SMB (recursos compartidos)

**Descripción.** SMB es un protocolo de red para compartir archivos. El servidor SMB comparte recursos (archivos, impresoras) y atiende las solicitudes de los clientes. Según el material de clase, Windows, Linux y macOS pueden acceder a recursos SMB.

**Aplicación en la empresa.** Una carpeta compartida por departamento, de forma que cada grupo acceda únicamente a la suya. El acceso se controla en dos niveles: los permisos del recurso compartido y los permisos NTFS del sistema de archivos. La configuración detallada se aborda en la entrega 3.

**Seguridad.** SMB permite cifrado, activable para todo el servidor o para recursos concretos; en tal caso solo se admiten clientes con SMB 3.x.

**Alternativas.** NFS (habitual en entornos Linux) o Samba (implementación libre de SMB).

### 2.8 Hyper-V

**Descripción.** Hyper-V es la tecnología de virtualización de Microsoft, incluida en Windows Server y en Windows. Permite crear y ejecutar versiones software de un equipo, denominadas **máquinas virtuales**, que se comportan como equipos completos con su propio sistema operativo y aplicaciones. Se incluye sin coste adicional de licencia de hipervisor.

**Aplicación en la empresa.** Permitiría alojar varios servidores sobre un mismo equipo físico, aislar servicios entre sí y realizar pruebas sin afectar a producción.

**Decisión para el proyecto.** El enunciado no requiere instalar el rol Hyper-V, solo describirlo. Las máquinas del laboratorio ya existen como máquinas virtuales.

**Alternativas.** Otros hipervisores, como VirtualBox, VMware o Proxmox.

### 2.9 Windows LAPS

**Descripción.** Windows LAPS (Local Administrator Password Solution) gestiona y almacena automáticamente la contraseña de una cuenta de administrador local en equipos unidos a Active Directory o a Microsoft Entra. Realiza la rotación periódica de la contraseña y la guarda en el directorio. También puede gestionar la cuenta de recuperación de los controladores de dominio (DSRM). Está disponible en Windows Server 2019 y posteriores, y en clientes Windows 10 y 11 compatibles.

**Problema que resuelve.** Muchas organizaciones emplean una única contraseña de administrador local en todos los equipos; si se compromete en uno, queda comprometido el conjunto. Con LAPS cada equipo tiene una contraseña distinta, lo que mitiga ataques de tipo *pass-the-hash* y de movimiento lateral.

**Aplicación en la empresa.** Cada equipo Windows 11 dispondría de una contraseña de administrador local distinta, recuperable únicamente por el personal autorizado del SAT. Las evidencias del proyecto no deben mostrar dichos secretos.

**Requisitos y consideraciones.** Por defecto se gestiona la cuenta de administrador local integrada, salvo que se configure otra. La rotación puede forzarse con el cmdlet `Reset-LapsPassword`.

### 2.10 Administración remota

**Descripción.** Conjunto de herramientas para administrar servidores sin acceso local.

| Herramienta | Descripción | Observaciones |
|---|---|---|
| **Server Manager** | Consola central de Windows Server | Instala y elimina roles, gestiona servidores y servicios |
| **RSAT** | Herramientas de administración remota para clientes Windows | Incluye Server Manager, consolas MMC, módulos de PowerShell y herramientas de línea de comandos |
| **Windows Admin Center** | Aplicación web de administración de servidores | Se ejecuta en navegador, sin coste adicional; complementa a RSAT sin sustituirla |
| **PowerShell** | Línea de comandos y automatización | Permite administración remota y automatización de tareas |
| **WinRM** | Servicio de gestión remota de Windows | Windows Admin Center utiliza PowerShell remoto y WMI sobre WinRM |

**Aplicación en la empresa.** El SAT podría administrar los controladores desde un equipo cliente. Es imprescindible si algún servidor se instala en Server Core, que carece de interfaz gráfica y se gestiona de forma remota.

**Requisitos.** RSAT requiere conectividad con los servidores y privilegios de administrador; en Windows 11 se instala en las ediciones Pro o Enterprise. Los casos en que se requiere configuración adicional se analizan en la entrega 3.

### 2.11 Copias de seguridad

**Descripción.** Windows Server Backup permite copiar el servidor completo, volúmenes concretos o el **estado del sistema**, y recuperar volúmenes, carpetas, archivos, determinadas aplicaciones y el estado del sistema. Está disponible por consola, línea de comandos (`wbadmin`) y PowerShell. El estado del sistema es el conjunto de datos críticos del servidor; en un controlador de dominio incluye el directorio.

**Principios.**
1. **La redundancia no equivale a una copia.** Un segundo controlador protege frente a la caída de un servidor, pero replica los errores.
2. **Una instantánea (snapshot) de una máquina virtual no equivale a una copia de seguridad completa.** Se almacena junto a la propia máquina y se pierde con ella; constituye un punto de retorno rápido, no un sustituto.
3. **La restauración debe verificarse.** Una copia no restaurada no acredita su validez. El enunciado exige al menos una restauración real en un entorno aislado (entrega 4).

**Precaución.** Para recuperar el estado del sistema o el sistema completo debe emplearse una copia realizada con la misma versión de Windows.

**Alternativas.** Azure Backup, que permite almacenar el estado del sistema en la nube, o soluciones de terceros.

### 2.12 Monitorización

**Descripción.** Recogida y análisis de datos del servidor para detectar problemas: rendimiento, servicios y registros de eventos.

| Herramienta | Función |
|---|---|
| **Visor de eventos** | Registro de eventos del sistema: informaciones, avisos y errores, incluidos los de seguridad |
| **Monitor de rendimiento** | Recoge, mide y analiza datos de rendimiento; permite localizar cuellos de botella |
| **Monitor de recursos y Administrador de tareas** | Consulta rápida de la carga actual |
| **Monitor de confiabilidad** | Historial de estabilidad del sistema |

**Aplicación en la empresa.** Permite detectar a tiempo intentos fallidos de inicio de sesión, errores de replicación o escasez de memoria. En el proyecto se emplearán `dcdiag` y `repadmin` para verificar la replicación (entrega 3) y el Visor de eventos para el análisis de incidencias. Microsoft publica una relación de eventos recomendados para su monitorización en Active Directory.

**Alternativas.** Azure Monitor y herramientas de terceros.

### 2.13 Dependencias entre servicios

El orden lógico de implantación responde a las dependencias entre servicios:

1. **Red y direccionamiento IP estático** en los servidores. DHCP puede encargarse de los clientes.
2. **DNS**, necesario para la localización de los servicios.
3. **AD DS**, que se apoya en DNS.
4. **Unión de equipos al dominio**, a partir de la cual operan el inicio de sesión centralizado, las GPO, los recursos compartidos con permisos por grupo y LAPS.
5. **Servicios transversales:** administración remota, copias de seguridad y monitorización.
6. **Hyper-V** constituye la base sobre la que pueden ejecutarse los propios servidores como máquinas virtuales.

---

## 3. Estado anterior, decisiones y configuración aplicada

**No se ha aplicado ninguna configuración.** La tarea es de análisis y el servidor no se modifica.

Decisiones derivadas del análisis:

| Servicio | Decisión | Motivo |
|---|---|---|
| AD DS y DNS | Se implantan (entrega 2) | Constituyen la base de identidad y resolución de nombres |
| GPO, SMB, LAPS | Se implantan (entrega 3) | Requeridos por el enunciado |
| Copias y restauración | Se implantan (entrega 4) | Requeridas por el enunciado |
| Administración remota y monitorización | Se utilizan como herramientas durante el proyecto | Necesarias para administrar y verificar |
| DHCP | Solo se describe | El enunciado exige conservar el direccionamiento asignado |
| Hyper-V | Solo se describe | Las máquinas ya existen; no se requiere instalar el rol |

---

## 4. Pruebas positivas, negativas e incidencias

La tarea no modifica el sistema, por lo que no genera pruebas técnicas. Cada servicio se verificará en la entrega en que se implante, con pruebas positivas y negativas, según el apartado 2.1.

**Incidencias:** ninguna.

---

## 5. Procedimiento de retorno, riesgos y limitaciones pendientes

**Retorno:** no procede, al no haber cambios en el sistema.

**Limitaciones y su motivo:**
- **Varias fuentes describen versiones anteriores de Windows Server** (2008 R2, 2012, 2016 a 2022). Los conceptos fundamentales de cada servicio se mantienen, pero ciertos detalles pueden variar en Windows Server 2025. Por ello cada fuente indica su versión y fecha de consulta, y los detalles se contrastarán en la entrega en que se implante cada servicio.
- **Algunas afirmaciones son elaboración propia** y no cita literal de las fuentes: la distinción entre redundancia y copia de seguridad, la distinción entre instantánea y copia, y la relación entre OU, GPO y grupos del apartado 2.2.
- **Las alternativas mencionadas** (Entra ID, Intune, VirtualBox, VMware, Proxmox, Samba, NFS) se citan con carácter informativo y no se han evaluado en profundidad.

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
- Descripción de LAPS (Microsoft Learn): https://docs.microsoft.com/en-us/learn/modules/harden-windows-server/2-describe-local-administrator-password-solution
- Herramientas de administración remota RSAT (Microsoft Learn): https://learn.microsoft.com/en-us/windows-server/remote/remote-server-administration-tools
- Windows Admin Center, qué es (Microsoft Learn): https://learn.microsoft.com/windows-server/manage/windows-admin-center/understand/what-is
- Windows Admin Center, visión general (Microsoft Learn): https://learn.microsoft.com/windows-server/manage/windows-admin-center/overview
- Administrar Windows Server (Microsoft Learn): https://learn.microsoft.com/en-us/windows-server/administration/manage-windows-server-old
- Copias de seguridad de Windows Server (Microsoft, 2008 R2 y 2012): https://technet.microsoft.com/en-us/library/cc753528.aspx
- Windows Server Backup, visión general (Microsoft, 2008 R2): https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/cc772523(v=ws.11)
- Recuperación de volúmenes y estado del sistema (Microsoft, 2008 R2): https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/dd364827(v=ws.10)
- Copia del estado del sistema a Azure (Microsoft Learn): https://learn.microsoft.com/azure/backup/backup-azure-system-state
- Uso del Monitor de rendimiento (Microsoft Learn): https://learn.microsoft.com/en-us/training/modules/monitor-windows-server-performance/2-use-performance-monitor-to-identify-performance-problems
- Monitorización del rendimiento en Windows Server 2025 (IONOS, fuente no oficial): https://www.ionos.com/help/server-cloud-infrastructure/monitoring/monitoring-server-performance-windows-server-2025/

**Uso de IA:** se ha utilizado la IA para fines de documentación.
