# Entrega 1 · Integración de Debian/Linux y macOS en una red basada en AD

> Estado: **tarea 4 completada** · Última actualización: 2026-11-30
> Esta tarea es de estudio y no modifica ningún equipo.

Este documento corresponde a la **tarea 4** de la Entrega 1: estudiar cómo pueden integrarse Debian u otras distribuciones GNU/Linux (realmd, SSSD o Winbind, según el caso) y macOS en una red basada en Active Directory, distinguiendo **inicio de sesión**, **acceso SMB** y **administración por GPO**. Sigue el guion obligatorio de seis apartados.

---

## 1. Necesidad de la empresa y resultado esperado

La empresa gestiona su red con AD DS, pero es habitual que en un entorno real convivan equipos que no son Windows: un servidor o estación Debian en Producción o en SAT, o portátiles Mac en Dirección o Comercial. La gerencia necesita saber qué se puede esperar de esos equipos si se incorporan al dominio, para decidir si se admiten y con qué limitaciones.

**Resultado esperado:** una explicación, para cada sistema, de qué se consigue en cada uno de los tres planos (identidad, recursos compartidos y administración), qué herramienta se usa y qué no es posible, con una recomendación para el proyecto.

---

## 2. Explicación técnica, requisitos y alternativas

### 2.1 Los tres planos que deben distinguirse

Integrar un equipo «en AD» no es una única acción. Son tres capacidades independientes, y que una funcione no implica que lo hagan las otras:

| Plano | Pregunta que responde | Ejemplo en la empresa |
|---|---|---|
| **Inicio de sesión** | ¿Puede el usuario entrar al equipo con su cuenta del dominio? | María, de Administración, entra con su usuario corporativo |
| **Acceso SMB** | ¿Puede el equipo usar las carpetas compartidas del servidor con los permisos del dominio? | Acceder a la carpeta del departamento Comercial |
| **Administración por GPO** | ¿Puede el servidor imponer configuración al equipo mediante directivas de grupo? | Bloquear la pantalla a los 10 minutos |

En un cliente Windows 11 compatible los tres planos funcionan de forma nativa. En Linux y macOS **solo los dos primeros** se resuelven con herramientas del propio sistema; el tercero tiene un alcance muy limitado o nulo, como se detalla a continuación.

### 2.2 Requisitos comunes a Linux y macOS

- **DNS interno.** Igual que en Windows, el equipo debe localizar los controladores de dominio mediante los registros DNS del dominio. Las guías de realmd comprueban la existencia de los registros SRV (por ejemplo `_ldap._tcp`) como paso previo a la unión.
- **Cuenta con permisos** para crear la cuenta de equipo en el dominio.
- **Hora sincronizada** con el dominio, necesaria para Kerberos (elaboración propia; la tolerancia habitual de Kerberos es de unos cinco minutos).
- **Nombre de equipo** válido. Apple advierte, por ejemplo, de que un nombre con guion puede impedir el enlace con el dominio.

### 2.3 Debian y otras distribuciones GNU/Linux

#### Componentes

| Componente | Función |
|---|---|
| **realmd** (`realm`) | Herramienta de alto nivel que descubre el dominio, determina qué software usar y realiza la unión; genera la configuración de SSSD |
| **adcli** | Realiza la unión efectiva: crea la cuenta de equipo en AD |
| **SSSD** | Servicio que obtiene identidades y autentica a los usuarios del dominio (Kerberos y LDAP), con caché y soporte sin conexión |
| **Winbind** (paquete Samba) | Alternativa a SSSD para integrar el equipo en el dominio |
| **Kerberos** (`krb5`) | Protocolo de autenticación que usa el dominio |

#### SSSD o Winbind

La documentación de Red Hat indica que SSSD es el componente recomendado para conectar un sistema Linux con Active Directory, y que Winbind solo debe preferirse en casos concretos: si el parque ya usa Winbind, si el entorno todavía necesita NTLM (SSSD no lo admite), o si se requiere una función que SSSD no cubre, como las confianzas entre bosques conectadas directamente. Para una empresa de un solo dominio y un solo bosque, **SSSD con realmd** es la opción adecuada.

