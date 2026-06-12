# 📋 ENTREGA - Investigación y Desarrollo de la Taxonomía de Incidentes de Ciberseguridad

**ID Actividad:** 2.a.01  
**RA y CE Evaluados:** RA2, CE a  
**Formato:** Documento único en Markdown

---

## 👥 Datos del Grupo

| Campo                   | Contenido                                                                     |
| ----------------------- | ----------------------------------------------------------------------------- |
| **Nombres de miembros** | Nerea Candón Ramos, Asier González, Inca Vico Prieto, Adrián Sánchez Torrejón |
| **Número de miembros**  | 4                                                                             |
| **URL del repositorio** | https://github.com/IES-Rafael-Alberti/2526-u2-2-1-taxonomia-grupo-1_2526/     |
| **Rama principal**      | master                                                                        |
| **Fecha de entrega**    | 15/01/2026                                                                    |

---

## 🎯 Agrupaciones Seleccionadas

### ✅ Agrupación 1: FRAUDE

**Descripción:** La agrupación fraude engloba incidentes de seguridad en los que un atacante engaña a personas u organizaciones con el objetivo de obtener un beneficio económico o acceso no autorizado a información, servicios o recursos. Estos incidentes suelen apoyarse en técnicas de ingeniería social, suplantación de identidad o uso indebido de credenciales.


**Tipos documentados:** 5

---

### ✅ Agrupación 2: CONTENIDO ABUSIVO

**Descripción:** La agrupación contenido abusivo incluye incidentes relacionados con la difusión de contenidos no deseados, engañosos o maliciosos que afectan a usuarios y sistemas, como spam, mensajes fraudulentos o campañas masivas de envío. Aunque no siempre implican una intrusión directa, pueden ser la puerta de entrada a fraudes, malware u otros incidentes de seguridad.


**Tipos documentados:** 5

---

## 📚 DOCUMENTACIÓN COMPLETA - AGRUPACIÓN 1

### Tipo 1: Suplantación de Identidad

#### Características

| Campo              | Contenido                                                                                                                                                                                                                                                                                                                                                                                   |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Descripción**    | La suplantación de identidad es un incidente de seguridad en el que un atacante se hace pasar por una persona, empresa o entidad legítima para engañar a otras personas o sistemas, con el objetivo de obtener información sensible, acceso no autorizado o realizar acciones fraudulentas.                                                                                                 |
| **Funcionamiento** | El atacante obtiene datos de la víctima (nombre, correos, contraseñas o documentos) mediante técnicas como phishing, malware o filtraciones previas. Después utiliza esa información para hacerse pasar por la víctima en correos, redes sociales o sistemas corporativos. Una vez suplantada la identidad, puede solicitar información, realizar pagos o acceder a servicios restringidos. |
| **Identificación** | Solicitudes inusuales de información o dinero, accesos desde ubicaciones o dispositivos desconocidos, cambios de contraseña no solicitados, correos o mensajes con tono urgente o errores sutiles, y registros de acceso (logs) con horarios o IPs anómalas.                                                                                                                                |
| **Protección**     | Uso de autenticación multifactor, formación a usuarios para detectar phishing, verificación de identidad antes de realizar acciones sensibles, contraseñas robustas y únicas, monitorización de accesos y revisión periódica de logs y alertas de seguridad.                                                                                                                                |  |



#### Caso Real

| Parámetro                   | Contenido                                                                                                                                                                                                                                                                        |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **URL**                     | https://www.incibe.es/ciudadania/avisos/campana-de-smishing-que-suplanta-empresas-de-paqueteria-con-la-excusa-de-que                                                                                                                                                             |
| **Breve Descripción**       | INCIBE alertó de una campaña de smishing en la que los atacantes se hacían pasar por empresas de paquetería mediante SMS. Los mensajes informaban de supuestos problemas con un envío y redirigían a páginas web fraudulentas donde se solicitaban datos personales y bancarios. |
| **Agrupación/Tipo**         | Agrupación 1 ,Tipo 1 (Suplantación de identidad)                                                                                                                                                                                                                                 |
| **Origen**                  | Externo                                                                                                                                                                                                                                                                          |
| **Perfiles Afectados**      | Usuarios generales, clientes particulares                                                                                                                                                                                                                                        |
| **Nº y Tipología Sistemas** | Múltiples dispositivos de usuario: teléfonos móviles y ordenadores personales                                                                                                                                                                                                    |
| **Categoría Sistemas**      | Media                                                                                                                                                                                                                                                                            |
| **Peligrosidad**            | 4 (Alta)                                                                                                                                                                                                                                                                         |
| **Impacto**                 | L4 (Alto)                                                                                                                                                                                                                                                                        |
| **Prioridad Asignada**      | Alta                                                                                                                                                                                                                                                                             |

