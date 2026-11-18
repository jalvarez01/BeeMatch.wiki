## **Ceremonias**

Las ceremonias y reuniones de los sprints anteriores, con sus evidencias, están en las páginas del [Sprint 1](Sprint-1) y del [Sprint 2](Sprint-2). Las sesiones de pruebas de usabilidad de este sprint, con la participación de la contraparte del cliente, y sus capturas de pantalla están en la sección *Resultados Pruebas de Usabilidad*.


---

# Proyecto Integrador 2
## Documento maestro – Sprint 3

### Notas importantes

- Por cada sprint es necesario tener un repositorio de las ceremonias hechas al interior del equipo, con sus respectivas evidencias (grabaciones, fotos, actas de reuniones). Estas evidencias tendrán un peso en la rúbrica de evaluación.
- En este documento se enuncian los contenidos de cada entrega, pero no serán documentos en Word, sino que serán secciones dentro de una Wiki (o su elemento homólogo en la herramienta de gestión del proyecto que se esté trabajando).
- En cada entrega hay una presentación, y cada presentación tiene contenidos asociados.
- La sustentación de cada entrega es de carácter obligatorio. **Ojo:** si un integrante no asiste a la sustentación, tendrá 0.0 en la nota completa del sprint.
- Este documento estará disponible en Interactiva y en Teams.

> Las cifras de este documento salen de comandos ejecutados sobre el repositorio (`pytest`, `git`, `gh`) el 13/11/2026.

---

## Entrega Sprint 3

A continuación, encontrarán todos los ítems evaluables para el Sprint 3.

Recuerden que todo esto debe diligenciarse en la plataforma de gestión de proyectos que se esté utilizando. **NO se recibe un documento por aparte; SOLO SE REVISA LA HERRAMIENTA DE GESTIÓN DE PROYECTOS.**

En este Sprint nos centramos en concluir y pulir la implementación del producto. **SE ESPERAN AVANCES MENORES A NIVEL DE DESARROLLO.**

### Equipo y rol de cada integrante

