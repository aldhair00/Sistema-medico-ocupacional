# Historia clínica ocupacional · Fichas CU-01 a CU-05

**UTEQ · Fase 2 · ERS v0.3 · Versión para validación · 16 de diciembre de 2026**

Joseph Calderón coordina la revisión del módulo. Se propone que Humberto Herrera realice la revisión cruzada. La decisión sobre el alcance de la primera entrega sigue pendiente en PV-012.

[ERS](levantamiento-uteq.tex) · [Matriz de trazabilidad](Matriz%20de%20trazabilidad.md) · [Casos de uso generales](Diagrama%20general%20de%20casos%20de%20uso.svg) · [Secuencia 06](06%20Secuencia%20de%20evaluación%20ocupacional%20y%20certificado%20de%20aptitud.svg)

## Recorrido para la reunión

Con una persona ficticia, buscar primero su expediente. Si falta, abrirlo manualmente. Para la periódica, partir de un expediente que ya contenga una inicial. Comparar ambas evaluaciones y comprobar qué conclusión se usa en el certificado. Las condiciones de error y los ejemplos son propuestas para revisar con la médica. Las verificaciones están pendientes de ejecución.

En los cinco casos se requiere una sesión individual vigente. El permiso para una operación se comprueba antes de exponer datos o registrar cambios. Se identifica al profesional y se dejan los registros de acceso y cambios que correspondan. Aplican RF-001, RF-005, RF-006, RF-007, RN-004, RN-009, RNF-003, RNF-005 y RNF-014. Los perfiles, datos visibles y reglas de rectificación se validarán en PV-008 y PV-011. No se presupone acceso clínico para quien administra cuentas.

## CU-01 · Buscar y abrir expediente

**Objetivo.** Localizar a la persona correcta y acceder a su expediente único.

**Actor y permisos.** Médica ocupacional con autorización de búsqueda. La consulta clínica requiere permiso propio.

**Inicio.** La médica necesita atender a una persona y dispone de cédula, nombres o apellidos.

| Paso | Acción de la médica | Respuesta esperada |
|---|---|---|
| 1 | Introduce uno de los criterios y busca. | Verifica el acceso y consulta los registros disponibles. |
| 2 | Contrasta los datos de identificación permitidos. | Presenta las coincidencias con los datos autorizados para distinguirlas. |
| 3 | Selecciona a la persona cuya identidad confirmó. | Comprueba el permiso clínico sobre el expediente seleccionado. |
| 4 | Solicita abrir el expediente. | Muestra identificación e historial autorizado y registra el acceso. |

**Alternativas y excepciones**

- **1a. Búsqueda interrumpida.** Informar que la búsqueda quedó incompleta y permitir repetir el paso 1. El fallo no habilita un alta.
- **2a. Sin coincidencias.** Una vez confirmada la ausencia, pasar a CU-02 si la médica puede registrar personas.
- **2b. Homónimos.** Pedir un dato autorizado para distinguirlos. Si persiste la duda, detener la apertura y derivar la revisión de identidad según PV-014.
- **3a. Acceso denegado.** Terminar sin mostrar el historial ni los documentos.

**Resultado y comprobación.** La búsqueda de dos homónimos permite abrir únicamente el expediente que coincide con el documento confirmado. No se crea un segundo expediente.

**Trazabilidad.** RF-009, RF-010, RF-011 · RN-001 · RNF-010 · CA-01, CA-05, CA-07 · [Actividad 02](flujo-expediente.svg) y secuencia 06.

**Por validar.** ¿Qué datos se pueden mostrar para distinguir homónimos y quién resuelve la identidad dudosa? PV-008, PV-014.

## CU-02 · Abrir expediente manualmente

**Objetivo.** Crear el primer expediente digital de una persona aunque todavía no aparezca en sistemas externos.

**Actor y permisos.** Médica ocupacional con permiso de registro.

**Inicio.** CU-01 terminó sin coincidencias verificadas y se dispone del documento de identificación para el flujo ordinario.

| Paso | Acción de la médica | Respuesta esperada |
|---|---|---|
| 1 | Selecciona el alta manual. | Solicita tipo y número de documento, nombres y apellidos. |
| 2 | Transcribe los datos del documento presentado. | Señala campos pendientes y comprueba si el identificador ya existe. |
| 3 | Revisa la identidad y confirma el alta. | Vuelve a comprobar la unicidad al guardar y registra persona, expediente, fecha y responsable. |
| 4 | Solicita continuar con la atención. | Recupera el expediente mediante CU-01. El motivo de evaluación se selecciona por separado. |

**Alternativas y excepciones**

