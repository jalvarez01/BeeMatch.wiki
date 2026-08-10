# **Ceremonias**

### 24/07/2026: Reunión con cliente BEE Consultoría y Negocios
<img width="800" height="448" alt="image" src="https://github.com/user-attachments/assets/8a82e5c7-193f-4473-b606-bf67f74abefe" />

_Reunión inicial para conocer la empresa y definir el problema al cual se dará una solución._


***

# **Entregable**

## **Definición del Producto**

### **Sección 1: Generalidades del Proyecto**
**1. Descripción del problema y su solución software**

* Problemática:

**Bee Consultoría y Negocios S.A.S.** es una empresa de tecnología que, entre sus diferentes líneas de negocio, ofrece el servicio de **Staff Augmentation**, mediante el cual suministra talento especializado a sus clientes, principalmente entidades del sector financiero.
Actualmente, el área de Talento Humano administra un repositorio corporativo en OneDrive con aproximadamente 200 hojas de vida en formatos PDF y Word. Estas se encuentran organizadas por perfiles profesionales; sin embargo, cuando un cliente solicita un recurso con características específicas, el proceso de búsqueda continúa siendo manual.
El coordinador de Talento Humano debe revisar individualmente las hojas de vida para validar aspectos como el rol, tecnologías, frameworks, experiencia y, en algunos casos, conocimientos en plataformas o soluciones del sector bancario. Dependiendo de la complejidad del perfil solicitado, este proceso puede tardar entre 15 minutos y una hora.
Esta actividad representa un alto consumo de tiempo, depende en gran medida de la experiencia del reclutador y puede retrasar la presentación de candidatos al cliente, afectando la eficiencia del proceso de selección

* Solución:

Se propone desarrollar **BeeMatch** un asistente inteligente de uso interno que permita optimizar la búsqueda y preselección de candidatos mediante el uso de Inteligencia Artificial.
La aplicación permitirá ingresar la descripción del perfil solicitado por el cliente utilizando lenguaje natural. Posteriormente, analizará las hojas de vida almacenadas en OneDrive e identificará los candidatos con mayor afinidad, mostrando un listado con los cinco perfiles más relevantes, una explicación de las coincidencias encontradas y la ubicación de la hoja de vida dentro del repositorio.
La solución actuará como una herramienta de apoyo para la toma de decisiones del área de Talento Humano, manteniendo el criterio del reclutador como elemento principal del proceso.

**2. Personas y roles del proyecto**

| Nombre | Correo | Rol | Foto |
|---------|---------|-----|------|
| Viviana Arango Tabares | varangot1@eafit.edu.co | Frontend Developer | |
| Helen Valentina Sanabria Guevara| hvsanabrig@eafit.edu.co| UX| 
<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/c50a478c-74cc-443d-a911-5bfe3da4aa24" />
|
| nombre | correo | rol | |
| nombre | correo | rol | |
| nombre | correo | rol | |

**3. Público objetivo y contexto**

La solución está dirigida exclusivamente al área de Talento Humano de Bee Consultoría y Negocios S.A.S., específicamente a la directora de Talento Humano, Coordinadores de Talento Humano y al Administrador del sistema.

No estará disponible para clientes externos ni candidatos.

| Persona | Rol | Responsabilidad |
|---------|---------|-----|
| Director(a) de Talento Humano | Usuario líder | Utilizar la aplicación para realizar búsquedas de candidatos y validar los resultados obtenidos. |
| Coordinador(a) de Talento Humano | Usuario operativo | Ingresar las solicitudes de los clientes, consultar los candidatos recomendados y continuar el proceso de selección. |
| Administrador del sistema | Administrador | Gestionar el acceso a la aplicación y realizar actividades de configuración y mantenimiento. |

* **Contexto:**

La aplicación será utilizada cuando un cliente solicite un perfil para un proyecto de **Staff Augmentation**.

El usuario ingresará los requisitos del perfil, como el rol, tecnologías, frameworks y años de experiencia. La aplicación analizará automáticamente las hojas de vida del repositorio y recomendará los perfiles más afines para agilizar la preselección.

