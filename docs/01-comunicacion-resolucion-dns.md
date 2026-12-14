# Entrega 1 · Comunicación con el cliente y resolución de nombres

> Estado: **tarea 6 completada** · Última actualización: 2026-11-30
> Esta tarea solo realiza comprobaciones de lectura; no modifica ningún equipo.
> **Nota de 2026-12-14:** este documento registra las comprobaciones del 2026-11-30 con el direccionamiento anterior (DC01 `192.168.34.21`, puerta `192.168.34.3` y dominio previsto `asirlab.lan`). Con el enunciado «Fortalesa digital» los valores vigentes son DC01 `192.168.34.11`, puerta `192.168.34.1` (SERCOM) y dominio `asix34.local`; ver `docs/01-disseny-domini.md` apartado 2.6.

Este documento corresponde a la **tarea 6** de la Entrega 1: comprobar la comunicación entre el servidor y un cliente Windows 11 de pruebas, y la resolución de nombres que necesitará el dominio. Sigue el guion obligatorio de seis apartados.

---

## 1. Necesidad de la empresa y resultado esperado

Para que los equipos de los cinco departamentos (Dirección, Administración, Comercial, Producción y SAT) puedan incorporarse al dominio, el cliente debe cumplir dos condiciones previas: alcanzar al servidor por la red y localizar al controlador de dominio mediante DNS. Si falla cualquiera de las dos, la unión al dominio y el inicio de sesión fallan aunque el servidor funcione correctamente.

**Resultado esperado:** conocer con evidencias qué parte de la comunicación funciona hoy, qué no funciona y por qué, y qué debe configurarse en la Entrega 2 para que el cliente localice el dominio.

---

## 2. Explicación técnica, requisitos y alternativas

### 2.1 Capas que se comprueban

La comunicación entre dos equipos se puede comprobar por niveles; conviene hacerlo de abajo arriba, porque un fallo en un nivel invalida los superiores.

| Nivel | Qué comprueba | Herramienta |
|---|---|---|
| Enlace | Que los equipos se ven en la misma red: el cliente conoce la dirección física (MAC) del servidor | `arp -a` |
| Red | Que hay conectividad IP, por ejemplo hasta la puerta de enlace | `ping` |
| Transporte | Que el cliente puede abrir una conexión TCP con un servicio del servidor | `Test-NetConnection -Port` |
| Nombres | Que el cliente puede traducir nombres y localizar servicios mediante DNS | `nslookup` |

### 2.2 Por qué el ping puede fallar con la red en buen estado

El cortafuegos de Windows descarta por defecto las peticiones de eco (ICMP) entrantes, de modo que un equipo Windows no responde al `ping` aunque esté conectado. La regla que lo permite se llama «Compartir archivos e impresoras (petición de eco: ICMPv4 de entrada)», identificador `FPS-ICMP4-ERQ-In`, y se puede activar. Un `ping` sin respuesta no equivale, por tanto, a una red caída; por eso este documento comprueba también el nivel de enlace y el de transporte.

### 2.3 Cómo localiza un cliente al controlador de dominio

Un cliente de dominio **no localiza al controlador por su dirección IP, sino consultando al DNS**. Los controladores registran en su zona DNS registros de tipo SRV que describen qué servicio ofrece cada equipo, y el cliente pregunta por ellos; por ejemplo, `_ldap._tcp.dc._msdcs.<dominio>` sirve para encontrar un controlador. Después de localizarlo, el cliente se comunica con él mediante LDAP.

Para el dominio previsto (`asirlab.lan`, apartado 2.1 del diseño), el cliente necesitará resolver, como mínimo:

| Registro | Función |
|---|---|
| `_ldap._tcp.dc._msdcs.asirlab.lan` (SRV) | Localizar un controlador de dominio |
| `_kerberos._tcp.dc._msdcs.asirlab.lan` (SRV) | Localizar el servicio de autenticación Kerberos |
| `_ldap._tcp.gc._msdcs.asirlab.lan` (SRV) | Localizar un catálogo global (en un bosque de un solo dominio, lo ofrece el propio controlador) |
| `dc01.asirlab.lan` (A) | Dirección IP del primer controlador |

Estos registros los crea el propio controlador al promocionarse, y solo los puede responder un DNS que aloje la zona `asirlab.lan`. Los servidores DNS públicos no tienen esa zona.

### 2.4 Alternativas consideradas

