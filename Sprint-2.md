## **Ceremonias**

### 18/20/2026: Reunión del equipo de desarrollo de BeeMatch

<img width="1200" height="500" alt="WhatsApp Image 2026-10-18 at 11 17 44" src="https://github.com/user-attachments/assets/8f458c40-a74f-45be-83f1-5fa88a77163c" />

_Reunión de seguimiento para el sprint 2._

### 21/20/2026: Reunión con cliente **Bee Consultoría & Negocios**

<img width="1200" height="500" alt="WhatsApp Image 2026-10-21 at 15 33 52" src="https://github.com/user-attachments/assets/e1d0016c-1fec-4290-8262-bc72b724e055" />

_Reunión de seguimiento para el sprint 2._

# **Entregable: Sprint 2**

**Objetivo del sprint:** iterar y mejorar el MVP. El Sprint 2 agrega acceso seguro con roles (HU-01 a HU-04), búsquedas validadas con progreso visible (HU-10, HU-22), resultados explicables y priorizados (HU-19, HU-20, HU-21, HU-23) y manejo claro de errores (HU-26), además de la cola de trabajos con Redis.

**Periodo:** 23/09/2026 a 23/10/2026. **Historias:** 11.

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

**Supuestos del presupuesto.** Las cifras de esta sección son **estimaciones del equipo**, no costos facturados, y deben validarse con Bee antes de usarse como compromiso. Moneda: pesos colombianos (COP). Tasa de referencia: 1 USD = 4.000 COP. Horas: 5 integrantes durante 12 semanas de desarrollo efectivo a 10 horas semanales (120 horas por integrante). Costo por hora de un desarrollador junior: 25.000 COP.

#### Presupuesto Pre-Operación

| RUBROS | UNIDAD | COSTO UNITARIO | CANTIDAD | SUBTOTAL |
|---|---|---|---|---|
| **PERSONAL** | | | | **15.000.000** |
| Backend (Juan José Álvarez) | hora | 25.000 | 120 | 3.000.000 |
| Frontend (Viviana Arango) | hora | 25.000 | 120 | 3.000.000 |
| UX (Helen Sanabria) | hora | 25.000 | 120 | 3.000.000 |
| Scrum Master (Jose Barrientos) | hora | 25.000 | 120 | 3.000.000 |
| Tester (Jerónimo Rodríguez) | hora | 25.000 | 120 | 3.000.000 |
| **EQUIPOS** | | | | **1.200.000** |
| Uso de computador personal durante el proyecto (aporte del equipo) | equipo-mes | 80.000 | 15 | 1.200.000 |
| **LICENCIAS** | | | | **20.000** |
| API de OpenAI: crédito prepago (consumo real en desarrollo: 417.288 tokens en 52 solicitudes, menos de 0,30 USD) | USD | 4.000 | 5 | 20.000 |
| Docker Desktop, GitHub, Google Cloud (cuenta de servicio de Drive), Redis y PostgreSQL (software libre o plan gratuito) | licencia | 0 | 1 | 0 |
| **ACTIVOS DIGITALES** | | | | **348.000** |
| Servidor de pruebas (2 vCPU, 4 GB) | mes | 96.000 | 3 | 288.000 |
| Dominio corporativo de prueba | año | 60.000 | 1 | 60.000 |
| **TRANSPORTE** | | | | **120.000** |
| Desplazamientos a reuniones presenciales con el cliente | viaje | 12.000 | 10 | 120.000 |
| **REGISTRO DE PROPIEDAD INTELECTUAL** | | | | **400.000** |
| Asesoría para definir la titularidad y registrar el software | servicio | 400.000 | 1 | 400.000 |
| **PUBLICIDAD** | | | | **0** |
| Herramienta de uso interno: no requiere publicidad | n/a | 0 | 0 | 0 |
| **TOTAL** | | | | **17.088.000** |

#### Presupuesto de la Operación

Costos mensuales estimados una vez BeeMatch esté en uso interno en Bee.

##### Costos Fijos

| Rubro | Valor mensual (COP) |
|---|---|
| Servidor de aplicación: API, worker y Redis (2 vCPU, 4 GB; 24 USD) | 96.000 |
| Base de datos PostgreSQL con pgvector (15 USD) | 60.000 |
| Respaldo y monitoreo básico (5 USD) | 20.000 |
| Dominio y certificado TLS (60.000 al año, certificado gratuito) | 5.000 |
| Soporte y mantenimiento (8 horas al mes a 25.000) | 200.000 |
| Google Drive API (cuenta de servicio de solo lectura) | 0 |
| **Total costos fijos** | **381.000** |

##### Costos Variables

| Rubro | Valor por unidad o cliente |
|---|---|
| Búsqueda de candidatos con IA (~30.000 tokens con `gpt-4o-mini`: entrada 0,15 USD por millón y salida 0,60 USD por millón) | ~25 COP por búsqueda (~0,006 USD) |
| Vectorización de una hoja de vida nueva (`text-embedding-3-small`, 0,02 USD por millón de tokens) | menos de 1 COP por hoja de vida |
| Consultas a Google Drive | 0 |

**Lectura del costo de IA.** En desarrollo se consumieron 417.288 tokens en 52 solicitudes a OpenAI. Aplicando las tarifas públicas de `gpt-4o-mini` y `text-embedding-3-small`, eso cuesta entre 0,06 USD (todo como entrada) y 0,25 USD (todo como salida), es decir, menos de 1.000 COP. Con 200 búsquedas al mes el costo de IA sería cercano a 5.000 COP: **la IA es el costo menos relevante; el peso de la operación está en el servidor y el soporte.** Las tarifas deben verificarse en la página de precios del proveedor antes de presupuestar.

**Contraste con el beneficio.** Con un supuesto de 40 solicitudes al mes y 30 minutos ahorrados por solicitud, se liberan 20 horas mensuales del área de Talento Humano, equivalentes a 500.000 COP a 25.000 COP la hora, frente a un costo operativo cercano a 382.000 COP al mes.

### **Sección 5: Riesgos**

#### Inventario de Riesgos

| Código | Riesgo | Descripción |
|---|---|---|
| R1 | Acceso al tenant de Microsoft de Bee | Bee no habilita el registro de la aplicación, de modo que no se conecta OneDrive ni el inicio de sesión corporativo con Entra ID. Ya ocurrió en el Sprint 1 y se resolvió usando Google Drive. |
| R2 | Falla o revocación de la clave de la API de OpenAI | La clave se revoca, vence o se agota el crédito y la búsqueda deja de funcionar. Ocurrió durante el Sprint 2: OpenAI respondió 401 y las búsquedas terminaron en error. |
| R3 | Tratamiento de datos personales | Las hojas de vida contienen datos personales (Ley 1581 de 2012) y su texto viaja a un servicio de IA externo; un incumplimiento tendría sanciones y daño reputacional. |
| R4 | Caída del servidor, de Redis o del worker | Una interrupción deja el sistema sin atender búsquedas o con tareas sin procesar. |
| R5 | Afirmaciones de la IA no sustentadas | El modelo atribuye a un candidato una habilidad que su hoja de vida no menciona y el reclutador decide con información falsa. |
| R6 | Hojas de vida que no se pueden leer | Documentos escaneados como imagen, protegidos o corruptos quedan sin indexar y el candidato no aparece en los resultados. |
| R7 | Choques de integración entre ramas | Cinco personas desarrollan en paralelo y las historias se pisan al unirse. Ocurrió en el Sprint 2: roles sin renovar, resultados visibles entre usuarios y pruebas incompatibles. |
| R8 | Filtración de credenciales | El archivo `.env` o el JSON de la cuenta de servicio de Google terminan en el repositorio o en manos no autorizadas. |
| R9 | Baja adopción por desconfianza en el ranking | Los reclutadores no confían en el porcentaje de afinidad y siguen revisando a mano. |
| R10 | Ausencia de un integrante en la sustentación | La sustentación es obligatoria: quien no asiste obtiene 0,0 en la nota del sprint. |

#### Matriz de Probabilidad e Impacto

