# Proyecto Integrador 2
## Documento maestro – Sprint 3

### Notas importantes

- Por cada sprint es necesario tener un repositorio de las ceremonias hechas al interior del equipo, con sus respectivas evidencias (grabaciones, fotos, actas de reuniones). Estas evidencias tendrán un peso en la rúbrica de evaluación.
- En este documento se enuncian los contenidos de cada entrega, pero no serán documentos en Word, sino que serán secciones dentro de una Wiki (o su elemento homólogo en la herramienta de gestión del proyecto que se esté trabajando).
- En cada entrega hay una presentación, y cada presentación tiene contenidos asociados.
- La sustentación de cada entrega es de carácter obligatorio. **Ojo:** si un integrante no asiste a la sustentación, tendrá 0.0 en la nota completa del sprint.
- Este documento estará disponible en Interactiva y en Teams.

---

## Entrega Sprint 3

A continuación, encontrarán todos los ítems evaluables para el Sprint 3.

Recuerden que todo esto debe diligenciarse en la plataforma de gestión de proyectos que se esté utilizando. **NO se recibe un documento por aparte; SOLO SE REVISA LA HERRAMIENTA DE GESTIÓN DE PROYECTOS.**

En este Sprint nos centramos en concluir y pulir la implementación del producto. **SE ESPERAN AVANCES MENORES A NIVEL DE DESARROLLO.**

### Entregables

- [ ] Producto Software con la funcionalidad comprometida para el Sprint 3.
- [ ] Actualización de los documentos de las entregas pasadas (solo si se considera necesario).
- [ ] Backlog al día (¡Es necesario ir cerrando los Sprints!).
- [ ] Evidencias de las ceremonias.
- [ ] Versión final del Caso de Negocios.
- [ ] Casos de Prueba diseñados y ejecutados para el Sprint 3.
- [ ] Pruebas Automáticas de Software.
- [ ] Resultados de las Pruebas de Usabilidad.
- [ ] Manual de Usuario.
- [ ] Despliegue de la Aplicación en una nube pública.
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

### Sección 6. Viabilidad del Proyecto

| Criterio | Preguntas |
|---|---|
| **Análisis** | • ¿El análisis demuestra si el proyecto es viable técnica y operativamente según la información presentada? |
| **Conclusión** | • ¿La conclusión del Caso de Negocio es coherente con el análisis de viabilidad y costo-beneficio del proyecto? |

---

## Resultados Pruebas de Usabilidad

Ejecutar las pruebas de usabilidad con los usuarios finales que van a utilizar el sistema, usando como referencia el "Protocolo Pruebas de Usabilidad" planeado durante el pasado Sprint 2.

Documentar el proceso y los resultados de las pruebas en la Wiki. Con base en estos, determinar si se deben hacer ajustes a la interfaz gráfica de la aplicación. Si los ajustes necesarios son sencillos, deben aplicarse antes de la entrega final; si su complejidad es muy alta, deben planearse en una o más historias de usuario que se realizarían en un hipotético Sprint 4.

