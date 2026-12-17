# Práctica 3 — Informe de análisis de vulnerabilidades

**Asignatura:** Legislación y Seguridad Informática  
**Fecha del análisis:** 10 de diciembre de 2026  
**Herramienta:** Tenable Nessus Essentials Plus  
**Equipo analizado:** PC-LUCIA (Windows 11)

## 1. Introducción y objetivos

En la práctica 2 se estudió el reconocimiento de sistemas, la identificación de servicios, los puertos accesibles y el fingerprinting. En este apartado se amplía ese estudio mediante un análisis de vulnerabilidades con Nessus, una herramienta que permite identificar servicios y posibles debilidades de seguridad mediante plugins especializados.

Los objetivos de este análisis son:

- Identificar el sistema operativo y los servicios detectables en el equipo.
- Detectar posibles vulnerabilidades y configuraciones inseguras.
- Clasificar los resultados según su gravedad y valorar su impacto.
- Proponer medidas correctoras para reducir el riesgo.
- Documentar el alcance, las evidencias y las limitaciones de las pruebas realizadas.

## 2. Alcance del análisis

Se utiliza como objetivo el ordenador personal desde el cual se realizan las prácticas. Nessus está instalado en Windows y se ejecuta contra la dirección de loopback `127.0.0.1`, por lo que el escáner y el sistema objeto de análisis se encuentran en el mismo equipo.

| Elemento | Valor |
| --- | --- |
| Equipo | PC-LUCIA |
| Sistema operativo identificado | Windows 11 |
| Dirección analizada | `127.0.0.1` |
| Número de equipos analizados | 1 |
| Ubicación del escáner | Equipo local Windows |
| Tipo de comprobación | Escaneo no autenticado |

El análisis permite estudiar los servicios accesibles desde el propio ordenador, pero no demuestra que todos esos servicios sean accesibles desde la red física o Internet. No se han incluido en este escaneo las máquinas Debian del laboratorio (`10.11.48.42` y `10.11.48.49`) ni otros equipos de la red. Por tanto, el alcance realizado es más reducido que el contemplado en el enunciado original.

## 3. Metodología y configuración de Nessus

### 3.1. Creación del análisis

Se accede a Nessus mediante su interfaz web local y se configura un nuevo análisis utilizando la plantilla **Basic Network Scan**.

En **Scans → New Scan**, se selecciona la plantilla y se introducen los siguientes datos:

| Parámetro | Configuración |
| --- | --- |
| Name | Práctica 3 - Análisis de vulnerabilidades |
| Description | Análisis de seguridad de mi equipo Windows |
| Folder | My Scans |
| Targets | `127.0.0.1` |
| Policy | Basic Network Scan |
| Scanner | Local Scanner |
| Comprobaciones autenticadas | No |

La plantilla permite realizar comprobaciones de servicios y vulnerabilidades mediante los plugins habilitados. No se configura una prueba de intrusión manual ni se utilizan exploits para comprometer el equipo.

### 3.2. Ejecución y recogida de resultados

Una vez guardada la configuración, se inicia el análisis con **Launch**. Al finalizar, se consultan las pestañas **Hosts**, **Vulnerabilities** y **Notes** y se generan los informes HTML correspondientes.

Los datos de ejecución obtenidos de Nessus, incluido el plugin informativo 19506, son los siguientes:

| Parámetro | Resultado |
| --- | --- |
| Edición | Nessus Essentials Plus |
| Versión del motor | 10.12.7 (R20088) |
| Versión de plugins | `202612100331` |
| Inicio | 10/12/2026, 15:16 |
| Fin | 10/12/2026, 15:33 |
| Duración aproximada | 17 minutos |
| Estado | Completed |
| Safe checks | Yes |
| Credentialed checks | No |
| Web application tests | Disabled |

Los resultados se clasifican según las categorías Critical, High, Medium, Low e Info. Nessus muestra puntuaciones CVSS (Common Vulnerability Scoring System) que ayudan a interpretar la severidad técnica de los hallazgos. En algunos plugins la puntuación disponible corresponde a CVSS v2 y en otros a CVSS v3.0; se conserva la versión indicada en cada caso.

## 4. Resumen de resultados

El informe detallado por host presenta el siguiente recuento:

| Gravedad | Número de detecciones |
| --- | ---: |
| Crítica (Critical) | 2 |
| Alta (High) | 0 |
| Media (Medium) | 4 |
| Baja (Low) | 1 |
| Informativa (Info) | 105 |
| **Total** | **112** |

