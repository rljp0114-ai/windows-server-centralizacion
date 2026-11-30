# Entrega 1 · Ampliación (Apte+): administración gráfica frente a Server Core y cálculo de recursos

> Estado: **ampliación completada** · Última actualización: 2026-11-30
> Esta ampliación compara dos modalidades de instalación y calcula recursos; no modifica ningún equipo.

Este documento corresponde a la **ampliación (Apte+)** de la Entrega 1: comparar la administración gráfica (Server with Desktop Experience) con Server Core y calcular los recursos aproximados. Sigue el guion obligatorio de seis apartados.

---

## 1. Necesidad de la empresa y resultado esperado

La empresa tiene una sede, cinco departamentos y un único técnico del SAT. El servidor principal (`DC01`) se ha instalado con escritorio (tarea 1). Para el segundo controlador (`DC02`, Entrega 3) se puede elegir otra modalidad, y esa decisión **no se puede cambiar después de instalar**: hay que reinstalar. Además, el laboratorio se ejecuta en dos equipos con memoria muy distinta: el PC de casa (16 GB) y el portátil de clase (32 GB), de modo que cada gigabyte que consume una máquina virtual cuenta de forma diferente en cada uno.

**Resultado esperado:** una comparación razonada de ambas modalidades, una estimación de recursos para cada una basada en datos medidos y oficiales, y una recomendación para `DC02` con sus límites.

---

## 2. Explicación técnica, requisitos y alternativas

### 2.1 Qué es cada modalidad

- **Server with Desktop Experience:** instala la interfaz gráfica estándar y todas las herramientas, incluidas las de experiencia de cliente.
- **Server Core:** instalación mínima en la que no se instala la interfaz gráfica; se gestiona por línea de comandos (PowerShell, la herramienta de configuración SConfig) o a distancia. Está disponible en las ediciones Standard y Datacenter, e incluye la mayoría de los roles, pero no todos.

### 2.2 Comparación

| Aspecto | Desktop Experience | Server Core |
|---|---|---|
| Interfaz local | Escritorio, ventanas, Server Manager y consolas MMC | Línea de comandos (PowerShell, SConfig, cmd); sin escritorio, sin herramientas de accesibilidad ni audio |
| Administración remota | Sí: Windows Admin Center, RSAT, Server Manager o PowerShell | Sí, con las mismas herramientas; es el modo normal de administrarlo |
| Roles | Todos, incluidos los de compatibilidad con aplicaciones | La mayoría, pero no todos. Incluye AD DS, DNS Server y los servicios de archivos |
| Superficie de ataque | Sin reducción | Muy reducida: menos código y menos componentes |
| Actualizaciones | Más componentes que actualizar | Menos actualizaciones y, en principio, menos reinicios |
| Disco | Mayor | Menor |
| RAM mínima oficial | 2 GB (4 GB recomendados) | 512 MB |
| Conversión posterior | **No es posible**: requiere instalación limpia | **No es posible** |
| Dificultad para el técnico | Menor: herramientas gráficas conocidas | Mayor: hay que usar comandos y herramientas remotas |
| Aplicaciones de terceros | Compatibles en general | Algunas no funcionan; una función opcional de compatibilidad ayuda en parte |

Microsoft recomienda elegir Server Core salvo que se necesiten los elementos de interfaz y las herramientas gráficas del escritorio.

### 2.3 Cómo se administraría `DC02` si fuera Server Core

| Tarea | Desde `DC01` (escritorio) | Desde un cliente compatible (Entrega 2) |
|---|---|---|
| Configurar nombre, IP y DNS | En el propio `DC02`, con SConfig o PowerShell | idem |
| Instalar AD DS y DNS | Server Manager, añadiendo `DC02` como servidor remoto, o PowerShell | PowerShell remoto o RSAT |
| Gestionar usuarios y DNS | Consolas de `DC01` apuntando al dominio | RSAT |
| Ver registros de eventos y servicios | Server Manager o Visor de eventos remoto | RSAT o PowerShell |

RSAT se instala en Windows 11 Pro, Enterprise y Education; no está disponible en Home. El cliente Home del laboratorio no sirve como puesto de administración; sí los clientes compatibles previstos para la Entrega 2.

### 2.4 Alternativas consideradas para `DC02`

