# Fase 1 · Inventario, adaptadores, nombres e IP

> Entrega 1 (fase 1 del enunciado «Fortalesa digital») · Fecha de inicio: 2026-12-09 · Estado: en curso
> Equipos implicados: host, SERCOM (MikroTik), DC01, CLIWIN01, CLIWIN02 · Identidad: administrador local del laboratorio

## 1. Necesidad de la empresa y resultado esperado

Antes de centralizar identidades hay que conocer el hardware virtual disponible y dejar cada máquina con su nombre y su IP. Resultado esperado: inventario completo, SERCOM con WAN y LAN, nombres e IP según la tabla del enunciado sin duplicados, y recursos suficientes para ejecutar a la vez los dos DC y un cliente en la fase 3.

## 2. Explicación técnica de la tecnología, requisitos y alternativas

Pendiente de redactar con palabras propias y fuente oficial (host y VM, recursos, y lectura de IP, puerta y DNS). Las ediciones y la licencia de Windows Server 2025 y las diferencias Core y Desktop están en `docs/01-servicios-windows-server.md` y `docs/01-ampliacion-server-core.md`.

## 3. Estado anterior, decisiones y configuración aplicada

### 3.1 Inventario (estado a fecha de la anotación)

El host es Linux Mint con VirtualBox. Las consultas del host se hacen con herramientas de Linux (`lsb_release -a`, `lscpu`, `free -h`, `lsblk`, `df -h`) y las de las VM con `VBoxManage`.

| Máquina | Sistema y edición | CPU virtuales | RAM | Disco(s) | Espacio libre | Adaptadores |
|---|---|---|---|---|---|---|
| Host A (consulta del 2026-12-09; por sus 8 CPU y 14 GiB coincide con el equipo de casa) | Linux Mint 22.3 (Zena), VirtualBox 7.0.20 | 8 CPU lógicas | 14 GiB (10 GiB disponibles en la consulta) | `sda` 931,5 GB (`/` 122,6 GB y `/home` 808,4 GB) y `nvme0n1` 447,1 GB sin montar | `/` 84 GB y `/home` 473 GB | Sin consultar |
| Host B (consulta del 2026-12-14 y del 2026-12-16; por sus 30 GiB coincide con el portátil de clase) | Linux Mint | 18 CPU lógicas (Intel Core Ultra 5 125H, 14 núcleos, 2 hilos por núcleo) | 30 GiB (16 GiB disponibles; swap 15 GiB sin usar) | `/dev/sda3` montada en `/home`: 795 GB (325 GB usados) | `/home` 431 GB (43 % usado) | VT-x |
| SERCOM (VM `Mikrotik ISO-FHW`, RouterOS CHR importada desde OVA; la VM `SERCOM` con RouterOS x86 y la VM `Mikrotik` antigua se conservan apagadas) | RouterOS CHR, licencia gratuita (1 Mbps de subida por interfaz) | ver `evidencies/01/2026-12-14_sercom-recursos.txt` | ver evidencia | ver evidencia | ver evidencia | `ether1` por DHCP (NAT del virtualizador) y `ether2` con `192.168.34.1/24` |
| DC01 | Windows Server 2025 Standard Evaluation, Desktop Experience | 2 | 4096 MB | 40 GB | Sin consultar | nic1 en red interna |
| CLIWIN01 (VM `CLIWIN01`; nombre de Windows hoy `PC-COM-01`) | Windows 11 Pro | 2 | 4096 MB | 64 GB | 38,6 GiB libres de 62,9 GiB (2026-12-16) | nic1 en red interna |
| CLIWIN02 (VM `CLIWIN02`; nombre de Windows hoy `PC-ADM-01`) | Windows 11 Pro | 2 | 4096 MB | 64 GB | 38,0 GiB libres de 62,9 GiB (2026-12-16) | nic1 en red interna |
| SERNAS (VM `TrueNAS`, existe) | TrueNAS, versión sin consultar | 2 | 3072 MB | Dos discos de 20 GB | Sin consultar | nic1 en red interna; nic2 y nic3 en solo anfitrión |
| CLILIN01 (VM `CLILIN01` registrada en VirtualBox; sistema por instalar) | Debian con escritorio | A decidir | A decidir | Un disco de 20 GB ya registrado | — | Red interna |
| DC02 (fase 3, a crear) | Windows Server 2025 Server Core | | | | | LAN interna |