#### Procedimiento de referencia (familia Debian)

Los nombres de paquete y el procedimiento proceden de la documentación de Ubuntu, de la misma familia que Debian; no se ha verificado en una Debian concreta:

```bash
sudo apt install sssd-ad sssd-tools realmd adcli
realm discover EMPRESA.LOCAL        # comprobar que el dominio es localizable por DNS
sudo realm join -U administrador EMPRESA.LOCAL
realm list                          # confirmar la unión
id usuario@EMPRESA.LOCAL            # comprobar que se resuelve una identidad del dominio
```

`EMPRESA.LOCAL` es un nombre de ejemplo; el nombre real se fijará en la tarea 5. Para que se cree el directorio personal al primer inicio de sesión, la familia Debian emplea `pam-auth-update` (módulo `mkhomedir`).

#### Qué se consigue en cada plano

- **Inicio de sesión:** sí. Los usuarios del dominio entran con su cuenta, validada por Kerberos mediante SSSD.
- **Acceso SMB:** sí, con dos formas. Con las herramientas `smbclient` o `mount -t cifs` indicando un usuario del dominio y su contraseña; o, si la sesión ya se autenticó con Kerberos, con la opción `sec=krb5` para reutilizar esa credencial. Para que los permisos funcionen, el sistema debe traducir los identificadores de Windows (SID) a los identificadores de Linux (UID y GID), tarea que realiza SSSD.
- **Administración por GPO:** muy limitada. Linux **no aplica las GPO de Windows** como tal. SSSD sí puede leer algunas para controlar **quién puede iniciar sesión** en el equipo:
  - Solo afecta al control de acceso del equipo (derechos como «Permitir inicio de sesión local» o «Denegar inicio de sesión mediante Escritorio remoto»).
  - Solo tiene en cuenta usuarios y grupos en el filtrado de seguridad; ignora los equipos indicados en él.
  - Para dirigir una GPO a un equipo concreto, se recomienda crear una **OU** propia, mover el equipo a ella y vincular la GPO a esa OU.
  - Tiene un modo de prueba (`permissive`) que registra los resultados antes de imponer el modo estricto (`enforcing`).

  Cualquier otra configuración (paquetes, ajustes del sistema, seguridad) debe gestionarse con herramientas propias de Linux, ajenas a AD.

### 2.4 macOS

#### Formas de integración

| Opción | Descripción | Observaciones |
|---|---|---|
| **Enlace directo a AD** (*bind*) | Mediante la utilidad de directorio (Directory Utility) o la orden `dsconfigad`, el Mac se une al dominio. El conector de Active Directory genera los atributos que macOS necesita a partir de los datos de la cuenta en AD | Es el método clásico y sigue documentado por Apple. Con él, macOS aplica las directivas de contraseña del dominio y puede recorrer espacios de nombres DFS |
| **Extensión Kerberos SSO de Apple** | Obtiene el ticket Kerberos de AD **sin enlazar el Mac al dominio**; el usuario entra con una cuenta local y la extensión gestiona su cuenta de AD (incluido el cambio de contraseña y el aviso de caducidad) | Apple recomienda usarla con cuentas locales. Se despliega mediante un perfil de configuración desde una solución MDM |
| **Platform SSO con Microsoft Entra ID** | El Mac inicia sesión con credenciales de Entra y puede obtener tickets Kerberos para recursos de AD local | Requiere un directorio en la nube y MDM; queda fuera del alcance del proyecto |

Distintas fuentes del sector (que son además fabricantes con interés comercial, por lo que se citan con cautela) sostienen que el enlace directo ha ido cayendo en desuso y que la tendencia es la extensión Kerberos o Platform SSO. No se ha encontrado una declaración oficial de Apple en ese sentido.

#### Qué se consigue en cada plano

