# Entrega 1 · Auditoría del estado inicial

> Estado: **en curso** (tarea 1 redactada; falta ejecutar las comprobaciones en la VM y adjuntar evidencias)
> Última actualización: 2026-11-30

Este documento sigue el guion obligatorio de seis apartados. Se irá ampliando con cada tarea de la Entrega 1. De momento recoge la **tarea 1**: comparar Windows Server 2025 Standard y Datacenter e identificar la edición real y el modo de instalación del servidor.

---

## 1. Necesidad de la empresa y resultado esperado

La gerencia quiere saber si el Windows Server 2025 que ya tenemos en el entorno de pruebas es adecuado para ofrecer servicios corporativos (identidad, DNS, recursos compartidos, políticas) y qué hay que preparar antes de tocarlo.

Antes de decidir nada sobre roles hay que responder a tres preguntas de base:

1. ¿Qué edición tenemos realmente instalada? (Standard, Datacenter, una versión de evaluación...)
2. ¿Con qué modo de instalación? (Desktop Experience o Server Core), porque condiciona cómo vamos a administrarlo.
3. ¿Qué límites y derechos conlleva esa edición? Y cuáles de ellos **no podemos afirmar** solo mirando el sistema.

**Resultado esperado:** una ficha del servidor con edición, versión, compilación y modo de instalación, respaldada por comandos y evidencias, y una comparativa Standard/Datacenter que justifique si la edición actual es suficiente para el proyecto.

---

## 2. Explicación técnica, requisitos y alternativas

### 2.1 Qué es una edición y por qué importa

Windows Server se vende en ediciones. Cada una trae el mismo núcleo del sistema, pero cambia **qué funciones avanzadas incluye, qué límites tiene y qué derechos de uso otorga la licencia**. Para este proyecto compararemos las dos que se pueden instalar en un entorno corporativo normal: **Standard** y **Datacenter**. Existe además *Datacenter: Azure Edition*, que según los términos de licenciamiento de Microsoft solo puede usarse como sistema operativo de virtualización en Azure y Azure Stack, así que no es una opción para nuestro laboratorio.

> Nota sobre Essentials: el material de clase la menciona (hasta 25 usuarios y 50 dispositivos). La página oficial de precios habla de dos ediciones principales, Standard y Datacenter, por lo que Essentials queda fuera de esta comparación. Conviene confirmarlo con el profesorado si se quiere tratar.

### 2.2 Comparativa Standard vs Datacenter

| Aspecto | Standard | Datacenter | Relevancia para nuestro proyecto |
|---|---|---|---|
| Modelo de licencia | Por núcleos físicos del servidor, más CAL (licencias de acceso de cliente) para usuarios o dispositivos | Por núcleos, más CAL | Igual en ambas. Hay que licenciar los núcleos y los accesos. |
| Entornos de SO virtualizados (VM) permitidos por licencia | **2** | **Ilimitados** | Es la diferencia de licencia más importante. Con Standard se puede añadir más licencias para sumar de 2 en 2. |
| Contenedores de Windows Server (sin aislamiento Hyper-V) | Ilimitados | Ilimitados | No afecta. |
| Contenedores con aislamiento Hyper-V | 2 | Ilimitados | No afecta. |
| Storage Spaces Direct | No | Sí | No lo usamos. Es almacenamiento definido por software en clúster. |
| Storage Replica | 1 asociación, 1 grupo de recursos y un único volumen de 2 TB | Sin límite | No lo usamos, pero marca el techo de Standard. |
| Network Controller | No | Sí | No lo usamos. Es para redes definidas por software. |
| AD DS, DNS, DHCP, servicios de archivo, GPO, Hyper-V, Windows Server Backup, WSUS | Sí | Sí | **Todo lo que necesita este proyecto está en las dos ediciones.** |

**Cómo leer esta tabla.** Las funciones de identidad y administración que vamos a usar (AD DS, DNS, DHCP, GPO, SMB, Hyper-V, copias) no distinguen entre ediciones. La diferencia está en lo que rodea a la virtualización a gran escala y en funciones de centro de datos (almacenamiento replicado, redes definidas por software). Para una empresa de una sola sede, con cinco departamentos y dos controladores de dominio, Standard cubre las necesidades técnicas. Datacenter solo compensaría si el servidor fuese un host que aloja muchas VM Windows Server.

### 2.3 Lo que NO podemos presuponer (y el enunciado lo pide expresamente)

Aquí hay dos errores típicos que la comparativa no debe cometer.