| PROBABILIDAD \ IMPACTO | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
|---|---|---|---|---|---|
| **Seguro** | Riesgo Bajo | Riesgo Moderado | Riesgo Alto | Riesgo Extremo | Riesgo Extremo |
| **Muy Probable** | Riesgo Mínimo | Riesgo Bajo | Riesgo Moderado | Riesgo Moderado | Riesgo Extremo |
| **Posible** | Riesgo Mínimo | Riesgo Bajo | Riesgo Moderado | Riesgo Moderado | Riesgo Alto |
| **Poco Probable** | Riesgo Mínimo | Riesgo Bajo | Riesgo Bajo | Riesgo Moderado | Riesgo Alto |
| **Raro** | Riesgo Mínimo | Riesgo Mínimo | Riesgo Bajo | Riesgo Moderado | Riesgo Alto |

_Ubicación de cada riesgo del inventario en la matriz:_

| Código | Probabilidad | Impacto | Nivel de riesgo |
|---|---|---|---|
| R1 | Muy Probable | Moderado | Riesgo Moderado |
| R2 | Posible | Crítico | Riesgo Moderado |
| R3 | Poco Probable | Catastrófico | Riesgo Alto |
| R4 | Posible | Moderado | Riesgo Moderado |
| R5 | Posible | Crítico | Riesgo Moderado |
| R6 | Muy Probable | Marginal | Riesgo Bajo |
| R7 | Muy Probable | Moderado | Riesgo Moderado |
| R8 | Poco Probable | Crítico | Riesgo Moderado |
| R9 | Posible | Moderado | Riesgo Moderado |
| R10 | Posible | Crítico | Riesgo Moderado |

#### Matriz RACI

R: Responsible (ejecuta), A: Accountable (responde por el resultado), C: Consulted (se le consulta), I: Informed (se le informa). **PO:** Product Owner, persona del área de Talento Humano de Bee (por confirmar). **SM:** Jose Barrientos. **TL:** Juan José Álvarez, responsable técnico por ser el desarrollador de backend. **Stakeholder:** Bee Consultoría y Negocios.

| Actividad de gestión de riesgos | Product Owner (PO) | Scrum Master (SM) | Tech Lead (TL) | Stakeholder |
|---|---|---|---|---|
| 1. Identificar riesgos | A | R | C | I |
| 2. Evaluar probabilidad e impacto | C | A | R | I |
| 3. Definir estrategias de mitigación | A | C | R | C |
| 4. Ejecutar las mitigaciones técnicas | I | I | A/R | I |
| 5. Monitorear los riesgos en cada sprint | I | A/R | C | I |
| 6. Aceptar o escalar un riesgo | A | R | C | C |

#### Estrategias de Mitigación

| Código | Riesgo | Estrategia de mitigación | Responsable |
|---|---|---|---|
| R1 | Acceso al tenant de Microsoft | El repositorio de documentos está detrás de una interfaz común, con Google Drive y OneDrive como implementaciones intercambiables: conectar OneDrive es configuración y no cambia el código. Solicitar al administrador de Bee el registro de la aplicación. | Tech Lead y Stakeholder |
| R2 | Clave de OpenAI | La clave vive solo en `.env` (ignorado por Git). Si el proveedor la rechaza, el sistema lo informa con el motivo real ("Revisa EMBEDDING_API_KEY") y deja la solicitud disponible para reintentar. Monitorear el crédito y rotar la clave desde el panel del proveedor. | Tech Lead |
| R3 | Datos personales | Los documentos no se copian: se guarda el texto indexado y la referencia al archivo; el acceso al repositorio es de solo lectura; los resultados se restringen por rol. Pedir a Bee su política de tratamiento de datos y el visto bueno para el uso del servicio de IA. | Product Owner y Tech Lead |
| R4 | Caída de servidor, Redis o worker | La cola de Redis conserva las tareas si el servidor se reinicia. Si Redis o el worker no están, el trabajo corre dentro de la API y el sistema sigue funcionando. Al arrancar, el log indica en qué modo está. | Tech Lead |
| R5 | Afirmaciones sin sustento | Regla de producto obligatoria: toda coincidencia cita el fragmento del CV; sin fragmento se degrada a "no evidenciado". Aviso permanente de que la decisión final es del reclutador. | Tech Lead y UX |
| R6 | CV ilegibles | Los documentos que no se pueden procesar se marcan como "no procesables" y se cuentan en cada análisis, sin detener el proceso. Pedir a Bee los originales en PDF con texto. | Tester |
| R7 | Choques de integración | Una rama por integrante, pull request por historia hacia `development` y revisión de la integración completa con la suite de pruebas antes de cada entrega. Pendiente: ejecutar las pruebas automáticamente en cada pull request y bloquear el merge si fallan. | Scrum Master y Tester |
| R8 | Filtración de credenciales | `.env` y el JSON de la cuenta de servicio están en `.gitignore`; las credenciales de la conexión se guardan cifradas en la base de datos; nunca se imprimen en bitácoras. | Tech Lead |
| R9 | Baja adopción | Cada recomendación muestra su evidencia y el nivel de afinidad con color y etiqueta; pruebas de usabilidad con usuarios reales de Bee en el Sprint 3. | UX y Product Owner |
| R10 | Ausencia en la sustentación | Todos los integrantes presentan sus historias con el mismo formato; confirmar asistencia con anticipación y definir un suplente por tema. | Scrum Master |

### Casos de Prueba

**Cómo leer esta sección.** El **resultado obtenido** de los casos marcados *Automatizada* es real: corresponde a la ejecución de la suite del proyecto con `pytest` (304 pruebas recopiladas: 301 pasan y 3 se omiten, ejecutadas en el repositorio integrado). Los casos marcados *Manual* requieren recorrer la interfaz en el navegador y su resultado y su evidencia se registran al ejecutarlos; mientras tanto quedan como *Por ejecutar*. Las capturas se marcan como **[CAPTURA PENDIENTE]**.

#### **HU-01: Inicio de sesión con credenciales corporativas**

| ID de Caso | Escenario | Pasos de Prueba | Resultado Esperado | Resultado Obtenido | Estatus | Comentarios |
|---|---|---|---|---|---|---|
| HU-01-CP1 | Inicio de sesión con credenciales correctas. Se muestra el nombre y el rol. | 1. Abrir la pantalla de inicio de sesión.<br>2. Ingresar un correo corporativo y su contraseña.<br>3. Iniciar sesión. | Se muestra la pantalla principal con el nombre y el rol del usuario. | `test_hu01_criterio1_autentica_con_usuario_y_contrasena` y `test_hu01_criterio2_devuelve_nombre_y_rol_para_la_pantalla_principal` pasan. | PASS (Automatizada) | La visualización en pantalla queda por verificar en el navegador. |
| HU-01-CP2 | Credenciales incorrectas: clave errada, correo inexistente y cuenta inactiva. | 1. Ingresar una contraseña errada.<br>2. Ingresar un correo que no existe.<br>3. Ingresar la cuenta de un usuario inactivo. | En los tres casos el mensaje es "Usuario o contraseña incorrectos", sin indicar cuál dato falló. | `test_hu01_criterio3_mensaje_unico_sin_indicar_que_dato_fallo` (2 variantes) y `test_hu01_criterio3_cuenta_inactiva_recibe_el_mismo_mensaje` pasan. | PASS (Automatizada) | |
| HU-01-CP3 | Bloqueo temporal tras 5 intentos fallidos. | 1. Fallar la contraseña 5 veces con el mismo correo.<br>2. Intentar de nuevo con la contraseña correcta.<br>3. Esperar 15 minutos (o vencer el bloqueo).<br>4. Probar con otro usuario y con un correo que no existe. | El acceso se bloquea 15 minutos, incluso con la clave correcta. Pasado el plazo vuelve a funcionar. No afecta a otros usuarios y aplica también a correos inexistentes. | Pasan las 5 pruebas `test_hu01_criterio4_*`: bloqueo a los 5 intentos, duración de 15 minutos, correos inexistentes, reinicio tras acceso correcto y aislamiento entre usuarios. | PASS (Automatizada) | El bloqueo se cuenta por correo, aunque no exista la cuenta, para no revelar qué correos están registrados. |
| HU-01-CP4 | Acceso a una URL interna sin haber iniciado sesión. | 1. Cerrar sesión o abrir una ventana privada.<br>2. Escribir la dirección de una pantalla interna, por ejemplo `/historial`. | El sistema redirige al inicio de sesión. | `test_hu01_criterio5_sin_sesion_la_api_rechaza_las_rutas_internas` pasa (la API responde 401). | PASS (Automatizada) / Manual: Por ejecutar | La redirección visual la hace el frontend a partir de ese 401. |

