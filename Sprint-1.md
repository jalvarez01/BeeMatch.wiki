# **Ceremonias**

### 23/08/2026: Reunión del equipo de desarrollo de BeetMatch

<img width="1600" height="500" alt="WhatsApp Image 2026-08-23 at 8 10 40 PM" src="https://github.com/user-attachments/assets/62f58402-97d8-4a01-8878-c71eb4104e92" />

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

<img width="3024" height="1964" alt="WhatsApp Image 2026-09-22 at 22 31 44" src="https://github.com/user-attachments/assets/48cea210-1b09-4a5a-87f5-0935ea49b4b4" />

_Últimos ajustes antes de la última reunión con el cliente_

***

# **Entregable: Sprint 1**

## **Caso de Negocio**

### **Sección 1: Descripción del Negocio**

#### Descripción del negocio
 
Bee Consultoría y Negocios S.A.S. es una empresa colombiana de tecnología que, entre
sus líneas de negocio, ofrece servicios de **Staff Augmentation**: suministra talento
técnico especializado a sus clientes, principalmente entidades del sector financiero,
para complementar sus equipos de desarrollo de forma ágil y sin los costos de
contratación directa.
 
El área de Talento Humano de Bee gestiona un repositorio corporativo de
aproximadamente 200 hojas de vida, organizado por perfiles profesionales. Hoy, cuando
un cliente solicita un recurso con características específicas, el proceso de
búsqueda es manual: el coordinador revisa individualmente las hojas de vida para
validar rol, tecnologías, experiencia y, en algunos casos, conocimientos del sector
bancario. Ese proceso toma entre 15 minutos y una hora por solicitud.
 
BeeMatch nace como un producto interno de Bee para resolver ese cuello de botella:
un asistente que usa inteligencia artificial para analizar el repositorio y
recomendar, en minutos, los candidatos con mayor afinidad frente a una solicitud.

### Misión
 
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

#### Propuesta de valor
 
Para el área de Talento Humano de Bee, BeeMatch reduce de horas a minutos el tiempo
de preselección, sin necesidad de migrar el repositorio existente de OneDrive/Google
Drive ni de capacitación extensa, y con una explicación verificable de por qué cada
candidato fue recomendado — no una caja negra.

#### Coherencia con la solución propuesta
 
Bee construye su marca sobre una metodología de cuatro fases —Estrategia & IA,
Arraigo Tecnológico, Despliegue Ágil, Éxito Continuo— y sobre la idea explícita de
que no cree en "soluciones genéricas". BeeMatch sigue ese mismo estándar hacia
adentro: el motor de matching prioriza precisión y explicabilidad sobre
automatización total, y el reclutador conserva la decisión final en
todo momento — BeeMatch recomienda, no descarta. Es coherente con una empresa que le
vende a sus clientes "calidad garantizada" e "IA Generativa aplicada" (como lo
comunican en la sección de Kuaia): la misma exigencia de calidad se aplica al
sistema que usan puertas adentro.

### **Sección 2: Análisis del Mercado**

#### Investigación del mercado:
* Profundidad y amplitud de la investigación.
* ¿Se muestran fuentes fiables y actualizadas?

#### Segmentación del mercado:
* Claridad en la segmentación del mercado.
* ¿Se identifican segmentos específicos y sus necesidades?

#### Clientes Objetivo
* Comprensión profunda de los clientes objetivo.
* ¿Se muestran insights relevantes sobre sus comportamientos y preferencias?

### **Sección 3: Producto o Servicio**

#### Descripción del producto o servicio:
* Claridad en la descripción de las características y funcionalidades.
* ¿Se muestra cómo el producto / servicio resuelve el problema del cliente?

#### Propuesta de valor:
* Claridad en la propuesta de valor.
* ¿Se destacan los beneficios clave para el cliente?

## Casos de Prueba
**Completar para cada HU**

### **HU-16: Lectura y sincronización de hojas de vida desde Google Drive**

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

### **HU-18: Obtención del Top 5 de candidatos recomendados**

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






## Calidad del Software

### **Estándares de Nombramiento**
**Completar aqui**

### **Análisis estático de código**
**Completar aqui - branching strategy**

