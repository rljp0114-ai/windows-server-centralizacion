# Entrega 1 · Auditoría del estado inicial

> Estado: **tarea 1 completada y verificada** · Resto de tareas de la Entrega 1: pendientes
> **Caducidad de la licencia de evaluación de Windows Server 2025 Standard: 29/05/2027 a las 14:37:58**
> Última actualización: 2026-11-30

Este documento sigue el guion obligatorio de seis apartados y se irá ampliando con cada tarea de la Entrega 1. De momento recoge la **tarea 1**: comparar Windows Server 2025 Standard y Datacenter, e identificar la edición real y la modalidad de instalación (Desktop Experience o Server Core) del servidor, sin presuponer la licencia ni los derechos de virtualización.

---

## 1. Necesidad de la empresa y resultado esperado

La empresa tiene **una única sede en Alcoi** y cinco departamentos: Dirección, Administración, Comercial, Producción y SAT. Dispone de un Windows Server 2025 instalado en su entorno de pruebas, pero **todavía no aprovecha los servicios de centralización**: el servidor está encendido, pero no gestiona usuarios, equipos ni recursos.

La gerencia quiere saber si ese servidor sirve para ofrecer servicios corporativos (cuentas únicas para los empleados, control central de los equipos, carpetas compartidas con permisos por departamento) y qué hay que preparar antes de tocarlo. Además pide que el sistema no dependa de un único servidor y que pueda crecer en el futuro.

Antes de decidir qué instalar hay que responder a tres preguntas:

1. ¿Qué **edición** tenemos realmente? (Standard o Datacenter, completa o de evaluación)
2. ¿En qué **modalidad** está instalado? (con escritorio o sin él)
3. ¿Qué **derechos de licencia** podemos afirmar y cuáles no?

**Resultado esperado:** una ficha del servidor respaldada por comandos y capturas, y una comparativa que justifique si la edición actual es adecuada para la empresa.

---

## 2. Explicación técnica, requisitos y alternativas

### 2.1 Qué es una edición

Windows Server 2025 se ofrece en ediciones: versiones del mismo sistema con distinto equipamiento y distintas condiciones de licencia. Las dos que se comparan son **Standard** y **Datacenter**. Existe también *Datacenter: Azure Edition*, que según los términos de licencia de Microsoft solo puede usarse como sistema de virtualización en Azure y Azure Stack, por lo que no es una opción para este laboratorio.

> Essentials: el material de clase la menciona (hasta 25 usuarios y 50 dispositivos), pero la página oficial de precios habla de dos ediciones principales, Standard y Datacenter. Queda fuera de esta comparación.

### 2.2 Comparativa Standard vs Datacenter

| Aspecto | Standard | Datacenter | Qué significa para la empresa de Alcoi |
|---|---|---|---|
| Cómo se licencia | Por núcleos del procesador, más CAL (permiso de acceso por usuario o dispositivo) | Igual | No distingue entre ediciones. |
| Entornos de sistema operativo virtualizados que cubre la licencia | **2** | **Ilimitados** | La empresa tendrá 2 servidores (DC01 y DC02). Standard llega. |
| Contenedores con aislamiento Hyper-V | 2 | Ilimitados | No se usan. |
| Storage Spaces Direct | No | Sí | No se usa (almacenamiento en clúster). |
| Storage Replica | 1 asociación y un volumen de 2 TB | Sin límite | No se usa. |
| Network Controller | No | Sí | No se usa (redes definidas por software). |
| AD DS, DNS, DHCP, GPO, carpetas compartidas, Hyper-V, copias de seguridad | Sí | Sí | **Todo lo que necesita el proyecto está en ambas.** |

**Conclusión de la comparativa:** las funciones de identidad, red, archivos y administración que se van a implantar no dependen de la edición. Datacenter solo aporta virtualización ilimitada y funciones de centro de datos que una oficina de cinco departamentos y dos servidores no necesita, y supondría un coste mayor sin beneficio. **Standard es la edición adecuada.**

### 2.3 Modalidades de instalación

Edición y modalidad son decisiones independientes. Ambas ediciones se pueden instalar de dos formas:

| | Desktop Experience | Server Core |
|---|---|---|
| Qué es | Con escritorio, ventanas y Server Manager | Mínima: sin escritorio, solo línea de comandos |
| Cómo se administra | Directamente, con herramientas gráficas | Por comandos o a distancia (PowerShell, RSAT, Windows Admin Center) |
| Recursos | Más consumo | Menos consumo y menor superficie de ataque (menos «puertas» por las que entrar) |
| Dificultad | Más fácil de aprender | Más exigente |