#### Trazabilidad de criterios de aceptación

| Criterio de Aceptación | Caso de Prueba | Evidencia |
|---|---|---|
| El usuario puede autenticarse ingresando usuario y contraseña corporativos. | HU-01-CP1 | Evidencia CP1 |
| Al ingresar credenciales correctas se muestra la pantalla principal con el nombre y rol del usuario. | HU-01-CP1 | Evidencia CP1 |
| Si las credenciales son incorrectas se muestra el mensaje "Usuario o contraseña incorrectos" sin indicar cuál dato falló. | HU-01-CP2 | Evidencia CP2 |
| Después de 5 intentos fallidos el acceso se bloquea temporalmente por 15 minutos. | HU-01-CP3 | Evidencia CP3 |
| Si el usuario no ha iniciado sesión e intenta acceder a una URL interna, es redirigido al inicio de sesión. | HU-01-CP4 | Evidencia CP4 |

#### Evidencias

- **Evidencia CP1:** [CAPTURA PENDIENTE: pantalla principal con el nombre y el rol visibles arriba a la derecha]
- **Evidencia CP2:** [CAPTURA PENDIENTE: mensaje "Usuario o contraseña incorrectos"]
- **Evidencia CP3:** [CAPTURA PENDIENTE: aviso de bloqueo temporal tras el quinto intento]
- **Evidencia CP4:** [CAPTURA PENDIENTE: redirección a la pantalla de inicio de sesión]

#### **HU-02: Cierre de sesión seguro**

| ID de Caso | Escenario | Pasos de Prueba | Resultado Esperado | Resultado Obtenido | Estatus | Comentarios |
|---|---|---|---|---|---|---|
| HU-02-CP1 | La opción "Cerrar sesión" está disponible en cualquier pantalla y redirige al inicio. | 1. Iniciar sesión.<br>2. Recorrer varias pantallas y verificar que la opción esté visible.<br>3. Pulsar "Cerrar sesión". | La opción aparece en todas las pantallas y al usarla se llega a la pantalla de inicio de sesión. | Por ejecutar en el navegador. | Por ejecutar (Manual) | La opción está en la barra lateral, común a todas las pantallas autenticadas. |
| HU-02-CP2 | El cierre de sesión queda registrado. | 1. Iniciar sesión.<br>2. Cerrar sesión.<br>3. Consultar la bitácora. | Queda una entrada `LOGOUT` del usuario. | `test_hu02_el_cierre_de_sesion_queda_en_la_bitacora` pasa. | PASS (Automatizada) | |
| HU-02-CP3 | Después de cerrar sesión, el botón "atrás" no muestra datos de candidatos. | 1. Entrar a los resultados de una búsqueda.<br>2. Cerrar sesión.<br>3. Pulsar el botón "atrás" del navegador. | No se muestra información de candidatos; se vuelve al inicio de sesión. | Por ejecutar en el navegador. | Por ejecutar (Manual) | El cierre usa `replace` en el historial y la pantalla vuelve a comprobar la sesión al restaurarse desde la caché. |
| HU-02-CP4 | La sesión se cierra tras 30 minutos de inactividad. | 1. Iniciar sesión.<br>2. Dejar el sistema inactivo (o forzar la inactividad desde la consola del navegador).<br>3. Esperar el cierre. | La sesión se cierra y se avisa el motivo. El servidor también rechaza el token vencido. | `test_hu02_criterio4_la_sesion_dura_treinta_minutos`, `test_hu02_criterio4_un_token_inactivo_mas_de_treinta_minutos_se_rechaza` y `test_hu02_criterio4_renovar_entrega_un_token_valido_y_alarga_la_sesion` pasan. | PASS (Automatizada) / Aviso en pantalla: Por ejecutar | El aviso de inactividad lo muestra el frontend; el servidor garantiza que el token dura 30 minutos y que una cuenta inactivada no puede renovar. |

#### Trazabilidad de criterios de aceptación

| Criterio de Aceptación | Caso de Prueba | Evidencia |
|---|---|---|
| La opción "Cerrar sesión" está disponible desde cualquier pantalla de la aplicación. | HU-02-CP1 | Evidencia CP1 |
| Al cerrar sesión el sistema finaliza la sesión y redirige a la pantalla de inicio. | HU-02-CP1, HU-02-CP2 | Evidencia CP1 |
| Después de cerrar sesión no se puede acceder a información de candidatos con el botón atrás del navegador. | HU-02-CP3 | Evidencia CP3 |
| La sesión se cierra automáticamente tras 30 minutos de inactividad notificando el motivo. | HU-02-CP4 | Evidencia CP4 |

#### Evidencias

- **Evidencia CP1:** [CAPTURA PENDIENTE: barra lateral con "Cerrar sesión" en dos pantallas distintas y la pantalla de inicio de sesión posterior]
- **Evidencia CP3:** [CAPTURA PENDIENTE: botón "atrás" tras cerrar sesión, sin datos visibles]
- **Evidencia CP4:** [CAPTURA PENDIENTE: aviso "Tu sesión se cerró tras 30 minutos de inactividad"]

#### **HU-03: Creación y gestión de usuarios**

| ID de Caso | Escenario | Pasos de Prueba | Resultado Esperado | Resultado Obtenido | Estatus | Comentarios |
|---|---|---|---|---|---|---|
| HU-03-CP1 | El administrador registra un usuario con nombre, correo corporativo y rol, y queda habilitado de inmediato. | 1. Entrar como administrador.<br>2. Ir a "Usuarios" y crear un usuario.<br>3. Iniciar sesión con ese usuario. | El usuario aparece en la lista y puede iniciar sesión sin pasos adicionales. | `test_hu03_criterio1_el_administrador_registra_usuario_con_nombre_correo_y_rol` y `test_hu03_criterio2_el_usuario_creado_inicia_sesion_de_inmediato` pasan. | PASS (Automatizada) | |
| HU-03-CP2 | Inactivar un usuario impide el acceso y conserva su historial. | 1. Inactivar a un usuario con sesión abierta.<br>2. Intentar iniciar sesión con él.<br>3. Usar la sesión que ya tenía. | No puede iniciar sesión ni usar su sesión previa; su registro sigue existiendo. | `test_hu03_criterio3_inactivar_impide_el_acceso_y_conserva_el_historial` pasa. | PASS (Automatizada) | La cuenta se desactiva, no se borra, para conservar la trazabilidad. |
| HU-03-CP3 | Correo duplicado y dominio corporativo. | 1. Crear un usuario con un correo ya registrado.<br>2. Crear o editar un usuario con un correo de otro dominio. | Se muestra el aviso de usuario duplicado. Los correos que no son del dominio corporativo se rechazan. | `test_hu03_criterio4_correo_duplicado_muestra_mensaje`, `test_hu03_editar_a_un_correo_ya_usado_avisa_duplicado` y `test_hu03_el_correo_debe_ser_del_dominio_corporativo` pasan. | PASS (Automatizada) | |
| HU-03-CP4 | Coordinador y Director no ven el módulo de gestión de usuarios. | 1. Entrar como Coordinador y como Director.<br>2. Revisar el menú e intentar entrar a `/usuarios`. | No aparece "Usuarios" en el menú y la ruta redirige. La API responde 403. | `test_hu03_criterio5_coordinador_y_director_no_acceden_a_la_gestion` pasa para ambos roles. | PASS (Automatizada) / Menú: Por ejecutar | |
| HU-03-CP5 | Autorregistro con aprobación y jerarquía de la superusuaria. | 1. Registrarse desde "Crear cuenta".<br>2. Intentar iniciar sesión.<br>3. Aprobar la cuenta como administrador.<br>4. Intentar editar a la superusuaria como administrador. | La cuenta queda pendiente y no entra hasta ser aprobada. Un administrador no puede modificar a la superusuaria; ella sí puede nombrar y revocar administradores. | Pasan `test_hu03_autorregistro_*`, `test_hu03_un_administrador_aprueba_un_registro_y_asigna_el_rol` y las pruebas de jerarquía de la superusuaria. | PASS (Automatizada) | Funcionalidad adicional definida por el equipo: una superusuaria (Diana) administra las cuentas y no puede ser modificada por otros administradores. Por validar con Bee. |

