# Entrega 2 · Preparación de los clientes Windows 11 Pro

> Estado: **máquinas preparadas y con punto de retorno**; la unión al dominio es la tarea 7 · Última actualización: 2026-11-30
> **Nota de 2026-12-14:** con el enunciado «Fortalesa digital» `PC-COM-01` pasa a llamarse `CLIWIN01` (`192.168.34.101`) y `PC-ADM-01` pasa a llamarse `CLIWIN02` (`192.168.34.102`), con puerta `192.168.34.1`. Las evidencias conservan los nombres con los que se hicieron. La puerta `192.168.34.3` que figura más abajo corresponde al direccionamiento anterior.

## 1. Necesidad de la empresa y resultado esperado

La tarea 7 exige unir al dominio al menos dos equipos Windows 11 compatibles. Windows 11 Home no puede unirse a un dominio (`docs/01-clientes-windows-11.md`), por lo que se preparan dos máquinas con **Windows 11 Pro** de los departamentos Comercial y Administración. Resultado esperado: dos equipos con nombre, IP y punto de retorno propios, aún fuera del dominio.

## 2. Explicación técnica, requisitos y alternativas

- **Edición:** Windows 11 Pro, instalada desde la ISO multiedición de Microsoft sin introducir clave. No se ha comprobado el estado de activación; no se presupone licencia.
- **Requisitos de la VM:** EFI y TPM 2.0 (los exige Windows 11), 4096 MB de RAM, 2 procesadores, disco de 64 GB.
- **Red:** un adaptador en la red interna `asir_lab`, IP fija, puerta 192.168.34.3.
- **DNS provisional:** 1.1.1.1. Cuando exista el DNS del dominio, el único DNS de los clientes será 192.168.34.21.
- **Alternativa:** Windows 11 Enterprise de evaluación (90 días). Descartada por la caducidad corta.

## 3. Estado anterior, decisiones y configuración aplicada

| Dato | PC-COM-01 | PC-ADM-01 |
|---|---|---|
| Departamento | Comercial | Administración |
| Edición / versión | Windows 11 Pro 26H2, compilación 26300.9457 | Windows 11 Pro 26H2, compilación 26300.9457 |
| Cuenta | local | local |
| IPv4 | 192.168.34.101/24 | 192.168.34.102/24 |
| MAC | `08-00-27-31-18-14` | `08-00-27-80-4C-4E` |
| Puerta / DNS | 192.168.34.3 / 1.1.1.1 | 192.168.34.3 / 1.1.1.1 |
| Disco | `PC-COM-01.vdi` (64 GB) | `PC-COM-01 clonar.vdi` (64 GB) |
| Punto de retorno | instantánea `limpio-sin-dominio` | instantánea `limpio-sin-dominio` |

**Configuración aplicada:**
1. Se instaló `PC-COM-01` y se creó `PC-ADM-01` a partir de un clon; el nombre del disco de este último indica el clonado. No se conserva captura del asistente de clonado.
2. Se cambió el nombre de equipo con `Rename-Computer -NewName <nombre> -Restart`. El nombre de host de `PC-COM-01` era `DESKTOP-IP8H3R0` hasta renombrarlo (captura *antes de renombrar*).
3. Se fijaron las IP. Las MAC son distintas en las dos máquinas.
4. En el clon se renombró la cuenta local; la carpeta de perfil conserva el nombre original (`C:\Users\PC-COM-01`), por lo que el prompt de PowerShell no coincide con el nombre del equipo. El nombre del equipo es el «Nombre de host» de `ipconfig /all`.
5. Se tomó la instantánea `limpio-sin-dominio` en cada máquina el 30/11/2026 a las 17:01, **con la máquina encendida**, de modo que incluye el estado de la memoria.

## 4. Pruebas, incidencias y conclusiones

| Prueba | Resultado | Evidencia |
|---|---|---|
| Edición Pro | Correcta en ambas | `2026-11-30_pc-*-edicion-pro.png` |
| Nombre de host | `PC-COM-01` y `PC-ADM-01` | `2026-11-30_pc-*-ipconfig.png` |
| IP, puerta, DNS | Según diseño | `2026-11-30_pc-*-ipconfig.png` |
| MAC distintas | Sí | ídem |
| Configuración de VM | EFI, TPM 2.0, 4096 MB, 2 CPU, red `asir_lab` | `2026-11-30_pc-*-vbox-configuracion.png` |
| Instantáneas | Presentes | `2026-11-30_pc-*-instantanea.png` |

**Incidencia:** el prompt de la consola mostraba `PC-COM-01` en el clon tras renombrarlo. Causa: es el nombre de la carpeta del perfil, no el del equipo. No requirió acción.

**Conclusión:** los dos equipos están listos para unirse al dominio una vez exista.

## 5. Retorno, riesgos y limitaciones

- **Retorno:** restaurar la instantánea `limpio-sin-dominio` en VirtualBox, siempre que el equipo no se haya unido aún al dominio. Tras unirlo, restaurar deja una cuenta de equipo con contraseña antigua frente al dominio; se rehará la unión.
- **Riesgos:** clon con nombre o IP duplicados provoca conflictos; DNS público en los clientes impide encontrar el dominio.
- **Limitaciones:** estado de activación sin comprobar; instantáneas tomadas con la VM encendida (no se ha probado la restauración); la unidad óptica sigue con la ISO montada; el SID de la máquina clonada coincide con el del original y no se ha comprobado su efecto en la unión.

## 6. Fuentes oficiales, URL, versión y fecha de consulta

Consultadas el **2026-11-30**.

- Unir un equipo a un dominio (Microsoft Learn): https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/join-computer-to-domain
- Los equipos con Windows XP Home no pueden unirse a un dominio; ejemplo histórico de la restricción por edición (TechNet, archivado): https://technet.microsoft.com/en-us/library/ee198792.aspx
- Capturas propias en `evidencies/02/`.

**Uso de IA:** se ha utilizado la IA para fines de documentación.
