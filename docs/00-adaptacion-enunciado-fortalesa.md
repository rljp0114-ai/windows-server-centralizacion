# Adaptación al enunciado «Fortalesa digital»

> Estado: **análisis completado, adaptación pendiente de las decisiones del apartado 6** · Fecha: 2026-12-09
> Origen: práctica formativa individual «Fortalesa digital · Dominios, accesos y seguridad», CIP FP Batoi, curso 2026-2027 (documento facilitado por el profesorado, 28 páginas). El documento no se incluye en el repositorio.

## 1. Qué cambia en el planteamiento

- La práctica es **formativa y no calificable**: sin nota, sin entregas parciales obligatorias y sin número fijo de capturas. Las evidencias son un cuaderno de trabajo.
- Mantiene **cuatro fases**, que equivalen a las cuatro entregas anteriores (fase 1 = entrega 1, etc.). La numeración de `docs/` se conserva.
- Cada tecnología se investiga con palabras propias: qué es, para qué sirve, de qué depende, qué riesgo introduce y cómo verificarla y deshacerla, con al menos una fuente oficial (título, URL, versión y fecha de consulta). Cada fase termina con una autoevaluación.
- El enfoque es sistemas operativos y hardware. **No** se exige configurar DNS, DHCP, NAT ni NTP; el profesorado facilita SERCOM, el acceso a Internet y los ajustes de red necesarios.

## 2. Valores del laboratorio (XX = 34)

Se toma XX = 34 como puesto del alumno (dato por confirmar, apartado 6). Red `192.168.34.0/24`, máscara 255.255.255.0, puerta `192.168.34.1`, dominio `asix34.local`, NetBIOS `ASIX34`.

| Equipo | Sistema y función | IP nueva | Situación anterior |
|---|---|---|---|
| SERCOM | Servidor de comunicaciones, sistema a elegir; WAN en NAT y LAN interna | 192.168.34.1 | VM MikroTik con IP .3; se cambia a .1 (ver apartado 6) |
| DC01 | Windows Server 2025, AD DS y DNS | 192.168.34.11 | 192.168.34.21 |
| DC02 (fase 3) | Windows Server 2025 **Server Core**, AD DS y DNS | 192.168.34.12 | previsto .22 |
| SERNAS | TrueNAS | 192.168.34.21 | sin IP en el diseño anterior |
| CLIWIN01 | Windows 11 Pro; estación de administración | 192.168.34.101 | `PC-COM-01` (.101) |
| CLIWIN02 | Windows 11 Pro; cliente de contraste | 192.168.34.102 | `PC-ADM-01` (.102) |
| CLILIN01 | Debian con escritorio o equivalente | 192.168.34.121 | sin IP en el diseño anterior |

**Coincidencia a resolver:** la IP .21 pasa a ser de SERNAS, y hoy la usa DC01.

## 3. Qué se conserva, qué se adapta y qué se sustituye

| Fase | Se conserva | Se adapta | Se sustituye o queda fuera |
|---|---|---|---|
| 1. Investigar, inventariar y preparar | Auditoría de edición y licencia; Core frente a Desktop; clientes Windows 11 Pro; puntos de retorno; cálculo de recursos | Nombres, IP y dominio en `01-*`; inventario de **todas** las VM (SO, edición, CPU, RAM, discos, espacio libre) y comprobación de adaptadores; recursos con SERNAS y SERCOM | La VM Windows 11 Home deja de formar parte de la tabla |
| 2. Identidades y DC01 | Instalación de roles y promoción; conceptos de AD; teoría de protocolos (Kerberos solo a nivel funcional) | Dominio `asix34.local`; árbol `ThinkLab` con `Usuaris`, `Equips`, `Grups`, `Administracio`; diez usuarios `dir01`…`sat02`; grupos `GG_*`, `DL_*_R`, `DL_*_M`, `GG_Personal`, `DL_Publicat_R`, `GG_GestioFitxers`, `GG_LAPS_Operadors`; cuentas `adm.sistemes`, `op.fitxers`, `op.laps`, `prova.bloqueig` | Árbol `Alcoi`, usuarios `nombre.apellido` y grupos `DL_<Recurso>_L/M`; **tarea 5 anterior (zona inversa y reenviadores): fuera del alcance** |
| 3. Segundo DC y administración | — | DC02 Server Core **obligatorio**; RSAT y WAC en CLIWIN01; replicación y parada controlada de DC01; tres GPO concretas; elección SERNAS o DC01 para los datos; matriz SMB/NTFS; Windows LAPS | La ampliación Apte+ de Server Core pasa a ser requisito |
| 4. Seguridad | — | Baselines y CIS; cinco controles mínimos con ficha; auditoría con dos GPO; Windows Hello | Copia de seguridad y recuperación del DC: **no se pide** en el enunciado nuevo |