#### Trazabilidad de criterios de aceptación

| Criterio de Aceptación | Caso de Prueba | Evidencia |
|---|---|---|
| El administrador puede registrar un usuario con nombre, correo corporativo y rol. | HU-03-CP1 | Evidencia CP1 |
| El usuario creado queda habilitado para iniciar sesión inmediatamente. | HU-03-CP1 | Evidencia CP1 |
| Al inactivar un usuario se le impide el acceso conservando su historial de solicitudes. | HU-03-CP2 | Evidencia CP2 |
| Si el correo ya está registrado el sistema muestra un mensaje de usuario duplicado. | HU-03-CP3 | Evidencia CP3 |
| Los roles Coordinador y Director no visualizan el módulo de gestión de usuarios. | HU-03-CP4 | Evidencia CP4 |

HU-03-CP5 no cubre un criterio de aceptación; respalda el autorregistro y la jerarquía de la superusuaria.

#### Evidencias

- **Evidencia CP1:** [CAPTURA PENDIENTE: formulario "Nuevo usuario" y el usuario creado en la lista]
- **Evidencia CP2:** [CAPTURA PENDIENTE: usuario inactivo en la lista y rechazo al iniciar sesión]
- **Evidencia CP3:** [CAPTURA PENDIENTE: aviso de correo duplicado]
- **Evidencia CP4:** [CAPTURA PENDIENTE: menú de un Coordinador sin la opción "Usuarios"]

#### **HU-04: Asignación de roles y permisos**

| ID de Caso | Escenario | Pasos de Prueba | Resultado Esperado | Resultado Obtenido | Estatus | Comentarios |
|---|---|---|---|---|---|---|
| HU-04-CP1 | Asignar uno de los tres roles a un usuario. | 1. Entrar como administrador.<br>2. En "Usuarios", cambiar el rol de una cuenta a Coordinador, Director o Administrador. | El rol queda guardado. Solo la superusuaria puede dar o quitar el rol de administrador. | `test_hu03_la_superusuaria_nombra_administradores`, `test_hu03_un_administrador_no_otorga_el_rol_de_administrador` y `test_hu03_un_administrador_aprueba_un_registro_y_asigna_el_rol` pasan. | PASS (Automatizada) | |
| HU-04-CP2 | El permiso del rol se aplica en el siguiente inicio de sesión. | 1. Con un usuario conectado, cambiar su rol.<br>2. Verificar que su sesión actual conserva el rol.<br>3. Renovar o volver a iniciar sesión. | La sesión en curso conserva el rol; el token renovado trae el rol nuevo. | `test_el_rol_del_token_se_conserva_durante_la_sesion` y `test_hu04_criterio2_al_renovar_la_sesion_llega_el_rol_nuevo` pasan. | PASS (Automatizada) | El cambio llega como máximo a los 5 minutos de actividad. Desactivar una cuenta corta el acceso al instante. |
| HU-04-CP3 | El Coordinador solo ve solicitudes y candidatos propios. | 1. Entrar como un Coordinador.<br>2. Intentar abrir la solicitud o los resultados de otro usuario. | Se niega el acceso (403). Ve solo su propio trabajo. | `test_coordinador_no_puede_acceder_a_solicitud_ajena`, `test_coordinador_no_puede_operar_sobre_solicitud_ajena` y `test_hu04_un_coordinador_no_ve_los_resultados_de_otro` pasan. | PASS (Automatizada) / Menú: Por ejecutar | El menú del Coordinador muestra solo Nueva búsqueda y Candidatos. |
| HU-04-CP4 | El Director ve además el historial completo del área. | 1. Entrar como Director y como Coordinador.<br>2. Consultar el historial de solicitudes. | El Director ve el historial completo; el Coordinador recibe 403. | `test_director_puede_consultar_historial_completo`, `test_coordinador_no_puede_consultar_historial_completo` y `test_hu04_los_roles_con_vista_del_area_ven_resultados_ajenos` pasan. | PASS (Automatizada) | |
| HU-04-CP5 | El sistema impide dejar la aplicación sin administrador activo. | 1. Intentar inactivar al último administrador.<br>2. Intentar quitarle el rol. | Ambas operaciones se rechazan. | `test_no_se_puede_desactivar_al_ultimo_administrador` y `test_no_se_puede_quitar_el_rol_al_ultimo_administrador` pasan. | PASS (Automatizada) | |

#### Trazabilidad de criterios de aceptación

| Criterio de Aceptación | Caso de Prueba | Evidencia |
|---|---|---|
| El administrador puede asignar uno de los tres roles definidos a cada usuario. | HU-04-CP1 | Evidencia CP1 |
| Los permisos del rol se aplican en el siguiente inicio de sesión del usuario. | HU-04-CP2 | Evidencia CP2 |
| El rol Coordinador solo visualiza los módulos de registro de solicitudes y consulta de candidatos. | HU-04-CP3 | Evidencia CP3 |
| El rol Director visualiza adicionalmente el historial completo de solicitudes del área. | HU-04-CP4 | Evidencia CP4 |
| El sistema impide dejar la aplicación sin ningún usuario Administrador activo. | HU-04-CP5 | Evidencia CP5 |

#### Evidencias

- **Evidencia CP1:** [CAPTURA PENDIENTE: cambio de rol en la lista de usuarios]
- **Evidencia CP2:** [CAPTURA PENDIENTE: menú del usuario antes y después de volver a entrar]
- **Evidencia CP3:** [CAPTURA PENDIENTE: menú del Coordinador y acceso negado a una solicitud ajena]
- **Evidencia CP4:** [CAPTURA PENDIENTE: menú del Director con "Historial"]
- **Evidencia CP5:** [CAPTURA PENDIENTE: mensaje al intentar inactivar al último administrador]

#### **HU-10: Validación de campos obligatorios**

| ID de Caso | Escenario | Pasos de Prueba | Resultado Esperado | Resultado Obtenido | Estatus | Comentarios |
|---|---|---|---|---|---|---|
| HU-10-CP1 | Sin rol o sin descripción no se ejecuta la búsqueda y se indica el campo faltante. | 1. Dejar vacío el rol, la descripción o ambos (también con solo espacios).<br>2. Pulsar Buscar. | La búsqueda no se ejecuta y el mensaje nombra cada campo faltante. | Pasan las pruebas `test_hu10_criterio1_*` (identificación de campos faltantes, mensaje y rechazo en la API sin rol y sin descripción). | PASS (Automatizada) | |
| HU-10-CP2 | Años de experiencia: solo enteros positivos. | 1. Ingresar 0, un negativo, un decimal, texto o un valor sobre el máximo.<br>2. Ingresar 1, 5 o 50. | Se rechazan los valores no válidos; se aceptan los enteros positivos hasta 50; el campo sigue siendo opcional. | Pasan las pruebas `test_hu10_criterio2_*` (valores válidos, valores rechazados, campo opcional y rechazo al editar). | PASS (Automatizada) | |
| HU-10-CP3 | Los campos con error se resaltan visualmente. | 1. Pulsar Buscar con el formulario vacío.<br>2. Escribir una experiencia negativa. | Los campos con error se marcan en rojo y el foco va al primero. | Por ejecutar en el navegador. | Por ejecutar (Manual) | |
| HU-10-CP4 | Al corregir la información, la búsqueda se ejecuta normalmente. | 1. Completar el rol faltante.<br>2. Pulsar Buscar. | La búsqueda se ejecuta. | `test_hu10_criterio4_al_completar_el_rol_la_busqueda_se_ejecuta` pasa. | PASS (Automatizada) | |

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
- **Evidencia CP3:** [CAPTURA PENDIENTE: campos resaltados en rojo]
- **Evidencia CP4:** [CAPTURA PENDIENTE: búsqueda ejecutándose tras corregir]

