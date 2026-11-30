# Entrega 1 · Ediciones de Windows 11 y unión a dominio

> Estado: **tarea 3 completada** · Última actualización: 2026-11-30
> Esta tarea es de investigación y no modifica ningún equipo.

Este documento corresponde a la **tarea 3** de la Entrega 1: determinar qué ediciones de Windows 11 pueden unirse a un dominio AD DS, indicar que Windows 11 Home no admite la unión tradicional y proponer alternativas de acceso a recursos para los equipos que no puedan unirse. Sigue el guion obligatorio de seis apartados.

---

## 1. Necesidad de la empresa y resultado esperado

La empresa pretende gestionar de forma centralizada los equipos de sus cinco departamentos (Dirección, Administración, Comercial, Producción y SAT) mediante AD DS y directivas de grupo. No todos los equipos Windows 11 que existan o se incorporen podrán unirse al dominio: la edición instalada condiciona esa posibilidad.

La gerencia necesita saber:

1. qué equipos podrán **gestionarse** como miembros del dominio;
2. cuáles **no podrán** unirse y por qué;
3. cómo pueden esos equipos **acceder a los recursos** de la empresa y con qué limitaciones.

**Resultado esperado:** un cuadro de ediciones con su capacidad de unión a dominio, la justificación de la limitación de Windows 11 Home, y un conjunto de alternativas de acceso a recursos valoradas por su coste, seguridad y nivel de control.

---

## 2. Explicación técnica, requisitos y alternativas

### 2.1 Qué implica unir un equipo a un dominio

Un equipo unido a un dominio AD DS dispone de una **cuenta de equipo** en el directorio y mantiene una relación de confianza con los controladores de dominio. Según la documentación de Microsoft sobre las ediciones de Windows cliente, la unión a dominio permite que los equipos se incorporen al dominio de Active Directory, y los equipos unidos admiten la administración mediante directivas de grupo.

Consecuencias prácticas de la unión:

- inicio de sesión con cuentas del directorio;
- aplicación de las directivas de grupo (GPO) de la OU en la que se ubica el equipo;
- aplicación de Windows LAPS, que gestiona la contraseña del administrador local en equipos unidos a Active Directory o a Microsoft Entra;
- administración centralizada.

### 2.2 Ediciones de Windows 11 y unión a dominio AD DS

| Edición | Unión a dominio AD DS | Observaciones |
|---|---|---|
| **Home** | **No** | Orientada a uso doméstico; sin unión a dominio, sin Group Policy y sin unión a Microsoft Entra |
| **Pro** | **Sí** | Edición mínima para la unión a un dominio de Active Directory o a Microsoft Entra ID |
| **Enterprise** | **Sí** | Orientada a grandes organizaciones; se obtiene mediante licenciamiento por volumen |
| **Education** | **Sí** | Ofrece las mismas funciones que Enterprise; disponible mediante licenciamiento académico |
| **Pro Education** | **Sí** | Ofrece las mismas funciones que Pro; disponible mediante licenciamiento académico |

Variantes no contrastadas individualmente: Pro for Workstations, Enterprise LTSC e IoT Enterprise se basan en las ediciones Pro o Enterprise. No se han verificado de forma independiente en las fuentes consultadas ni se han analizado Windows 11 SE ni las instalaciones en modo S.

### 2.3 Por qué Windows 11 Home no admite la unión tradicional

Windows 11 Home no incluye la funcionalidad de unión a un dominio AD DS. La propia documentación de soporte de Microsoft presenta la capacidad de unirse a un dominio o a Microsoft Entra ID como una característica de las ediciones Pro. Tampoco admite la unión a Microsoft Entra: Microsoft indica que las ediciones Home no admiten esa unión, aunque pueden aprovechar parte de sus ventajas mediante el **registro** en Microsoft Entra.

Un equipo Home queda limitado a cuentas locales y cuentas Microsoft, no recibe GPO y no puede ser gestionado por Windows LAPS en el esquema tradicional de AD DS.