| Integrante | Rol en el proyecto | Historias del Sprint 3 (pull request, fecha de integración) |
|---|---|---|
| Juan José Álvarez Ocampo | Backend Developer | HU-06 y HU-07 (#52, 30/10/2026). Infraestructura y despliegue: #56 a #66 (11/11 al 13/11/2026). |
| Viviana Arango Tabares | Frontend Developer | HU-11 y HU-14 (#53, 05/11/2026) |
| Helen Valentina Sanabria Guevara | UX | HU-09 y HU-15, campos estructurados e historial de ejecuciones (#64, 11/11/2026) |
| Jose Manuel Barrientos Palacio | Scrum Master | HU-24 y HU-25 (#54, 06/11/2026) |
| Jeronimo Rodriguez Restrepo | Tester | HU-12 y HU-15 (#55, 10/11/2026) |

### Entregables

- [x] Producto Software con la funcionalidad comprometida para el Sprint 3. (Ver "Desarrollo de código".)
- [ ] Actualización de los documentos de las entregas pasadas (solo si se considera necesario).
- [ ] Backlog al día (¡Es necesario ir cerrando los Sprints!).
- [ ] Evidencias de las ceremonias.
- [x] Versión final del Caso de Negocios. Sección 6 redactada abajo.
- [ ] Casos de Prueba diseñados y ejecutados para el Sprint 3.
- [x] Pruebas Automáticas de Software. 545 pruebas pasan, 83% de cobertura del backend.
- [x] Resultados de las Pruebas de Usabilidad. Dos sesiones con personas de Bee, con SUS de 97,5 y 100.
- [x] Manual de Usuario.
- [x] Despliegue de la Aplicación en una nube pública. Funcionando en AWS.
- [ ] Sustentación (hay sustentación para los clientes y para los profesores).

### Peso en la nota

| Entregable | Peso en la nota |
|---|---|
| Caso de Negocio | 10 |
| Resultados Pruebas de Usabilidad | 20 |
| Manual de Usuario | 20 |
| Despliegue de la Aplicación | 10 |
| Desarrollo Producto Final | 20 |
| Presentación | 20 |

---

## Tercera versión (final) del Caso de Negocio

Para el trabajo del Caso de Negocio, deben actualizar en la Wiki el documento con la estructura que se detalla en el "Esquema del Caso de Negocio". Para la entrega del Sprint 3 deben finalizar todas las secciones; en particular:

Las secciones 1 a 3 están en la página del [Sprint 1](Sprint-1) y las secciones 4 y 5 (finanzas y riesgos) en la del [Sprint 2](Sprint-2). Aquí se cierra la sección 6.

### Sección 6. Viabilidad del Proyecto

| Criterio | Preguntas |
|---|---|
| **Análisis** | • ¿El análisis demuestra si el proyecto es viable técnica y operativamente según la información presentada? |
| **Conclusión** | • ¿La conclusión del Caso de Negocio es coherente con el análisis de viabilidad y costo-beneficio del proyecto? |

#### 6.1 Viabilidad técnica

La viabilidad técnica se demuestra con el producto funcionando, no con una promesa:

| Aspecto | Evidencia |
|---|---|
| El producto funciona de punta a punta | La aplicación está desplegada en AWS y sincroniza hojas de vida desde Google Drive, las indexa, ejecuta la búsqueda con IA y devuelve el Top 5 con explicación. En el servidor hay 31 hojas de vida: 30 indexadas y 1 no procesable. |
| Calidad verificable | 545 pruebas automáticas pasan y 29 se omiten (se omiten las que necesitan servicios externos), con 83% de cobertura del backend. Cuatro flujos de CI en GitHub Actions: SQLite, PostgreSQL con pgvector, Redis real y frontend. |
| La arquitectura soporta el crecimiento | PostgreSQL con pgvector e índices HNSW para la búsqueda por similitud, Redis con cola de trabajos y un proceso aparte (worker), migraciones versionadas con Alembic y registros en JSON con identificador por petición. |
| Seguridad básica | Contraseñas con hash, bloqueo tras 5 intentos fallidos, roles y permisos por pantalla, credenciales del repositorio cifradas, y un control que impide arrancar en producción con secretos de ejemplo. Solo los puertos 80 y 443 son públicos. |
| Tiempo de respuesta (RNF01) | En el Sprint 2 se midieron 18 búsquedas: 17,2 s en promedio y 45,5 s como máximo, por debajo de los 2 minutos del objetivo. |
| Riesgos técnicos conocidos | El modelo de IA puede inventar citas; se corrigió validando que cada evidencia salga de un fragmento realmente entregado al modelo (PR #65). El sistema depende de OpenAI y de Google Drive, y su caída se maneja con mensajes de error (HU-26). |

#### 6.2 Viabilidad operativa

| Aspecto | Análisis |
|---|---|
| Encaje con el proceso actual | El Coordinador de Talento Humano sigue decidiendo: BeeMatch entrega una preselección explicada y la hoja de vida original a un clic. Lo que cambia es que ya no revisa documento por documento. |
| Tiempo del proceso | Manual: entre 15 minutos y una hora por solicitud (Sprint 0). Con BeeMatch: la búsqueda toma segundos, y las sesiones de usabilidad completas, con la conversación incluida, duraron entre 10 y 15 minutos. |
| Quién lo opera | El área de Talento Humano usa la aplicación; la superadministradora crea las cuentas y registra a los clientes (HU-03, HU-12). El mantenimiento técnico requiere a alguien que sepa operar un servidor Linux con Docker. |
| Datos personales | Se trabaja con la Ley 1581 de 2012 (acuerdo del 24/07/2026): acceso por rol, bitácora de actividad y solo lectura sobre el repositorio de hojas de vida. |
| Adopción | Dyanna (superadministradora) y Octavio (administrador) de Bee probaron la aplicación y la calificaron con un SUS de 97,5 y 100, por encima de la meta de 85. La describieron como intuitiva y con secciones fáciles de entender (ver resultados de usabilidad). |

#### 6.3 Viabilidad económica y costo-beneficio

Se parte del presupuesto del Sprint 2 (sección 4). La infraestructura real es más barata que la estimada entonces con DigitalOcean (55,15 USD al mes), porque todo corre en un solo servidor.

| Concepto | Valor | Base |
|---|---|---|
| Infraestructura en AWS (EC2 t3.small, disco de 30 GB, IP elástica) | ≈ 21 USD al mes ≈ 66.400 COP | Estimación con precios de AWS. Tasa de 3.163,76 COP por USD (supuesto S1 del Sprint 2). |
| Soporte y mantenimiento | 92.532 COP al mes | 6 horas × 15.422 COP (supuestos S10 y S16 del Sprint 2). |
| Dominio | 0 COP hoy; 4.667 COP al mes si se compra un `.com.co` | Supuesto S14 del Sprint 2. |
| Costo variable por búsqueda con IA | ≈ 10,6 COP (máximo observado 15,1 COP) | Sprint 2, medición real. |
| **Costo fijo mensual total** | **≈ 163.600 COP** | 66.400 + 92.532 + 4.667. |

**Punto de equilibrio.** Cada búsqueda evita, como mínimo, los 15 minutos del proceso manual (cota baja de Sprint 0). Valorado con la tarifa de referencia de 15.422 COP por hora, ahorra cerca de 3.856 COP por solicitud. Con un costo fijo de ≈ 163.600 COP al mes, el sistema se paga con **unas 43 solicitudes al mes**. Si cada solicitud ahorra 45 minutos (punto medio del rango), bastan unas 15.

El número de solicitudes de clientes que Bee atiende al mes es el dato que decide si el punto de equilibrio se cumple, y solo lo tiene el cliente.

El costo de construir el producto (personal, equipos, licencias) es el del Sprint 2: 11.268.047 COP. Es una inversión del curso, no un costo recurrente.

#### 6.4 Conclusión

**Conclusión:** el proyecto es técnicamente viable, porque el producto está desplegado y probado, y operativamente viable, porque encaja con el proceso del área sin quitarle la decisión final al reclutador. Económicamente su costo es bajo (unas decenas de miles de pesos de operación directa, dominadas por el tiempo de soporte) y se compensa si Bee atiende más de unas 43 solicitudes al mes. Las pruebas de usabilidad con dos personas de Bee respaldan la viabilidad operativa. La conclusión económica depende del volumen real de solicitudes de Bee, dato que solo tiene el cliente.

---

## Resultados Pruebas de Usabilidad

Ejecutar las pruebas de usabilidad con los usuarios finales que van a utilizar el sistema, usando como referencia el "Protocolo Pruebas de Usabilidad" planeado durante el pasado Sprint 2.

Documentar el proceso y los resultados de las pruebas en la Wiki. Con base en estos, determinar si se deben hacer ajustes a la interfaz gráfica de la aplicación. Si los ajustes necesarios son sencillos, deben aplicarse antes de la entrega final; si su complejidad es muy alta, deben planearse en una o más historias de usuario que se realizarían en un hipotético Sprint 4.

### Ejecución de pruebas de usabilidad

| Criterio | Preguntas |
|---|---|
| **Protocolo** | • ¿Se aplicaron todas las tareas definidas en el protocolo tal como estaban planteadas?<br>• ¿Se reclutaron y utilizaron participantes que representen al público objetivo definido?<br>• ¿Se formularon correctamente las preguntas de seguimiento o entrevista posterior según el protocolo? |
| **Resultado** | • ¿Se recopilaron los datos esperados (tiempos, errores, satisfacción, observaciones)?<br>• ¿Se hizo un correcto análisis de los resultados y se plantearon conclusiones congruentes? |

### 1. Estrategia de las pruebas

#### 1.1 Qué se quiere saber

1. ¿Puede una persona de Talento Humano completar **el flujo completo** (entrar, registrar una solicitud, esperar, elegir candidatos, abrir su hoja de vida, preseleccionar, exportar y salir) **sin ayuda y sin demorarse demasiado**?
2. ¿Dónde se equivoca, duda o se detiene?
3. ¿Entiende lo que le muestra el sistema: el porcentaje de afinidad, la explicación y el "no evidenciado"?

El flujo completo es el que define el valor del producto: el proceso manual toma entre 15 y 60 minutos por solicitud, así que BeeMatch debe permitir terminarlo en una fracción de ese tiempo.

#### 1.2 Método

- **Prueba moderada, individual y presencial** (o por videollamada con pantalla compartida), de unos 30 a 40 minutos por persona.
- **Pensar en voz alta:** se le pide que diga lo que piensa mientras trabaja.
- **La persona recibe objetivos, no instrucciones.** Se le dice qué lograr ("busca candidatos para este perfil"), no dónde hacer clic.
- **El facilitador no ayuda.** Solo observa y cronometra.
- **Participantes:** Dyanna (contraparte del cliente en Bee) y Octavio. Son usuarios reales del área, el público objetivo definido en el Sprint 0.
- **Facilitadora:** Viviana Arango.

> **Límite que hay que decir en la sustentación.** Con 2 participantes, un "porcentaje" solo puede ser 0%, 50% o 100%. Por eso los resultados se reportan como **conteos y tiempos** (por ejemplo "2 de 2 completaron T5") y los porcentajes se calculan sobre tiempos y tareas, no sobre personas. Con 5 participantes se detectan cerca del 85% de los problemas de usabilidad (Nielsen).

#### 1.3 Qué se mide

| Métrica | Cómo se mide | Cómo se calcula | Meta |
|---|---|---|---|
| **Tiempo por tarea** | Cronómetro desde que la persona empieza hasta que dice o muestra que terminó | Segundos | Ver tabla de tareas (1.4) |
| **Tiempo del flujo completo** | Suma de T1, T2, T4, T5, T6 y T10 (se excluye la espera de la búsqueda, T3, que depende del sistema, y se mide aparte) | Minutos y segundos | **Menos de 10 minutos** |
| **Índice de eficiencia** | Tiempo del participante frente al tiempo de una persona experta del equipo | (Tiempo experto ÷ Tiempo del participante) × 100 | **Al menos 50%**, es decir, no más del doble del tiempo del experto |
| **Reducción frente al proceso manual** | Tiempo del flujo completo frente a 15 min (cota baja del proceso manual del Sprint 0) | (1 − Tiempo del flujo ÷ 15 min) × 100 | **Al menos 33%** (flujo en 10 min o menos). Con la cota alta de 60 min, la reducción es mayor. |
| **Tareas completadas sin ayuda** | Cantidad de tareas con resultado "Sin ayuda" ÷ tareas intentadas | % | **Al menos 80%** (Sprint 2: H1, H2, H3, H4, H7). **Al menos 90%** en T5 y T6 (H5, H6). |
| **Errores** | Clics o acciones equivocadas, y mensajes de error que la persona provoca | Conteo por tarea | **Menos de 1 por tarea** |
| **Facilidad percibida por tarea (SEQ)** | Después de cada tarea: "¿Qué tan fácil fue? de 1 (muy difícil) a 7 (muy fácil)" | Promedio | **5 o más** |
| **Satisfacción global (SUS)** | Cuestionario de 10 preguntas al final | Fórmula en 1.5 | **85 o más** (meta del equipo, Sprint 2). Referencia del mercado: 68 es el promedio; 80 o más se considera excelente. |
| **Comprensión de "no evidenciado" (H4)** | Pregunta directa en T4 | Sí o no | Interpretarlo como "el documento no lo menciona" |

Las metas de tiempo de 1.4 son **propuestas del equipo**, tomadas de las hipótesis H1 a H8 del Sprint 2 y de las condiciones reales de la aplicación. Se ajustan una sola vez, antes de la sesión, con el tiempo del experto (sección 3).

#### 1.4 Tareas, qué se observa y metas de tiempo

La redacción de cada tarea es **exactamente la que se le lee a la persona**. El "perfil" de ejemplo debe producir candidatos en los datos reales (ver "Antes de la sesión" en la guía).

| Tarea | Se le dice a la persona | Dónde ocurre | Éxito significa | Tiempo meta | Tiempo límite |
|---|---|---|---|---|---|
| **T1** | "Entra a BeeMatch con esta cuenta y dime con qué rol estás." | Inicio de sesión | Inicia sesión y dice su rol correctamente | 30 s | 2 min |
| **T2** | "Un cliente pidió un desarrollador backend con Java y Spring Boot y 3 años de experiencia. Registra la solicitud y busca candidatos." | Nueva búsqueda | Completa cliente, rol, experiencia y criterios y pulsa "Buscar candidatos con IA" | 3 min | 6 min |
| **T3** | "Mientras se procesa, dime cómo sabes que el sistema está trabajando." | Barra de progreso | Explica que está en curso y no repite la búsqueda | (mide el sistema) | n/a |
| **T4** | "¿A quién revisarías primero y por qué?" | Resultados | Elige a alguien y justifica con el porcentaje, el nivel o un fragmento del CV | 2 min | 4 min |
| **T5** | "Abre la hoja de vida original de esa persona." | Resultados o Candidato | Llega al documento original | 30 s | 1 min |
| **T6** | "Marca a dos candidatos como preseleccionados y exporta la lista." | Resultados | Preselecciona 2 y descarga el Excel o el PDF | 1 min 30 s | 3 min |
| **T7** | "Busca la solicitud que hiciste hace un momento y vuelve a ejecutarla ajustando un criterio." (solo Director o Administrador) | Historial | Abre la solicitud y confirma una nueva búsqueda | 2 min | 4 min |
| **T8** | "Pide un perfil que no existe, por ejemplo un chef pastelero con 30 años de experiencia, y dime qué harías con lo que ves." | Nueva búsqueda y Resultados | Entiende el mensaje y propone ajustar los criterios | 1 min | 3 min |
| **T9** | "Crea una cuenta para una persona nueva y asígnale un rol." (solo si el participante es Administrador) | Usuarios | Crea el usuario con su rol | 2 min | 4 min |
| **T10** | "Cierra tu sesión." | Barra lateral | Sale de la sesión | 15 s | 1 min |

**Qué tareas hace cada persona.** Todas hacen T1 a T6, T8 y T10. Hacen T7 solo si su rol es Director o Administrador (el Coordinador no ve "Historial" en el menú), y T9 solo si es Administrador.

**Resultado de cada tarea (se anota una sola opción):**

| Código | Significado |
|---|---|
| **A** | Completó sin ayuda |
| **B** | Completó con una pista (se anota cuál) |
| **C** | No completó, se rindió o superó el tiempo límite |

#### 1.5 Cuestionario SUS (satisfacción global)

Cada afirmación se contesta de 1 (totalmente en desacuerdo) a 5 (totalmente de acuerdo).

1. Creo que me gustaría usar BeeMatch con frecuencia.
2. Encontré BeeMatch innecesariamente complejo.
3. Pensé que BeeMatch era fácil de usar.
4. Creo que necesitaría la ayuda de una persona técnica para usar BeeMatch.
5. Encontré que las funciones de BeeMatch estaban bien integradas.
6. Pensé que había demasiada inconsistencia en BeeMatch.
7. Imagino que la mayoría de las personas aprendería a usar BeeMatch muy rápido.
8. Encontré BeeMatch muy incómodo de usar.
9. Me sentí muy seguro/a usando BeeMatch.
10. Necesité aprender muchas cosas antes de poder usar BeeMatch.

**Cálculo.** En las preguntas impares (1, 3, 5, 7, 9) se resta 1 a la respuesta. En las pares (2, 4, 6, 8, 10) se resta la respuesta de 5. Se suman los diez resultados (de 0 a 40) y se multiplica por 2,5. El resultado va de 0 a 100.

#### 1.6 Preguntas de cierre (entrevista posterior)

1. ¿Qué fue lo que más le gustó?
2. ¿Qué fue lo más confuso o lo que más le molestó?
3. ¿Usaría esto en su trabajo del día a día? ¿Qué le haría falta?
4. El sistema mostró un porcentaje y una explicación por candidato: ¿le dan confianza para decidir? ¿Por qué?
5. ¿Qué cambiaría primero si pudiera cambiar una sola cosa?

#### 1.7 Cómo se decide qué ajustar

| Gravedad | Criterio | Qué se hace |
|---|---|---|
| **Crítica** | Impide terminar una tarea (resultado C) en 2 de 2 participantes, o en 1 si es T1, T2 o T6 | Se corrige antes de la entrega final |
| **Alta** | Provoca una pista (B) o un error en 2 participantes | Se corrige antes de la entrega final si es un ajuste sencillo (texto, etiqueta, posición de un botón); si no, se planea como historia del Sprint 4 |
| **Media** | Provoca duda o error en 1 participante | Se anota y se prioriza |
| **Baja** | Comentario de preferencia | Se anota |

### 2. Resultados de las sesiones

Las pruebas se realizaron tomando como referencia el **Protocolo de Pruebas de Usabilidad** definido durante el Sprint 2.

Se desarrollaron las actividades contempladas en el protocolo, teniendo en cuenta las restricciones de acceso correspondientes a cada rol. Durante las sesiones se observaron las interacciones con la plataforma y se recopilaron las respuestas y comentarios de los participantes.

Cada sesión tuvo una duración aproximada de **10 a 15 minutos**. Este tiempo corresponde a la sesión completa y no a la ejecución individual de cada tarea.

#### Participantes

Se realizaron dos sesiones de pruebas con personas vinculadas a la empresa:

| Participante | Perfil | Características |
|---|---|---|
| Dyanna Audrey Tabares Guzmán | Superadministradora | Usuario con permisos de administración general y gestión de usuarios. |
| Octavio Hoyos Florez | Administrador | Usuario perteneciente a la empresa que utilizaría en gran medida la aplicación. |

Se realizaron pruebas con otros roles como el de Coordinador para medir la expectativa de usabilidad de otros perfiles corporativos.

#### Resultados del participante 1: Superadministradora

| Tarea / criterio evaluado | Resultado y observaciones |
|---|---|
| T1. Inicio de sesión | Se realizó el ingreso a BeeMatch mediante la pantalla de autenticación. |
| T2. Registro de solicitud | La participante comprendió que algunos campos son obligatorios. |
| T3. Indicador de progreso | Identificó correctamente la barra como un indicador de carga y comprendió que debía esperar a que terminara la búsqueda. |
| T4. Priorización de candidatos | Comprendió que un porcentaje más alto representa un mayor nivel de afinidad entre los candidatos y los criterios de búsqueda. |
| H4. Interpretación de «No evidenciado» | Interpretó correctamente que la información no estaba presente en la hoja de vida y que, por lo tanto, no podía establecerse una coincidencia con ese criterio. A partir de esto, reconoció la posibilidad de ajustar los criterios de búsqueda. |
| T5. Consulta de hoja de vida | Encontró intuitivamente el acceso al documento y pudo abrir la hoja de vida correspondiente al candidato. |
| T6. Preselección y exportación | Identificó fácilmente los botones para seleccionar candidatos y exportar los resultados tanto a PDF como a Excel. |
| T8. Búsqueda sin candidatos afines | Comprendió que, cuando no se obtienen candidatos, debe ajustar los criterios o mejorar el prompt proporcionado a la IA. |
| T9. Gestión de usuarios | Se exploró la interfaz de gestión de usuarios y las opciones de administración de cuentas. Presentó una dificultad al cambiar el rol de un usuario: inicialmente intentó desplegar las opciones mediante doble clic, pero la interacción requería utilizar la tecla Delete. |
| T10. Cierre de sesión | Se incluyó la navegación por la plataforma durante la sesión de prueba. |

**Valoración general de la participante: 98 %.**

La participante consideró que BeeMatch es muy intuitiva. Destacó que las secciones cuentan con descripciones que facilitan su comprensión y que los mensajes de error y éxito permiten identificar los resultados de las acciones realizadas. También señaló que el diseño de la interfaz es coherente con la identidad visual de la empresa **_Bee Consultoría & Negocios_**.

#### Resultados del participante 2: Administrador - Coordinador

| Tarea / criterio evaluado | Resultado y observaciones |
|---|---|
| T1. Inicio de sesión | Se presentó la pantalla de autenticación para acceder a la plataforma, el usuario ingresó correctamente. |
| T2. Registro de solicitud | Comprendió que los campos obligatorios deben diligenciarse y que el sistema realiza validaciones sobre la información ingresada. |
| T3. Indicador de progreso | Identificó correctamente el estado de avance del análisis y comprendió que debía esperar a que terminara el procesamiento. |
| T4. Priorización de candidatos | Comprendió los porcentajes y los niveles de afinidad presentados en los resultados de búsqueda. |
| H4. Interpretación de «No evidenciado» | Comprendió que no había candidatos que cumplieran con los criterios de búsqueda establecidos. |
| T5. Consulta de hoja de vida | Identificó intuitivamente cómo acceder a la hoja de vida original del candidato. |
| T6. Preselección y exportación | Comprendió cómo seleccionar candidatos y exportar los resultados. |
| T7. Reutilización de solicitudes | Comprendió que es posible realizar una nueva búsqueda a partir de una solicitud existente, ajustando sus criterios. |
| T8. Búsqueda sin candidatos afines | Comprendió que no había candidatos que cumplieran con los criterios establecidos. |
| T10. Cierre de sesión | Se incluyó la navegación por la plataforma durante la sesión de prueba. |

**Valoración general del participante: 100 %.**

El participante consideró que BeeMatch es muy sencilla de utilizar. También comprendió la finalidad del campo Cliente, identificándolo como un elemento que permite mantener organizado el historial de búsquedas y relacionar cada búsqueda con un cliente específico.

#### Análisis de resultados frente a las hipótesis

A partir de las respuestas y observaciones recopiladas durante las sesiones, se realizó el siguiente análisis:

| Hipótesis | Resultado | Análisis |
|---|---|---|
| H1. La persona registra una solicitud sin ayuda y entiende qué campos faltan. | Cumple | Ambos participantes comprendieron la obligatoriedad de los campos y las validaciones del formulario. |
| H2. El indicador de progreso evita que la persona repita la búsqueda. | Cumple | Ambos participantes identificaron correctamente el indicador de procesamiento y comprendieron que debían esperar a que terminara la búsqueda. |
| H3. El porcentaje, la etiqueta y la explicación permiten priorizar rápidamente. | Cumple | Los participantes comprendieron que los porcentajes y niveles de afinidad permiten identificar los candidatos más relacionados con los criterios solicitados. |
| H4. La distinción «No evidenciado» se entiende como ausencia de información en el documento. | Cumple en 1 de 2 participantes | La Superadministradora interpretó correctamente que la información no estaba presente en la hoja de vida. El segundo participante comprendió que no existían candidatos que cumplieran los criterios de búsqueda. |
| H5. Encontrar la hoja de vida original es inmediato. | Cumple | Ambos participantes identificaron intuitivamente el acceso a la hoja de vida original. |
| H6. Preseleccionar y exportar se hace sin ayuda. | Cumple | Ambos participantes encontraron fácilmente las opciones para seleccionar candidatos y exportar los resultados. |
| H7. El mensaje de «sin candidatos» lleva a una acción útil. | Cumple | Los participantes comprendieron que debían ajustar los criterios de búsqueda para obtener resultados más adecuados. |
| H8. La experiencia general es aceptable. | Cumple | Los participantes obtuvieron una puntuación SUS de 97.5/100 y 100/100, superando la meta de 85 puntos establecida por el equipo. |

#### Resultados del cuestionario SUS (System Usability Scale)

Con el propósito de complementar las observaciones cualitativas de las pruebas de usabilidad, se aplicó el cuestionario estandarizado **System Usability Scale (SUS)** a los dos participantes, después de finalizar su interacción con BeeMatch.

El cuestionario está compuesto por 10 afirmaciones, calificadas en una escala de 1 a 5, y permite obtener una puntuación de usabilidad entre 0 y 100.

#### Resultados individuales

| Participante | Perfil | Puntaje SUS |
|---|---|---:|
| Participante 1 | Superadministradora | 97.5 |
| Participante 2 | Administrador | 100 |
| **Promedio** | | **98.75** |

#### Respuestas del cuestionario

| N.º | Afirmación | Superadministradora | Administrador |
|---|---|---:|---:|
| 1 | Creo que me gustaría utilizar BeeMatch con frecuencia. | 5 | 5 |
| 2 | Encontré BeeMatch innecesariamente complejo. | 1 | 1 |
| 3 | Pensé que BeeMatch era fácil de utilizar. | 5 | 5 |
| 4 | Creo que necesitaría ayuda de una persona con conocimientos técnicos para poder utilizar BeeMatch. | 1 | 1 |
| 5 | Encontré que las diferentes funciones de BeeMatch estaban bien integradas. | 5 | 5 |
| 6 | Pensé que había demasiada inconsistencia en BeeMatch. | 1 | 1 |
| 7 | Imagino que la mayoría de las personas aprenderían a utilizar BeeMatch rápidamente. | 4 | 5 |
| 8 | Encontré BeeMatch muy difícil de utilizar. | 1 | 1 |
| 9 | Me sentí muy seguro utilizando BeeMatch. | 5 | 5 |
| 10 | Necesité aprender muchas cosas antes de poder utilizar BeeMatch. | 1 | 1 |

#### Análisis de resultados

Los participantes obtuvieron una puntuación de **97.5/100** y **100/100** respectivamente, superando la meta de 85 puntos establecida por el equipo durante el Sprint 2; La coincidencia en los resultados refleja una percepción muy positiva de la facilidad de uso de BeeMatch por parte de los dos perfiles evaluados.

Las respuestas reflejan que los participantes percibieron la plataforma como fácil de utilizar, poco compleja y con funcionalidades integradas. También manifestaron sentirse seguros durante su interacción y consideraron que otras personas podrían aprender a utilizarla rápidamente.

Estos resultados complementan las observaciones realizadas durante las sesiones, en las que los participantes destacaron la claridad de las secciones, la facilidad para interpretar los resultados, el acceso a las hojas de vida y las opciones de selección y exportación de candidatos. Por lo tanto, respalda la hipótesis H8, relacionada con la aceptación general de la experiencia de uso de la plataforma.

#### Evidencias de las pruebas

Se cuenta con capturas de pantalla de las sesiones realizadas mediante videollamada, en las que se observa la interacción de los participantes con las diferentes funcionalidades de BeeMatch.

Las evidencias incluyen:

- **Inicio de sesión:** acceso a la plataforma mediante la pantalla de autenticación.

<img width="442" height="260" alt="image" src="https://github.com/user-attachments/assets/1d7576ad-74fa-4cf9-9412-e1c351251cd7" />

<img width="442" height="260" alt="image" src="https://github.com/user-attachments/assets/b9ce0efc-cb86-4df2-b702-3b0c31d4b1c0" />


- **Registro de solicitudes:** diligenciamiento de los criterios y campos de búsqueda.

<img width="442" height="259" alt="image" src="https://github.com/user-attachments/assets/23d06043-ea69-4bb4-baae-13728d02152d" />

<img width="442" height="258" alt="image" src="https://github.com/user-attachments/assets/156c457d-2899-4158-892f-f20075e8dff1" />


- **Procesamiento:** visualización del indicador de avance de la búsqueda.

<img width="442" height="260" alt="image" src="https://github.com/user-attachments/assets/ce1bec00-2613-4b4d-947f-434b2ff33983" />


- **Resultados:** presentación de los candidatos recomendados y sus porcentajes de afinidad.

<img width="442" height="257" alt="image" src="https://github.com/user-attachments/assets/943b0a88-cd4f-4b56-bf02-0b43892a5101" />

<img width="442" height="260" alt="image" src="https://github.com/user-attachments/assets/9f599b9c-2bf3-4c36-bbc5-2c7f5d03f8fc" />


- **Consulta de hojas de vida:** acceso a los documentos originales de los candidatos.

<img width="442" height="260" alt="image" src="https://github.com/user-attachments/assets/26ec0e2a-d1ed-4b77-b632-529d95c82ccd" />

<img width="442" height="259" alt="image" src="https://github.com/user-attachments/assets/31049a43-756a-4fc3-8e01-03fbab0f1278" />


- **Exportación:** generación de archivos con los resultados de la búsqueda en formatos PDF y Excel.

<img width="442" height="259" alt="image" src="https://github.com/user-attachments/assets/44009d71-784f-4303-8b10-3d25ee14d4c1" />

<img width="442" height="259" alt="image" src="https://github.com/user-attachments/assets/39c8631c-31df-4e92-9581-1b16edbaa485" />


- **Gestión de usuarios:** visualización de las opciones de administración de cuentas.

<img width="442" height="259" alt="image" src="https://github.com/user-attachments/assets/e49cc6d9-87ec-4750-99be-0b71ae232ece" />

<img width="442" height="260" alt="image" src="https://github.com/user-attachments/assets/c4afd3be-0196-4cb2-b9e5-33add1b2fcd9" />


- **No evidenciado:** no se encuentran candidatos afines, ajuste de criterios y ejecuciones.

<img width="442" height="260" alt="image" src="https://github.com/user-attachments/assets/37526124-57ee-4145-8873-88a1fbcb2632" />

<img width="442" height="259" alt="image" src="https://github.com/user-attachments/assets/60b7480a-a2bf-42b3-9a0d-a7518fdd147f" />

<img width="442" height="260" alt="image" src="https://github.com/user-attachments/assets/d1b75ec5-731f-4c19-be00-4c38258c5ad9" />

<img width="442" height="260" alt="image" src="https://github.com/user-attachments/assets/d675ec5d-467d-4fa8-a748-2cf97099c362" />


- **Perfil Coordinador:** visualización de las funciones permitidas según el rol.

<img width="442" height="260" alt="image" src="https://github.com/user-attachments/assets/9ab946ae-8ba0-40a4-a81d-81f211464b03" />


#### Conclusiones

Las pruebas de usabilidad permitieron comprobar que BeeMatch presenta una experiencia de uso satisfactoria para los perfiles evaluados. Ambos participantes lograron comprender las funcionalidades principales y reconocieron la utilidad de los elementos visuales y mensajes que acompañan las acciones dentro de la plataforma.

En cuanto a la experiencia general, los participantes expresaron valoraciones de facilidad de uso del 98% y 100%, respectivamente. Estas valoraciones, junto con los resultados SUS, reflejan una percepción muy positiva de la plataforma.

Como resultado de las pruebas, se concluye que **BeeMatch cuenta con una interfaz gráfica comprensible y adecuada para los perfiles evaluados**.

---

### 3. Hallazgos, ajustes y alcance

**Hallazgo.** La superadministradora tuvo una dificultad al cambiar el rol de un usuario en la pantalla de gestión de usuarios (T9): intentó desplegar las opciones con doble clic. Por la regla de la sección 1.7 (una duda en 1 participante) se clasifica como de gravedad **media**: se anota y se prioriza para el Sprint 4.

**Alcance y límites de la prueba.**

- Participaron 2 personas de Bee, ambas con perfil administrativo (superadministradora y administrador), no coordinadores que usarían la aplicación a diario.
- Cada sesión completa duró entre 10 y 15 minutos, con la conversación incluida. No se midió el tiempo por tarea; las medidas principales fueron la observación por tarea y el cuestionario SUS.
- Con 2 participantes los resultados se leen como conteos, no como porcentajes de personas.

---

## Manual de Usuario

Documentar la aplicación y su uso para sus respectivos tipos de usuarios finales.

El manual de usuario no tiene por qué ser un documento escrito: puede ser también un video, o incluso la misma aplicación puede incorporarlo en la interfaz gráfica. Sin embargo, sin importar el medio que utilicen, el manual debe ser completo e incluir elementos gráficos que ayuden a guiar al usuario.

> **¡Recuerden que este manual se les entregará a sus respectivos clientes!**

| Criterio | Preguntas |
|---|---|
| **Guía** | • ¿El manual explica de forma clara, paso a paso, cómo utilizar las funciones principales de la aplicación, con un lenguaje accesible para el público objetivo?<br>• ¿Incluye capturas de pantalla, ejemplos visuales o diagramas que facilitan la comprensión del uso de la app? |


**Dirección de la aplicación:** `http://34.192.42.229`

### Quién puede hacer qué

| Rol | Qué ve en el menú lateral | Para qué sirve |
|---|---|---|
| **Coordinador** | Nueva búsqueda, Candidatos | Registrar solicitudes de clientes, ver los candidatos recomendados y preseleccionar. |
| **Director** | Nueva búsqueda, Candidatos, Historial | Lo mismo que el Coordinador, y además consultar y reutilizar solicitudes anteriores. |
| **Administrador** | Inicio, Nueva búsqueda, Solicitudes, Usuarios, Bitácora, Candidatos, Historial | Todo lo anterior, más gestionar usuarios, ver la actividad y configurar el sistema. |
| **Superadministradora** | El mismo menú del Administrador | Además crea las cuentas, registra los clientes y es la única que da el rol de Administrador. |

### 1. Entrar al sistema

1. Abre la dirección de la aplicación en el navegador.
2. Escribe tu **correo corporativo** (tiene la forma `nombre.apellido@beeconsultoria.com`) y tu contraseña, y pulsa para entrar.
3. Arriba verás tu nombre y tu rol.
4. La primera vez, el sistema te pide **cambiar la contraseña inicial** que te dio la superadministradora. Desde ese momento solo tú la conoces: ella no puede verla. Puedes cambiarla cuando quieras con el enlace **Cambiar contraseña**, arriba a la derecha.
5. Después de **5 intentos fallidos** la cuenta se bloquea 15 minutos.


### 2. Cómo se consigue una cuenta

No hay registro propio: **la superadministradora crea las cuentas**. Si aún no tienes una, pídesela.

1. Ella entra a **Usuarios**, escribe tu nombre y tu correo (`nombre.apellido@beeconsultoria.com`), te asigna un rol y una **contraseña inicial**, y te la comunica.
2. Entras con esa contraseña y el sistema te obliga a cambiarla por una propia.
3. Si dejas de trabajar con el sistema, ella puede **inactivar** tu cuenta (no entras, pero se conserva todo) o **borrar** tu perfil. Al borrarlo, tus solicitudes se conservan en el historial con tu nombre y la marca "cuenta eliminada".


### 3. Registrar una solicitud y buscar candidatos

1. En el menú lateral entra a **Nueva búsqueda**.
2. Completa **Cliente**, **Proyecto**, **Rol requerido** y **Experiencia mínima**. El **cliente se elige de una lista**: los registra la superadministradora y no se pueden escribir nuevos (si falta uno, pídeselo a ella). Los campos obligatorios se resaltan si faltan.
3. Agrega los criterios (tecnologías, frameworks, idiomas, conocimientos del sector): escribe cada uno y pulsa **Enter** o coma para que quede como una etiqueta.
4. En **Detalles de la solicitud** puedes escribir el resto del perfil con tus propias palabras.
5. Pulsa **Buscar candidatos con IA**. Si prefieres seguir después, pulsa **Guardar borrador**.


### 4. Esperar el análisis

Una barra de progreso muestra en qué paso va el análisis. Puede tardar **hasta dos minutos**. Puedes dejar la pantalla abierta y **no necesitas volver a pulsar el botón**. Si algo falla (por ejemplo, el repositorio o la IA no responden), el sistema lo explica y ofrece **Reintentar**.


### 5. Leer los resultados

La pantalla de resultados muestra los **cinco candidatos más afines**. De cada uno verás:

- El **porcentaje de afinidad** y su nivel.
- Una **explicación** de por qué coincide con el perfil, con fragmentos de su hoja de vida.
- Los requisitos **evidenciados** y los **no evidenciados**. "No evidenciado" significa que **la hoja de vida no menciona** ese requisito; no significa que la persona no lo tenga.
- La nota: *"La decisión final corresponde al reclutador."* BeeMatch apoya la decisión, no la reemplaza.

Si ninguna hoja de vida es afín, el sistema lo dice y te sugiere ajustar los criterios.


### 6. Abrir la hoja de vida original

En cada candidato hay un enlace a su **hoja de vida original** en el repositorio (Google Drive). Si el archivo ya no está o el enlace no es válido, el sistema lo avisa.

### 7. Preseleccionar y exportar

1. Pulsa **Preseleccionar** en los candidatos que quieras llevar al cliente. Quedan marcados como **Preseleccionado**.
2. Pulsa **Exportar Excel** o **Exportar PDF**. Debes seleccionar al menos un candidato.


### 8. Historial y nueva ejecución (Director y Administrador)

1. Entra a **Historial** para ver las solicitudes anteriores. Puedes filtrar por cliente.
2. Abre una solicitud para ver sus ejecuciones y sus resultados.
3. Pulsa **Duplicar** para crear una solicitud nueva a partir de una anterior, o ajusta los criterios y pulsa **Confirmar y volver a buscar** para ejecutarla otra vez.


### 9. Candidatos

La pantalla **Candidatos** lista las hojas de vida indexadas y su estado (indexada o no procesable).

### 10. Administración (Administrador y Superadministradora)

- **Usuarios:** crear usuarios con una contraseña inicial, cambiar su rol, inactivarlos y borrar su perfil (el historial se conserva).
- **Clientes (solo la superadministradora):** registrar, renombrar y borrar clientes. Un cliente con solicitudes no se puede borrar.
- **Bitácora:** consulta de la actividad del sistema (quién hizo qué y cuándo).
- **Configuración:** conexión con el repositorio de hojas de vida (Google Drive), sincronización bajo demanda y parámetros de la recomendación, como el umbral mínimo de afinidad.


### 11. Cerrar la sesión

Pulsa **Cerrar sesión** en la parte inferior del menú lateral. La sesión también se cierra sola después de un tiempo sin actividad.

### 12. Preguntas frecuentes

| Pregunta | Respuesta |
|---|---|
| No tengo cuenta. | No hay registro propio: pídele a la superadministradora que te cree una. |
| Olvidé mi contraseña. | La superadministradora no puede verla, pero puede crearte una cuenta nueva con otra contraseña inicial. |
| Mi cliente no aparece en la lista. | Pídele a la superadministradora que lo registre en Clientes. |
| El correo no es válido al crear una cuenta. | Debe tener la forma `nombre.apellido@beeconsultoria.com`, en minúsculas y sin espacios. |
| La búsqueda no avanza. | Puede tardar hasta dos minutos. Si pasa más tiempo o aparece un error, pulsa Reintentar. |
| Un requisito sale "no evidenciado". | La hoja de vida no lo menciona; no quiere decir que la persona no lo tenga. Revisa el documento original. |
| El navegador dice "No seguro". | La aplicación se sirve por ahora sin HTTPS (ver "Despliegue"). |

---

## Despliegue de la Aplicación

La aplicación debe desplegarse en una nube pública, ya sea de forma manual o automática, y se debe documentar el proceso de despliegue.

Adjuntar el link a la aplicación en la Wiki y en el README.

| Criterio | Preguntas |
|---|---|
| **Despliegue** | • ¿La aplicación está desplegada correctamente en una nube pública?<br>• En caso de tener un despliegue automático: ¿Es el proceso mantenible y escalable?<br>• En caso de tener un despliegue manual: ¿Es el proceso seguro y resiliente a errores? |
| **Accesibilidad** | • ¿La aplicación es accesible desde internet? |
| **Documentación** | • ¿La documentación del proceso de despliegue es completa y clara? |

### Enlace de la aplicación

**http://34.192.42.229** (Amazon Web Services, región us-east-1, IP elástica fija).

Documentación técnica completa en el repositorio: [`docs/despliegue-aws.md`](https://github.com/jalvarez01/BeeMatch/blob/main/docs/despliegue-aws.md).

### Despliegue: qué hay y cómo es el proceso

**Tipo de despliegue: manual y guiado por scripts.** Un solo servidor virtual de AWS (EC2, Ubuntu 24.04, `t3.small`, disco de 30 GB) ejecuta cinco contenedores con Docker Compose.

```mermaid
flowchart LR
    U[Navegador] -->|80 y 443| W[web<br/>Caddy + frontend React]
    W -->|/api| A[api<br/>FastAPI]
    A --> D[(db<br/>PostgreSQL + pgvector)]
    A --> R[(redis<br/>cola y caché)]
    K[worker<br/>RQ + planificador] --> R
    K --> D
    A -.-> G[Google Drive]
    K -.-> G
    A -.-> O[OpenAI]
    K -.-> O
```

| Contenedor | Función |
|---|---|
| `web` | Caddy sirve el frontend compilado y redirige `/api` a la API. Obtiene el certificado HTTPS automáticamente cuando `SITIO` es un dominio. |
| `api` | FastAPI. Corre con un usuario sin privilegios. |
| `worker` | Ejecuta las búsquedas largas y la sincronización programada con Google Drive. |
| `db` | PostgreSQL 16 con la extensión pgvector. Volumen persistente. |
| `redis` | Cola de trabajos y caché de embeddings, con persistencia (AOF). |

### Pasos del despliegue

1. **Crear el servidor** en EC2 (Ubuntu 24.04, `t3.small`, 30 GB) y asignarle una **IP elástica** para que la dirección no cambie.
2. **Abrir solo los puertos 80 y 443** al público (el 22 para administrar, restringido). Ni la base de datos ni Redis se exponen.
3. **Preparar el servidor** con `scripts/aws/bootstrap-ec2.sh` (instala Docker y deja el servidor listo).
4. **Clonar el repositorio** en `/opt/beematch/app`.
5. **Crear `.env.production`** a partir de `.env.production.example` y llenar los secretos (generados en el propio servidor): contraseña de la base, `JWT_SECRET`, `ENCRYPTION_KEY`, datos de la superadministradora y las llaves de OpenAI.
6. **Desplegar** con `RAMA=main ./scripts/aws/desplegar.sh`. El script toma un respaldo previo, construye las imágenes, levanta los contenedores y espera a que la API esté sana.
7. **Verificar** con `docker compose ps` (todos `healthy`) y entrando a la aplicación.

### Por qué el proceso es seguro y resiliente

| Aspecto | Qué se hizo |
|---|---|
| Arranque seguro | La API **se niega a arrancar** en producción con un `JWT_SECRET` de ejemplo o corto, sin `ENCRYPTION_KEY` válida, con una base que no sea PostgreSQL o con una contraseña de superadministradora de menos de 12 caracteres (`backend/produccion.py`). Esto evitó un despliegue inseguro en la primera prueba. |
| Respaldos | `desplegar.sh` toma un respaldo de la base antes de cada despliegue; `respaldar.sh` y `restaurar.sh` permiten hacerlo y revertirlo a mano. |
| Salud | `/health` y `/health/ready` revisan la base, Redis y el worker. Los contenedores tienen *healthchecks*. |
| Caídas de Redis | Si Redis o el worker no están, la búsqueda se ejecuta dentro de la API en lugar de fallar. |
| Observabilidad | Registros en JSON con un identificador por petición; Sentry opcional. |
| Secretos | Nunca están en el repositorio; viven en `.env.production` o en AWS Parameter Store (`scripts/aws/secretos-ssm.sh`). |
| Datos | La base y Redis están en volúmenes, así que sobreviven a reinicios y a nuevos despliegues. |

### Limitaciones conocidas

- **Sin HTTPS ni dominio todavía:** hoy se entra por IP y por HTTP. El código ya soporta HTTPS automático cuando se configure un dominio (`SITIO`). La cuenta de laboratorio de AWS no permite comprar dominios, así que habría que registrarlo en otro proveedor.
- **Un solo servidor, sin alta disponibilidad.** Es suficiente para una herramienta interna de un área.
- **Despliegue manual:** no hay despliegue automático desde GitHub. Mejora posible: un flujo de GitHub Actions que ejecute el script por SSH.
- **No probado en AWS real:** la emisión del certificado HTTPS y el script de secretos con Parameter Store.
- **Crédito de la cuenta de estudiante:** el costo estimado es de unos 21 USD al mes (alcanza para unos 2 meses con 50 USD). El servidor puede detenerse cuando no se use.

### Respuestas a los criterios

- **¿Está desplegada correctamente en una nube pública?** Sí, en AWS, con los cinco contenedores `healthy`.
- **¿Es accesible desde internet?** Sí, en `http://34.192.42.229`.
- **Proceso manual: ¿es seguro y resiliente a errores?** Sí: validación de arranque, respaldo previo, espera a que la API esté sana, y reversión con `restaurar.sh`.
- **¿Documentación completa?** `docs/despliegue-aws.md` cubre el proceso de punta a punta y esta sección lo resume.

---

## Desarrollo de código

**Entregable asociado:** Un desarrollo funcional mínimo viable (MVP) que contenga las funcionalidades de la solución planeadas en el Sprint 3 en el repositorio.

### Desarrollo Sprint 3

| Criterio | Preguntas |
|---|---|
| **Cumplimiento funcional** | • ¿Las historias de usuario planeadas para el Sprint 3 fueron implementadas correctamente en el MVP? |
| **Gestión técnica del desarrollo** | • ¿Se usaron adecuadamente las herramientas de desarrollo como Git?<br>• ¿El repositorio contiene todo el código correspondiente al MVP? |

#### Cumplimiento funcional

| Historia de usuario | Responsable | Pull request integrado |
|---|---|---|
| HU-06 Consulta de bitácora de actividad | Juan José Álvarez | #52 (30/10/2026) |
| HU-07 Configuración de parámetros de recomendación | Juan José Álvarez | #52 (30/10/2026) |
| HU-11 Guardado de solicitud como borrador | Viviana Arango | #53 (05/11/2026) |
| HU-14 Reutilización de una solicitud anterior | Viviana Arango | #53 (05/11/2026) |
| HU-24 Marcación de candidatos preseleccionados | Jose Barrientos | #54 (06/11/2026) |
| HU-25 Exportación de la preselección para el cliente | Jose Barrientos | #54 (06/11/2026) |
| HU-12 Registro del cliente asociado a la solicitud | Jeronimo Rodriguez | #55 (10/11/2026) |
| HU-15 Edición de solicitud y nueva ejecución de búsqueda | Jeronimo Rodriguez y Helen Sanabria | #55 (10/11/2026) y #64 (11/11/2026) |
| HU-09 Registro de solicitud con campos estructurados | Helen Sanabria | #64 (11/11/2026) |
| HU-08 Registro de solicitud en lenguaje natural | Ver código | Hay pruebas (`test_hu08_descripcion_en_lenguaje_natural.py`) |
| HU-13 Consulta del historial de solicitudes | Ver código | La pantalla Historial existe |
| HU-17 Extracción de contenido de archivos PDF y Word | Ver código | Hay pruebas (`test_extraccion_documentos.py`) |

Además del código de las historias, este sprint incluyó trabajo de **infraestructura y calidad** que no estaba en una historia de usuario y que hizo posible el despliegue:

| Pull request | Fecha | Qué aporta |
|---|---|---|
| #56 | 11/11/2026 | Integración continua con GitHub Actions y Ruff sin errores |
| #57 | 11/11/2026 | PostgreSQL con pgvector: índices de búsqueda, pruebas y migración desde SQLite |
| #58 | 11/11/2026 | Redis y worker: planificador en el worker, caché de embeddings y recuperación si Redis cae |
| #59 | 11/11/2026 | Despliegue en AWS: composición de producción, Caddy, scripts de EC2 y validación de arranque |
| #60 | 11/11/2026 | Observabilidad (registros en JSON, identificador por petición, Sentry) y gestión de secretos |
| #61 | 11/11/2026 | Migraciones versionadas con Alembic |
| #62 y #63 | 11/11/2026 | `node_modules` fuera del control de versiones y documento del estado de la arquitectura |
| #65 | 13/11/2026 | Corrección encontrada en producción: el modelo de IA inventaba identificadores de evidencia y la búsqueda fallaba con PostgreSQL |
| #66 | 13/11/2026 | Versión final de `development` a `main` |

**Un error real encontrado al desplegar (para la sustentación).** En producción, una búsqueda terminaba en error al 80%. El registro de PostgreSQL mostró `value too long for type character varying(36)`: el modelo de IA devolvía como identificador de evidencia un texto largo inventado, algo que SQLite (usado en desarrollo) no valida y PostgreSQL sí. Se corrigió exigiendo que cada evidencia apunte a un fragmento realmente entregado al modelo para ese candidato, se agregó el *traceback* a los registros y se hizo que la bitácora no se pierda cuando la transacción falla (PR #65, 11 pruebas nuevas).

La tabla se armó con los pull requests integrados y con el estado de los issues, no con un documento de planeación.

#### Gestión técnica del desarrollo

- **Estrategia de ramas.** Una rama por integrante (`juanjobranch`, `helenbranch`, `jerobranch`, `josebranch`, `vivibranch`) y ramas temáticas para infraestructura (`infra/...`, `fix/...`, `docs/...`). Un pull request por entrega hacia `development`, y `main` solo para lo entregado.
- **Pull requests del sprint.** #52 a #66 (`gh pr list --state merged`). Todos pasaron por revisión y por los cuatro flujos de CI antes de integrarse.
- **Repositorio.** Contiene todo el código del MVP: 9.280 líneas de Python en `backend/` (sin migraciones), 5.375 líneas de TypeScript en `frontend/src`, 12 pantallas y 109 commits en `development` (`wc -l`, `ls`, `git log`).
- **Calidad.** 545 pruebas automáticas, 83% de cobertura del backend, Ruff y ESLint, integración continua en cada pull request.
- **Revisión.** El pull request #64 (Helen) se revisó contra el criterio de aceptación de HU-09 y HU-15 con pruebas automáticas y una prueba en el navegador antes de integrarse.
- **Infraestructura.** `docker-compose.yml` (desarrollo) y `docker-compose.prod.yml` (producción), con scripts de despliegue en `scripts/aws/`.
- **Backlog.** Hoy hay 4 de 31 issues cerrados (HU-11, HU-14, HU-24 y HU-25); los issues #27 a #31 son duplicados o de prueba.
- **Documentos de entregas anteriores.** El `README.md` aún describe OneDrive como origen de las hojas de vida cuando el origen real es Google Drive.

#### Pruebas automáticas de software

Resultado de la ejecución del 13/11/2026 sobre la rama `development`: **545 pruebas pasan, 29 se omiten y 0 fallan; cobertura del backend: 83%** (79% en el Sprint 2).

| Flujo de CI | Qué verifica |
|---|---|
| Backend (Ruff y pytest sobre SQLite) | Estilo y la suite completa |
| Pruebas sobre PostgreSQL con pgvector | Las mismas pruebas contra la base de producción, incluidas las migraciones |
| Pruebas con Redis real | La cola, el worker y la caché con un Redis de verdad |
| Frontend (lint, pruebas y compilación) | ESLint, pruebas y `vite build` |

Las 29 pruebas omitidas son las que necesitan PostgreSQL o Redis reales; en CI se ejecutan en sus propios flujos.

#### Casos de prueba del Sprint 3

Las pruebas automáticas que cubren cada historia del sprint son:

| Historia | Pruebas automáticas que la cubren |
|---|---|
| HU-06 | `tests/test_hu06_bitacora.py` |
| HU-07 | `tests/test_hu07_parametros_recomendacion.py` |
| HU-08 | `tests/test_hu08_descripcion_en_lenguaje_natural.py` |
| HU-09 | `tests/test_hu09_campos_estructurados.py` |
| HU-11 y HU-14 | `tests/test_hu01_borrador_hu02_duplicar.py` |
| HU-12 | `tests/test_hu12_cliente_en_la_solicitud.py` |
| HU-15 | `tests/test_hu15_ajuste_y_reejecucion.py` |
| HU-24 | `tests/test_hu24_preseleccion.py` |
| HU-25 | `tests/test_hu25_exportacion.py` |


---

## Sustentación

### Para el cliente

Una review convencional donde se muestra el sprint goal, los avances y las deudas o elementos prometidos que quedaron pendientes. Se sugiere que sea tipo pitch.

Puntos para el pitch: el producto está desplegado y accesible por internet; la preselección que antes tomaba entre 15 minutos y una hora ahora se resuelve en minutos; la explicación y la evidencia del documento permiten auditar cada recomendación; las pruebas con Dyanna y Octavio dieron un SUS de 97,5 y 100. Deudas: HTTPS y dominio propio, y respaldo programado.

### Para el profesor

| Área | Descripción | Qué mostrar |
|---|---|---|
| Desarrollo de Código | Demo de las funcionalidades del MVP desarrolladas en el Sprint 3. | Borrador y reutilización, estructurados, preselección y exportación, bitácora y parámetros |
| Despliegue | Acceder a la aplicación desplegada. | `http://34.192.42.229` y `docker compose ps` en el servidor |
| Caso de Negocio | Resumen de la actualización del caso de negocio. | Sección 6: viabilidad técnica, operativa y económica |
| Pruebas de Usabilidad | Resumen de los resultados de las pruebas de usabilidad. | SUS de los dos participantes, observaciones por tarea y hallazgo. |
| Manual de Usuario | Demostración interactiva del manual de usuario. | Recorrido por las pantallas de cada rol |