#### **HU-19: Explicación de las coincidencias encontradas**

| ID de Caso | Escenario | Pasos de Prueba | Resultado Esperado | Resultado Obtenido | Estatus | Comentarios |
|---|---|---|---|---|---|---|
| HU-19-CP1 | El detalle incluye una explicación en lenguaje natural. | 1. Ejecutar una búsqueda.<br>2. Abrir el detalle de un candidato. | El detalle trae una explicación escrita de por qué se recomendó. | Pasan las pruebas `test_hu19_criterio1_*`. Ejecución real por API (21/10/2026): la búsqueda "Desarrollador backend con Java, Spring Boot y AWS" devolvió a un candidato con 100% y un resumen en lenguaje natural. | PASS (Automatizada y ejecución real por API) | |
| HU-19-CP2 | La explicación identifica tecnologías, frameworks y experiencia que coinciden. | 1. Abrir el detalle del candidato.<br>2. Revisar los requisitos encontrados. | Se listan el rol, la experiencia, las tecnologías y los frameworks que coinciden, cada uno con el fragmento del CV. | Pasan las pruebas `test_hu19_criterio2_*`. En la ejecución real por API los 5 requisitos (rol, 2+ años, Java, Spring Boot y AWS) salieron como encontrados, con su fragmento del CV. | PASS (Automatizada y ejecución real por API) | |
| HU-19-CP3 | Lo que no se encontró se indica como "no evidenciado". | 1. Buscar un requisito que el CV no menciona.<br>2. Abrir el detalle. | El requisito aparece como "no evidenciado": el documento no lo menciona. | Pasan las pruebas `test_hu19_criterio3_*` (requisito omitido por el modelo, sin duplicados, y coincidencia sin fragmento degradada). | PASS (Automatizada) | Regla de producto: nunca se afirma que el candidato no lo tiene. |
| HU-19-CP4 | El sistema muestra el aviso de que la decisión final corresponde al reclutador. | 1. Abrir el detalle de cualquier candidato. | Se ve el aviso "La decisión final corresponde al reclutador". | Por ejecutar en el navegador. | Por ejecutar (Manual) | |

#### Trazabilidad de criterios de aceptación

| Criterio de Aceptación | Caso de Prueba | Evidencia |
|---|---|---|
| El detalle de cada candidato incluye una explicación en lenguaje natural de las coincidencias con el perfil solicitado. | HU-19-CP1 | Evidencia CP1 |
| La explicación identifica qué tecnologías, frameworks y experiencia coinciden con lo solicitado. | HU-19-CP2 | Evidencia CP2 |
| Los requisitos solicitados que no se encontraron en la hoja de vida se indican explícitamente como no evidenciados. | HU-19-CP3 | Evidencia CP3 |
| El sistema muestra un aviso indicando que la decisión final corresponde al reclutador. | HU-19-CP4 | Evidencia CP4 |

#### Evidencias

- **Evidencia CP1:** [CAPTURA PENDIENTE: detalle del candidato con la explicación]
- **Evidencia CP2:** [CAPTURA PENDIENTE: requisitos encontrados con su fragmento del CV]
- **Evidencia CP3:** [CAPTURA PENDIENTE: requisitos "no evidenciados"]
- **Evidencia CP4:** [CAPTURA PENDIENTE: aviso de decisión final del reclutador]

#### **HU-20: Visualización del nivel de afinidad del candidato**

| ID de Caso | Escenario | Pasos de Prueba | Resultado Esperado | Resultado Obtenido | Estatus | Comentarios |
|---|---|---|---|---|---|---|
| HU-20-CP1 | Cada candidato muestra su afinidad en porcentaje. | 1. Ejecutar una búsqueda.<br>2. Revisar el listado de resultados. | Cada candidato muestra un porcentaje entre 0 y 100. | `test_el_porcentaje_siempre_queda_entre_0_y_100` y `test_la_api_entrega_cada_candidato_con_porcentaje_y_nivel_ordenados` pasan. | PASS (Automatizada) | |
| HU-20-CP2 | El listado se ordena de mayor a menor afinidad. | 1. Ejecutar una búsqueda con varios candidatos.<br>2. Revisar el orden. | Los candidatos van de mayor a menor porcentaje, aunque el modelo responda en desorden. | `test_el_reranker_ordena_de_mayor_a_menor_aunque_el_llm_responda_en_desorden` pasa. | PASS (Automatizada) | |
| HU-20-CP3 | El nivel se diferencia por color o etiqueta: Alta, Media o Baja. | 1. Revisar candidatos con distintos porcentajes.<br>2. Comparar con la leyenda. | Alta desde 85%, Media desde 70% y Baja por debajo; la leyenda de la interfaz coincide con esos cortes. | `test_cada_puntaje_cae_en_su_nivel` (6 valores frontera) y `test_los_cortes_coinciden_con_la_leyenda_de_la_interfaz` pasan. | PASS (Automatizada) / Colores: Por ejecutar | |

#### Trazabilidad de criterios de aceptación

| Criterio de Aceptación | Caso de Prueba | Evidencia |
|---|---|---|
| Cada candidato del listado muestra un indicador de afinidad expresado en porcentaje. | HU-20-CP1 | Evidencia CP1 |
| El listado se ordena de mayor a menor porcentaje de afinidad. | HU-20-CP2 | Evidencia CP2 |
| El indicador se diferencia visualmente por color o etiqueta según sea afinidad alta, media o baja. | HU-20-CP3 | Evidencia CP3 |

#### Evidencias

- **Evidencia CP1:** [CAPTURA PENDIENTE: listado con porcentajes]
- **Evidencia CP2:** [CAPTURA PENDIENTE: listado ordenado]
- **Evidencia CP3:** [CAPTURA PENDIENTE: etiquetas y colores de Alta, Media y Baja con la leyenda]

#### **HU-21: Consulta de la ubicación de la hoja de vida**

