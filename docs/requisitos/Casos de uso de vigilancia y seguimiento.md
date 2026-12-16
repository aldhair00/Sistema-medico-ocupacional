# Vigilancia y seguimiento · Fichas CU-12 a CU-17

**UTEQ · Fase 2 · ERS v0.3 · Versión para validación · 16 de diciembre de 2026**

Humberto Herrera coordina la revisión del módulo. Se propone que Joseph Calderón realice la revisión cruzada. La decisión sobre el alcance de la primera entrega sigue pendiente en PV-012.

[ERS](levantamiento-uteq.tex) · [Matriz de trazabilidad](Matriz%20de%20trazabilidad.md) · [Casos de uso generales](Diagrama%20general%20de%20casos%20de%20uso.svg) · [Actividad 05](05%20Actividades%20de%20vigilancia%20y%20seguimiento.svg) · [Secuencia 08](08%20Secuencia%20de%20seguimiento%20y%20alertas.svg) · [Estados 13](13%20Estados%20de%20un%20control%20médico.svg)

## Recorrido para la reunión

Con una persona ficticia que ya tiene expediente, abrir un caso y programar dos controles. Fijar una fecha de revisión posterior al primero y anterior al segundo. Comprobar que el primero figura vencido y el segundo pendiente. Reprogramar el vencido, atender el otro, registrar la evolución y generar el informe. Con los datos de CA-16, revisar después los recuentos de personas y de consultas y las restricciones de consulta nominal y exportación. Las condiciones de error y los ejemplos son propuestas para revisar con la médica. Las verificaciones están pendientes de ejecución.

En los seis casos se requiere una sesión individual vigente. El permiso para una operación se comprueba antes de exponer datos o registrar cambios. Se identifica al profesional y se dejan los registros de acceso y cambios que correspondan. Aplican RF-001, RF-005, RF-006, RF-007, RN-004, RN-009, RNF-003, RNF-005 y RNF-014. Los perfiles, datos visibles y reglas de rectificación se validarán en PV-008 y PV-011. No se presupone acceso clínico para quien administra cuentas.

## CU-12 · Abrir caso de seguimiento

**Objetivo.** Registrar en el expediente un caso que requiere seguimiento médico ocupacional.

**Actor y permisos.** Médica ocupacional con permiso de registro clínico sobre el expediente.

**Inicio.** Expediente abierto mediante CU-01. La médica identifica un motivo que requiere controles posteriores, por ejemplo tras una consulta, una evaluación o un reintegro.

| Paso | Acción de la médica | Respuesta esperada |
|---|---|---|
| 1 | Solicita abrir el seguimiento desde el expediente. | Verifica permisos y muestra los casos de seguimiento existentes de la persona. |
| 2 | Confirma que no existe un caso abierto por el mismo motivo. | Presenta el formulario del caso con la identificación del expediente. |
| 3 | Registra motivo, antecedentes, evaluación, diagnóstico CIE-10 y recomendaciones. | Señala los campos pendientes y conserva los ingresados. |
| 4 | Solicita guardar el caso. | Guarda el caso en el mismo expediente con fecha y profesional y registra la operación. |
| 5 | Comprueba la confirmación. | Identifica el caso abierto y permite programar controles mediante CU-13. |

**Alternativas y excepciones**

- **1a. Acceso denegado.** Terminar sin mostrar casos ni datos clínicos.
- **2a. Caso abierto por el mismo motivo.** Seleccionarlo y continuar en CU-13 o CU-14 sin crear otro caso.
- **3a. Dato obligatorio omitido.** Indicar el campo y volver al paso 3.
- **4a. Guardado sin confirmar.** Comprobar si el caso existe antes de repetir el registro para evitar duplicados.

**Resultado y comprobación.** Abrir un caso y repetir el intento con el mismo motivo. Debe existir un único caso abierto, vinculado al expediente, con la fecha y la profesional que lo registró.

**Trazabilidad.** RF-032, RF-033 · RN-001 · RNF-010 · CA-12 · actividad 05.

**Por validar.** ¿Qué motivos abren un caso y cuándo un mismo motivo justifica uno nuevo? ¿Qué campos son obligatorios? PV-001, PV-014.

## CU-13 · Programar controles y revisar alertas

**Objetivo.** Fijar las fechas de control de un caso y conocer cuáles están pendientes o vencidos.

**Actor y permisos.** Médica ocupacional con permiso para programar y modificar controles. La fecha la establece la profesional autorizada (RN-006).

**Inicio.** Caso abierto mediante CU-12, o la médica revisa el listado de alertas de los casos autorizados.

| Paso | Acción de la médica | Respuesta esperada |
|---|---|---|
| 1 | Selecciona el caso y programa un control con fecha. | Verifica permisos y valida la fecha. |
| 2 | Confirma la programación. | Guarda el control como pendiente, vinculado al caso, con fecha y profesional, y registra la operación. |
| 3 | Abre el listado de controles. | Compara cada fecha programada con la fecha de revisión y presenta los controles pendientes y vencidos dentro del sistema. |
| 4 | Selecciona un control del listado. | Muestra el caso y el control para su atención mediante CU-14. |