De las 112 detecciones, 7 tienen gravedad de seguridad asignada y 105 son informativas. Estas últimas incluyen datos sobre identificación del sistema, puertos, protocolos y servicios, y no deben interpretarse automáticamente como vulnerabilidades explotables.

El resumen que agrupa los resultados por plugin presenta 2 críticas, 3 medias, 1 baja y 39 informativas (45 plugins distintos). La diferencia se debe a que un mismo plugin puede generar varias detecciones, como sucede con el plugin 51192, que se activa en dos puertos. Para mantener la coherencia, se utilizará el recuento de detecciones individuales del informe detallado.

### 4.1. Servicios y puertos relevantes

| Puerto | Protocolo | Servicio o identificación observada |
| --- | --- | --- |
| 135 | TCP | RPC de Windows |
| 139 | TCP | NetBIOS Session Service |
| 445 | TCP | SMB, compartición de recursos de Windows |
| 3306 | TCP | MySQL |
| 6000 | TCP | Servidor gráfico X11 (Moba/X) |
| 7070 | TCP | Servicio con certificado identificado como AnyDesk Client |
| 8834 | TCP | Interfaz web de Nessus |
| 123 | UDP | NTP |

Esta información facilita el reconocimiento de la superficie de ataque del equipo. La detección local de un puerto no implica necesariamente que el servicio esté expuesto a otros ordenadores.

## 5. Análisis de vulnerabilidades detectadas

| Plugin ID | Hallazgo | Puerto TCP | Gravedad | CVSS |
| --- | --- | --- | --- | --- |
| 66349 | X Server Unauthenticated Access: Screenshot | 6000 | Crítica | 10.0 (v2) |
| 19948 | X11 Server Unauthenticated Access | 6000 | Crítica | 10.0 (v2) |
| 51192 | SSL Certificate Cannot Be Trusted | 7070, 8834 | Media | 6.5 (v3.0) |
| 57582 | SSL Self-Signed Certificate | 7070 | Media | 6.5 (v3.0) |
| 45411 | SSL Certificate with Wrong Hostname | 7070 | Media | 5.3 (v3.0) |
| 10407 | X Server Detection | 6000 | Baja | 2.6 (v2) |

### 5.1. Acceso no autenticado al servidor X11 y obtención de capturas