Evidencias: `evidencies/01/2026-12-09_host-inventario.txt` y `evidencies/01/2026-12-09_vm-adaptadores.txt`. Las capacidades son las máximas de los discos base (consultadas con `VBoxManage list hdds`); el fichero activo es una imagen de instantánea. No se ha consultado el tamaño realmente ocupado en el host ni el espacio libre dentro de cada sistema. La suma de las capacidades máximas del laboratorio es de 230 GB (2 + 40 + 64 + 64 + 40 + 20), sin contar DC02, frente a 473 GB libres en `/home`. El disco de CLIWIN02 es un clon del de CLIWIN01. La red interna se llama `asir_lab`.

Otras VM registradas en VirtualBox que no figuran en el enunciado: `W11`, `Windows Server 2025`, `Windows11 Cliente`, `ISO-Linux-rosas` y `GNS3 VM`. Ocupan disco, pero no RAM mientras estén apagadas.

### 3.2 Cambios realizados

| Fecha | Equipo | Valor anterior | Cambio | Resultado |
|---|---|---|---|---|
| 2026-12-09 | SERCOM (VM `Mikrotik` antigua) | Adaptador 1 en modo puente | Adaptador 1 en NAT | Correcto: `ether1` obtiene `10.0.2.15/24` por DHCP y `ping 1.1.1.1` recibe 12 de 12 respuestas (`evidencies/01/2026-12-09_vm-adaptadores.txt`) |

| 2026-12-09 | SERCOM (CHR nueva) | VM sin configurar | Nombre `SERCOM`, `192.168.34.1/24` en `ether2` y regla NAT por `ether1` | Correcto en SERCOM: `ping 1.1.1.1` responde (`evidencies/01/2026-12-09_sercom-chr.txt`); falta probar desde la LAN |

### 3.3 Nombres e IP

| Equipo | Valor anterior | Valor objetivo | Resultado real | Evidencia |
|---|---|---|---|---|
| SERCOM | IP .3 (VM antigua) | 192.168.34.1 | `192.168.34.1/24` en `ether2` de la CHR nueva, configurada | `evidencies/01/2026-12-09_sercom-chr.txt` |
| DC01 | IP .21, puerta .3 | 192.168.34.11, puerta .1 | | |
| CLIWIN01 | `PC-COM-01`, `192.168.34.101`, puerta `192.168.34.1`, DNS `1.1.1.1` | `CLIWIN01`, `192.168.34.101`, puerta `192.168.34.1` | Nombre `CLIWIN01` tras reiniciar, IP y puerta correctas; DNS `1.1.1.1` provisional hasta que el profesorado indique el DNS | `evidencies/01/2026-12-14_clientes-ipconfig.txt` |
| CLIWIN02 | `PC-ADM-01`, `192.168.34.102`, puerta `192.168.34.3`, DNS `1.1.1.1` | `CLIWIN02`, `192.168.34.102`, puerta `192.168.34.1` | Nombre `CLIWIN02` tras reiniciar, IP y puerta correctas; DNS `1.1.1.1` provisional | `evidencies/01/2026-12-14_clientes-ipconfig.txt` |

## 4. Pruebas positivas, negativas e incidencias

**Adaptadores.** DC01, CLIWIN01 y CLIWIN02 solo tienen un adaptador en red interna, como pide el enunciado. La VM `Mikrotik` tiene dos y su adaptador de salida (nic1) estaba en modo puente; el enunciado indica una interfaz WAN en modo NAT de la plataforma de virtualización. En modo puente la VM queda en la red física del host, y expone el lado WAN de SERCOM a esa red. El 2026-12-09 se cambió a NAT (apartado 3.2). Se comprobó la IP WAN y la salida a Internet.

**Incidencia: licencia de SERCOM.** El 2026-12-09 la consola de la VM `Mikrotik` mostró «license expired» y, según el alumno, cuando no lo muestra la VM se apaga. La edición instalada (x86 o CHR) y el estado de la licencia no se han consultado todavía, por lo que la causa no está comprobada. Un SERCOM que se apaga deja a DC01 y a los clientes sin puerta de enlace ni Internet. Decisión del alumno (2026-12-09): sustituir la VM por una CHR (Cloud Hosted Router) importada desde una plantilla OVA, con nombre `SERCOM`. Cuando esté funcionando se anotará su versión y nivel de licencia, y la VM `Mikrotik` se conservará apagada hasta comprobarlo. La configuración de SERCOM la facilita o revisa el profesorado, por lo que se le consultará.

**TrueNAS.** La VM tiene 3072 MB de RAM. La guía oficial de hardware de TrueNAS Community Edition indica un mínimo de 8 GB de memoria, y la guía de SCALE recomienda añadir 2 GB para la caché de Winbind cuando se integra con directorios. Además, nic2 y nic3 están en modo solo anfitrión, y el enunciado indica que las VM distintas de SERCOM se conectan solo a la LAN interna. Estas dos cuestiones se tienen en cuenta en la comparación entre SERNAS y DC01 de la fase 3.