---

### Tipo 2: Uso de recursos no autorizados

#### Características

| Campo              | Contenido                                                                                                                                                                                                                                                                                                                                                       |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Descripción**    | El uso de recursos no autorizados es un incidente de seguridad en el que un usuario o atacante emplea sistemas, aplicaciones, cuentas o recursos de la organización sin permiso, o para fines distintos a los permitidos por la política de seguridad.                                                                                                          |
| **Funcionamiento** | El incidente se produce cuando un usuario obtiene acceso legítimo o ilegítimo a un recurso y lo utiliza fuera de su propósito autorizado. Puede deberse a credenciales compartidas, configuraciones incorrectas, falta de controles de acceso o abuso de privilegios. Esto permite consumir recursos, acceder a información o ejecutar servicios no permitidos. |
| **Identificación** | Uso de aplicaciones no autorizadas, consumo anómalo de CPU, memoria o red, accesos fuera del horario habitual, logs con ejecuciones de servicios desconocidos, cuentas usando privilegios que no les corresponden.                                                                                                                                              |
| **Protección**     | Definición clara de políticas de uso aceptable, control de accesos por roles, monitorización del uso de recursos, auditoría periódica de cuentas y permisos, y formación a los usuarios sobre el uso correcto de los sistemas.                                                                                                                                  |

#### Caso Real

| Parámetro                   | Contenido                                                                                                                                                                                                                                                                                                                                                                                          |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **URL**                     | https://cincodias.elpais.com/companias/2025-01-15/telefonica-sufre-un-ciberataque-con-el-robo-de-23-gigas-de-datos.html                                                                                                                                                                                                                                                                            |
| **Breve Descripción**       | Telefónica sufrió un ciberataque en el que atacantes usaron accesos no autorizados a su sistema de ticketing interno (Jira), aprovechando credenciales expuestas para extraer unos 2,3 GB de datos corporativos y de clientes. El acceso indebido a este sistema interno representa un uso no autorizado de recursos/sistemas que afectó al rendimiento y a la confidencialidad de la información. |
| **Agrupación/Tipo**         | Agrupación 1 , Tipo 2 (Uso de recursos no autorizados)                                                                                                                                                                                                                                                                                                                                             |
| **Origen**                  | Externo                                                                                                                                                                                                                                                                                                                                                                                            |
| **Perfiles Afectados**      | Personal TI y empleados, con repercusiones indirectas para clientes                                                                                                                                                                                                                                                                                                                                |
| **Nº y Tipología Sistemas** | 1 sistema interno: servidor/instancia de ticketing corporativo                                                                                                                                                                                                                                                                                                                                     |
| **Categoría Sistemas**      | Alta                                                                                                                                                                                                                                                                                                                                                                                               |
| **Peligrosidad**            | 4 (Alta)                                                                                                                                                                                                                                                                                                                                                                                           |
| **Impacto**                 | L4 (Alto)                                                                                                                                                                                                                                                                                                                                                                                          |
| **Prioridad Asignada**      | Alta                                                                                                                                                                                                                                                                                                                                                                                               |

---

### Tipo 3: Derechos de propiedad Intelectual

#### Características