**Alternativas y excepciones**

- **1a. Fecha ausente o no válida.** Indicar el campo y conservar los datos ingresados.
- **2a. Guardado sin confirmar.** Comprobar el caso antes de reintentar para no duplicar el control.
- **3a. Consulta denegada.** Terminar sin devolver controles.
- **4a. Cambio de fecha.** La médica indica una nueva fecha. Se comprueba el permiso de modificación, se guarda la nueva fecha conservando la anterior y su autoría y se vuelve a clasificar el control. Si el guardado no se confirma, se mantiene la fecha anterior.

**Resultado y comprobación.** Con una fecha de revisión fija, un control con fecha anterior y sin atender figura vencido y uno con fecha posterior figura pendiente. Al reprogramar el vencido con una fecha posterior, pasa a pendiente y la fecha anterior sigue consultable.

**Trazabilidad.** RF-034, RF-035 · RN-006, RN-009 · RNF-010 · CA-12 · actividad 05, secuencia 08 y estados 13.

**Por validar.** Estado del control el día previsto, fin de la alerta, canal externo y destinatarios. PV-006.

## CU-14 · Registrar evolución y recomendaciones

**Objetivo.** Documentar el resultado de un control y la evolución del caso.

**Actor y permisos.** Médica ocupacional con permiso de registro clínico sobre el caso.

**Inicio.** La médica selecciona un control pendiente o vencido desde CU-13, o un caso abierto del expediente.

| Paso | Acción de la médica | Respuesta esperada |
|---|---|---|
| 1 | Abre el control seleccionado. | Verifica permisos y muestra el caso, sus controles y la evolución previa. |
| 2 | Registra el resultado del control y la evolución. | Conserva los datos ingresados y señala los pendientes. |
| 3 | Registra las recomendaciones y solicita guardar. | Comprueba permiso y datos aplicables. |
| 4 | Comprueba la confirmación. | Guarda la evolución con fecha y profesional, marca el control como atendido, lo retira del listado pendiente y registra la operación. |
| 5 | Decide si requiere otro control. | Permite volver a CU-13 o continuar con CU-15. |

**Alternativas y excepciones**

- **2a. Reintegro o adaptación laboral.** Registrar el reintegro o la adaptación dentro del mismo caso. No crear por ello una evaluación ocupacional.
- **3a. Sin permiso o datos incompletos.** Denegar o indicar los campos y mantener el control sin cambios.
- **4a. Guardado sin confirmar.** Mantener el control pendiente y comprobar su estado antes de reintentar.

**Resultado y comprobación.** Con dos controles programados, atender uno. El atendido sale del listado pendiente y el otro conserva su estado. La evolución identifica a la profesional y la fecha.

**Trazabilidad.** RF-033, RF-036, RF-037 · RN-001, RN-009 · RNF-010 · CA-12, CA-13 · actividad 05, secuencia 08 y estados 13.

**Por validar.** Formularios y registros que corresponden a un reintegro o retiro, y cómo distinguirlos de una evaluación ocupacional. PV-001, PV-002.

## CU-15 · Generar informe de seguimiento

**Objetivo.** Emitir un informe del caso con los datos del expediente y el texto redactado por la médica.

**Actor y permisos.** Médica ocupacional con permiso de emisión sobre el caso.

**Inicio.** El caso tiene al menos una evolución registrada mediante CU-14 y la médica solicita el informe.

| Paso | Acción de la médica | Respuesta esperada |
|---|---|---|
| 1 | Solicita el informe del caso. | Verifica permisos y precarga identificación, caso, controles y evolución registrados. |
| 2 | Redacta la valoración, el pronóstico y las recomendaciones. | Conserva el texto redactado sin sustituirlo por datos automáticos. |
| 3 | Revisa y confirma el informe. | Genera el informe, lo asocia al expediente y al caso, identifica a la profesional y registra la emisión. |
| 4 | Consulta el informe desde el expediente. | Presenta el informe guardado. |
| 5 | Decide si cierra el caso. | Registra el cierre cuando se solicita. Si no, el caso sigue abierto con sus controles. |

**Alternativas y excepciones**

- **1a. Permiso denegado.** Terminar sin entregar información clínica.
- **2a. Texto obligatorio omitido.** Indicar el campo y volver al paso 2.
- **3a. Generación o asociación sin confirmar.** Conservar el caso y comprobar si existe un informe asociado antes de reintentar.
- **5a. Controles sin atender al cerrar.** Advertir los controles pendientes o vencidos. Queda por acordar qué ocurre con ellos.

**Resultado y comprobación.** Abrir el informe desde el expediente. Los datos de la persona y los textos de valoración, pronóstico y recomendaciones coinciden con lo que escribió la médica.