| ID de Caso | Escenario | Pasos de Prueba | Resultado Esperado | Resultado Obtenido | Estatus | Comentarios |
|---|---|---|---|---|---|---|
| HU-21-CP1 | El detalle muestra la ruta del archivo y el nombre del documento. | 1. Abrir el detalle de un candidato. | Se muestran el nombre del documento y su ruta legible, nunca el identificador interno de la carpeta. | `test_disponible_muestra_nombre_ruta_legible_y_enlace`, `test_la_ruta_nunca_muestra_el_id_de_la_carpeta_de_drive` y `test_el_api_responde_nombre_ruta_y_enlace_del_documento` pasan. Ejecución real por API (21/10/2026): el archivo del candidato respondió DISPONIBLE, con ruta y enlace. | PASS (Automatizada y ejecución real por API) | |
| HU-21-CP2 | Al seleccionar el enlace se abre la hoja de vida en una pestaña nueva. | 1. Pulsar "Ver hoja de vida" en el detalle. | El documento se abre en una pestaña nueva del navegador. | Por ejecutar en el navegador. | Por ejecutar (Manual) | |
| HU-21-CP3 | Si el documento fue movido o eliminado, se muestra un mensaje de que no está disponible. | 1. Mover o eliminar el archivo de la carpeta de Drive.<br>2. Abrir el detalle del candidato. | Se avisa que el archivo no está disponible y no se ofrece un enlace roto. | `test_movido_o_eliminado_dice_que_no_esta_disponible_y_no_ofrece_enlace` (movido y eliminado) y `test_el_api_avisa_cuando_el_archivo_ya_no_esta` pasan. | PASS (Automatizada) | Con una cuenta de servicio, Drive responde 404 igual para "eliminado" y "movido fuera de la carpeta compartida". |
| HU-21-CP4 | Un fallo de red o de credenciales no se confunde con un archivo eliminado. | 1. Simular un error de red o una credencial rechazada al consultar el archivo. | No se afirma que el archivo desapareció. | `test_una_caida_de_red_no_se_toma_por_archivo_eliminado`, `test_una_credencial_rechazada_no_se_toma_por_archivo_eliminado` y `test_si_el_origen_falla_no_se_dice_que_el_archivo_desaparecio` pasan. | PASS (Automatizada) | |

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
| HU-22-CP1 | Durante el análisis se muestra un indicador de progreso con un mensaje de estado. | 1. Lanzar una búsqueda.<br>2. Observar la pantalla de resultados mientras corre. | La barra avanza con etapas: sincronizando, buscando, analizando y listo. | `test_el_estado_publica_etapa_progreso_y_error` (4 estados) y `test_la_sincronizacion_del_repositorio_aparece_en_el_progreso` pasan. Ejecución real por API con Redis (21/10/2026): la búsqueda pasó de EN_COLA a "Sincronizando el repositorio" (5%), "Analizando los perfiles finalistas" (80%) y COMPLETADA (100%) en 12 segundos. | PASS (Automatizada y ejecución real por API) | La API responde 202 en menos de 0,1 segundos. |
| HU-22-CP2 | El botón de búsqueda permanece deshabilitado y no se duplica la búsqueda. | 1. Pulsar Buscar dos veces seguidas.<br>2. Revisar cuántas búsquedas se crearon. | Solo se crea una búsqueda y se devuelve la que está en curso. | `test_el_doble_clic_no_crea_dos_busquedas`, `test_si_la_solicitud_ya_se_analiza_se_devuelve_esa_busqueda` (2 estados) y `test_una_busqueda_abandonada_no_bloquea_la_solicitud_para_siempre` pasan. | PASS (Automatizada) / Botón: Por ejecutar | |
| HU-22-CP3 | Al finalizar, el indicador desaparece automáticamente. | 1. Esperar a que termine el análisis. | La barra desaparece y se muestran los resultados. | Por ejecutar en el navegador. | Por ejecutar (Manual) | |
| HU-22-CP4 | Cola de trabajos con y sin Redis. | 1. Ejecutar una búsqueda con Redis y worker.<br>2. Repetir con Redis sin worker. | Con worker, la tarea va a la cola; sin worker o sin Redis, corre dentro de la API y no queda esperando. | Pasan las 4 pruebas de `test_cola_redis.py`. Ejecución real (21/10/2026) en los dos modos. | PASS (Automatizada y ejecución real) | |

#### Trazabilidad de criterios de aceptación

| Criterio de Aceptación | Caso de Prueba | Evidencia |
|---|---|---|
| Durante el análisis se muestra un indicador de progreso con un mensaje de estado. | HU-22-CP1, HU-22-CP4 | Evidencia CP1 |
| El botón de búsqueda permanece deshabilitado mientras el análisis está en curso. | HU-22-CP2 | Evidencia CP2 |
| Al finalizar el análisis el indicador de progreso desaparece automáticamente. | HU-22-CP3 | Evidencia CP3 |

#### Evidencias

- **Evidencia CP1:** [CAPTURA PENDIENTE: barra de progreso con la etapa visible]
- **Evidencia CP2:** [CAPTURA PENDIENTE: botón deshabilitado durante el análisis]
- **Evidencia CP3:** [CAPTURA PENDIENTE: resultados mostrados al terminar]

#### **HU-23: Mensaje cuando no se encuentran candidatos afines**

| ID de Caso | Escenario | Pasos de Prueba | Resultado Esperado | Resultado Obtenido | Estatus | Comentarios |
|---|---|---|---|---|---|---|
| HU-23-CP1 | Ningún candidato supera el mínimo de afinidad. | 1. Ejecutar una búsqueda sin candidatos afines, por ejemplo "Chef pastelero con 30 años de experiencia". | La búsqueda termina sin candidatos y la solicitud queda con estado "Sin coincidencias". | `test_si_ningun_finalista_supera_el_umbral_la_solicitud_queda_sin_coincidencias` y `test_si_no_hay_ni_finalistas_la_solicitud_queda_sin_coincidencias` pasan. | PASS (Automatizada) | El mínimo de afinidad es 60%. |
| HU-23-CP2 | Se muestra el mensaje y la sugerencia de flexibilizar los criterios. | 1. Abrir los resultados de esa búsqueda. | Aparece "No se encontraron candidatos afines al perfil solicitado" y la sugerencia de ajustar los criterios. | Por ejecutar en el navegador. | Por ejecutar (Manual) | |
| HU-23-CP3 | La solicitud queda en el historial con estado "Sin coincidencias". | 1. Abrir el Historial.<br>2. Filtrar por "Sin coincidencias". | La solicitud aparece con ese estado y se puede abrir y ajustar. | `test_el_historial_filtra_por_sin_coincidencias_y_permite_abrir_los_resultados` y `test_el_dashboard_cuenta_las_solicitudes_sin_coincidencias` pasan. | PASS (Automatizada) | |
| HU-23-CP4 | Un fallo del servicio de IA no se registra como "Sin coincidencias". | 1. Provocar un error del servicio de IA. | La solicitud queda en error y no se confunde con una búsqueda sin resultados. | `test_una_falla_del_servicio_de_ia_no_se_registra_como_sin_coincidencias` y `test_con_un_solo_candidato_afin_la_solicitud_queda_procesada` pasan. | PASS (Automatizada) | |

#### Trazabilidad de criterios de aceptación

| Criterio de Aceptación | Caso de Prueba | Evidencia |
|---|---|---|
| Si ningún candidato supera el mínimo de afinidad se muestra el mensaje "No se encontraron candidatos afines al perfil solicitado". | HU-23-CP1, HU-23-CP2 | Evidencia CP2 |
| El sistema sugiere ajustar o flexibilizar los criterios de búsqueda. | HU-23-CP2 | Evidencia CP2 |
| La solicitud queda registrada en el historial con estado Sin coincidencias. | HU-23-CP3, HU-23-CP4 | Evidencia CP3 |

#### Evidencias

- **Evidencia CP2:** [CAPTURA PENDIENTE: mensaje de sin candidatos y sugerencia]
- **Evidencia CP3:** [CAPTURA PENDIENTE: Historial con la solicitud en estado "Sin coincidencias"]

#### **HU-26: Manejo de errores del repositorio o del servicio de IA**

| ID de Caso | Escenario | Pasos de Prueba | Resultado Esperado | Resultado Obtenido | Estatus | Comentarios |
|---|---|---|---|---|---|---|
| HU-26-CP1 | El repositorio de hojas de vida no responde. | 1. Provocar un fallo del repositorio antes de la búsqueda.<br>2. Revisar el mensaje. | Se muestra "No fue posible acceder al repositorio de hojas de vida. Contacte al administrador" y la búsqueda termina en error. | `test_error_repositorio_se_registra_y_actualiza_estados` y `test_error_repositorio_marca_busqueda_y_cierra_sesion` (3 variantes de error, incluida una falla de cifrado) pasan. | PASS (Automatizada) | |
| HU-26-CP2 | El servicio de IA no responde o excede el tiempo de espera. | 1. Provocar un fallo transitorio del servicio de IA. | Se muestra un aviso de servicio no disponible con la opción de reintentar. | `test_hu26_un_fallo_pasajero_invita_a_reintentar` pasa. | PASS (Automatizada) | |
| HU-26-CP3 | La solicitud no se pierde y queda disponible para reintentar. | 1. Provocar un error.<br>2. Volver a lanzar la búsqueda de la misma solicitud. | La solicitud queda en estado de error y se puede reintentar. | `test_una_busqueda_terminada_no_bloquea_una_nueva` (estado ERROR) pasa. Ejecución real (21/10/2026): con una clave de OpenAI rechazada, la búsqueda terminó en error con el motivo "El proveedor de embeddings rechazó la clave (401). Revisa EMBEDDING_API_KEY." y, una vez renovada la clave, la misma funcionalidad completó la búsqueda. | PASS (Automatizada y ejecución real) | |
| HU-26-CP4 | El error queda registrado en la bitácora con fecha, hora y tipo. | 1. Provocar un error.<br>2. Consultar la bitácora. | Hay una entrada `ERROR_SERVICIO` con la fecha, la hora y el tipo de error. | `test_hu26_todos_los_fallos_de_ia_quedan_en_la_bitacora` y `test_error_repositorio_se_registra_y_actualiza_estados` pasan. | PASS (Automatizada) | |
| HU-26-CP5 | Si reintentar no sirve, se dice el motivo real. | 1. Quitar la clave del servicio de IA o provocar un rechazo del modelo. | El mensaje explica el motivo (falta la clave, el modelo declinó) para que el administrador lo corrija. | `test_hu26_si_reintentar_no_ayuda_se_dice_el_motivo_real` (2 variantes) pasa. | PASS (Automatizada) | |

