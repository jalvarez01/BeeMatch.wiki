# **Ceremonias**

### 24/07/2026: Reunión con cliente BEE Consultoría y Negocios
<img width="800" height="448" alt="image" src="https://github.com/user-attachments/assets/8a82e5c7-193f-4473-b606-bf67f74abefe" />

_Reunión inicial para conocer la empresa y definir el problema al cual se dará una solución._

# **Acuerdos con el cliente**
 
**Cliente:** Bee Consultoría y Negocios S.A.S.
**Contraparte:** Dyanna Tabares
**Fecha del acuerdo:** 24/07/2026
 
**Alcance acordado:** Todas las HU terminadas.
 
**Compromisos del cliente:**
- facilitar acceso al repositorio de hojas de vida o una muestra anonimizada
- disponibilidad para sesiones de validación

**Compromisos del equipo:**

- entregas al final de cada sprint
- confidencialidad sobre los datos de candidatos

**Canal y frecuencia de comunicación:** Teams y WhatsApp
 
**Manejo de datos personales:** Respetar la Ley 1581 de 2012 (hábeas data)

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
| Viviana Arango Tabares | varangot1@eafit.edu.co | Frontend Developer | <img width="120" height="80" alt="IMG_5208" src="https://github.com/user-attachments/assets/4f52c60e-d033-4443-9cc5-032fe45fa269" /> |
| Helen Valentina Sanabria Guevara| hvsanabrig@eafit.edu.co| UX|<img width="110" height="75" alt="image" src="https://github.com/user-attachments/assets/8be4d12d-1e3a-473d-bf60-0b7b544219bd" /> |
| Jeronimo Rodriguez Restrepo | jrodrigur3@eafit.edu.co | Tester | <img width="100" height="120" alt="WhatsApp Image 2026-08-11 at 9 46 18 PM" src="https://github.com/user-attachments/assets/5dd960aa-eb6f-47df-9c85-4ae12662a917" />|
| Jose Manuel Barrientos Palacio | jmbarrienp@eafit.edu.co | Scrum Master | <img width="100" height="100" alt="image" src="https://github.com/user-attachments/assets/197fb190-3a91-42d5-84c1-75c66b7152f1" />| 
| Juan José Álvarez Ocampo | jjalvareo1@eafit.edu.co | Backend Developer | <img width="100" height="110" alt="Screenshot 2026-08-11 at 8 20 49 PM" src="https://github.com/user-attachments/assets/c44da917-e2a3-4f55-aadf-0d129eb15765" />|

**3. Público objetivo y contexto**

La solución está dirigida exclusivamente al área de Talento Humano de Bee Consultoría y Negocios S.A.S., específicamente a la directora de Talento Humano, Coordinadores de Talento Humano y al Administrador del sistema.

No estará disponible para clientes externos ni candidatos.

| Persona | Rol | Responsabilidad |
|---------|---------|-----|
| Director(a) de Talento Humano | Usuario líder | Utilizar la aplicación para realizar búsquedas de candidatos y validar los resultados obtenidos. |
| Coordinador(a) de Talento Humano | Usuario operativo | Ingresar las solicitudes de los clientes, consultar los candidatos recomendados y continuar el proceso de selección. |
| Administrador del sistema | Administrador | Gestionar el acceso a la aplicación y realizar actividades de configuración y mantenimiento. |

```mermaid
flowchart TB
    subgraph EXT[" "]
        CLI["Cliente de Bee<br/><i>Entidad financiera</i>"]
    end
 
    subgraph USUARIOS["Usuarios internos · Talento Humano"]
        DIR["Director(a) de<br/>Talento Humano"]
        COORD["Coordinador(a) de<br/>Talento Humano"]
        ADMIN["Administrador<br/>del sistema"]
    end
 
    BM(("BeeMatch<br/><b>Sistema propuesto</b>"))
 
    subgraph SISTEMAS["Sistemas externos"]
        OD[("OneDrive<br/>~200 hojas de vida")]
        ENTRA["Microsoft Entra ID<br/>Directorio corporativo"]
        IA["Servicio de<br/>Inteligencia Artificial"]
    end
 
    CLI -->|"Solicita perfil:<br/>rol, tecnologías, experiencia"| COORD
 
    DIR -->|"Registra solicitudes<br/>y valida resultados"| BM
    COORD -->|"Registra solicitudes<br/>y preselecciona"| BM
    ADMIN -->|"Gestiona usuarios<br/>y configuración"| BM
 
    BM -->|"Top 5 de candidatos,<br/>coincidencias y ubicación del CV"| COORD
    BM -->|"Top 5 de candidatos"| DIR
 
    BM <-->|"Lee hojas de vida<br/><i>solo lectura</i>"| OD
    BM <-->|"Autentica usuarios<br/>OAuth 2.0 / OIDC"| ENTRA
    BM <-->|"Envía perfil y CV,<br/>recibe recomendaciones"| IA
 
    COORD -->|"Entrega candidatos<br/>preseleccionados"| CLI
 
    style BM fill:#F5C842,stroke:#1C1C1E,stroke-width:2px
    style EXT fill:none,stroke:none
```

**El cliente de Bee no usa la aplicación.** Su solicitud llega al Coordinador por los
canales habituales y es el Coordinador quien la registra en BeeMatch. Por eso la
solución es de uso interno exclusivo.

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

# Sección 2: Determinación de necesidades
## 2.1 Requisitos funcionales
 
### Técnica de elicitación utilizada
 
Se combinaron tres técnicas complementarias:
 
- **Entrevista semiestructurada** con el equipo de Talento Humano de Bee Consultoría y Negocios, dueño actual del proceso de búsqueda de perfiles para *Staff Augmentation*.
- **Revisión documental / observación del proceso actual**, analizando cómo se usa hoy el repositorio de hojas de vida en OneDrive para identificar candidatos.
- **Sesión interna de tormenta de ideas** con el equipo del proyecto para traducir los hallazgos de la entrevista en requisitos concretos.
*Evidencia a adjuntar en la Wiki:* grabación o acta de la entrevista, fecha y participantes, capturas del repositorio de OneDrive revisado, y notas de la sesión de tormenta de ideas.
 
### Tabla de requisitos funcionales
 
| ID | Requisito funcional |
|----|----------------------|
| RF01 | El sistema debe sincronizarse con el repositorio de hojas de vida existente en OneDrive, sin duplicar información ni migrarla a otra plataforma. |
| RF02 | El sistema debe extraer y estructurar automáticamente (parsing) los datos relevantes de cada hoja de vida: experiencia, tecnologías, certificaciones y dominio de negocio. |
| RF03 | El sistema debe permitir ingresar la solicitud del cliente en lenguaje natural, y complementarla con criterios estructurados (rol, tecnologías, frameworks, años de experiencia y dominios del sector bancario: cores bancarios, canales digitales, medios de pago, integraciones financieras). |
| RF04 | El sistema debe calcular un puntaje de afinidad (*match score*) entre cada hoja de vida y la solicitud del cliente. |
| RF05 | El sistema debe generar un ranking de candidatos ordenado por puntaje de afinidad, mostrando los 5 perfiles más relevantes (top 5). |
| RF06 | El sistema debe permitir al Coordinador de Talento Humano filtrar y refinar los resultados por tecnología, dominio, disponibilidad u otros criterios. |
| RF07 | El sistema debe mostrar, por cada candidato, la explicación en lenguaje natural de las coincidencias encontradas y la ubicación de su hoja de vida dentro del repositorio de OneDrive. |
| RF08 | El sistema debe permitir exportar o compartir la lista de candidatos preseleccionados. |
| RF09 | El sistema debe gestionar roles y permisos de usuario (Coordinador/Director de Talento Humano, Administrador). |
| RF10 | El sistema debe mantener un historial de solicitudes procesadas y búsquedas realizadas, disponible para consulta posterior. |
 
## 2.2 Descripción del proceso de interacción
 
**Actor principal: Coordinador/Director de Talento Humano** (usuario de BeeMatch)
 
1. El Cliente de Bee solicita un recurso para un proyecto de Staff Augmentation, indicando cargo, tecnologías, frameworks y años de experiencia.
2. El Coordinador de Talento Humano registra la solicitud en BeeMatch, en lenguaje natural y complementada con criterios estructurados.
3. BeeMatch consulta las hojas de vida en el repositorio de OneDrive y envía la información al servicio de Inteligencia Artificial para su análisis.
4. El servicio de IA calcula la afinidad de cada hoja de vida frente a la solicitud y BeeMatch genera el top 5 de candidatos recomendados, con la explicación de las coincidencias y la ubicación del CV en el repositorio.
5. El Coordinador revisa los resultados, ajusta filtros si es necesario y consulta el detalle de cada candidato (BeeMatch apoya la decisión; el criterio final sigue siendo del Coordinador).
6. El Coordinador exporta o marca la lista final de candidatos preseleccionados.
7. El Coordinador comunica al Cliente los candidatos preseleccionados para continuar el proceso de selección.
**Actor secundario: Administrador del sistema**
Gestiona usuarios y permisos, y tiene visibilidad del historial de solicitudes procesadas (RF09 y RF10), pero no participa en el flujo de búsqueda de candidatos descrito arriba.
 
```mermaid
flowchart TD
    A[Cliente de Bee solicita perfil] --> B[Coordinador registra la solicitud<br/>Lenguaje natural + criterios]
    B --> C[BeeMatch consulta CVs en OneDrive<br/>y envía a análisis de IA]
    C --> D[IA calcula afinidad y genera<br/>Top 5 candidatos + explicación + ubicación]
    D --> E[Coordinador revisa y filtra<br/>Consulta detalle de cada candidato]
    E --> F[Exportar candidatos<br/>Lista final de preseleccionados]
    F --> G[Comunicar candidatos al Cliente]
```

#### Actor secundario: Administrador del sistema
 
El Administrador no participa en el flujo de búsqueda de candidatos. Su interacción con el sistema cubre la configuración y el control de acceso:
 