| Campo              | Contenido                                                                                                                                                                                                                                                                                                               |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Descripción**    | Caso en el que una empresa usa copia parte del software de otra, por ejemplo APIs, y eso acaba en un conflicto por copyright.                                                                                                                                                                                           |
| **Funcionamiento** | 1) Quieres que tu producto sea compatible con desarrolladores que ya saben usar X tecnología. 2) Copias la “forma” de la API (su estructura/nombres) para que sea familiar. 3) El dueño del software dice que eso es copia con derechos de autor. 4) Un tribunal decide si es infracción o si entra dentro de fair use. |
| **Identificación** | Cosas que suelen delatarlo en una empresa: no hay control de licencias, se meten librerías/código externo sin revisar, aparecen commits con interfaces copiadas, y de repente llegan avisos de legal o reclamaciones. Evidencias: repos, historial de commits, archivos de licencias, comparativas de código.           |
| **Protección**     | Tener un proceso básico de license compliance: inventario de dependencias, SBOM, revisión legal cuando se use software de terceros, herramientas SCA para detectar licencias, y políticas claras para “copiar/reimplementar” APIs o SDKs.                                                                               |

#### Caso Real

| Parámetro                   | Contenido                                                                                                                                                                                                                                                                                                                                       |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **URL**                     | https://www.supremecourt.gov/opinions/20pdf/18-956_d18f.pdf , https://www.cecolda.org.co/index.php/informacion/noticias/corte-suprema-de-estados-unidos-falla-el-caso-oracle-vs-google , https://www.xataka.com/empresas-y-economia/google-le-gana-partida-a-oracle-corte-suprema-ee-uu-sentencia-que-uso-java-android-legitimo                 |
| **Breve Descripción**       | Google y Oracle acabaron en juicio porque Google, para crear Android, copió parte del Java SE API. La Corte Suprema dijo que ese uso contaba como uso legítimo, entre otras cosas porque era para permitir a los desarrolladores usar conocimientos previos en un entorno nuevo. Se menciona que copiaron alrededor de 11.500 líneas de la API. |
| **Agrupación/Tipo**         | Fraude: Derechos de propiedad intelectual                                                                                                                                                                                                                                                                                                       |
| **Origen**                  | Interno, porque nace de una decisión de diseño y desarrollo dentro de la empresa                                                                                                                                                                                                                                                                |
| **Perfiles Afectados**      | Sobre todo desarrolladores, arquitectura y legal.                                                                                                                                                                                                                                                                                               |
| **Nº y Tipología Sistemas** | Repositorios de código (Android), sistemas de build/CI, gestión de dependencias, documentación técnica, y herramientas internas donde se decide qué partes se implementan.                                                                                                                                                                      |
| **Categoría Sistemas**      | Crítica, porque afecta a una plataforma central (Android) y a su compatibilidad con desarrolladores.                                                                                                                                                                                                                                            |
| **Peligrosidad**            | 4/5 (Alta): si sale mal, puede costar muchísimo dinero, obligar a reescribir partes importantes y frenar el producto.                                                                                                                                                                                                                           |
| **Impacto**                 | L4 (Alto): impacto económico y legal, reputación y cambios técnicos grandes si el fallo obliga a rediseñar.                                                                                                                                                                                                                                     |
| **Prioridad Asignada**      | Alta.                                                                                                                                                                                                                                                                                                                                           |

---

### Tipo 4: Phishing

#### Características

| Campo              | Contenido                                                                                                                                                                                                                                                                                      |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Descripción**    | Se trata de la suplantación de otra identidad con la finalidad de convencer al usuario para que así proporcione sus credenciales privadas, tales como contraseñas.                                                                                                                             |
| **Funcionamiento** | Para esto se recurre a la ingeniería social a través de correo electrónico, sms (smishing) o llamadas telefónicas (vishing)                                                                                                                                                                    |
| **Identificación** | Correos con remitentes sospechosos, enlaces con dominios alterados, mensajes con urgencia , errores gramaticales y solicitud de datos sensibles.                                                                                                                                               |
| **Protección**     | Implementar filtros de spam para bloquear correos falsos antes de llegar a la bandeja de entrada. También tener antivirus actualizados, que escaneen enlaces y adjuntos La autenticación multifactor ayuda a prevenir el phishing, así como tener contraseñas robustas, y que no se reutilicen |  |

#### Caso Real