- **Inicio de sesión:** con el enlace directo, sí, con cuentas de AD (incluidas las «cuentas móviles», que guardan una copia local del perfil). Con la extensión Kerberos, el inicio de sesión sigue siendo local y lo que se obtiene es el inicio de sesión único (SSO) hacia los recursos del dominio.
- **Acceso SMB:** sí, de forma nativa. En Finder, **Ir > Conectarse al servidor** con una dirección del tipo `smb://servidor/recurso`; macOS usa el ticket Kerberos disponible o solicita usuario y contraseña. Esto funciona también en un Mac **no** enlazado, introduciendo credenciales de dominio.
- **Administración por GPO:** **no**. macOS no aplica GPO de Windows. La configuración centralizada se hace con perfiles de configuración mediante una solución MDM. El enlace a AD ofrece algunas opciones avanzadas, pero se configuran con la utilidad de directorio, la orden `dsconfigad` o una carga de tipo «Directory» en un perfil, no con GPO.

### 2.5 Comparación

| Plano | Windows 11 Pro/Enterprise | Debian (realmd + SSSD) | macOS |
|---|---|---|---|
| Inicio de sesión con cuenta de dominio | Sí, nativo | Sí | Sí con enlace directo; con extensión Kerberos, SSO sobre cuenta local |
| Acceso SMB con permisos del dominio | Sí, transparente | Sí (credenciales o Kerberos) | Sí (Finder; Kerberos o credenciales) |
| GPO completas | Sí | **No**; solo control de acceso mediante SSSD | **No** |
| Windows LAPS | Sí | No | No |
| Herramienta de unión | Configuración / `Add-Computer` | `realm join` | Directory Utility / `dsconfigad`, o sin unión (extensión Kerberos) |
| Configuración centralizada alternativa | GPO | Herramientas propias de Linux (ajenas a AD) | Perfiles de configuración mediante MDM |

### 2.6 Valoración para la empresa

- **Windows 11 Pro/Enterprise** debe seguir siendo el estándar para los puestos que requieran control completo.
- Un **Debian**, si se incorpora, puede unirse con realmd y SSSD para que los usuarios inicien sesión y accedan a las carpetas con sus permisos del dominio. Debe asumirse que no recibirá GPO más allá del control de acceso. El enunciado lo contempla como ampliación (Apte+ de la Entrega 2: integrar un Debian con realmd y SSSD y compararlo con Windows 11).
- Un **Mac** puede acceder a los recursos SMB con credenciales de dominio sin ninguna unión, lo que equivale, en la práctica, a la alternativa B del documento de la tarea 3. La extensión Kerberos mejora la experiencia sin necesidad de enlazar el equipo, pero exige MDM, que el proyecto no incluye.

---

## 3. Estado anterior, decisiones y configuración aplicada

**No se ha aplicado ninguna configuración.** La tarea es de estudio y no se ha modificado ningún equipo. El laboratorio no dispone de máquinas Linux ni macOS.

| Aspecto | Decisión | Motivo |
|---|---|---|
| Linux (si se incorpora) | realmd + SSSD, no Winbind | Recomendación del fabricante; el entorno es de un solo dominio y no requiere NTLM |
| Acceso SMB desde Linux | Usuario de dominio con mínimos privilegios, o Kerberos si la sesión ya está autenticada | Los permisos de la carpeta se resuelven por el usuario y sus grupos |
| macOS | No enlazar al dominio; acceso SMB con credenciales de dominio | El proyecto no incluye MDM; evita el enlace, de uso decreciente |
| Administración por GPO | Solo Windows; en Linux, únicamente control de acceso por SSSD | Limitación real de las plataformas (apartados 2.3 y 2.4) |

---

## 4. Pruebas positivas, negativas e incidencias

Esta tarea no genera pruebas técnicas. Si se realiza la ampliación de la Entrega 2 (Debian con realmd y SSSD), se documentarán allí la unión, el inicio de sesión con un usuario del dominio y la prueba negativa con un usuario inexistente o una contraseña incorrecta.

**Incidencias:** ninguna.

---