| Alternativa | Ventajas | Inconvenientes |
|---|---|---|
| `DC02` con escritorio | Igual que `DC01`, más fácil de aprender y de diagnosticar | Consume más RAM y disco |
| **`DC02` en Server Core** | Menos RAM, menos disco, menos superficie de ataque y menos parches | Exige administrar a distancia y por comandos |
| `DC01` y `DC02` en Core | Máximo ahorro | `DC01` ya está instalado con escritorio y no se puede convertir: habría que reinstalarlo |

---

## 3. Estado anterior, decisiones y configuración aplicada

### 3.1 Estado anterior

`DC01` es Windows Server 2025 Standard Evaluation con Desktop Experience, 4 GB de RAM, 2 procesadores y un disco virtual de 40 GB (`docs/01-disseny-domini.md`, apartado 3.1). Hay dos anfitriones: el **PC de casa** (AMD Ryzen 5 3400G, 4 núcleos y 8 hilos, 16 GB de RAM) y el **portátil de clase** (ASUS ExpertBook B3605CCA, Intel Core Ultra 5 125H, 14 núcleos y 18 hilos, 32 GB de RAM), que arrancan el mismo sistema Linux Mint desde un SSD externo compartido. Los datos del portátil proceden del inventario del laboratorio (apartado 6), medidos el 17/11/2026: 30 GiB de memoria visibles, 4,5 GiB en uso y 26 GiB disponibles.

### 3.2 Medición propia en Desktop Experience

Se aprovecha una captura de `Get-ComputerInfo` de `DC01` hecha a los 1 min 55 s del arranque, sin roles ni dominio:

| Dato | Valor | Cálculo |
|---|---|---|
| Memoria visible para el sistema | 4 193 844 KB (4,0 GiB) | dato de la captura |
| Memoria libre | 2 563 060 KB | dato de la captura |
| **Memoria en uso** | **1 630 784 KB = 1,56 GiB (38,9 %)** | 4 193 844 − 2 563 060 |
| Libre si la máquina tuviera 2 GiB | unos 455 MB | 2 048 MB − 1 593 MB |

Evidencia: `evidencies/01/2026-11-30_dc01-limpio-memoria-uso.png`.

**Interpretación:** solo el sistema con escritorio, recién arrancado y sin AD DS ni DNS, ya ocupa 1,56 GiB. Con 2 GB de RAM quedarían unos 455 MB antes de instalar ningún rol, por lo que el mínimo oficial de 2 GB es insuficiente para un controlador y se justifica asignar los 4 GB recomendados.

### 3.3 Estimación de recursos por modalidad

| Recurso | `DC02` con escritorio | `DC02` en Server Core | Base de la cifra |
|---|---|---|---|
| RAM asignada | 4096 MB | **2048 MB** | Escritorio: recomendado por Microsoft y respaldado por la medición. Core: mínimo oficial de 512 MB; se asigna una cifra mayor porque un controlador con AD DS y DNS necesita memoria para la base de datos y la caché |
| vCPU | 2 | 2 | Se mantiene el mismo valor que en `DC01` |
| Disco virtual | 40 GB | 40 GB | El mínimo oficial es 32 GB para ambas modalidades |
| Espacio realmente ocupado | Mayor | Unos 4 GB menos | Fuente no oficial para Windows Server 2022; sin medición propia |

El disco virtual de VirtualBox es de tamaño dinámico, por lo que lo que se ocupa en el anfitrión es el espacio realmente usado, no los 40 GB.

### 3.4 Impacto en el PC de casa (16 GB; Entrega 3, máquinas encendidas a la vez)

| Escenario | MikroTik | `DC01` | `DC02` | Cliente | Total de las VM | Margen con 16 GB |
|---|---|---|---|---|---|---|
| A: `DC02` con escritorio | 0,25 GB | 4 GB | 4 GB | 4 GB | **12,25 GB (76,6 %)** | **3,75 GB** |
| B: `DC02` en Server Core | 0,25 GB | 4 GB | 2 GB | 4 GB | **10,25 GB (64,1 %)** | **5,75 GB** |

