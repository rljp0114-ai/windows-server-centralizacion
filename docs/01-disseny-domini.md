# Entrega 1 · Diseño del dominio

> Estado: **tarea 5 completada (diseño)** · Última actualización: 2026-11-30
> El dominio `asirlab.lan` y su primer controlador **ya existen** en el laboratorio (apartado 3.1). Este diseño define cómo se organiza y se amplía; no se ha aplicado ningún cambio. Lo que sí se ha ejecutado es la lectura del estado inicial.

Este documento corresponde a la **tarea 5** de la Entrega 1: diseñar el dominio, el nombre DNS, las OU, los grupos, los equipos, los roles de cada VM y los recursos necesarios, manteniendo los cinco departamentos de la empresa y el direccionamiento ya asignado. Sigue el guion obligatorio de seis apartados.

---

## 1. Necesidad de la empresa y resultado esperado

La empresa tiene una única sede en Alcoi y cinco departamentos: Dirección, Administración, Comercial, Producción y SAT. El encargo es construir un sistema local que centralice identidades, equipos y recursos, y que pueda crecer sin rehacerse.

**Resultado esperado:** un diseño completo y justificado que permita organizar el dominio ya existente en la Entrega 2 y ampliarlo (segundo controlador, GPO, recursos compartidos, LAPS) en la Entrega 3 sin cambiar nombres ni direccionamiento. El diseño debe:

1. respetar el direccionamiento ya existente (red 192.168.34.0/24);
2. reflejar la estructura de la empresa en el directorio;
3. permitir gestionar permisos por grupo y no por usuario;
4. caber en los recursos reales del equipo anfitrión.

---

## 2. Explicación técnica, requisitos y alternativas

### 2.1 Nombre del dominio

El nombre DNS del dominio es la base de todo el directorio: los equipos, los registros SRV que usan los clientes para localizar un controlador y los nombres de usuario derivan de él. Microsoft señala que, una vez asignado, **resulta difícil cambiarlo**, por lo que conviene decidirlo antes de promocionar el primer controlador. En este laboratorio esa decisión ya está tomada: el dominio existe con el nombre `asirlab.lan`.

Las recomendaciones históricas de Microsoft que se han consultado son estas:

- usar como nombre interno un **subdominio de un dominio público que la organización posea** (por ejemplo `corp.empresa.com`);
- no usar nombres registrados por terceros;
- evitar nombres de una sola etiqueta y sufijos no registrados como `.local`; cuando no se use un subdominio propio, una guía antigua de Microsoft sugiere `.internal` en lugar de `.local`.

| Alternativa | Ventajas | Inconvenientes |
|---|---|---|
| Subdominio de un dominio público propio | Es la práctica recomendada; permite certificados públicos y sincronización con servicios en la nube | La empresa del proyecto es ficticia y no posee ningún dominio registrado |
| `.local` | Muy extendido | Desaconsejado: puede entrar en conflicto con mDNS, sobre todo con equipos Linux y macOS (que el proyecto estudia en la tarea 4) |
| `.internal` | Sugerido por una guía antigua de Microsoft frente a `.local` | No coincide con el sufijo ya configurado en el servidor |
| `asirlab.lan` | Es el **nombre del dominio ya existente** (apartado 3.1); es una red aislada | No es un subdominio registrado: no admite certificados públicos ni sincronización con Microsoft Entra |

**Decisión:** se mantienen el nombre DNS **`asirlab.lan`** y el nombre NetBIOS **`ASIRLAB`**, que ya existen.

Motivos: el dominio ya está creado con ese nombre y, según Microsoft, cambiarlo después de crearlo es difícil; además la red es aislada, no se pretende publicar servicios ni sincronizar con la nube y la empresa ficticia no dispone de un dominio registrado.

### 2.2 Estructura: un bosque, un dominio, una sede

- **Un bosque con un único dominio** (`asirlab.lan`). El enunciado indica que no se pretende simular otras sedes. Un único dominio simplifica la administración y es suficiente para el tamaño de la empresa.
- **Un único sitio de AD** (el predeterminado), al existir una sola sede y una sola subred.
- **Dos controladores de dominio**: DC01 (ya existente) y DC02 (Entrega 3). El nivel funcional del dominio es `Windows2025Domain`, de modo que DC02 deberá ser también Windows Server 2025, como indica el enunciado.
- **Sin DHCP.** El direccionamiento actual es estático y debe conservarse.