| Alternativa | Valoración |
|---|---|
| Activar la regla del ping en el servidor para comprobar la comunicación | Posible y reversible, pero modifica la configuración de seguridad del servidor solo para una prueba. Se descarta: las comprobaciones de enlace y de transporte son concluyentes sin ella |
| Probar el puerto 445 (archivos compartidos) | No es adecuado todavía: el servidor aún no ofrece recursos compartidos. Se aplicará en la Entrega 3 |
| Probar el puerto 5985 (administración remota) | Se elige: el servidor lo tiene abierto para su propia subred y permite demostrar una conexión TCP real sin cambiar nada |
| Escribir el DNS del dominio en el archivo `hosts` del cliente | Se descarta: no escala y oculta el fallo real, que es el DNS |

---

## 3. Estado anterior, decisiones y configuración aplicada

### 3.1 Estado anterior

| Elemento | Dato | Evidencia |
|---|---|---|
| Servidor | `DC01`, 192.168.34.21/24, grupo de trabajo, sin dominio ni rol DNS | `evidencies/01/2026-11-30_ipconfig-dc01.png` |
| Cliente | `DESKTOP-0QFI0TG`, 192.168.34.100/24, DNS **8.8.8.8 y 1.1.1.1** | `evidencies/01/2026-11-30_ipconfig-cliente.png` |
| Puerta de enlace | MikroTik, 192.168.34.3 | `evidencies/01/2026-11-30_vbox-mikrotik-configuracion.png` |

### 3.2 Decisiones

- Comprobar la comunicación sin modificar el cortafuegos (apartado 2.4).
- Probar la resolución de nombres con consultas dirigidas a un servidor concreto (`nslookup <nombre> <servidor>`), para saber qué servidor responde y qué respuesta da.

### 3.3 Configuración aplicada

**Ninguna.** Todos los comandos son de lectura. A continuación se muestran los ejecutados y su interpretación.

**Servidor (PowerShell):**

```powershell
ping 192.168.34.3
Get-NetConnectionProfile
Get-NetFirewallRule -Name FPS-ICMP4-ERQ-In | Select-Object Name, Enabled, Profile
```

**Cliente (PowerShell):**

```powershell
ping 192.168.34.3
ping 192.168.34.21
arp -a
Test-NetConnection 192.168.34.21 -Port 5985
nslookup google.com
nslookup asirlab.lan 8.8.8.8
nslookup asirlab.lan 192.168.34.21
nslookup -type=SRV _ldap._tcp.dc._msdcs.asirlab.lan 8.8.8.8
```

---

## 4. Pruebas positivas, negativas e incidencias

### 4.1 Pruebas y resultados

| Prueba | Resultado | Tipo | Evidencia |
|---|---|---|---|
| Ping del servidor a la puerta de enlace | 4 de 4 respuestas, 0 % perdidos | Positiva | `evidencies/01/2026-11-30_servidor-ping-puerta-perfil-regla-icmp.png` |
| Ping del cliente a la puerta de enlace | 4 de 4 respuestas, 0 % perdidos | Positiva | `evidencies/01/2026-11-30_cliente-ping-puerta-y-servidor.png` |
| `arp -a` en el cliente | Entrada `192.168.34.21` con dirección física `08-00-27-6f-99-87`, la misma que `ipconfig` muestra en el servidor | Positiva | `evidencies/01/2026-11-30_cliente-arp-test-netconnection-5985.png` |
| `Test-NetConnection` al puerto 5985 del servidor | `TcpTestSucceeded : True` | Positiva | idem |
| `nslookup google.com` (DNS 8.8.8.8) | Resuelve a direcciones IPv4 e IPv6 | Positiva | `evidencies/01/2026-11-30_cliente-nslookup-google-asirlab.png` |
| Ping del cliente al servidor | 4 de 4 sin respuesta | Negativa, esperada | `evidencies/01/2026-11-30_cliente-ping-puerta-y-servidor.png` |
| Regla `FPS-ICMP4-ERQ-In` en el servidor | `Enabled: False`, perfil `Any` | Explica la anterior | `evidencies/01/2026-11-30_servidor-ping-puerta-perfil-regla-icmp.png` |
| Perfil de red del servidor | `Public` | Informativa | idem |
| `nslookup asirlab.lan 8.8.8.8` | `Non-existent domain` | Negativa, esperada | `evidencies/01/2026-11-30_cliente-nslookup-google-asirlab.png` |
| `nslookup asirlab.lan 192.168.34.21` | Tiempo de espera agotado (4 intentos) | Negativa, esperada | idem |
| `nslookup -type=SRV _ldap._tcp.dc._msdcs.asirlab.lan 8.8.8.8` | `Non-existent domain` | Negativa, esperada | `evidencies/01/2026-11-30_cliente-nslookup-srv.png` |

### 4.2 Conclusiones

