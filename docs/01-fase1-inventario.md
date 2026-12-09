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
| Host (Linux Mint) | | | | | | Adaptadores del host y de VirtualBox |
| SERCOM (MikroTik) | | | | | | WAN NAT + LAN interna |
| DC01 | | | | | | LAN interna |
| CLIWIN01 (hoy `PC-COM-01`) | | | | | | LAN interna |
| CLIWIN02 (hoy `PC-ADM-01`) | | | | | | LAN interna |
| SERNAS (a crear) | TrueNAS | | | | | LAN interna |
| CLILIN01 (a crear) | Debian | | | | | LAN interna |
| DC02 (fase 3, a crear) | Windows Server 2025 Server Core | | | | | LAN interna |

### 3.2 Nombres e IP

| Equipo | Valor anterior | Valor objetivo | Resultado real | Evidencia |
|---|---|---|---|---|
| SERCOM | IP .3 | 192.168.34.1 | | |
| DC01 | IP .21, puerta .3 | 192.168.34.11, puerta .1 | | |
| CLIWIN01 | `PC-COM-01` | `CLIWIN01`, 192.168.34.101 | | |
| CLIWIN02 | `PC-ADM-01` | `CLIWIN02`, 192.168.34.102 | | |

## 4. Pruebas positivas y negativas, incidencias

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
