# Práctica 3 — Informe de análisis de vulnerabilidades

| Datos del informe | Información |
| --- | --- |
| Asignatura | Legislación y Seguridad Informática (LSI) |
| Autora | Lucía Castro Seoane |
| Equipo evaluado | Ordenador personal Windows 11 |
| Dirección IP objetivo | `127.0.0.1` (localhost) |
| Herramienta | Tenable Nessus Essentials Plus |
| Fecha del análisis | 10/12/2026 |
| Versión del informe | 1.0 — 17/12/2026 |
| Tipo de evaluación | Análisis de vulnerabilidades no autenticado |

La estructura del informe se ha adaptado de la metodología propuesta por Mansour Alharbi en *Writing a Penetration Testing Report* (SANS Institute, 2010). Aunque dicha referencia está orientada a pruebas de penetración, aquí se aplica a una evaluación de vulnerabilidades, sin afirmar que se haya realizado una intrusión completa.

## Índice

1. [Resumen ejecutivo](#1-resumen-ejecutivo)
2. [Metodología](#2-metodología)
3. [Resultados detallados](#3-resultados-detallados)
4. [Plan de medidas correctoras](#4-plan-de-medidas-correctoras)
5. [Conclusiones](#5-conclusiones)
6. [Referencias](#6-referencias)
7. [Anexos y evidencias](#7-anexos-y-evidencias)

## 1. Resumen ejecutivo

Se ha realizado un análisis de seguridad del ordenador personal utilizado para las prácticas de LSI mediante Nessus. La evaluación ha permitido identificar el sistema operativo, obtener información sobre los servicios activos y detectar posibles deficiencias en su configuración de seguridad.

Nessus registró **112 detecciones**, de las cuales 7 presentan una gravedad de seguridad asignada y 105 son informativas. El principal problema identificado está asociado al servidor gráfico X11 de MobaXterm, que admite acceso sin autenticación y del que el escáner pudo obtener una captura. También se identificaron problemas de confianza de certificados TLS en los servicios asociados a AnyDesk y Nessus.

La acción prioritaria recomendada consiste en revisar y restringir el servidor X11. A continuación, se propone revisar la exposición de los servicios y la validación de certificados. El análisis se limita al equipo local y no se realizó con credenciales, por lo que no permite afirmar que todos los parches y aplicaciones hayan sido comprobados ni que los servicios detectados sean accesibles desde otros dispositivos.

### 1.1. Alcance

| Elemento | Alcance efectivo |
| --- | --- |
| Sistema analizado | Portátil personal con Windows 11 |
| Objetivo | `127.0.0.1` |
| Número de equipos | 1 |
| Escáner | Local Scanner, ejecutado en el mismo ordenador |
| Tipo de análisis | Basic Network Scan, sin credenciales |
| Fuera de alcance de esta ejecución | Otras máquinas del laboratorio, resto de la red, exposición desde Internet y comprobaciones internas autenticadas |

La dirección `127.0.0.1` pertenece a la interfaz de loopback, por lo que Nessus analiza el propio equipo en el que está instalado. Este alcance permite valorar los servicios accesibles localmente, pero no sustituye un escaneo desde otro equipo.

El enunciado de la práctica propone seleccionar un subconjunto de máquinas del laboratorio y de la propia red. La ejecución documentada se centra únicamente en el portátil personal, por lo que no cubre por sí sola todo ese alcance literal. No se atribuyen resultados a las máquinas Debian de prácticas ni a otros dispositivos que no hayan sido analizados.

### 1.2. Objetivos

- Ampliar el estudio de reconocimiento de sistemas, puertos y servicios realizado en la práctica 2.
- Identificar posibles vulnerabilidades asociadas a los servicios del equipo.
- Clasificar los hallazgos por gravedad y analizar su impacto.
- Proponer medidas de mitigación y documentar las limitaciones del análisis.

### 1.3. Supuestos y limitaciones principales

Se utiliza un equipo propio autorizado para la realización de las pruebas. No se han ejecutado ataques manuales contra otros sistemas ni se ha llevado a cabo una explotación posterior a los hallazgos. El resultado depende de la configuración, de la conectividad y del conjunto de plugins disponible en el momento del escaneo.

La evaluación sin credenciales permite examinar servicios y respuestas a través de la red local del equipo, pero no confirma de forma exhaustiva las versiones de todos los programas, los parches instalados, los permisos o las políticas internas de Windows.

### 1.4. Cronología

| Actividad | Fecha y hora local |
| --- | --- |
| Inicio del análisis | 10/12/2026, 15:16:19 |
| Fin del análisis | 10/12/2026, 15:33:17 |
| Generación del informe HTML | 10/12/2026, 15:33:18 |
| Duración mostrada en la interfaz | 17 minutos |
| Revisión y documentación de resultados | 17/12/2026 |

El plugin 19506 indica una duración de escaneo de 995 segundos (16 minutos y 35 segundos). La interfaz muestra aproximadamente 17 minutos; son mediciones del mismo proceso presentadas con distinto detalle.

### 1.5. Resumen de hallazgos

| Gravedad | Detecciones |
| --- | ---: |
| Critical — Crítica | 2 |
| High — Alta | 0 |
| Medium — Media | 4 |
| Low — Baja | 1 |
| Info — Informativa | 105 |
| **Total** | **112** |

Las detecciones informativas representan aproximadamente el 93,75 % del total. No se consideran automáticamente vulnerabilidades explotables: incluyen información de servicios, puertos, protocolos y características del sistema.

El informe agrupado por plugin registra 45 plugins distintos: 2 críticos, 3 medios, 1 bajo y 39 informativos. Por ejemplo, el plugin 51192 aparece en dos puertos diferentes y genera dos detecciones de gravedad media. Por tanto, es importante diferenciar el número de plugins, las detecciones individuales y las categorías agrupadas de la interfaz.

Las dos detecciones críticas se relacionan con el mismo problema de control de acceso en X11. No deben interpretarse necesariamente como dos vulnerabilidades independientes.

### 1.6. Resumen de recomendaciones

1. Restringir o deshabilitar el servidor X11 si no se utiliza.
2. Revisar las interfaces de escucha, el Firewall de Windows y los servicios innecesarios.
3. Verificar los mecanismos de confianza de certificados de AnyDesk y Nessus.
4. Revisar el estado de actualizaciones y repetir la evaluación tras aplicar las correcciones.

## 2. Metodología

La metodología se organiza en tres fases, siguiendo la referencia del SANS y adaptándola a una evaluación automatizada de vulnerabilidades: planificación, ejecución técnica y elaboración del informe.

### 2.1. Planificación y configuración

Desde la interfaz local de Nessus se crea un nuevo análisis mediante la opción **Scans → New Scan → Basic Network Scan**.

| Parámetro | Configuración |
| --- | --- |
| Name | Práctica 3 - Análisis de vulnerabilidades |
| Description | Análisis de seguridad de mi equipo Windows |
| Folder | My Scans |
| Targets | `127.0.0.1` |
| Policy | Basic Network Scan |
| Scanner | Local Scanner |
| Credentials | Sin credenciales para comprobaciones autenticadas |

### 2.2. Ejecución técnica

Una vez guardada la configuración, se ejecuta el análisis mediante **Launch**. Nessus identifica servicios y realiza comprobaciones automatizadas mediante plugins. Al terminar, muestra el estado **Completed**.

La información del propio escáner (plugin 19506) confirma los siguientes parámetros:

| Parámetro | Valor registrado |
| --- | --- |
| Versión del motor | Nessus 10.12.7 |
| Build | R20088 |
| Versión de plugins | `202612100331` |
| Sistema del escáner | WINDOWS |
| Safe checks | Yes |
| Credentialed checks | No |
| Thorough tests | No |
| Web application tests | Disabled |
| CGI scanning | Disabled |
| Patch management checks | None |
| Nessus Plugin Signature Checking | Enabled |

La opción `Safe checks: yes` prioriza comprobaciones no destructivas; no implica que todas las pruebas sean inocuas ni que se haya realizado una explotación manual. En particular, el plugin de X11 sí obtuvo evidencia automática de una captura.

### 2.3. Clasificación y elaboración del informe

Se revisan las pestañas **Hosts**, **Vulnerabilities** y los informes HTML exportados. Para cada hallazgo relevante se conserva el identificador de plugin, el puerto, la gravedad, la puntuación CVSS que informa Nessus, la evidencia y la medida correctora propuesta.

CVSS permite representar la severidad técnica de una vulnerabilidad mediante una puntuación numérica. El análisis utiliza CVSS v3.0 como base de visualización, con puntuaciones CVSS v2 cuando el plugin no proporciona una valoración v3. No se convierten artificialmente las puntuaciones entre versiones.

| Gravedad en CVSS v3.0 | Intervalo |
| --- | --- |
| Baja | 0,1–3,9 |
| Media | 4,0–6,9 |
| Alta | 7,0–8,9 |
| Crítica | 9,0–10,0 |

Se conserva la gravedad indicada por Nessus incluso cuando el valor disponible es de CVSS v2. La prioridad de corrección tiene en cuenta también la exposición real, la función del servicio y la evidencia obtenida, no solo el valor numérico.

## 3. Resultados detallados

### 3.1. Identificación del sistema y servicios

Nessus identifica el objetivo como Windows 11 (plugin 11936, nivel de confianza del 70 %). El plugin 12053 resuelve `127.0.0.1` como localhost.

El plugin 14272 enumera 46 combinaciones únicas de puerto y protocolo: 16 TCP y 30 UDP. Se trata de información obtenida por el escáner local; no demuestra que todos los puertos sean alcanzables desde otra máquina. El nombre del plugin incluye “SSH”, pero eso no demuestra que el análisis se haya autenticado por SSH.

| Puerto | Protocolo | Servicio identificado o asociado |
| --- | --- | --- |
| 135 | TCP | RPC de Windows |
| 139 | TCP | NetBIOS Session Service |
| 445 | TCP | SMB, compartición de recursos de Windows |
| 3306 | TCP | MySQL (versión anunciada 9.7.2; plugin 10719) |
| 6000 | TCP | Servidor X11, proveedor Moba/X |
| 7070 | TCP | Servicio TLS con certificado AnyDesk Client |
| 8834 | TCP | Interfaz web de Nessus mediante TLS |
| 123 | UDP | Puerto asociado a NTP |

La detección de un servicio o una versión no constituye por sí misma una vulnerabilidad. Se utiliza para identificar la superficie de ataque y seleccionar las comprobaciones pertinentes.

### 3.2. Inventario de hallazgos de seguridad

| ID | Plugin | Puerto TCP | Gravedad Nessus | CVSS base |
| --- | --- | ---: | --- | --- |
| H-01 | 19948 — X11 Server Unauthenticated Access | 6000 | Crítica | 10,0 (v2) |
| H-02 | 66349 — X Server Unauthenticated Access: Screenshot | 6000 | Crítica | 10,0 (v2) |
| H-03 | 51192 — SSL Certificate Cannot Be Trusted | 7070 | Media | 6,5 (v3.0) |
| H-04 | 51192 — SSL Certificate Cannot Be Trusted | 8834 | Media | 6,5 (v3.0) |
| H-05 | 57582 — SSL Self-Signed Certificate | 7070 | Media | 6,5 (v3.0) |
| H-06 | 45411 — SSL Certificate with Wrong Hostname | 7070 | Media | 5,3 (v3.0) |
| H-07 | 10407 — X Server Detection | 6000 | Baja | 2,6 (v2) |

Los siguientes apartados desarrollan los siete resultados. Se agrupan las detecciones que comparten causa sin perder la correspondencia con los plugins originales.

### 3.3. H-01 y H-02 — Acceso sin autenticación a X11

| Campo | Resultado |
| --- | --- |
| Plugins | 19948 y 66349 |
| Objetivo | `127.0.0.1:6000/TCP` |
| Gravedad | Crítica |
| CVSS v2 | 10,0 |
| Referencia | CVE-1999-0526, indicado por ambos plugins |
| Servicio | X11 (Moba/X) |

**Descripción.** X11 permite que las aplicaciones gráficas utilicen un servidor de visualización. MobaXterm incorpora un servidor X para mostrar aplicaciones, entre ellas las que utilizan el reenvío X11 de SSH. Nessus detectó un acceso al servicio sin autenticación adecuada y pudo obtener una captura a través de dicho servicio.

**Evidencia.** El plugin 19948 identifica el acceso no autenticado. El plugin 66349 registra una captura obtenida y el plugin 10407 identifica el proveedor como Moba/X. Extracto de la salida:

```text
tcp/6000/x11
It was possible to gather the following screenshot of the remote computer.
```

La imagen original no se reproduce en este documento porque podría mostrar información privada de la sesión gráfica.

**Impacto.** Un cliente que pudiera acceder al servicio en esas condiciones podría obtener información visual de la sesión y, dependiendo de las capacidades disponibles, observar eventos de entrada o interactuar con aplicaciones gráficas. El riesgo afecta principalmente a la confidencialidad y a la integridad.

**Valoración.** Se ha constatado acceso desde el escáner local. No se ha comprobado si el puerto es accesible desde la red física. Los dos plugins describen manifestaciones del mismo problema de configuración.

**Solución propuesta.** Desactivar el servidor X o su escucha TCP si no se necesita; si se utiliza, aplicar control de acceso y limitar su exposición mediante el Firewall de Windows. Mantener el reenvío X11 de SSH restringido a conexiones autorizadas cuando resulte necesario.

### 3.4. H-03 y H-04 — Certificados TLS no confiables

| Campo | Resultado |
| --- | --- |
| Plugin | 51192 |
| Puertos | TCP/7070 y TCP/8834 |
| Gravedad | Media |
| CVSS v3.0 | 6,5 |

**Descripción.** Nessus no puede verificar la confianza de los certificados presentados por ambos servicios. Puede existir una comunicación cifrada sin que el cliente tenga una cadena de confianza válida para autenticar al servidor.

**Evidencia:**

| Puerto | Subject (CN) | Issuer (CN) |
| --- | --- | --- |
| 7070 | AnyDesk Client | AnyDesk Client |
| 8834 | Nombre del equipo local | Nessus Certification Authority |

En los dos servicios el motivo registrado es que la autoridad del certificado no es conocida por el escáner. En el caso de Nessus, el certificado es emitido por su propia autoridad, no necesariamente por una CA pública. El plugin 10863 proporciona información adicional de los certificados.

**Impacto.** Si un cliente acepta una identidad sin comprobarla, puede existir riesgo de suplantación en determinadas condiciones. La alerta no demuestra por sí sola ausencia de cifrado, falsificación del certificado ni interceptación real.

**Solución propuesta.** Verificar los certificados y sus mecanismos de confianza. Para la interfaz web de Nessus, valorar un certificado emitido por una CA de confianza para los clientes autorizados. En AnyDesk, revisar primero cómo la aplicación establece la identidad de sus pares, sin sustituir arbitrariamente el certificado interno.

### 3.5. H-05 — Certificado autofirmado

| Campo | Resultado |
| --- | --- |
| Plugin | 57582 |
| Puerto | TCP/7070 |
| Gravedad | Media |
| CVSS v3.0 | 6,5 |

**Descripción y evidencia.** El certificado identificado como AnyDesk Client es autofirmado y no pertenece a una cadena reconocida por Nessus. El sujeto y el emisor coinciden; el plugin 57582 confirma expresamente la autofirma.

**Impacto.** Si el cliente carece de un mecanismo alternativo de confianza, no puede verificar la identidad del servicio mediante una CA reconocida. No implica necesariamente cifrado débil ni una vulnerabilidad independiente de H-03.

**Solución propuesta.** Revisar la documentación y el mecanismo de confianza de AnyDesk, mantener la aplicación actualizada y restringir el servicio cuando no sea necesario.

### 3.6. H-06 — Nombre del certificado incorrecto

| Campo | Resultado |
| --- | --- |
| Plugin | 45411 |
| Puerto | TCP/7070 |
| Gravedad | Media |
| CVSS v3.0 | 5,3 |

**Descripción y evidencia.** El nombre esperado por el escáner es localhost, mientras que el certificado presenta el nombre común AnyDesk Client. La comprobación de identidad del plugin detecta esa discrepancia.

**Impacto.** En un servicio TLS que utiliza la identificación convencional por nombre, la discrepancia dificulta autenticar el destino. Debe verificarse si esa comparación es aplicable al diseño de AnyDesk antes de considerar que la alerta demuestra un fallo explotable.

**Solución propuesta.** Utilizar identidades de certificado adecuadas al servicio (SAN cuando corresponda) y conservar los mecanismos de verificación admitidos por la aplicación. No deshabilitar la validación para evitar una advertencia.

### 3.7. H-07 — Detección de servidor X11

| Campo | Resultado |
| --- | --- |
| Plugin | 10407 |
| Puerto | TCP/6000 |
| Gravedad | Baja |
| CVSS v2 | 2,6 |

**Evidencia:**

```text
X11 Version : 11.0
X11 Release : 12101024
X11 Vendor  : Moba/X
```

**Descripción e impacto.** El protocolo X11 clásico no cifra por sí mismo el tráfico gráfico. Si se utiliza directamente en una red sin protección adicional, la información puede quedar expuesta. Este hallazgo se relaciona con H-01 y H-02.

**Solución propuesta.** Evitar conexiones X11 directas innecesarias, limitar el acceso al servidor y utilizar su reenvío mediante SSH cuando proceda.

### 3.8. Relación con SSL/TLS y autoridades certificadoras de la práctica

Las detecciones de certificados permiten relacionar el análisis con el apartado de SSL/TLS de la práctica 3. Una comunicación TLS puede estar cifrada y, aun así, presentar una advertencia porque la identidad del servidor no puede validarse.

En los puertos 7070 y 8834, el plugin 56984 detectó soporte de TLS 1.2 y TLS 1.3. Por tanto, los avisos estudiados se refieren a condiciones de confianza e identidad del certificado, no a que esos servicios estén transmitiendo necesariamente en texto claro.

### 3.9. Limitaciones técnicas y avisos del escáner

| Evidencia | Interpretación |
| --- | --- |
| `Auth: Fail` y plugin 19506: `Credentialed checks: no` | El análisis terminó sin comprobaciones autenticadas. |
| Plugin 110723 — No Credentials Provided | Se detectó SMB en 445/TCP, pero no se habían configurado credenciales para sus comprobaciones locales. |
| Plugin 117886 — OS Security Patch Assessment Not Available | No se pudo obtener una evaluación completa de parches del sistema. |
| Network Interface Not Supported (avisos Notes facilitados) | La interfaz no admite ciertas operaciones de paquetes; el descubrimiento y la cobertura del escaneo pueden estar limitados. |
| Log4j DNS Failed Request (avisos Notes facilitados) | No se resolvió el dominio necesario para una prueba de Log4j. No prueba ni descarta esa vulnerabilidad. |
| Error with your feed (captura de la revisión) | Aparece un aviso sobre el feed al consultar los resultados. No se ha determinado su causa ni si existía en el momento del escaneo. |

El estado Completed indica que el trabajo terminó, no que todas las comprobaciones posibles hayan sido realizadas correctamente. Del mismo modo, cero hallazgos de gravedad alta no equivale a certificar que no existan vulnerabilidades altas.

## 4. Plan de medidas correctoras

| Prioridad propuesta | Hallazgos o condición | Acción recomendada | Verificación posterior |
| --- | --- | --- | --- |
| 1 — Inmediata | H-01, H-02 y H-07 | Restringir el acceso al servidor X11 o desactivarlo si no se necesita. | Comprobar la escucha y repetir el escaneo para validar que el acceso no autenticado ya no se detecta. |
| 2 — Alta | Inventario de servicios | Revisar los servicios que escuchan fuera de loopback y las reglas del Firewall de Windows. | Verificar la exposición real desde un equipo autorizado. |
| 3 — Media | H-03, H-05 y H-06 | Revisar los certificados y la identidad de AnyDesk según el mecanismo soportado por la aplicación. | Confirmar que la confianza y la identidad se validan correctamente. |
| 4 — Media | H-04 | Revisar la confianza del certificado de Nessus. | Verificar la conexión HTTPS mediante un cliente que confíe en la CA apropiada. |
| 5 — Media | Cobertura incompleta | Revisar actualizaciones, estado del feed y cobertura del escaneo. | Repetir el análisis con una configuración adecuada; valorar credenciales autorizadas para ampliar la inspección interna. |

No se han aplicado ni verificado estas correcciones como parte de la ejecución documentada. Constituyen un plan propuesto, no un registro de intervenciones ya realizadas.

## 5. Conclusiones

El análisis permitió identificar servicios activos y detectar debilidades de configuración del ordenador utilizado en las prácticas. Destacan las dos alertas críticas de X11, que comparten un problema de autenticación y para las que se dispone de evidencia automática de obtención de una captura.

Las alertas TLS muestran que no es suficiente cifrar la comunicación: también es necesario autenticar adecuadamente la identidad del servicio y establecer una cadena de confianza. En aplicaciones internas, algunas advertencias pueden ser compatibles con mecanismos legítimos de confianza privada, por lo que se requiere analizar su contexto.

Nessus ha resultado útil como herramienta de descubrimiento y evaluación inicial, pero sus detecciones no constituyen una certificación de ausencia de vulnerabilidades. El análisis no autenticado, la cobertura limitada por la interfaz y el uso de localhost impiden extender las conclusiones a todos los parches, perfiles, servicios externos o máquinas del laboratorio.

Para una evaluación más completa podría ampliarse el alcance a equipos autorizados del laboratorio y realizar una nueva comprobación tras aplicar las medidas correctoras.

## 6. Referencias

**Referencia metodológica:**

- Alharbi, M. A. (2010). [*Writing a Penetration Testing Report*](https://www.sans.org/white-papers/33343). SANS Institute, 29 de abril de 2010. Se ha adaptado su modelo de resumen ejecutivo, metodología, resultados detallados, recomendaciones y anexos al alcance de este análisis.

**Documentación técnica:**

- Tenable. [Credentialed Checks on Windows](https://docs.tenable.com/nessus/Content/CredentialedChecksOnWindows.htm).
- Tenable. [Plugin 19948 — X11 Server Unauthenticated Access](https://www.tenable.com/plugins/nessus/19948).
- Tenable. [Plugin 66349 — X Server Unauthenticated Access: Screenshot](https://www.tenable.com/plugins/nessus/66349).
- Tenable. [Plugin 51192 — SSL Certificate Cannot Be Trusted](https://www.tenable.com/plugins/nessus/51192).
- Tenable. [Plugin 57582 — SSL Self-Signed Certificate](https://www.tenable.com/plugins/nessus/57582).
- Tenable. [Plugin 45411 — SSL Certificate with Wrong Hostname](https://www.tenable.com/plugins/nessus/45411).
- Tenable. [Plugin 10407 — X Server Detection](https://www.tenable.com/plugins/nessus/10407).
- Tenable. [Custom SSL Certificates](https://docs.tenable.com/nessus/Content/CustomSSLCertificates.htm).

Las puntuaciones, los puertos y las evidencias del presente informe proceden de los resultados históricos exportados del escaneo del 10/12/2026, no de una nueva evaluación.

## 7. Anexos y evidencias

### Anexo A. Evidencias de Nessus

| Evidencia | Contenido |
| --- | --- |
| A1 | Captura de Settings → General: nombre del análisis, descripción y objetivo 127.0.0.1. |
| A2 | Captura de Hosts: estado Completed, Basic Network Scan, un objetivo y distribución de detecciones. |
| A3 | HTML con resumen por host: seis plugins de seguridad distintos y 39 informativos. |
| A4 | HTML detallado por host: 112 detecciones, información de ejecución y salidas técnicas. |
| A5 | HTML agrupado por plugin: identificadores y número de ocurrencias de cada plugin. |
| A6 | HTML detallado adicional por host. |

Los cuatro informes fueron generados el 10/12/2026 a las 15:33:18. Son distintas presentaciones de la misma ejecución, no cuatro escaneos independientes.

### Anexo B. Extracto de la información de ejecución

```text
Nessus version : 10.12.7
Nessus build : R20088
Plugin feed version : 202612100331
Scan policy used : Basic Network Scan
Scanner IP : 127.0.0.1
Safe checks : yes
Credentialed checks : no
Patch management checks : None
Web application tests : disabled
Scan duration : 995 sec
```

### Anexo C. Puertos registrados por el plugin 14272

**TCP (16):**

```text
135, 139, 445, 3306, 5040, 6000, 7070, 8834, 33060,
49664, 49665, 49666, 49667, 49672, 49676, 64558
```

**UDP (30):**

```text
123, 137, 138, 500, 1900, 3702, 4500, 5050, 5353, 5355,
21119, 50001, 50083, 50088, 50714, 51968, 52052, 55420,
56469, 56471, 58134, 58135, 58136, 61366, 61368, 61369,
61370, 62197, 62767, 64078
```

Esta enumeración reproduce las detecciones del escáner local; no certifica que los puertos sean accesibles externamente.

> **Tratamiento de evidencias:** los archivos HTML originales y la captura obtenida por X11 deben conservarse de forma privada para la defensa. Antes de publicar capturas en GitHub, deben ocultarse los nombres de cuenta, las direcciones o nombres internos innecesarios y cualquier información que aparezca en la sesión gráfica. En este documento se reproducen extractos técnicos seleccionados en lugar de la captura obtenida por el plugin.
