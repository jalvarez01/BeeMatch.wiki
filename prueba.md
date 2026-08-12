### **Diseño de la Arquitectura — BeeMatch**

Bee Consultoría y Negocios S.A.S. · Proyecto Integrador 2 · Sprint 0

---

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

---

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

**RNF prioritarios para el diseño arquitectónico:** RNF01/RNF02 (latencia y costo del análisis), RNF07/RNF11/RNF14 (seguridad y no duplicación de datos personales) y RNF26/RNF27/RNF28 (explicabilidad y ausencia de alucinaciones). Las decisiones de la sección 5 se justifican contra estos.

---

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

---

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

---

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

---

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