**Plugins:** 19948 y 66349  
**Gravedad:** crítica  
**CVSS:** 10.0 (v2)  
**Referencia:** [CVE-1999-0526](https://www.tenable.com/plugins/nessus/19948)  
**Servicio afectado:** X11, TCP/6000.

X11 es un sistema gráfico que permite que aplicaciones cliente utilicen un servidor de visualización. En el entorno de prácticas, MobaXterm incorpora un servidor X para mostrar aplicaciones gráficas remotas mediante funcionalidades como el reenvío X11 de SSH.

Nessus detecta que el servidor X admite conexiones sin autenticación adecuada. El plugin 66349 informa además de que el escáner pudo obtener una captura de pantalla desde el servicio, lo que aporta evidencia adicional del problema.

El plugin 10407 identifica el proveedor del servidor como `Moba/X`, lo que permite relacionarlo con el entorno gráfico de MobaXterm. Los dos hallazgos críticos describen manifestaciones del mismo problema de acceso no autenticado; no son necesariamente dos fallos independientes.

**Impacto:** una entidad con acceso al servicio podría obtener información visual de la sesión gráfica y, dependiendo de las capacidades disponibles, observar eventos de entrada o interactuar con aplicaciones. Esto afecta a la confidencialidad y puede comprometer la integridad de la sesión.

**Evidencia:** detección en `127.0.0.1:6000` y resultado positivo del plugin de captura. No se ha comprobado si otro equipo de la red puede acceder a ese puerto. No se adjunta la captura obtenida por el plugin, ya que podría contener datos personales.

**Medidas correctoras:**

- Desactivar el servidor X de MobaXterm si no se necesita.
- Si se requiere X11, activar su control de acceso y utilizar el reenvío X11 de SSH de forma controlada, sin exponer innecesariamente el servidor a la red.
- Restringir mediante el Firewall de Windows las conexiones entrantes al puerto 6000 que no sean necesarias.
- Verificar las interfaces de escucha y repetir el análisis tras aplicar los cambios.

### 5.2. Certificados SSL/TLS no confiables

**Plugin:** 51192  
**Gravedad:** media  
**CVSS:** 6.5 (v3.0)  
**Servicios afectados:** TCP/7070 y TCP/8834.

Nessus detecta certificados cuya cadena de confianza no puede verificar con las autoridades certificadoras que reconoce.

En el puerto 7070, el informe muestra un certificado con los siguientes campos:

- Subject: `CN=AnyDesk Client`.
- Issuer: `CN=AnyDesk Client`.

En el puerto 8834, correspondiente al propio servicio de Nessus, el informe identifica un certificado de servidor para el equipo `pc-lucia` emitido por `Nessus Certification Authority`.

Esto se relaciona con el apartado de autoridades certificadoras de esta práctica: un certificado puede permitir una comunicación cifrada y, al mismo tiempo, no proporcionar una identidad verificable para un cliente que desconoce su CA.

**Impacto:** si el cliente no verifica correctamente la identidad del servidor, existe riesgo de suplantación en determinadas condiciones. La alerta no demuestra que el tráfico se haya descifrado ni que se haya producido un ataque. En aplicaciones internas el uso de una CA privada puede ser legítimo.

**Medidas correctoras:** comprobar que el certificado es el previsto por la aplicación, verificar su huella o cadena por un canal de confianza, utilizar certificados adecuados para el servicio cuando sea posible y evitar aceptar certificados desconocidos sin verificar su origen. Para Nessus, se puede configurar un certificado de servidor emitido por una CA de confianza para los clientes autorizados.

### 5.3. Certificado autofirmado

**Plugin:** 57582  
**Gravedad:** media  
**CVSS:** 6.5 (v3.0)  
**Puerto:** TCP/7070.

El plugin detecta que el certificado de AnyDesk identificado en este puerto es autofirmado y no pertenece a una cadena reconocida por el escáner.

**Impacto:** si no existe un mecanismo de confianza alternativo, no se puede validar su identidad a través de una CA reconocida. No significa por sí solo que el certificado haya sido falsificado o que el cifrado sea débil.

**Medida correctora:** revisar la documentación y el mecanismo de autenticación de la aplicación, restringir el acceso al servicio si no es necesario y comprobar la validez de su configuración criptográfica. No se debe sustituir indiscriminadamente el certificado interno de una aplicación si esta gestiona su propia confianza.

### 5.4. Nombre del certificado distinto al del equipo

**Plugin:** 45411  
**Gravedad:** media  
**CVSS:** 5.3 (v3.0)  
**Puerto:** TCP/7070.

El escáner se conecta a localhost, mientras que el nombre del certificado identificado en el servicio es `AnyDesk Client`. Nessus informa de una discrepancia entre la identidad esperada y la presentada.

**Impacto:** en un servicio TLS que utiliza la identificación convencional por nombre, un certificado que no corresponde al destino dificulta autenticar al servidor. En este caso concreto, debe comprobarse cómo autentica AnyDesk a sus pares antes de considerar que la alerta demuestra un fallo explotable.

**Medida correctora:** utilizar certificados con identidades adecuadas al servicio (SAN cuando corresponda), validar la identidad mediante el mecanismo soportado por la aplicación y no deshabilitar la verificación de certificados para evitar advertencias.

### 5.5. Detección del servidor X11

**Plugin:** 10407  
**Gravedad:** baja  
**CVSS:** 2.6 (v2)  
**Puerto:** TCP/6000.

El escáner identifica un servidor X11 activo. El protocolo X11 clásico no incorpora por sí mismo el cifrado del tráfico gráfico.

**Impacto:** si se utiliza directamente en una red sin protección adicional, la información puede quedar expuesta a la observación del tráfico. Este hallazgo se relaciona con las dos alertas críticas anteriores.

**Medida correctora:** evitar conexiones X11 directas innecesarias, utilizar reenvío X11 mediante SSH cuando proceda y limitar el acceso al servidor gráfico.

## 6. Limitaciones del análisis

Durante el escaneo se obtuvieron avisos que deben tenerse en cuenta al interpretar los resultados:

| Aviso | Interpretación |
| --- | --- |
| Authentication: Fail / No Credentials Provided (110723) | No se proporcionaron credenciales para SMB; no se completó una inspección autenticada del sistema. |
| OS Security Patch Assessment Not Available (117886) | No fue posible evaluar completamente los parches de seguridad del sistema operativo. |
| Network Interface Not Supported | La interfaz utilizada no admite determinadas operaciones de construcción de paquetes, lo que limita la detección de hosts y el escaneo completo de puertos. |
| Log4j DNS Failed Request | No se pudo resolver el dominio requerido para una comprobación de Log4j. No es evidencia de que Log4j esté presente o ausente. |
| Error with your feed | La interfaz muestra un aviso relativo al feed en el momento de consultar los resultados. Se conserva la versión de plugins registrada durante el escaneo; no se ha determinado la causa del aviso ni si afecta a futuras actualizaciones. |

El resultado Completed indica que el trabajo de escaneo terminó, no que todas las comprobaciones hayan podido ejecutarse correctamente. La ausencia de vulnerabilidades altas tampoco garantiza que el sistema esté libre de ellas.

Además, al analizar exclusivamente `127.0.0.1`, no se evalúa la exposición efectiva desde una segunda máquina ni se verifica todo el conjunto de equipos requerido en el enunciado. No se ha realizado una prueba de explotación manual ni un nuevo escaneo posterior a la corrección.

## 7. Plan de medidas correctoras

| Prioridad propuesta | Medida | Justificación |
| --- | --- | --- |
| 1 — Inmediata | Revisar, restringir o desactivar el servidor X11 de MobaXterm. | Es el problema con mayor severidad técnica detectada y existe evidencia del acceso al servicio desde el equipo local. |
| 2 — Alta | Comprobar qué servicios escuchan en interfaces externas y revisar el Firewall de Windows. | Permite determinar si los servicios detectados localmente tienen exposición innecesaria a la red. |
| 3 — Media | Revisar los certificados de los servicios AnyDesk y Nessus. | Reduce riesgos de identidad y confianza sin confundir certificados privados legítimos con compromisos demostrados. |
| 4 — Media | Revisar actualizaciones de Windows y de las aplicaciones instaladas. | La evaluación de parches no pudo completarse. |
| 5 — Verificación | Comprobar el estado del feed, realizar un nuevo escaneo con una interfaz adecuada y, cuando proceda, credenciales autorizadas. | Permite mejorar la cobertura y comprobar que las medidas aplicadas han reducido las detecciones. |

Las medidas se proponen como actuaciones posteriores. No se presentan como cambios ya realizados ni se atribuyen resultados a un segundo análisis que no se ha ejecutado.

## 8. Conclusiones

El análisis con Nessus ha permitido identificar servicios activos en el equipo Windows, obtener información sobre sus protocolos y detectar configuraciones que merecen revisión.

El principal resultado son las dos detecciones críticas asociadas al acceso no autenticado al servidor X11 de MobaXterm. El informe del escáner incorpora evidencia de obtención de una captura, por lo que se recomienda revisar especialmente la configuración y las restricciones del servidor gráfico.

Asimismo, las detecciones relativas a certificados TLS ilustran la importancia de comprobar la identidad de los servicios y validar sus cadenas de confianza, tal como se ha estudiado en el apartado de autoridades certificadoras de la práctica.

Este trabajo constituye una evaluación inicial del equipo local. Sus resultados deben interpretarse teniendo en cuenta las comprobaciones no autenticadas, las limitaciones de la interfaz y el alcance exclusivamente local. Para completar el alcance del enunciado sería necesario, en una fase adicional y con autorización, extender el análisis a un subconjunto de las máquinas del laboratorio y de la red, y verificar las medidas correctoras mediante un nuevo escaneo.

## 9. Evidencias y documentación de referencia

### Evidencias del análisis

- Captura de la configuración de Nessus: plantilla Basic Network Scan, objetivo `127.0.0.1`.
- Captura de la pantalla Hosts: estado Completed, un equipo y distribución de hallazgos.
- Informes HTML generados por Nessus: resultados detallados por host, resultados agrupados por plugin y resumen de severidades.
- Avisos de la pestaña Notes: limitaciones del análisis.

> Para incorporar estas evidencias al repositorio, se recomienda adjuntar capturas depuradas que no muestren nombres de cuenta, capturas del escritorio obtenidas por plugins ni otros datos personales innecesarios. Los informes originales pueden conservarse de forma privada para la defensa.

### Referencias

- [Tenable — Plantillas de análisis de Nessus](https://docs.tenable.com/nessus/10_9/Content/ScanAndPolicyTemplates.htm).
- [Tenable — Plugin 19948: X11 Server Unauthenticated Access](https://www.tenable.com/plugins/nessus/19948).
- [Tenable — Plugin 66349: X Server Unauthenticated Access: Screenshot](https://www.tenable.com/plugins/nessus/66349).
- [Tenable — Plugin 51192: SSL Certificate Cannot Be Trusted](https://www.tenable.com/plugins/nessus/51192).
- [Tenable — Plugin 45411: SSL Certificate with Wrong Hostname](https://www.tenable.com/plugins/nessus/45411).
- [Tenable — Certificados personalizados del servidor Nessus](https://docs.tenable.com/nessus/Content/CustomSSLCertificates.htm).
- Referencia metodológica indicada en el enunciado: SANS Institute, *Writing a Penetration Testing Report*.
- Informes HTML del escaneo «Práctica 3 - Análisis de vulnerabilidades», generados el 10/12/2026.
