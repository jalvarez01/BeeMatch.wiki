## **Ceremonias**

### 23/08/2026: Reunión del equipo de desarrollo de BeetMatch

<img width="1200" height="500" alt="WhatsApp Image 2026-08-23 at 8 10 40 PM" src="https://github.com/user-attachments/assets/62f58402-97d8-4a01-8878-c71eb4104e92" />

_Reunión de seguimiento para el sprint 1._ 

### 06/09/2026: Reunión del equipo de desarrollo de BeeMatch

<img width="1200" height="500" alt="WhatsApp Image 2026-09-06 at 19 32 10" src="https://github.com/user-attachments/assets/fc368961-8958-4a31-b4e8-1deaca80ef1b" />

_Reunión de seguimiento para el sprint 1._ 

### 09/09/2026: Reunión interna de equipo de desarrollo de BeeMatch

<img width="1200" height="500" alt="Screenshot 2026-09-09 at 11 12 26 PM" src="https://github.com/user-attachments/assets/755fb266-4260-4768-ba45-5e9f5f99a582" />

_Reunión para coordinar la conexión a OneDrive._ 

**NOTA:** Cambio de proveedor del repositorio de hojas de vida

Durante el Sprint 1 no fue posible establecer la conexión con el OneDrive de Bee: el acceso por API requiere que el administrador del tenant registre una aplicación en Microsoft Entra ID, y esa gestión no pudo completarse dentro de la ventana del sprint.

Para no bloquear el desarrollo, se implementó Google Drive como origen de las hojas de vida usando un repositorio propio del equipo.

El cambio no afectó la arquitectura. El origen del repositorio quedó detrás de una interfaz común (RepositorioDocumentos), con dos implementaciones intercambiables: Microsoft Graph y Google Drive. El administrador elige el proveedor desde la pantalla de configuración, y el resto del sistema —indexación, motor de matching y búsquedas— es indiferente a cuál esté activo.

Cuando Bee habilite el acceso a su tenant, conectar OneDrive es cuestión de registrar las credenciales en la aplicación. No requiere cambios de código.

### 20/09/2026: Reunión con cliente **Bee Consultoría & Negocios**

<img width="1200" height="500" alt="WhatsApp Image 2026-09-20 at 16 27 21" src="https://github.com/user-attachments/assets/8769bb9d-b3c9-47a6-b7d3-03c5a3fdbcbf" />

_Se presentaron los avances de desarrollo de la aplicación y se obtuvo el visto bueno del cliente._

### 22/09/2026: Reunión interna de equipo de desarrollo de BeeMatch

<img width="1200" height="500" alt="WhatsApp Image 2026-09-22 at 22 31 44" src="https://github.com/user-attachments/assets/48cea210-1b09-4a5a-87f5-0935ea49b4b4" />

_Últimos ajustes antes de la última reunión con el cliente_

***

# **Entregable: Sprint 1**

## Caso de Negocio

### Sección 1: Descripción del Negocio

##}3# Descripción del negocio
 
**BeeMatch** es un asistente inteligente de preselección de talento, desarrollado
como producto interno de **Bee Consultoria & Negocios**, una firma de tecnología
colombiana especializada en transformación digital, inteligencia de negocios e
inteligencia artificial, con presencia en Colombia y equipo distribuido en
Argentina, Bolivia y Venezuela.
 
Bee ofrece, entre sus siete líneas de servicio, **Staffing y Talento como Servicio
(TaaS)**: suministrar profesionales altamente calificados a sus clientes —
principalmente de banca, seguros y retail — bajo esquemas flexibles. El corazón de
ese servicio es un proceso de búsqueda y selección de talento que hoy es manual: el
área de Talento Humano administra un repositorio de aproximadamente 200 hojas de
vida, y cuando un cliente solicita un recurso con características específicas, un
coordinador revisa las hojas de vida una por una para validar rol, tecnologías,
experiencia y conocimientos del sector. Ese proceso toma entre 15 minutos y una
hora por solicitud.
 
BeeMatch nace para resolver ese cuello de botella. Es una aplicación web de uso
interno que permite describir el perfil solicitado en lenguaje natural, analiza con
IA las hojas de vida del repositorio, y devuelve los cinco candidatos con mayor
afinidad, con una explicación verificable de cada coincidencia y la ubicación del
documento. BeeMatch no reemplaza al reclutador: le entrega en menos de dos minutos
una preselección explicada, para que dedique su criterio a decidir en vez de a
buscar.
 
En términos de negocio, BeeMatch es un producto de tipo *software de apoyo a la
decisión* (decision-support) para el mercado de IT Staffing, construido inicialmente
para un cliente interno (Bee) pero con una arquitectura que no depende de la
infraestructura específica de Bee.

#### Misión
 
Ser aliados comprometidos con nuestros clientes en la solución de sus retos tecnológicos y de negocios, privilegiando la inclusión social, la innovación y el trabajo colaborativo.
 
#### Visión
 
