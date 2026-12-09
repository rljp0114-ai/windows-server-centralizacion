# Windows Server 2025 · Centraliza, protege y verifica

Proyecto individual de ASIX (CIP FP Batoi · Alcoi). Transformar el Windows Server 2025 del laboratorio en una infraestructura que gestione identidades, equipos y recursos de forma coherente y segura para una empresa con una única sede en Alcoi (Dirección, Administración, Comercial, Producción y SAT).

> Todos los datos son ficticios. Entorno: máquinas virtuales.

> **Enunciado vigente (9/12/2026): «Fortalesa digital».** Nombres, red y dominio cambian respecto a «Naix un sistema». Ver `docs/00-adaptacion-enunciado-fortalesa.md`; hasta completar la adaptación, los documentos `01-*` y `02-*` describen el diseño anterior (`asirlab.lan`).

## Estado de las entregas

| Entrega | Reto | Estado |
|---|---|---|
| 1 | Auditoría y diseño | Tareas 1 a 7 y ampliación Apte+ (administración gráfica frente a Server Core) completadas. Tareas: 1 (edición y modalidad del servidor), 2 (funciones de los servicios), 3 (ediciones de Windows 11 y unión a dominio), 4 (integración de Linux y macOS), 5 (diseño del dominio), 6 (comunicación y resolución de nombres) y 7 (copia y punto de retorno) |
| 2 | Dominio y autenticación | En curso. Tareas 1 a 3 (teoría: conceptos de AD, DNS/Kerberos/LDAP/NTLM, políticas de cuenta) documentadas en `docs/02-*.md`; las tareas 4 a 9 son prácticas en el laboratorio. Clientes `PC-COM-01` y `PC-ADM-01` (Windows 11 Pro) preparados con instantánea `limpio-sin-dominio`. `DC01` promovido a primer controlador de `asirlab.lan` con DNS integrado (tareas 4 y 5; tres incidencias abiertas, ver `docs/02-implantacio-ad.md`) |
| 3 | Redundancia y administración (DC02, GPO, SMB, LAPS) | Pendiente |
| 4 | Seguridad y recuperación | Pendiente |

## Entorno

| Máquina | Rol | Nombre | IP | Notas |
|---|---|---|---|---|
| VM1 | Windows Server 2025 Standard Evaluation, Desktop Experience (DC01) | DC01 (VM nueva, sin dominio; instantánea `limpio-sin-AD`) | 192.168.34.21 | Direccionamiento heredado de «Naix un sistema». La evaluación dura 180 días desde la instalación (30/11/2026). Ver `docs/01-disseny-domini.md`. |
| VM2 | Windows Server 2025 (DC02) | DC02 | 192.168.34.22 | Se crea en la entrega 3 |
| VM3 | Windows 11 Home 23H2 (cliente actual, no unible al dominio) | DESKTOP-0QFI0TG | 192.168.34.100 | Se conserva como equipo no unible (prueba negativa y acceso SMB con credenciales). Ver `docs/01-clientes-windows-11.md`. |
| VM4 | Windows 11 compatible (Pro, Enterprise o Education) | PC-COM-01 y PC-ADM-01 (previstos) | 192.168.34.101 y .102 (previstas) | La entrega 2 exige al menos dos clientes compatibles; se prevé una VM con Windows 11 Enterprise de evaluación y su clon |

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