**4. Descripción del proceso de interacción**

El sistema **BeeMatch** es una aplicación web de uso interno que interactúa con el área de Talento Humano de **Bee Consultoría y Negocios S.A.S.**, el repositorio corporativo de hojas de vida almacenado en OneDrive y un servicio de Inteligencia Artificial encargado de analizar la información.

El flujo de interacción entre los actores y el sistema es el siguiente:

1. Cliente de Bee

El cliente de Bee Consultoría y Negocios solicita un recurso humano para un proyecto de Staff Augmentation, indicando las características del perfil requerido, como el cargo, tecnologías, frameworks y años de experiencia.

**Información que envía:**

* Perfil solicitado. 
* Tecnologías requeridas. 
* Frameworks. 
* Años de experiencia. 
* Otros conocimientos específicos. 

Esta información es recibida por el Coordinador de Talento Humano, quien será el usuario de **BeeMatch**.

2. Director o Coordinador de Talento Humano

Es el usuario principal de la aplicación.

Sus funciones son:

* Ingresar la solicitud del cliente en BeeMatch. 
* Consultar los candidatos recomendados. 
* Revisar la información presentada por la aplicación. 
* Seleccionar los perfiles que posteriormente serán enviados al cliente. 

**Información que intercambia con BeeMatch:**

Envía:

* Solicitud del perfil. 

Recibe:

* Top 5 de candidatos recomendados. 
* Explicación de las coincidencias encontradas. 
* Ubicación de la hoja de vida dentro del repositorio.

3. BeeMatch (Sistema propuesto)

**BeeMatch** actúa como un asistente inteligente para apoyar el proceso de preselección de talento.

Sus responsabilidades son:
* Recibir la solicitud del usuario. 
* Consultar las hojas de vida almacenadas en OneDrive. 
* Obtener el contenido de los documentos. 
* Solicitar el análisis al servicio de Inteligencia Artificial. 
* Mostrar las recomendaciones obtenidas al usuario. 
 
4. OneDrive

OneDrive corresponde al repositorio corporativo donde **Bee Consultoría y Negocios** almacena aproximadamente 200 hojas de vida en formatos PDF y Word.

**BeeMatch** consulta este repositorio para acceder al contenido de las hojas de vida, sin necesidad de duplicar ni trasladar la información a otra plataforma.

**Información que intercambia con BeeMatch:**

Entrega:
* Hojas de vida. 
* Ruta o ubicación de cada documento.

5. Servicio de inteligencia artificial

El servicio de Inteligencia Artificial analiza la solicitud realizada por el usuario y compara dicha información con el contenido de las hojas de vida obtenidas desde OneDrive.

Como resultado, genera una recomendación de los candidatos con mayor afinidad respecto al perfil solicitado.

**Información que intercambia con BeeMatch:**

Recibe:

* Solicitud del perfil. 
* Información extraída de las hojas de vida. 

Retorna:

* Lista de candidatos recomendados. 
* Explicación de las coincidencias encontradas. 

**5. Glosario de Términos**

| Término | Definición |
|---------|---------|
| Staff Augmentation | Modelo de servicio mediante el cual una empresa suministra talento especializado para complementar equipos de trabajo de sus clientes. |
| Hoja de vida (CV) | Documento que reúne la experiencia laboral, formación académica, habilidades y conocimientos de un candidato. |
| OneDrive | Repositorio corporativo donde Bee almacena las hojas de vida de candidatos y colaboradores. |
| Inteligencia Artificial | Tecnología utilizada para analizar información y apoyar la identificación de los candidatos más adecuados según una solicitud. |
| Lenguaje natural | Forma de comunicación en la que el usuario escribe la necesidad del cliente de manera similar a como lo haría en una conversación. |
| Afinidad | Nivel de coincidencia entre los requisitos del cliente y las características de un candidato. |


### **Sección 2: Determinación de Necesidades**
_info aqui_

### **Sección 3: User Story Mapping y Backlog**
_info aqui_

### **Diseño de la Arquitectura**
_info aqui_

### **Diseño de Interfaces**
_info aqui_