**Trazabilidad.** RF-038, RF-039 · RN-001, RN-010 · RNF-004, RNF-012 · CA-13 · actividad 05.

**Por validar.** Plantilla del informe, destinatarios, mecanismo de envío y controles sin atender al cerrar el caso. PV-002, PV-006, PV-007.

## CU-16 · Gestionar y consultar riesgos por puesto

**Objetivo.** Mantener la matriz de riesgos de cada puesto y relacionarla con el vínculo laboral de la persona.

**Actor y permisos.** Perfil autorizado para mantener y consultar la matriz. El rol responsable queda por validar.

**Inicio.** Se registra o actualiza un puesto de trabajo, o se necesita consultar los riesgos de un servidor.

| Paso | Acción del usuario autorizado | Respuesta esperada |
|---|---|---|
| 1 | Registra o selecciona un puesto de trabajo. | Verifica permisos y muestra la matriz vigente del puesto. |
| 2 | Registra peligros, factores, niveles de riesgo y medidas de control. | Señala los campos pendientes y conserva los ingresados. |
| 3 | Guarda la evaluación de riesgos. | Guarda la nueva versión con fecha y autor y conserva la versión anterior. |
| 4 | Asocia el puesto al vínculo laboral del servidor con su fecha de inicio. | Registra el vínculo sin modificar el expediente ni la cuenta de acceso. |
| 5 | Consulta la matriz de un servidor. | Presenta la matriz del puesto vinculado y permite consultar versiones anteriores. |

**Alternativas y excepciones**

- **1a. Sin permiso.** Denegar el acceso a la matriz.
- **4a. Fin del vínculo.** Registrar la fecha de fin. El expediente y su historial se conservan y el estado de la cuenta no cambia por sí mismo.
- **4b. Reingreso.** Registrar un nuevo vínculo en el mismo expediente.
- **4c. Dos vínculos simultáneos.** Registrar ambos con sus puestos. El recuento queda por acordar.

**Resultado y comprobación.** Dos servidores con un vínculo vigente cada uno. Tras la fecha de fin de uno, el recuento de activos pasa de dos a uno y ambos expedientes conservan su historial. Al actualizar la matriz de un puesto, la versión anterior sigue consultable. Un perfil sin permiso no accede a la matriz.

**Trazabilidad.** RF-040 a RF-044 · RN-009 · RNF-003 · CA-14, CA-15 · H01, H10.

**Por validar.** Metodología y niveles de riesgo, rol que mantiene la matriz, quién acredita altas y bajas, fechas efectivas, reingresos y cómputo de vínculos simultáneos. PV-005, PV-008, PV-013.

## CU-17 · Consultar y exportar reportes autorizados

**Objetivo.** Obtener estadísticas de atenciones, diagnósticos y antecedentes con el nivel de detalle que permite cada permiso.

**Actor y permisos.** Usuario con permiso estadístico. La identificación de personas y la exportación nominal requieren permisos independientes.

**Inicio.** El usuario necesita estadísticas de un período o la lista de personas con un antecedente o diagnóstico.

| Paso | Acción del usuario autorizado | Respuesta esperada |
|---|---|---|
| 1 | Elige el reporte y el período. | Verifica permisos y presenta los filtros autorizados. |
| 2 | Aplica filtros por fecha y, si los datos lo permiten, por dependencia. | Cuenta las atenciones por identificador de consulta y las personas por identificador de persona. |
| 3 | Revisa diagnósticos frecuentes y subtotales por sexo y tipo de paciente. | Presenta totales agregados sin datos identificables. |
| 4 | Solicita identificar a las personas de un criterio. | Comprueba el permiso nominal y presenta solo a las personas que cumplen el criterio. |
| 5 | Solicita exportar. | Comprueba el permiso de exportación y exporta solo los campos autorizados para el destinatario. Registra la operación. |

**Alternativas y excepciones**

- **4a. Sin permiso nominal.** Mantener solo los totales agregados.
- **5a. Sin permiso de exportación nominal.** Denegar la descarga nominal y permitir exportar los campos agregados autorizados.
- **2a. Sin datos en el período.** Informar el resultado vacío sin confundirlo con un fallo de consulta.

**Resultado y comprobación.** Con los datos de CA-16, el filtro por mes y dependencia devuelve tres atenciones y dos personas con el antecedente. El filtro A devuelve dos consultas de una persona y el filtro B una consulta de una persona. Un usuario con permiso estadístico y sin permiso nominal ve solo los totales. La médica con permiso nominal identifica a las dos personas.

**Trazabilidad.** RF-045 a RF-050 · RN-004, RN-010 · RNF-003, RNF-016 · CA-16, CA-17 · H03, H04.

**Por validar.** Prioridad de RF-048, filtros, definición de persona única, perfil estadístico y permisos de consulta nominal y exportación. PV-008, PV-011, PV-015.