### 2.3 Estructura de OU

Las OU reflejan los departamentos y sirven para dirigir las GPO y delegar tareas. Dentro de cada departamento se separan **usuarios** y **equipos**, porque las directivas de usuario y de equipo suelen ser distintas.

Los nombres de OU, grupos y usuarios se escriben **sin tildes ni eñes** (por ejemplo `Direccion`) para evitar problemas con scripts y herramientas.

```
asirlab.lan
├── Builtin, Users, Computers, Domain Controllers   (contenedores por defecto)
└── OU=Alcoi
    ├── OU=Direccion
    │   ├── OU=Usuarios
    │   └── OU=Equipos
    ├── OU=Administracion
    │   ├── OU=Usuarios
    │   └── OU=Equipos
    ├── OU=Comercial
    │   ├── OU=Usuarios
    │   └── OU=Equipos
    ├── OU=Produccion
    │   ├── OU=Usuarios
    │   └── OU=Equipos
    ├── OU=SAT
    │   ├── OU=Usuarios
    │   └── OU=Equipos
    ├── OU=Administradores        (cuentas administrativas separadas)
    ├── OU=Grupos                 (todos los grupos de seguridad)
    ├── OU=Servidores             (servidores miembro, para crecer)
    └── OU=Pruebas                (usuarios y equipos de prueba para las GPO)
```

Los controladores de dominio permanecen en su OU predeterminada (`Domain Controllers`).

**Justificación de las OU adicionales:**
- `Administradores`: la persona del SAT usa una cuenta normal para el trabajo diario y otra cuenta administrativa distinta.
- `Grupos`: mantiene los grupos fuera de las OU de usuarios.
- `Servidores`: permite aplicar directivas distintas a los servidores miembro que se añadan en el futuro.
- `Pruebas`: el enunciado de la Entrega 3 exige aplicar primero las GPO a una OU de pruebas.

### 2.4 Grupos y permisos (modelo AGDLP)

Los permisos no se asignan a usuarios sueltos, sino a grupos, siguiendo el modelo **AGDLP**: las **cuentas** (A) se incluyen en grupos **globales** (G), estos en grupos **locales de dominio** (DL) y a los grupos locales de dominio se les asignan los **permisos** (P). Un grupo global representa un rol o departamento; un grupo local de dominio representa el acceso a un recurso concreto. Así, cambiar el acceso de un departamento consiste en cambiar la pertenencia de un grupo, sin tocar los permisos del recurso.

**Convención de nombres de grupo:**
- Grupos globales: `GG_<Departamento>`
- Grupos locales de dominio: `DL_<Recurso>_<Nivel>`, con nivel `L` (lectura) o `M` (modificación)

**Grupos globales (uno por departamento):** `GG_Direccion`, `GG_Administracion`, `GG_Comercial`, `GG_Produccion`, `GG_SAT`.

**Recursos compartidos previstos y matriz de acceso:**

| Recurso (carpeta) | Modifican | Leen |
|---|---|---|
| `Direccion` | `GG_Direccion` | — |
| `Administracion` | `GG_Administracion` | `GG_Direccion` |
| `Comercial` | `GG_Comercial` | `GG_Direccion` |
| `Produccion` | `GG_Produccion` | `GG_Direccion` |
| `SAT` | `GG_SAT` | — |
| `Comun` | `GG_Direccion`, `GG_Administracion` | los cinco grupos globales |

Esto genera los grupos locales de dominio: `DL_Direccion_M`, `DL_Administracion_M`, `DL_Administracion_L`, `DL_Comercial_M`, `DL_Comercial_L`, `DL_Produccion_M`, `DL_Produccion_L`, `DL_SAT_M`, `DL_Comun_M` y `DL_Comun_L`.

La matriz es una propuesta del diseño, pensada para que existan accesos permitidos y denegados que probar en la Entrega 3. Puede modificarse sin cambiar la estructura.

### 2.5 Usuarios y equipos: estrategia de nombres

