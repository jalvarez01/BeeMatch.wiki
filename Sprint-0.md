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
|---------|---------|-----|-----|
| Viviana Arango Tabares | varangot1@eafit.edu.co | Frontend Developer | |
| Helen Valentina Sanabria Guevara| hvsanabrig@eafit.edu.co| UX| |
| Jeronimo Rodriguez Restrepo | jrodrigur3@eafit.edu.co | rol | |
| Jose Manuel Barrientos Palacio | jmbarrienp@eafit.edu.co | scrum master | | 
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
 
#### 2.1 Requisitos funcionales
 
##### Técnica de elicitación utilizada
 
Se combinaron dos técnicas complementarias:
 
- **Entrevista semiestructurada** con el equipo de Talento Humano de Bee Consultoría y Negocios, dueño actual del proceso de búsqueda de perfiles para *Staff Augmentation*.
- **Revisión documental / observación del proceso actual**, analizando cómo se usa hoy el repositorio de hojas de vida en OneDrive para identificar candidatos.
- **Sesión interna de tormenta de ideas** con el equipo del proyecto para traducir los hallazgos de la entrevista en requisitos concretos.
*Evidencia a adjuntar en la Wiki:* grabación o acta de la entrevista, fecha y participantes, capturas del repositorio de OneDrive revisado, y notas de la sesión de tormenta de ideas.
 
##### Tabla de requisitos funcionales
 
| ID | Requisito funcional |
|----|----------------------|
| RF01 | El sistema debe sincronizarse con el repositorio de hojas de vida existente en OneDrive, sin duplicar información ni migrarla a otra plataforma. |
| RF02 | El sistema debe extraer y estructurar automáticamente (parsing) los datos relevantes de cada hoja de vida: experiencia, tecnologías, certificaciones y dominio de negocio. |
| RF03 | El sistema debe permitir crear y editar el perfil de una vacante, indicando tecnologías requeridas y dominios del sector bancario (cores bancarios, canales digitales, medios de pago, integraciones financieras). |
| RF04 | El sistema debe calcular un puntaje de afinidad (*match score*) entre cada hoja de vida y el perfil de la vacante. |
| RF05 | El sistema debe generar un ranking de candidatos ordenado por puntaje de afinidad para cada vacante. |
| RF06 | El sistema debe permitir al reclutador filtrar y refinar los resultados por tecnología, dominio, disponibilidad u otros criterios. |
| RF07 | El sistema debe mostrar el detalle de un candidato y el desglose de por qué obtuvo su puntaje de afinidad. |
| RF08 | El sistema debe permitir exportar o compartir la lista de candidatos preseleccionados. |
| RF09 | El sistema debe gestionar roles y permisos de usuario (reclutador, administrador). |
| RF10 | El sistema debe mantener un historial de vacantes procesadas y búsquedas realizadas, disponible para consulta posterior. |
 
#### 2.2 Descripción del proceso de interacción
 
**Actor principal: Reclutador de Talento Humano**
 
1. El área que necesita el perfil hace la solicitud de vacante al reclutador.
2. El reclutador ingresa a BeeMatch y define el perfil requerido: tecnologías y dominios del sector bancario que debe cubrir el candidato.
3. BeeMatch analiza automáticamente las hojas de vida disponibles en el repositorio de OneDrive.
4. BeeMatch genera un ranking de candidatos ordenado por puntaje de afinidad frente al perfil solicitado.
5. El reclutador revisa el ranking, ajusta filtros si es necesario y consulta el detalle de por qué cada candidato obtuvo su puntaje (la herramienta no reemplaza el criterio del reclutador, actúa como asistente).
6. El reclutador exporta o marca la lista final de candidatos preseleccionados.
7. El reclutador contacta a los candidatos seleccionados para continuar el proceso de selección.
**Actor secundario: Administrador**
Gestiona usuarios y permisos, y tiene visibilidad del historial de vacantes procesadas (RF09 y RF10), pero no participa en el flujo de búsqueda de candidatos descrito arriba.
 