| Parámetro                   | Contenido                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **URL**                     | https://www.incibe.es/ciudadania/avisos/endesa-notifica-sus-clientes-una-filtracion-de-datos-personales                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Breve Descripción**       | Endesa notificó a los clientes de un ciberincidente basado en el acceso no autorizado a datos personales sensibles, tales como identificativos, DNIs, contrátos energéticos, IBANs y contactos. Ante esta situación, activaron el protocolo correspondiente para contenerlo, notificando a AEPD y advirtiendo de los riesgos existentes de pshishing o span dirigido. Tras esto, recomendaron la verificación de los datos expuestos, cambiar contraseñas y reportar los fraudes detectados vía canales oficiales. |
| **Agrupación/Tipo**         | Fraude > Phishing                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **Origen**                  | Externo                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Perfiles Afectados**      | Usuarios generales (clientes)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **Nº y Tipología Sistemas** | Indeterminado (sistemas de gestión de clientes)                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| **Categoría Sistemas**      | Crítica                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Peligrosidad**            | Alto                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| **Impacto**                 | L4                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| **Prioridad Asignada**      | Alta                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |

---

### Tipo 5: Uso ilegitimo de credenciales

#### Características

| Campo              | Contenido                                                                                                                                                                    |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Descripción**    | Consiste en el acceso no autorizado a un sistema, aplicacion o red utilizando los los datos de acceso de otra persona que pueden haber sido obtenidos por distintos métodos. |
| **Funcionamiento** | Primero, el atacante obtiene las credenciales de una de las cuentas de los empleados y luego este las uso para acceder al sistema como si fuera ese empleado                 |
| **Identificación** | Inicios de sesión desde IPs sospechosas o ubicaciones geograficas distintas a las habituales o actividad en horario no laboral                                               |
| **Protección**     | Implementar Autenticación Multifactor y usar  sistemas de detección de comportamiento                                                                                        |

#### Caso Real

| Parámetro                   | Contenido                                                                                                                                                                                                                                            |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **URL**                     | https://forbes.com.mx/roku-reporta-ciberataque-a-unas-576000-cuentas/                                                                                                                                                                                |
| **Breve Descripción**       | Roku sufrió un ataque que afectó más de 576,000 cuentas utilizaron contraseñas filtradas de otras plataformas. Estas credenciales se usaron para acceder a Roku y realizando compras no autorizadas de suscripciones y hardware en cientos de casos. |
| **Agrupación/Tipo**         | Fruade --> Uso ilegitimo de credenciales                                                                                                                                                                                                             |
| **Origen**                  | Externo                                                                                                                                                                                                                                              |
| **Perfiles Afectados**      | usuarios generales                                                                                                                                                                                                                                   |
| **Nº y Tipología Sistemas** | Más de 560.000 cuentas                                                                                                                                                                                                                               |
| **Categoría Sistemas**      | Alta                                                                                                                                                                                                                                                 |
| **Peligrosidad**            | 4                                                                                                                                                                                                                                                    |
| **Impacto**                 | L4                                                                                                                                                                                                                                                   |
| **Prioridad Asignada**      | Alta                                                                                                                                                                                                                                                 |

---

## 📚 DOCUMENTACIÓN COMPLETA - AGRUPACIÓN 2

### Tipo 1: SPAM

#### Características

| Campo              | Contenido                                                                                                                                                                                                                                                                                                               |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Descripción**    | SPAM es el envío masivo de mensajes no solicitados, generalmente con fines publicitarios, fraudulentos o maliciosos, que llegan a correos electrónicos, mensajería instantánea o redes sociales. Aunque no siempre tiene un objetivo directo de ataque, puede ser la puerta de entrada para phishing, malware o fraude. |
| **Funcionamiento** | Los atacantes recopilan direcciones de correo o contactos y envían mensajes automáticos a gran escala. Los correos suelen incluir enlaces, archivos adjuntos o promociones falsas para engañar al usuario y que haga clic, proporcionando información personal o instalando software malicioso.                         |
| **Identificación** | Correos repetitivos de remitentes desconocidos, mensajes con errores ortográficos, enlaces sospechosos, archivos adjuntos inesperados, comportamiento extraño de cuentas (como rebotes masivos) y patrones anómalos en logs de correo.                                                                                  |
| **Protección**     | Filtros de correo electrónico y antispam, formación de usuarios para reconocer correos sospechosos, no abrir enlaces ni adjuntos de remitentes desconocidos, autenticación de remitentes, y monitorización de actividad de correo.                                                                                      |