| Objeto | Convención | Ejemplo |
|---|---|---|
| Usuario | `nombre.apellido`, sin tildes, máximo 20 caracteres | `marta.soler` |
| Cuenta administrativa | `adm.` + nombre | `adm.marta` |
| Equipo cliente | `PC-<DEP>-<NN>` (DEP: DIR, ADM, COM, PRO, SAT) | `PC-COM-01` |
| Servidor | `DC` + número para controladores | `DC01`, `DC02` |
| Grupo | `GG_` / `DL_` (apartado 2.4) | `GG_Comercial` |

El nombre de un equipo no puede superar 15 caracteres (límite NetBIOS). **Excepción:** el primer controlador, que en la documentación se denomina DC01, conserva su nombre de equipo real, `WIN-HJM7O5FK7JF`, generado por Windows: al ser ya un controlador de dominio con los roles de maestro de operaciones, no se renombra (apartado 3.2). DC02 sí seguirá la convención. Los usuarios son **ficticios**. Para la Entrega 2 se prevén al menos dos usuarios por departamento, de modo que existan pruebas de inicio de sesión con usuarios de grupos distintos.

### 2.6 Direccionamiento y DNS

El laboratorio ya utiliza la red **192.168.34.0/24**, con la puerta de enlace en **192.168.34.3**. Esa puerta de enlace es la máquina MikroTik (apartado 3.1), que conecta la red interna `asir_lab` con la red del anfitrión.

| Elemento | Dirección | Estado |
|---|---|---|
| Puerta de enlace (MikroTik) | 192.168.34.3 | existente |
| DC01 | 192.168.34.21 | existente |
| DC02 | 192.168.34.22 | prevista (Entrega 3) |
| Cliente Windows 11 Home (no unible) | 192.168.34.100 | existente |
| Clientes Windows 11 compatibles | 192.168.34.101 y 192.168.34.102 | previstas (Entrega 2) |

- **DNS de los clientes:** solo el servidor DNS del dominio (192.168.34.21; más adelante también 192.168.34.22). Los servidores DNS públicos no conocen el dominio ni los registros SRV, por lo que **no deben figurar en los clientes del dominio**.
- **DNS del propio DC01:** como primer controlador y servidor DNS, se apunta a sí mismo (así está configurado: 127.0.0.1 y ::1). Microsoft publica recomendaciones sobre la configuración DNS de los controladores que son también servidores DNS, que se aplicarán al incorporar DC02 en la Entrega 3.
- **Reenviadores:** DC01 resolverá los nombres de internet reenviando a servidores DNS públicos (1.1.1.1 y 8.8.8.8), que los clientes ya alcanzan a través de la puerta de enlace.
- **Zonas:** la zona directa `asirlab.lan` y la zona `_msdcs.asirlab.lan` ya existen y están integradas en AD. De las zonas inversas solo existen las creadas automáticamente (0, 127 y 255); **no existe la zona inversa de la red del laboratorio**, por lo que se creará la zona `34.168.192.in-addr.arpa`.

### 2.7 Un controlador de dominio con una sola interfaz de red

La VM del servidor tiene configuradas en VirtualBox **dos** interfaces: una NAT y otra en la red interna `asir_lab` (apartado 3.1). Un controlador con varias interfaces ("multihomed") puede registrar en el DNS direcciones que no corresponden a la red del dominio, y Microsoft documenta problemas de comunicación y de resolución por esa causa. **Decisión:** DC01 debe usar **una sola interfaz activa**, la de la red interna `asir_lab` (192.168.34.21), y salir a internet por la puerta de enlace 192.168.34.3. Como DC01 ya es controlador, esa interfaz se comprobará y se desactivará mediante un cambio controlado, con su punto de retorno (tarea 7).

### 2.8 Roles de cada VM y recursos

**Equipo anfitrión (dato aportado):** AMD Ryzen 5 3400G, 4 núcleos y 8 hilos con AMD-V, 16 GB de RAM, con unos 520 GB libres en la partición donde se almacenan las máquinas virtuales.

**Mínimos oficiales de referencia:**
- Windows Server 2025 con Desktop Experience: 2 GB de RAM como mínimo y 4 GB recomendados; 32 GB de disco como mínimo absoluto.
- Windows 11: 4 GB de RAM, 2 núcleos y 64 GB de disco.

