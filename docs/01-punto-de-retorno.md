# Entrega 1 · Copia y punto de retorno antes de instalar AD DS

> Estado: **tarea 7 completada** · Última actualización: 2026-11-30
> Esta tarea no modifica la configuración del servidor: crea y verifica los puntos de retorno desde VirtualBox.
> **Nota de 2026-12-14:** los puntos de retorno se crearon con el direccionamiento anterior (DC01 `192.168.34.21`, puerta `192.168.34.3`). Al restaurarlos, el servidor vuelve a esos valores y habrá que ajustarlos a `192.168.34.11` y `192.168.34.1` (`docs/01-disseny-domini.md`, apartado 2.6).

Este documento corresponde a la **tarea 7** de la Entrega 1: preparar una copia o un punto de retorno compatible con el estado actual y documentar cómo recuperarlo antes de instalar AD DS. Sigue el guion obligatorio de seis apartados.

---

## 1. Necesidad de la empresa y resultado esperado

La instalación de AD DS y la promoción del servidor a controlador de dominio cambian el sistema de forma profunda: crean la base de datos del directorio, el DNS integrado y la identidad del dominio. Si algo sale mal durante la Entrega 2, la empresa necesita poder volver al servidor limpio sin reinstalarlo.

**Resultado esperado:** disponer de un punto de retorno y de una copia independiente del servidor sin dominio, haber comprobado que la restauración funciona y tener documentado el procedimiento y sus límites.

---

## 2. Explicación técnica, requisitos y alternativas

### 2.1 Qué es cada mecanismo

| Mecanismo | Qué es | Dónde queda |
|---|---|---|
| **Instantánea** (snapshot) | Un punto de partida dentro de la propia VM. VirtualBox guarda una copia de los ajustes y, desde ese momento, escribe los cambios del disco en un disco diferencial; al restaurar, descarta esos cambios. Si se toma con la máquina encendida, guarda también su estado en ejecución | Junto a la VM, en el mismo almacenamiento |
| **Exportación** (`.ova`) | Un archivo único con los ajustes de la VM y una copia de sus discos, que se puede guardar aparte e importar como máquina nueva | Fichero independiente |
| **Clon** | Una segunda VM completa, con su propio disco | Otra VM del mismo anfitrión |
| **Copia de seguridad de Windows** | Una copia hecha por el propio sistema operativo, como el estado del sistema de un controlador | Fuera de la VM |

Una instantánea es rápida y cómoda, pero **no es una copia de seguridad**: depende del disco original y del mismo almacenamiento. Por eso se complementa con la exportación.

### 2.2 Cómo se recupera cada mecanismo

- **Instantánea:** con la máquina apagada, se selecciona en el panel de instantáneas y se restaura. Se descartan los cambios de ajustes y de disco posteriores y las instantáneas posteriores de esa rama.
- **Exportación:** se importa mediante *Archivo → Importar servicio virtualizado*, lo que crea una VM nueva. Si la VM original sigue existiendo, hay que reinicializar la dirección MAC de la tarjeta de red y no se pueden encender las dos a la vez, porque compartirían IP.

### 2.3 Por qué importa el momento: antes de AD DS

Un controlador de dominio mantiene un contador interno de cambios, el **USN**. Si se restaura una copia antigua de un controlador, el contador retrocede y el directorio queda incoherente con sus réplicas: es el llamado *USN rollback*. Desde Windows Server 2012, el controlador se protege consultando al hipervisor un identificador llamado VM-GenerationID, que cambia cuando la VM vuelve atrás en el tiempo; **si el hipervisor no lo ofrece, el sistema actúa como un controlador de Windows Server 2008 R2 o anterior, sin esa protección**. Las fuentes consultadas citan Hyper-V y VMware como hipervisores compatibles; VirtualBox no aparece en ellas, de modo que no se da por garantizado.

Microsoft indica además que un controlador de dominio no se debe restaurar ni revertir su base de datos por ningún medio que no sea una copia de seguridad compatible, y que no se debe usar la exportación sobre una VM con un controlador.

**Consecuencia:** revertir con una instantánea es seguro **mientras el servidor no tenga AD DS**. Después de promocionarlo, el retorno de un controlador no se hará con instantáneas (se tratará en la Entrega 4 con las herramientas de copia de Windows). Por eso este punto de retorno se prepara ahora.

### 2.4 Alternativas consideradas

| Alternativa | Valoración |
|---|---|
| Solo instantánea | Insuficiente: no protege si se daña el disco o la propia VM |
| Solo exportación | Más lenta de recuperar (hay que importar y volver a configurar) |
| Clon completo | Duplica el disco, con coste de espacio; la exportación cumple lo mismo y se puede guardar aparte |
| Instantánea + exportación | **Se elige**: rápida para el día a día y con copia independiente para un fallo grave |