Ser el aliado estratégico preferido en Latinoamérica, reconocidos como referentes de la industria por el alto potencial de nuestro talento, la calidad del servicio y la mejor relación costo/beneficio.

#### Valores de Bee

* Excelencia
* Innovación
* Integridad
* Transparencia
* Colaboración
* Desarrollo
* Responsabilidad

#### Coherencia con la propuesta de valor
 
BeeMatch hereda y aplica, hacia adentro, el mismo principio que Bee declara en su
portafolio para la IA aplicada a procesos: *"Automatizar no es reemplazar personas,
es liberar su talento para transformar el futuro."* Esa frase es, en la práctica, la
justificación de negocio de las decisiones de arquitectura de BeeMatch: el motor de
matching prioriza precisión y explicabilidad sobre automatización total
(RNF26–RNF30), y el reclutador conserva siempre la decisión final — BeeMatch
recomienda, no descarta.


### **Sección 2: Análisis del Mercado**

#### Investigación de mercado
 
BeeMatch opera en el mercado de **IT Staffing** (suministro de talento tecnológico),
un sector global en crecimiento sostenido impulsado por la escasez de talento
especializado y la transformación digital. Las cifras que enmarcan la oportunidad:
 
| Indicador | Valor | Relevancia para BeeMatch |
|---|---|---|
| Tamaño del mercado mundial de IT Staffing (2026) | US$127,8 mil millones | Mercado grande y consolidado donde la eficiencia del proceso de selección es una ventaja competitiva |
| Proyección 2031 | US$152,5 mil millones | Crecimiento sostenido: el problema que BeeMatch resuelve no es coyuntural |
| CAGR 2026–2031 | 3,6% | Crecimiento estable del mercado base |
| Contratación temporal y por contrato | 63,2% del mercado | Predomina el modelo flexible de talento — exactamente el modelo TaaS de Bee, donde la velocidad de preselección es crítica |
| Perfiles de desarrollo de software | 37,1% del mercado | El segmento principal, y el foco de las hojas de vida que BeeMatch analiza |
| CAGR de perfiles de IA generativa | 11,8% | El tipo de perfil de más rápido crecimiento, con vocabulario técnico nuevo que un matching por IA maneja mejor que una búsqueda por palabra clave |
| Organizaciones en Colombia con dificultad para encontrar talento tecnológico | 61% | Confirma que el problema que ataca BeeMatch es real y local, no importado |
| Empleadores en Colombia que planean contratar talento tecnológico en Q4 2026 | 65% | Demanda activa en el mercado inmediato de Bee |
 
*Fuentes: Mordor Intelligence y Experis/ManpowerGroup Colombia, 2026.*
 
La lectura de negocio para BeeMatch es directa: en un mercado donde el 63,2% de la
contratación es flexible y el 61% de las organizaciones colombianas ya batalla para
encontrar talento tecnológico, la ventaja competitiva de una firma de Staffing como
Bee está en la **velocidad y precisión con que preselecciona**. Cada hora que un
coordinador gasta revisando hojas de vida a mano es tiempo que no dedica a cerrar la
vacante antes que la competencia. BeeMatch ataca precisamente ese punto.

#### Segmentación del mercado
 
El mercado de una herramienta de preselección como BeeMatch se segmenta por el tipo
de organización que necesita filtrar talento:
 
| Segmento | Necesidad principal | ¿Lo atiende BeeMatch? |
|---|---|---|
| Firmas de Staffing especializadas en tecnología (como Bee) | Preseleccionar rápido sobre un repositorio propio, con criterio técnico y de dominio | **Sí — es el segmento primario, empezando por Bee** |
| Firmas de Staffing generalistas | Matching de cualquier industria, alto volumen | Parcial: la arquitectura sirve, pero BeeMatch está optimizado para dominio técnico/bancario |
| Departamentos internos de RRHH de grandes empresas | Contratación directa, no tercerizada | Fuera de foco actual |
| Portales de empleo masivos | Millones de CV, autoservicio del candidato | Fuera de alcance (BeeMatch está dimensionado para ~200–1.000 CV) |
 
Dentro del segmento primario, BeeMatch tiene un nicho especialmente defendible: el
**Staffing para Core Bancario**. Bee ya opera un Centro de Competencias especializado
en COBIS (Serverless y On Premise), con Staffing Especializado que suministra
*"perfiles técnicos con experiencia validada en COBIS y otros cores bancarios"*. Ese
vocabulario de dominio —cores bancarios, canales, medios de pago— es difícil de
capturar con una búsqueda por palabra clave y es justo donde el matching semántico de
BeeMatch aporta más valor frente a competidores genéricos (Manatal, iCIMS, Recruit
CRM, documentados en el Sprint 0).
 
#### Clientes objetivo
 
El cliente objetivo de BeeMatch es el **área de Talento Humano de una firma de
Staffing tecnológico**, y en concreto, para esta primera versión, el de Bee: la
Directora de Talento Humano, los Coordinadores de Talento Humano y el Administrador
del sistema. Los candidatos y los clientes finales de Bee no son usuarios de
BeeMatch.
 