### 2.4 Requisitos adicionales para unir un equipo compatible

Que la edición sea compatible es condición necesaria pero no suficiente. Para completar la unión es preciso:

- **Conectividad** con los controladores de dominio.
- **Resolución DNS interna:** antes de unirse, el equipo debe localizar un controlador de dominio mediante DNS, por lo que debe utilizar los servidores DNS internos de la empresa y no servidores públicos. La documentación de Microsoft sobre resolución de problemas de unión indica que ante cualquier fallo de unión debe revisarse primero el DNS.
- **Cuenta con permisos** para crear o asociar la cuenta de equipo en el directorio.
- **Nombre de equipo** conforme a las convenciones de AD y **hora sincronizada** con el dominio (elaboración propia, necesaria para Kerberos).

### 2.5 Alternativas de acceso a recursos para equipos que no pueden unirse

| Alternativa | Descripción | Ventajas | Limitaciones |
|---|---|---|---|
| **A. Actualizar la edición a Pro** | Cambio de edición Home a Pro mediante Microsoft Store o clave de producto; el equipo debe estar activado | Convierte el equipo en gestionable: GPO, LAPS e inicio de sesión de dominio | Requiere adquirir la licencia de actualización |
| **B. Acceso a recursos SMB con credenciales de dominio** | El usuario conecta la unidad de red indicando una cuenta del dominio (`DOMINIO\usuario`) y, opcionalmente, guarda la credencial en el Administrador de credenciales | Sin coste; aprovecha los permisos por grupo ya definidos en el dominio | Sin GPO ni LAPS; sin inicio de sesión de dominio; credencial almacenada en el equipo; actualización manual al cambiar la contraseña |
| **C. Registro en Microsoft Entra** | Opción para Home: conectar una cuenta profesional o educativa sin unir el equipo | Acceso a servicios en la nube de la organización | Requiere directorio en la nube; no sustituye a AD DS ni da acceso a recursos SMB locales por sí misma |
| **D. Acceso remoto a un equipo del dominio** | El equipo Home actúa como cliente de Escritorio remoto contra un equipo o servidor unido al dominio | Los archivos y aplicaciones se usan desde un entorno gestionado | Requiere un equipo anfitrión de Escritorio remoto, que Home no puede ser |
| **E. Sustitución o aprovisionamiento con edición compatible** | Los equipos nuevos se adquieren con Pro, Enterprise o Education | Elimina el problema de raíz | Coste del equipo y de la licencia |

**Detalles de la alternativa B.**
- El nombre de usuario se introduce con el formato `DOMINIO\usuario`.
- Si el equipo no resuelve el nombre del servidor mediante DNS, puede utilizarse la dirección IP.
- Limitación documentada por Microsoft: al conectar con credenciales distintas a dos recursos del **mismo** servidor, Windows puede rechazar la segunda conexión; la solución consiste en utilizar para la segunda la dirección IP del servidor o un alias DNS distinto.
- Debe emplearse una cuenta de usuario con los **mínimos privilegios**, nunca una cuenta administradora.

### 2.6 Comparación de control: equipo unido y no unido

| Capacidad | Equipo unido (Pro, Enterprise, Education) | Equipo no unido (por ejemplo Home) |
|---|---|---|
| Inicio de sesión con cuenta de dominio | Sí | No |
| Directivas de grupo | Sí | No |
| Windows LAPS | Sí | No |
| Acceso a recursos SMB con permisos por grupo | Sí, de forma transparente | Sí, introduciendo credenciales de forma explícita |
| Control centralizado de la configuración | Sí | No |

### 2.7 Valoración para la empresa

- Para los equipos **corporativos**, la opción adecuada es disponer de una edición compatible (alternativas A y E), pues es la única que permite aplicar el modelo de gestión centralizada que persigue el proyecto.
- La alternativa **B** es aceptable como solución **limitada y temporal** para equipos que no puedan actualizarse, con cuentas de mínimos privilegios y asumiendo que esos equipos quedan fuera del control de las GPO.
- Las alternativas **C** y **D** dependen de infraestructura que no forma parte del proyecto (directorio en la nube y servicio de Escritorio remoto) y se citan con carácter informativo.