- **Comunicación:** cliente y servidor están en la misma red y se alcanzan. El cliente tiene la dirección física del servidor (enlace), alcanza la puerta de enlace (red) y abre una conexión TCP con el servidor (transporte). El fallo del ping al servidor se debe a que la regla de eco del cortafuegos está desactivada, no a la red.
- **Resolución hacia internet:** funciona, a través de la puerta de enlace y de los DNS públicos.
- **Resolución del dominio:** **no es posible hoy**, y es lo esperado. Los DNS públicos responden que `asirlab.lan` y su registro SRV no existen. El servidor `192.168.34.21` no responde a consultas DNS porque no tiene el rol DNS instalado, así que no hay ningún servicio escuchando; el cliente agota el tiempo de espera, que es un resultado distinto de «el nombre no existe».
- **Consecuencia para la Entrega 2:** cuando se instale el DNS en el servidor y se promocione, el cliente deberá usar **únicamente 192.168.34.21** como DNS. Con 8.8.8.8 y 1.1.1.1 no podrá localizar el dominio.

### 4.3 Incidencias

- Un primer intento de `Test-NetConnection` con el puerto 445 y de `ping` fallaron. Del intento con el puerto 445 no se conserva captura ni se ha analizado la causa; no se usa en esta tarea porque el servidor no ofrece archivos compartidos todavía. Se sustituyó por el puerto 5985.

---

## 5. Procedimiento de retorno, riesgos y limitaciones pendientes

**Retorno:** no procede, al no haberse modificado nada.

**Riesgos:**
- Mientras el cliente consulte a DNS públicos, enviará fuera de la red los nombres internos del dominio que intente resolver (como `asirlab.lan`). Quedará resuelto al apuntar el cliente al DNS del dominio.
- Con el ping bloqueado, el diagnóstico de red es menos directo; en el resto del proyecto se usarán `Test-NetConnection` y `arp`, o se activará la regla de forma documentada si hiciera falta.

**Limitaciones:**
- La prueba de resolución es solo negativa. La comprobación positiva (que el servidor responde a los registros SRV del dominio) corresponde a la tarea 5 de la Entrega 2, cuando exista la zona.
- Que Windows bloquea el ping por defecto procede de fuentes no oficiales para Windows Server 2016 a 2025 y del artículo de Microsoft sobre cómo activar la regla; aquí se ha comprobado directamente que la regla está desactivada en este servidor.
- Se espera que, al unirse el servidor al dominio, su perfil de red pase de `Public` a `Dominio`; se comprobará en la Entrega 2.
- Solo se ha probado un cliente (el Windows 11 Home actual). Los clientes compatibles de la Entrega 2 se comprobarán al crearlos.

---

## 6. Fuentes oficiales, URL, versión y fecha de consulta

Consultadas el **2026-11-30**.

**Microsoft:**
- Localizador de controladores de dominio y registros SRV (Microsoft Learn): https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/dc-locator
- Cómo se localizan los controladores de dominio en Windows, KB 247811 (Soporte de Microsoft): https://support.microsoft.com/kb/247811
- Descubrimiento basado en DNS, [MS-ADTS] 6.3.6.1 (Microsoft Learn): https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/7fcdce70-5205-44d6-9c3a-260e616a2f04
- Registros SRV que registra un controlador, [MS-ADTS] 6.3.2.3 (Microsoft Learn): https://msdn.microsoft.com/en-us/ms-adts/c1987d42-1847-4cc9-acf7-aab2136d6952
- Cómo verificar que se han creado los registros SRV de un controlador, KB 816587 (Soporte de Microsoft): https://support.microsoft.com/kb/816587
- Buenas prácticas de configuración DNS del cliente (Microsoft Learn): https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/best-practices-for-dns-client-settings
- Activar la respuesta al ping en el cortafuegos de Windows Server (blog archivado en Microsoft Learn): https://learn.microsoft.com/en-nz/archive/blogs/johnsullivan/how-to-enable-ping-response-on-windows-server-2008

**Fuentes complementarias no oficiales:**
- Ping bloqueado por defecto en Windows Server 2022 (RootUsers): https://www.rootusers.com/?p=5452
- Permitir ping (ICMP) en el cortafuegos de Windows (Windows OS Hub): https://woshub.com/allow-ping-icmp-echo-windows-firewall/
- Registros DNS necesarios para Active Directory (blog archivado en Microsoft Learn, no es documentación oficial): https://learn.microsoft.com/en-us/archive/blogs/servergeeks/dns-records-that-are-required-for-proper-functionality-of-active-directory

**Uso de IA:** se ha utilizado la IA para fines de documentación.