Comportamientos y preferencias de ese cliente objetivo, según lo levantado en la
entrevista del Sprint 0 con Dyanna Tabares (Directora de Talento Humano de Bee):
 
- Prefieren describir el perfil que buscan en lenguaje natural, tal como se lo
  comunica el cliente, antes que llenar formularios estructurados extensos.
- Necesitan justificar su elección de candidatos frente al cliente final, por lo que
  valoran una explicación verificable más que un puntaje sin contexto.
- No quieren aprender una herramienta compleja: el proceso actual, aunque lento, es
  simple. La adopción depende de que BeeMatch sea igual de simple, pero más rápido.
- Manejan datos personales de candidatos y son sensibles al cumplimiento de la Ley
  1581 de 2012 — punto que salió explícitamente en la reunión de acuerdos.

### **Sección 3: Producto o Servicio**

#### Descripción del producto
 
BeeMatch es un asistente inteligente de preselección de talento, de uso interno.
Sus funcionalidades principales, según el backlog del proyecto:
 
- Registro de la solicitud en lenguaje natural, complementado con criterios
  estructurados (HU-08, HU-09)
- Sincronización de solo lectura con el repositorio de hojas de vida — Google Drive
  en esta versión, con OneDrive disponible por diseño (HU-05, HU-16)
- Extracción y estructuración automática del contenido de cada CV (HU-17)
- Cálculo de un puntaje de afinidad y generación del Top 5 de candidatos (HU-18)
- Explicación en lenguaje natural de las coincidencias, distinguiendo entre "no
  evidenciado" y "el candidato no lo tiene" (HU-19)
- Historial, preselección y exportación para compartir (HU-13, HU-24, HU-25)

#### Cómo resuelve el problema del cliente
 
El problema del cliente (el área de Talento Humano de Bee) es que revisar ~200 hojas
de vida a mano consume entre 15 minutos y una hora por solicitud y depende de la
experiencia individual del reclutador. BeeMatch reduce ese tiempo a menos de dos
minutos (RNF01) y estandariza el criterio de búsqueda, sin quitarle al reclutador la
decisión final. Es el mismo patrón de negocio que Bee ya valida en su línea de
Aseguramiento de Calidad con IA —acelerar con IA un proceso manual sin sacrificar
rigor—, aplicado esta vez a la preselección de talento.
 
#### Propuesta de valor
 
- **Velocidad:** de hasta una hora a menos de dos minutos por búsqueda.
- **Sin migración de datos:** BeeMatch lee el repositorio existente, no lo duplica
  (RF01, RNF14) — no hay curva de adopción de una nueva plataforma de almacenamiento.
- **Explicabilidad verificable:** cada recomendación señala el fragmento exacto del
  CV que la sustenta, y nunca afirma que un candidato carece de una habilidad solo
  porque el documento no la menciona (RNF26–RNF28).
- **Especialización de dominio:** a diferencia de Manatal, iCIMS o Recruit CRM, el
  motor entiende terminología del sector bancario (cores, canales digitales, medios
  de pago), el nicho donde Bee ya compite con su Centro de Competencias.
- **Independencia del origen:** el repositorio quedó detrás de una interfaz común, de
  modo que cambiar de Google Drive a OneDrive (o al sistema de otro cliente futuro)
  es configuración, no reescritura — lo que hace a BeeMatch ofrecible más allá de Bee.

### Casos de Prueba
**Completar para cada HU**

#### **HU-05: Configuración de la conexión con el repositorio de hojas de vida**