#### Trazabilidad de criterios de aceptación

| Criterio de Aceptación | Caso de Prueba | Evidencia |
|---|---|---|
| Si el repositorio no responde se muestra el mensaje "No fue posible acceder al repositorio de hojas de vida. Contacte al administrador". | HU-26-CP1 | Evidencia CP1 |
| Si el servicio de IA no responde o excede el tiempo de espera se muestra un mensaje de servicio no disponible con opción de reintentar. | HU-26-CP2, HU-26-CP5 | Evidencia CP2 |
| La solicitud registrada no se pierde y queda disponible para reintentar. | HU-26-CP3 | Evidencia CP3 |
| El error queda registrado en la bitácora con fecha, hora y tipo de error. | HU-26-CP4 | Evidencia CP4 |

#### Evidencias

- **Evidencia CP1:** [CAPTURA PENDIENTE: mensaje de repositorio no disponible]
- **Evidencia CP2:** [CAPTURA PENDIENTE: aviso de servicio de IA no disponible con el botón "Reintentar"]
- **Evidencia CP3:** [CAPTURA PENDIENTE: solicitud en estado de error disponible para reintentar]
- **Evidencia CP4:** [CAPTURA PENDIENTE: registro del error en la bitácora]

### Pruebas Automáticas de Software

Las pruebas viven en la carpeta `tests/` y se ejecutan con `pytest`. Ninguna sale a la red: Google Drive y OpenAI se simulan para que cualquier integrante las corra sin credenciales, y la base de datos es un SQLite temporal. Las que cubren acceso y permisos entran por la API real con sesiones y roles reales.

**Cifras (ejecución integrada de 23/10/2026):** 304 pruebas recopiladas, 301 pasan y 3 se omiten. **Cobertura de líneas del backend: 79%** (3.438 líneas, 722 sin cubrir), medida con `pytest-cov`.

#### Estrategia

| Funcionalidad | Tipo de Prueba | Justificación |
|---|---|---|
| Inicio de sesión, mensajes de error y bloqueo por intentos (HU-01) | Integración por la API con sesiones reales y escenarios con reloj controlado | El criterio habla de comportamiento observable (mensaje único, 15 minutos de bloqueo); probarlo a través de la API verifica el contrato real y permite avanzar el reloj sin esperar. |
| Duración y renovación de la sesión, cierre y bitácora (HU-02) | Propiedades del token e integración | La duración de 30 minutos es una propiedad medible del token; la renovación y el rechazo del token vencido se comprueban de extremo a extremo. |
| Gestión de usuarios, autorregistro y jerarquía de la superusuaria (HU-03) | Escenarios por rol | Hay reglas de quién puede qué sobre quién; cada escenario es un par actor-objetivo y es fácil olvidar uno si no se prueba la matriz completa. |
| Permisos por rol y acceso a resultados ajenos (HU-04) | Integración con tokens reales | Un permiso mal aplicado expone datos de candidatos; la prueba debe pasar por la autorización real y no por un doble. |
| Validación de campos obligatorios y de años de experiencia (HU-10) | Unitarias parametrizadas con valores límite e integración de la API | Las entradas inválidas son muchas (0, negativo, decimal, texto, máximo); parametrizar cubre los bordes con poco código. |
| Explicación de coincidencias y regla de "no evidenciado" (HU-19) | Unitarias con el servicio de IA simulado | La salida de un modelo no es repetible ni gratuita; simularla permite verificar de forma determinista la salvaguarda que degrada lo no respaldado. |
| Nivel y orden de afinidad (HU-20) | Unitarias de valores frontera y contrato de la API | Los cortes (85, 84,9, 70, 69,9) son exactamente donde se rompen las reglas de comparación. |
| Búsqueda sin candidatos y estado "Sin coincidencias" (HU-23) | Escenarios de estado | Hay varios caminos al mismo resultado (sin finalistas, nadie supera el umbral, fallo de IA que no debe confundirse). |
| Ubicación y disponibilidad de la hoja de vida (HU-21) | Unitarias con respuestas de Google simuladas e integración de la API | Distinguir eliminado, movido y no verificable depende de respuestas del proveedor difíciles de provocar a voluntad. |
| Progreso, doble clic y cola de trabajos (HU-22) | Integración y escenarios de concurrencia | La duplicación de búsquedas es un problema de estado compartido; la cola se prueba con dobles para fijar los dos modos (con y sin worker). |
| Manejo de errores del repositorio y de la IA (HU-26) | Escenarios de falla con dobles e integración de la bitácora | Los fallos externos no se pueden provocar a demanda; los dobles permiten verificar el mensaje, el estado final y el registro en la bitácora. |
| Flujo completo: solicitud, análisis, resultados y detalle | Ejecución de extremo a extremo manual por la API | Se ejecutó una búsqueda real con Redis, el worker, Google Drive y OpenAI (30 hojas analizadas, 12 segundos). Aún no hay una prueba E2E automática. |

Por convención, las pruebas de las historias de acceso y de validación llevan en el nombre el criterio que cubren (`test_huNN_criterioN_…`), de modo que la trazabilidad criterio, caso y prueba se lee directo en la salida de `pytest`. Las pruebas nuevas del sprint se validaron rompiendo a propósito el código que cubren y comprobando que fallaran, y después restaurándolo.

**Cobertura por módulos relevantes:**

| Módulo | Cobertura |
|---|---|
| Autenticación y roles (`security.py`, `api/auth.py`) | 87% y 95% |
| Bloqueo por intentos (`bloqueo_login_service.py`) | 100% |
| Búsqueda y resultados (`busqueda_service.py`, `resultado_service.py`, `api/busquedas.py`) | 91%, 94% y 91% |
| Motor de afinidad (`reranker.py`, `scorer.py`, `filtros.py`) | 97%, 100% y 100% |
| Cola de trabajos (`queue.py`, `scheduler.py`) | 97% y 95% |
| Recuperación híbrida (`retriever.py`) | 32% |
| Exportación (`export_service.py`) | 29% |

La cobertura baja de `retriever.py` y de la exportación es deuda reconocida: la primera depende de una base con pgvector y la segunda se completa en el Sprint 3 (exportación a PDF).

#### Extras

- **Análisis estático de código:** Ruff reporta **41 hallazgos** pendientes en el backend (21 `B904`, 14 `E501` y 6 `B905`). Son los 39 documentados en el Sprint 1 más 2 líneas largas heredadas de código nuevo. ESLint en el frontend no tiene errores y mantiene 3 avisos de React.
- **Pruebas automáticas en cada pull request:** **pendiente.** Hoy cada integrante ejecuta la suite antes de integrar. Falta un flujo de GitHub Actions que corra `pytest` en cada PR y bloquee el merge si falla.
- **Control del coverage:** medido manualmente (79%) con `pytest-cov`; falta publicarlo en cada PR.

### Protocolo de Pruebas de Usabilidad

_Solo se planean en este sprint; la ejecución se realizará durante el Sprint 3._

**Objetivo.** Comprobar que una persona del área de Talento Humano de Bee puede registrar una solicitud de perfil, interpretar los resultados y decidir a quién revisar, sin ayuda y en poco tiempo.

**Participantes.** De 3 a 5 usuarios reales del área de Talento Humano de Bee: al menos 2 con rol de Coordinador, 1 Director y 1 Administrador. Cada sesión es individual, dura unos 30 minutos y se hace en el computador del participante o en uno del equipo.

