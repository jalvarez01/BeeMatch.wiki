## **Ceremonias**

### 18/10/2026: Reunión del equipo de desarrollo de BeeMatch

<img width="1200" height="600" alt="WhatsApp Image 2026-10-18 at 11 17 44" src="https://github.com/user-attachments/assets/8f458c40-a74f-45be-83f1-5fa88a77163c" />

_Reunión de seguimiento para el sprint 2._

### 21/10/2026: Reunión con cliente **Bee Consultoría & Negocios**

<img width="1200" height="600" alt="WhatsApp Image 2026-10-21 at 15 33 52" src="https://github.com/user-attachments/assets/e1d0016c-1fec-4290-8262-bc72b724e055" />

_Reunión de seguimiento para el sprint 2._

### 24/10/2026: Reunión del equipo de desarrollo de BeeMatch

<img width="1100" height="600" alt="Screenshot 2026-10-24 at 00 45 37" src="https://github.com/user-attachments/assets/f384a80e-a08b-4a76-9a57-e863c75ac678" />


_Reunión de finalización para el sprint 2._

# **Entregable: Sprint 2**

**Equipo y rol de cada integrante**:

| Integrante | Rol en el proyecto | Historias del Sprint 2 |
|---|---|---|
| Juan José Álvarez Ocampo | Backend Developer | HU-01, HU-02, HU-03 |
| Viviana Arango Tabares | Frontend Developer | HU-04, HU-26 |
| Helen Valentina Sanabria Guevara | UX | HU-10, HU-19 |
| Jose Manuel Barrientos Palacio | Scrum Master | HU-20, HU-23 |
| Jeronimo Rodriguez Restrepo | Tester | HU-21, HU-22 |

## Caso de Negocio

_Segunda versión del Caso de Negocio. En este sprint se desarrollan las secciones 4 y 5._

### **Sección 4: Finanzas**

#### Supuestos y fuentes

Moneda: pesos colombianos (COP). Las cifras marcadas como **Estimación del equipo** son supuestos declarados con su base; no son costos facturados. Los precios y tarifas externos se consultaron el 23/10/2026.