## 5. Procedimiento de retorno, riesgos y limitaciones pendientes

**Retorno:** no procede, al no haber cambios en el sistema. Si en el futuro se une un equipo Linux o macOS, hay que tener en cuenta que la unión crea una **cuenta de equipo en AD**; para revertirla debe abandonarse el dominio en el equipo (`realm leave` en Linux) y eliminar la cuenta en AD.

**Riesgos:**
- Un equipo Linux o macOS con credenciales de dominio guardadas queda fuera de las GPO, con la misma exposición descrita para los equipos no unidos en el documento de la tarea 3.
- Un fallo de hora o de DNS impide la autenticación Kerberos.

**Limitaciones y su motivo:**
- La documentación de Red Hat consultada corresponde a Red Hat Enterprise Linux 6 y 7, y su lista de plataformas Windows probadas para la integración directa llega hasta Windows Server 2019. **No se ha encontrado en las fuentes consultadas una confirmación explícita de compatibilidad con Windows Server 2025.** Solo podría confirmarse con una prueba real.
- El procedimiento de unión se ha tomado de la documentación de Ubuntu y de recopilaciones de terceros; no se ha verificado en una versión concreta de Debian.
- No se ha determinado una versión concreta de macOS en las fuentes; el comportamiento puede variar entre versiones.
- Las afirmaciones sobre el desuso del enlace de macOS proceden de fabricantes de soluciones de gestión y de foros, no de Apple.
- La tabla comparativa del apartado 2.5 y el límite de la hora de Kerberos son elaboración propia.

---

## 6. Fuentes oficiales, URL, versión y fecha de consulta

Consultadas el **2026-11-30**.

**Linux:**
- Configurar SSSD con Active Directory (documentación de Ubuntu Server): https://documentation.ubuntu.com/server/how-to/sssd/with-active-directory
- Unir un cliente a AD con realmd, RHEL 7, versión 7 (Red Hat): https://docs.redhat.com/documentation/Red_Hat_Enterprise_Linux/7/html/Windows_Integration_Guide/realmd-domain.html
- Integración directa, SSSD y Winbind, RHEL 7 (Red Hat): https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/7/html/windows_integration_guide/summary-direct
- Control de acceso mediante GPO con SSSD, RHEL 7 (Red Hat): https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/7/html/windows_integration_guide/sssd-gpo
- Uso de recursos SMB con SSSD y Winbind, RHEL 7 (Red Hat): https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/7/html/windows_integration_guide/smb-sssd
- SSSD frente a Winbind (blog de Red Hat): https://redhat.com/en/blog/sssd-vs-winbind
- Acceso a recursos Samba desde Linux, `mount -t cifs` y `sec=krb5` (Oracle Linux 6): https://docs.oracle.com/en/operating-systems/oracle-linux/6/admin/access-shares-linux.html

**macOS:**
- Integrar Mac con Active Directory (Apple Platform Deployment): https://support.apple.com/guide/deployment/depd1a7cad1f/web
- Configurar el acceso al dominio en Directory Utility (Apple): https://support.apple.com/guide/directory-utility/diru11f4f748
- Extensión Kerberos de inicio de sesión único (Apple Platform Deployment): https://support.apple.com/guide/deployment/depe6a1cda64/web
- Kerberos SSO hacia Active Directory local con Platform SSO (Microsoft Learn): https://learn.microsoft.com/en-us/entra/identity/devices/device-join-macos-platform-single-sign-on-kerberos-configuration

**Fuentes complementarias no oficiales (fabricantes y foros):**
- Enlace de macOS a Active Directory y alternativas (Jamf): https://www.jamf.com/blog/jamf-connect-replacement-for-ad-binding
- Unir macOS a Active Directory (JumpCloud): https://jumpcloud.com/blog/how-to-join-macos-to-active-directory
- Las GPO no se extienden a macOS ni Linux (JumpCloud): https://jumpcloud.com/blog/mac-management-policies

**Uso de IA:** se ha utilizado la IA para fines de documentación.