---

## 3. Estado anterior, decisiones y configuración aplicada

**No se ha aplicado ninguna configuración.** La tarea es de investigación y no se ha modificado ningún equipo.

Decisiones derivadas:

| Aspecto | Decisión | Motivo |
|---|---|---|
| Clientes del laboratorio | Utilizar Windows 11 Pro, Enterprise o Education | Necesarios para la unión al dominio (entrega 2) |
| Windows 11 Home | Se considera equipo no unible | No admite la unión tradicional |
| Acceso para equipos no unibles | Alternativa B como solución limitada; A y E como solución definitiva | Equilibrio entre coste, seguridad y control |

**Comprobación de la edición de un cliente** (procedimiento de referencia, de solo lectura), en PowerShell o en Configuración > Sistema > Acerca de:

```powershell
Get-ComputerInfo | Select-Object WindowsProductName, WindowsEditionId
```

Un valor como `Windows 11 Pro` o `Enterprise` indica que el equipo puede unirse; `Windows 11 Home` indica que no. Esta comprobación se aplicará a los clientes de prueba al conectarlos (tarea 6 y entrega 2).

**Estado del cliente actual:** el único cliente Windows 11 del laboratorio es Home (ver apartado 4), por lo que no puede unirse al dominio.

---

## 4. Pruebas positivas, negativas e incidencias

Esta tarea no modifica el sistema. Se ha comprobado el estado real del cliente Windows 11 que existe actualmente en el laboratorio (solo lectura, ejecutado el 2026-11-30).

| Prueba | Resultado | Evidencia |
|---|---|---|
| Edición del cliente (Configuración > Sistema > Información) | Windows 11 **Home**, versión 23H2, compilación 22631.2861, instalado el 16/11/2026 | `evidencies/01/2026-11-30_cliente-win11-home-edicion.png` |
| Configuración > Cuentas > Acceso a trabajo o escuela | La pantalla ofrece agregar una cuenta de trabajo o escuela mediante «Conectar», sin una opción visible de unión a un dominio local | `evidencies/01/2026-11-30_cliente-win11-home-acceso-trabajo-escuela.png` |

| Cuadro que se abre al pulsar «Conectar» | Solo ofrece introducir una dirección de correo electrónico para configurar una cuenta de trabajo o escuela; no muestra ninguna opción de unión a un dominio local | `evidencies/01/2026-11-30_cliente-win11-home-dialogo-conectar.png` |

**Interpretación.** El cliente actual del laboratorio es Home y, según el apartado 2.3, no puede unirse al dominio AD DS. Las capturas son coherentes con ello: la edición es Home y el cuadro de «Conectar» únicamente permite agregar una cuenta de trabajo o escuela, sin ofrecer la unión a un dominio local. Esa ausencia es una observación sobre lo que muestra la interfaz; el motivo (la edición) se apoya en la documentación citada en el apartado 6. En la primera captura se ha recortado la parte superior (identificador de producto) por no aportar información a la prueba.

**Consecuencia para el laboratorio.** La Entrega 2 exige unir al menos dos equipos Windows 11 compatibles. Este cliente Home se conserva como equipo no unible para demostrar la alternativa B (acceso SMB con credenciales de dominio). Para la unión se necesitan clientes con una edición compatible. Se opta por **Windows 11 Pro**, instalada desde la imagen multiedición que Microsoft ofrece para descarga directa, **sin clave de producto**: el sistema queda sin activar y no se presupone ninguna licencia. Como alternativa, Microsoft ofrece una evaluación de Windows 11 Enterprise de 90 días (apartado 6); su caducidad sería un límite de la evaluación, no un defecto de la configuración.

