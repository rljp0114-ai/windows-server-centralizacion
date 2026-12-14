# Entrega 2 · DNS del dominio (tarea 5)

> Estado: **completada** · Última actualización: 2026-12-01
> **Nota de 2026-12-14:** las comprobaciones y los cambios de DNS descritos corresponden al dominio anterior (`asirlab.lan`, DC01 `192.168.34.21`). Los cambios manuales (zona inversa y reenviadores) no los pide el enunciado nuevo, que indica que el DNS lo instala el asistente del dominio y que no se crean zonas ni registros a mano; se consultará al profesorado antes de repetirlos.

## 1. Necesidad de la empresa y resultado esperado

Los equipos de la empresa localizan el dominio por DNS. Resultado esperado: registros del dominio correctos, resolución directa e inversa de `DC01`, y resolución de nombres de Internet a través del propio servidor.

## 2. Explicación técnica, requisitos y alternativas

- **Registros de localización:** el controlador publica en `asirlab.lan` y `_msdcs.asirlab.lan` registros A y SRV; los clientes los consultan para encontrar un controlador.
- **Zona inversa:** traduce IP a nombre. No es obligatoria, pero algunas herramientas la usan. Se creó `34.168.192.in-addr.arpa`, integrada en AD, con `Add-DnsServerPrimaryZone -NetworkId`.
- **Reenviadores:** el servidor delega en 1.1.1.1 y 8.8.8.8 las consultas de nombres que no conoce.
- **Alternativa:** DNS externo al dominio. Descartada: AD depende de los registros SRV y es más sencillo integrarlo.

## 3. Estado anterior, decisiones y configuración aplicada

Antes: zonas `asirlab.lan` y `_msdcs.asirlab.lan` (integradas) y las automáticas `0`, `127` y `255.in-addr.arpa`; reenviador únicamente 1.1.1.1; sin zona inversa de la red 192.168.34.0/24.

Aplicado:

```powershell
Add-DnsServerPrimaryZone -NetworkId 192.168.34.0/24 -ReplicationScope Domain
Set-DnsServerForwarder -IPAddress 1.1.1.1,8.8.8.8
ipconfig /registerdns
```

Se dejó `UseRootHint: True` (valor existente).

## 4. Pruebas positivas, negativas e incidencias

| Prueba | Antes | Después |
|---|---|---|
| Registro A `dc01` | 192.168.34.21 | sin cambios |
| SRV `_ldap._tcp.dc._msdcs.asirlab.lan` | prioridad 0, peso 100, puerto 389, `dc01.asirlab.lan` | sin cambios |
| `nslookup dc01.asirlab.lan` | 192.168.34.21 | sin cambios |
| Zona inversa | no existe | `34.168.192.in-addr.arpa` (AD, inversa) |
| `nslookup 192.168.34.21` | **Non-existent domain** (prueba negativa) | `DC01.asirlab.lan` |
| Reenviadores | 1.1.1.1 | 1.1.1.1 y 8.8.8.8 |
| `Resolve-DnsName www.microsoft.com -Server 127.0.0.1` | no probada | resuelve |

El registro inverso se creó con `ipconfig /registerdns`; no hizo falta crearlo a mano. **Incidencias:** ninguna en esta tarea.

## 5. Procedimiento de retorno, riesgos y limitaciones

- **Retorno:** `Remove-DnsServerZone -Name 34.168.192.in-addr.arpa` y `Set-DnsServerForwarder -IPAddress 1.1.1.1`.
- **Riesgo:** si un cliente usa un DNS distinto de 192.168.34.21 no encuentra el dominio.
- **Limitaciones:** solo se ha probado desde `DC01`; la resolución desde los clientes se verifica en la tarea 7. No se ha configurado limpieza de registros antiguos (*scavenging*). No se ha probado el comportamiento de `UseRootHint` si los reenviadores fallan.

## 6. Fuentes oficiales, URL, versión y fecha de consulta

Consultadas el **2026-12-01**.

- `Add-DnsServerPrimaryZone` (Microsoft Learn): https://learn.microsoft.com/powershell/module/dnsserver/add-dnsserverprimaryzone
- Administrar zonas DNS (Microsoft Learn): https://learn.microsoft.com/windows-server/networking/dns/manage-dns-zones
- Reenviadores y sugerencias de raíz (Microsoft Learn): https://learn.microsoft.com/en-us/windows-server/networking/dns/quickstart-install-configure-dns-server
- Módulo DnsServer (Microsoft Learn): https://learn.microsoft.com/powershell/module/dnsserver

Evidencias: `evidencies/02/2026-12-01_dc01-dns-antes-de-cambios.txt` y `..._dns-despues-de-cambios.txt` (se retiraron los enlaces Markdown que añadió el chat al pegar y se omitieron cuatro registros AAAA repetidos).

**Uso de IA:** se ha utilizado la IA para fines de documentación.
