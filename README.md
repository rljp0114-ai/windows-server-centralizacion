# Windows Server 2025 · Centraliza, protege y verifica

Proyecto individual de ASIX (CIP FP Batoi · Alcoi). Transformar el Windows Server 2025 del laboratorio en una infraestructura que gestione identidades, equipos y recursos de forma coherente y segura para una empresa con una única sede en Alcoi (Dirección, Administración, Comercial, Producción y SAT).

> Todos los datos son ficticios. Entorno: máquinas virtuales.

> **Enunciado vigente: «Fortalesa digital» (9/12/2026).** La práctica y el método de trabajo siguen igual; cambian la red, el dominio y las máquinas (puesto 34: red `192.168.34.0/24`, dominio `asix34.local`). Ver `docs/00-adaptacion-enunciado-fortalesa.md`.

## Estado de las entregas

| Entrega | Reto | Estado |
|---|---|---|
| 1 | Auditoría y diseño | Tareas 1 a 7 y ampliación Apte+ (administración gráfica frente a Server Core) completadas. Tareas: 1 (edición y modalidad del servidor), 2 (funciones de los servicios), 3 (ediciones de Windows 11 y unión a dominio), 4 (integración de Linux y macOS), 5 (diseño del dominio), 6 (comunicación y resolución de nombres) y 7 (copia y punto de retorno). Con el enunciado nuevo se ajustan la red, el dominio y las máquinas (`docs/01-disseny-domini.md`) y se rehace el inventario (`docs/01-fase1-inventario.md`) |
| 2 | Dominio y autenticación | En curso. Tareas 1 a 3 (teoría: conceptos de AD, DNS/Kerberos/LDAP/NTLM, políticas de cuenta) documentadas en `docs/02-*.md`; las tareas 4 a 9 son prácticas en el laboratorio. Los dos clientes Windows 11 Pro (`PC-COM-01` y `PC-ADM-01`, que pasan a llamarse `CLIWIN01` y `CLIWIN02`) están preparados con la instantánea `limpio-sin-dominio`. `DC01` se promovió a primer controlador de `asirlab.lan` (tareas 4 y 5, ver `docs/02-implantacio-ad.md`); con el enunciado nuevo el dominio es `asix34.local` y esa práctica se rehace. |
| 3 | Redundancia y administración (DC02, GPO, SMB, LAPS) | Pendiente |
| 4 | Seguridad y recuperación | Pendiente |

## Entorno

Puesto 34. Red `192.168.34.0/24`, puerta `192.168.34.1`, dominio `asix34.local`, NetBIOS `ASIX34`. El anfitrión es Linux Mint 22.3 con VirtualBox.

| Equipo | Rol | IP objetivo | Situación actual |
|---|---|---|---|
| SERCOM | Servidor de comunicaciones (RouterOS CHR: WAN en NAT y LAN interna `asir_lab`) | 192.168.34.1 | Configurado con `192.168.34.1/24`; la VM antigua `Mikrotik` queda apagada |
| DC01 | Windows Server 2025 Standard Evaluation, Desktop Experience; AD DS y DNS | 192.168.34.11 | Hoy `192.168.34.21` y promovido a `asirlab.lan`; se rehace como `asix34.local`. La evaluación dura 180 días desde la instalación (30/11/2026) |
| DC02 | Windows Server 2025 Server Core; AD DS y DNS (entrega 3) | 192.168.34.12 | No creado |
| SERNAS | TrueNAS | 192.168.34.21 | VM existente |
| CLIWIN01 | Windows 11 Pro; estación de administración | 192.168.34.101 | Hoy `PC-COM-01` |
| CLIWIN02 | Windows 11 Pro; cliente de contraste | 192.168.34.102 | Hoy `PC-ADM-01` |
| CLILIN01 | Debian con escritorio | 192.168.34.121 | A instalar |

La VM Windows 11 Home (`DESKTOP-0QFI0TG`, `192.168.34.100`) no figura en el enunciado nuevo; ver `docs/01-clientes-windows-11.md`. Inventario completo en `docs/01-fase1-inventario.md`.

## Estructura

- `docs/`: un documento por entrega (guion de 6 apartados).
- `tecnologias/`: un documento técnico por tecnología (AD DS, DNS, GPO, SMB, LAPS...).
- `scripts/powershell/`: scripts reproducibles.
- `diagramas/`: esquemas de red, dominio y OU.
- `evidencies/01..04/`: capturas y salidas de comandos, fechadas e interpretadas.

## Convenciones

- Cada evidencia se nombra `AAAA-MM-DD_tema.png/txt` y se enlaza desde el documento correspondiente.
- Marcar siempre qué está **ejecutado**, **simulado** o **pendiente**. Si no hay recursos, indicar **N/C** y proponer una prueba al profesorado.
- Commits pequeños y con mensaje descriptivo (por ejemplo `E2: promociona DC01 y verifica DNS`).
- Nunca contraseñas, claves, tokens, exportaciones del directorio ni datos reales.
- Si se ha usado IA, indicarlo al final del documento correspondiente.
