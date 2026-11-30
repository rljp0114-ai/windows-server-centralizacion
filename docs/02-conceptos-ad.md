# Entrega 2 · Conceptos de Active Directory

> Estado: **tarea 1 completada** · Última actualización: 2026-11-30
> Esta tarea es de investigación y no modifica ningún equipo.

Este documento corresponde a la **tarea 1** de la Entrega 2: explicar dominio, bosque, controlador de dominio, unidad organizativa (OU), grupo de seguridad y cuenta de equipo. Sigue el guion obligatorio de seis apartados.

---

## 1. Necesidad de la empresa y resultado esperado

La empresa tiene cinco departamentos (Dirección, Administración, Comercial, Producción y SAT) y quiere que cada trabajador tenga **una única identidad** válida en todos sus equipos y servicios, y que el acceso a cada recurso lo controle el servidor, no cada ordenador por separado. Para construirlo hay que dominar seis conceptos que aparecen en todas las tareas posteriores.

**Resultado esperado:** una explicación de cada concepto, de su relación con los demás y de dónde aparecerá en el laboratorio.

---

## 2. Explicación técnica, requisitos y alternativas

### 2.1 Los seis conceptos

| Concepto | Qué es | En la empresa y el laboratorio |
|---|---|---|
| **Dominio** | Contenedor lógico donde se administran usuarios, equipos, grupos y otros objetos. La base de datos con todos los objetos se guarda en cada controlador de dominio. Es también una unidad de administración: el dominio tiene una cuenta Administrador y un grupo Domain Admins, cuyos miembros controlan por defecto todos los objetos | `asirlab.lan` (NetBIOS `ASIRLAB`) |
| **Bosque** | Conjunto de uno o varios dominios que comparten una estructura lógica común, el esquema (definiciones de clases y atributos), la configuración (sitios y replicación) y el catálogo global. Define un único directorio y es el límite de seguridad | Un único bosque con un solo dominio |
| **Controlador de dominio (DC)** | Servidor Windows que ejecuta AD DS y responde a las peticiones de inicio de sesión. Todo dominio necesita al menos uno. Cada DC guarda una copia de la base de datos (el archivo `Ntds.dit`) y **cualquiera puede aceptar cambios**, que se replican a los demás (replicación multimaestro) | `DC01` (Entrega 2) y `DC02` (Entrega 3) |
| **Unidad organizativa (OU)** | Contenedor dentro de un dominio para agrupar objetos con fines administrativos: aplicar directivas de grupo (GPO) o **delegar** la administración. Puede anidarse | `Alcoi` con una OU por departamento y, dentro, `Usuarios` y `Equipos` |
| **Grupo de seguridad** | Colección de usuarios, equipos y otros grupos a la que se **asignan permisos** sobre recursos compartidos. Existe también el grupo de distribución, que solo sirve para listas de correo. Todo grupo tiene un ámbito: local de dominio, global o universal | `GG_<Departamento>` (global, personas) y `DL_<Recurso>_<L/M>` (local de dominio, permisos), modelo AGDLP |
| **Cuenta de equipo** | Cada equipo Windows unido a un dominio tiene su propia cuenta, que funciona como la de un usuario: es una entidad de seguridad con nombre y contraseña. Se crea al unir el equipo (o antes, desde el servidor) y permite que el equipo se autentique ante el DC por un canal seguro | `PC-COM-01` y `PC-ADM-01` |

### 2.2 Cómo se relacionan

```
Bosque: asirlab.lan
 └── Dominio: asirlab.lan
      ├── Controladores de dominio: DC01 (y DC02 más adelante)
      └── OU Alcoi
           ├── OU Comercial ── Usuarios, Equipos   (usuarios, cuentas de equipo)
           ├── OU Administracion ── ...
           └── Grupos: GG_Comercial, DL_Comercial_M, ...
```

**Diferencia clave entre OU y grupo:**
- La **OU sirve para administrar**: sobre ella se enlazan GPO y se delega a quién se permite gestionar los objetos. Un objeto está en una sola OU.
- El **grupo sirve para dar permisos**: se incluye en la lista de control de acceso (ACL) de una carpeta o recurso. Un usuario puede pertenecer a varios grupos.

Por eso el diseño (`docs/01-disseny-domini.md`) organiza el árbol de OU por departamento y los permisos por grupos.

### 2.3 Alternativas consideradas

| Alternativa | Valoración |
|---|---|
| **Grupo de trabajo** (cada equipo con sus propias cuentas) | No centraliza identidades ni permisos: cada equipo habría que configurarlo a mano. Descartada por la necesidad de la empresa |
| **Varios dominios o bosques** | Útil para organizaciones grandes o con límites de seguridad distintos. Para una sola sede es complejidad innecesaria |
| **Permisos asignados a usuarios sueltos** | Cada alta o baja obliga a tocar cada recurso. Se usan grupos para que un cambio de personal sea mover a un usuario de grupo |