El ahorro de Server Core en este laboratorio es de **2 GB de RAM, el 12,5 % de la memoria del anfitrión**. No se contabilizan la memoria de vídeo ni la sobrecarga de VirtualBox de cada máquina, ni el sistema del anfitrión: son los motivos por los que se deja margen. Incluso con Server Core, encender a la vez los dos clientes compatibles junto con los dos controladores sumaría 14,25 GB y dejaría solo 1,75 GB al anfitrión, de modo que sigue sin ser recomendable.

### 3.5 Impacto en el portátil de clase (32 GB)

Con 26 GiB de memoria disponibles en el anfitrión (medición del 17/11/2026), se calcula la memoria de las máquinas encendidas a la vez. Todas las máquinas Windows usan 2 vCPU; `DC02` se calcula con escritorio.

| Escenario | Máquinas encendidas | RAM de las VM | Disponible tras las VM | % de los 30 GiB visibles |
|---|---|---|---|---|
| 1 | MikroTik + `DC01` + `DC02` + 1 cliente compatible | 0,25 + 4 + 4 + 4 = **12,25 GiB** | 13,75 GiB | 40,8 % |
| 2 | Escenario 1 + el segundo cliente compatible | 12,25 + 4 = **16,25 GiB** | 9,75 GiB | 54,2 % |
| 3 | Escenario 2 + el cliente Home (3 GiB) | 16,25 + 3 = **19,25 GiB** | 6,75 GiB | 64,2 % |

Con `DC02` en Server Core, cada escenario libera 2 GiB más (el escenario 3 queda en 17,25 GiB).

**Memoria:** en el portátil caben sin problema las máquinas con escritorio, incluso con las cinco máquinas Windows y la MikroTik encendidas a la vez (escenario 3). La limitación del apartado 3.4 (no encender los dos clientes con los dos controladores) **no se aplica en este equipo**.

**Procesador:** las cinco máquinas Windows suman 10 vCPU, frente a los 18 hilos del portátil; no hay sobreasignación relevante.

**Lo que no se ha medido:** no se contabiliza la sobrecarga de VirtualBox por máquina (memoria de vídeo, etc.), y no se ha medido el rendimiento del disco. Las máquinas están en un SSD externo conectado por USB 3.2; con varias máquinas arrancando o actualizándose a la vez, el límite probable no es la memoria sino la velocidad de ese disco. Es una hipótesis sin medición propia.

### 3.6 Decisión

- **En el portátil de clase (32 GB) todas las máquinas con escritorio caben sin problema**, de modo que la elección de Server Core no es una necesidad de memoria allí; sí lo es de forma moderada en el PC de casa (16 GB).
- **`DC01` se mantiene con escritorio** (tarea 1): es el servidor principal, aloja más servicios y la administración gráfica facilita el aprendizaje y el diagnóstico.
- **`DC02` en Server Core es la opción recomendada** si se realiza la ampliación de la Entrega 3: ahorra 2 GB de RAM, reduce la superficie de ataque y se administra desde `DC01` o desde un cliente compatible. Si por tiempo se prefiere el escritorio, el escenario A sigue siendo viable con 3,75 GB de margen.
- Para una empresa real de este tamaño, con un único técnico, el escritorio en el servidor principal es razonable; Server Core es recomendable en el segundo controlador porque solo ofrece AD DS y DNS y rara vez se administra de forma interactiva.

### 3.7 Configuración aplicada

**Ninguna.** Es una comparación y un cálculo; no se ha instalado ninguna máquina Server Core en esta entrega.

---

## 4. Pruebas positivas, negativas e incidencias

| Comprobación | Resultado | Tipo |
|---|---|---|
| La memoria en uso de `DC01` recién arrancado coincide con el dato de la captura | 1 630 784 KB, 38,9 % de 4 GB | Medición |
| La aritmética de los dos escenarios | A = 0,25 + 4 + 4 + 4 = 12,25 GB; B = 0,25 + 4 + 2 + 4 = 10,25 GB; margen = 16 − total | Cálculo verificado |
| Los dos escenarios caben en el anfitrión sin superar el 77 % de la RAM | 76,6 % y 64,1 % | Positiva |
| Los dos clientes compatibles encendidos a la vez con ambos controladores, en el PC de casa | 14,25 GB como mínimo en el mejor caso: no recomendable | Negativa, documentada |
| Las cinco máquinas Windows y la MikroTik a la vez, en el portátil de clase | 19,25 GiB de 26 GiB disponibles; quedan 6,75 GiB (64,2 % de los 30 GiB visibles) | Positiva |