Detalles que conviene conocer:
- En el asistente de instalación, las opciones **sin** «Desktop Experience» son las de **Server Core**.
- No se puede añadir ni quitar el escritorio después de instalar; habría que reinstalar.
- Para la empresa, Desktop Experience es adecuado en el servidor principal por facilidad de administración. Server Core se plantea como ampliación (Apte+) para DC02.

### 2.4 Lo que no se puede presuponer

- **La edición:** la infografía de clase dice «utilizaremos Standard», pero eso es una intención. La edición real se **lee del sistema**.
- **Los derechos de virtualización:** que Standard cubra 2 entornos virtuales es lo que concede una licencia **adquirida y asignada**. Instalar el sistema no demuestra que exista esa licencia, y desde el propio servidor no se puede saber con qué licencia se obtuvo. En este caso, además, el sistema es de evaluación (apartado 3), por lo que no hay licencia adquirida de la que derivar esos derechos.

---

## 3. Estado anterior, decisiones y configuración aplicada

**Estado: ejecutado el 2026-11-30.** Todos los comandos son de solo lectura y no modifican el sistema. Se ejecutaron en PowerShell como administrador en el servidor.

### 3.1 Comandos ejecutados

**Método A: resumen del sistema**
```powershell
Get-ComputerInfo | Select-Object WindowsProductName, WindowsEditionId, WindowsInstallationType, OsVersion, OsBuildNumber
```
`Get-ComputerInfo` pide al sistema su información y `Select-Object` filtra solo las columnas útiles.

**Método B: edición mediante DISM**
```powershell
dism /online /Get-CurrentEdition
```
DISM es la herramienta de Windows para gestionar imágenes del sistema; `/online` indica el sistema en ejecución. No distingue Core de Desktop Experience.

**Método C: registro de Windows**
```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' | Select-Object ProductName, EditionID, InstallationType, CurrentBuild, DisplayVersion
```
Lee el registro, la base de datos interna de configuración de Windows. Es una comprobación independiente de las otras.

**Caducidad de la activación**
```powershell
slmgr /xpr
```
Muestra en una ventana si la activación es permanente o cuándo expira.

### 3.2 Resultados observados

| Dato | Valor observado | Fuente |
|---|---|---|
| Producto | Windows Server 2025 Standard Evaluation | Métodos A y C |
| Edición (EditionID) | `ServerStandardEval` | Métodos A, B y C |
| ¿Evaluación? | **Sí** (sufijo `Eval`) | Métodos A, B y C |
| Modalidad de instalación | **Desktop Experience** (`InstallationType: Server`) | Métodos A y C |
| Versión | 24H2 | Método C |
| Compilación | 26100 (OsVersion 10.0.26100) | Métodos A y C |
| Versión de imagen | 10.0.26100.1742 | Método B |
| Caducidad de la activación | **29/05/2027 14:37:58** (activación con límite de tiempo) | `slmgr /xpr` |
| Licencia | **Evaluación**: activación temporal de prueba, sin licencia adquirida. Por eso no hay un origen de licencia que documentar. | `slmgr /xpr` y `EditionID` |

Evidencias:
- Métodos A y B: `evidencies/01/2026-11-30_edicion-A-computerinfo-dism.png`
- Método C: `evidencies/01/2026-11-30_edicion-C-registro.png`
- Caducidad: `evidencies/01/2026-11-30_caducidad-slmgr-xpr.png`

![Métodos A y B](../evidencies/01/2026-11-30_edicion-A-computerinfo-dism.png)
![Método C](../evidencies/01/2026-11-30_edicion-C-registro.png)
![Caducidad](../evidencies/01/2026-11-30_caducidad-slmgr-xpr.png)

**Nota sobre las evidencias:** el 2026-11-30 el servidor se sustituyó por una máquina virtual nueva de la misma edición (apartado 4 del diseño, `docs/01-disseny-domini.md`). La caducidad se volvió a leer en la máquina nueva y su captura sustituye a la anterior. Las capturas de los métodos A, B y C proceden de la máquina anterior, que era de la misma edición; la lectura de la edición se repitió en la máquina nueva con `Get-ComputerInfo` (`ServerStandardEval`, `Server`, 24H2; se ha ocultado el identificador de producto): `evidencies/01/2026-11-30_dc01-limpio-edicion-computerinfo.png`.

### 3.3 Interpretación

- `ServerStandardEval` se lee en tres partes: `Server` + `Standard` + `Eval`. El sufijo indica una **versión de evaluación**: prueba gratuita con fecha límite, no una licencia comprada.
- `InstallationType: Server` indica **Desktop Experience**. Si fuera Core, el valor sería `Server Core`.
- A fecha 2026-11-30 quedan unos **180 días** hasta la caducidad (cálculo propio a partir de la fecha mostrada por `slmgr`).

### 3.4 Decisión