**Política de cuenta requerida** (sustituye a la propuesta anterior de `02-politicas-cuenta.md`): longitud 14 con complejidad, historial 10, edad mínima 1 día, edad máxima 0 (sin caducidad), cifrado reversible deshabilitado, umbral de bloqueo 5, duración 15 min y restablecimiento 15 min. Se aplica en *Default Domain Policy* anotando antes los valores previos.

## 4. Qué de lo hecho contradice el enunciado nuevo

| Hecho | Problema |
|---|---|
| Dominio `asirlab.lan` / `ASIRLAB` ya promovido | El enunciado exige `asix34.local` y prohíbe cambiar el nombre de un dominio ya promovido |
| IP de DC01 .21, puerta .3 | Deben ser .11 y .1 |
| Zona inversa y segundo reenviador creados a mano (tarea 5) | El enunciado indica que no se crean zonas ni registros DNS |
| Política de cuenta propuesta (12/12/180/10) | Los valores requeridos son otros |
| Nombres `PC-COM-01` y `PC-ADM-01` | Deben llamarse CLIWIN01 y CLIWIN02 |
| Diseño de OU y grupos (`01-disseny-domini.md`) | Estructura distinta |

## 5. Plan de adaptación propuesto

1. **Rehacer el dominio ahora.** El servidor aún no tiene clientes unidos ni un segundo controlador, y se conserva la instantánea `pre-AD-DS`. Restaurarla devuelve a un servidor sin dominio y elimina de paso el cambio manual de DNS. Es el único momento en que esa restauración es segura.
2. Con el servidor ya restaurado: cambiar el nombre de los clientes y las IP de la tabla, tomar una instantánea nueva antes de promocionar y promocionar con `asix34.local`.
3. Reescribir `01-disseny-domini.md` y adaptar `01-*` con nombres, IP e inventario completo.
4. Sustituir las tareas 5 y 6 de la fase 2 por el árbol `ThinkLab`, usuarios y grupos del enunciado, con la política de cuenta requerida.
5. Continuar con las fases 3 y 4 según el enunciado.

Los documentos de la fase 2 ya escritos describen el dominio `asirlab.lan`; se marcarán como superados cuando se rehaga.

## 6. Decisiones y preguntas abiertas

- Confirmar que el puesto es **34**.
- Qué máquina hace de **SERCOM**. Se cambia la IP de la VM MikroTik, y se ha indicado también `PC-COM-01` como SERCOM; si lo es `PC-COM-01`, hace falta otra VM Windows 11 Pro para CLIWIN01. SERCOM debe tener WAN en NAT y LAN interna, y su encaminamiento lo facilita o revisa el profesorado.
- Qué DNS usar **antes** del dominio: sin determinar, lo indica el profesorado.
- Confirmar con el profesorado que se puede rehacer el dominio antes de continuar, dado que se había promocionado con otro nombre.
- Confirmar que la recuperación del directorio con copia de seguridad ya no se exige.

## 7. Fuentes

- «Fortalesa digital · Dominios, accesos y seguridad», práctica formativa individual, CIP FP Batoi, curso 2026-2027. Documento del profesorado, consultado el 2026-12-09 (sin URL pública).

**Uso de IA:** se ha utilizado la IA para fines de documentación.

## 8. Modo de trabajo adaptado

El método de trabajo anterior (guion de seis apartados) se sustituye por el cuaderno de trabajo que pide el enunciado. La plantilla `docs/_plantilla.md` y el apartado «Modo de trabajo» del `README.md` recogen la nueva estructura.

| Antes | Ahora |
|---|---|
| Guion fijo de seis apartados por entrega | Plantilla de cuaderno: necesidad, investigación (qué es, para qué, dependencias, riesgo, verificar, deshacer), registro de cambios, pruebas, retorno, autoevaluación, estado y fuentes |
| Estados ejecutado, simulado y pendiente | Comprobado, solo investigado y pendiente |
| Documento por entrega | Un documento por tarea o grupo de tareas dentro de cada fase |
| Se pedían entregas | No hay entregas parciales ni nota; el cuaderno sirve para aprender, diagnosticar y recibir orientación |
| — | Se anota el valor anterior antes de cada cambio y se prueba con sesiones nuevas de usuario estándar |
| — | Las dudas y los avisos del asistente se contrastan con el profesorado antes de seguir |

Se mantienen las reglas del repositorio público (sin contraseñas, claves ni datos reales, con identificadores ocultos), los nombres `AAAA-MM-DD_tema` para las evidencias, el registro formal y la declaración de uso de IA.