- **1a. Sin SGA o servicio externo.** Continuar manualmente. Los datos laborales podrán completarse al preparar la evaluación.
- **2a. Dato obligatorio omitido.** Indicar el campo y conservar los restantes para volver al paso 2. Ante documento ausente o sustituido, queda por acordar el procedimiento excepcional.
- **2b o 3a. Identificador existente.** Suspender el alta y volver a CU-01 para contrastar el expediente existente. Evitar fusionar personas automáticamente.
- **3b. Guardado sin confirmar.** Volver a buscar antes de repetir el alta para evitar duplicados.

**Resultado y comprobación.** Registrar a una persona que lleva años trabajando en la UTEQ con las integraciones externas deshabilitadas. Repetir la búsqueda y el intento de alta. Debe existir un expediente y ninguna evaluación de ingreso creada automáticamente.

**Trazabilidad.** RF-008, RF-010, RF-012, RF-020 · RN-001 · RNF-010 · CA-01, CA-02, CA-05, CA-18 · [Ficha inicial](ficha-inicial.md) y [actividad 02](flujo-expediente.svg).

**Por validar.** Confirmar los cuatro datos mínimos, el documento alternativo y el procedimiento frente a antecedentes históricos. PV-003, PV-009, PV-014.

## CU-03 · Registrar evaluación ocupacional

**Objetivo.** Documentar la valoración del evento actual conservando las evaluaciones anteriores.

**Actor y permisos.** Médica ocupacional autorizada para registrar y cerrar la evaluación. La lectura de antecedentes, los adjuntos y la emisión de documentos requieren los permisos correspondientes.

**Inicio.** Expediente abierto mediante CU-01. La médica identifica el motivo de la evaluación. El recorrido principal corresponde a una periódica con evaluación previa.

| Paso | Acción de la médica | Respuesta esperada |
|---|---|---|
| 1 | Elige la evaluación periódica. | Comprueba permisos y precarga en el FEMO la identificación y los datos laborales disponibles. |
| 2 | Confirma el puesto evaluado y revisa los datos. | Mantiene separados los eventos y deja vacíos los hallazgos, diagnóstico y aptitud actuales. |
| 3 | Si lo necesita, consulta la anterior mediante CU-04. | Muestra el historial en solo lectura y conserva el formulario en curso. |
| 4 | Registra antecedentes, signos vitales, examen físico, hallazgos y exámenes aplicables. | Vincula los archivos o fotografías al evento actual y restringe su acceso. |
| 5 | Selecciona el diagnóstico CIE-10 y registra su conclusión, aptitud y recomendaciones. | Presenta los datos actuales para revisión profesional. |
| 6 | Revisa la evaluación y solicita el cierre. | Comprueba permiso y datos aplicables. Guarda el evento con fecha, profesional y conclusión y registra la operación. |
| 7 | Comprueba la confirmación del cierre. | Identifica la evaluación cerrada y permite solicitar CU-05. |

**Alternativas y excepciones**

- **1a. Evaluación inicial.** Abrir el formulario correspondiente, completar los datos necesarios y continuar en el paso 4. El primer registro digital por sí solo no determina una evaluación de ingreso.
- **2a. Datos laborales incompletos o varios vínculos.** Solicitar la identificación del puesto que se evalúa. Consultar con la médica qué condiciones impiden cerrar y cómo tratar el ingreso previo al alta laboral.
- **3a. Sin evaluación previa disponible.** Volver de CU-04 sin copiar datos. Confirmar en PV-001 cuándo procede continuar como periódica.
- **4a. Adjunto rechazado.** Indicar el fallo, permitir corregirlo y verificar que el archivo no se presente como guardado.
- **6a. Receta ocupacional opcional.** Si existe tratamiento indicado y la médica solicita la receta, comprobar el permiso y el evento registrado. Vincular la receta a esa evaluación, persona y profesional. Sin indicación, continuar sin receta. La inclusión de esta variante en el MVP y el momento de emisión quedan por validar con la tutora.
- **6b. Faltan datos.** Indicar qué completar, volver al paso correspondiente y repetir la solicitud. La emisión de aptitud permanece bloqueada. La posibilidad de guardar parcialmente y reanudar está pendiente en PV-001.
- **6c. Permiso insuficiente o cierre sin confirmar.** Detener la emisión. Si se desconoce el resultado del guardado, comprobar el estado del evento antes de repetir la operación.

**Resultado y comprobación.** Comparar una inicial con una periódica del mismo expediente. La segunda conserva su propia valoración. La primera queda intacta. Una receta de la periódica, si se autoriza, deja sin cambios el número de consultas diarias.