| ID de Caso | Escenario | Pasos de Prueba | Resultado Esperado | Resultado Obtenido | Estatus | Comentarios |
|---|---|---|---|---|---|---|
| HU-05-CP1 | Conexión con Google Drive mediante la API de Google, verificada desde la consola de Google Cloud, incluida una llave eliminada que debe rechazarse. | 1. Abrir la consola de Google Cloud (proyecto `beematch-508419`) y mostrar en "APIs y servicios" que la Google Drive API está habilitada.<br>2. En "IAM y administración → Cuentas de servicio", mostrar la cuenta `beematch-lector` y su llave activa.<br>3. Ingresar a BeeMatch como administrador, ir a "Configuración", seleccionar Google Drive y cargar el archivo de credenciales y el ID de la carpeta.<br>4. Presionar "Probar conexión".<br>5. Volver a la consola, a "APIs y servicios → Google Drive API → Métricas", y mostrar las solicitudes hechas por la cuenta de servicio.<br>6. En la consola, crear una llave de prueba para la cuenta y eliminarla; en BeeMatch intentar "Probar conexión" con el archivo de esa llave ya eliminada. | BeeMatch indica que la conexión fue exitosa y muestra la cantidad de hojas de vida detectadas; la consola de Google refleja las solicitudes de la cuenta de servicio a la Drive API. Con la llave eliminada, el sistema muestra el motivo del error sin guardar la configuración y la conexión previamente registrada permanece intacta. | Con el archivo de credenciales y el ID de la carpeta cargados, BeeMatch mostró "Conexión exitosa. Se detectaron 31 hojas de vida en la carpeta indicada." y la conexión quedó como "Configurada · Google Drive". En la consola de Google Cloud (proyecto BeeMatch) la Google Drive API figura como Habilitada y sus métricas muestran tráfico con código 200 de la credencial `beematch-lector`. Pendiente: el rechazo con la llave eliminada (paso 6). | PARCIAL | Une la conexión válida (criterios 1 y 3) con el rechazo de credenciales inválidas (criterio 4), esta vez comprobadas contra la consola de Google. El archivo `.json` de la llave de prueba se borra del equipo después de la captura. Faltan la captura de la cuenta de servicio en IAM y la prueba con la llave eliminada. |
| HU-05-CP2 | Verificación de que las credenciales quedan cifradas. | 1. Registrar una conexión válida.<br>2. Consultar directamente la tabla de configuración en la base de datos. | El campo de credenciales no contiene el secreto en texto plano; la API tampoco lo devuelve en claro. | El campo `credenciales_cifradas` almacena un valor cifrado (Fernet/AES); la respuesta de la API muestra el secreto enmascarado (`••••••••••••`). | PASS | Se confirmó revisando la base de datos SQLite directamente con una consulta SQL. |
| HU-05-CP3 | Actualización de la carpeta configurada sin reescribir el secreto. | 1. Con una conexión ya registrada, ir a "Configuración".<br>2. Cambiar únicamente el ID de la carpeta, dejando el campo de credenciales vacío.<br>3. Presionar "Guardar configuración". | El sistema reutiliza la credencial ya almacenada y actualiza solo la carpeta. | La configuración se actualizó con la nueva carpeta sin solicitar de nuevo las credenciales. | PASS | Confirma que el flujo no obliga a reintroducir el secreto para cambios menores. |
| HU-05-CP4 | Registro de una conexión cuyas credenciales son válidas pero la carpeta no existe o no fue compartida con la cuenta de servicio. | 1. Ir a "Configuración".<br>2. Cargar un archivo de credenciales válido.<br>3. Escribir el ID de una carpeta inexistente, o el de una carpeta que no se compartió con la cuenta de servicio.<br>4. Presionar "Probar conexión". | El sistema distingue el motivo —carpeta no encontrada frente a sin permiso de lectura— y lo explica en español, sin guardar la configuración ni alterar la anterior. | El 30/09/2026, con la credencial guardada y el ID inexistente `1AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA`, "Probar conexión" devolvió `exito=False`, el mensaje "Carpeta no encontrada." y el detalle "No se encontró la carpeta '1AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA'. Verifica el ID y que la carpeta esté compartida con el correo de la cuenta de servicio." Con la carpeta real, la misma prueba devolvió "Conexión exitosa. Se detectaron 31 hojas de vida en la carpeta indicada." La configuración guardada no cambió (mismo proveedor y misma carpeta). | PARCIAL | Google Drive responde 404 tanto si la carpeta no existe como si existe y no está compartida, así que el sistema no puede distinguir "no encontrada" de "sin permiso": el mensaje cubre ambas causas. La prueba se ejecutó llamando al servicio `RepositorioConfigService.probar`, sin pasar por la interfaz; falta la captura desde "Configuración". Distinto de CP1: allí se rechaza una credencial inválida; aquí la credencial es correcta y lo que falla es la ruta. |
| HU-05-CP5 | Conexión con el servicio de IA de OpenAI para generar los embeddings de las hojas de vida, con la clave fuera del código. | 1. Comprobar que `.env` está ignorado por Git (`git check-ignore .env`) y mostrar solo la longitud o el prefijo de `EMBEDDING_API_KEY`, nunca su valor.<br>2. En la plataforma de OpenAI, abrir "Usage" y anotar las solicitudes del modelo `text-embedding-3-small`.<br>3. En BeeMatch, ejecutar una búsqueda con la descripción `ingeniero de sistemas`.<br>4. Volver a "Usage" y comparar las solicitudes con las anotadas. | La búsqueda termina sin error, el consumo del modelo de embeddings aumenta en el panel de OpenAI y la clave no aparece en pantalla ni en el repositorio. | `.env` está ignorado por Git (`.gitignore`, línea 8) y no está versionado. `EMBEDDING_API_KEY` tiene 164 caracteres y prefijo `sk-`; el modelo configurado es `text-embedding-3-small`. Una consulta real de embeddings ("ingeniero de sistemas") devolvió un vector de 1536 dimensiones. Pendiente: comparar el panel "Usage" de OpenAI antes y después de la búsqueda (pasos 2 y 4). | PARCIAL | No corresponde a un criterio de aceptación de HU-05; respalda RNF10 (claves fuera del código). El panel de OpenAI puede tardar unos minutos en reflejar el consumo. |

#### Trazabilidad de criterios de aceptación