Pendiente: acceso a Internet desde cada equipo, acceso a SERNAS cuando exista, y prueba de desconectar y reconectar el adaptador de CLIWIN01.

**Conectividad entre los clientes y SERCOM (2026-12-14).** Se informó de que los pings a SERCOM fallaban. Con `VBoxManage` se comprobó que SERCOM (adaptador 2) y los dos clientes (adaptador 1) están en la red interna `asir_lab` con el cable conectado. Desde CLIWIN01, `ping 192.168.34.1` recibe 4 de 4 respuestas y la tabla de vecinos resuelve la dirección física de `ether2` de SERCOM. En sentido contrario, `/ping 192.168.34.101` desde SERCOM da 100 % de pérdidas. La causa más probable es el Tallafoc de Windows, que por defecto descarta el eco ICMP entrante; no se ha verificado habilitando temporalmente esa regla, y el enunciado fija la entrada por defecto en bloquear en la GPO de tallafoc de la fase 3. Por tanto, una prueba hacia un cliente desde SERCOM no sirve para comprobar la red.

Nuevas pruebas del mismo día desde CLIWIN01: `ping 192.168.34.1` recibe 1 de 2 respuestas (366 ms) y, en otra serie, 3 de 4 (172 a 258 ms); en una tercera, hecha desde CLIWIN02, 2 de 4 (124 y 247 ms). Los dos clientes pierden, por tanto, paquetes hacia SERCOM. `ping 1.1.1.1` pierde el 100 %; `ping example.com` resuelve el nombre pero la solicitud agota el tiempo; `Test-Connection` devuelve un error de recursos incluso hacia `192.168.34.1`. El enlace entre CLIWIN01 y SERCOM es, por tanto, intermitente y lento, mientras que SERCOM sí alcanza Internet por su lado NAT.

Causas descartadas el 2026-12-14: los recursos de SERCOM (1 CPU al 0 % de carga y 799 MiB libres de 1024 MiB); la memoria del anfitrión (el equipo de esa prueba tiene 30 GiB, 16 GiB disponibles y el swap sin usar, con solo tres VM encendidas: CLIWIN01, CLIWIN02 y SERCOM); y el tipo de adaptador (SERCOM usa el mismo, Intel PRO/1000 MT Desktop, que los clientes). Pruebas posteriores: `cpuexecutioncap` es 100 (la VM no está limitada). Las estadísticas de `ether2` en SERCOM (`evidencies/01/2026-12-14_sercom-interfaces.txt`) no muestran errores, pero sí descartes en la cola de transmisión (de 13 924 a 13 974 en tres lecturas seguidas), con unos 428 MB enviados hacia los clientes y solo 11 MB recibidos. **Causa probable:** la licencia `free` de la CHR limita la subida a 1 Mbps por interfaz y los clientes, al descargar (por ejemplo actualizaciones en segundo plano), saturan `ether2` en el sentido de SERCOM hacia ellos; la cola se llena y se pierden y retrasan paquetes, incluidos los pings. Falta confirmarlo con `/interface monitor-traffic ether2` (un valor cercano a 1 Mbps en transmisión) y pausando las descargas de los clientes.

**Prueba con la imagen del centro (2026-12-14, 10:09).** El alumno reinstala SERCOM con la imagen de MikroTik de los recursos del centro, de la que procedía la instalación original que mostró «license expired». Queda por anotar la versión, el nivel de licencia y la configuración que traiga, y repetir las pruebas de conectividad. La VM de la CHR se conserva como alternativa hasta que la nueva funcione. Resultado a las 10:14: desde CLIWIN01 y CLIWIN02, `ping 192.168.34.1` recibe 4 de 4 respuestas en menos de 1 ms, sin pérdidas. Es coherente con la causa probable del límite de la licencia `free`, aunque por sí solo no la demuestra. En cambio, `ping 1.1.1.1` pierde el 100 % y `ping example.com` no resuelve el nombre, así que la salida a Internet de la instalación nueva aún no funciona (falta comprobar o configurar el cliente DHCP de `ether1` y el NAT).

**Licencia de la instalación de la imagen del centro (2026-12-14, 10:16).** La nueva SERCOM es un RouterOS x86 (`board-name` x86), versión 7.24.5, con 256 MiB de RAM (57,6 MiB libres) y una licencia de prueba que caduca en 23 h 25 min. La documentación de MikroTik indica que un x86 recién instalado funciona en modo de prueba sin limitaciones durante 24 horas y que hay que registrar una licencia de nivel 1 (demo gratuita, con registro) o comprar una de pago; cuando la prueba termina, la VM se apaga, como ocurrió con la primera instalación. La clave se ata al identificador de software, que depende del disco, así que hay que registrarla antes de reinstalar o clonar. Estado de la red: el cliente DHCP de `ether1` está enlazado (`10.0.2.15/24`), `ether2` tiene `192.168.34.1/24` y la tabla NAT está vacía, por lo que los clientes no salen a Internet hasta crear la regla de enmascaramiento. La guía de requisitos del x86 con RouterOS 7 indica 512 MB de RAM más 8 MB por CPU y por interfaz adicional (unos 520 MB con una CPU y dos interfaces), por encima de los 256 MiB asignados.