1. Gestiona las cuentas de usuario y asigna el rol correspondiente (RF09).
2. Configura la conexión al repositorio de hojas de vida en OneDrive y puede ejecutar una sincronización bajo demanda.
3. Consulta el estado del repositorio indexado: cuántas hojas de vida se procesaron y cuáles no pudieron leerse.
4. Ajusta los parámetros del motor de recomendación.
5. Consulta el historial de solicitudes procesadas y la bitácora de actividad (RF10).
```mermaid
flowchart TD
    A[Administrador inicia sesión] --> B{¿Qué necesita hacer?}
 
    B -->|Control de acceso| C[Crear usuario<br/>y asignar rol]
    C --> D[El usuario ya puede<br/>ingresar a BeeMatch]
 
    B -->|Repositorio| E[Configurar conexión<br/>a OneDrive]
    E --> F[Ejecutar sincronización]
    F --> G[Revisar estado:<br/>indexadas / no procesables]
 
    B -->|Motor| H[Ajustar parámetros<br/>de recomendación]
 
    B -->|Auditoría| I[Consultar historial<br/>y bitácora de actividad]
```
 
## 2.3 Análisis de la competencia
 
| Aplicación | Empresa que la ofrece | Costo aproximado | Diferenciador de BeeMatch |
|---|---|---|---|
| **Manatal** | Manatal Inc. | Desde USD 15/usuario/mes (facturación anual) | Manatal ofrece matching de candidatos genérico para cualquier industria. BeeMatch está especializada en el dominio bancario (cores, canales digitales, medios de pago, integraciones financieras) y es desarrollo propio de Bee, sin costo de licenciamiento ni suscripción mensual. |
| **iCIMS** | iCIMS Inc. | Aprox. USD 6–9 por empleado/mes | iCIMS está pensado para empresas grandes con alto volumen de contratación y requiere procesos de integración e implementación complejos. BeeMatch se conecta directamente al repositorio de OneDrive que Bee ya usa, sin migración de datos ni implementación externa. |
| **Recruit CRM** | Recruit CRM | Desde aprox. USD 79/mes en el plan inicial (el matching completo de candidatos solo está disponible en planes Business/Enterprise) | Recruit CRM está diseñado para agencias de staffing en general, sin especialización por sector. BeeMatch está construida exclusivamente para las necesidades de *Staff Augmentation* de Bee en el sector financiero, con conocimiento del negocio incorporado.|
 

### **Sección 3: User Story Mapping y Backlog**
El story mapping se puede ver junto al backlog en la misma sección