```mermaid
flowchart TD
    A[Solicitud de vacante] --> B[Definir perfil requerido<br/>Tecnologías y dominio bancario]
    B --> C[BeeMatch analiza hojas de vida<br/>Repositorio en OneDrive]
    C --> D[Generar ranking de candidatos<br/>Puntaje de afinidad por vacante]
    D --> E[Reclutador revisa y filtra<br/>Ajusta filtros, ve detalle del match]
    E --> F[Exportar candidatos<br/>Lista final de preseleccionados]
    F --> G[Contactar candidato]
```
 
#### 2.3 Análisis de la competencia
 
| Aplicación | Empresa que la ofrece | Costo aproximado | Diferenciador de BeeMatch |
|---|---|---|---|
| **Manatal** | Manatal Inc. | Desde USD 15/usuario/mes (facturación anual) | Manatal ofrece matching de candidatos genérico para cualquier industria. BeeMatch está especializada en el dominio bancario (cores, canales digitales, medios de pago, integraciones financieras) y es desarrollo propio de Bee, sin costo de licenciamiento ni suscripción mensual. |
| **iCIMS** | iCIMS Inc. | Aprox. USD 6–9 por empleado/mes | iCIMS está pensado para empresas grandes con alto volumen de contratación y requiere procesos de integración e implementación complejos. BeeMatch se conecta directamente al repositorio de OneDrive que Bee ya usa, sin migración de datos ni implementación externa. |
| **Recruit CRM** | Recruit CRM | Desde aprox. USD 79/mes en el plan inicial (el matching completo de candidatos solo está disponible en planes Business/Enterprise) | Recruit CRM está diseñado para agencias de staffing en general, sin especialización por sector. BeeMatch está construida exclusivamente para las necesidades de *Staff Augmentation* de Bee en el sector financiero, con conocimiento del negocio incorporado.|


### **Sección 3: User Story Mapping y Backlog**
El story mapping se puede ver junto al backlog en la misma seccion

<img width="1758" height="27" alt="image" src="https://github.com/user-attachments/assets/7a6bcf7e-bff1-4e45-86d4-5d9c2b9051ca" />
<img width="2500" height="200" alt="Story map - E1" src="https://github.com/user-attachments/assets/3109ed64-d62c-44f7-9749-dc274289a5c1" />
<img width="2500" height="200" alt="Story map -E2" src="https://github.com/user-attachments/assets/7ed040a6-c0f3-41ec-abe0-10cf5cff2382" />
<img width="1861" height="200" alt="Story map - E3" src="https://github.com/user-attachments/assets/9ab448ac-f6c4-43e0-a9f9-23e659b9bb86" />


### **Diseño de la Arquitectura**
_info aqui_

### **Diseño de Interfaces**

#### **Login**
<img width="800" height="580" alt="Screenshot 2026-08-10 at 1 11 37 PM" src="https://github.com/user-attachments/assets/cd5785c3-8485-47a4-9b13-3fae3f3ee7ca" />

#### **Dashboard**
<img width="800" height="580" alt="Screenshot 2026-08-10 at 1 12 23 PM" src="https://github.com/user-attachments/assets/a205b6fc-6274-40c2-aef5-e5df7a5ec36c" />

#### **Nueva búsqueda**
<img width="800" height="580" alt="Screenshot 2026-08-10 at 1 12 47 PM" src="https://github.com/user-attachments/assets/a59ca26b-9522-4767-ba1f-9da094751e67" />

#### **Resultados**
<img width="800" height="580" alt="Screenshot 2026-08-10 at 1 13 11 PM" src="https://github.com/user-attachments/assets/4d073cd7-41b3-4a31-bb52-646a13ad669f" />

#### **Candidato**
<img width="800" height="580" alt="Screenshot 2026-08-10 at 1 13 34 PM" src="https://github.com/user-attachments/assets/2afa871d-16eb-46cd-962e-1ff4df3853aa" />

#### **Historial**
<img width="800" height="580" alt="Screenshot 2026-08-10 at 1 13 55 PM" src="https://github.com/user-attachments/assets/5bfc54ef-d718-45cb-8da5-0525e4f3164f" />

[Prototipo interactivo](https://www.figma.com/proto/ylZ4Inhvv4Wub7HgE2BSqR/BeeMatch?node-id=1-3&t=fHXWw9gegjEqCVQt-1)