| Criterio de Aceptación | Caso de Prueba | Evidencia |
|---|---|---|
| Dado un administrador en la pantalla de Configuración, cuando registra las credenciales y la ruta de la carpeta de hojas de vida y guarda la configuración, el sistema debe almacenar la conexión. | HU-05-CP1, HU-05-CP3 | Evidencia CP1, Evidencia CP3 |
| Dado que se registró una conexión, cuando el sistema guarda las credenciales, debe almacenarlas de forma cifrada y no devolverlas en claro. | HU-05-CP2 | Evidencia CP2 |
| Dado un administrador con una conexión por validar, cuando presiona "Probar conexión", el sistema debe indicar si la conexión fue exitosa y cuántos documentos se detectaron. | HU-05-CP1, HU-05-CP4 | Evidencia CP1, Evidencia CP4 |
| Dado un administrador con credenciales inválidas, cuando presiona "Probar conexión", el sistema debe mostrar el motivo del error sin sobrescribir la configuración anterior. | HU-05-CP1 | Evidencia CP1 |
| Dado un usuario con la conexión ya configurada, cuando ejecuta una búsqueda, el sistema debe usar la ruta configurada como origen de las hojas de vida. | Sin caso asignado | — |

HU-05-CP5 (OpenAI) no cubre un criterio de aceptación; respalda RNF10.

#### Evidencias

- **Evidencia CP1:**
<img width="1322" height="1001" alt="image" src="https://github.com/user-attachments/assets/a59032e8-cc5e-4b9b-a690-780a070a9ad9" />

<img width="1327" height="1004" alt="image" src="https://github.com/user-attachments/assets/1fc67e13-df58-470b-beff-da24d9328e27" />

- **Evidencia CP2:**
<img width="1624" height="960" alt="image" src="https://github.com/user-attachments/assets/c5f2642f-8f19-4e24-932a-804bda4cce35" />

- **Evidencia CP3:** 
<img width="1318" height="989" alt="image" src="https://github.com/user-attachments/assets/84e13259-d8ce-40bc-8c65-5974355ac226" />

- **Evidencia CP4:**
<img width="1326" height="953" alt="image" src="https://github.com/user-attachments/assets/3fc0210b-c47f-4a8e-b3ab-7e5814fc80e4" />


- **Evidencia CP5:** 
<img width="1322" height="905" alt="image" src="https://github.com/user-attachments/assets/2e3894a9-a8ae-4d2e-878c-4b12bd5e3946" />



#### **HU-16: Lectura y sincronización de hojas de vida desde Google Drive**

| ID de Caso | Escenario | Pasos de Prueba | Resultado Esperado | Resultado Obtenido | Estatus | Comentarios |
|---|---|---|---|---|---|---|
| HU-16-CP1 | Sincronización de la carpeta configurada de Google Drive con hojas de vida válidas.| 1. Ingresar a BeeMatch con un usuario administrados.<br>2. Ir a Configuración.<br>3. Verificar que Google Drive esté configurado.<br>4. Presionar “Sincronizar ahora”. | El sistema consulta la carpeta configurada de Google Drive y registra las hojas de vida disponibles, sin reportar CVs no procesables. | Se detectaron 30 documentos; 30 quedaron pendientes, 0 indexados y 0 no procesables. | PASS | La sincronización del repositorio funcionó correctamente. |
| HU-16-CP2 | Detección de una nueva hoja de vida agregada al repositorio. | 1. Verificar que existan 30 documentos.<br>2. Agregar `CV_Prueba_Nuevo_BeeMatch.docx` a la carpeta de Drive.<br>3. Ir a "Configuración" y presionar "Sincronizar ahora".<br>4. Revisar el total de documentos detectados. | La nueva hoja de vida se incluye automáticamente en la siguiente sincronización, sin intervención manual de BeeMatch. | El número de documentos aumentó de 30 a 31 después de la sincronización. | PASS | Se comprobó la detección automática de un nuevo documento DOCX. |
| HU-16-CP3 | Sincronización del repositorio con un archivo de formato no soportado. | 1. Agregar `Prueba_Formato_No_Soportado.txt` a la carpeta de Drive.<br>2. Ejecutar la sincronización.<br>3. Revisar el estado del repositorio. | El archivo no soportado se registra como _no procesable_, no se envía al proceso de indexación y la sincronización continúa con los demás documentos. | BeeMatch detectó 32 documentos: 31 quedaron pendientes por procesar y 1 fue registrado como no procesable. | PASS | El archivo .txt fue omitido del procesamiento posterior y la sincronización continuó correctamente sin afectar los demás documentos. |

#### **Trazabilidad de criterios de aceptación**

| Criterio de Aceptación | Caso de Prueba | Evidencia |
|---|---|---|
| El sistema accede a los documentos de la carpeta corporativa configurada al ejecutar una búsqueda. | HU-16-CP1 | Evidencia CP1 |
| Las hojas de vida nuevas agregadas a Google Drive se incluyen en la siguiente sincronización sin intervención manual. | HU-16-CP2 | Evidencia CP2 |
| Los archivos con formato no soportado se omiten y se registran como no procesados sin detener el proceso. | HU-16-CP3 | Evidencia CP3 |