#### Caso Real

| Parámetro                   | Contenido                                                                                                                                                                                                                                                                                                                                                                                                                        |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **URL**                     | https://cadenaser.com/castillayleon/2024/12/18/la-policia-nacional-advierte-sobre-una-estafa-que-utiliza-correos-falsos-para-suplantar-su-identidad-radio-segovia/                                                                                                                                                                                                                                                               |
| **Breve Descripción**       | Empresas de Segovia denunciaron la recepción masiva de correos electrónicos fraudulentos que aparentaban provenir de la Policía Nacional. Los mensajes utilizan direcciones falsas para engañar a los destinatarios, lo que representa un caso de spam y suplantación de remitente que afectó a cuentas corporativas y bandejas de entrada de negocio. Las autoridades investigan y recomiendan marcar y bloquear estos correos. |
| **Agrupación/Tipo**         | Agrupación 2 , Tipo 1 (SPAM)                                                                                                                                                                                                                                                                                                                                                                                                     |
| **Origen**                  | Externo                                                                                                                                                                                                                                                                                                                                                                                                                          |
| **Perfiles Afectados**      | Usuarios generales, empresas y profesionales que recibieron los mensajes                                                                                                                                                                                                                                                                                                                                                         |
| **Nº y Tipología Sistemas** | Correos electrónicos corporativos (ordenadores y servidores de correo)                                                                                                                                                                                                                                                                                                                                                           |
| **Categoría Sistemas**      | Media                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Peligrosidad**            | 3 (Media)                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **Impacto**                 | L3 (Moderado)                                                                                                                                                                                                                                                                                                                                                                                                                    |
| **Prioridad Asignada**      | Normal                                                                                                                                                                                                                                                                                                                                                                                                                           |

---

### Tipo 2: Racismo

#### Características

| Campo              | Contenido                                                                                                                                                                                                                                              |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Descripción**    | Cualquier infracción penal, donde la víctima es objeto de odio, discriminación o prejuicio por su, real o percibida, pertenencia, conexión, simpatía o apoyo a un grupo por su raza                                                                    |
| **Funcionamiento** | Incitación y promoción directa o indirectamente al odio, hostilidad, discriminación o violencia.                                                                                                                                                       |
| **Identificación** | Comentarios en redes sociales, blogs, foros, etc. en los que se promueve odio, hostilidad, discriminación o violencia hacia personas por cuestión de raza, etnia u origen. Se utilizan hashtags en campañas masivas como #StopInvasion, memes y bulos. |
| **Protección**     | Reportar a la plataforma y a OBERAXE, así como su denuncia penal a la autoridad competente.                                                                                                                                                            |

#### Caso Real

| Parámetro                   | Contenido                                                                                                                                                                                                                                              |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **URL**                     | https://www.rtve.es/noticias/20250724/odio-inundo-redes-tras-torre-pacheco-mas-33000-mensajes-racistas-solo-dia/16676112.shtml                                                                                                                         |
| **Breve Descripción**       | Se inundan las redes de mensajes racistas tras la agresión en Torrepacheco a un anciano por parte supuestamente de un joven norteafricano. OBERAXE detectó más de 33.000 mensajes racistas, en los que se incluyeron bulos e incitación a la violencia |
| **Agrupación/Tipo**         | Contenido abusivo > Racismo                                                                                                                                                                                                                            |
| **Origen**                  | Externo (usuarios anónimos en redes)                                                                                                                                                                                                                   |
| **Perfiles Afectados**      | Usuarios generales                                                                                                                                                                                                                                     |
| **Nº y Tipología Sistemas** | Redes sociales                                                                                                                                                                                                                                         |
| **Categoría Sistemas**      | Alta                                                                                                                                                                                                                                                   |
| **Peligrosidad**            | Alto                                                                                                                                                                                                                                                   |
| **Impacto**                 | L4                                                                                                                                                                                                                                                     |
| **Prioridad Asignada**      | Alta                                                                                                                                                                                                                                                   |