[Link al backlog](https://github.com/users/jalvarez01/projects/8/views/1)

<img width="1758" height="27" alt="image" src="https://github.com/user-attachments/assets/7a6bcf7e-bff1-4e45-86d4-5d9c2b9051ca" />
<img width="2500" height="200" alt="Story map - E1" src="https://github.com/user-attachments/assets/3109ed64-d62c-44f7-9749-dc274289a5c1" />
<img width="2500" height="200" alt="Story map -E2" src="https://github.com/user-attachments/assets/7ed040a6-c0f3-41ec-abe0-10cf5cff2382" />
<img width="1861" height="200" alt="Story map - E3" src="https://github.com/user-attachments/assets/9ab448ac-f6c4-43e0-a9f9-23e659b9bb86" />

<svg viewBox="0 0 2040 1080" xmlns="http://www.w3.org/2000/svg" font-family="Inter, Helvetica, Arial, sans-serif">
  <defs>
    <filter id="sombra" x="-20%" y="-20%" width="150%" height="160%">
      <feDropShadow dx="0" dy="2" stdDeviation="2" flood-color="#000000" flood-opacity="0.18"/>
    </filter>
  </defs>

  <rect width="2040" height="1080" fill="#FFFFFF"/>

  <!-- ===================== ETIQUETAS DE FILA ===================== -->
  <text x="24" y="105" font-size="15" font-weight="700" fill="#4A4A4F" letter-spacing="0.5">USER</text>
  <text x="24" y="124" font-size="15" font-weight="700" fill="#4A4A4F" letter-spacing="0.5">ACTIVITIES</text>

  <text x="24" y="200" font-size="15" font-weight="700" fill="#4A4A4F" letter-spacing="0.5">USER</text>
  <text x="24" y="219" font-size="15" font-weight="700" fill="#4A4A4F" letter-spacing="0.5">TASKS</text>

  <text x="24" y="290" font-size="15" font-weight="700" fill="#4A4A4F" letter-spacing="0.5">FEATURES</text>

  <!-- Bandas de release -->
  <rect x="118" y="248" width="1898" height="164" rx="10" fill="#FAFAFA" stroke="#EAEAEC"/>
  <rect x="118" y="424" width="1898" height="304" rx="10" fill="#FAFAFA" stroke="#EAEAEC"/>
  <rect x="118" y="740" width="1898" height="304" rx="10" fill="#FAFAFA" stroke="#EAEAEC"/>

  <text transform="translate(146,330) rotate(-90)" text-anchor="middle" font-size="15" font-weight="600" fill="#7A7A80" letter-spacing="1">Release 1</text>
  <text transform="translate(146,576) rotate(-90)" text-anchor="middle" font-size="15" font-weight="600" fill="#7A7A80" letter-spacing="1">Release 2</text>
  <text transform="translate(146,892) rotate(-90)" text-anchor="middle" font-size="15" font-weight="600" fill="#7A7A80" letter-spacing="1">Release 3</text>

  <!-- ===================== USER ACTIVITIES ===================== -->
  <g filter="url(#sombra)">
    <rect x="170" y="70" width="600" height="72" rx="3" fill="#FF6B8A"/>
    <rect x="785" y="70" width="395" height="72" rx="3" fill="#FF6B8A"/>
    <rect x="1195" y="70" width="805" height="72" rx="3" fill="#FF6B8A"/>
  </g>
  <g font-size="15" font-weight="700" fill="#FFFFFF" text-anchor="middle">
    <text x="470" y="100">ACCESO Y</text>
    <text x="470" y="120">ADMINISTRACIÓN</text>
    <text x="982" y="100">GESTIÓN DE</text>
    <text x="982" y="120">SOLICITUDES</text>
    <text x="1597" y="100">ANÁLISIS Y</text>
    <text x="1597" y="120">RECOMENDACIÓN</text>
  </g>

  <!-- ===================== USER TASKS ===================== -->
  <g filter="url(#sombra)">
    <rect x="170" y="168" width="190" height="64" rx="3" fill="#FFA94D"/>
    <rect x="375" y="168" width="190" height="64" rx="3" fill="#FFA94D"/>
    <rect x="580" y="168" width="190" height="64" rx="3" fill="#FFA94D"/>
    <rect x="785" y="168" width="190" height="64" rx="3" fill="#FFA94D"/>
    <rect x="990" y="168" width="190" height="64" rx="3" fill="#FFA94D"/>
    <rect x="1195" y="168" width="190" height="64" rx="3" fill="#FFA94D"/>
    <rect x="1400" y="168" width="190" height="64" rx="3" fill="#FFA94D"/>
    <rect x="1605" y="168" width="190" height="64" rx="3" fill="#FFA94D"/>
    <rect x="1810" y="168" width="190" height="64" rx="3" fill="#FFA94D"/>
  </g>
  <g font-size="13" font-weight="600" fill="#4A2800" text-anchor="middle">
    <text x="265" y="205">Autenticarse</text>
    <text x="470" y="197">Administrar</text><text x="470" y="213">usuarios</text>
    <text x="675" y="197">Configurar</text><text x="675" y="213">el sistema</text>
    <text x="880" y="197">Registrar la</text><text x="880" y="213">solicitud</text>
    <text x="1085" y="197">Reutilizar</text><text x="1085" y="213">solicitudes</text>
    <text x="1290" y="197">Preparar el</text><text x="1290" y="213">repositorio</text>
    <text x="1495" y="197">Obtener</text><text x="1495" y="213">recomendaciones</text>
    <text x="1700" y="197">Entender el</text><text x="1700" y="213">resultado</text>
    <text x="1905" y="197">Preseleccionar</text><text x="1905" y="213">y entregar</text>
  </g>

  <!-- ===================== RELEASE 1 ===================== -->
  <g filter="url(#sombra)">
    <rect x="580" y="262" width="190" height="62" rx="3" fill="#FFF3BF"/>
    <rect x="785" y="262" width="190" height="62" rx="3" fill="#FFF3BF"/>
    <rect x="1195" y="262" width="190" height="62" rx="3" fill="#FFF3BF"/>
    <rect x="1195" y="332" width="190" height="62" rx="3" fill="#FFF3BF"/>
    <rect x="1400" y="262" width="190" height="62" rx="3" fill="#FFF3BF"/>
  </g>
  <g font-size="11" fill="#3D3000" text-anchor="middle">
    <text x="675" y="282" font-weight="700">HU-05</text>
    <text x="675" y="298">Configuración de la</text><text x="675" y="312">conexión a OneDrive</text>

    <text x="880" y="282" font-weight="700">HU-08</text>
    <text x="880" y="298">Registro de solicitud</text><text x="880" y="312">en lenguaje natural</text>

    <text x="1290" y="282" font-weight="700">HU-16</text>
    <text x="1290" y="298">Lectura de hojas de</text><text x="1290" y="312">vida desde OneDrive</text>

    <text x="1290" y="352" font-weight="700">HU-17</text>
    <text x="1290" y="368">Extracción de contenido</text><text x="1290" y="382">de PDF y Word</text>

    <text x="1495" y="282" font-weight="700">HU-18</text>
    <text x="1495" y="298">Obtención del Top 5</text><text x="1495" y="312">de candidatos</text>
  </g>

  <!-- ===================== RELEASE 2 ===================== -->
  <g filter="url(#sombra)">
    <rect x="170" y="438" width="190" height="62" rx="3" fill="#FFF3BF"/>
    <rect x="170" y="508" width="190" height="62" rx="3" fill="#FFF3BF"/>
    <rect x="375" y="438" width="190" height="62" rx="3" fill="#FFF3BF"/>
    <rect x="375" y="508" width="190" height="62" rx="3" fill="#FFF3BF"/>
    <rect x="785" y="438" width="190" height="62" rx="3" fill="#FFF3BF"/>
    <rect x="1400" y="438" width="190" height="62" rx="3" fill="#FFF3BF"/>
    <rect x="1400" y="508" width="190" height="62" rx="3" fill="#FFF3BF"/>
    <rect x="1400" y="578" width="190" height="62" rx="3" fill="#FFF3BF"/>
    <rect x="1400" y="648" width="190" height="62" rx="3" fill="#FFF3BF"/>
    <rect x="1605" y="438" width="190" height="62" rx="3" fill="#FFF3BF"/>
    <rect x="1605" y="508" width="190" height="62" rx="3" fill="#FFF3BF"/>
  </g>
  <g font-size="11" fill="#3D3000" text-anchor="middle">
    <text x="265" y="458" font-weight="700">HU-01</text>
    <text x="265" y="474">Inicio de sesión con</text><text x="265" y="488">credenciales corporativas</text>

    <text x="265" y="528" font-weight="700">HU-02</text>
    <text x="265" y="546">Cierre de sesión seguro</text>

    <text x="470" y="458" font-weight="700">HU-03</text>
    <text x="470" y="474">Creación y gestión</text><text x="470" y="488">de usuarios</text>

    <text x="470" y="528" font-weight="700">HU-04</text>
    <text x="470" y="544">Asignación de roles</text><text x="470" y="558">y permisos</text>

    <text x="880" y="458" font-weight="700">HU-10</text>
    <text x="880" y="474">Validación de campos</text><text x="880" y="488">obligatorios</text>

    <text x="1495" y="458" font-weight="700">HU-20</text>
    <text x="1495" y="474">Visualización del nivel</text><text x="1495" y="488">de afinidad</text>

    <text x="1495" y="528" font-weight="700">HU-22</text>
    <text x="1495" y="544">Indicador de progreso</text><text x="1495" y="558">durante el análisis</text>

    <text x="1495" y="598" font-weight="700">HU-23</text>
    <text x="1495" y="614">Mensaje cuando no hay</text><text x="1495" y="628">candidatos afines</text>

    <text x="1495" y="668" font-weight="700">HU-26</text>
    <text x="1495" y="684">Manejo de errores de</text><text x="1495" y="698">OneDrive o del servicio IA</text>

    <text x="1700" y="458" font-weight="700">HU-19</text>
    <text x="1700" y="474">Explicación de las</text><text x="1700" y="488">coincidencias encontradas</text>

    <text x="1700" y="528" font-weight="700">HU-21</text>
    <text x="1700" y="544">Consulta de la ubicación</text><text x="1700" y="558">de la hoja de vida</text>
  </g>

  <!-- ===================== RELEASE 3 ===================== -->
  <g filter="url(#sombra)">
    <rect x="375" y="754" width="190" height="62" rx="3" fill="#FFF3BF"/>
    <rect x="580" y="754" width="190" height="62" rx="3" fill="#FFF3BF"/>
    <rect x="785" y="754" width="190" height="62" rx="3" fill="#FFF3BF"/>
    <rect x="785" y="824" width="190" height="62" rx="3" fill="#FFF3BF"/>
    <rect x="990" y="754" width="190" height="62" rx="3" fill="#FFF3BF"/>
    <rect x="990" y="824" width="190" height="62" rx="3" fill="#FFF3BF"/>
    <rect x="990" y="894" width="190" height="62" rx="3" fill="#FFF3BF"/>
    <rect x="990" y="964" width="190" height="62" rx="3" fill="#FFF3BF"/>
    <rect x="1810" y="754" width="190" height="62" rx="3" fill="#FFF3BF"/>
    <rect x="1810" y="824" width="190" height="62" rx="3" fill="#FFF3BF"/>
  </g>
  <g font-size="11" fill="#3D3000" text-anchor="middle">
    <text x="470" y="774" font-weight="700">HU-06</text>
    <text x="470" y="790">Consulta de bitácora</text><text x="470" y="804">de actividad</text>

    <text x="675" y="774" font-weight="700">HU-07</text>
    <text x="675" y="790">Configuración de parámetros</text><text x="675" y="804">de recomendación</text>

    <text x="880" y="774" font-weight="700">HU-09</text>
    <text x="880" y="790">Registro de solicitud con</text><text x="880" y="804">campos estructurados</text>

    <text x="880" y="844" font-weight="700">HU-12</text>
    <text x="880" y="860">Registro del cliente</text><text x="880" y="874">asociado a la solicitud</text>

    <text x="1085" y="774" font-weight="700">HU-11</text>
    <text x="1085" y="790">Guardado de solicitud</text><text x="1085" y="804">como borrador</text>

    <text x="1085" y="844" font-weight="700">HU-13</text>
    <text x="1085" y="860">Consulta del historial</text><text x="1085" y="874">de solicitudes</text>

    <text x="1085" y="914" font-weight="700">HU-14</text>
    <text x="1085" y="930">Reutilización de una</text><text x="1085" y="944">solicitud anterior</text>

    <text x="1085" y="984" font-weight="700">HU-15</text>
    <text x="1085" y="1000">Edición de solicitud y</text><text x="1085" y="1014">nueva ejecución</text>

    <text x="1905" y="774" font-weight="700">HU-24</text>
    <text x="1905" y="790">Marcación de candidatos</text><text x="1905" y="804">preseleccionados</text>

    <text x="1905" y="844" font-weight="700">HU-25</text>
    <text x="1905" y="860">Exportación de la</text><text x="1905" y="874">preselección</text>
  </g>
</svg>

### **Diseño de la Arquitectura**

#### **1. Alcance**

##### **1.1 Solución completa planteada (visión)**

BeeMatch, en su versión completa, es un asistente inteligente interno que cubre el ciclo de preselección de talento para Staff Augmentation: sincronización continua con el repositorio de hojas de vida en OneDrive, extracción y estructuración automática de la información de cada CV, registro de solicitudes de vacante en lenguaje natural y mediante campos estructurados, cálculo de afinidad candidato–vacante con IA, ranking explicable, filtrado y refinamiento, preselección, exportación para el cliente, historial reutilizable, gestión de usuarios y roles, bitácora de auditoría y configuración de parámetros del motor de recomendación.

##### **1.2 Alcance del MVP (Sprints 1–3)**

El MVP entrega el flujo crítico completo *de punta a punta*: **solicitud → análisis de los CV reales de OneDrive → Top 5 explicado → preselección exportable**, sobre el repositorio real de ~200 hojas de vida.

| Incluido en el MVP | HU asociadas |
|---|---|
| Autenticación con credenciales corporativas (SSO Microsoft Entra ID), cierre de sesión y roles | HU-01, HU-02, HU-03, HU-04 |
| Conexión y lectura del repositorio de OneDrive (solo lectura) | HU-05, HU-16 |
| Extracción de contenido de archivos PDF y Word e indexación | HU-17 |
| Registro de solicitud en lenguaje natural + campos estructurados + validaciones | HU-08, HU-09, HU-10 |
| Registro de cliente/proyecto asociado y guardado como borrador | HU-11, HU-12 |
| Motor de afinidad y obtención del Top 5 de candidatos | HU-18, HU-20 |
| Explicación de coincidencias y de requisitos no evidenciados | HU-19 |
| Ubicación (ruta/enlace) de la hoja de vida en el repositorio | HU-21 |
| Indicador de progreso, mensaje de "sin candidatos" y manejo de errores | HU-22, HU-23, HU-26 |
| Marcación de preseleccionados y exportación de la preselección | HU-24, HU-25 |
| Historial de solicitudes, reutilización y edición con nueva ejecución | HU-13, HU-14, HU-15 |
| Bitácora de actividad y configuración de parámetros de recomendación | HU-06, HU-07 |

##### **1.3 Fuera del alcance del MVP**

| Excluido | Justificación |
|---|---|
| Portal para clientes externos o para candidatos | El sistema es de uso interno exclusivo del área de Talento Humano. |
| Escritura, edición o borrado de archivos en OneDrive | RF01 exige no duplicar ni migrar información; BeeMatch accede en **solo lectura**. |
| Integración con ATS, correo o calendario para agendar entrevistas | El proceso posterior de selección sigue siendo manual y externo a BeeMatch. |
| Entrenamiento o *fine-tuning* de modelos propios de IA | Se consume un servicio de IA como API; el volumen (200 CV) no justifica modelo propio. |
| Aplicación móvil nativa | El uso es de escritorio en oficina; la web será responsive. |
| Multi-tenant / multiempresa | Una sola organización (Bee) con un solo repositorio. |
| Analítica avanzada, tableros de métricas de reclutamiento | No hace parte del problema priorizado por el cliente. |
| Comparación lado a lado de candidatos y scoring configurable por vacante | Se evaluará como incremento posterior al MVP. |

##### **1.4 Supuestos y restricciones**

- **S1.** Bee provee una cuenta de servicio / registro de aplicación en Microsoft Entra ID con permisos delegados de solo lectura sobre la carpeta de hojas de vida.
- **S2.** El repositorio contiene aproximadamente 200–300 documentos en PDF y DOCX; se asume que la mayoría son documentos con texto seleccionable (no imágenes escaneadas).
- **S3.** El equipo dispone de una clave de API para un proveedor de LLM con cuota suficiente para el volumen de pruebas y uso del MVP.
- **R1.** Ventana de desarrollo de un semestre con un equipo de 5 personas: se privilegia simplicidad arquitectónica sobre sofisticación.
- **R2.** Los datos de las hojas de vida son datos personales: aplica la Ley 1581 de 2012 (Habeas Data, Colombia), lo que restringe el almacenamiento y la salida de información fuera de la infraestructura autorizada.

#### **2. Dimensiones del sistema y requisitos no funcionales**

##### **2.1 Dimensionamiento**

Todas las cifras se derivan del contexto real levantado con el cliente: un área de Talento Humano pequeña, con un repositorio acotado y una frecuencia de solicitudes moderada. **BeeMatch es un sistema de bajo volumen y alta exigencia de calidad de resultado**, no un sistema de alto tráfico. Esta es la observación que gobierna todo el diseño.

| Dimensión | Valor esperado | Valor de diseño (holgura) |
|---|---|---|
| Usuarios registrados | 3–6 (directora, coordinadores, administrador) | 25 |
| Usuarios concurrentes | 1–3 | 10 |
| Búsquedas ejecutadas por día | 5–15 | 50 |
| Peticiones HTTP por segundo (promedio) | < 0.05 req/s | 5 req/s pico |
| Búsquedas simultáneas (proceso pesado) | 1 | 3 |
| Hojas de vida en el repositorio | ~200 | 1.000 |
| Tamaño promedio de un CV | 2–4 páginas, ~1.500 palabras | 10 páginas |
| Fragmentos (*chunks*) indexados | ~2.000 | 12.000 |
| Almacenamiento de índice vectorial | ~15 MB | 100 MB |
| Almacenamiento de base de datos relacional | < 500 MB | 5 GB |
| Crecimiento anual del repositorio | ~20% (40 CV/año) | — |
| Tokens de IA por búsqueda | ~30.000 entrada / ~2.000 salida | 100.000 entrada |

**Conclusión de dimensionamiento:** la carga transaccional es despreciable. El costo real del sistema está en (a) la latencia del análisis con IA y (b) el proceso de ingesta/indexación de documentos. Por eso la arquitectura no invierte en escalamiento horizontal, sino en **procesamiento asíncrono, indexación previa y control de costo de tokens**.

##### **2.2 Tiempos esperados**

| Escenario | Objetivo (p95) | Máximo aceptable |
|---|---|---|
| Carga inicial de la aplicación web | ≤ 2 s | 4 s |
| Navegación entre pantallas / consulta de historial | ≤ 1 s | 2 s |
| Guardado de una solicitud o borrador | ≤ 1 s | 2 s |
| **Ejecución de una búsqueda completa (Top 5 con explicación)** | **≤ 60 s** | **120 s** (HU-18) |
| Consulta del detalle de un candidato ya analizado | ≤ 1 s | 2 s |
| Exportación de la preselección | ≤ 5 s | 10 s |
| Ingesta e indexación inicial de 200 CV | ≤ 30 min (proceso en background) | 60 min |
| Sincronización incremental (delta) con OneDrive | ≤ 3 min | 10 min |

Durante la ejecución de una búsqueda, la interfaz muestra progreso e hitos del proceso (HU-22), de modo que una espera de hasta dos minutos sea tolerable para el usuario.

##### **2.3 Requisitos no funcionales**

###### **Rendimiento y eficiencia**
| ID | Requisito |
|---|---|
| RNF01 | Toda búsqueda debe entregar el Top 5 de candidatos en un tiempo máximo de 2 minutos, con objetivo de 60 s en el percentil 95. |
| RNF02 | El análisis no debe enviar la totalidad del repositorio al servicio de IA en cada búsqueda: se debe preseleccionar por recuperación (búsqueda híbrida) un subconjunto de candidatos y solo sobre él ejecutar el razonamiento del LLM. |
| RNF03 | El contenido de las hojas de vida debe extraerse e indexarse una sola vez por versión de documento, y reutilizarse en todas las búsquedas posteriores. |
| RNF04 | Las operaciones de larga duración (ingesta, indexación, búsqueda) deben ejecutarse de forma asíncrona sin bloquear la interfaz. |

###### **Escalabilidad**
| ID | Requisito |
|---|---|
| RNF05 | El sistema debe soportar un crecimiento hasta 1.000 hojas de vida sin cambios de arquitectura, únicamente con ajuste de recursos. |
| RNF06 | Los componentes de procesamiento (*workers*) deben poder escalarse por número de instancias de forma independiente de la API web. |

###### **Seguridad**
| ID | Requisito |
|---|---|
| RNF07 | La autenticación debe realizarse contra el directorio corporativo (Microsoft Entra ID) mediante OAuth 2.0 / OpenID Connect; BeeMatch no almacena contraseñas. |
| RNF08 | El control de acceso debe ser basado en roles (RBAC): Director/Coordinador de Talento Humano (usuario) y Administrador. Un usuario no administrador no puede gestionar usuarios ni parámetros del sistema. |
| RNF09 | Todo el tráfico debe viajar cifrado con TLS 1.2 o superior; los datos en reposo deben estar cifrados a nivel de disco/servicio gestionado. |
| RNF10 | Las credenciales de OneDrive y las claves del servicio de IA deben almacenarse en un gestor de secretos, nunca en el código ni en el repositorio Git. |
| RNF11 | El acceso a OneDrive debe otorgarse con el **mínimo privilegio**: solo lectura y limitado a la carpeta de hojas de vida. |
| RNF12 | La sesión debe expirar por inactividad a los 30 minutos y permitir cierre de sesión explícito (HU-02). |

###### **Privacidad y cumplimiento**
| ID | Requisito |
|---|---|
| RNF13 | El tratamiento de datos personales de candidatos debe cumplir la Ley 1581 de 2012 y el Decreto 1074 de 2015 (Colombia): finalidad determinada, acceso restringido y trazabilidad. |
| RNF14 | No se debe crear una copia completa de los archivos originales fuera de OneDrive; BeeMatch almacena únicamente el texto extraído, los metadatos derivados y la referencia (ruta/URL) al documento fuente (RF01). |
| RNF15 | Los datos enviados al servicio de IA deben limitarse a lo estrictamente necesario para el análisis, y el proveedor debe operar bajo condiciones de no entrenamiento con los datos enviados. |
| RNF16 | Debe existir un mecanismo para eliminar del índice un candidato a solicitud (derecho de supresión). |

###### **Confiabilidad y disponibilidad**
| ID | Requisito |
|---|---|
| RNF17 | Disponibilidad objetivo del 99% en horario laboral (L–V, 7:00–19:00 COT). No se requiere alta disponibilidad 24/7. |
| RNF18 | Ante indisponibilidad de OneDrive o del servicio de IA, el sistema debe informar el error de forma comprensible y permitir reintentar, sin perder la solicitud registrada (HU-26). |
| RNF19 | Los documentos que no puedan procesarse (corruptos, protegidos, escaneados sin texto) deben registrarse y reportarse al usuario, sin abortar el proceso completo. |
| RNF20 | La base de datos debe tener respaldo diario con retención mínima de 7 días. |

###### **Usabilidad y accesibilidad**
| ID | Requisito |
|---|---|
| RNF21 | La aplicación debe estar íntegramente en español, con terminología del negocio de Bee. |
| RNF22 | Un usuario nuevo debe poder ejecutar su primera búsqueda sin capacitación previa, en menos de 5 minutos, guiado por la propia interfaz. |
| RNF23 | La interfaz debe cumplir WCAG 2.1 nivel AA: contraste mínimo 4.5:1, navegación por teclado, etiquetas en formularios y textos alternativos. |
| RNF24 | La interfaz debe ser responsive para resoluciones de 1280 px en adelante (uso principal en escritorio). |
| RNF25 | Toda operación de más de 3 segundos debe mostrar retroalimentación de progreso (HU-22). |

###### **Transparencia y calidad del resultado de IA**
| ID | Requisito |
|---|---|
| RNF26 | Toda recomendación debe ser **explicable**: el sistema debe mostrar qué requisitos se encontraron y con qué evidencia del CV (HU-19). |
| RNF27 | El sistema debe distinguir entre "requisito no evidenciado en la hoja de vida" y "el candidato no posee la habilidad", y nunca afirmar lo segundo (HU-19-CP2). |
| RNF28 | El sistema no debe generar información que no esté soportada por el contenido del CV; toda afirmación debe poder rastrearse a un fragmento del documento fuente. |
| RNF29 | El motor de afinidad no debe usar como criterio variables sensibles (edad, género, nacionalidad, foto, estado civil) para evitar sesgo en la recomendación. |
| RNF30 | BeeMatch es una herramienta de apoyo: la decisión final es del reclutador. El sistema no descarta candidatos automáticamente ni bloquea su consulta. |

###### **Mantenibilidad y operación**
| ID | Requisito |
|---|---|
| RNF31 | El código debe versionarse en Git con ramas por historia de usuario y revisión por *pull request*. |
| RNF32 | El sistema debe registrar en bitácora las acciones relevantes (inicio de sesión, búsqueda ejecutada, preselección, exportación, cambios de configuración) con usuario, fecha y hora (HU-06). |
| RNF33 | El proveedor de IA y los parámetros del motor de recomendación deben ser configurables sin recompilar la aplicación (HU-07). |
| RNF34 | Debe existir *logging* estructurado y métricas básicas de latencia, errores y consumo de tokens. |
| RNF35 | Cobertura de pruebas automatizadas mínima del 60% en la lógica de dominio y del motor de matching. |

**RNF prioritarios para el diseño arquitectónico:** RNF01/RNF02 (latencia y costo del análisis), RNF07/RNF11/RNF14 (seguridad y no duplicación de datos personales) y RNF26/RNF27/RNF28 (explicabilidad y ausencia de alucinaciones). Las decisiones de la sección 6 se justifican contra estos.

#### **3. Modelado del dominio**

##### **3.1 Entidades principales**

| # | Entidad | Descripción | Atributos clave |
|---|---|---|---|
| 1 | **Usuario** | Persona del área de Talento Humano autenticada contra el directorio corporativo. | id, nombre, correo corporativo, id_entra, rol, estado, último_acceso |
| 2 | **Rol** | Conjunto de permisos. Valores: `COORDINADOR`, `DIRECTOR`, `ADMINISTRADOR`. | id, nombre, permisos |
| 3 | **Cliente** | Empresa cliente de Bee que solicita el recurso (ej. Bancolombia). | id, nombre, sector |
| 4 | **Proyecto** | Iniciativa del cliente para la cual se requiere el perfil (ej. Proyecto Atlas). | id, nombre, cliente_id |
| 5 | **Solicitud** | Necesidad de staffing registrada por el usuario. Es el agregado central del dominio. | id, descripcion_libre, rol_buscado, años_experiencia_min, idiomas, estado (`BORRADOR`, `EN_ANALISIS`, `PROCESADA`, `ERROR`), cliente_id, proyecto_id, usuario_id, fecha_creacion |
| 6 | **Criterio** | Requisito estructurado asociado a una solicitud. | id, solicitud_id, tipo (`TECNOLOGIA`, `FRAMEWORK`, `DOMINIO`, `CERTIFICACION`, `IDIOMA`), valor, obligatorio (sí/no), peso |
| 7 | **HojaDeVida** | Documento del repositorio de OneDrive. No se copia el archivo: se referencia. | id, id_onedrive, nombre_archivo, ruta, url_web, formato (PDF/DOCX), hash_contenido, fecha_modificacion, estado_procesamiento (`PENDIENTE`, `INDEXADA`, `NO_PROCESABLE`), motivo_error |
| 8 | **Candidato** | Persona identificada a partir de una hoja de vida; consolida el perfil estructurado extraído. | id, hoja_de_vida_id, nombre, rol_principal, años_experiencia_total, resumen |
| 9 | **Habilidad** | Tecnología, framework, dominio o certificación normalizada, extraída del CV. | id, nombre, categoría, alias |
| 10 | **CandidatoHabilidad** | Relación candidato–habilidad con la evidencia que la sustenta. | candidato_id, habilidad_id, años_experiencia, evidencia_texto, fragmento_id |
| 11 | **FragmentoCV** | Porción de texto del CV con su representación vectorial (*embedding*); unidad de recuperación. | id, hoja_de_vida_id, orden, texto, pagina, embedding (vector) |
| 12 | **Busqueda** (Ejecución) | Ejecución concreta del análisis para una solicitud. Una solicitud puede tener varias. | id, solicitud_id, fecha, duracion_ms, cv_analizados, cv_no_procesables, modelo_ia, version_parametros, estado |
| 13 | **Recomendacion** | Resultado por candidato dentro de una búsqueda. | id, busqueda_id, candidato_id, puntaje_afinidad, posicion, nivel (`ALTA`, `MEDIA`, `BAJA`), preseleccionado |
| 14 | **Coincidencia** | Desglose explicable de la recomendación: requisito por requisito. | id, recomendacion_id, criterio_id, estado (`ENCONTRADO`, `PARCIAL`, `NO_EVIDENCIADO`), evidencia_texto, fragmento_id |
| 15 | **Preseleccion** | Conjunto de candidatos marcados por el reclutador para enviar al cliente. | id, busqueda_id, usuario_id, fecha, formato_exportacion |
| 16 | **ParametroRecomendacion** | Configuración del motor: pesos, umbrales, tamaño del Top-N, modelo de IA. | id, clave, valor, actualizado_por, fecha |
| 17 | **RegistroBitacora** | Traza de auditoría de acciones relevantes. | id, usuario_id, accion, entidad, entidad_id, fecha, detalle |

##### **3.2 Reglas de dominio**

- **RD1.** Una `Solicitud` en estado `BORRADOR` puede editarse libremente; una `PROCESADA` conserva sus criterios históricos y una edición genera una **nueva** `Busqueda` (HU-15), preservando la trazabilidad.
- **RD2.** Una `Busqueda` produce como máximo N `Recomendacion` (N configurable, por defecto 5) ordenadas por `puntaje_afinidad` descendente.
- **RD3.** Toda `Coincidencia` con estado `ENCONTRADO` o `PARCIAL` debe apuntar a un `FragmentoCV` como evidencia (RNF28).
- **RD4.** El estado `NO_EVIDENCIADO` significa ausencia de evidencia en el documento, **nunca** ausencia de la habilidad en la persona (RNF27).
- **RD5.** Una `HojaDeVida` se reindexa solo si cambia su `hash_contenido` o su `fecha_modificacion` en OneDrive.
- **RD6.** El puntaje de afinidad es un valor entre 0 y 100 y es reproducible dentro de una misma `version_parametros` y modelo de IA.

##### **3.3 Diagrama entidad–relación**

```mermaid
erDiagram
    ROL ||--o{ USUARIO : "define"
    USUARIO ||--o{ SOLICITUD : "registra"
    USUARIO ||--o{ PRESELECCION : "realiza"
    USUARIO ||--o{ REGISTRO_BITACORA : "genera"

    CLIENTE ||--o{ PROYECTO : "tiene"
    CLIENTE ||--o{ SOLICITUD : "origina"
    PROYECTO ||--o{ SOLICITUD : "contextualiza"

    SOLICITUD ||--o{ CRITERIO : "detalla"
    SOLICITUD ||--o{ BUSQUEDA : "ejecuta"

    BUSQUEDA ||--o{ RECOMENDACION : "produce"
    BUSQUEDA ||--o| PRESELECCION : "deriva"

    RECOMENDACION }o--|| CANDIDATO : "califica"
    RECOMENDACION ||--o{ COINCIDENCIA : "explica"
    COINCIDENCIA }o--|| CRITERIO : "evalua"
    COINCIDENCIA }o--o| FRAGMENTO_CV : "evidencia"

    HOJA_DE_VIDA ||--|| CANDIDATO : "describe"
    HOJA_DE_VIDA ||--o{ FRAGMENTO_CV : "se divide en"

    CANDIDATO ||--o{ CANDIDATO_HABILIDAD : "posee"
    HABILIDAD ||--o{ CANDIDATO_HABILIDAD : "referencia"

    PRESELECCION ||--o{ RECOMENDACION : "incluye"

    USUARIO {
        uuid id PK
        string nombre
        string correo
        string id_entra
        uuid rol_id FK
        bool activo
    }
    SOLICITUD {
        uuid id PK
        text descripcion_libre
        string rol_buscado
        int experiencia_min
        string estado
        uuid cliente_id FK
        uuid proyecto_id FK
        uuid usuario_id FK
        datetime fecha_creacion
    }
    CRITERIO {
        uuid id PK
        uuid solicitud_id FK
        string tipo
        string valor
        bool obligatorio
        float peso
    }
    HOJA_DE_VIDA {
        uuid id PK
        string id_onedrive
        string nombre_archivo
        string ruta
        string url_web
        string formato
        string hash_contenido
        string estado_procesamiento
    }
    CANDIDATO {
        uuid id PK
        uuid hoja_de_vida_id FK
        string nombre
        string rol_principal
        int anios_experiencia
        text resumen
    }
    FRAGMENTO_CV {
        uuid id PK
        uuid hoja_de_vida_id FK
        int orden
        text texto
        vector embedding
    }
    BUSQUEDA {
        uuid id PK
        uuid solicitud_id FK
        datetime fecha
        int duracion_ms
        int cv_analizados
        int cv_no_procesables
        string modelo_ia
    }
    RECOMENDACION {
        uuid id PK
        uuid busqueda_id FK
        uuid candidato_id FK
        float puntaje_afinidad
        int posicion
        bool preseleccionado
    }
    COINCIDENCIA {
        uuid id PK
        uuid recomendacion_id FK
        uuid criterio_id FK
        string estado
        text evidencia_texto
    }
```

##### **3.4 Contextos acotados**

El dominio se organiza en cuatro contextos que también guían la modularización del código:

```mermaid
flowchart LR
    subgraph C1["Identidad y Acceso"]
        A1[Usuario]
        A2[Rol]
        A3[Bitácora]
    end
    subgraph C2["Repositorio de Talento"]
        B1[HojaDeVida]
        B2[Candidato]
        B3[Habilidad]
        B4[FragmentoCV]
    end
    subgraph C3["Demanda de Staffing"]
        D1[Solicitud]
        D2[Criterio]
        D3[Cliente]
        D4[Proyecto]
    end
    subgraph C4["Matching y Recomendación"]
        E1[Busqueda]
        E2[Recomendacion]
        E3[Coincidencia]
        E4[Preseleccion]
    end

    C3 -->|perfil requerido| C4
    C2 -->|perfiles indexados| C4
    C1 -->|autoriza| C3
    C1 -->|autoriza| C4
```

#### **4. Descripción de los componentes**

BeeMatch se implementa como un **monolito modular** (una sola aplicación backend organizada en módulos con fronteras claras) acompañado de **workers asíncronos** para el trabajo pesado. A continuación se describen los componentes y su tecnología.

##### **4.1 Capa de presentación**

| # | Componente | Función | Tecnología |
|---|---|---|---|
| C1 | **Aplicación Web (SPA)** | Interfaz de usuario: login, dashboard, nueva búsqueda, resultados, detalle de candidato, historial y administración. Consume la API REST y refleja el progreso de las búsquedas. | React 18 + TypeScript, Vite, TailwindCSS, React Router, TanStack Query |
| C2 | **Cliente de autenticación** | Inicia el flujo OIDC contra Microsoft Entra ID, gestiona el token y lo adjunta a cada petición. | MSAL.js (`@azure/msal-react`) |
| C3 | **Módulo de exportación en cliente** | Genera la vista imprimible de la preselección y dispara la descarga del archivo generado por el backend. | React + `file-saver` |

##### **4.2 Capa de aplicación (Backend)**

| # | Componente | Función | Tecnología |
|---|---|---|---|
| C4 | **API REST (BFF)** | Punto único de entrada. Expone los recursos de solicitudes, búsquedas, candidatos, historial, preselección, usuarios y parámetros. Valida entradas, aplica autorización y orquesta los servicios de dominio. | Python 3.12 + FastAPI, Pydantic v2, Uvicorn |
| C5 | **Módulo de Identidad y Autorización** | Valida el token JWT emitido por Entra ID, resuelve el usuario local y aplica RBAC por endpoint. Aprovisiona el usuario en el primer ingreso. | FastAPI dependencies, `python-jose`, Microsoft Entra ID (OIDC) |
| C6 | **Módulo de Solicitudes** | Crea, edita, guarda como borrador, duplica y valida solicitudes; asocia cliente y proyecto; mantiene el historial. | FastAPI + SQLAlchemy 2.0 |
| C7 | **Servicio de Sincronización con OneDrive** | Recorre la carpeta de hojas de vida usando *delta queries*, detecta altas/cambios/bajas y encola los documentos nuevos o modificados. Acceso de **solo lectura**. | Microsoft Graph API, MSAL for Python, `httpx` |
| C8 | **Servicio de Extracción de Documentos** | Descarga temporalmente el archivo en memoria, extrae texto y estructura por secciones. Marca como no procesable lo que falle y registra el motivo. | `pypdf` / `pdfplumber` (PDF), `python-docx` (DOCX), `pytesseract` como respaldo OCR para PDF escaneados |
| C9 | **Servicio de Indexación** | Normaliza el texto, lo divide en fragmentos con solapamiento, genera *embeddings* y los persiste junto con los metadatos del candidato. | LangChain (text splitters), API de *embeddings* del proveedor de IA, pgvector |
| C10 | **Motor de Matching** | Corazón del sistema. Ejecuta la estrategia en tres etapas: (1) *recuperación híbrida* — búsqueda léxica BM25 + búsqueda vectorial por similitud del coseno sobre los fragmentos; (2) *filtrado duro* por criterios obligatorios; (3) *re-ranking y explicación* con el LLM sobre los ~20 mejores candidatos. Calcula el puntaje de afinidad 0–100 y arma el Top 5. | Python, PostgreSQL `tsvector` + pgvector, RRF (Reciprocal Rank Fusion), prompts estructurados con salida JSON validada |
| C11 | **Adaptador del Servicio de IA** | Aísla al resto del sistema del proveedor de LLM: construye los *prompts*, controla tokens, aplica reintentos con *backoff*, valida el JSON de respuesta y permite cambiar de modelo por configuración. | API de Anthropic Claude (alternativa: Azure OpenAI), Instructor/Pydantic para salida estructurada |
| C12 | **Servicio de Exportación** | Genera el archivo de preselección (PDF y XLSX) con los candidatos marcados, su afinidad y el resumen de coincidencias. | `WeasyPrint` (PDF), `openpyxl` (XLSX) |
| C13 | **Servicio de Bitácora y Auditoría** | Registra de forma transversal las acciones relevantes y expone su consulta al administrador. | SQLAlchemy event listeners, middleware de FastAPI |
| C14 | **Módulo de Configuración** | Gestiona los parámetros del motor de recomendación (pesos por tipo de criterio, umbrales de nivel de afinidad, tamaño del Top-N, modelo de IA). | Tabla de parámetros + caché en memoria |

##### **4.3 Procesamiento asíncrono**

| # | Componente | Función | Tecnología |
|---|---|---|---|
| C15 | **Cola de Trabajos** | Desacopla las operaciones largas de la petición HTTP y permite consultar su progreso. | Redis + RQ (alternativa: Celery) |
| C16 | **Worker de Ingesta** | Consume la cola de documentos pendientes y ejecuta C8 → C9 por cada hoja de vida. Escalable por número de instancias. | Python worker (RQ) |
| C17 | **Worker de Búsqueda** | Ejecuta la búsqueda invocando a C10, publica el progreso (documentos analizados, etapa actual) y persiste la `Busqueda` con sus recomendaciones. | Python worker (RQ) |
| C18 | **Planificador** | Dispara la sincronización incremental con OneDrive en un horario definido (por ejemplo, cada 6 horas y bajo demanda desde la interfaz). | `APScheduler` / cron del proveedor |

##### **4.4 Capa de datos**

| # | Componente | Función | Tecnología |
|---|---|---|---|
| C19 | **Base de Datos Relacional** | Persiste usuarios, solicitudes, criterios, candidatos, habilidades, búsquedas, recomendaciones, coincidencias, preselecciones, parámetros y bitácora. | PostgreSQL 16 |
| C20 | **Índice Vectorial** | Almacena los *embeddings* de los fragmentos y resuelve la búsqueda por similitud. Vive dentro de la misma base de datos. | Extensión **pgvector** (índice HNSW) |
| C21 | **Índice Léxico** | Búsqueda por palabra clave sobre el texto de los fragmentos, complementaria a la vectorial. | `tsvector` + GIN de PostgreSQL |
| C22 | **Caché** | Sesiones de trabajo, progreso de búsquedas y caché de *embeddings* de consultas repetidas. | Redis |
| C23 | **Gestor de Secretos** | Custodia las credenciales de Graph API y las claves del servicio de IA. | Variables de entorno cifradas del proveedor / Azure Key Vault |

##### **4.5 Sistemas externos**

| # | Sistema | Rol | Interfaz |
|---|---|---|---|
| E1 | **Microsoft OneDrive / SharePoint** | Repositorio corporativo con las ~200 hojas de vida. Fuente única de verdad de los documentos. | Microsoft Graph API (REST, solo lectura) |
| E2 | **Microsoft Entra ID** | Proveedor de identidad corporativo. | OAuth 2.0 / OIDC |
| E3 | **Servicio de IA (LLM + Embeddings)** | Genera los *embeddings* y produce el razonamiento explicable de coincidencias. | API REST HTTPS |

##### **4.6 Infraestructura y soporte**

| # | Componente | Función | Tecnología |
|---|---|---|---|
| C24 | **Contenedores** | Empaquetado reproducible de API y workers. | Docker, docker-compose (desarrollo) |
| C25 | **CI/CD** | Ejecución de pruebas, linting y despliegue automático por rama. | GitHub Actions |
| C26 | **Hosting** | Despliegue del frontend y del backend. | Frontend en Vercel/Azure Static Web Apps; backend y workers en Azure Container Apps o Render; PostgreSQL gestionado |
| C27 | **Observabilidad** | Logs estructurados, métricas de latencia, errores y consumo de tokens. | `structlog`, Sentry, métricas del proveedor |

---

#### **5. Diagrama de componentes del sistema**

##### **5.1 Vista general de la arquitectura**

```mermaid
flowchart TB
    subgraph USR["Usuarios"]
        U1["Director / Coordinador<br/>de Talento Humano"]
        U2["Administrador"]
    end

    subgraph FE["Capa de Presentación"]
        C1["C1 · SPA React + TypeScript"]
        C2["C2 · Cliente OIDC (MSAL.js)"]
    end

    subgraph BE["Backend · Monolito modular (FastAPI)"]
        C4["C4 · API REST / BFF"]
        C5["C5 · Identidad y Autorización"]
        C6["C6 · Módulo de Solicitudes"]
        C10["C10 · Motor de Matching"]
        C11["C11 · Adaptador Servicio de IA"]
        C12["C12 · Exportación PDF/XLSX"]
        C13["C13 · Bitácora y Auditoría"]
        C14["C14 · Configuración"]
    end

    subgraph ASY["Procesamiento asíncrono"]
        C15["C15 · Cola Redis + RQ"]
        C16["C16 · Worker de Ingesta"]
        C17["C17 · Worker de Búsqueda"]
        C18["C18 · Planificador"]
        C7["C7 · Sincronización OneDrive"]
        C8["C8 · Extracción PDF/DOCX"]
        C9["C9 · Indexación + Embeddings"]
    end

    subgraph DATA["Capa de Datos"]
        C19[("C19 · PostgreSQL 16")]
        C20[("C20 · pgvector (HNSW)")]
        C21[("C21 · Índice léxico tsvector")]
        C22[("C22 · Redis caché")]
        C23["C23 · Gestor de Secretos"]
    end

    subgraph EXT["Sistemas Externos"]
        E1["E1 · OneDrive / SharePoint<br/>~200 hojas de vida"]
        E2["E2 · Microsoft Entra ID"]
        E3["E3 · Servicio de IA<br/>LLM + Embeddings"]
    end

    U1 --> C1
    U2 --> C1
    C1 <--> C2
    C2 <-->|OIDC| E2
    C1 -->|HTTPS / REST + JWT| C4

    C4 --> C5
    C4 --> C6
    C4 --> C12
    C4 --> C13
    C4 --> C14
    C5 -->|valida JWT| E2
    C4 -->|encola búsqueda| C15
    C15 --> C17
    C15 --> C16
    C18 --> C7
    C7 -->|Graph API · solo lectura| E1
    C7 -->|encola documentos| C15
    C16 --> C8
    C8 --> C9
    C9 -->|embeddings| C11
    C17 --> C10
    C10 --> C21
    C10 --> C20
    C10 -->|re-rank + explicación| C11
    C11 -->|HTTPS| E3

    C6 --> C19
    C9 --> C19
    C9 --> C20
    C10 --> C19
    C13 --> C19
    C14 --> C19
    C4 --> C22
    C17 -->|progreso| C22
    C11 -.->|claves| C23
    C7 -.->|credenciales| C23

    C19 -.-> C20
    C19 -.-> C21
```

##### **5.2 Flujo de ingesta e indexación (asíncrono, previo a la búsqueda)**

```mermaid
sequenceDiagram
    participant P as C18 Planificador
    participant S as C7 Sincronización
    participant OD as E1 OneDrive
    participant Q as C15 Cola
    participant W as C16 Worker Ingesta
    participant EX as C8 Extracción
    participant IX as C9 Indexación
    participant IA as E3 Servicio IA
    participant DB as C19/C20 PostgreSQL

    P->>S: Disparar sincronización
    S->>OD: Delta query de la carpeta de CV
    OD-->>S: Documentos nuevos / modificados
    S->>DB: Registrar HojaDeVida (ruta, hash, estado PENDIENTE)
    S->>Q: Encolar documentos
    loop Por cada documento
        Q->>W: Entregar tarea
        W->>OD: Descargar contenido (solo lectura)
        W->>EX: Extraer texto (PDF / DOCX)
        alt Extracción exitosa
            EX-->>IX: Texto estructurado
            IX->>IA: Generar embeddings de fragmentos
            IA-->>IX: Vectores
            IX->>DB: Guardar Candidato, Habilidades y FragmentoCV
            IX->>DB: Estado INDEXADA
        else Documento no procesable
            EX->>DB: Estado NO_PROCESABLE + motivo
        end
    end
```

##### **5.3 Flujo de búsqueda (camino crítico, HU-08 → HU-25)**

```mermaid
sequenceDiagram
    actor R as Reclutador
    participant FE as C1 SPA
    participant API as C4 API REST
    participant Q as C15 Cola
    participant WB as C17 Worker Búsqueda
    participant M as C10 Motor de Matching
    participant DB as C19/C20/C21
    participant IA as E3 Servicio IA

    R->>FE: Describe el perfil (lenguaje natural + criterios)
    FE->>API: POST /solicitudes
    API->>DB: Guardar Solicitud + Criterios
    API->>Q: Encolar Busqueda
    API-->>FE: 202 Accepted + id de búsqueda
    FE->>API: Consultar progreso (polling)

    Q->>WB: Entregar búsqueda
    WB->>M: Ejecutar matching
    M->>IA: Embedding de la consulta
    M->>DB: Búsqueda vectorial (pgvector) + léxica (tsvector)
    DB-->>M: ~20 candidatos preseleccionados (fusión RRF)
    M->>M: Filtrado duro por criterios obligatorios
    M->>IA: Re-ranking + explicación sobre los 20 finalistas
    IA-->>M: Puntajes, coincidencias y requisitos no evidenciados (JSON)
    M->>DB: Guardar Busqueda, Recomendaciones y Coincidencias
    WB-->>API: Búsqueda PROCESADA

    API-->>FE: Top 5 con afinidad y explicación
    R->>FE: Revisa detalle, marca preseleccionados
    FE->>API: POST /preselecciones → exportar PDF/XLSX
```

##### **5.4 Vista de despliegue**

```mermaid
flowchart LR
    subgraph Cliente["Equipo del usuario"]
        NAV["Navegador · SPA React"]
    end
    subgraph Nube["Nube (Azure / equivalente)"]
        CDN["Static Hosting / CDN<br/>Frontend"]
        APIC["Container: API FastAPI<br/>1–2 instancias"]
        WRK["Container: Workers RQ<br/>1–3 instancias"]
        PG[("PostgreSQL gestionado<br/>+ pgvector")]
        RD[("Redis gestionado")]
        KV["Key Vault"]
    end
    subgraph M365["Microsoft 365 de Bee"]
        ONE["OneDrive / SharePoint"]
        ENT["Entra ID"]
    end
    subgraph IAP["Proveedor de IA"]
        LLM["API LLM + Embeddings"]
    end

    NAV --> CDN
    NAV -->|HTTPS| APIC
    NAV -->|OIDC| ENT
    APIC --> PG
    APIC --> RD
    WRK --> PG
    WRK --> RD
    WRK -->|Graph API| ONE
    WRK -->|HTTPS| LLM
    APIC -.-> KV
    WRK -.-> KV
```

#### **6. Justificación del diseño**

Cada decisión se justifica contra el tipo de aplicación (herramienta interna, de bajo tráfico y alta exigencia de calidad del resultado) y contra los RNF prioritarios.

##### **6.1 Monolito modular en lugar de microservicios**
**Decisión:** un solo backend organizado en módulos, más workers separados.
**Por qué:** el sistema tendrá menos de 10 usuarios concurrentes y menos de 0.05 req/s. Una arquitectura de microservicios introduciría latencia de red, complejidad de despliegue y necesidad de observabilidad distribuida sin ningún beneficio de escala, con un equipo de 5 personas y un semestre de tiempo (R1). La modularización por contextos acotados (sección 3.4) mantiene abierta la puerta a extraer un servicio si algún módulo lo justificara después.
**Alternativa descartada:** microservicios por dominio — sobreingeniería para el dimensionamiento real.

##### **6.2 Indexación previa y búsqueda híbrida en lugar de enviar todo al LLM**
**Decisión:** los CV se procesan una sola vez y se indexan; cada búsqueda recupera primero (BM25 + vectorial) y solo razona con el LLM sobre ~20 finalistas.
**Por qué (RNF01, RNF02, RNF03):** enviar 200 hojas de vida completas al LLM en cada búsqueda significaría del orden de 300.000 tokens por consulta, con latencia de varios minutos y un costo por búsqueda que haría inviable el uso diario. Con recuperación previa el costo baja a ~30.000 tokens y la latencia objetivo de 60 s se vuelve alcanzable. Además, indexar una sola vez (RNF03) evita reprocesar documentos que no cambian.
**Por qué híbrida y no solo vectorial:** los perfiles técnicos se buscan por términos exactos ("Spring Boot", "Temenos T24", "ISO 8583") donde la búsqueda léxica es superior, mientras que la vectorial captura equivalencias semánticas ("core bancario" ≈ "sistema central financiero"). La fusión de ambos rankings (RRF) reduce los falsos negativos de cada método por separado.

##### **6.3 pgvector dentro de PostgreSQL en lugar de una base vectorial dedicada**
**Decisión:** el índice vectorial vive como extensión de la misma base relacional.
**Por qué (RNF05, RNF31, RNF35):** con ~2.000 fragmentos y ~15 MB de vectores, una base vectorial dedicada (Pinecone, Weaviate, Qdrant) añadiría un servicio más que operar, otro costo y un problema de consistencia entre dos almacenes. pgvector con índice HNSW resuelve consultas de este tamaño en milisegundos y permite combinar en **una sola consulta SQL** el filtro relacional (años de experiencia, criterios obligatorios) con la similitud vectorial. Escala cómodamente hasta el objetivo de 1.000 CV.

##### **6.4 Procesamiento asíncrono con cola de trabajos**
**Decisión:** ingesta y búsqueda se ejecutan en workers, no dentro de la petición HTTP.
**Por qué (RNF04, RNF25, RNF17):** una búsqueda puede tardar hasta 2 minutos, muy por encima del *timeout* típico de un proxy HTTP. Ejecutarla en un worker permite responder de inmediato con un identificador, publicar el progreso que exige HU-22, sobrevivir a que el usuario recargue la página y reintentar automáticamente ante fallos transitorios del servicio de IA (RNF18). La ingesta inicial de 200 documentos, que toma decenas de minutos, sería directamente imposible de forma síncrona.

##### **6.5 Acceso de solo lectura a OneDrive y no duplicación de archivos**
**Decisión:** BeeMatch lee vía Microsoft Graph con permisos mínimos y persiste únicamente texto extraído, metadatos derivados y la referencia al documento.
**Por qué (RF01, RNF11, RNF14, RNF16):** el requisito explícito del cliente es no duplicar ni migrar información. Mantener OneDrive como fuente única de verdad evita desincronización, reduce la superficie de exposición de datos personales bajo la Ley 1581 de 2012 y hace que el derecho de supresión se resuelva borrando el índice, sin rastros de archivos copiados. El uso de *delta queries* además hace que la sincronización incremental sea barata: solo se reprocesa lo que cambió (RD5).

##### **6.6 Autenticación federada con Microsoft Entra ID**
**Decisión:** SSO corporativo, sin gestión de contraseñas propia.
**Por qué (RNF07, RNF08, RNF12):** Bee ya opera sobre Microsoft 365 — es el mismo directorio que gobierna el acceso a OneDrive. Federar significa que BeeMatch nunca almacena ni valida contraseñas, hereda las políticas de MFA y expiración de la organización, y la desvinculación de un empleado revoca el acceso automáticamente. Implementar autenticación propia sería a la vez más trabajo y menos seguro.

##### **6.7 Adaptador que aísla el servicio de IA**
**Decisión:** todo el contacto con el LLM pasa por un único componente (C11) con salida validada por esquema.
**Por qué (RNF33, RNF28):** desacopla la lógica de negocio del proveedor, de modo que cambiar de modelo sea configuración y no refactorización (HU-07). La validación estricta del JSON de respuesta impide que una respuesta mal formada del modelo rompa la aplicación, y concentra en un solo punto el control de tokens, los reintentos con *backoff* y el registro de consumo (RNF34).

##### **6.8 Explicabilidad como propiedad arquitectónica, no como funcionalidad**
**Decisión:** la entidad `Coincidencia` obliga a que cada requisito evaluado apunte al `FragmentoCV` que lo sustenta, y se distingue `NO_EVIDENCIADO` de "no lo tiene".
**Por qué (RNF26, RNF27, RNF28, RNF30):** es el diferenciador del producto frente a Manatal, iCIMS y Recruit CRM, y es también la salvaguarda contra el mayor riesgo de un sistema de IA aplicado a reclutamiento: afirmar cosas que el documento no dice. Al anclar cada afirmación a un fragmento recuperado, la explicación deja de ser texto generado libremente y pasa a ser una lectura verificable del CV. El caso de prueba HU-19-CP2 —"Inglés B2 no evidenciado" en vez de "no habla inglés"— es exactamente el comportamiento que el modelo de dominio garantiza por construcción. Además, mantener al reclutador como decisor (RNF30) y excluir variables sensibles del scoring (RNF29) reduce el riesgo de sesgo.

##### **6.9 Stack tecnológico**
**Python + FastAPI en el backend:** es el ecosistema con mejor soporte para procesamiento de documentos (`pypdf`, `python-docx`), *embeddings* y orquestación de LLM; FastAPI aporta validación por esquema, asincronía nativa y documentación OpenAPI automática que facilita el trabajo paralelo con el frontend.
**React + TypeScript en el frontend:** ecosistema maduro, tipado que reduce errores de integración con la API, y correspondencia directa con los mockups ya validados en el prototipo de Figma.
**PostgreSQL:** una sola tecnología de datos cubre lo relacional, lo vectorial y lo léxico, lo que simplifica respaldos (RNF20), despliegue y curva de aprendizaje del equipo.

##### **6.10 Riesgos arquitectónicos y mitigación**

| Riesgo | Impacto | Mitigación arquitectónica |
|---|---|---|
| CV escaneados sin texto seleccionable | Candidatos invisibles para el motor | OCR de respaldo en C8; reporte explícito de documentos no procesables (RNF19, HU-17) |
| Indisponibilidad o límite de cuota del servicio de IA | Búsquedas fallidas | Reintentos con *backoff* en C11, cola persistente, mensaje claro al usuario (HU-26, RNF18) |
| Costo de tokens mayor al previsto | Sobrecosto operativo | Recuperación previa que acota el contexto (RNF02), caché de *embeddings* de consultas, métricas de consumo (RNF34) |
| Baja calidad del ranking en perfiles muy específicos | Pérdida de confianza del reclutador | Parámetros de recomendación configurables (HU-07), filtros de refinamiento (RF06), explicación visible que permite auditar el resultado |
| Cambio de estructura de carpetas en OneDrive | Ruptura de la sincronización | Identificación de documentos por `id_onedrive` y no por ruta; la ruta es solo un dato de presentación |
| Fuga de datos personales | Incumplimiento legal | Solo lectura, mínimo privilegio, cifrado en tránsito y reposo, secretos gestionados, bitácora de auditoría (RNF09–RNF14, RNF32) |

#### **7. Trazabilidad requisitos ↔ componentes**

| Requisito | Componentes que lo implementan |
|---|---|
| RF01 Sincronización con OneDrive sin duplicar | C7, C18, E1 |
| RF02 Extracción y estructuración automática | C8, C9, C16 |
| RF03 Crear/editar perfil de vacante | C1, C4, C6 |
| RF04 Puntaje de afinidad | C10, C11 |
| RF05 Ranking de candidatos | C10, C17, C19 |
| RF06 Filtrar y refinar resultados | C1, C4, C10, C21 |
| RF07 Detalle y desglose del puntaje | C1, C4, C10 (entidad `Coincidencia`) |
| RF08 Exportar o compartir preselección | C3, C12 |
| RF09 Roles y permisos | C2, C5, E2 |
| RF10 Historial de vacantes y búsquedas | C6, C13, C19 |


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

#### Pruebas del prototipo 

| ID de Caso | Escenario | Pasos de Prueba | Resultado Esperado | Resultado Obtenido | Estatus | Comentarios |
|-------------|-----------|-----------------|--------------------|--------------------|---------|-------------|
| HU-01-CP1 | El usuario inicia sesión con credenciales corporativas válidas.  | 1.  Ir a la pantalla de inicio de sesión. 2. Visualizar/ingresar correo corporativo y contraseña válidos. 3. Hacer clic en **Iniciar sesión**. | El sistema permite el ingreso y muestra la pantalla principal con el nombre y rol del usuario. | Al hacer clic en **Iniciar sesión**, el prototipo dirige al **Dashboard** y muestra el nombre **Dyanna** y el rol **Administrador**. | **Aprobado** | El prototipo simula la autenticación; no realiza validación contra un servicio real. |
| HU-01-CP2 | El usuario intenta iniciar sesión con credenciales incorrectas. | 1.  Ir a la pantalla de inicio de sesión. 2. Visualizar/ingresar correo corporativo y contraseña inválidos. 3. Hacer clic en **Iniciar sesión**. | El sistema debe mostrar **“Usuario o contraseña incorrectos”** y permanecer en la pantalla de inicio de sesión. | El prototipo cuenta con el estado visual de credenciales incorrectas, mostrando el mensaje correspondiente sin indicar cuál dato falló. | **Aprobado** | Se valida el comportamiento visual; la comprobación real de credenciales no está implementada en Figma. |
| HU-02-CP1 | El usuario cierra su sesión desde la aplicación. | 1. Iniciar sesión. 2. Navegar a una pantalla interna. 3. Hacer clic en **Cerrar sesión** en el menú lateral. | El sistema debe finalizar la sesión y redirigir al usuario a la pantalla de inicio de sesión. | Al seleccionar **Cerrar sesión**, el prototipo regresa a la pantalla de Login. | **Aprobado** | Figma representa la navegación de cierre de sesión, pero no administra una sesión real. |
| HU-08-CP1 | El usuario registra una necesidad de staffing mediante lenguaje natural. | 1. Iniciar sesión. 2. Seleccionar **Nueva búsqueda**. 3. Ubicar el campo **Describe lo que estás buscando**. 4. Visualizar/ingresar la descripción del perfil. 5. Hacer clic en **Buscar candidatos con IA**. | El sistema debe permitir describir libremente el perfil requerido y utilizar la descripción como criterio de análisis. | El prototipo presenta el campo de texto libre con contador y permite continuar desde **Buscar candidatos con IA** hacia los resultados. | **Aprobado** | El envío del texto al servicio de IA está simulado en el prototipo. |
| HU-09-CP1 | El usuario complementa la solicitud utilizando criterios estructurados. | 1. Ir a **Nueva búsqueda**. 2. Revisar los campos de detalles de la solicitud. 3. Seleccionar/visualizar rol y experiencia. 4. Agregar/visualizar tecnologías y habilidades. 5. Ejecutar la búsqueda. | El sistema debe permitir complementar la solicitud con criterios específicos y combinarlos en el análisis. | El prototipo muestra campos estructurados para rol, experiencia, tecnologías/habilidades e idiomas, además de valores múltiples como Java, AWS, Django y Python. | **Aprobado** | La combinación real de criterios corresponde a lógica futura del sistema; el prototipo valida su captura y representación. |
| HU-11-CP1 | El usuario consulta y retoma una solicitud guardada como borrador. | 1. Ingresar a **Historial**. 2. Identificar la solicitud **QA Automation**. 3. Verificar su estado. 4. Hacer clic en **Continuar editando**. | Los borradores deben identificarse mediante el estado **Borrador** y permitir al usuario retomarlos posteriormente. | La solicitud **QA Automation** aparece identificada como **Borrador** y la opción **Continuar editando** dirige a la pantalla de **Nueva búsqueda**. | **Aprobado** | Se representa el flujo de recuperación del borrador. La persistencia de datos no se ejecuta realmente en Figma. |
| HU-12-CP1 | El usuario asocia cliente y proyecto a una solicitud de staffing. | 1. Ir a **Nueva búsqueda**. 2. Ubicar el campo **Cliente**. 3. Ubicar el campo **Proyecto**. 4. Ejecutar la búsqueda. 5. Revisar los resultados. | El sistema debe permitir asociar el nombre del cliente y proyecto con los criterios de búsqueda. | El prototipo presenta campos independientes para **Cliente** y **Proyecto** y los resultados muestran la asociación **Bancolombia · Proyecto Atlas**. | **Aprobado** | La selección/autocompletado real de clientes no se implementa en el prototipo. |
| HU-13-CP1 | El usuario consulta el historial de solicitudes realizadas. | 1. Iniciar sesión. 2. Seleccionar **Historial** en el menú lateral. 3. Revisar las solicitudes mostradas. | El historial debe mostrar información que permita identificar fecha, usuario, cliente, perfil solicitado y estado de cada solicitud. | El prototipo muestra perfil, cliente/proyecto, fecha, usuario y estados como **Procesada**, **En análisis** y **Borrador**. | **Aprobado** | Los filtros aparecen representados visualmente; no todos ejecutan filtrado real en el prototipo. |
| HU-13-CP2 | El usuario consulta los resultados de una solicitud procesada anteriormente. | 1. Entrar a **Historial**. 2. Localizar **Backend Java Senior**. 3. Verificar que tenga estado **Procesada**. 4. Hacer clic en **Ver resultados**. | Al consultar una solicitud anterior deben poder visualizarse los candidatos recomendados para dicha solicitud. | El botón **Ver resultados** dirige al listado de candidatos recomendados correspondiente al perfil Backend Java Senior. | **Aprobado** | La navegación permite representar la consulta de una ejecución anterior. |
| HU-14-CP1 | El usuario reutiliza una solicitud anterior mediante la opción Duplicar. | 1. Ingresar a **Historial**. 2. Localizar una solicitud procesada. 3. Hacer clic en **Duplicar**. | El sistema debe crear una nueva solicitud con los criterios de la solicitud original precargados y permitir modificarlos. | Al hacer clic en **Duplicar**, el prototipo dirige a la pantalla **Nueva búsqueda** para representar la reutilización de la solicitud. | **Aprobado parcial** | Figma representa el flujo, pero los criterios no aparecen realmente precargados. Esta parte deberá implementarse en el sistema funcional. |
| HU-15-CP1 | El usuario decide ajustar los criterios después de revisar los resultados. | 1. Ejecutar/abrir una búsqueda procesada. 2. Llegar a **Resultados de búsqueda**. 3. Hacer clic en **Ajustar criterios**. | El sistema debe mostrar nuevamente los criterios utilizados y permitir modificarlos antes de ejecutar un nuevo análisis. | **Ajustar criterios** dirige nuevamente a la pantalla de Nueva búsqueda. |  **Aprobado parcial** | La navegación está implementada, pero Figma no conserva ni precarga automáticamente los criterios anteriores. |
| HU-17-CP1 | El usuario visualiza información sobre las hojas de vida analizadas. | 1. Ejecutar una búsqueda. 2. Acceder a **Resultados de búsqueda**. 3. Revisar el resumen del análisis. | Al finalizar el procesamiento, el sistema debe indicar la cantidad de documentos analizados y los documentos que no pudieron procesarse. | La pantalla de resultados informa que se analizaron 254 hojas de vida antes de generar las recomendaciones. | **Aprobado parcial** | El prototipo representa la cantidad de documentos analizados, pero no muestra actualmente la cantidad de documentos no procesables. |
| HU-18-CP1 | El usuario consulta los candidatos recomendados para una solicitud. | 1. Ir a **Nueva búsqueda**. 2. Ejecutar **Buscar candidatos con IA**. 3. Revisar la pantalla de resultados. | El sistema debe mostrar hasta cinco candidatos ordenados de mayor a menor afinidad e incluir nombre, rol, tecnologías y experiencia. | El prototipo muestra candidatos recomendados con nombre, rol, años de experiencia, tecnologías y porcentaje de afinidad, ordenados de mayor a menor afinidad. | **Aprobado** | El procesamiento mediante IA y el tiempo máximo de 2 minutos no pueden medirse mediante el prototipo de Figma. |
| HU-19-CP1 | El usuario consulta por qué un candidato fue recomendado. | 1. Abrir **Resultados de búsqueda**. 2. Seleccionar **Ver detalle** en Laura Gómez. 3. Revisar **Análisis de BeeMatch**. | El sistema debe explicar en lenguaje natural por qué el candidato coincide con el perfil solicitado e identificar tecnologías, experiencia y requisitos coincidentes. | El detalle muestra los requisitos encontrados, incluyendo Java, Spring Boot, AWS y experiencia en sector bancario, junto con evidencia de experiencia. | **Aprobado** | La explicación es una representación del resultado que generaría el servicio de IA. |
| HU-19-CP2 | El sistema identifica requisitos solicitados que no fueron evidenciados en la hoja de vida. | 1. Abrir el detalle de Laura Gómez. 2. Revisar la sección **Requiere revisión**. | Los requisitos solicitados que no se encuentren en la hoja de vida deben indicarse explícitamente como no evidenciados. | BeeMatch muestra **Inglés B2** dentro de **Requiere** revisión e indica que no se encontró certificación o nivel explícito en la hoja de vida. | **Aprobado** | El prototipo diferencia correctamente una ausencia de evidencia de afirmar que el candidato no posee la habilidad. |
| HU-20-CP1 | El usuario visualiza y compara la afinidad de los candidatos. | 1. Ejecutar una búsqueda. 2. Revisar los candidatos recomendados. 3. Comparar sus porcentajes y etiquetas. | Cada candidato debe mostrar un porcentaje de afinidad y el listado debe estar ordenado de mayor a menor, diferenciando visualmente el nivel de afinidad. | Los candidatos muestran porcentajes como **96%**, **91%** y **87%**, aparecen ordenados de mayor a menor y utilizan la etiqueta visual **Afinidad alta**. | **Aprobado** | La pantalla permite comprender rápidamente la priorización de candidatos. |
| HU-24-CP1 | El usuario identifica candidatos marcados como preseleccionados. | 1. Acceder a **Resultados de búsqueda**. 2. Revisar los candidatos recomendados. 3. Identificar el estado de preselección. 4. Abrir el detalle de un candidato preseleccionado. | Los candidatos seleccionados deben quedar identificados como **Preseleccionados** y conservar dicha condición al consultar posteriormente su detalle. |  Los resultados muestran candidatos con la opción **Preseleccionado** y el detalle de Laura Gómez conserva visualmente ese estado. | **Aprobado parcial** | El prototipo representa la persistencia visual del estado, pero no almacena realmente la selección en una base de datos. |