El servidor es **adecuado** para el proyecto:
- Es **Standard**, la edición que encaja con una sede única de cinco departamentos y dos controladores de dominio.
- Es **Desktop Experience**, lo que facilita la administración y el aprendizaje durante el proyecto.
- Al ser **evaluación**, no se afirma ningún derecho de licencia ni de virtualización. Se documenta como versión de laboratorio con caducidad conocida.

Decisión sobre la modalidad: se mantiene Desktop Experience en este servidor. Una instalación Server Core solo se plantea para DC02 como ampliación (Apte+), porque no se puede cambiar de modalidad sin reinstalar.

---

## 4. Pruebas positivas, negativas e incidencias

| Prueba | Tipo | Resultado esperado | Resultado real |
|---|---|---|---|
| Los métodos A, B y C coinciden en la edición | Positiva | Mismo valor | **Correcto**: `ServerStandardEval` en los tres |
| `InstallationType` coincide en los métodos A y C | Positiva | Mismo valor | **Correcto**: `Server` en ambos |
| Coherencia con lo observado en pantalla (escritorio y Server Manager visibles) | Positiva | Desktop Experience | **Correcto** (se aprecia el entorno gráfico en las capturas) |
| La activación tiene fecha de caducidad | Negativa / riesgo | Fecha registrada | **Detectado**: expira el 29/05/2027 14:37:58 |
| El sistema no se modifica durante la prueba | Control | Sin cambios | **Correcto**: solo comandos de lectura |

**Incidencias:** ninguna.

**Observación:** la versión de imagen 10.0.26100.1742 indica el nivel de actualización con el que se instaló el sistema. Esta tarea solo identifica la edición y la modalidad, así que el estado de las actualizaciones no se evalúa aquí; se trata más adelante, cuando se prepara DC02 y se justifica su actualización.

---

## 5. Procedimiento de retorno, riesgos y limitaciones pendientes

**Retorno:** los comandos ejecutados son de solo lectura, por lo que no requieren punto de retorno. La copia o instantánea previa a instalar AD DS pertenece a la tarea 7 de esta entrega.

**Riesgos:**
- **Caducidad de la evaluación (29/05/2027 a las 14:37:58):** si el laboratorio se reutiliza después de esa fecha, el servidor dejará de funcionar con normalidad. Al ser el futuro controlador de dominio, afectaría a todo lo que dependa de él. Para el calendario del proyecto no es un problema.
- No ejecutar `dism /Set-Edition` ni cambiar claves de producto: modifica el sistema y no forma parte de esta tarea.

**Limitaciones y por qué existen:**
- **No consta el origen de la licencia, porque el sistema es de evaluación.** Una versión de evaluación no se compra: funciona con una activación temporal de prueba que caduca (en este caso, el 29/05/2027). No existe, por tanto, una licencia adquirida cuyo origen se pueda documentar, y el propio sistema no aporta más datos.
- **No se afirman derechos de virtualización.** La regla de «2 entornos virtuales por licencia» de Standard se deriva de una licencia adquirida. Con una evaluación no hay licencia de la que derivarla, por lo que el documento no atribuye a la empresa ningún derecho de virtualización y se limita a comparar lo que ofrece cada edición.
- **Las comparativas de Microsoft cambian entre versiones**, por eso se registra la fecha de consulta de cada fuente.

---

## 6. Fuentes oficiales, URL, versión y fecha de consulta

Consultadas el **2026-11-30**.

- Comparación de ediciones de Windows Server (Microsoft Learn): https://learn.microsoft.com/en-us/windows-server/get-started/editions-comparison
- Límites y bloqueos por edición, incluida la virtualización (Microsoft Learn): https://learn.microsoft.com/en-us/windows-server/get-started/locks-limits
- Guía de licencias de Windows Server 2025 (Microsoft): https://www.microsoft.com/licensing/guidance/Windows-Server-2025
- Términos de producto de Windows Server Standard, Datacenter y Essentials (Microsoft Licensing): https://www.microsoft.com/licensing/terms/productoffering/WindowsServerStandardDatacenterEssentials/OVOVS
- Precios y ediciones de Windows Server: https://microsoft.com/cloud-platform/windows-server-pricing
- Qué es Server Core (Microsoft Learn): https://learn.microsoft.com/en-us/windows-server/administration/server-core/what-is-server-core
- Primeros pasos con Server Core y opciones del asistente (Microsoft Learn): https://learn.microsoft.com/en-us/windows-server/get-started/getting-started-with-server-core
- Cómo determinar si se ejecuta Server Core, valor `InstallationType` (Microsoft): https://learn.microsoft.com/previous-versions/windows/desktop/legacy/hh846315(v=vs.85)

**Uso de IA:** se ha utilizado la IA para fines de documentación.
