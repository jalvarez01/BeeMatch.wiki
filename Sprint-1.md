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

## Calidad del Software

### **Estándares de Nombramiento**
**Completar aqui**

### **Análisis estático de código**
**Completar aqui**