| Id | Supuesto o dato | Valor | Fuente y base |
|---|---|---|---|
| S1 | Tasa de cambio USD a COP | 3.163,76 COP por USD | TRM oficial del 21/10/2026 reportada por [Portafolio](https://www.portafolio.co/economia/finanzas/precio-del-dolar-hoy-en-colombia-la-divisa-inicia-cerca-de-3-160-este-21-de-octubre-504832). |
| S2 | Precio de `gpt-4o-mini` (modelo configurado en `.env.example`, variable `LLM_MODELO`) | 0,15 USD por millón de tokens de entrada y 0,60 USD por millón de salida | [Precios de la API de OpenAI](https://developers.openai.com/api/docs/pricing), nivel Standard. |
| S3 | Precio de `text-embedding-3-small` (variable `EMBEDDING_MODELO`) | 0,02 USD por millón de tokens | La misma página de precios de OpenAI. |
| S4 | Salario mínimo mensual legal vigente 2026 (contraste) | 1.750.905 COP | Decreto 1469 de 2025, según [Consultorsalud](https://consultorsalud.com/aumento-del-salario-minimo-en-colombia-2026/). |
| S5 | Duración transcurrida del proyecto | 16 semanas (1 semestre académico) | Del acuerdo con el cliente (24/07/2026, wiki del Sprint 0) al 11/11/2026. |
| S6 | Tokens de IA por búsqueda | Promedio de 17.455 de entrada y 1.245 de salida | Medición real: tabla `busquedas` de la base de desarrollo, 18 búsquedas completadas con `gpt-4o-mini` (consulta SQL del 23/10/2026). |
| S7 | Costo de la API de Google Drive | 0 x 2mill de llamadas API - 3.00 USD x 1000mill llamadas API | [Límites de uso de la Drive API](https://cloud.google.com/api-gateway/pricing?hl=es-419) |
| S8 | Salario de referencia de un desarrollador junior en Colombia | 2.806.818 COP al mes | [Indeed Colombia, sueldos de desarrollador junior](https://co.indeed.com/career/junior-developer/salaries) |
| S9 | Jornada laboral semanal | 42 horas (182 horas al mes: 42 × 52 ÷ 12) | [Ley 2101 de 2021](https://funcionpublica.gov.co/eva/gestornormativo/norma.php?i=166506) |
| S10 | Tarifa por hora de un integrante | 15.422 COP | 2.806.818 (S8) ÷ 182 (S9). Cálculo del equipo. |
| S11 | Dedicación de cada integrante | 10 horas por semana durante 13 semanas = 130 horas (650 horas el equipo) | Estimación del equipo. |
| S12 | Valor de referencia de un portátil | 4.049.900 COP | [Falabella Colombia](https://www.falabella.com.co/falabella-co/shop/lenovo-ideapad-5): "Portátil IdeaPad Slim 5 Intel Core i5 16GB 512GB". |
| S13 | Hosting de la aplicación (configuración de `docker-compose.yml`) | Ver tabla de infraestructura | Sugerido por el equipo: [Precios de App Platform](https://www.digitalocean.com/pricing/app-platform) y [de bases de datos administradas](https://www.digitalocean.com/pricing/managed-databases) de DigitalOcean. |
| S14 | Dominio `.com.co` | 17,70 USD al año | [Dynadot](https://www.dynadot.com/es/dominio/com.co): 17,70 USD por registro, renovación o transferencia. |
| S15 | Registro de software ante la Dirección Nacional de Derecho de Autor | 0 COP | La [portada de la DNDA](https://www.derechodeautor.gov.co/es) dice que "el registro de obras, fonogramas, actos y contratos en Colombia es gratuito". |
| S16 | Soporte y mantenimiento | 6 horas al mes | Estimación del equipo: Supuesto declarado, sin base externa. |
| S17 | GitHub, Docker Desktop y desplazamientos | 0 COP | Herramientas de código abierto. |

#### Presupuesto Pre-Operación

| RUBROS | UNIDAD | COSTO UNITARIO (COP) | CANTIDAD | SUBTOTAL (COP) |
|---|---|---|---|---|
| **PERSONAL** (5 integrantes: Backend, Frontend, UX, Scrum Master y Tester) | | | | **10.024.300** |
| Horas de desarrollo y gestión (S10, S11) | hora | 15.422 | 650 | 10.024.300 |
| **EQUIPOS** | | | | **1.012.475** |
| Depreciación de 5 portátiles de referencia de 4.049.900 COP al 20% anual, durante 3 meses (S12, S13) | equipo-mes | 67.498,33 | 15 | 1.012.475 |
| **LICENCIAS** | | | | **792** |
| API de OpenAI: cota alta de 417.288 tokens según el panel de uso (dato aportado por el equipo) cobrados todos como salida de `gpt-4o-mini` (S2): 0,2504 USD | USD | 3.163,76 | 0,2504 | 792 |
| Google Cloud, API de Google Drive (S7); GitHub y Docker Desktop (S18) | licencia | 0 | 1 | 0 |
| **ACTIVOS DIGITALES** | | | | **230.480** |
| Ambiente de despliegue para las pruebas de usabilidad, 1 mes (ver "Infraestructura mensual") | mes | 174.481 | 1 | 174.481 |
| Dominio `.com.co`, primer año: 17,70 USD (S15, S1) | año | 55.999 | 1 | 55.999 |
| **TRANSPORTE** (S18) | viaje | 0 | 0 | 0 |
| **REGISTRO DE PROPIEDAD INTELECTUAL** (S16) | trámite | 0 | 1 | 0 |
| **PUBLICIDAD** (BeeMatch es de uso interno exclusivo del área de Talento Humano de Bee, wiki del Sprint 0, sección "Público objetivo") | n/a | 0 | 0 | 0 |
| **TOTAL** | | | | **11.268.047** |

**Referencia de contraste.** Si los 5 integrantes hubieran trabajado a tiempo completo con el salario mínimo (S4) durante los 3 meses (S5), el costo de personal sería de 5 × 3 × 1.750.905 = 26.263.575 COP, frente a los 10.024.300 COP estimados con la dedicación de S11 y la tarifa de S10.

**Cálculo del consumo de OpenAI medido por el sistema.** 314.184 tokens de entrada × 0,15 USD ÷ 1.000.000 = 0,0471 USD; 22.403 tokens de salida × 0,60 USD ÷ 1.000.000 = 0,0134 USD; total 0,0606 USD, es decir, 191,6 COP en las 18 búsquedas registradas. El panel de OpenAI (dato aportado por el equipo) reporta 417.288 tokens en 52 solicitudes: la cota baja es 0,0626 USD (todo como entrada) y la alta 0,2504 USD (todo como salida), que es la que entra al presupuesto. La diferencia entre el panel y el sistema (417.288 − 336.587 = 80.701 tokens) corresponde a solicitudes que el sistema no registra en `busquedas`, como los embeddings.

**Evidencia:**
<img width="1200" height="600" alt="WhatsApp Image 2026-10-23 at 23 46 20" src="https://github.com/user-attachments/assets/6df82740-a334-43fa-9b8d-7620797b20bd" />


#### Presupuesto de la Operación

**Infraestructura mensual.** Los componentes que hay que alojar salen de `docker-compose.yml`: PostgreSQL con pgvector, Redis, API, worker y frontend. La configuración elegida es **Estimación del equipo** sobre los precios de DigitalOcean (S14).

| Componente | Plan elegido | USD al mes | Base |
|---|---|---|---|
| API (FastAPI) | App Platform, contenedor compartido fijo de 1 vCPU y 1 GiB | 10,00 | Precio de la página (S14). |
| Worker de la cola (RQ) | App Platform, contenedor compartido fijo de 1 vCPU y 1 GiB | 10,00 | La página cobra cada componente como un contenedor. |
| Frontend (React) | App Platform, contenedor compartido fijo de 1 vCPU y 512 MiB | 5,00 | Precio de la página (S14). |
| PostgreSQL con pgvector | Base de datos administrada, 1 vCPU y 1 GiB, con 10 GiB de almacenamiento | 15,15 | Precio de la página (S14). |
| Redis | Valkey administrado (compatible con Redis según la página), 1 vCPU, 1 GiB y 10 GiB | 15,00 | Precio de la página (S14). La compatibilidad de RQ con Valkey no se probó. |
| Dominio personalizado y certificado TLS | Incluidos en App Platform ("Bring your custom domain", "Automatic HTTPS") | 0,00 | Página de App Platform (S14). |
| **Total infraestructura** | | **55,15** | ≈ 174.481 COP al mes (× 3.163,76). |

##### Costos Fijos

| Rubro | Valor mensual (COP) | Base |
|---|---|---|
| Infraestructura: contenedores, PostgreSQL y Redis | 174.481 | 55,15 USD × 3.163,76 (S1, S14). |
| Dominio `.com.co` (17,70 USD al año ÷ 12) | 4.667 | S15. |
| Google Cloud: API de Google Drive | 0 | S7. |
| Soporte y mantenimiento: 6 horas al mes × 15.422 | 92.532 | S10, S17 (Estimación del equipo). |
| **Total costos fijos** | **271.680** | |

##### Costos Variables

| Rubro | Valor por unidad o cliente | Cómo se obtuvo |
|---|---|---|
| Búsqueda de candidatos con IA (`gpt-4o-mini`), caso promedio | ≈ 10,6 COP por búsqueda (0,00337 USD) | 17.455 tokens de entrada × 0,15 USD + 1.245 de salida × 0,60 USD, por millón (S6, S2); × 3.163,76 COP (S1). |
| Búsqueda de candidatos con IA, caso máximo observado | ≈ 15,1 COP por búsqueda (0,00479 USD) | 18.742 tokens de entrada y 3.291 de salida (máximos de las 18 búsquedas). |
| Vectorización de las hojas de vida | Entre 5 y 153 COP por los 30 documentos indexados (≤ 5 COP por hoja de vida) | El sistema no registra los tokens de embeddings. Cota con los 80.701 tokens que el panel de OpenAI muestra de más que el sistema (S2, S3): 0,0016 USD (≈ 5 COP) si todos fueran embeddings y 0,0484 USD (≈ 153 COP) si todos fueran salida de chat. |
| Consultas a Google Drive | 0 COP | S7: uso estándar sin costo adicional, por debajo del umbral diario de la fuente. |

**Lo que dicen los datos:** El dimensionamiento de la arquitectura preveía unos 30.000 tokens de entrada por búsqueda (README, sección "Cómo funciona"); la medición real da 17.455 en promedio, cerca del 58% de lo previsto. Con ese consumo, 100 búsquedas cuestan unos 1.065 COP en IA, mientras que los costos fijos son de 271.680 COP al mes: la infraestructura y el soporte pesan más de 99% del costo mensual.

**Tiempo de respuesta medido (RNF01).** En las 18 búsquedas completadas, la duración fue de 3,3 s como mínimo, 17,2 s en promedio, 14,3 s de mediana y 45,5 s como máximo (columna `duracion_ms`). El máximo está por debajo de los 60 s del objetivo y de los 2 minutos del límite de RNF01. Con 18 datos no se calcula el percentil 95 formal; las pruebas se hicieron con 30 hojas de vida, no con las ~200 del repositorio real.

### **Sección 5: Riesgos**

#### Inventario de Riesgos

R1 a R6 provienen de la tabla "6.10 Riesgos arquitectónicos y mitigación" del Sprint 0; R7 a R13 son riesgos que ya ocurrieron o que se verificaron en este sprint.

| Código | Riesgo | Descripción |
|---|---|---|
| R1 | CV escaneados sin texto seleccionable | Candidatos invisibles para el motor (6.10). Evidencia: en la base de desarrollo hay 31 hojas de vida, 30 indexadas y 1 `NO_PROCESABLE`. |
| R2 | Indisponibilidad o límite de cuota del servicio de IA | Búsquedas fallidas (6.10). Evidencia: el 21/10/2026, durante la prueba con Redis, OpenAI rechazó la clave con HTTP 401 y las búsquedas terminaron en error con el mensaje "El proveedor de embeddings rechazó la clave (401)". |
| R3 | Costo de tokens mayor al previsto | Sobrecosto operativo (6.10). Evidencia: costo medido de ≈ 10,6 COP por búsqueda. |
| R4 | Baja calidad del ranking en perfiles muy específicos | Pérdida de confianza del reclutador (6.10). |
| R5 | Cambio de estructura de carpetas en el repositorio | Ruptura de la sincronización (6.10). |
| R6 | Fuga de datos personales | Incumplimiento legal (6.10). Las hojas de vida contienen datos personales y su texto viaja al servicio de IA. |
| R7 | Sin acceso al tenant de Microsoft de Bee | Bee no habilitó el registro de la aplicación para usar su OneDrive, en el Sprint 1 se cambió a Google Drive. |
| R8 | Choques de integración entre ramas | Cinco ramas en paralelo: pueden existir conflictos entre ramas, es necesario realizar revisión antes de merge. |

#### Matriz de Probabilidad e Impacto

| PROBABILIDAD \ IMPACTO | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
|---|---|---|---|---|---|
| **Seguro** | Riesgo Bajo | Riesgo Moderado | Riesgo Alto | Riesgo Extremo | Riesgo Extremo |
| **Muy Probable** | Riesgo Mínimo | Riesgo Bajo | Riesgo Moderado | Riesgo Moderado | Riesgo Extremo |
| **Posible** | Riesgo Mínimo | Riesgo Bajo | Riesgo Moderado | Riesgo Moderado | Riesgo Alto |
| **Poco Probable** | Riesgo Mínimo | Riesgo Bajo | Riesgo Bajo | Riesgo Moderado | Riesgo Alto |
| **Raro** | Riesgo Mínimo | Riesgo Mínimo | Riesgo Bajo | Riesgo Moderado | Riesgo Alto |

_Ubicación de cada riesgo (valoración del equipo, con su justificación):_

| Código | Probabilidad | Impacto | Nivel | Justificación |
|---|---|---|---|---|
| R1 | Poco Probable | Despreciable | Riesgo Mínimo | Ya ocurre con 1 de 31 documentos; el sistema lo cuenta y sigue sin detenerse. |
| R2 | Posible | Crítico | Riesgo Moderado | Ocurrió una vez en este sprint y, mientras pasa, no se puede buscar. |
| R3 | Raro | Marginal | Riesgo Mínimo | El costo medido es de ≈ 10,6 COP por búsqueda. |
| R4 | Posible | Crítico | Riesgo Moderado | Un ranking dudoso quita confianza al reclutador. |
| R5 | Poco Probable | Marginal | Riesgo Bajo | Los documentos se identifican por su id y no por su ruta (6.10). |
| R6 | Poco Probable | Catastrófico | Riesgo Alto | Una fuga tendría consecuencias legales, aunque el acceso es de solo lectura. |
| R7 | Raro | Moderado | Riesgo Bajo | El equipo de Bee siempre tiene acceso al tenant. |
| R8 | Posible | Moderado | Riesgo Moderado | Un buen gitflow evita conflictos. |

#### Matriz RACI

Roles reales de la wiki del Sprint 0 y del Sprint 1. **Dyanna Tabares** es la contraparte de Bee y directora de Talento Humano. El proyecto no definió un rol de Tech Lead, por lo que la matriz no lo incluye. Asignación **propuesta** por el equipo.

R: Responsible, A: Accountable, C: Consulted, I: Informed.

| Actividad de gestión de riesgos | Dyanna Tabares (Product Owner) | Jose (Scrum Master) | Juan José (Backend) | Viviana (Frontend) | Helen (UX) | Jerónimo (Tester) |
|---|---|---|---|---|---|---|
| 1. Identificar riesgos | A | R | C | C | C | C |
| 2. Evaluar probabilidad e impacto | C | A | R | C | C | R |
| 3. Definir estrategias de mitigación | A | C | R | R | R | C |
| 4. Ejecutar las mitigaciones técnicas | I | I | A/R | R | I | R |
| 5. Monitorear los riesgos en cada sprint | I | A/R | C | C | C | C |
| 6. Aceptar o escalar un riesgo | A | R | C | I | I | I |

#### Estrategias de Mitigación

| Código | Estrategia | Responsable | Estado verificado |
|---|---|---|---|
| R1 | OCR de respaldo y reporte explícito de documentos no procesables (6.10). Hoy el sistema cuenta los documentos no procesables en cada análisis y continúa con el resto. | Juan José (Backend) y Jerónimo (Tester) | El conteo está implementado (`cv_no_procesables`). |
| R2 | Reintentos, mensaje claro y solicitud conservada (HU-26); el sistema dice el motivo real cuando reintentar no ayuda. Vigilar el crédito y rotar la clave desde el panel del proveedor. | Juan José (Backend) y Viviana (Frontend) | Implementado y probado (`test_hu26_*`, `test_worker_error_repositorio.py`). |
| R3 | Recuperación previa que acota el contexto (RNF02) y seguimiento de tokens por búsqueda. | Juan José (Backend) | Implementado: cada búsqueda guarda `tokens_entrada` y `tokens_salida`. |
| R4 | Parámetros configurables, umbral mínimo de afinidad de 60%, explicación visible con el fragmento del CV que permite auditar el resultado (HU-19). Validar con usuarios de Bee en las pruebas de usabilidad. | Helen (UX) y Jerónimo (Tester) | Explicación implementada y probada; validación con usuarios: pendiente del Sprint 3. |
| R5 | Identificar los documentos por id y avisar cuando un archivo se movió o eliminó (HU-21). | Juan José (Backend) y Jerónimo (Tester) | Implementado y probado (`test_hu21_disponibilidad_hoja_vida.py`). |
| R6 | Acceso de solo lectura, credenciales cifradas en base de datos, resultados restringidos por rol (HU-04) y bitácora de actividad. Pedir a Bee su política de datos personales. | Juan José (Backend) y Viviana (Frontend) | Implementado y probado en lo técnico. La política y el visto bueno de Bee para usar IA externa aprobado. |
| R7 | Registrar la desviación frente a RNF07 y planear la federación con Entra ID cuando Bee habilite el tenant. | Juan José (Backend) y Dyanna Tabares (Product Owner) | Socilitar acceso controlado al tenant. |
| R8 | Una rama por integrante, pull request por historia, y revisión de la integración completa con la suite de pruebas antes de cada entrega. Ejecutar las pruebas automáticamente en cada pull request. | Jose (Scrum Master) y Jerónimo (Tester) | Se tiene un worflow propio con rama development y rama por integrante. |

### Casos de Prueba

**Cómo leer esta sección.** El resultado de los casos *Automatizada* corresponde a la ejecución de la suite el 23/10/2026: **304 pruebas recopiladas, 301 pasan, 0 fallan y 3 se omiten**. Los casos *Manual* no se han ejecutado todavía en el navegador: su resultado y evidencia están marcados como **[PENDIENTE]**. Las capturas se marcan como **[CAPTURA PENDIENTE]**.

#### **HU-23: Mensaje cuando no se encuentran candidatos afines**

| ID de Caso | Escenario | Pasos de Prueba | Resultado Esperado | Resultado Obtenido | Estatus | Comentarios |
|---|---|---|---|---|---|---|
| HU-23-CP1 | Búsqueda donde ningún candidato pasa el mínimo de afinidad. | 1. Entrar a Nueva búsqueda.<br>2. Escribir un perfil que no exista, por ejemplo "Piloto de aviones comerciales con licencia ATP y 20 años de experiencia".<br>3. Darle a Buscar candidatos con IA. | Sale el mensaje "No se encontraron candidatos afines al perfil solicitado". | Pasan `test_si_ningun_finalista_supera_el_umbral_la_solicitud_queda_sin_coincidencias` y `test_si_no_hay_ni_finalistas_la_solicitud_queda_sin_coincidencias`. En el navegador sale el mensaje. | PASS (Automatizada) / PASS (Manual) | Se probó cuando no queda ningún finalista y cuando hay finalistas pero ninguno pasa el umbral. |
| HU-23-CP2 | El sistema sugiere cambiar los criterios. | 1. Hacer lo mismo del CP1.<br>2. Leer el texto debajo del mensaje.<br>3. Darle a "Ajustar criterios de búsqueda". | Aparece la sugerencia de flexibilizar los criterios y el botón lleva al formulario con los datos de la búsqueda. | En el navegador aparecen la sugerencia y el botón, y el botón abre el formulario con los datos cargados. | PASS (Manual) | Esto es solo de interfaz, por eso no tiene prueba automática. |
| HU-23-CP3 | La solicitud queda en el historial como "Sin coincidencias". | 1. Hacer lo mismo del CP1.<br>2. Entrar a Historial.<br>3. Darle al filtro "Sin coincidencias".<br>4. Entrar a Inicio. | La solicitud aparece como "Sin coincidencias", el filtro la muestra y en Inicio se cuenta. | Pasan `test_el_historial_filtra_por_sin_coincidencias_y_permite_abrir_los_resultados` y `test_el_dashboard_cuenta_las_solicitudes_sin_coincidencias`. En el navegador sale la etiqueta en rojo en el historial y el contador en 1 en Inicio. | PASS (Automatizada) / PASS (Manual) | Se agregó el estado `SIN_COINCIDENCIAS`, porque antes estas búsquedas quedaban como "Procesada". |
| HU-23-CP4 | Una búsqueda normal o un error de la IA no deben salir como "Sin coincidencias". | 1. Buscar un perfil que sí exista, por ejemplo "Desarrollador backend con Java".<br>2. Revisar el estado en el historial. | La búsqueda con candidatos queda como "Procesada" y si falla la IA queda como "Error". | Pasan `test_con_un_solo_candidato_afin_la_solicitud_queda_procesada` y `test_una_falla_del_servicio_de_ia_no_se_registra_como_sin_coincidencias`. En el navegador la búsqueda normal queda como "Procesada". | PASS (Automatizada) / PASS (Manual) | Antes un error de la IA se mostraba como "Sin coincidencias", eso se corrigió. |

#### Trazabilidad de criterios de aceptación

| Criterio de Aceptación | Caso de Prueba | Evidencia |
|---|---|---|
| Si ningún candidato supera el mínimo de afinidad se muestra el mensaje "No se encontraron candidatos afines al perfil solicitado". | HU-23-CP1 | Evidencia CP1 |
| El sistema sugiere ajustar o flexibilizar los criterios de búsqueda. | HU-23-CP2 | Evidencia CP2 |
| La solicitud queda registrada en el historial con estado Sin coincidencias. | HU-23-CP3, HU-23-CP4 | Evidencia CP3 |

#### Evidencias

- **Evidencia CP1 y CP2:** pantalla de resultados con el mensaje, la sugerencia y el botón para ajustar criterios.
  
<img width="1200" height="600" alt="image" src="https://github.com/user-attachments/assets/551c6fb4-affa-4152-ab9b-3887cfa1e6f0" />

- **Evidencia CP3:** historial con el filtro "Sin coincidencias" y contador en Inicio.
 <img width="1200" height="600" alt="image" src="https://github.com/user-attachments/assets/c5d6e83b-a85b-4bf0-98c5-65353610c908" />
  <img width="1200" height="600" alt="image" src="https://github.com/user-attachments/assets/86c9771f-bce3-4ab2-abfa-09f0a400b383" />

#### **HU-20: Visualización del nivel de afinidad del candidato**

| ID de Caso | Escenario | Pasos de Prueba | Resultado Esperado | Resultado Obtenido | Estatus | Comentarios |
|---|---|---|---|---|---|---|
| HU-20-CP1 | Cada candidato muestra su afinidad en porcentaje. | 1. Buscar un perfil que tenga candidatos, por ejemplo "Desarrollador de software con experiencia en bases de datos".<br>2. Revisar la lista de resultados.<br>3. Entrar a "Ver detalle" de un candidato. | Cada candidato tiene su porcentaje entre 0% y 100%, en la lista y en el detalle. | Pasan `test_el_porcentaje_siempre_queda_entre_0_y_100` y `test_la_api_entrega_cada_candidato_con_porcentaje_y_nivel_ordenados`. En el navegador salen 85%, 80%, 75%, 50% y 40% en la lista, y 85% en el detalle. | PASS (Automatizada) / PASS (Manual) | Si la IA devuelve un valor raro, como 130 o -5, el sistema lo deja en 100 o en 0. |
| HU-20-CP2 | Los candidatos salen de mayor a menor afinidad. | 1. Hacer lo mismo del CP1.<br>2. Revisar los porcentajes de arriba hacia abajo. | La lista va de mayor a menor porcentaje. | Pasan `test_el_reranker_ordena_de_mayor_a_menor_aunque_el_llm_responda_en_desorden` y `test_la_api_entrega_cada_candidato_con_porcentaje_y_nivel_ordenados`. En el navegador el orden es 85%, 80%, 75%, 50%, 40%. | PASS (Automatizada) / PASS (Manual) | En la prueba la IA responde desordenada a propósito, para comprobar que el sistema ordena por su cuenta. |
| HU-20-CP3 | El porcentaje se distingue por color y etiqueta según el nivel. | 1. Hacer lo mismo del CP1 con candidatos de varios niveles.<br>2. Revisar el color del porcentaje y la etiqueta.<br>3. Revisar la leyenda debajo de "Candidatos recomendados". | Alta (85% o más) en verde, media (de 70% a menos de 85%) en amarillo y baja (menos de 70%) en naranja, con la leyenda de los rangos. | Pasan las 6 variantes de `test_cada_puntaje_cae_en_su_nivel` y `test_los_cortes_coinciden_con_la_leyenda_de_la_interfaz`. En el navegador el 85% sale en verde, el 80% y el 75% en amarillo, y el 50% y el 40% en naranja, con la leyenda visible. | PASS (Automatizada) / PASS (Manual) | El 70% exacto cuenta como media. Para ver candidatos de nivel bajo se bajó un momento el `UMBRAL_AFINIDAD_MINIMA`. |

#### Trazabilidad de criterios de aceptación

| Criterio de Aceptación | Caso de Prueba | Evidencia |
|---|---|---|
| Cada candidato del listado muestra un indicador de afinidad expresado en porcentaje. | HU-20-CP1 | Evidencia CP1 |
| El listado se ordena de mayor a menor porcentaje de afinidad. | HU-20-CP2 | Evidencia CP2 |
| El indicador se diferencia visualmente por color o etiqueta según sea afinidad alta, media o baja. | HU-20-CP3 | Evidencia CP3 |

#### Evidencias

- **Evidencia CP1, CP2 y CP3:** lista de resultados con el porcentaje de cada candidato, ordenada de mayor a menor y con los colores de cada nivel y la leyenda.
  <img width="1200" height="600" alt="image" src="https://github.com/user-attachments/assets/35fdd008-e6ef-40d5-8dca-ff62ddecf6b0" />
- **Evidencia CP1 (detalle):** detalle de un candidato con su porcentaje y su nivel.
  <img width="1200" height="600" alt="image" src="https://github.com/user-attachments/assets/e7bc33f5-ff45-4597-86ff-4672c14c861b" />




#### **HU-01: Inicio de sesión con credenciales corporativas**

| ID de Caso | Escenario | Pasos de Prueba | Resultado Esperado | Resultado Obtenido | Estatus | Comentarios |
|---|---|---|---|---|---|---|
| HU-01-CP1 | Inicio de sesión con credenciales correctas; se muestran el nombre y el rol. | 1. Abrir la pantalla de inicio de sesión.<br>2. Ingresar el correo y la contraseña de un usuario activo.<br>3. Iniciar sesión. | Se muestra la pantalla principal con el nombre y el rol del usuario. | `test_hu01_criterio1_autentica_con_usuario_y_contrasena` y `test_hu01_criterio2_devuelve_nombre_y_rol_para_la_pantalla_principal` pasan. Visualización en pantalla: [PENDIENTE]. | PASS (Automatizada) / Manual: pendiente | Las pruebas verifican la respuesta de la API; el nombre y el rol en pantalla se verifican en el navegador. |
| HU-01-CP2 | Credenciales incorrectas: contraseña errada, correo inexistente y cuenta inactiva. | 1. Ingresar una contraseña errada.<br>2. Ingresar un correo que no existe.<br>3. Ingresar la cuenta de un usuario inactivo. | El mensaje es siempre "Usuario o contraseña incorrectos", sin indicar cuál dato falló. | `test_hu01_criterio3_mensaje_unico_sin_indicar_que_dato_fallo` (2 variantes) y `test_hu01_criterio3_cuenta_inactiva_recibe_el_mismo_mensaje` pasan. | PASS (Automatizada) | |
| HU-01-CP3 | Bloqueo temporal tras 5 intentos fallidos. | 1. Fallar la contraseña 5 veces con el mismo correo.<br>2. Intentar con la contraseña correcta.<br>3. Vencer el bloqueo.<br>4. Probar con otro usuario y con un correo que no existe. | El acceso se bloquea 15 minutos, incluso con la contraseña correcta; luego vuelve a funcionar; no afecta a otros usuarios y aplica también a correos inexistentes. | Pasan las 5 pruebas `test_hu01_criterio4_*` (bloqueo a los 5 intentos, duración de 15 minutos, correos inexistentes, reinicio tras acceso correcto y aislamiento entre usuarios). | PASS (Automatizada) | El bloqueo se cuenta por correo, exista o no la cuenta. |
| HU-01-CP4 | Acceso a una URL interna sin sesión. | 1. Abrir una ventana privada.<br>2. Escribir la dirección de una pantalla interna, por ejemplo `/historial`. | El sistema redirige al inicio de sesión. | `test_hu01_criterio5_sin_sesion_la_api_rechaza_las_rutas_internas` pasa (la API responde 401). La redirección visual: [PENDIENTE]. | PASS (Automatizada, solo API) / Manual: pendiente | La redirección la hace el frontend, que no tiene pruebas automáticas. |

#### Trazabilidad de criterios de aceptación

| Criterio de Aceptación | Caso de Prueba | Evidencia |
|---|---|---|
| El usuario puede autenticarse ingresando usuario y contraseña corporativos. | HU-01-CP1 | Evidencia CP1 |
| Al ingresar credenciales correctas se muestra la pantalla principal con el nombre y rol del usuario. | HU-01-CP1 | Evidencia CP1 |
| Si las credenciales son incorrectas se muestra el mensaje "Usuario o contraseña incorrectos" sin indicar cuál dato falló. | HU-01-CP2 | Evidencia CP2 |
| Después de 5 intentos fallidos el acceso se bloquea temporalmente por 15 minutos. | HU-01-CP3 | Evidencia CP3 |
| Si el usuario no ha iniciado sesión e intenta acceder a una URL interna, es redirigido al inicio de sesión. | HU-01-CP4 | Evidencia CP4 |

#### Evidencias

- **Evidencia CP1:** <img width="1200" height="600" alt="1-1" src="https://github.com/user-attachments/assets/d54d4f6c-d1bb-4ee8-bcf5-01bb4459b696" />
- **Evidencia CP2:** <img width="1200" height="600" alt="1-2" src="https://github.com/user-attachments/assets/07cccfe6-d321-4a0d-b933-a200a70171ac" />
- **Evidencia CP3:* <img width="1200" height="600" alt="1-3" src="https://github.com/user-attachments/assets/a83cfe83-ca54-4a88-b4d5-7ffc5b5ec8ba" />
- **Evidencia CP4:** <img width="1200" height="600" alt="1-4" src="https://github.com/user-attachments/assets/5495fa02-a040-4501-99cd-63f94c7eb482" />


#### **HU-02: Cierre de sesión seguro**

| ID de Caso | Escenario | Pasos de Prueba | Resultado Esperado | Resultado Obtenido | Estatus | Comentarios |
|---|---|---|---|---|---|---|
| HU-02-CP1 | "Cerrar sesión" está disponible en cualquier pantalla y redirige al inicio. | 1. Iniciar sesión.<br>2. Recorrer varias pantallas.<br>3. Pulsar "Cerrar sesión". | La opción aparece en todas las pantallas y lleva al inicio de sesión. | [PENDIENTE: ejecutar en el navegador] | Por ejecutar (Manual) | Sin prueba automática: es una característica de la interfaz. |
| HU-02-CP2 | El cierre de sesión queda registrado. | 1. Iniciar sesión.<br>2. Cerrar sesión.<br>3. Revisar la bitácora. | Hay una entrada `LOGOUT` del usuario. | `test_hu02_el_cierre_de_sesion_queda_en_la_bitacora` pasa. | PASS (Automatizada) | |
| HU-02-CP3 | Después de cerrar sesión, el botón "atrás" no muestra datos de candidatos. | 1. Abrir los resultados de una búsqueda.<br>2. Cerrar sesión.<br>3. Pulsar "atrás". | No se muestra información de candidatos. | [PENDIENTE: ejecutar en el navegador] | Por ejecutar (Manual) | Sin prueba automática. |
| HU-02-CP4 | La sesión se cierra tras 30 minutos de inactividad. | 1. Iniciar sesión.<br>2. Dejar el sistema inactivo.<br>3. Esperar el cierre. | La sesión se cierra y se avisa el motivo; el servidor rechaza el token vencido. | `test_hu02_criterio4_la_sesion_dura_treinta_minutos`, `test_hu02_criterio4_un_token_inactivo_mas_de_treinta_minutos_se_rechaza` y `test_hu02_criterio4_renovar_entrega_un_token_valido_y_alarga_la_sesion` pasan. El aviso en pantalla: [PENDIENTE]. | PASS (Automatizada, solo servidor) / Manual: pendiente | El temporizador y el aviso viven en el frontend. |

#### Trazabilidad de criterios de aceptación

| Criterio de Aceptación | Caso de Prueba | Evidencia |
|---|---|---|
| La opción "Cerrar sesión" está disponible desde cualquier pantalla de la aplicación. | HU-02-CP1 | Evidencia CP1 |
| Al cerrar sesión el sistema finaliza la sesión y redirige a la pantalla de inicio. | HU-02-CP1, HU-02-CP2 | Evidencia CP1 |
| Después de cerrar sesión no se puede acceder a información de candidatos con el botón atrás del navegador. | HU-02-CP3 | Evidencia CP3 |
| La sesión se cierra automáticamente tras 30 minutos de inactividad notificando el motivo. | HU-02-CP4 | Evidencia CP4 |

#### Evidencias

- **Evidencia CP1:** [CAPTURA PENDIENTE: "Cerrar sesión" visible en dos pantallas distintas]
- **Evidencia CP3:** [CAPTURA PENDIENTE: botón "atrás" sin datos visibles]
- **Evidencia CP4:** [CAPTURA PENDIENTE: aviso de cierre por inactividad]

#### **HU-03: Creación y gestión de usuarios**

| ID de Caso | Escenario | Pasos de Prueba | Resultado Esperado | Resultado Obtenido | Estatus | Comentarios |
|---|---|---|---|---|---|---|
| HU-03-CP1 | El administrador registra un usuario con nombre, correo corporativo y rol, y queda habilitado de inmediato. | 1. Entrar como administrador.<br>2. En "Usuarios", crear un usuario.<br>3. Iniciar sesión con él. | El usuario aparece en la lista y puede iniciar sesión sin pasos adicionales. | `test_hu03_criterio1_el_administrador_registra_usuario_con_nombre_correo_y_rol` y `test_hu03_criterio2_el_usuario_creado_inicia_sesion_de_inmediato` pasan. | PASS (Automatizada) | |
| HU-03-CP2 | Inactivar a un usuario impide el acceso y conserva su historial. | 1. Inactivar a un usuario con sesión abierta.<br>2. Intentar iniciar sesión con él.<br>3. Usar la sesión que ya tenía. | No puede iniciar sesión ni usar su sesión previa; su registro sigue existiendo. | `test_hu03_criterio3_inactivar_impide_el_acceso_y_conserva_el_historial` pasa. | PASS (Automatizada) | La cuenta se desactiva y no se borra. |
| HU-03-CP3 | Correo duplicado y dominio corporativo. | 1. Crear un usuario con un correo ya registrado.<br>2. Crear o editar con un correo de otro dominio. | Aviso de usuario duplicado; los correos de otro dominio se rechazan. | `test_hu03_criterio4_correo_duplicado_muestra_mensaje`, `test_hu03_editar_a_un_correo_ya_usado_avisa_duplicado` y `test_hu03_el_correo_debe_ser_del_dominio_corporativo` pasan. | PASS (Automatizada) | |
| HU-03-CP4 | Coordinador y Director no ven el módulo de gestión de usuarios. | 1. Entrar como Coordinador y como Director.<br>2. Revisar el menú e intentar entrar a `/usuarios`. | No aparece "Usuarios" y la API responde 403. | `test_hu03_criterio5_coordinador_y_director_no_acceden_a_la_gestion` pasa para ambos roles (API). El menú y la redirección: [PENDIENTE]. | PASS (Automatizada, solo API) / Manual: pendiente | |
| HU-03-CP5 | Autorregistro con aprobación y jerarquía de la superusuaria. | 1. Registrarse desde "Crear cuenta".<br>2. Intentar iniciar sesión.<br>3. Aprobar la cuenta como administrador.<br>4. Intentar modificar a la superusuaria como administrador. | La cuenta queda pendiente hasta ser aprobada; un administrador no puede modificar a la superusuaria. | Pasan las pruebas `test_hu03_autorregistro_*`, `test_hu03_un_administrador_aprueba_un_registro_y_asigna_el_rol` y las de jerarquía de la superusuaria. | PASS (Automatizada) | Funcionalidad adicional definida por el equipo; no está en los criterios de HU-03. [PENDIENTE: validar con Bee]. |

#### Trazabilidad de criterios de aceptación

| Criterio de Aceptación | Caso de Prueba | Evidencia |
|---|---|---|
| El administrador puede registrar un usuario con nombre, correo corporativo y rol. | HU-03-CP1 | Evidencia CP1 |
| El usuario creado queda habilitado para iniciar sesión inmediatamente. | HU-03-CP1 | Evidencia CP1 |
| Al inactivar un usuario se le impide el acceso conservando su historial de solicitudes. | HU-03-CP2 | Evidencia CP2 |
| Si el correo ya está registrado el sistema muestra un mensaje de usuario duplicado. | HU-03-CP3 | Evidencia CP3 |
| Los roles Coordinador y Director no visualizan el módulo de gestión de usuarios. | HU-03-CP4 | Evidencia CP4 |

HU-03-CP5 no cubre un criterio de aceptación.

#### Evidencias

- **Evidencia CP1:** [CAPTURA PENDIENTE: formulario "Nuevo usuario" y usuario creado]
- **Evidencia CP2:** [CAPTURA PENDIENTE: usuario inactivo y rechazo al iniciar sesión]
- **Evidencia CP3:** [CAPTURA PENDIENTE: aviso de correo duplicado]
- **Evidencia CP4:** [CAPTURA PENDIENTE: menú de un Coordinador sin "Usuarios"]

#### **HU-04: Asignación de roles y permisos**

| ID de Caso | Escenario | Pasos de Prueba | Resultado Esperado | Resultado Obtenido | Estatus | Comentarios |
|---|---|---|---|---|---|---|
| HU-04-CP1 | Asignar uno de los tres roles a un usuario. | 1. Entrar como administrador.<br>2. En "Usuarios", cambiar el rol de una cuenta. | El rol queda guardado; solo la superusuaria da o quita el rol de administrador. | `test_hu03_la_superusuaria_nombra_administradores`, `test_hu03_un_administrador_no_otorga_el_rol_de_administrador` y `test_hu03_un_administrador_aprueba_un_registro_y_asigna_el_rol` pasan. | PASS (Automatizada) | |
| HU-04-CP2 | El permiso del rol se aplica en el siguiente inicio de sesión. | 1. Cambiar el rol de un usuario conectado.<br>2. Verificar que su sesión conserva el rol.<br>3. Renovar o iniciar sesión de nuevo. | La sesión en curso conserva el rol; el token renovado trae el rol nuevo. | `test_el_rol_del_token_se_conserva_durante_la_sesion` y `test_hu04_criterio2_al_renovar_la_sesion_llega_el_rol_nuevo` pasan. | PASS (Automatizada) | Con actividad, el navegador renueva el token como máximo cada 5 minutos (`useInactividad.ts`). |
| HU-04-CP3 | El Coordinador solo trabaja con lo suyo. | 1. Entrar como Coordinador.<br>2. Intentar abrir la solicitud o los resultados de otro usuario. | Se niega el acceso desde front, lo redirige. | `test_coordinador_no_puede_acceder_a_solicitud_ajena`, `test_coordinador_no_puede_operar_sobre_solicitud_ajena` y `test_hu04_un_coordinador_no_ve_los_resultados_de_otro` pasan. Menú del rol: Nueva Búsqueda y Candidatos | PASS (Automatizada) | |
| HU-04-CP4 | El Director ve además el historial completo. | 1. Entrar como Director.<br>2. Consultar el historial. | El Director lo ve; el Coordinador es redigerido. | `test_director_puede_consultar_historial_completo`, `test_coordinador_no_puede_consultar_historial_completo` y `test_hu04_los_roles_con_vista_del_area_ven_resultados_ajenos` pasan. | PASS (Automatizada) | |
| HU-04-CP5 | No se puede dejar la aplicación sin administrador activo. | 1. Intentar inactivar al último administrador.<br>2. Intentar quitarle el rol. | Ambas operaciones se rechazan. | `test_no_se_puede_desactivar_al_ultimo_administrador` y `test_no_se_puede_quitar_el_rol_al_ultimo_administrador` pasan. | PASS (Automatizada) | |

#### Trazabilidad de criterios de aceptación

| Criterio de Aceptación | Caso de Prueba | Evidencia |
|---|---|---|
| El administrador puede asignar uno de los tres roles definidos a cada usuario. | HU-04-CP1 | Evidencia CP1 |
| Los permisos del rol se aplican en el siguiente inicio de sesión del usuario. | HU-04-CP2 | Evidencia CP2 |
| El rol Coordinador solo visualiza los módulos de nueva búsqueda y consulta de candidatos. | HU-04-CP3 | Evidencia CP3 |
| El rol Director visualiza adicionalmente el historial completo de solicitudes del área. | HU-04-CP4 | Evidencia CP4 |
| El sistema impide dejar la aplicación sin ningún usuario Administrador activo. | HU-04-CP5 | Evidencia CP5 |

#### Evidencias

- **Evidencia CP1:**
<img width="1200" height="600" alt="HU-04-CP1" src="https://github.com/user-attachments/assets/84bfa9cc-dc5d-48f7-b6fc-b8f42921fb2d" />

- **Evidencia CP2:**
<img width="1200" height="600" alt="HU-04-CP2" src="https://github.com/user-attachments/assets/10c09e23-5dd4-4480-b498-080ef34d01e5" />
<img width="1200" height="600" alt="HU-04-CP2 1" src="https://github.com/user-attachments/assets/08179f72-bf1f-4a64-9d87-86bcbbee9a2b" />

- **Evidencia CP3:**
<img width="1200" height="600" alt="HU-04-CP3" src="https://github.com/user-attachments/assets/02ea2484-4dc3-467f-b7fd-d37607e154ed" />

- **Evidencia CP4:**
<img width="1200" height="600" alt="HU-04-CP4" src="https://github.com/user-attachments/assets/f4e7b9a6-3926-4a66-85f8-783e9b4692b9" />

- **Evidencia CP5:**
<img width="1200" height="600" alt="HU-04-CP5" src="https://github.com/user-attachments/assets/28b1118b-b0a7-4644-82b0-41102f78b455" />


#### **HU-10: Validación de campos obligatorios**

| ID de Caso | Escenario | Pasos de Prueba | Resultado Esperado | Resultado Obtenido | Estatus | Comentarios |
|---|---|---|---|---|---|---|
| HU-10-CP1 | Sin rol o sin descripción no se ejecuta la búsqueda y se indica el campo faltante. | 1. Dejar vacío el rol, la descripción o ambos.<br>2. Pulsar Buscar. | La búsqueda no se ejecuta y el mensaje nombra el campo. | Pasan las pruebas `test_hu10_criterio1_*` (identificación de campos, mensaje y rechazo en la API sin rol y sin descripción). | PASS (Automatizada) | |
| HU-10-CP2 | Años de experiencia: solo enteros positivos. | 1. Ingresar 0, un negativo, un decimal, texto o un valor sobre el máximo.<br>2. Ingresar 1, 5 o 50. | Se rechazan los no válidos y se aceptan los enteros positivos; el campo es opcional. | Pasan las pruebas `test_hu10_criterio2_*`. | PASS (Automatizada) | |
| HU-10-CP3 | Los campos con error se resaltan visualmente. | 1. Pulsar Buscar con el formulario vacío. | Los campos con error se marcan y el foco va al primero. | [PENDIENTE: ejecutar en el navegador] | Por ejecutar (Manual) | Sin prueba automática: es una característica de la interfaz. |
| HU-10-CP4 | Al corregir, la búsqueda se ejecuta. | 1. Completar el rol faltante.<br>2. Pulsar Buscar. | La búsqueda se ejecuta. | `test_hu10_criterio4_al_completar_el_rol_la_busqueda_se_ejecuta` pasa. | PASS (Automatizada) | |

#### Trazabilidad de criterios de aceptación

| Criterio de Aceptación | Caso de Prueba | Evidencia |
|---|---|---|
| Si el rol o la descripción del perfil están vacíos no se ejecuta la búsqueda y se indica el campo faltante. | HU-10-CP1 | Evidencia CP1 |
| El campo años de experiencia solo acepta valores numéricos positivos. | HU-10-CP2 | Evidencia CP2 |
| Los campos con error se resaltan visualmente. | HU-10-CP3 | Evidencia CP3 |
| Al corregir la información faltante la búsqueda se ejecuta normalmente. | HU-10-CP4 | Evidencia CP4 |

#### Evidencias

- **Evidencia CP1:** [CAPTURA PENDIENTE: mensaje con el campo faltante]
- **Evidencia CP2:** [CAPTURA PENDIENTE: rechazo de una experiencia negativa]
- **Evidencia CP3:** [CAPTURA PENDIENTE: campos resaltados]
- **Evidencia CP4:** [CAPTURA PENDIENTE: búsqueda ejecutándose tras corregir]

#### **HU-19: Explicación de las coincidencias encontradas**

| ID de Caso | Escenario | Pasos de Prueba | Resultado Esperado | Resultado Obtenido | Estatus | Comentarios |
|---|---|---|---|---|---|---|
| HU-19-CP1 | El detalle incluye una explicación en lenguaje natural. | 1. Ejecutar una búsqueda.<br>2. Abrir el detalle de un candidato. | El detalle trae una explicación escrita de por qué se recomendó. | Pasan las pruebas `test_hu19_criterio1_*` (3). | PASS (Automatizada) | |
| HU-19-CP2 | La explicación identifica tecnologías, frameworks y experiencia que coinciden. | 1. Abrir el detalle.<br>2. Revisar los requisitos encontrados. | Se listan el rol, la experiencia, las tecnologías y los frameworks que coinciden, con su fragmento del CV. | Pasan las pruebas `test_hu19_criterio2_*` (4). | PASS (Automatizada) | |
| HU-19-CP3 | Lo que no se encontró se indica como "no evidenciado". | 1. Buscar un requisito que el CV no menciona.<br>2. Abrir el detalle. | El requisito aparece como "no evidenciado". | Pasan las pruebas `test_hu19_criterio3_*` (3: requisito omitido por el modelo, sin duplicados y coincidencia sin fragmento degradada). | PASS (Automatizada) | Las pruebas usan un doble del servicio de IA. |
| HU-19-CP4 | Aparece el aviso de que la decisión final corresponde al reclutador. | 1. Abrir el detalle de cualquier candidato. | Se ve el aviso. | [PENDIENTE: ejecutar en el navegador] | Por ejecutar (Manual) | Sin prueba automática. |

#### Trazabilidad de criterios de aceptación

| Criterio de Aceptación | Caso de Prueba | Evidencia |
|---|---|---|
| El detalle de cada candidato incluye una explicación en lenguaje natural de las coincidencias con el perfil solicitado. | HU-19-CP1 | Evidencia CP1 |
| La explicación identifica qué tecnologías, frameworks y experiencia coinciden con lo solicitado. | HU-19-CP2 | Evidencia CP2 |
| Los requisitos solicitados que no se encontraron en la hoja de vida se indican explícitamente como no evidenciados. | HU-19-CP3 | Evidencia CP3 |
| El sistema muestra un aviso indicando que la decisión final corresponde al reclutador. | HU-19-CP4 | Evidencia CP4 |

#### Evidencias

- **Evidencia CP1:** [CAPTURA PENDIENTE: detalle con la explicación]
- **Evidencia CP2:** [CAPTURA PENDIENTE: requisitos encontrados con su fragmento]
- **Evidencia CP3:** [CAPTURA PENDIENTE: requisitos "no evidenciados"]
- **Evidencia CP4:** [CAPTURA PENDIENTE: aviso de decisión final]

#### **HU-20: Visualización del nivel de afinidad del candidato**

| ID de Caso | Escenario | Pasos de Prueba | Resultado Esperado | Resultado Obtenido | Estatus | Comentarios |
|---|---|---|---|---|---|---|
| HU-20-CP1 | Cada candidato muestra su afinidad en porcentaje. | 1. Ejecutar una búsqueda.<br>2. Revisar el listado. | Cada candidato muestra un porcentaje entre 0 y 100. | `test_el_porcentaje_siempre_queda_entre_0_y_100` y `test_la_api_entrega_cada_candidato_con_porcentaje_y_nivel_ordenados` pasan. | PASS (Automatizada) | |
| HU-20-CP2 | El listado se ordena de mayor a menor afinidad. | 1. Ejecutar una búsqueda con varios candidatos. | Van de mayor a menor porcentaje, aunque el modelo responda en desorden. | `test_el_reranker_ordena_de_mayor_a_menor_aunque_el_llm_responda_en_desorden` pasa. | PASS (Automatizada) | |
| HU-20-CP3 | El nivel se diferencia por color o etiqueta: Alta, Media o Baja. | 1. Revisar candidatos con distintos porcentajes. | Alta desde 85%, Media desde 70% y Baja por debajo; la leyenda de la interfaz coincide. | `test_cada_puntaje_cae_en_su_nivel` (6 valores frontera) y `test_los_cortes_coinciden_con_la_leyenda_de_la_interfaz` pasan. Colores en pantalla: [PENDIENTE]. | PASS (Automatizada, cortes) / Manual: pendiente | |

#### Trazabilidad de criterios de aceptación

| Criterio de Aceptación | Caso de Prueba | Evidencia |
|---|---|---|
| Cada candidato del listado muestra un indicador de afinidad expresado en porcentaje. | HU-20-CP1 | Evidencia CP1 |
| El listado se ordena de mayor a menor porcentaje de afinidad. | HU-20-CP2 | Evidencia CP2 |
| El indicador se diferencia visualmente por color o etiqueta según sea afinidad alta, media o baja. | HU-20-CP3 | Evidencia CP3 |

#### Evidencias

- **Evidencia CP1:** [CAPTURA PENDIENTE: listado con porcentajes]
- **Evidencia CP2:** [CAPTURA PENDIENTE: listado ordenado]
- **Evidencia CP3:** [CAPTURA PENDIENTE: etiquetas y colores con la leyenda]

#### **HU-21: Consulta de la ubicación de la hoja de vida**

| ID de Caso | Escenario | Pasos de Prueba | Resultado Esperado | Resultado Obtenido | Estatus | Comentarios |
|---|---|---|---|---|---|---|
| HU-21-CP1 | El detalle muestra la ruta del archivo y el nombre del documento. | 1. Abrir el detalle de un candidato. | Se muestran el nombre y la ruta legible, nunca el identificador de la carpeta. | `test_disponible_muestra_nombre_ruta_legible_y_enlace`, `test_la_ruta_nunca_muestra_el_id_de_la_carpeta_de_drive` y `test_el_api_responde_nombre_ruta_y_enlace_del_documento` pasan. | PASS (Automatizada) | |
| HU-21-CP2 | Al seleccionar el enlace se abre la hoja de vida en una pestaña nueva. | 1. Pulsar "Ver hoja de vida". | El documento se abre en una pestaña nueva. | [PENDIENTE: ejecutar en el navegador] | Por ejecutar (Manual) | Sin prueba automática. |
| HU-21-CP3 | Si el documento fue movido o eliminado, se muestra que no está disponible. | 1. Mover o eliminar el archivo en Drive.<br>2. Abrir el detalle. | Se avisa que el archivo no está disponible y no se ofrece un enlace roto. | `test_movido_o_eliminado_dice_que_no_esta_disponible_y_no_ofrece_enlace` (2 variantes) y `test_el_api_avisa_cuando_el_archivo_ya_no_esta` pasan. | PASS (Automatizada) | Con una cuenta de servicio, Drive responde 404 igual para "eliminado" y para "fuera de la carpeta compartida". |
| HU-21-CP4 | Un fallo de red o de credenciales no se confunde con un archivo eliminado. | 1. Simular un error de red o una credencial rechazada. | No se afirma que el archivo desapareció. | `test_una_caida_de_red_no_se_toma_por_archivo_eliminado`, `test_una_credencial_rechazada_no_se_toma_por_archivo_eliminado` y `test_si_el_origen_falla_no_se_dice_que_el_archivo_desaparecio` pasan. | PASS (Automatizada) | |

#### Trazabilidad de criterios de aceptación

| Criterio de Aceptación | Caso de Prueba | Evidencia |
|---|---|---|
| El detalle de cada candidato muestra la ruta del archivo dentro del repositorio y el nombre del documento. | HU-21-CP1 | Evidencia CP1 |
| Al seleccionar el enlace se abre la hoja de vida en una nueva pestaña. | HU-21-CP2 | Evidencia CP2 |
| Si el documento fue movido o eliminado se muestra un mensaje indicando que el archivo no está disponible. | HU-21-CP3, HU-21-CP4 | Evidencia CP3 |

#### Evidencias

- **Evidencia CP1:** [CAPTURA PENDIENTE: ruta y nombre del documento en el detalle]
- **Evidencia CP2:** [CAPTURA PENDIENTE: CV abierto en una pestaña nueva]
- **Evidencia CP3:** [CAPTURA PENDIENTE: aviso de archivo no disponible]

#### **HU-22: Indicador de progreso durante el análisis**

| ID de Caso | Escenario | Pasos de Prueba | Resultado Esperado | Resultado Obtenido | Estatus | Comentarios |
|---|---|---|---|---|---|---|
| HU-22-CP1 | Durante el análisis se muestra un indicador de progreso con un mensaje de estado. | 1. Lanzar una búsqueda.<br>2. Observar la pantalla de resultados. | La barra avanza por etapas hasta "Listo". | `test_el_estado_publica_etapa_progreso_y_error` (4 estados) y `test_la_sincronizacion_del_repositorio_aparece_en_el_progreso` pasan. Visualización de la barra: [PENDIENTE]. | PASS (Automatizada, solo API) / Manual: pendiente | Las 18 búsquedas registradas en la base de desarrollo duraron entre 3,3 s y 45,5 s. |
| HU-22-CP2 | El botón de búsqueda permanece deshabilitado y no se duplica la búsqueda. | 1. Pulsar Buscar dos veces seguidas.<br>2. Contar las búsquedas creadas. | Solo se crea una y se devuelve la que está en curso. | `test_el_doble_clic_no_crea_dos_busquedas`, `test_si_la_solicitud_ya_se_analiza_se_devuelve_esa_busqueda` (2 estados) y `test_una_busqueda_abandonada_no_bloquea_la_solicitud_para_siempre` pasan. El botón deshabilitado: [PENDIENTE]. | PASS (Automatizada, servidor) / Manual: pendiente | |
| HU-22-CP3 | Al finalizar, el indicador desaparece automáticamente. | 1. Esperar el fin del análisis. | La barra desaparece y se muestran los resultados. | [PENDIENTE: ejecutar en el navegador] | Por ejecutar (Manual) | Sin prueba automática. |
| HU-22-CP4 | Cola de trabajos con y sin Redis. | 1. Ejecutar una búsqueda con Redis y worker.<br>2. Repetir con Redis sin worker. | Con worker, la tarea va a la cola; sin worker o sin Redis corre dentro de la API. | Pasan las 4 pruebas de `test_cola_redis.py` y `test_sin_redis_el_trabajo_pasa_a_segundo_plano_y_no_corre_en_linea`. | PASS (Automatizada) | Con dobles de la cola; la prueba con un Redis real fue manual: [PENDIENTE: captura]. |

#### Trazabilidad de criterios de aceptación

| Criterio de Aceptación | Caso de Prueba | Evidencia |
|---|---|---|
| Durante el análisis se muestra un indicador de progreso con un mensaje de estado. | HU-22-CP1, HU-22-CP4 | Evidencia CP1 |
| El botón de búsqueda permanece deshabilitado mientras el análisis está en curso. | HU-22-CP2 | Evidencia CP2 |
| Al finalizar el análisis el indicador de progreso desaparece automáticamente. | HU-22-CP3 | Evidencia CP3 |

#### Evidencias

- **Evidencia CP1:** [CAPTURA PENDIENTE: barra de progreso con la etapa visible]
- **Evidencia CP2:** [CAPTURA PENDIENTE: botón deshabilitado durante el análisis]
- **Evidencia CP3:** [CAPTURA PENDIENTE: resultados al terminar]

#### **HU-23: Mensaje cuando no se encuentran candidatos afines**

| ID de Caso | Escenario | Pasos de Prueba | Resultado Esperado | Resultado Obtenido | Estatus | Comentarios |
|---|---|---|---|---|---|---|
| HU-23-CP1 | Ningún candidato supera el mínimo de afinidad. | 1. Ejecutar una búsqueda sin candidatos afines. | La búsqueda termina sin candidatos y la solicitud queda en estado "Sin coincidencias". | `test_si_ningun_finalista_supera_el_umbral_la_solicitud_queda_sin_coincidencias` y `test_si_no_hay_ni_finalistas_la_solicitud_queda_sin_coincidencias` pasan. | PASS (Automatizada) | El mínimo de afinidad es 60% (`UMBRAL_AFINIDAD_MINIMA` en `backend/config.py`). |
| HU-23-CP2 | Se muestra el mensaje y la sugerencia de flexibilizar los criterios. | 1. Abrir los resultados de esa búsqueda. | Aparece "No se encontraron candidatos afines al perfil solicitado" y la sugerencia. | [PENDIENTE: ejecutar en el navegador] | Por ejecutar (Manual) | El texto vive en el frontend (`Resultados.tsx`); ninguna prueba automática lo verifica. |
| HU-23-CP3 | La solicitud queda en el historial como "Sin coincidencias". | 1. Abrir el Historial.<br>2. Filtrar por "Sin coincidencias". | La solicitud aparece con ese estado y se puede abrir. | `test_el_historial_filtra_por_sin_coincidencias_y_permite_abrir_los_resultados` y `test_el_dashboard_cuenta_las_solicitudes_sin_coincidencias` pasan. | PASS (Automatizada) | |
| HU-23-CP4 | Un fallo del servicio de IA no se registra como "Sin coincidencias". | 1. Provocar un error de IA. | La solicitud queda en error. | `test_una_falla_del_servicio_de_ia_no_se_registra_como_sin_coincidencias` y `test_con_un_solo_candidato_afin_la_solicitud_queda_procesada` pasan. | PASS (Automatizada) | |

#### Trazabilidad de criterios de aceptación

| Criterio de Aceptación | Caso de Prueba | Evidencia |
|---|---|---|
| Si ningún candidato supera el mínimo de afinidad se muestra el mensaje "No se encontraron candidatos afines al perfil solicitado". | HU-23-CP1, HU-23-CP2 | Evidencia CP2 |
| El sistema sugiere ajustar o flexibilizar los criterios de búsqueda. | HU-23-CP2 | Evidencia CP2 |
| La solicitud queda registrada en el historial con estado Sin coincidencias. | HU-23-CP3, HU-23-CP4 | Evidencia CP3 |

#### Evidencias

- **Evidencia CP2:** [CAPTURA PENDIENTE: mensaje de sin candidatos y sugerencia]
- **Evidencia CP3:** [CAPTURA PENDIENTE: Historial con la solicitud en "Sin coincidencias"]

#### **HU-26: Manejo de errores del repositorio o del servicio de IA**

| ID de Caso | Escenario | Pasos de Prueba | Resultado Esperado | Resultado Obtenido | Estatus | Comentarios |
|---|---|---|---|---|---|---|
| HU-26-CP1 | El repositorio de hojas de vida no responde. | 1. Provocar un fallo del repositorio antes de la búsqueda. | Mensaje "No fue posible acceder al repositorio de hojas de vida. Contacte al administrador" y búsqueda en error. | `test_error_repositorio_se_registra_y_actualiza_estados` y `test_error_repositorio_marca_busqueda_y_cierra_sesion` (3 variantes de error) pasan. | PASS (Automatizada) | |
| HU-26-CP2 | El servicio de IA no responde o excede el tiempo de espera. | 1. Provocar un fallo transitorio del servicio de IA. | Aviso de servicio no disponible con opción de reintentar. | `test_hu26_un_fallo_pasajero_invita_a_reintentar` pasa. El botón "Reintentar" en pantalla funciona. | PASS (Automatizada) | La prueba simula un `ServicioIAError` genérico, no un tiempo de espera real. |
| HU-26-CP3 | La solicitud no se pierde y queda disponible para reintentar. | 1. Provocar un error.<br>2. Volver a lanzar la búsqueda de la misma solicitud. | La solicitud queda en estado de error y se puede reintentar. | `test_una_busqueda_terminada_no_bloquea_una_nueva` (estado `ERROR`) pasa. | PASS (Automatizada) | |
| HU-26-CP4 | El error queda en la bitácora con fecha, hora y tipo. | 1. Provocar un error.<br>2. Consultar la bitácora. | Hay una entrada `ERROR_SERVICIO` con el tipo de error. | `test_hu26_todos_los_fallos_de_ia_quedan_en_la_bitacora` y `test_error_repositorio_se_registra_y_actualiza_estados` pasan. | PASS (Automatizada) | La fecha y la hora salen de la columna `created_at` del registro (`RegistroBitacoraModel`), que el sistema rellena al guardar. |
| HU-26-CP5 | Si reintentar no sirve, se dice el motivo real. | 1. Quitar la clave del servicio de IA o provocar un rechazo del modelo. | El mensaje explica el motivo para que el administrador lo corrija. | `test_hu26_si_reintentar_no_ayuda_se_dice_el_motivo_real` (2 variantes) pasa. | PASS (Automatizada) | |

#### Trazabilidad de criterios de aceptación

| Criterio de Aceptación | Caso de Prueba | Evidencia |
|---|---|---|
| Si el repositorio no responde se muestra el mensaje "No fue posible acceder al repositorio de hojas de vida. Contacte al administrador". | HU-26-CP1 | Evidencia CP1 |
| Si el servicio de IA no responde o excede el tiempo de espera se muestra un mensaje de servicio no disponible con opción de reintentar. | HU-26-CP2, HU-26-CP5 | Evidencia CP2 |
| La solicitud registrada no se pierde y queda disponible para reintentar. | HU-26-CP3 | Evidencia CP3 |
| El error queda registrado en la bitácora con fecha, hora y tipo de error. | HU-26-CP4 | Evidencia CP4 |
| El mensaje explica el motivo del fallo. | HU-26-CP5 | Evidencia CP5 |

#### Evidencias

- **Evidencia CP1:**
<img width="1200" height="600" alt="Screenshot 2026-10-24 at 10 03 30 PM" src="https://github.com/user-attachments/assets/244df626-0f3c-4f14-8599-09ec23a506ed" />

- **Evidencia CP2:**
<img width="1200" height="600" alt="HU-26-CP2" src="https://github.com/user-attachments/assets/265f7399-f86d-4f5e-ae4b-2536d5e25ec9" />

- **Evidencia CP3:**
<img width="1200" height="600" alt="HU-26-CP3" src="https://github.com/user-attachments/assets/2510fd29-cec6-42c8-a0f1-46feb5161fd9" />
<img width="1200" height="600" alt="HU-26-CP3 1" src="https://github.com/user-attachments/assets/b2e31bd5-a600-49b2-96b3-6eb015e982bd" />

- **Evidencia CP4:**
<img width="1200" height="600" alt="HU-26-CP4" src="https://github.com/user-attachments/assets/dc519720-14a5-4cb3-a9c0-0591b4280164" />

- **Evidencia CP5:** [CAPTURA PENDIENTE: registro del error en la bitácora]
<img width="1200" height="600" alt="HU-26-CP5" src="https://github.com/user-attachments/assets/e5d9da19-0cbc-40e3-afe6-7902d1a77e8e" />


### Pruebas Automáticas de Software

**Cómo ejecutarlas** (desde la raíz del repositorio, con el entorno virtual):

```bash
.venv/bin/python -m pytest                       # suite completa
.venv/bin/python -m pytest --cov=backend         # con cobertura (requiere pytest-cov)
```

**Resultado de la ejecución del 23/10/2026:** 304 pruebas recopiladas, **301 pasan, 0 fallan y 3 se omiten**. En el Sprint 1 eran 109 (wiki del Sprint 1). Del total, 170 pruebas corresponden a funcionalidades del Sprint 2 (tabla siguiente) y 134 a las de los sprints anteriores (HU-05, HU-08, HU-09, HU-16, HU-17, HU-18 y la base).

#### Estrategia

El tipo de cada prueba se determinó por lo que hace su código (qué componentes usa), no por el nombre del archivo.

| Funcionalidad | Archivos y pruebas | Tipo de Prueba | Justificación |
|---|---|---|---|
| HU-01: inicio de sesión, mensaje único y bloqueo | `test_hu01_inicio_de_sesion.py` (11) | Integración por la API (`TestClient`) con SQLite temporal y token real. | El criterio habla de comportamiento observable (mensaje, 15 minutos); pasar por la API verifica el contrato real sin esperar 15 minutos. |
| HU-02: sesión de 30 minutos, renovación y bitácora | `test_hu02_cierre_de_sesion.py` (6) | Integración e inspección de las propiedades del token | La duración es una propiedad medible del token; la renovación y el rechazo del token vencido se prueban de extremo a extremo en el servidor. |
| HU-03: gestión de usuarios, autoregistro y jerarquía | `test_hu03_gestion_de_usuarios.py` (20) | Integración por escenarios (actor, objetivo y operación) | Hay reglas de quién puede qué sobre quién; cada escenario fija un par para no olvidar ninguno. |
| HU-04: permisos por rol y acceso a resultados | `test_hu04_roles_y_permisos.py` (10), `test_admin_usuarios.py` (6), `test_solicitudes_permisos.py` (7) | Integración por escenarios con tokens reales | Un permiso mal aplicado expone datos de candidatos: se prueba contra la autorización real. |
| HU-10: validación de campos | `test_hu10_campos_obligatorios.py` (28) | Unitarias parametrizadas con valores límite e integración por la API | Las entradas inválidas son muchas (cero, negativo, decimal, texto, máximo); parametrizar cubre los bordes con poco código. |
| HU-19: explicación y "no evidenciado" | `test_hu19_explicacion_de_coincidencias.py` (10) | Unitarias con un doble del servicio de IA | La salida de un modelo no es repetible; con un doble se verifica de forma determinista la salvaguarda que degrada lo no respaldado. |
| HU-20: nivel y orden de afinidad | `test_hu20_nivel_afinidad.py` (10) | Unitarias de valores frontera (85,84,9,70,69,9) y de servicio | Los cortes son exactamente donde fallan las comparaciones. |
| HU-21: ubicación y disponibilidad de la hoja de vida | `test_hu21_disponibilidad_hoja_vida.py` (26) | Unitarias con respuestas simuladas de Google e integración por la API | Distinguir eliminado, movido y no verificable depende de respuestas del proveedor que no se pueden provocar a voluntad. |
| HU-22: progreso, doble clic y cola | `test_hu22_indicador_progreso.py` (18), `test_cola_redis.py` (4) | Integración por la API y escenarios de estado; unitarias con dobles de la cola | La duplicación de búsquedas es un problema de estado compartido; la cola se prueba con dobles para fijar los dos modos (con y sin worker). |
| HU-23: sin coincidencias | `test_hu23_sin_coincidencias.py` (6) | Escenarios de servicio con SQLite temporal | Hay varios caminos al mismo estado (sin finalistas, nadie supera el umbral, fallo de IA que no debe confundirse). |
| HU-26: errores del repositorio y de la IA | `test_hu26_mensajes_de_ia.py` (4), `test_busqueda_error_repositorio.py` (1), `test_worker_error_repositorio.py` (3) | Unitarias con dobles | Los fallos externos no se pueden provocar a demanda; los dobles permiten verificar mensaje, estado final y bitácora. |

#### Extras

| Extra del documento maestro | Estado verificado el 23/10/2026 |
|---|---|
| Corregir los hallazgos del análisis estático del Sprint 1 | Durante el sprint 1 presentamos algunas pruebas de integración entre cada pull request de cada rama, los corregimos solucionando los errores localmente en cada rama. Hoy `npm run lint` da 0 errores y 3 avisos (`Historial.tsx`, `Resultados.tsx` y `Usuarios.tsx`), todos de `react-hooks/set-state-in-effect`. |
| Ejecutar las pruebas en cada pull request y evitar el merge si fallan | el equipo de BeeMatch maneja la comunicación por otras herramientas (WhatsApp) y sigue su propio flujo de trabajo. Cada integrante revisa qué archivos afecta cada pull request antes de aceptarlo. |
| Llevar control del coverage | Medido manualmente (79%) con `pytest-cov` instalado en el entorno local. No hay umbral mínimo ni reporte automático en los pull requests. |

##### **Coverage del código:
 
| Módulo | Cobertura |
|---|---|
| `security.py` | 87% |
| `api/auth.py` | 95% |
| `domain/services/bloqueo_login_service.py` | 100% |
| `domain/services/busqueda_service.py` | 91% |
| `domain/services/resultado_service.py` | 94% |
| `api/busquedas.py` | 91% |
| `domain/matching/reranker.py` | 97% |
| `domain/matching/scorer.py` | 100% |
| `workers/queue.py` | 97% |
| `infrastructure/llm/llm_provider.py` | 38% |
| `infrastructure/llm/embeddings.py` | 37% |

### Protocolo de Pruebas de Usabilidad

_Solo se planean en este sprint; la ejecución se realizará durante el Sprint 3._

#### Tareas

| Tarea | Redacción para la persona | Pantalla | Objetivo real del usuario |
|---|---|---|---|
| T1 | "Entra a BeeMatch con tu cuenta y dime con qué rol estás." | Login | Acceder de forma segura. |
| T2 | "El cliente pidió un desarrollador backend con Java y Spring Boot y 3 años de experiencia. Busca candidatos." | NuevaBusqueda | Registrar una solicitud de perfil y lanzar la búsqueda. |
| T3 | "Mientras se procesa, dime cómo sabes que el sistema está trabajando." | Barra de progreso | Entender que la búsqueda está en curso y no repetirla. |
| T4 | "¿A quién revisarías primero y por qué?" | Resultados y Candidatos | Priorizar con el porcentaje, la explicación y la evidencia del CV. |
| T5 | "Abre la hoja de vida completa de esa persona." | Candidatos | Llegar al documento original. |
| T6 | "Marca a dos candidatos como preseleccionados y exporta la lista." | Resultados | Preseleccionar y exportar. |
| T7 | "Busca la solicitud que hiciste hace un momento y vuelve a ejecutarla ajustando un criterio." | Historial | Reutilizar una solicitud anterior (solo Director y Administrador). |
| T8 | "Pide un perfil que no existe, por ejemplo un chef pastelero con 30 años de experiencia, y dime qué harías con lo que ves." | NuevaBusqueda y Resultados | Reaccionar cuando no hay candidatos afines. |
| T9 | "Crea una cuenta para una persona nueva y asígnale un rol." | Usuarios | Gestionar usuarios (solo SuperAdministradora y Administrador). |
| T10 | "Cierra tu sesión." | Barra lateral | Salir de forma segura. |

#### Hipótesis y Preguntas

| Hipótesis | Tareas | Pregunta de investigación | Criterio de evaluación medible |
|---|---|---|---|
| H1. La persona registra una solicitud sin ayuda y entiende qué campos faltan. | T2 | ¿Completa la solicitud en el primer intento? ¿Entiende por qué se resalta un campo? | Tasa de éxito de T2 de al menos 80% sin ayuda; menos de 1 error por participante; tiempo de T2 registrado. |
| H2. El indicador de progreso evita que la persona repita la búsqueda. | T3 | ¿Interpreta la barra y espera sin pulsar de nuevo? | Ningún participante repite la búsqueda; al menos 80% explica correctamente el estado. |
| H3. El porcentaje, la etiqueta y la explicación permiten priorizar rápido. | T4 | ¿Elige a un candidato y justifica con la evidencia? | Tiempo de decisión menor a 2 minutos; al menos 80% cita el nivel o un fragmento del CV. |
| H4. La distinción "no evidenciado" se entiende como "el documento no lo menciona". | T4 | ¿Interpreta "no evidenciado" como ausencia en el documento y no como ausencia en el candidato? | Al menos 80% la interpreta correctamente. |
| H5. Encontrar la hoja de vida original es inmediato. | T5 | ¿Encuentra el enlace sin ayuda? | Éxito de al menos 90% y tiempo menor a 30 segundos. |
| H6. Preseleccionar y exportar se hace sin ayuda. | T6 | ¿Encuentra cómo preseleccionar y exportar? | Éxito de al menos 90% y menos de 1 error por participante. |
| H7. El mensaje de "sin candidatos" lleva a una acción útil. | T8 | ¿Entiende qué hacer después (ajustar los criterios)? | Al menos 80% propone ajustar o flexibilizar los criterios. |
| H8. La experiencia general es aceptable. | T1 a T10 | ¿Qué tan fácil les resultó usar BeeMatch? | Puntaje SUS de 85 o más (meta del equipo). |

### Desarrollo del MVP (Sprint 2)

#### Cumplimiento funcional

| Historia de usuario | Responsable | Pull request integrado (`gh pr list`) | Pruebas automáticas que pasan |
|---|---|---|---|
| HU-01 Inicio de sesión con credenciales corporativas | Juan José Álvarez | #46 (18/10/2026) | 11 |
| HU-02 Cierre de sesión seguro | Juan José Álvarez | #46 (18/10/2026) | 6 |
| HU-03 Creación y gestión de usuarios | Juan José Álvarez | #46 (18/10/2026) | 20 |
| HU-04 Asignación de roles y permisos | Viviana Arango | #50 (21/10/2026) | 23 |
| HU-10 Validación de campos obligatorios | Helen Sanabria | #47 (20/10/2026) | 28 |
| HU-19 Explicación de las coincidencias | Helen Sanabria | #47 (20/10/2026) | 10 |
| HU-20 Visualización del nivel de afinidad | Jose Barrientos | #49 (21/10/2026) | 10 |
| HU-21 Consulta de la ubicación de la hoja de vida | Jeronimo Rodriguez | #48 (21/10/2026) | 26 |
| HU-22 Indicador de progreso durante el análisis | Jeronimo Rodriguez | #48 (21/10/2026) | 18 |
| HU-23 Mensaje cuando no se encuentran candidatos afines | Jose Barrientos | #49 (21/10/2026) | 6 |
| HU-26 Manejo de errores del repositorio o de la IA | Viviana Arango | #50 (21/10/2026) | 8 |

#### Gestión técnica del desarrollo

- **Estrategia de ramas.** Una rama por integrante (`juanjobranch`, `helenbranch`, `jerobranch`, `josebranch`, `vivibranch`), un pull request por historia hacia `development`, y `main` para lo entregado.
- **Pull requests del sprint** (`gh pr list`): #46 (18/10/2026, Juan José), #47 (20/10/2026, Helen), #48, #49 y #50 (21/10/2026, Jerónimo, Jose y Viviana) y #51 (21/10/2026, `development` a `main`).
- **Integración.** Al unir las ramas aparecieron conflictos de texto en `Candidato.tsx`, `Resultados.tsx`, `busqueda_service.py` y `busqueda_worker.py`, y fallos entre historias; se corrigieron en el commit `d672aa3`, con pruebas nuevas.
- **Repositorio.** Contiene el código del MVP: 7.464 líneas de Python en `backend/`, 3.875 líneas de TypeScript en `frontend/src`, 8 routers de API y 11 pantallas (`wc -l`, `ls`). Hay 68 commits en `development`, 28 de ellos desde el 23/09/2026 (`git shortlog`).
- **Calidad.** 304 pruebas automáticas, 79% de cobertura del backend, Ruff y ESLint (ver "Pruebas Automáticas de Software").
- **Infraestructura.** `docker-compose.yml` define PostgreSQL con pgvector, Redis, API, worker y frontend. El `README.md` documenta cómo levantar Redis y el worker.
- **Backlog.** `gh issue list`: 31 issues abiertos y ninguno cerrado, sin hitos de sprint. [PENDIENTE: cerrar los issues de las historias implementadas y asignarlos a su sprint]. Los issues #27 a #31 aparecen duplicados o de prueba: [PENDIENTE: decidir si se cierran].
- **Documentos de entregas anteriores.** El `README.md` todavía describe OneDrive como origen (4 menciones), y el origen real de este MVP es Google Drive: [PENDIENTE: actualizarlo].