---

## 3. Estado anterior, decisiones y configuración aplicada

### 3.1 Estado anterior

El servidor `DC01` es un Windows Server 2025 Standard Evaluation, en grupo de trabajo, con 4 GB de RAM, disco de 40 GB y una única tarjeta en la red interna `asir_lab` (`docs/01-disseny-domini.md`, apartado 3.1). No tiene AD DS ni DNS. Las comprobaciones realizadas hasta ahora (tareas 1 y 6) son de solo lectura.

### 3.2 Decisiones

- Mantener **dos instantáneas** y **una copia exportada**.
- Probar la restauración de la instantánea con un cambio de control, para demostrar que funciona.
- No importar la copia `.ova` como prueba (apartado 5).
- No subir la copia `.ova` al repositorio: pesa 7,5 GB y contiene el sistema completo, incluidas las credenciales locales.

### 3.3 Configuración aplicada

| Elemento | Dato | Evidencia |
|---|---|---|
| Instantánea 1 | `limpio-sin-AD`, tomada el 30/11/26 a las 14:43 | `evidencies/01/2026-11-30_vbox-dc01-limpio-instantaneas.png` |
| Instantánea 2 | `limpio-sin-AD-configurado-primera-tasca`, tomada a las 15:06, derivada de la anterior | idem |
| Copia exportada | `2026-11-30_DC01-limpio-sin-AD-primera-tasca.ova`, 7,5 GB (7 501 747 712 bytes), creada a las 15:08 y terminada a las 15:15, guardada en la carpeta Documentos del anfitrión (se ha ocultado la ruta) | `evidencies/01/2026-11-30_dc01-copia-ova.png` |

Se ha hecho por la interfaz de VirtualBox: *Máquina → Tomar instantánea* y *Archivo → Exportar servicio virtualizado*. No se registra si las instantáneas se tomaron con la máquina encendida o apagada. Entre las dos instantáneas, los únicos cambios documentados en el repositorio son comprobaciones de solo lectura.

### 3.4 Procedimiento de recuperación

**A. Volver a una instantánea (opción habitual):**
1. En Windows, apagar el servidor (*Inicio → Apagar*).
2. En VirtualBox, seleccionar `DC01` y abrir el panel de **Instantáneas**.
3. Seleccionar `limpio-sin-AD-configurado-primera-tasca` (o `limpio-sin-AD` para ir más atrás) y pulsar **Restaurar**.
4. Si VirtualBox ofrece guardar una instantánea del estado actual, desmarcarlo salvo que se quiera conservar.
5. Encender la máquina y comprobar `hostname`, `ipconfig` y que no hay rastro de los cambios descartados.

**B. Recuperar desde la copia `.ova` (si la VM o su disco se han dañado):**
1. Apagar y, si es necesario, eliminar la VM dañada.
2. *Archivo → Importar servicio virtualizado* y seleccionar el `.ova`.
3. En el asistente, reinicializar la dirección MAC si la VM original sigue en la lista.
4. Comprobar la red de la VM importada (red interna `asir_lab`) y encenderla. Verificar nombre, IP y que no hay dominio.
5. Nunca tener encendidas a la vez la VM original y la importada.

**Antes de promocionar el servidor (Entrega 2):** si se ha cambiado algo desde la última instantánea, tomar otra justo antes (`pre-AD-DS`) con la máquina apagada.

---

## 4. Pruebas positivas, negativas e incidencias

### 4.1 Prueba de restauración

| Paso | Resultado esperado | Resultado | Evidencia |
|---|---|---|---|
| Con la VM encendida, crear `C:\prueba-retorno` y ejecutar `Test-Path` | `True` | `True` | `evidencies/01/2026-11-30_retorno-prueba-carpeta-antes.png` |
| Apagar y restaurar `limpio-sin-AD-configurado-primera-tasca` | La carpeta desaparece | — | — |
| Encender y ejecutar `Test-Path C:\prueba-retorno` | `False` | `False` | `evidencies/01/2026-11-30_retorno-prueba-tras-restaurar.png` |
| `hostname` | `DC01` | `DC01` | idem |
| `ipconfig` | 192.168.34.21/24, puerta 192.168.34.3 | Coincide | idem |

### 4.2 Conclusiones

- **La restauración funciona**: el cambio de control (la carpeta) desapareció, y el nombre y la red volvieron a los valores del estado limpio.
- **Se descartó el estado actual** previo a la restauración, como estaba previsto.
- La copia exportada existe, con tamaño y fechas coherentes con una exportación completa.