**Incidencias:** la medición se hizo a los dos minutos del arranque, momento en que algunos servicios aún están iniciándose.

---

## 5. Procedimiento de retorno, riesgos y limitaciones pendientes

**Retorno:** no procede, porque no se ha modificado ningún equipo.

**Riesgos:**
- Elegir Server Core para `DC02` y descubrir más tarde que el equipo del SAT no domina PowerShell o las herramientas remotas. Como no se puede convertir, habría que reinstalar; la instantánea y la copia de la tarea 7 no ayudan a cambiar de modalidad.
- Un controlador de dominio con poca memoria responde más despacio al cargar la base de datos; se ajustará con la medición real tras promocionarlo.

**Limitaciones:**
- **No hay medición propia en Server Core**: la cifra de 2 GB es una estimación basada en el mínimo oficial y en la medición de Desktop Experience, no en una máquina Core real.
- **La cifra de 4 GB menos de espacio en disco** procede de un libro sobre Windows Server 2022, no de Microsoft ni de Windows Server 2025. Las comparaciones oficiales de Microsoft sobre el tamaño en disco son de versiones anteriores y no se usan como cifra.
- **La lista de roles disponibles en Server Core** procede de la página de Microsoft para Windows Server 2022, 2019 y 2016; se asume que AD DS, DNS y los servicios de archivos siguen disponibles en 2025, lo que se comprobará al instalar `DC02`.
- Que RSAT no esté en Windows 11 Home procede de fuentes no oficiales.
- No se ha medido el espacio de disco ocupado por `DC01`.
- Los datos del portátil son del 17/11/2026, con el sistema anfitrión en un estado concreto; la memoria disponible puede variar según lo que esté abierto en Linux Mint.
- No se ha medido el rendimiento del SSD externo con varias máquinas en marcha (apartado 3.5).

---

## 6. Fuentes oficiales, URL, versión y fecha de consulta

Consultadas el **2026-11-30**.

**Microsoft:**
- Server Core frente a Server with Desktop Experience (Microsoft Learn): https://learn.microsoft.com/en-us/windows-server/get-started/getting-started-with-server-core
- Qué es la opción de instalación Server Core (Microsoft Learn; Windows Server 2016 a 2022): https://learn.microsoft.com/en-us/windows-server/administration/server-core/what-is-server-core
- Requisitos de hardware de Windows Server (Microsoft Learn): https://learn.microsoft.com/en-us/windows-server/get-started/hardware-requirements?tabs=cpu
- Roles, servicios de rol y características incluidos en Server Core (Microsoft Learn; Windows Server 2016 a 2022): https://learn.microsoft.com/el-gr/windows-server/administration/server-core/server-core-roles-and-services
- Comparar Server Core y Desktop Experience (Microsoft Learn, módulo de Windows Server 2019): https://learn.microsoft.com/training/modules/deploy-windows-server/2-compare-server-core-desktop-experience
- Server Core y Server with Desktop: cuál es mejor (blog de Windows Server, 2018): https://www.microsoft.com/en-us/windows-server/blog/2018/07/05/server-core-and-server-with-desktop-which-one-is-best-for-you/

**Datos del laboratorio (propios):**
- Inventario y diagnóstico de los equipos, medidas del portátil de clase del 17/11/2026 (repositorio personal `asir-lab`, `02-equipos-perifericos/02-inventari.md`): https://github.com/rljp0114-ai/asir-lab

**Fuentes complementarias no oficiales:**
- Requisitos técnicos de Windows Server 2022: diferencia de espacio entre Desktop Experience y Server Core (Packt, *Mastering Windows Server 2022*): https://packtpub.com/en-pl/product/mastering-windows-server-2022-fourth-edition-2-9781837634507/chapter/installing-and-managing-windows-server-2022/technical-requirements
- Requisitos mínimos de Windows Server 2025 (uBackup): https://ubackup.com/windows-server/server-2025-minimum-requirements-3703-gc.html
- RSAT en Windows 11: ediciones compatibles (Universidad de Vermont): https://www.uvm.edu/it/kb/article/installing-rsat/

**Uso de IA:** se ha utilizado la IA para fines de documentación.