**Instrumentos.** Guion del facilitador, consentimiento informado (Ley 1581 de 2012), hoja de observación con tiempos y errores, y el cuestionario SUS (System Usability Scale) al final de cada sesión. La sesión se registra con permiso de la persona.

#### Tareas

| Tarea | Descripción (en palabras del usuario) | Objetivo real que representa |
|---|---|---|
| T1 | "Entra a BeeMatch con tu cuenta y dime con qué rol estás." | Acceso con credenciales corporativas. |
| T2 | "El cliente pidió un desarrollador backend con Java y Spring Boot, con 3 años de experiencia. Encuentra candidatos." | Registrar una solicitud y lanzar la búsqueda. |
| T3 | "Mientras se procesa, ¿cómo sabes que el sistema está trabajando?" | Entender el indicador de progreso. |
| T4 | "¿A quién revisarías primero y por qué?" | Interpretar el porcentaje de afinidad y la explicación. |
| T5 | "Abre la hoja de vida completa de ese candidato." | Localizar el documento original. |
| T6 | "Marca a dos candidatos como preseleccionados y exporta la lista." | Preselección y exportación. |
| T7 | "Pide un perfil que no existe y cuéntame qué harías con lo que ves." | Reaccionar a "sin candidatos afines". |
| T8 | "Cierra tu sesión." | Cierre de sesión seguro. |

#### Hipótesis y Preguntas

| Hipótesis | Pregunta de investigación | Criterio de evaluación |
|---|---|---|
| H1: La persona registra una solicitud sin ayuda en el primer intento. | ¿Entiende qué campos son obligatorios y por qué se resalta un error? (T2) | Tasa de éxito de T2 de al menos 80% sin ayuda; menos de 1 error por participante. |
| H2: El indicador de progreso evita que repita la búsqueda. | ¿Interpreta correctamente la barra y espera sin pulsar de nuevo? (T3) | Ningún participante repite la búsqueda; al menos 80% explica el estado. |
| H3: El porcentaje y la etiqueta permiten priorizar rápido. | ¿Elige a un candidato y justifica con la evidencia del CV? (T4) | Tiempo de decisión menor a 2 minutos; al menos 80% cita un fragmento o la etiqueta de nivel. |
| H4: La distinción "no evidenciado" se entiende. | ¿Interpreta "no evidenciado" como que el documento no lo menciona, y no como que el candidato no lo tiene? (T4) | Al menos 80% la interpreta correctamente. |
| H5: Encontrar el CV original es inmediato. | ¿Encuentra el enlace a la hoja de vida sin ayuda? (T5) | Tiempo menor a 30 segundos y éxito de al menos 90%. |
| H6: La experiencia general es aceptable. | ¿Qué tan fácil les resultó usar BeeMatch? | Puntaje SUS de 70 o más. |

### Desarrollo del MVP (Sprint 2)

#### Cumplimiento funcional

| Historia de usuario | Responsable | Estado | Pull request |
|---|---|---|---|
| HU-01 Inicio de sesión con credenciales corporativas | Juan José Álvarez | Implementada y probada | #46 |
| HU-02 Cierre de sesión seguro | Juan José Álvarez | Implementada y probada | #46 |
| HU-03 Creación y gestión de usuarios | Juan José Álvarez | Implementada y probada | #46 |
| HU-04 Asignación de roles y permisos | Viviana Arango | Implementada y probada | #50 |
| HU-10 Validación de campos obligatorios | Helen Sanabria | Implementada y probada | #47 |
| HU-19 Explicación de las coincidencias | Helen Sanabria | Implementada y probada | #47 |
| HU-20 Visualización del nivel de afinidad | Jose Barrientos | Implementada y probada | #49 |
| HU-21 Consulta de la ubicación de la hoja de vida | Jeronimo Rodriguez | Implementada y probada | #48 |
| HU-22 Indicador de progreso durante el análisis | Jeronimo Rodriguez | Implementada y probada | #48 |
| HU-23 Mensaje cuando no se encuentran candidatos afines | Jose Barrientos | Implementada y probada | #49 |
| HU-26 Manejo de errores del repositorio o de la IA | Viviana Arango | Implementada y probada | #50 |

"Probada" significa cubierta por pruebas automáticas que pasan; la verificación visual en el navegador está registrada como *Por ejecutar* en cada caso manual.

**Funcionalidad adicional del sprint:** cola de trabajos con Redis y un worker propio, pensado para macOS, Linux y Windows y probado en macOS (`python -m backend.workers.run_worker`), con respaldo automático cuando Redis o el worker no están disponibles. Autorregistro con aprobación y superusuaria.

#### Gestión técnica del desarrollo

- **Estrategia de ramas.** GitHub Flow: una rama por integrante (`juanjobranch`, `helenbranch`, `jerobranch`, `josebranch`, `vivibranch`), un pull request por historia hacia `development`, y `main` para lo entregado.
- **Pull requests del sprint.** #46 (acceso y usuarios), #47 (HU-10 y HU-19), #48 (HU-21 y HU-22), #49 (HU-20 y HU-23), #50 (HU-04 y HU-26) y #51, que integró `development` en `main` el 21/10/2026.
- **Integración.** Al unir las historias aparecieron choques que no se veían por separado: roles que no se renovaban, resultados de búsquedas visibles entre usuarios, y pruebas de unas historias que se pisaban con las de otras. Se corrigieron en una integración final con pruebas nuevas.
- **Repositorio.** Contiene todo el código del MVP: aproximadamente 7.500 líneas de Python en el backend y 3.900 líneas de TypeScript en el frontend, 8 routers de API y 11 pantallas. Hay 68 commits en `development` y 28 desde el inicio del sprint, repartidos entre los 5 integrantes.
- **Calidad.** 304 pruebas automáticas (301 pasan y 3 se omiten), 79% de cobertura del backend, análisis estático con Ruff y ESLint.
- **Infraestructura.** `docker-compose.yml` con base de datos, Redis, API, worker y frontend; el `README` documenta cómo levantar Redis y el worker.

### Sustentación

#### Para el cliente

**Sprint goal.** Que cada persona entre con su rol, haga búsquedas con datos válidos y vea un progreso claro, que los resultados se expliquen y que los errores se informen sin perder el trabajo.

**Avances.** Acceso seguro con roles y bloqueo por intentos; cierre de sesión por inactividad; gestión de usuarios con jerarquía; validación de la solicitud; progreso visible; resultados priorizados por afinidad, con explicación, evidencia del CV y ubicación del documento; mensaje claro cuando no hay candidatos; manejo de errores del repositorio y de la IA.

**Deudas y elementos pendientes.**

- Conexión al OneDrive de Bee y SSO con Microsoft Entra ID, cuando Bee habilite el registro de la aplicación (hoy se usa Google Drive y credenciales locales).
- Pantalla para que cada persona cambie su propia contraseña.
- Exportación de la preselección a PDF (la de Excel ya funciona).
- Ejecución de las pruebas de usabilidad con usuarios de Bee, planeadas en este sprint.
- Pruebas automáticas en cada pull request y publicación de la cobertura.
- Evidencias de pantalla de los casos manuales.

#### Para el profesor

| Área | Descripción |
|---|---|
| Desarrollo de Código | Demo de las funcionalidades del MVP desarrolladas en el Sprint 2: acceso con roles, búsqueda validada con progreso, resultados con afinidad, explicación y ubicación del CV, y manejo de errores. |
| Caso de Negocio | Resumen de la actualización del caso de negocio: presupuesto pre-operación de 17.088.000 COP (estimado), costos fijos de operación de 381.000 COP al mes, costo variable de IA de ~25 COP por búsqueda y 10 riesgos con su matriz, RACI y mitigaciones. |
| Protocolo Pruebas de Usabilidad | Resumen del protocolo planeado: 3 a 5 usuarios de Talento Humano, 8 tareas, 6 hipótesis con métricas medibles (éxito, tiempo, errores y SUS). Se ejecuta en el Sprint 3. |
| Pruebas Automáticas de Software | Resumen de la implementación de las pruebas automáticas y demo técnica: 304 pruebas, 79% de cobertura, estrategia por funcionalidad y ejecución en vivo de la suite. |
