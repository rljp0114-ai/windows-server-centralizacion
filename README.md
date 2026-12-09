# Windows Server 2025 · Centraliza, protege y verifica

Proyecto individual de ASIX (CIP FP Batoi · Alcoi). Transformar el Windows Server 2025 del laboratorio en una infraestructura que gestione identidades, equipos y recursos de forma coherente y segura para una empresa con una única sede en Alcoi (Dirección, Administración, Comercial, Producción y SAT).

> Todos los datos son ficticios. Entorno: máquinas virtuales.

> **Enunciado vigente (9/12/2026): «Fortalesa digital».** Nombres, red y dominio cambian respecto a «Naix un sistema». Ver `docs/00-adaptacion-enunciado-fortalesa.md`; hasta completar la adaptación, los documentos `01-*` y `02-*` describen el diseño anterior (`asirlab.lan`).

## Estado por fases

Práctica formativa «Fortalesa digital» (no calificable; las evidencias son el cuaderno de trabajo). Las fases equivalen a las cuatro entregas anteriores y mantienen la numeración de `docs/`. Detalle y plan en `docs/00-adaptacion-enunciado-fortalesa.md`.

| Fase | Contenido | Estado |
|---|---|---|
| 1 | Investigar, inventariar y preparar (host, VM, adaptadores, nombres, IP, recursos) | Documentación hecha con el enunciado anterior (`docs/01-*.md`); se adapta a nombres, IP y dominio nuevos e inventario completo |
| 2 | Identidades y DC01 (`asix34.local`, OU `ThinkLab`, usuarios, grupos, política de cuenta, unión de CLIWIN01 y CLIWIN02) | Teoría hecha (`docs/02-conceptos-ad.md`, `02-dns-kerberos-ldap-ntlm.md`); la práctica realizada usó `asirlab.lan` y se rehace con el dominio nuevo |
| 3 | DC02 Server Core, RSAT/WAC, replicación, tres GPO, datos (SERNAS o DC01), SMB/NTFS, LAPS | No iniciada |
| 4 | Controles de seguridad, auditoría, Windows Hello, revisión final | No iniciada |

## Entorno

Puesto 34. Red `192.168.34.0/24`, puerta `192.168.34.1`, dominio `asix34.local`, NetBIOS `ASIX34`.

| Equipo | Rol según el enunciado | IP objetivo | Situación actual del laboratorio |
|---|---|---|---|
| SERCOM | Servidor de comunicaciones (WAN NAT + LAN) | 192.168.34.1 | Por definir: VM MikroTik (hoy .3) cuya IP se cambia; ver `docs/00-adaptacion-enunciado-fortalesa.md` |
| DC01 | Windows Server 2025, AD DS y DNS | 192.168.34.11 | Hoy .21 y promovido a `asirlab.lan`; se rehace |
| DC02 | Windows Server 2025 Server Core (fase 3) | 192.168.34.12 | No creado |
| SERNAS | TrueNAS | 192.168.34.21 | No creado |
| CLIWIN01 | Windows 11 Pro; estación de administración | 192.168.34.101 | Hoy `PC-COM-01` (.101) |
| CLIWIN02 | Windows 11 Pro; cliente de contraste | 192.168.34.102 | Hoy `PC-ADM-01` (.102) |
| CLILIN01 | Debian con escritorio | 192.168.34.121 | No creado |

La VM Windows 11 Home (`DESKTOP-0QFI0TG`) no figura en el enunciado nuevo.

## Estructura

- `docs/`: un documento por tarea o grupo de tareas, con la plantilla `docs/_plantilla.md` (cuaderno de trabajo).
- `tecnologias/`: un documento técnico por tecnología (AD DS, GPO, SMB, LAPS...).
- `scripts/powershell/`: scripts reproducibles.
- `diagramas/`: esquemas de red, dominio y OU.
- `evidencies/01..04/`: capturas y salidas de comandos, fechadas e interpretadas.

## Modo de trabajo

1. **Investigar antes de configurar:** qué es, para qué sirve, de qué depende, riesgo, cómo verificar y cómo deshacer, con palabras propias y al menos una fuente oficial (título, URL, versión, fecha de consulta).
2. **Contrastar con el profesorado** las dudas que bloqueen y los avisos del asistente; cualquier desviación de nombres, red, departamentos, mínimos de seguridad o DC02 Server Core se pacta.
3. **Implantar y probar con cuentas ficticias:** estado inicial (valor anterior anotado antes de cambiar), cambio, resultado esperado, resultado real y retorno. No hay número fijo de capturas.
4. **Autoevaluación de la fase** y corrección de errores antes de añadir dependencias nuevas.
5. **Cierre:** marcar qué está comprobado, qué solo investigado y qué pendiente.
6. Tras cada tarea se explica en lenguaje llano qué se ha hecho y qué ha cambiado en git.

Fuera del alcance: crear zonas o registros DNS, configurar DHCP, NAT o NTP, y las reglas del router (los facilita o revisa el profesorado). Después de promocionar, el dominio no se elimina ni se renombra como prueba.

## Convenciones

- Cada evidencia se nombra `AAAA-MM-DD_tema.png/txt` y se enlaza desde el documento correspondiente.
- Estado de cada elemento: **comprobado**, **solo investigado** o **pendiente**. Si no hay recursos, indicar **N/C** y proponer una prueba al profesorado.
- Commits pequeños y con mensaje descriptivo (por ejemplo `F2: promociona DC01 y verifica DNS`).
- Nunca contraseñas, claves, tokens, DSRM, tickets, exportaciones del directorio ni datos reales; SID, GUID, Product ID y rutas del host se ocultan y se verifica visualmente.
- Las comprobaciones de acceso se hacen con sesiones nuevas de usuario estándar, no con sesión administrativa.
- Si se ha usado IA, indicarlo al final del documento correspondiente.
