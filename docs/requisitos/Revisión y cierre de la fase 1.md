# Revisión y cierre de la fase 1

**Sistema Web de Gestión Médica Ocupacional · UTEQ**
**16 de diciembre de 2026 · ERS v0.3 para validación · Cierre pendiente de decisión del equipo**

## Seguimiento de las correcciones de la versión 0.3

La [ERS vigente](levantamiento-uteq.tex) y la [matriz](Matriz%20de%20trazabilidad.md) incorporan los ajustes documentales. Los hallazgos de la sección 2 describen la versión 0.2 y se conservan como antecedente.

| Referencia | Avance documental | Próxima decisión |
|---|---|---|
| H01 | Se separaron los criterios de cuenta y de vínculo laboral. | Acordar responsables de altas y bajas en PV-013. |
| H02 | RF-031, RN-005 y CA-11 exigen un único evento por receta. | Revisar CU-03 y CU-08 con Herrera. El diagrama 11 sigue pendiente de ajuste según PV-012. |
| H03 | CA-16 diferencia personas y consultas con el ejemplo de la sección 3. | Validar indicadores en PV-015. |
| H04 | CA-17 expresa un permiso sin presuponer un rol estadístico independiente. | Acordar roles y campos en PV-007, PV-008 y PV-011. |
| H05 | CA-06 cubre la emisión de aptitud. El diagrama 03 identifica la reanudación como propuesta. | Validar guardado parcial, cierre y plantilla en PV-001 y PV-002. |
| H06 | Se alineó la ficha con RF-008 y se delimitó CA-18. | Confirmar excepciones de identidad en PV-014. |
| H07 | PV-006 recoge las preguntas sobre vencimiento, reprogramación y alertas. | Acordar reglas antes de completar CA-12. |
| H08 | Se distinguen evaluación, seguimiento e informe. | Recorrer reintegro y retiro con la médica en PV-001 y PV-002. |
| H09 | PV-011 incorpora versiones y documentos emitidos. | Acordar quién corrige y el procedimiento autorizado. |
| H10 | Se distinguen puesto, vínculo y control en la ERS. | Integrar el modelo compartido cuando se acuerden vigencia y simultaneidad en PV-013. |

### Alcance de la revisión original

El levantamiento permite preparar la validación por módulos. Se recomienda que el equipo acepte esta versión como base de trabajo una vez que revise los hallazgos y registre cómo tratará cada uno. La tutora laboral y los responsables institucionales aún deben validar el alcance de la primera entrega.

## 1. Alcance y evidencia

