# Entrega 2 · Políticas de contraseña y bloqueo

> Estado: **tarea 3 (análisis) completada**; la aplicación es la tarea 8 · Última actualización: 2026-11-30

## 1. Necesidad de la empresa y resultado esperado

La empresa necesita que las contraseñas de los trabajadores resistan adivinaciones y ataques de fuerza bruta sin que los usuarios queden bloqueados a diario ni se bloquee la cuenta administradora. Resultado esperado: valores justificados de política de contraseña y de bloqueo, sus límites y medidas complementarias.

## 2. Explicación técnica, requisitos y alternativas

### 2.1 Parámetros

| Parámetro | Qué controla |
|---|---|
| Historial de contraseñas | Cuántas anteriores no se pueden reutilizar |
| Antigüedad máxima / mínima | Cada cuánto debe cambiarse / cuánto debe mantenerse (evita encadenar cambios para volver a la antigua) |
| Longitud mínima | Número mínimo de caracteres |
| Complejidad | Exige mezcla de tipos de carácter (tres de cuatro categorías) |
| Umbral de bloqueo | Intentos fallidos antes de bloquear la cuenta |
| Duración del bloqueo | Tiempo bloqueada (0 = hasta que un administrador la desbloquee) |
| Restablecer contador | Minutos tras los que se pone a cero el contador de fallos |

Reglas: si el umbral es mayor que 0, la duración debe ser mayor o igual que el tiempo de restablecimiento del contador. Estas directivas de cuenta se configuran en la directiva de dominio (*Default Domain Policy*), en *Configuración del equipo > Directivas > Configuración de Windows > Configuración de seguridad > Directivas de cuenta*.

### 2.2 Valores de referencia consultados

- Valores clásicos de dominio (documentación de Learn): longitud mínima 7, caducidad 42 días, antigüedad mínima 1 día, complejidad activada. **No se ha verificado qué valores trae por defecto Windows Server 2025**; se leerán en la tarea 8 antes de cambiarlos.
- Umbral de bloqueo por defecto: 0 (no bloquea nunca).
- Línea base de seguridad de Microsoft: 10 intentos, 15 minutos de bloqueo y 15 de restablecimiento. Microsoft explica que un umbral muy alto permite muchos intentos por hora y uno muy bajo facilita bloquear cuentas ajenas a propósito.
- NIST SP 800-63B-4 (julio de 2025), según fuentes secundarias: priorizar longitud sobre complejidad, no forzar cambios periódicos, comparar contra listas de contraseñas filtradas o comunes y recomendar autenticación multifactor. Cifras de longitud mínima en fuentes secundarias: 8 con otro factor y 15 si la contraseña es el único factor (**no verificado en el texto original de NIST**).

### 2.3 Directivas específicas (PSO)

Desde Windows Server 2008 pueden definirse **varias directivas por dominio** (objetos PSO). Solo se aplican a usuarios y grupos globales de seguridad, **no directamente a una OU**; para una OU se usa un grupo «sombra». Si hay varias, gana la de mayor prioridad (número menor). Requieren nivel funcional de dominio 2008 o superior.

### 2.4 Límites

- El umbral de bloqueo permite que un atacante bloquee cuentas ajenas (denegación de servicio).
- La complejidad obligatoria lleva a contraseñas previsibles (`Contraseña1!`).
- La caducidad frecuente lleva a variaciones pequeñas de la misma contraseña.
- Una contraseña robada o reutilizada no se detecta por la política.

### 2.5 Medidas complementarias

Longitud alta o frases de paso; lista de contraseñas prohibidas; autenticación multifactor en cuentas privilegiadas; cuentas administrativas separadas (`adm.nombre`); auditoría de inicios de sesión fallidos; formación de usuarios.

### 2.6 Propuesta para el laboratorio

| Parámetro | Valor propuesto | Motivo |
|---|---|---|
| Longitud mínima | 12 | Prioriza longitud (NIST) |
| Complejidad | Activada | Es el valor del dominio y no estorba con 12 caracteres |
| Caducidad máxima | 180 días | Compromiso: sin caducidad frecuente |
| Historial | 12 | Evita reutilizar |
| Umbral de bloqueo | 10 | Línea base de Microsoft |
| Duración / restablecer | 15 / 15 minutos | Línea base de Microsoft |
| PSO para administradores (`adm.*`) | Longitud 16 | Cuentas privilegiadas más exigentes |

Son valores propuestos, no verificados todavía en el sistema.

### 2.7 Alternativa descartada

Umbral 0 (sin bloqueo): evita el bloqueo malicioso pero deja la cuenta expuesta a fuerza bruta ilimitada sin medidas adicionales.

## 3. Estado anterior, decisiones y configuración aplicada

Estado anterior: `DC01` sin dominio; no hay directivas de dominio. Decisión: valores del apartado 2.6, a aplicar y verificar en la tarea 8. Configuración aplicada en esta tarea: ninguna.

## 4. Pruebas positivas, negativas e incidencias

Se realizarán en la tarea 8: contraseña de 8 caracteres rechazada y de 12+ aceptada; 10 fallos consecutivos sobre un usuario de prueba bloquean la cuenta; el desbloqueo funciona; **la cuenta administradora no se usa para la prueba de bloqueo**. Incidencias: ninguna.

## 5. Retorno, riesgos y limitaciones

- **Retorno:** restaurar los valores anteriores de la *Default Domain Policy* anotados antes del cambio.
- **Riesgo principal:** bloquear la única cuenta administradora. Mitigación: segunda cuenta administradora de emergencia con contraseña guardada fuera del laboratorio y pruebas de bloqueo solo con usuarios de prueba. Se verificará en la tarea 8 si la cuenta Administrador integrada queda afectada por el bloqueo; no se asume.
- **Limitaciones:** valores por defecto de Windows Server 2025 sin verificar; cifras de NIST obtenidas de fuentes secundarias; parte de la documentación oficial citada es de versiones antiguas.

## 6. Fuentes oficiales, URL, versión y fecha de consulta

Consultadas el **2026-11-30**.

- Directiva de contraseñas y directivas específicas (Microsoft Learn): https://learn.microsoft.com/en-us/windows/device-security/security-policy-settings/password-policy
- Configurar directivas de contraseña y propiedades de usuario (Microsoft Learn): https://learn.microsoft.com/en-us/training/modules/explore-authentication/8-configure-password-policies-user-properties
- Configuración del bloqueo de cuentas, línea base 10/15/15 (Microsoft Security Guidance): https://techcommunity.microsoft.com/blog/microsoft-security-baselines/configuring-account-lockout/701040
- Duración del bloqueo (Microsoft Learn): https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/account-lockout-duration
- Restablecer contador de bloqueo (Microsoft Learn): https://learn.microsoft.com/windows/security/threat-protection/security-policy-settings/reset-account-lockout-counter-after
- Umbral de bloqueo (TechNet, archivado): https://technet.Microsoft.com/en-us/library/hh994574.aspx
- Directivas específicas, grupos sombra (TechNet, archivado): https://learn.microsoft.com/ru-ru/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/cc770394(v=ws.10)

Complementarias no oficiales: Netwrix, directrices NIST (https://netwrix.com/en/resources/blog/nist-password-guidelines/); Malwarebytes, resumen NIST (https://www.malwarebytes.com/blog/news/2025/10/your-passwords-dont-need-so-many-fiddly-characters-nist-says).

**Uso de IA:** se ha utilizado la IA para fines de documentación.
