# Entrega 2 · Instalación de AD DS y DNS y promoción de DC01 (tarea 4)

> Estado: **DC01 es el primer controlador de `asirlab.lan`**; quedan tres incidencias abiertas (apartado 4) · Última actualización: 2026-12-01
> **Nota de 2026-12-14:** este documento registra la promoción real de DC01 como primer controlador de `asirlab.lan` con la IP `192.168.34.21`. El enunciado nuevo exige el dominio `asix34.local` y DC01 en `192.168.34.11`, por lo que la práctica se rehace con esos valores. Mientras no se haga, este registro describe el dominio anterior y no el vigente.

## 1. Necesidad de la empresa y resultado esperado

La empresa necesita un directorio central para sus cinco departamentos. Para ello, `DC01` debe convertirse en el primer controlador de un dominio nuevo, con su propio DNS. Resultado esperado: dominio `asirlab.lan` operativo, con DNS integrado, comprobado con pruebas.

## 2. Explicación técnica, requisitos y alternativas

- **Requisitos previos comprobados** (captura): nombre `DC01`, IP fija 192.168.34.21/24, puerta 192.168.34.3, zona horaria de Madrid y hora correcta.
- **Dos pasos:** instalar los roles (AD DS y DNS) y promover el servidor. Instalar el rol no configura AD.
- **DNS integrado:** el DNS se instala con AD DS y guarda sus zonas en el propio directorio. El primer controlador del bosque se apunta a sí mismo (127.0.0.1) como DNS.
- **Niveles funcionales:** el asistente propuso Windows Server 2025 para bosque y dominio y se aceptó, porque todos los controladores previstos (`DC01` y `DC02`) son Windows Server 2025.
- **Contraseña DSRM:** protege el modo de restauración de servicios de directorio. La elige el alumno y **no se guarda en el repositorio**.
- **Aviso de delegación DNS:** esperado, porque no existe zona superior `.lan` donde delegar.
- **Alternativas:** promoción por PowerShell (`Install-ADDSForest`, el asistente genera el comando equivalente, capturado); controlador Server Core (ampliación Apte+, `docs/01-ampliacion-server-core.md`).

## 3. Estado anterior, decisiones y configuración aplicada

- **Estado anterior:** servidor independiente `DC01`, grupo de trabajo, DNS 1.1.1.1, fuente de hora `Local CMOS Clock`, sin sincronizar. Instantánea `pre-AD-DS` con la máquina apagada (1/12/2026 9:10).
- **Aplicado:**
  1. `Install-WindowsFeature AD-Domain-Services, DNS -IncludeManagementTools` → `Success: True`, sin reinicio.
  2. Asistente de promoción: nuevo bosque `asirlab.lan`, NetBIOS `ASIRLAB`, niveles Windows Server 2025, DNS y catálogo global, sin RODC, rutas `C:\WINDOWS\NTDS` y `C:\WINDOWS\SYSVOL`, sin delegación DNS. Requisitos previos superados.
  3. Script equivalente del asistente: `Install-ADDSForest -CreateDnsDelegation:$false -DomainMode Win2025 -ForestMode Win2025 -DomainName asirlab.lan -DomainNetbiosName ASIRLAB -InstallDns:$true ...` (captura; no contiene contraseñas).
  4. Reinicio automático y comprobaciones.
- **Hora:** se mantiene el reloj local como fuente. `DC01` es la referencia de hora del dominio. Una fuente NTP externa queda como mejora opcional.

## 4. Pruebas positivas, negativas e incidencias