#### **Evidencias**

* **Evidencia CP1:**
<img width="600" height="350" alt="image" src="https://github.com/user-attachments/assets/47d6da67-2767-450f-b85f-db92d58ececb" />
<img width="600" height="350" alt="image" src="https://github.com/user-attachments/assets/f5a8c836-c7e5-42df-9d8f-b5ef84b5904e" />

* **Evidencia CP2:**
<img width="600" height="350" alt="image" src="https://github.com/user-attachments/assets/1cf19e54-8eab-48a8-82e6-626046f024c2" />
<img width="600" height="350" alt="image" src="https://github.com/user-attachments/assets/7fa182a9-0fe3-48f2-b17a-7c6369378baa" />

* **Evidencia CP3:**
<img width="600" height="350" alt="image" src="https://github.com/user-attachments/assets/5c1ec18e-99d0-4036-a216-4d91ee961434" />
<img width="600" height="350" alt="image" src="https://github.com/user-attachments/assets/9698be00-adf3-44a7-bedb-423a97a8946a" />

#### **HU-18: Obtención del Top 5 de candidatos recomendados**

| ID de Caso | Escenario | Pasos de Prueba | Resultado Esperado | Resultado Obtenido | Estatus | Comentarios |
|---|---|---|---|---|---|---|
| HU-18-CP1 | Búsqueda en la que más de cinco candidatos superan el nivel mínimo de afinidad. | 1. Ingresar a BeeMatch con un usuario coordinador.<br>2. Ir a "Nueva búsqueda".<br>3. Escribir en la descripción `ingeniero de sistemas` y dejar los demás campos vacíos.<br>4. Presionar "Buscar candidatos con IA". | El sistema muestra como máximo cinco candidatos, ordenados de mayor a menor afinidad. | Se mostraron 5 candidatos en orden descendente de afinidad: 80 %, 75 %, 75 %, 70 % y 60 %. El primero fue Ariel Ortiz Beltrán. | PASS | Se comprobó que el listado no supera los cinco candidatos aunque más perfiles califiquen. |
| HU-18-CP2 | Visualización de los datos de cada candidato recomendado. | 1. Ejecutar la búsqueda de HU-18-CP1.<br>2. Revisar cada tarjeta del listado de resultados. | Cada candidato presenta su nombre, el rol identificado, las tecnologías encontradas y los años de experiencia. | Las 5 tarjetas mostraron los cuatro datos. Ejemplo: "Ariel Ortiz Beltrán · Científico de datos · 5 años de experiencia", con sus tecnologías (Python, JavaScript, C#, Java, SQL, entre otras). | PASS | En la primera ejecución las tarjetas mostraban "null · null años de experiencia" y ninguna tecnología, porque no se extraía el perfil de las hojas de vida. Se reportó como bug y se corrigió con la extracción del perfil por IA durante la indexación. |
| HU-18-CP3 | Búsqueda en la que menos de cinco candidatos superan el nivel mínimo de afinidad. | 1. Ir a "Nueva búsqueda".<br>2. Descripción: `desarrollador backend con .NET y SQL para el sector financiero`.<br>3. Rol: `Desarrollador Backend`. Experiencia mínima: `5+ años`.<br>4. Tecnologías: `.NET` y `SQL`.<br>5. Presionar "Buscar candidatos con IA". | Solo se muestran los candidatos que superan el 60 % de afinidad, aunque sean menos de cinco. | Se mostró 1 candidato: Yosdani Tabares Silverio (Backend Developer .Net Core, 11 años de experiencia), con 100 % de afinidad. | PASS | La búsqueda incluye experiencia mínima. Antes de la corrección, cualquier búsqueda con experiencia mínima devolvía cero candidatos porque los años no declarados descalificaban al candidato. |
| HU-18-CP4 | Búsqueda en la que ningún candidato supera el nivel mínimo de afinidad. | 1. Ir a "Nueva búsqueda".<br>2. Descripción: `especialista en sistemas heredados para migracion de mainframe`.<br>3. Tecnologías: `COBOL` y `Mainframe`.<br>4. Presionar "Buscar candidatos con IA". | La búsqueda finaliza sin candidatos y muestra el mensaje "Ningún candidato superó el nivel mínimo de afinidad", sin mostrar un error. | La búsqueda finalizó con 0 candidatos y mostró el mensaje "Ningún candidato superó el nivel mínimo de afinidad", indicando que se analizaron 30 hojas de vida. No se presentó ningún error. | PASS | El sistema informa el resultado vacío y sugiere ampliar los criterios. |
| HU-18-CP5 | Tiempo de entrega del resultado del análisis. | 1. Ejecutar la búsqueda de HU-18-CP1.<br>2. Medir el tiempo desde que se presiona "Buscar candidatos con IA" hasta que aparece el listado.<br>3. Consultar la duración registrada por el sistema en `GET /busquedas/{busqueda_id}`. | El resultado se entrega en menos de 2 minutos. | El sistema registró 30,5 s de análisis (`duracion_ms: 30468`). Medido en el navegador, desde "Buscar" hasta ver el listado: 37 s (CP1), 39 s (CP3) y 26 s (CP4). | PASS | En la primera ejecución la búsqueda no terminaba: cada búsqueda volvía a indexar las 30 hojas de vida (282 s) porque las fechas de Google Drive y de la base de datos no coincidían por la zona horaria. Tras la corrección, la sincronización previa tarda 1,9 s. |

#### **Trazabilidad de criterios de aceptación**

| Criterio de Aceptación | Caso de Prueba | Evidencia |
|---|---|---|
| El sistema muestra hasta cinco candidatos ordenados de mayor a menor afinidad. | HU-18-CP1 | Evidencia CP1 |
| Cada resultado presenta el nombre del candidato, el rol identificado, las tecnologías encontradas y los años de experiencia. | HU-18-CP2 | Evidencia CP2 |
| Si hay menos de cinco candidatos que superan el mínimo de afinidad se muestran únicamente los que califican. | HU-18-CP3, HU-18-CP4 | Evidencia CP3, Evidencia CP4 |
| El resultado del análisis se entrega en menos de 2 minutos. | HU-18-CP5 | Evidencia CP5 |

#### **Errores encontrados durante la ejecución**

| Error | Caso de Prueba | Estado |
|---|---|---|
| Las tarjetas mostraban "null · null años de experiencia" y ninguna tecnología. | HU-18-CP2 | Corregido |
| Las búsquedas con experiencia mínima devolvían cero candidatos. | HU-18-CP3 | Corregido |
| La búsqueda no terminaba porque cada búsqueda reindexaba todo el repositorio. | HU-18-CP5 | Corregido |

#### **Evidencias**

* **Evidencia CP1:**
<img width="600" height="350" alt="CP1_top5_ordenado" src="https://github.com/user-attachments/assets/efce4ea0-1e9a-484c-be46-7e626c06586a" />


* **Evidencia CP2:**

<img width="600" height="350" alt="CP2_datos_tarjeta_1" src="https://github.com/user-attachments/assets/3b171881-0a8a-4045-8562-b252171b935e" />

<img width="600" height="350" alt="CP2_datos_tarjeta_2" src="https://github.com/user-attachments/assets/45655f69-4c67-4527-996b-b1ce9b399a88" />


* **Evidencia CP3:**

<img width="600" height="350" alt="CP3_menos_de_cinco" src="https://github.com/user-attachments/assets/4e945a66-ec94-4203-8ee6-c3ebfdfaa4a7" />


* **Evidencia CP4:**

<img width="600" height="350" alt="CP4_ninguno_califica" src="https://github.com/user-attachments/assets/2436cb51-1a49-463b-8de6-89d5f30dd8a6" />

* **Evidencia CP5:**

<img width="600" height="350" alt="CP5_duracion_api" src="https://github.com/user-attachments/assets/6e5d709d-a5b8-4fa1-9cb4-8e3d190fc952" />


***

### Estándares de Nombramiento
 
BeeMatch sigue dos convenciones oficiales, una por cada lenguaje del stack:
 
**Backend (Python):** [PEP 8](https://peps.python.org/pep-0008/), la guía de estilo
oficial de Python. En concreto:
- `snake_case` para funciones, variables y módulos (`crear_usuario`, `hoja_de_vida_repo.py`)
- `PascalCase` para clases (`SolicitudService`, `HojaDeVidaModel`)
- `UPPER_SNAKE_CASE` para constantes (`TOP_N_RESULTADOS`, `ESTADO_PROCESADA`)
- Sufijo `Model` para entidades ORM, `Repository` para repositorios, `Service` para
  servicios de dominio — un patrón consistente que hace predecible dónde vive cada
  responsabilidad (capas `api → domain/services → infrastructure`)
**Frontend (TypeScript/React):** la convención oficial recomendada por la [guía de
estilo de React](https://react.dev/learn/thinking-in-react) y el ecosistema
TypeScript:
- `PascalCase` para componentes y archivos de página (`Dashboard.tsx`, `NuevaBusqueda.tsx`)
- `camelCase` para funciones, variables y hooks (`obtenerDashboard`, `useState`)
- Un archivo por página bajo `pages/`, un archivo por endpoint agrupado bajo `api/`
**Dominio del negocio:** los nombres de entidades, variables y mensajes de error
están en español (`Solicitud`, `HojaDeVida`, `Coincidencia`, `NO_EVIDENCIADO`),
porque el proyecto es para un cliente colombiano y el vocabulario del negocio —tal
como lo usa Talento Humano de Bee— debe reflejarse en el código para que cualquier
desarrollador nuevo entienda el dominio sin traducir mentalmente.
 
**Justificación:** seguir PEP 8 y las convenciones de React en vez de inventar un
estándar propio reduce la fricción para cualquiera que se una al proyecto con
experiencia previa en estos lenguajes, y permite usar herramientas de análisis
estático estándar de la comunidad sin configuración adicional.
 
### Análisis Estático de Código

El proyecto usa **Ruff** en el backend y **ESLint** en el frontend. Ambos están
instalados, configurados y en uso; su configuración está versionada en
`ruff.toml` (raíz) y `frontend/eslint.config.js`.

```bash
# Backend
.venv/bin/ruff check .          # revisa
.venv/bin/ruff check . --fix    # corrige lo que se puede corregir solo
.venv/bin/ruff format .         # formatea

# Frontend
cd frontend
npm run lint
npm run lint -- --fix
```

**Por qué Ruff:** es el linter y formateador más rápido para Python —está escrito
en Rust— y reemplaza en una sola herramienta lo que antes eran Flake8, isort y
Black. Aplica PEP 8 por defecto, que es justamente el estándar de nombramiento
que el proyecto ya había adoptado.

**Por qué ESLint:** es el estándar de facto en React y TypeScript. Detecta tanto
errores de estilo como problemas reales: hooks mal usados, dependencias
faltantes en `useEffect` y variables sin utilizar.

#### Configuración adoptada y por qué

Las reglas por defecto no sirven tal cual en este proyecto, así que la
configuración documenta cada desviación:

| Decisión | Motivo |
|---|---|
| Ancho de línea 110 en vez de 88 | El dominio está en español y los identificadores del negocio son largos (`reemplazar_habilidades`, `ESTADO_NO_PROCESABLE`). Con 88 habría que partir líneas que se leen mejor enteras. |
| `Depends(...)` y `exigir_rol(...)` exentos de B008 | Llamar una función en el valor por defecto de un parámetro es **la** forma de inyectar dependencias en FastAPI, no el descuido que esa regla persigue. Sin esta excepción el linter marcaba 103 parámetros de los routers. |
| Regla UP045 desactivada (`Optional[str]` → `str \| None`) | Las dos formas son correctas y el proyecto usa `Optional` de manera consistente. Reescribir 200 anotaciones no corrige ningún defecto. |
| `react-hooks/set-state-in-effect` como aviso, no error | Todas las pantallas cargan sus datos con un `useEffect` que llama al API y guarda el resultado en el estado. Cambiarlo es rediseñar la capa de datos, no ajustar estilo. Queda visible como aviso. |

#### Resultados de la primera ejecución

**Backend (Ruff 0.16.8):** la primera corrida reportó **357 hallazgos**. Tras
configurar las excepciones justificadas arriba quedaron **80 hallazgos reales**,
de los cuales **41 se corrigieron automáticamente** con `ruff check --fix`
—importaciones desordenadas o sin usar, `datetime.timezone.utc` en vez de
`datetime.UTC`, archivos sin salto de línea final, `typing.Callable` en vez de
`collections.abc.Callable`—. La suite de pruebas siguió pasando sin cambios
después de la corrección automática.

Quedan **39 hallazgos pendientes**, que exigen criterio humano y no se corrigen
solos:

| Regla | Cantidad | Qué señala |
|---|---|---|
| B904 | 21 | Relanzar una excepción dentro de un `except` sin `from`, lo que oculta la causa original en el rastreo. |
| E501 | 12 | Líneas que superan los 110 caracteres. |
| B905 | 6 | `zip()` sin `strict=`: si las dos listas tienen distinto largo, la más larga se recorta en silencio. |

**Frontend (ESLint 10):** **0 errores y 2 avisos**, ambos de
`react-hooks/set-state-in-effect`, en `Solicitudes.tsx` y `Resultados.tsx`.

#### Corrección automática

Ambas herramientas corrigen sin intervención manual: `ruff check --fix` y
`ruff format` en el backend, `npm run lint -- --fix` en el frontend. La evidencia
concreta son los **41 hallazgos que Ruff corrigió solo** en 23 archivos, sin
romper ninguna de las 109 pruebas.

### Branching Strategy
 
BeeMatch usa una variante simple de **GitHub Flow**: una rama de integración,
`development`, y una rama de trabajo por integrante (`juanjobranch`,
`helenbranch`, `jerobranch`, `josebranch`, `vivibranch`). Cada quien trabaja en la
suya y la integra mediante **pull request** hacia `development` cuando el trabajo
está probado; `main` guarda lo entregado al cierre de cada sprint.

Durante el Sprint 1 se integraron por este camino los PR #32 a #41, uno por cada
historia terminada.
 
**Por qué esta estrategia y no Git Flow completo:** Git Flow (con ramas `develop`,
`release`, `hotfix` separadas) está pensado para proyectos con ciclos de release
formales y múltiples versiones en producción simultáneamente. Un equipo de 5 personas
entregando por sprint no tiene ese problema: una rama de integración y una rama por
persona es suficiente para evitar que el trabajo de uno bloquee al de otro, sin la
sobrecarga de proceso de Git Flow completo.