### 4.3 Incidencias

- No se capturó el cuadro de confirmación de VirtualBox al restaurar, por lo que no se documenta su texto exacto; el efecto de la restauración sí está demostrado por la prueba.

---

## 5. Procedimiento de retorno, riesgos y limitaciones pendientes

**Retorno de esta tarea:** no procede, porque no modifica la configuración del servidor. La carpeta de prueba desapareció con la propia restauración.

**Riesgos:**
- **Tras promocionar el servidor, estas instantáneas dejan de ser una forma segura de volver atrás** (apartado 2.3). Restaurar una de ellas sobre un controlador ya promocionado puede provocar un USN rollback.
- Las instantáneas crecen con los cambios y dependen del disco base: si se pierde o se daña, se pierden todas.
- Eliminar una instantánea intermedia no es una operación trivial para el resto de la cadena; no se hará sin necesidad.

**Limitaciones:**
- **No se ha probado la importación de la copia `.ova`**, porque crearía una segunda VM de 40 GB con la misma IP y la misma MAC que la original, con riesgo de conflicto en la red del laboratorio. La integridad de la copia solo se ha comprobado por su tamaño y sus fechas.
- La copia `.ova` está en la carpeta Documentos del anfitrión; **no consta si está en un disco físico distinto del que guarda las VM**, por lo que no protege frente a un fallo del disco del anfitrión.
- No consta si VirtualBox expone el identificador VM-GenerationID a la VM; las fuentes consultadas solo citan Hyper-V y VMware.
- Las instantáneas no protegen a los clientes (Windows 11, Linux, MikroTik): solo a `DC01`.

---

## 6. Fuentes oficiales, URL, versión y fecha de consulta

Consultadas el **2026-11-30**.

**Oracle VirtualBox:**
- Instantáneas (manual de VirtualBox 6.0): https://docs.oracle.com/en/virtualization/virtualbox/6.0/user/snapshots.html
- `VBoxManage snapshot` (manual de VirtualBox 6.0): https://docs.oracle.com/en/virtualization/virtualbox/6.0/user/vboxmanage-snapshot.html
- `VBoxManage snapshot`, instantánea de una VM encendida (manual de VirtualBox 7.1, paquete de Debian): https://sources.debian.org/src/virtualbox/7.1.12-dfsg-2/doc/manual/en_US/man_VBoxManage-snapshot.xml
- Imágenes diferenciales y restauración de instantáneas (manual de VirtualBox 6.0): https://docs.oracle.com/en/virtualization/virtualbox/6.0/user/diffimages.html
- Importar y exportar máquinas virtuales (manual de VirtualBox 6.0): https://docs.oracle.com/en/virtualization/virtualbox/6.0/user/ovf.html

**Microsoft:**
- Virtualización segura de AD DS; USN rollback y VM-GenerationID: https://msdn.microsoft.com/library/jj156090.aspx
- Introducción a la virtualización de AD DS (Microsoft Learn): https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/introduction-to-active-directory-domain-services-ad-ds-virtualization-level-100
- Arquitectura de los controladores de dominio virtualizados (Microsoft Learn): https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/virtualized-domain-controller-architecture
- USN rollback y controladores virtualizados en Windows Server 2012 (blog archivado en Microsoft Learn): https://learn.microsoft.com/hu-hu/archive/blogs/reference_point/usn-rollback-virtualized-dcs-and-improvements-on-windows-server-2012
- Recomendaciones sobre controladores virtualizados, entre ellas no usar la exportación ni restaurar por otro medio que una copia compatible (blog archivado en Microsoft Learn): https://learn.microsoft.com/en-us/archive/blogs/matthewms/31-days-of-our-favorite-things-get-the-gremlin-out-of-your-active-directory-virtualization-infrastructure-with-windows-server-2012-part-27-of-31

**Fuentes complementarias no oficiales:**
- Guía de instantáneas de VirtualBox (mortenoh): https://mortenoh.github.io/msai-setup/virtualbox/snapshots/
- Cómo usar instantáneas en VirtualBox (TechRepublic): https://www.techrepublic.com/es/article/how-to-use-snapshots-in-virtualbox/
- Cómo exportar máquinas virtuales de VirtualBox como servicios virtualizados (TechRepublic): https://www.techrepublic.com/article/how-to-export-virtualbox-virtual-machines-as-appliances/
- Compatibilidad de VM-GenerationID con Hyper-V y VMware (ADSecurity): https://adsecurity.org/?p=265

**Uso de IA:** se ha utilizado la IA para fines de documentación.