La prueba positiva (unión de dos clientes compatibles) y la verificación del inicio de sesión con usuarios de grupos distintos se realizan en la entrega 2.

**Incidencias:** el cliente disponible no es compatible con la unión a dominio (ver interpretación).

---

## 5. Procedimiento de retorno, riesgos y limitaciones pendientes

**Retorno:** no procede, al no haber cambios en el sistema.

**Riesgos de las alternativas para equipos no unidos:**
- **Credenciales almacenadas** en equipos fuera del control de la empresa: si el equipo se compromete, la credencial queda expuesta. Se mitiga con cuentas de mínimos privilegios y con la renovación periódica de contraseñas.
- **Ausencia de GPO y de LAPS:** estos equipos no reciben la configuración de seguridad corporativa.

**Limitaciones y su motivo:**
- Las páginas de Microsoft consultadas no ofrecen una única tabla oficial de ediciones y unión a dominio. Por ello el cuadro del apartado 2.2 combina documentación de Microsoft con fuentes complementarias de terceros, indicadas como tales en el apartado 6.
- No se han verificado Windows 11 SE, el modo S ni las variantes Pro for Workstations, Enterprise LTSC e IoT Enterprise.
- Las alternativas C y D requieren infraestructura ajena al proyecto y se describen a título informativo, sin valoración detallada.
- La relación entre inicio de sesión, acceso a recursos y GPO en equipos no unidos del apartado 2.6 es elaboración propia.

---

## 6. Fuentes oficiales, URL, versión y fecha de consulta

Consultadas el **2026-11-30**.

**Microsoft:**
- Ediciones y capacidades de Windows cliente, incluida la unión a dominio y las ediciones Education (Microsoft Learn): https://learn.microsoft.com/en-us/training/modules/explore-windows-editions/2-examine-client-editions-capabilities
- Actualizar de Windows Home a Windows Pro; capacidades de Pro (Soporte de Microsoft): https://support.microsoft.com/kb/12384
- Actualizar mediante Microsoft Store (Soporte de Microsoft): https://support.microsoft.com/help/12384
- Unión a Microsoft Entra durante la primera configuración; las ediciones Home no admiten la unión y sí el registro (Microsoft Learn): https://learn.microsoft.com/en-us/entra/identity/devices/device-join-out-of-box
- Comparativa de Windows 11 para empresas (Microsoft): https://microsoft.com/en-in/windows/business/compare-windows-11
- Resolución de problemas de unión a dominio; DNS (Microsoft Learn): https://learn.microsoft.com/en-us/troubleshoot/windows-server/identity/active-directory-domain-join-troubleshooting-guidance
- Requisitos previos de la unión a dominio (Microsoft Tech Community, blog Ask the Directory Services Team): https://techcommunity.microsoft.com/blog/askds/-/4405860
- Conexión con credenciales distintas a un recurso de red (Microsoft Learn): https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/cannot-connect-to-network-share
- Windows LAPS (Microsoft Learn): https://learn.microsoft.com/en-au/windows-server/identity/laps/laps
- Windows 11 Enterprise, evaluación de 90 días (Microsoft Evaluation Center): https://www.microsoft.com/en-us/evalcenter/evaluate-windows-11-enterprise

**Fuentes complementarias no oficiales:**
- Comparativa de Windows 11 Home y Pro (Windows Central): https://www.windowscentral.com/microsoft/windows-help/windows-11-home-vs-pro-i-use-pro-but-heres-why-most-people-shouldnt-pay-extra
- Ediciones de Windows 11 explicadas (iTechGuides): https://www.itechguides.com/windows-11-editions-explained-home-vs-pro-vs-enterprise-vs-education-vs-se/
- Comparativa de Windows 11 Education, Pro y Enterprise (Universidad de Idaho): https://support.uidaho.edu/TDClient/40/Portal/KB/Article/3417/Windows-11-Education-Windows-11-Pro-and-Windows-11-Enterprise-Comparison-Table

**Uso de IA:** se ha utilizado la IA para fines de documentación.
