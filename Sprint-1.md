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

***


# **Entregable: Sprint 1**

## **Caso de Negocio**

### **Sección 1: Descripción del Negocio**

#### Descripción del negocio: 
Breve descripción del negocio para el cual se está trabajando

#### Misión y Visión:
* Dirección para el negocio a largo plazo.
* Coherencia con la solución propuesta.
* Claridad con la propuesta de valor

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


***


## Calidad del Software

### **Estándares de Nombramiento**
**Completar aqui**

### **Análisis estático de código**
**Completar aqui - branching strategy**