---

## 3. Estado anterior, decisiones y configuración aplicada

**Estado anterior:** el servidor `DC01` es un servidor independiente sin dominio (`docs/01-punto-de-retorno.md`, `docs/01-disseny-domini.md`).

**Decisiones:** los conceptos se aplican según el diseño de la tarea 5 de la Entrega 1: un bosque, un dominio, un sitio; OU por departamento; grupos con el modelo AGDLP; equipos con nombre `PC-<DEP>-<NN>`.

**Configuración aplicada:** **ninguna.** Es un documento de explicación.

---

## 4. Pruebas positivas, negativas e incidencias

No se ejecutan pruebas sobre el sistema. Cada concepto se verificará en el laboratorio durante esta entrega con las comprobaciones siguientes, de solo lectura:

| Concepto | Comprobación | Tarea |
|---|---|---|
| Dominio y bosque | `Get-ADDomain`, `Get-ADForest` | 4 |
| Controlador de dominio | `Get-ADDomainController` | 4 |
| OU | `Get-ADOrganizationalUnit -Filter *` | 6 |
| Grupo de seguridad | `Get-ADGroup`, `Get-ADGroupMember` | 6 |
| Cuenta de equipo | `Get-ADComputer -Filter *` | 7 |

**Incidencias:** ninguna.

---

## 5. Procedimiento de retorno, riesgos y limitaciones pendientes

**Retorno:** no procede, al no haber cambios.

**Riesgos:** confundir OU y grupo (se tratan como si fueran equivalentes) lleva a un diseño en el que los permisos dependen de la ubicación del objeto en el árbol.

**Limitaciones:**
- Varias definiciones proceden de páginas archivadas de Microsoft (TechNet), escritas para versiones anteriores de Windows Server. Los conceptos no han cambiado en lo esencial, pero no se ha contrastado cada detalle con Windows Server 2025.
- El modelo AGDLP procede de fuentes no oficiales (`docs/01-disseny-domini.md`).
- La explicación de la diferencia entre OU y grupo, y el esquema de árbol, son elaboración propia a partir de las fuentes.

---

## 6. Fuentes oficiales, URL, versión y fecha de consulta

Consultadas el **2026-11-30**.

**Microsoft:**
- Definir dominios y bosques de AD DS (Microsoft Learn): https://learn.microsoft.com/training/modules/introduction-to-ad-ds/4-define-forests-domains
- Definir AD DS: almacén de datos `Ntds.dit` y esquema (Microsoft Learn): https://learn.microsoft.com/training/modules/introduction-to-ad-ds/2-define-ad-ds
- Modelo lógico de Active Directory: bosque y OU (Microsoft Learn): https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/understanding-the-active-directory-logical-model
- Estructura y tecnologías de almacenamiento de Active Directory (TechNet, archivado): https://technet.microsoft.com/library/cc759186(v=ws.10).aspx
- Dominios y bosques; OU anidadas (TechNet, archivado): https://technet.microsoft.com/en-us/library/cc759073
- Grupos de seguridad de Active Directory: tipos y ámbitos (Microsoft Learn): https://learn.microsoft.com/windows-server/identity/ad-ds/manage/understand-security-groups
- Comprender los grupos: seguridad frente a distribución (TechNet, archivado): https://technet.microsoft.com/de-de/library/dd861330.aspx
- Administrar usuarios y grupos con Active Directory (Microsoft Learn): https://docs.microsoft.com/en-us/learn/modules/manage-users-groups/5-manage-users-groups-using-active-directory
- Cuentas de equipo: son entidades de seguridad (Microsoft Windows 2000 Scripting Guide, TechNet): https://technet.microsoft.com/en-us/library/ee198792.aspx
- Cuentas, [MS-AUTHSOD] 1.1.1.2 (Microsoft Learn): https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-authsod/5bb3e0c3-f6c1-4e2c-8c6d-0f54553b4ed9
- Entender las cuentas de equipo; creación al unir el equipo (TechNet, archivado): https://technet.microsoft.com/en-us/library/cc731641.aspx
- Unir un equipo a un dominio (Microsoft Learn): https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/join-computer-to-domain

**Fuentes complementarias no oficiales:**
- Qué es un dominio de Active Directory (TechTarget): https://www.techtarget.com/it-infrastructure/definition/What-is-Active-Directory-Domain-AD-Domain
- Canal seguro entre equipo y controlador (O'Reilly, *Active Directory Cookbook*): https://www.oreilly.com/library/view/active-directory-cookbook/9781449361419/ch08.html

**Uso de IA:** se ha utilizado la IA para fines de documentación.