**a) Que el servidor sea Standard.** La infografía de clase dice «utilizaremos Windows Server 2025 Standard», pero eso es una intención didáctica, no una comprobación. La edición real se **lee del sistema**, no se da por supuesta. Puede ser Datacenter, o una versión de evaluación de cualquiera de las dos.

**b) Que sepamos qué derechos de virtualización tenemos.** Cuando se dice que Standard permite 2 VM, eso es lo que concede **una licencia comprada y asignada**. Instalar el sistema no demuestra que esa licencia exista. Una VM de laboratorio puede estar en evaluación o activada por un programa educativo, y sus derechos son distintos o inexistentes. Desde dentro del sistema no se puede saber con qué licencia se adquirió. Por eso en la ficha pondremos **«licencia: origen por confirmar»** y no «2 VM permitidas».

Hay además un tercer matiz práctico que conviene comprobar: las versiones de **evaluación** caducan. Si el ISO usado en la actividad anterior era de evaluación, el servidor tendrá fecha de caducidad y el punto de retorno de la tarea 7 cobra más importancia.

### 2.4 Modo de instalación: Desktop Experience o Server Core

La **edición** (Standard o Datacenter) y el **modo de instalación** son dos decisiones independientes. Ambas ediciones se pueden instalar de dos formas:

- **Server con Desktop Experience:** instalación con interfaz gráfica completa (escritorio, Server Manager, herramientas gráficas).
- **Server Core:** instalación mínima, sin entorno gráfico. Tiene menor huella en disco y menor superficie de ataque. Se administra por línea de comandos, PowerShell y herramientas remotas (RSAT, Windows Admin Center).

Un detalle que lleva a confusión: en el asistente de instalación, la opción **sin** sufijo («Windows Server Standard») es **Server Core**, y la que dice **«with Desktop Experience»** es la que tiene interfaz gráfica.

Otro detalle importante: según el material de formación de Microsoft, es una decisión crítica porque no se puede añadir ni quitar Desktop Experience después de instalar. Si el servidor es Core y se quiere GUI, hay que reinstalar.

**Alternativas de administración según el modo:**

| Modo | Administración habitual | Cuándo encaja |
|---|---|---|
| Desktop Experience | Local con Server Manager y consolas MMC, o remota | Laboratorio de aprendizaje, primeros pasos con AD |
| Server Core | Remota (RSAT, Windows Admin Center, PowerShell Remoting) | Producción con mínima superficie; ampliación Apte+ (DC02 en Core) |

---

## 3. Estado anterior, decisiones y configuración aplicada

> **Pendiente de ejecutar en la VM.** Los comandos son de solo lectura (no cambian nada). Ejecutarlos en PowerShell como administrador y guardar la salida en `evidencies/01/`.

### 3.1 Identificar edición, versión y modo de instalación

**Comando 1: resumen del sistema**

```powershell
Get-ComputerInfo | Select-Object WindowsProductName, WindowsEditionId, WindowsInstallationType, OsVersion, OsBuildNumber
```

Cómo interpretarlo:
- `WindowsProductName`: nombre comercial (p. ej. «Windows Server 2025 Standard»).
- `WindowsEditionId`: identificador interno. Un valor que acaba en `Eval` (como `ServerStandardEval`) indica **versión de evaluación**.
- `WindowsInstallationType`: **`Server`** significa Desktop Experience y **`Server Core`** significa Core. Este es el dato que resuelve el modo de instalación.
- `OsVersion` y `OsBuildNumber`: versión y compilación, para registrar el nivel exacto de actualización.

**Comando 2: edición vía DISM**

```powershell
dism /online /Get-CurrentEdition
```

Devuelve `Current Edition : ServerStandard` o `ServerDatacenter` (con `Eval` si es evaluación). Sirve como segunda fuente que confirma la edición. Ojo: DISM **no distingue** Core de Desktop Experience, por eso el comando 1 o el 3 son los que dan el modo.