---

### Tipo 3: Apologia de la violencia

#### Características

| Campo              | Contenido                                                                                                                                                                                                                                    |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Descripción**    | Cualquier mensaje, imagen, vídeo o publicación que elogie, justifique o presente como normal el uso de la violencia contra personas, grupos o institutciones                                                                                 |
| **Funcionamiento** | La exposición por cualquier medio de difusión informática de ideas o doctrinas que ensalcen la violencia o enaltezcan a su autor                                                                                                             |
| **Identificación** | Patrones en redes sociales en los que se repiten publicaciones dirigidas a víctimas vulnerables, uso de emojis violentos, difusión de vídeos de violencia, o hashtags que fomenten el odio                                                   |
| **Protección**     | La implementación de filtros de contenido en redes (el bloqueo de palabras clave). Reportar de forma inmediata en la plataforma, denuncia ante las autoridades pertinentes y el uso de protocolos como el de OBERAXE, así como la educación. |

#### Caso Real

| Parámetro                   | Contenido                                                                                                                                                                     |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **URL**                     | https://www.incibe.es/linea-de-ayuda-en-ciberseguridad/casos-reales/una-agresion-entre-menores-de-edad-se-difunde-en-un-grupo-de-telegram                                     |
| **Breve Descripción**       | Una madre contactó a INCIBE por la difusión en Telegram de un vídeo en el que se veía cómo se agredía a su hija (menor de edad), en un grupo dedicado a contenidos violentos. |
| **Agrupación/Tipo**         | Contenido abusivo > Apología de la violencia                                                                                                                                  |
| **Origen**                  | Externo                                                                                                                                                                       |
| **Perfiles Afectados**      | Usuarios generales (memores de edad, familias y escolares)                                                                                                                    |
| **Nº y Tipología Sistemas** | 1 (grupo en Telegram)                                                                                                                                                         |
| **Categoría Sistemas**      | Media                                                                                                                                                                         |
| **Peligrosidad**            | Alto                                                                                                                                                                          |
| **Impacto**                 | L3                                                                                                                                                                            |
| **Prioridad Asignada**      | Alta                                                                                                                                                                          |

---

### Tipo 4: Pederastia

#### Características

| Campo              | Contenido                                                                                                                                                                                                                                                                                                                                         |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Descripción**    | Incidente de Contenido Abusivo donde se produce, posee, distribuye o intercambia material de abuso sexual infantil (CSAM). Suele ocurrir en canales online (mensajería, nubes, foros) y es delito grave.                                                                                                                                          |
| **Funcionamiento** | 1) se crean o usan grupos/canales para compartir material, 2) se intercambia por enlaces/archivos, 3) se intenta ocultar con cuentas falsas, cifrado y borrados, 4) la policía lo investiga con patrullaje online, identificación y análisis forense de dispositivos.                                                                             |
| **Identificación** | Se notan comportamientos “raros”: muchas descargas/subidas sin explicación. Uso muy intenso de mensajería o nubes (y borrado frecuente de chats/archivos).Carpetas ocultas o archivos con nombres extraños, o el equipo “hiper” protegido (contraseñas/cifrado) sin motivo. Historial del navegador con búsquedas/visitas claramente sospechosas. |
| **Protección**     | Tener normas claras sobre uso de dispositivos e Internet (sobre todo en centros educativos/empresas). Educación y supervisión: explicar límites, riesgos y tener un canal seguro para pedir ayuda/denunciar. Poner bloqueos básicos a webs peligrosas y limitar instalación de apps no autorizadas.                                               |


#### Caso Real