**Trazabilidad.** RF-012 a RF-017, RF-020, RF-021, RF-028, RF-031 · RN-001, RN-005, RN-007, RN-008 · RNF-004, RNF-010, RNF-012 · CA-02, CA-03, CA-04, CA-06, CA-08, CA-09, CA-11 · [Actividad 03](Diagrama%20de%20actividades%20de%20evaluación%20periódica.svg) y secuencia 06.

**Por validar.** Precisar formatos, cierre, catálogos, reintegro, retiro, elegibilidad y vigencia del vínculo. PV-001, PV-002, PV-004, PV-012, PV-013, PV-014.

## CU-04 · Consultar evaluaciones anteriores

**Objetivo.** Revisar un evento anterior sin alterar el historial ni incorporar automáticamente sus conclusiones a otra evaluación.

**Actor y permisos.** Médica con permiso de lectura clínica sobre el expediente y los documentos que consulte.

**Inicio.** Desde CU-01 o desde el paso 3 de CU-03, la médica solicita revisar el historial ocupacional.

| Paso | Acción de la médica | Respuesta esperada |
|---|---|---|
| 1 | Abre el historial de evaluaciones. | Verifica permisos y presenta los eventos autorizados del expediente con fecha y tipo. |
| 2 | Selecciona una evaluación anterior. | Comprueba que pertenece al expediente y registra la consulta. |
| 3 | Revisa la valoración y, si corresponde, los exámenes. | Presenta la evaluación en solo lectura y verifica por separado el acceso a cada adjunto. |
| 4 | Regresa al expediente o al FEMO abierto. | Conserva los datos actuales y la evaluación consultada sin cambios. |

**Alternativas y excepciones**

- **1a. Historial vacío.** Informar que aún no constan evaluaciones y volver al origen.
- **2a. Evento ajeno o permiso denegado.** Impedir la lectura sin mostrar datos de otra persona.
- **3a. Adjunto restringido o no disponible.** Impedir la descarga y permitir regresar a la información autorizada.

**Resultado y comprobación.** Abrir una inicial desde una periódica en curso y regresar. Comprobar que el diagnóstico anterior sigue solo en la inicial y que los datos ya introducidos en la periódica permanecen.

**Trazabilidad.** RF-019, RF-013, RF-016 · RN-001, RN-004 · RNF-003, RNF-004 · CA-04, CA-06 · actividad 03 y secuencia 06.

**Por validar.** ¿Qué evaluaciones históricas y adjuntos estarán disponibles según el perfil? PV-001, PV-009, PV-011.

## CU-05 · Emitir certificado de aptitud ocupacional

**Objetivo.** Emitir un certificado de aptitud que reproduzca la conclusión de una única evaluación cerrada.

**Actor y permisos.** Médica con autorización de emisión para el expediente seleccionado.

**Inicio.** La médica selecciona la evaluación correspondiente y solicita su certificado tras el cierre de CU-03.

| Paso | Acción de la médica | Respuesta esperada |
|---|---|---|
| 1 | Solicita el certificado de aptitud. | Verifica sesión, permiso de emisión y correspondencia del evento con el expediente. |
| 2 | Confirma la evaluación que origina el documento. | Recupera el estado de cierre, la conclusión de ese evento, la persona y el profesional. |
| 3 | Solicita generar el documento con los datos revisados. | Comprueba el formato aplicable, genera el certificado, lo vincula solo a esa evaluación y registra la emisión. |
| 4 | Consulta el resultado. | Presenta el certificado cuando se confirma su vinculación y permite localizarlo desde el evento. |

**Alternativas y excepciones**

- **1a. Permiso denegado.** Finalizar sin entregar información clínica.
- **2a. Evaluación abierta o cierre incierto.** Bloquear la emisión y volver a CU-03 para revisar el estado. No sustituir la evaluación seleccionada por la última cerrada.
- **3a. Faltan datos o plantilla validada.** Informar el impedimento y conservar la evaluación.
- **3b. Generación o vinculación sin confirmar.** Mantener el cierre y comprobar si existe un documento asociado antes de reintentar. La reemisión y rectificación requieren una regla acordada.

**Resultado y comprobación.** Con una inicial y una periódica de conclusiones distintas, intentar emitir antes y después de cerrar la periódica. Solo después del cierre se obtiene su certificado de aptitud. Se verifica que identifica a la persona y al profesional y que la inicial y los certificados de consulta permanecen intactos.

**Trazabilidad.** RF-018, RF-021, RF-031 · RN-005, RN-008, RN-009 · RNF-004, RNF-012, RNF-014 · CA-03, CA-06, CA-09 · actividad 03 y secuencia 06.

**Por validar.** Confirmar plantilla vigente, datos obligatorios, responsable y reglas de reemisión o corrección. PV-002, PV-008, PV-011.