### Ejecución de pruebas de usabilidad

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
| T2. Registro de solicitud | La participante comprendió que algunos campos son obligatorios. Sin embargo, presentó una dificultad al cambiar el rol de un usuario: inicialmente intentó desplegar las opciones mediante doble clic, pero la interacción requería utilizar la tecla Delete. |
| T3. Indicador de progreso | Identificó correctamente la barra como un indicador de carga y comprendió que debía esperar a que terminara la búsqueda. |
| T4. Priorización de candidatos | Comprendió que un porcentaje más alto representa un mayor nivel de afinidad entre los candidatos y los criterios de búsqueda. |
| H4. Interpretación de «No evidenciado» | Interpretó correctamente que la información no estaba presente en la hoja de vida y que, por lo tanto, no podía establecerse una coincidencia con ese criterio. A partir de esto, reconoció la posibilidad de ajustar los criterios de búsqueda. |
| T5. Consulta de hoja de vida | Encontró intuitivamente el acceso al documento y pudo abrir la hoja de vida correspondiente al candidato. |
| T6. Preselección y exportación | Identificó fácilmente los botones para seleccionar candidatos y exportar los resultados tanto a PDF como a Excel. |
| T8. Búsqueda sin candidatos afines | Comprendió que, cuando no se obtienen candidatos, debe ajustar los criterios o mejorar el prompt proporcionado a la IA. |
| T9. Gestión de usuarios | Se exploró la interfaz de gestión de usuarios y las opciones de administración de cuentas. |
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
| H1. La persona registra una solicitud sin ayuda y entiende qué campos faltan. | Cumplimiento general | Ambos participantes comprendieron la obligatoriedad de los campos y las validaciones del formulario. Se identificó una dificultad puntual en la interacción para cambiar el rol de un usuario. |
| H2. El indicador de progreso evita que la persona repita la búsqueda. | Cumple | Ambos participantes identificaron correctamente el indicador de procesamiento y comprendieron que debían esperar a que terminara la búsqueda. |
| H3. El porcentaje, la etiqueta y la explicación permiten priorizar rápidamente. | Cumple | Los participantes comprendieron que los porcentajes y niveles de afinidad permiten identificar los candidatos más relacionados con los criterios solicitados. |
| H4. La distinción «No evidenciado» se entiende como ausencia de información en el documento. | Cumplimiento general | La Superadministradora interpretó correctamente que la información no estaba presente en la hoja de vida. El segundo participante comprendió que no existían candidatos que cumplieran los criterios de búsqueda. |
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

### Respuestas del cuestionario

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

## Manual de Usuario

Documentar la aplicación y su uso para sus respectivos tipos de usuarios finales.

El manual de usuario no tiene por qué ser un documento escrito: puede ser también un video, o incluso la misma aplicación puede incorporarlo en la interfaz gráfica. Sin embargo, sin importar el medio que utilicen, el manual debe ser completo e incluir elementos gráficos que ayuden a guiar al usuario.

> **¡Recuerden que este manual se les entregará a sus respectivos clientes!**

| Criterio | Preguntas |
|---|---|
| **Guía** | • ¿El manual explica de forma clara, paso a paso, cómo utilizar las funciones principales de la aplicación, con un lenguaje accesible para el público objetivo?<br>• ¿Incluye capturas de pantalla, ejemplos visuales o diagramas que facilitan la comprensión del uso de la app? |

---

## Despliegue de la Aplicación

La aplicación debe desplegarse en una nube pública, ya sea de forma manual o automática, y se debe documentar el proceso de despliegue.

Adjuntar el link a la aplicación en la Wiki y en el README.

| Criterio | Preguntas |
|---|---|
| **Despliegue** | • ¿La aplicación está desplegada correctamente en una nube pública?<br>• En caso de tener un despliegue automático: ¿Es el proceso mantenible y escalable?<br>• En caso de tener un despliegue manual: ¿Es el proceso seguro y resiliente a errores? |
| **Accesibilidad** | • ¿La aplicación es accesible desde internet? |
| **Documentación** | • ¿La documentación del proceso de despliegue es completa y clara? |

---

## Desarrollo de código

**Entregable asociado:** Un desarrollo funcional mínimo viable (MVP) que contenga las funcionalidades de la solución planeadas en el Sprint 3 en el repositorio.

### Desarrollo Sprint 3

| Criterio | Preguntas |
|---|---|
| **Cumplimiento funcional** | • ¿Las historias de usuario planeadas para el Sprint 3 fueron implementadas correctamente en el MVP? |
| **Gestión técnica del desarrollo** | • ¿Se usaron adecuadamente las herramientas de desarrollo como Git?<br>• ¿El repositorio contiene todo el código correspondiente al MVP? |

---