**Decisión sobre SERCOM (2026-12-14, 10:19).** Se vuelve a la CHR. Motivos: la x86 de la imagen del centro se apaga a las 24 h salvo que se registre una licencia de nivel 1, y la CHR gratuita no caduca. Limitación aceptada: 1 Mbps de subida por interfaz, que afecta al tráfico que cruza SERCOM (Internet) y no al tráfico interno entre DC01, DC02, SERNAS y clientes. Medidas: descargar los ficheros grandes una sola vez, pausar las actualizaciones automáticas de los clientes durante las pruebas y no descargar en dos clientes a la vez. Alternativa pendiente de decidir: la prueba de 60 días con cuenta de mikrotik.com. Pendiente de consultar con el profesor qué SERCOM da por válida.

**Salida a Internet con la CHR (2026-12-14, 11:02).** La CHR tiene `ether2` con `192.168.34.1/24`, `ether1` por DHCP (`10.0.2.15/24`), una regla `masquerade` hacia `ether1` y ruta por defecto por `10.0.2.2`. Desde los clientes, `nslookup example.com` contra `1.1.1.1` devuelve respuesta y `curl.exe -I https://example.com` devuelve `HTTP/1.1 200 OK`, por lo que hay salida a Internet por DNS y HTTPS. El ping ICMP hacia `1.1.1.1` no recibe respuesta ni desde SERCOM ni desde los clientes; la causa no está comprobada y la hipótesis es que el NAT de VirtualBox no reenvía ICMP en el host de clase (en el host de casa sí funcionó). Por eso la salida a Internet se valida con DNS y HTTPS. Los ping de SERCOM a los clientes no responden porque Windows bloquea el eco entrante (inferido, sin verificar). Los ping de los clientes a `192.168.34.1` responden con 0 % de pérdidas pero con latencias de hasta 210 ms (CLIWIN02) y 129 ms (CLIWIN01), cuando con la x86 eran <1 ms; la causa no está determinada (límite de la CHR gratuita o tráfico de fondo de los clientes). Evidencia: `evidencies/01/2026-12-14_sercom-salida-internet.txt`.

## 5. Procedimiento de retorno, riesgos y limitaciones pendientes

Cada valor anterior se anota antes de cambiarlo y se recupera desde la consola local si el equipo pierde conectividad.

### Estado de lo trabajado

| Elemento | Ejecutado | Simulado | Pendiente |
|---|---|---|---|
| Inventario | | | Todo |
| Adaptadores | | | Todo |
| Nombres e IP | | | Todo |
| Recursos del host | | | Todo |

## 6. Fuentes oficiales, URL, versión y fecha de consulta

| Fuente | URL | Versión | Fecha de consulta |
|---|---|---|---|
| MikroTik, «x86 Licensing» (prueba de 24 horas, licencia de nivel 1 y requisitos de RAM) | https://manual.mikrotik.com/docs/getting-started/routeros-licensing/x86/ | Documentación 7.26 | 2026-12-14 |
| MikroTik, «CHR licensing» (niveles de licencia y prueba de 60 días) | https://manual.mikrotik.com/docs/getting-started/routeros-licensing/chr/chr-licensing/ | Documentación vigente | 2026-12-09 |
| MikroTik, «License Levels» (límite del nivel free: 1 Mbps de subida por interfaz) | https://help.mikrotik.com/docs/x/1QEF | Documentación vigente | 2026-12-09 |
| TrueNAS Documentation Hub, «Hardware Guide» (requisitos mínimos de TrueNAS Community Edition) | https://www.truenas.com/docs/nightly/gettingstarted/tnhardwareguide/ | Documentación «nightly» | 2026-12-09 |
| TrueNAS Documentation Hub, «SCALE Hardware Guide» (RAM adicional para servicios de directorio) | https://www.truenas.com/docs/scale/gettingstarted/tnhardwareguide | SCALE | 2026-12-09 |

Solo se consultó el requisito de RAM; la versión de TrueNAS instalada en la VM no se ha consultado, por lo que no está comprobado a qué edición de la guía corresponde.

Uso de IA: se ha utilizado la IA para fines de documentación.