| Prueba | Resultado |
|---|---|
| `Get-ADDomain` | `asirlab.lan`, NetBIOS `ASIRLAB`, `Windows2025Domain`; Infraestructura, PDC y RID en `DC01` |
| `Get-ADForest` | `Windows2025Forest`, un dominio, catálogo global `DC01`, sitio `Default-First-Site-Name` |
| `Get-ADDomainController` | `DC01.asirlab.lan`, 192.168.34.21, catálogo global, LDAP 389 y 636 |
| Servicios NTDS, DNS, Netlogon, kdc, DFSR | `Running` |
| DNS del servidor | `127.0.0.1` |
| `SYSVOL` y `NETLOGON` | Compartidos; `Policies` legible; `gpupdate /force` correcto |
| `dcdiag /test:dns` y `/test:advertising` | Superadas |
| `dcdiag /q` | **Falla** `DFSREvent` y `SystemLog` (ver incidencias) |
| Perfil de red | **`Public`, `DomainAuthenticationKind: None`**, también tras reiniciar `nlasvc` |

**Incidencias abiertas:**

1. **Errores de DFS Replication al arrancar.** Eventos 1202 (error 160) a las 9:31:17, 9:38:57 y 11:35:56; evento 6016 (error 1355) a las 9:36:19. El último de ellos se produjo 18 segundos después del arranque de las 11:35:38. El servicio DFSR está en marcha y SYSVOL funciona. No se ha comprobado que DFSR se recupere por sí mismo.
2. **KDC, evento 7** («error inesperado del administrador de cuentas de seguridad… el nombre de cuenta era [vacío]»), a las 9:39:26 y a las 11:36:25 (47 s tras el arranque). Causa desconocida.
3. **Perfil de red `Public`** en un controlador de dominio. No se ha encontrado la causa.

**Incidencia explicada:** el evento DCOM 10028 de las 9:43:55 lo provocó `dcdiag.exe` al intentar contactar con 1.1.1.1 (el mensaje cita ambos).

**Sobre `dcdiag /q`:** la documentación indica que `DFSREvent` revisa las advertencias y errores del registro de DFSR de las últimas 24 horas; por eso seguirá fallando mientras esos eventos estén en la ventana, aunque el problema ya no se repita.

**Errores de política de grupo 1058** (9:36:25 y 9:36:35): ocurrieron al no poder leer `gpt.ini` en SYSVOL; no se han repetido desde que se comprobó SYSVOL.

## 5. Procedimiento de retorno, riesgos y limitaciones

- **Retorno:** la instantánea `pre-AD-DS` devuelve a un servidor **sin dominio**, descartando todo lo hecho en esta entrega. No es un retorno válido para un controlador de dominio en uso. La recuperación del directorio se hará con copia de seguridad de Windows y modo DSRM (Entrega 4).
- **Riesgos:** restaurar una instantánea de un DC puede provocar *USN rollback*; no se ha probado la compatibilidad de VirtualBox con VM-GenerationID.
- **Limitaciones:** las tres incidencias abiertas; fuente de hora sin sincronizar con exterior; contraseña DSRM guardada fuera del repositorio.

## 6. Fuentes oficiales, URL, versión y fecha de consulta

Consultadas el **2026-12-01**.

- Instalar AD DS (Microsoft Learn): https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-
- Cmdlet `Install-ADDSForest` (Microsoft Learn): https://learn.microsoft.com/powershell/module/addsdeployment/install-addsforest
- Instalar AD DS y DNS para un bosque nuevo; aviso de delegación (Microsoft Learn, versión 2008 R2): https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/dd894462(v=ws.10)
- DNS preferido del primer controlador: 127.0.0.1 (Microsoft Learn, versión 2008 R2): https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/cc755059(v=ws.10)
- `dcdiag` (Microsoft Learn): https://learn.microsoft.com/windows-server/administration/windows-commands/dcdiag
- Instalar y configurar DNS Server (Microsoft Learn): https://learn.microsoft.com/en-us/windows-server/networking/dns/quickstart-install-configure-dns-server
- Evento 6016 de DFSR, respuesta de la comunidad (no oficial): https://learn.microsoft.com/en-us/answers/a/1985344

Evidencias propias: `evidencies/02/2026-12-01_dc01-*`. Los SID y GUID visibles están ocultos en las capturas.

**Uso de IA:** se ha utilizado la IA para fines de documentación.