**Comando 3: registro (comprobación independiente)**

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' | Select-Object ProductName, EditionID, InstallationType, CurrentBuild, DisplayVersion
```

Lee directamente el registro. Si `InstallationType` vale `Server Core` es Core; si vale `Server` es Desktop Experience. Es útil porque funciona incluso si `Get-ComputerInfo` va lento o falla.

**Comando 4: estado de la activación y caducidad**

```powershell
slmgr /dlv
slmgr /xpr
```

`/dlv` muestra una ventana con la descripción de la licencia y el canal (evaluación, retail, volumen...). `/xpr` indica si la activación es permanente o cuándo caduca. Esto responde a «no presupongas la licencia»: documenta **lo que el sistema declara**, sin inventar derechos.

**Comando 5 (opcional): ediciones a las que se podría convertir**

```powershell
dism /online /Get-TargetEditions
```

Solo informa. **No ejecutar `/Set-Edition`**: cambia la edición y no forma parte de esta tarea.

### 3.2 Tabla de resultados (rellenar con la salida real)

| Dato | Valor observado | Fuente (comando) |
|---|---|---|
| Nombre del producto | _pendiente_ | Comando 1 |
| Edición (EditionID) | _pendiente_ | Comandos 1, 2 y 3 |
| ¿Evaluación? | _pendiente_ | Comando 1 (`Eval`) y comando 4 |
| Versión y compilación | _pendiente_ | Comando 1 |
| Modo de instalación | _pendiente_ | Comandos 1 y 3 |
| Estado de activación / caducidad | _pendiente_ | Comando 4 |
| Origen de la licencia | **Por confirmar** (no deducible desde el sistema) | — |

### 3.3 Decisión (se completa tras las comprobaciones)

- Si es **Standard** (completa o Eval) con **Desktop Experience**: es adecuado. Cubre AD DS, DNS, SMB, GPO y LAPS, y la GUI facilita el aprendizaje.
- Si es **Datacenter**: también es adecuado técnicamente, pero se documenta que sus derechos extra no se aprovechan en este proyecto.
- Si es **Server Core**: la administración será remota desde el cliente Windows 11 (RSAT/WAC). Habrá que dejarlo preparado antes de la Entrega 2.

_Decisión final: pendiente de las evidencias._

---

## 4. Pruebas positivas, negativas e incidencias

| Prueba | Tipo | Resultado esperado | Resultado real |
|---|---|---|---|
| Los tres métodos (comandos 1, 2 y 3) coinciden en la edición | Positiva | Mismo valor de edición | _pendiente_ |
| `InstallationType` coincide con lo que se ve en pantalla (¿hay escritorio y Server Manager?) | Positiva | Coherente | _pendiente_ |
| Si `slmgr /xpr` indica caducidad, comprobar la fecha | Negativa / riesgo | Fecha registrada | _pendiente_ |
| Se confirma que ningún comando ha modificado el sistema (todo es lectura) | Control | Sin cambios | _pendiente_ |

Evidencias: `evidencies/01/AAAA-MM-DD_edicion-*.txt|png` (sin datos sensibles).

**Incidencias:** ninguna registrada todavía.

---

## 5. Procedimiento de retorno, riesgos y limitaciones pendientes

- **Retorno:** los comandos de esta tarea son de solo lectura, no requieren punto de retorno. El snapshot o copia previo a instalar AD DS pertenece a la tarea 7.
- **Riesgo a evitar:** no ejecutar `dism /Set-Edition` ni cambiar claves de producto en esta fase.
- **Limitaciones:**
  - El origen y los derechos de la licencia no se pueden confirmar desde el sistema. Queda como «por confirmar».
  - Las comparativas de Microsoft cambian entre versiones. Se registra la fecha de consulta.

---

## 6. Fuentes oficiales, URL, versión y fecha de consulta

Consultadas el **2026-11-30**.

- Comparación de ediciones de Windows Server (Microsoft Learn): https://learn.microsoft.com/en-us/windows-server/get-started/editions-comparison
- Límites y bloqueos por edición, incluyendo derechos de virtualización (Microsoft Learn): https://learn.microsoft.com/en-us/windows-server/get-started/locks-limits
- Guía de licenciamiento de Windows Server 2025 (Microsoft): https://www.microsoft.com/licensing/guidance/Windows-Server-2025
- Términos de producto de Windows Server Standard/Datacenter (Microsoft Licensing): https://www.microsoft.com/licensing/terms/productoffering/WindowsServerStandardDatacenterEssentials/OVOVS
- Precios y ediciones de Windows Server: https://microsoft.com/cloud-platform/windows-server-pricing
- Qué es Server Core (Microsoft Learn): https://learn.microsoft.com/en-us/windows-server/administration/server-core/what-is-server-core
- Primeros pasos con Server Core, opciones del asistente de instalación (Microsoft Learn): https://learn.microsoft.com/en-us/windows-server/get-started/getting-started-with-server-core
- Cómo determinar si se ejecuta Server Core, valor `InstallationType` (Microsoft): https://learn.microsoft.com/previous-versions/windows/desktop/legacy/hh846315(v=vs.85)

**Uso de IA:** este documento ha sido redactado con ayuda de Claude (Anthropic) a partir de las fuentes anteriores. Los comandos y las conclusiones deben ser verificados por el alumno en su propia VM antes de la entrega. El apartado 3 queda pendiente hasta tener las evidencias reales.