| VM | Rol | RAM actual | RAM propuesta | vCPU | Disco |
|---|---|---|---|---|---|
| MikroTik | Puerta de enlace y salida a internet | 256 MB | 256 MB | no indicado en la captura | 2 GB |
| DC01 | Primer controlador de `asirlab.lan` (ya existente): AD DS y DNS | 2048 MB | **4096 MB** | 2 | 50 GB |
| Cliente Windows 11 Home | Equipo no unible (prueba negativa y acceso SMB con credenciales) | 3072 MB | 3072 MB | 2 | 80 GB |
| Clientes Windows 11 compatibles (2) | Unión al dominio y pruebas de inicio de sesión | — | **4096 MB** | 2 | 64 GB o más |
| DC02 | Segundo controlador (Entrega 3) | — | 4096 MB con escritorio; 2048 MB si es Server Core | 2 | 40 a 60 GB |

**Ajustes respecto a la situación actual:**
- **DC01 pasa de 2 GB a 4 GB**: es el mínimo del fabricante con escritorio, y con AD DS y DNS en ejecución el margen de 2 GB es insuficiente.
- **Los clientes compatibles usan 4 GB**: el mínimo de Windows 11. El cliente Home actual funciona con 3 GB y no se modifica, ya que se usará poco.
- **Disco adicional de DC01**: para los recursos compartidos (Entrega 3) y para las copias de seguridad (Entrega 4) conviene añadir discos virtuales aparte; una copia no debe residir en el mismo disco que lo que protege.

**Máquinas encendidas simultáneamente (estimación):**

| Fase | Máquinas encendidas | RAM de las VM | Margen para el anfitrión |
|---|---|---|---|
| Entrega 1 y 2 (un cliente a la vez) | MikroTik + DC01 + 1 cliente | 8,25 GB | unos 7,7 GB |
| Entrega 3 | MikroTik + DC01 + DC02 + 1 cliente | 12,25 GB (10,25 GB con DC02 Server Core) | unos 3,7 GB (5,7 GB) |

No se encenderán a la vez los dos clientes compatibles junto con ambos controladores: sumarían 16 GB y dejarían sin memoria al anfitrión. La unión de los dos clientes se hace de forma secuencial. Si en algún momento los recursos no permiten una ampliación, se documentará como N/C y se propondrá una prueba viable, como indica el enunciado.

Los vCPU asignados a las máquinas Windows (2 por VM, máximo 6 en ejecución) caben en los 8 hilos del anfitrión.

### 2.9 Servicios sobre los controladores y limitación

DC01 alojará AD DS y DNS (y, más adelante, los recursos SMB). Con solo dos servidores, **los recursos compartidos residirán en un controlador de dominio**, lo cual no es la configuración ideal para una empresa real, donde se recomendaría un servidor de archivos miembro. Se asume como limitación del laboratorio y se refleja en la OU `Servidores` como vía de crecimiento.

---

## 3. Estado anterior, decisiones y configuración aplicada

### 3.1 Estado inicial registrado (ejecutado: lectura, 2026-11-30)

| Elemento | Dato observado | Evidencia |
|---|---|---|
| Servidor | Windows Server 2025 Standard Evaluation, Desktop Experience (tarea 1) | `evidencies/01/2026-11-30_edicion-A-computerinfo-dism.png` |
| Nombre del servidor | `WIN-HJM7O5FK7JF` (nombre generado por Windows, sin renombrar) | `evidencies/01/2026-11-30_ipconfig-dc01.png` |
| Sufijo DNS principal | `asirlab.lan` | idem |
| Roles instalados | Servicios de dominio de Active Directory, Servidor DNS, servicios de archivos, consola de directivas de grupo, herramientas RSAT de AD y DNS, instalador de Windows Admin Center | `evidencies/01/2026-11-30_roles-instalados-dc01.png` |
| Pertenencia al dominio | Dominio `asirlab.lan`, `PartOfDomain` verdadero, `DomainRole` 5 (controlador de dominio principal); servicios NTDS, DNS y Netlogon en ejecución | `evidencies/01/2026-11-30_dominio-rol-servicios.png` |
| Dominio | Nombre `asirlab`, DNS `asirlab.lan`, NetBIOS `ASIRLAB`, bosque `asirlab.lan`, nivel funcional `Windows2025Domain`; un único controlador, que ejerce de maestro de infraestructura, emulador de PDC y maestro de RID | `evidencies/01/2026-11-30_dominio-get-addomain.png` (se ha ocultado el SID y el GUID del dominio) |
| DNS | Zonas `asirlab.lan` y `_msdcs.asirlab.lan` (principales e integradas en AD) y las zonas inversas automáticas 0, 127 y 255; sin zona inversa de 192.168.34.0/24 | `evidencies/01/2026-11-30_dns-zonas.png` |
| Red del servidor | 192.168.34.21/24, puerta de enlace 192.168.34.3, DHCP desactivado, DNS 127.0.0.1 y ::1 | idem |
| VM del servidor en VirtualBox | 2048 MB, 2 procesadores, disco de 50 GB; adaptador 1 NAT y adaptador 2 en red interna `asir_lab` | `evidencies/01/2026-11-30_vbox-dc01-configuracion.png` |
| Cliente | Windows 11 Home 23H2; nombre `DESKTOP-0QFI0TG`; 192.168.34.100/24; puerta 192.168.34.3; DHCP desactivado; **DNS 8.8.8.8 y 1.1.1.1** | `evidencies/01/2026-11-30_ipconfig-cliente.png` |
| VM del cliente | 3072 MB, 2 procesadores, TPM 2.0, EFI, disco de 80 GB; solo adaptador en la red interna `asir_lab` | `evidencies/01/2026-11-30_vbox-cliente-configuracion.png` |
| MikroTik | 256 MB; adaptador 1 en modo puente con la interfaz del anfitrión; adaptador 2 en la red interna `asir_lab` | `evidencies/01/2026-11-30_vbox-mikrotik-configuracion.png` |