Se revisó la versión [a58622c](https://github.com/aldhair00/Sistema-medico-ocupacional/commit/a58622cfc26664948cc13da49df1aff8ec6abc2b) siguiendo la separación entre levantamiento y validación de la [hoja de ruta](../../README.md).

| Entregable | Resultado de la revisión |
|---|---|
| [ERS en LaTeX](levantamiento-uteq.tex) | Se revisaron introducción, alcance, actores, requisitos, reglas, datos, restricciones, MVP, aceptación, aprobación y apéndices. Hay 40 RF de prioridad alta y 10 de prioridad media. Las prioridades son propuestas. |
| [Matriz de trazabilidad](Matriz%20de%20trazabilidad.md) | Una fila por cada uno de los 50 RF, 16 RNF y 10 RN. Coinciden las referencias entre los 50 RF y los 18 escenarios en ambos sentidos. Hay 17 casos de uso identificados y 15 decisiones abiertas. |
| [Registro de levantamiento](requirements.md) y [primer flujo](ficha-inicial.md) | Se distinguieron las síntesis de entrevistas, los modelos aportados y las propuestas del equipo. La fecha de la entrevista F5 sigue sin confirmar. |
| [Glosario](../../GLOSSARY.md) y modelos de apoyo | Se contrastaron la apertura, la evaluación periódica, la consulta y el origen de los documentos. Los diagramas se utilizaron como material de revisión. Las 17 fichas detalladas siguen pendientes de integración. |

**Límites de la revisión.** Se usaron los registros versionados de las fuentes. Las transcripciones privadas y los modelos originales no se cotejaron de nuevo. Se comprobó la estructura del fuente LaTeX y sus referencias locales. Falta compilar y revisar visualmente el PDF. Los escenarios describen comportamientos esperados y siguen sin ejecutarse. Las referencias ISO de la ERS orientan la revisión de trazabilidad, calidad y seguridad. Queda fuera de esta revisión certificar conformidad.

## 2. Hallazgos originales de la ERS v0.2

Los identificadores H sirven para registrar el acuerdo del equipo. Los avances posteriores se registran al inicio del documento. Antes del cierre interno, conviene decidir qué se corrige primero y qué se lleva a validación con un responsable.

| ID | Evidencia y riesgo | Acción propuesta y responsable |
|---|---|---|
| H01 | El criterio general «desactivación de un empleado» mezcla cuenta de usuario y vínculo laboral. RF-004 y CA-08 tratan la cuenta. RF-041 y CA-15 tratan la vigencia laboral. | Herrera y Zambrano separan ambos criterios. Comprobar que desactivar una cuenta conserva la autoría y que finalizar un vínculo conserva expediente y cuenta. Validar la autoridad sobre las bajas en PV-013. |
| H02 | RF-028, RF-031, RN-005 y CA-11 permiten una receta desde la evaluación. El [diagrama 11](../arquitectura/modelo-datos/11%20Diagrama%20de%20clases%20UML.puml) obliga a asociar cada receta con una atención diaria. | Calderón y Herrera describen la variante en CU-03 y la distinguen de CU-08. Cada receta debe identificar un solo evento de origen. Confirmar inclusión en PV-012 antes de ajustar el modelo. |
| H03 | CA-16 cuenta identificadores distintos de consultas al filtrar por diagnóstico. RF-048 pide personas distintas. Con dos consultas de una persona el resultado puede duplicarse. | Zambrano propone el ejemplo de la sección 3 y valida la unidad de recuento de cada indicador en PV-015. |
| H04 | CA-17 presupone un perfil estadístico que la sección de actores aún no define. RF-005, RF-048, RF-050 y RN-010 distinguen acceso clínico, agregación y exportación. | Herrera y Zambrano preparan una tabla por rol, operación, destinatario y campos visibles. Validar si ese perfil existe o si corresponde a un permiso de otro rol en PV-007, PV-008 y PV-011. |
| H05 | El [diagrama 03](Diagrama%20de%20actividades%20de%20evaluación%20periódica.svg) cita v0.1 e incluye guardar y reanudar una evaluación incompleta. RF-013 y CA-06 cubren precarga e historial, sin especificar la reanudación. CA-09 prueba el cierre de una inicial. | Calderón consulta si se requiere guardado parcial, quién lo retoma y qué impide cerrar. Extender el recorrido periódico hasta la emisión de aptitud y validar el formato en PV-001 y PV-002. |
| H06 | RF-008 propone cuatro datos de apertura. La ficha inicial conserva la pregunta sobre mínimos. RF-010 y CA-01 no resuelven documento ausente, cambio de documento o identidad dudosa. | Calderón conserva el alta manual como propuesta y separa excepciones. Acordar en PV-014 cómo distinguir homónimos y quién resuelve discrepancias. Un fallo de búsqueda debe distinguirse de cero coincidencias. |
| H07 | RF-035 y CA-12 cubren controles futuros y vencidos. Falta decidir qué ocurre hoy, cómo se reprograma y cuándo deja de aparecer una alerta. | Zambrano prepara ejemplos con una fecha de referencia fija y conserva la fecha anterior en la propuesta de reprogramación. Consultar canal y destinatario en PV-006. |
| H08 | RF-020 deja abiertos los tipos de evaluación. RF-037 incluye reintegro dentro del seguimiento. Existe riesgo de registrar dos veces el mismo evento. | Calderón y Zambrano distinguen evaluación, seguimiento e informe. Pedir un ejemplo de reintegro y otro de retiro, con sus formularios y vínculos, en PV-001 y PV-002. |
| H09 | CA-08 requiere corregir y recuperar versiones. RN-009 y RNF-014 exigen trazabilidad, pero RF-007 describe auditoría sin definir quién corrige un evento cerrado. | Herrera coordina con los tres módulos la revisión de autor, motivo, fecha, versión anterior y documentos emitidos. Consultar el procedimiento en PV-011. |
| H10 | La tabla de datos principales agrupa información laboral y seguimiento. RF-034 y RF-041 requieren distinguir control programado, puesto y vínculo con vigencia. | Zambrano aporta ejemplos de reingreso y dos vínculos simultáneos. Calderón integra los términos al modelo conceptual tras acordar su significado. Confirmar el recuento de servidores en PV-013. |

## 3. Ejemplo para revisar CA-16 y CA-17

Usar dos personas ficticias de una dependencia con el mismo antecedente. La primera tiene dos consultas del mes con diagnóstico A y la segunda una consulta con B. Añadir una consulta de la segunda persona con A fuera del mes.

| Filtro del mes | Consultas esperadas | Personas distintas esperadas |
|---|---:|---:|
| Todos los diagnósticos | 3 | 2 |
| Diagnóstico A | 2 | 1 |
| Diagnóstico B | 1 | 1 |

El antecedente compartido corresponde a dos personas. Para comprobar el filtro de dependencia, agregar una consulta de otra dependencia y repetir el recuento con la primera seleccionada. Revisar por separado la consulta nominal y la exportación. La autorización para una operación no determina la otra.

## 4. Fuentes, calidad y alcance que pasan a validación

**Trazabilidad de origen.** Doce requisitos funcionales figuran con «Solo F2». El documento maestro acredita su procedencia. Falta corroborar su detalle con el responsable correspondiente.

| Grupo | Pregunta para validación |
|---|---|
| RF-001 a RF-007 | ¿Quién crea cuentas, asigna permisos, revisa accesos y conserva la autoría? |
| RF-027 | ¿Qué catálogo de medicamentos se usa y quién lo mantiene? |
| RF-042 y RF-044 | ¿Cómo se evalúa un riesgo y cómo se recuperan las versiones previas? |
| RF-047 y RF-050 | ¿Qué agrupaciones y campos necesita cada destinatario y qué puede exportar? |

**Calidad.** Se revisaron las 16 filas de la matriz. Se proponen las siguientes precisiones antes de aceptar los criterios de calidad.

| Requisitos | Evidencia por acordar |
|---|---|
| RNF-001 a RNF-006 y RNF-014 | Perfiles y denegaciones verificables, protección de conexiones y credenciales, trazabilidad de correcciones, acceso a adjuntos y conservación de autoría. |
| RNF-007, RNF-008, RNF-013 y RNF-015 | Responsabilidad de cada módulo, ejemplo de cambio acotado, configuración por entorno y recorridos reproducibles. La tecnología continúa como propuesta. |
| RNF-009, RNF-011 y RNF-016 | Acordar con TIC tiempo máximo de recuperación, pérdida admisible, navegadores y versiones, volumen, concurrencia y tiempo de respuesta por operación. El percentil 95 de la matriz sigue propuesto. |
| RNF-010 y RNF-012 | Revisar mensajes de corrección con la médica y comparar los documentos con plantillas institucionales vigentes. |

**Alcance.** Separar en PV-012 la prioridad de cada requisito de su inclusión en la primera entrega. Resolver expresamente la periódica, la receta ocupacional y la búsqueda por antecedentes. Mantener las integraciones externas condicionadas. Una eventual carga selectiva para piloto en PV-009 requiere decisión propia y conserva la exclusión de la migración masiva.

## 5. Registro de cierre interno

| Paso | Evidencia esperada | Estado |
|---|---|---|
| Verificar inventario y referencias | ERS v0.3 y matriz de la versión revisada | Comprobado |
| Revisar el PDF | Portada, índice, tablas sin recortes, escenarios y aprobación legibles | Pendiente |
| Revisar hallazgos por módulo | Acuerdo por H01 a H10 con responsable, corrección o traslado a validación | Pendiente |
| Acordar versión de trabajo | Fecha, versión y decisión conjunta de los tres integrantes | Pendiente |

| Integrante | Área de revisión | Fecha y observaciones |
|---|---|---|
| Joseph Calderón | Expediente y evaluación ocupacional | Pendiente |
| Humberto Herrera | Atención diaria, cuentas y permisos | Pendiente |
| Leonel Zambrano | Seguimiento, riesgos y reportes | Pendiente |

Para cada acuerdo, registrar la referencia, la decisión, el motivo, el responsable, la fecha y el enlace a la evidencia autorizada. Si cambia un requisito, actualizar la ERS y la matriz juntas y volver a comprobar las referencias afectadas.

**Decisión del equipo** · Pendiente. Registrar aquí si se acepta la versión para validación o se devuelve para ajustes, indicando la revisión de Git y la fecha real. Actualizar la hoja de ruta una vez tomada la decisión.

**Paso a la fase 2** · Llevar PV-001 a PV-015 al [registro del levantamiento](requirements.md) con sus acuerdos por requisito. La aprobación institucional y la autorización para implementar se registran por separado.
