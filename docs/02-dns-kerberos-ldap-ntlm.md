# Entrega 2 · DNS, Kerberos, LDAP y NTLM

> Estado: **tarea 2 completada** · Última actualización: 2026-11-30
> Tarea de investigación: no modifica ningún equipo.

## 1. Necesidad de la empresa y resultado esperado

Para que un trabajador inicie sesión en cualquier equipo con su cuenta, el equipo debe **encontrar** un controlador de dominio, **demostrar** quién es el usuario y **consultar** el directorio. Cuatro tecnologías se reparten ese trabajo. Resultado esperado: entender qué hace cada una, distinguir el **protocolo de acceso al directorio** de la **tecnología de autenticación** y saber qué se verá en el laboratorio.

## 2. Explicación técnica, requisitos y alternativas

### 2.1 Qué hace cada una

| Tecnología | Función | Tipo |
|---|---|---|
| **DNS** | Traduce nombres a direcciones y, en Active Directory, **localiza** los controladores de dominio mediante registros SRV (p. ej. `_ldap._tcp.dc._msdcs.asix34.local`). Sin DNS correcto el cliente no encuentra el dominio | Resolución de nombres y localización |
| **Kerberos** | Protocolo de **autenticación** basado en tickets. Windows implementa Kerberos v5 y es el método preferido en dominios AD | Autenticación |
| **LDAP** | Protocolo para **consultar y modificar el directorio** (usuarios, grupos, equipos). Puertos 389 (sin cifrar o STARTTLS) y 636 (LDAPS); catálogo global en 3268/3269 | Acceso al directorio |
| **NTLM** | Protocolo antiguo de **autenticación** por desafío y respuesta. Hoy se usa sobre todo como alternativa cuando Kerberos no es posible | Autenticación (heredada) |

### 2.2 Kerberos: KDC y tickets

El **Centro de distribución de claves (KDC)** se ejecuta en cada controlador de dominio y tiene dos partes: el **servicio de autenticación (AS)** y el **servicio de concesión de tickets (TGS)**. El flujo, resumido:

1. El usuario se identifica ante el AS. Si la prueba es correcta, recibe un **TGT** (ticket de concesión de tickets).
2. Cuando necesita un recurso (p. ej. una carpeta compartida), presenta el TGT al TGS indicando el nombre del servicio (SPN).
3. El TGS devuelve un **ticket de servicio**, que el usuario presenta al servidor del recurso.

La contraseña no viaja por la red en cada acceso: el cliente reutiliza los tickets mientras son válidos. En el laboratorio se verán con `klist` (tarea 9).

### 2.3 NTLM

El servidor envía un desafío, el cliente responde cifrándolo con el hash de la contraseña y el controlador de dominio comprueba la respuesta. Funciona donde Kerberos no puede (por ejemplo, acceso por IP en lugar de por nombre). Microsoft lo clasifica como obsoleto y ha anunciado su desactivación progresiva por defecto en versiones futuras; hoy sigue disponible por compatibilidad.

### 2.4 Protocolo de directorio frente a tecnología de autenticación

| | LDAP | Kerberos |
|---|---|---|
| Responde a | «¿qué objetos existen y qué atributos tienen?» | «¿eres quien dices ser?» |
| Qué transporta | Consultas y cambios sobre el directorio | Tickets que prueban la identidad |
| Resultado | Datos del directorio | Identidad verificada |

Active Directory **usa LDAP como protocolo del directorio**, pero LDAP no equivale a AD: AD es el servicio de directorio y LDAP, una de las formas de hablar con él. LDAP también puede autenticar mediante «bind» con usuario y contraseña, y por eso no conviene decir que «solo consulta»; la distinción útil es que su función principal es el acceso al directorio, mientras que Kerberos y NTLM existen para **probar la identidad**.

### 2.5 Cómo colaboran al iniciar sesión