**Interpretación:**
- El direccionamiento es estático y coherente: servidor, cliente y puerta de enlace comparten la red 192.168.34.0/24.
- La puerta de enlace 192.168.34.3 es la MikroTik, que une la red interna con la del anfitrión.
- El cliente usa servidores DNS públicos. Con esa configuración no podrá localizar el dominio: deberá apuntar a 192.168.34.21 antes de unirse.
- La configuración de VirtualBox muestra dos adaptadores en el servidor, mientras que `ipconfig` solo lista un adaptador de Ethernet con la dirección 192.168.34.21. Por eso, el estado de la interfaz NAT dentro de Windows se comprobará antes de la promoción (apartado 2.7).
- **El dominio y su controlador ya existen.** No hay registro en el repositorio de cuándo ni cómo se promocionó el servidor; el estado se toma de las comprobaciones anteriores, que son la fuente fiable.
- El nombre del servidor es el generado por Windows. Al ser ya un controlador con los roles de maestro de operaciones, no se renombra: es una operación delicada que no aporta nada al funcionamiento del dominio. En la documentación se le denomina DC01.
- La zona inversa de la red del laboratorio no existe y se creará.

### 3.2 Decisiones de diseño

| Aspecto | Decisión |
|---|---|
| Nombre DNS / NetBIOS | `asirlab.lan` / `ASIRLAB` (existentes) |
| Estructura | Un bosque, un dominio, un sitio; DC01 (existente) y DC02 (Entrega 3) |
| OU | `Alcoi` con una OU por departamento (subOU `Usuarios` y `Equipos`) y OU `Administradores`, `Grupos`, `Servidores` y `Pruebas` |
| Permisos | Modelo AGDLP: `GG_<Departamento>` y `DL_<Recurso>_<L/M>` |
| Direccionamiento | Se conserva 192.168.34.0/24; DC02 en .22; clientes compatibles en .101 y .102 |
| DNS de clientes | Únicamente los controladores del dominio |
| DHCP | No se implanta |
| DC01 | Una sola interfaz activa; no se renombra (ya es controlador); 4 GB de RAM |

### 3.3 Configuración aplicada

**Ninguna.** Este documento es un diseño. El ajuste de memoria, la desactivación de la interfaz NAT, la creación de la zona inversa, el cambio del DNS del cliente y la creación de OU, grupos y usuarios se realizarán en la Entrega 2 y se documentarán allí, con su punto de retorno (tarea 7). La promoción del servidor a controlador de dominio no forma parte de esta entrega porque ya está hecha.

---

## 4. Pruebas positivas, negativas e incidencias

Esta tarea es de diseño y no modifica el sistema. Se han realizado únicamente las lecturas del apartado 3.1.