| Parámetro                   | Contenido                                                                                                                                                                                                                                                                                |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **URL**                     | https://www.interpol.int/en/News-and-Events/News/2025/20-arrested-in-international-operation-targeting-child-sexual-abuse-material                                                                                                                                                       |
| **Breve Descripción**       | Operación internacional liderada por la Policía Nacional española con apoyo de INTERPOL y Europol. Arrancó a finales de 2024 tras detectar grupos de mensajería dedicados a circular CSAM. Entre marzo y mayo de 2025 se detuvo a 20 personas en 12 países, y se incautaron dispositivos |
| **Agrupación/Tipo**         | Contenido Abusivo > Pederastia                                                                                                                                                                                                                                                           |
| **Origen**                  | Externo                                                                                                                                                                                                                                                                                  |
| **Perfiles Afectados**      | Víctimas (menores), y también plataformas/servicios donde se comparte, además de familias/centros/entornos donde pueda haber dispositivos implicados.                                                                                                                                    |
| **Nº y Tipología Sistemas** | Dispositivos incautados: desktop computers, laptops, móviles, tablets y soportes de almacenamiento                                                                                                                                                                                       |
| **Categoría Sistemas**      | Alta                                                                                                                                                                                                                                                                                     |
| **Peligrosidad**            | 5                                                                                                                                                                                                                                                                                        |
| **Impacto**                 | L5                                                                                                                                                                                                                                                                                       |
| **Prioridad Asignada**      | Alta                                                                                                                                                                                                                                                                                     |
---

### Tipo 5: Extorsión

#### Características

| Campo              | Contenido                                                                                                                                                                                                             |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Descripción**    | Incidente donde se utilizan amenazas verbales o físicas para obligar a la victima a hacer algo                                                                                                                        |
| **Funcionamiento** | El atacante se pone en contacto con la victima, ya sea en persona o por otros medios, y la coacciona usando algo de valor, como podría ser bloquear el acceso al sistema, a menos que se haga exactamente lo que pide |
| **Identificación** | Correos o mensajes con contenido amenazante, notas de rescate para sistemas bloqueados, pantalla de rescate en el ordenador en vez de fondo                                                                           |
| **Protección**     | Tener copias de seguridad actualizadas y separadas de la red, capacitar al personal para no ceder contra las amenzas y avisar ante cualquier incidente a la empresa o a las autoridades                               |

#### Caso Real

| Parámetro                   | Contenido                                                                                                                                                                             |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **URL**                     | https://www.computerworld.es/article/4017897/ingram-micro-confirma-un-incidente-de-ransomware.html                                                                                    |
| **Breve Descripción**       | Ingram Micro sufrio un ataque de ransomware que interrumpió sus servicios durante varios dias  y segun los trabajadores se podian ver notas de rescate en los dispositivos afectados. |
| **Agrupación/Tipo**         | Contenido Abusivo --> Extorsion                                                                                                                                                       |
| **Origen**                  | Externo                                                                                                                                                                               |
| **Perfiles Afectados**      | Empleados, administradores y clientes                                                                                                                                                 |
| **Nº y Tipología Sistemas** | Multiples servidores y puestos de trabajos                                                                                                                                            |
| **Categoría Sistemas**      | Crítica                                                                                                                                                                               |
| **Peligrosidad**            | 5                                                                                                                                                                                     |
| **Impacto**                 | L5                                                                                                                                                                                    |
| **Prioridad Asignada**      | Emergencia                                                                                                                                                                            |

---

## 📊 Registro de Commits por Usuario

```
Nerea Candón Ramos: 54 commits
Inca Vico Prieto: 24 commits
Asier González: 10 commits
Adrián Sánchez Torrejón: 8 commits
github-classroom[bot]: 4 commits

Total: 100 commits
```

**Comando para generar:**
```bash
git shortlog --summary --numbered
```

---

## 📸 Imágenes Adicionales (Opcional)

Si incluyes imágenes, guardalas en `assets/` y enlazalas aquí:

- `![Descripción](assets/imagen1.png)`
- `![Descripción](assets/imagen2.png)`

---

## ✅ Checklist de Completitud

- [x] 2 agrupaciones seleccionadas
- [x] 5 tipos por agrupación = 10 tipos totales
- [x] Cada tipo tiene tabla de características (4 campos)
- [x] Cada tipo tiene caso real documentado (10 parámetros)
- [x] URLs verificables en casos reales
- [x] Datos del grupo completados
- [x] Commits de cada miembro registrados
- [x] Repositorio público en GitHub
- [x] Push completado

---

**Última actualización:** 2026-01-11  
**Profesor:** Eduardo Fdez  
**Módulo:** IS 
**Curso:** 2025-2026