1. El cliente consulta **DNS** para localizar un DC.
2. Se autentica con **Kerberos** (o NTLM si no es posible).
3. Consulta datos del usuario y sus grupos en el directorio mediante **LDAP** y otros servicios de AD.

### 2.6 Requisitos y alternativas

- **DNS:** los clientes deben usar solo las IP de los controladores como DNS (`192.168.34.11` y, desde la Entrega 3, también `192.168.34.12`). El DNS público no conoce el dominio; se comprobó en la tarea 6 de la Entrega 1 con el dominio anterior `asirlab.lan`.
- **Hora:** Kerberos exige relojes cercanos entre cliente y DC; por defecto la tolerancia es de 5 minutos (dato de conocimiento general no contrastado en las fuentes consultadas: se verificará en la tarea 4 con `w32tm`).
- **Nombres:** Kerberos funciona con nombre, no con IP; con IP se recurre a NTLM.
- **Alternativas:** autenticación local por equipo (sin centralizar) o directorio LDAP independiente (OpenLDAP) sin Kerberos de Windows. Descartadas: AD ofrece las tres funciones integradas.

## 3. Estado anterior, decisiones y configuración aplicada

- **Estado anterior:** `DC01` sin dominio ni DNS; clientes con DNS público.
- **Decisiones:** DNS integrado en el DC con reenviadores 1.1.1.1 y 8.8.8.8; Kerberos como método principal; NTLM no se desactiva en el laboratorio, solo se observa cuándo aparece.
- **Configuración aplicada:** ninguna en esta tarea.

## 4. Pruebas positivas, negativas e incidencias

Se ejecutarán durante la entrega: `nslookup -type=SRV _ldap._tcp.dc._msdcs.asix34.local` (tarea 5), `klist` (tarea 9) y comprobación de acceso por IP frente a acceso por nombre (tarea 9, para ver NTLM frente a Kerberos). Resultado esperado negativo: si el cliente usa DNS público, el dominio no se encuentra. Incidencias: ninguna.

## 5. Retorno, riesgos y limitaciones

- **Retorno:** no procede.
- **Riesgos:** DNS mal configurado en los clientes impide unir el equipo; hora desajustada rompe Kerberos.
- **Limitaciones:** varias descripciones del flujo proceden de fuentes no oficiales; la tolerancia de 5 minutos no se ha contrastado en esta tarea; el calendario de retirada de NTLM puede cambiar.

## 6. Fuentes oficiales, URL, versión y fecha de consulta

Consultadas el **2026-11-30**.

- Visión general de la autenticación Kerberos (Microsoft Learn): https://learn.microsoft.com/windows-server/security/kerberos/kerberos-authentication-overview
- Visión general de NTLM (Microsoft Learn): https://learn.microsoft.com/windows-server/security/kerberos/ntlm-overview
- Desactivar NTLM por defecto (Windows IT Pro Blog, 29/01/2026): https://techcommunity.microsoft.com/blog/windows-itpro-blog/advancing-windows-security-disabling-ntlm-by-default/4489526
- Evolución de la autenticación en Windows (Windows IT Pro Blog): https://techcommunity.microsoft.com/blog/windows-itpro-blog/the-evolution-of-windows-authentication/3926848
- Puertos LDAP/LDAPS y catálogo global en un DC, [MS-ADTS] (Microsoft Learn): https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/1010e59a-cf64-410c-a05c-a3a6c715261a
- AD usa DNS para localizar controladores (TechNet, archivado): https://technet.microsoft.com/library/cc759186(v=ws.10).aspx

Complementarias no oficiales: Netwrix, NTLM frente a Kerberos (https://blog.netwrix.com/ntlm-vs-kerberos-authentication-differences); Netwrix, qué es Kerberos (https://blog.netwrix.com/what-is-kerberos); JumpCloud, Kerberos frente a LDAP (https://jumpcloud.com/blog/kerberos-vs-ldap).

**Uso de IA:** se ha utilizado la IA para fines de documentación.