**Observaciones relevantes para la implantación:**
- El dominio responde: los servicios de directorio y DNS están en ejecución en DC01.
- El DNS público del cliente es una configuración incompatible con el dominio. La comprobación práctica (resolución de nombres y comunicación entre cliente y servidor) se realiza en la tarea 6.
- El resultado esperado de la unión del cliente Home sigue siendo negativo (tarea 3).

**Incidencias:** ninguna.

---

## 5. Procedimiento de retorno, riesgos y limitaciones pendientes

**Retorno:** no procede, al no haber cambios. Antes de cualquier cambio de la Entrega 2 se preparará una copia y un punto de retorno (tarea 7).

**Riesgos del diseño:**
- **Nombre del dominio:** `asirlab.lan` no sigue la práctica recomendada (subdominio registrado) y es difícil de cambiar al estar ya creado. Se acepta al ser un laboratorio aislado.
- **Contenido existente del directorio:** este documento no recoge qué OU, usuarios o grupos contiene ya el dominio; el diseño propone una estructura y su implantación respetará lo que exista.
- **Recursos del anfitrión:** 16 GB obligan a no encender todas las máquinas a la vez. Si se supera ese límite, se documentará como N/C.
- **Recursos en un controlador de dominio:** limitación descrita en el apartado 2.9.

**Limitaciones y su motivo:**
- Las guías de Microsoft sobre nombres de dominio y sobre controladores con varias interfaces proceden de documentación archivada y antigua (entre ellas, Windows 2000 y Windows Server 2003/2008). Se utilizan como criterio general, no como especificación de Windows Server 2025.
- El modelo AGDLP se ha consultado en fuentes no oficiales que lo describen como recomendación de Microsoft.
- La estructura de OU, los nombres, la matriz de acceso y la asignación de memoria son **elaboración propia** a partir del enunciado y de los datos del laboratorio; no proceden de una norma.
- Las cifras de memoria simultánea del apartado 2.8 son una estimación; no se ha medido el consumo real.
- La memoria total del anfitrión (16 GB) es un dato aportado y no figura en las capturas.
- No hay registro de cuándo ni cómo se creó el dominio, ni se ha inventariado su contenido (OU, usuarios, grupos, equipos); solo se han registrado las propiedades del dominio y de DNS del apartado 3.1.

---

## 6. Fuentes oficiales, URL, versión y fecha de consulta

Consultadas el **2026-11-30**.

**Microsoft:**
- Consideraciones sobre nombres de dominio de Active Directory (TechNet Wiki, archivado): https://learn.microsoft.com/en-us/archive/technet-wiki/17974.active-directory-domain-naming-considerations
- Buenas prácticas para nombres internos de dominio y de red (TechNet Wiki, archivado): https://learn.microsoft.com/en-us/archive/technet-wiki/34981.active-directory-best-practices-for-internal-domain-and-network-names
- Asignación del nombre del dominio raíz del bosque (TechNet, Windows Server 2003): https://technet.microsoft.com/en-us/library/cc738121(WS.10).aspx
- Nombre del dominio de Active Directory en Windows EBS; `.internal` frente a `.local` (Microsoft Learn, versión anterior): https://technet.microsoft.com/library/cc768588(v=ws.10)
- Controladores de dominio con varias interfaces y registro DNS no deseado (Microsoft Learn): https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/unwanted-nic-registered-dns-mulithomed-dc
- La comunicación de AD falla en controladores con varias interfaces, KB 272294 (Windows 2000): https://support.microsoft.com/kb/272294
- Buenas prácticas de configuración DNS del cliente (Microsoft Learn): https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/best-practices-for-dns-client-settings
- Requisitos de hardware de Windows Server (Microsoft Learn): https://learn.microsoft.com/en-us/windows-server/get-started/hardware-requirements?tabs=cpu
- Requisitos de Windows 11 (Microsoft Learn): https://learn.microsoft.com/windows/whats-new/windows-11-requirements

**Fuentes complementarias no oficiales:**
- AGDLP (Wikipedia): https://en.wikipedia.org/wiki/AGDLP
- AGDLP explicado (ManageEngine): https://www.manageengine.com/products/ad-manager/blog/what-is-agdlp.html
- Por qué no usar `.local` en un dominio AD (Veeam Community): https://community.veeam.com/blogs-and-podcasts-57/why-using-local-as-your-domain-name-extension-is-a-bad-idea-4828

**Uso de IA:** se ha utilizado la IA para fines de documentación.
