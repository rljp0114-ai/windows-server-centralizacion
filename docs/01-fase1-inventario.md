# Fase 1 · Inventario, adaptadores, nombres e IP

> Fase: 1 · Fecha de inicio: 2026-12-09 · Estado: en curso
> Equipos implicados: host, SERCOM (MikroTik), DC01, CLIWIN01, CLIWIN02 · Identidad: administrador local del laboratorio

## 1. Necesidad de la empresa y resultado esperado

Antes de centralizar identidades hay que conocer el hardware virtual disponible y dejar cada máquina con su nombre y su IP. Resultado esperado: inventario completo, SERCOM con WAN y LAN, nombres e IP según la tabla del enunciado sin duplicados, y recursos suficientes para ejecutar a la vez los dos DC y un cliente en la fase 3.

## 2. Investigación previa

Pendiente de redactar con palabras propias y fuente oficial (host y VM, recursos, y lectura de IP, puerta y DNS). Las ediciones y la licencia de Windows Server 2025 y las diferencias Core y Desktop están en `docs/01-servicios-windows-server.md` y `docs/01-ampliacion-server-core.md`.

## 3. Registro de cambios

### 3.1 Inventario (estado a fecha de la anotación)

El host es Linux Mint con VirtualBox. Las consultas del host se hacen con herramientas de Linux (`lsb_release -a`, `lscpu`, `free -h`, `lsblk`, `df -h`) y las de las VM con `VBoxManage`.

| Máquina | Sistema y edición | CPU virtuales | RAM | Disco(s) | Espacio libre | Adaptadores |
|---|---|---|---|---|---|---|
| Host | Linux Mint 22.3 (Zena), VirtualBox 7.0.20 | 8 CPU lógicas | 14 GiB (10 GiB disponibles en la consulta) | `sda` 931,5 GB (`/` 122,6 GB y `/home` 808,4 GB) y `nvme0n1` 447,1 GB sin montar | `/` 84 GB y `/home` 473 GB | Sin consultar |
| SERCOM (VM `Mikrotik`) | RouterOS, versión sin consultar | 1 | 256 MB | Sin consultar | Sin consultar | nic1 en modo puente y nic2 en red interna |
| DC01 | Windows Server 2025 Standard Evaluation, Desktop Experience | 2 | 4096 MB | Sin consultar | Sin consultar | nic1 en red interna |
| CLIWIN01 (VM `CLIWIN01`; nombre de Windows hoy `PC-COM-01`) | Windows 11 Pro | 2 | 4096 MB | Sin consultar | Sin consultar | nic1 en red interna |
| CLIWIN02 (VM `CLIWIN02`; nombre de Windows hoy `PC-ADM-01`) | Windows 11 Pro | 2 | 4096 MB | Sin consultar | Sin consultar | nic1 en red interna |
| SERNAS (VM `TrueNAS`, existe) | TrueNAS, versión sin consultar | Sin consultar | Sin consultar | Sin consultar | Sin consultar | Sin consultar |
| CLILIN01 (VM `Debian 13.1` o `Debian 13.1 - Cliente al dominio`, por confirmar) | Debian 13.1 | Sin consultar | Sin consultar | Sin consultar | Sin consultar | Sin consultar |
| DC02 (fase 3, a crear) | Windows Server 2025 Server Core | | | | | LAN interna |

Evidencias: `evidencies/01/2026-12-09_host-inventario.txt` y `evidencies/01/2026-12-09_vm-adaptadores.txt`. La consulta con `VBoxManage` no devolvió los discos, porque el filtro no coincidía con el nombre de sus líneas; no se ha consultado el tamaño de los discos virtuales ni el nombre de la red interna de cada VM.

Otras VM registradas en VirtualBox que no figuran en el enunciado: `W11`, `Windows Server 2025`, `Windows11 Cliente`, `ISO-Linux-rosas` y `GNS3 VM`. Ocupan disco, pero no RAM mientras estén apagadas.

### 3.2 Nombres e IP

| Equipo | Valor anterior | Valor objetivo | Resultado real | Evidencia |
|---|---|---|---|---|
| SERCOM | IP .3 | 192.168.34.1 | | |
| DC01 | IP .21, puerta .3 | 192.168.34.11, puerta .1 | | |
| CLIWIN01 | `PC-COM-01` | `CLIWIN01`, 192.168.34.101 | | |
| CLIWIN02 | `PC-ADM-01` | `CLIWIN02`, 192.168.34.102 | | |

## 4. Pruebas positivas y negativas, incidencias

**Adaptadores.** DC01, CLIWIN01 y CLIWIN02 solo tienen un adaptador en red interna, como pide el enunciado. La VM `Mikrotik` tiene dos, pero el de salida (nic1) está en modo puente y el enunciado indica una interfaz WAN en modo NAT de la plataforma de virtualización. En modo puente la VM queda en la red física del host, no en la red NAT de VirtualBox. Es una diferencia con el enunciado que se consulta con el profesorado, que facilita o revisa SERCOM; no se cambia por cuenta propia.


Pendiente: acceso a Internet desde cada equipo, acceso a SERNAS cuando exista, y prueba de desconectar y reconectar el adaptador de CLIWIN01.

## 5. Retorno, riesgos y límites

Cada valor anterior se anota antes de cambiarlo y se recupera desde la consola local si el equipo pierde conectividad.

## 6. Autoevaluación de la fase

Pendiente hasta cerrar la fase.

## 7. Estado de lo trabajado

| Elemento | Comprobado | Solo investigado | Pendiente |
|---|---|---|---|
| Inventario | | | Todo |
| Adaptadores | | | Todo |
| Nombres e IP | | | Todo |
| Recursos del host | | | Todo |

## 8. Fuentes oficiales y uso de IA

Pendiente de completar con las fuentes consultadas.

Uso de IA: se ha utilizado la IA para fines de documentación.
