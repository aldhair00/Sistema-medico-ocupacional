# Buscar, registrar y abrir un expediente

**16 de diciembre de 2026 · ERS v0.3 · Versión para validación con la médica y TIC.** La aprobación sigue pendiente según la [ERS](levantamiento-uteq.tex), sección «Aprobación del documento». Los códigos EXP del [primer flujo](requirements.md) son provisionales.

## Necesidad documentada

La médica vuelve a escribir datos personales y laborales porque los registros están dispersos. Necesita localizar a la persona y consultar sus atenciones anteriores en un expediente común. Véanse la [ERS](levantamiento-uteq.tex), «Contexto y problema», y el [resumen](requirements.md), «Problema y fuentes».

## Qué datos se necesitan y en qué momento

La tabla distingue lo mencionado en las transcripciones de F1 de lo que falta decidir. Las referencias indican el audio y las líneas del texto recibido. Las conversaciones incluyen sugerencias del equipo y fragmentos ambiguos. Ningún campo se considera obligatorio solo por aparecer en un formulario.

| Momento | Evidencia y alcance | Decisión pendiente |
|---|---|---|
| Buscar a la persona | Se menciona la búsqueda por nombre o cédula. RF-009 incluye también apellidos. Audio 1, líneas 125–129 y audio 3, líneas 91–99. | ¿Qué dato adicional puede mostrarse para distinguir homónimos antes de abrir un expediente? |
| Crear el expediente | Se mencionan cédula, nombres, apellidos, fecha de nacimiento y puesto de trabajo. Audio 1, líneas 3–21 y 127, y audio 3, líneas 3–7. RF-008 propone abrir con tipo y número de documento, nombres y apellidos. El puesto se completa al preparar la evaluación. | Confirmar estos mínimos en PV-014. ¿Cómo se procede si el documento falta o ha cambiado y quién resuelve una coincidencia dudosa? |
| Consultar antecedentes de atención | La médica quiere localizar la fecha, el motivo y el tratamiento de consultas anteriores. Audio 3, líneas 91–103. RF-011 y RF-024 a RF-026. | ¿Quién puede consultar el detalle clínico y qué información basta para identificar a la persona? |
| Completar la ficha médica ocupacional | Se mencionan datos institucionales, puesto, lateralidad y fecha de atención. Audio 1, líneas 3–27. RF-012 y RF-013. | Confirmar la versión del formulario y los campos que se reutilizan. El RUC corresponde a la institución. |

**Caso clave.** Una persona con varios años en la UTEQ llega por primera vez desde que existe el sistema. Abrir su expediente digital no determina el tipo de evaluación que necesita. La médica debe poder distinguir los dos hechos. Véanse el audio 1, líneas 27–31, el audio 2, líneas 3–11, CA-02 y el [glosario](../../GLOSSARY.md).

## Recorrido propuesto

![Alternativas al buscar, registrar y abrir el expediente](flujo-expediente.svg)

| Paso | Qué haría la médica con una sesión autorizada | Referencias |
|---|---|---|
| Buscar | Busca por cédula, nombres o apellidos. La ERS incluye expresamente los apellidos. Los campos aún deben confirmarse. | [ERS](levantamiento-uteq.tex) RF-001, RF-005, RF-009 · [Resumen](requirements.md) EXP-01 |
| Si hay homónimos | Compara solo los datos autorizados antes de elegir el expediente. | [ERS](levantamiento-uteq.tex) RF-005, CA-01 · [Resumen](requirements.md) EXP-03 |
| Si se confirma la identidad | Abre el expediente existente y consulta sus datos generales e historial según sus permisos. | [ERS](levantamiento-uteq.tex) RF-011, RN-001 · [Resumen](requirements.md) EXP-01 |
| Si falta el expediente | Confirma que es una persona sin registro, anota sus datos personales y los laborales cuando correspondan, y abre el expediente nuevo. | [ERS](levantamiento-uteq.tex) RF-008, RF-010, CA-02 · [Resumen](requirements.md) EXP-02 y F4 |
| Si el identificador ya existe al registrar | Revisa el expediente existente para evitar un duplicado. | [ERS](levantamiento-uteq.tex) RF-010, CA-01 · [Resumen](requirements.md) EXP-03 |

El recorrido termina al abrir el expediente. EXP-04 enlaza con el siguiente flujo, en el que se reutilizan datos al iniciar la consulta o la evaluación que corresponda. Véanse RF-013, RF-020, RF-022 y CA-03. La apertura por sí sola no inicia ninguno de esos procesos.

## Criterios de aceptación propuestos

Los ejemplos son ficticios. Las etiquetas A, B y C representan personas de prueba. Los identificadores de prueba no fijan un formato institucional. Estos escenarios aún no se han ejecutado.

| Caso | Acción y resultado observable | Referencias |
|---|---|---|
| Búsqueda y apertura | Buscar a A por separado con su cédula de prueba, su nombre y su apellido. A aparece en las tres búsquedas. Al abrir su expediente se ven sus datos y sus dos atenciones previas. | [ERS](levantamiento-uteq.tex) RF-009, RF-011, CA-01 · [Resumen](requirements.md) EXP-01 |
| Homónimos | A y B comparten nombre completo y tienen identificadores distintos. La médica puede diferenciarlos con datos autorizados. Al elegir B se ve su única atención y ninguna de A. | [ERS](levantamiento-uteq.tex) RF-011, CA-01 · [Resumen](requirements.md) EXP-03 |
| Primer registro | C ya trabaja en la UTEQ y no tiene expediente digital. Tras registrar sus datos personales y laborales, se puede volver a abrir un único expediente de C sin evaluación de ingreso automática. | [ERS](levantamiento-uteq.tex) RF-008, RF-010, CA-02 · [Resumen](requirements.md) EXP-02 |
| Registro repetido | Intentar registrar otra vez el identificador de A. Se ofrece revisar su expediente y sigue existiendo uno solo con las dos atenciones originales. | [ERS](levantamiento-uteq.tex) RF-010, RNF-010, CA-01 · [Resumen](requirements.md) EXP-03 |
| Acceso restringido | Una cuenta administrativa sin permiso clínico intenta abrir el historial de A. No se muestra contenido clínico. | [ERS](levantamiento-uteq.tex) RF-005, RNF-003, RN-004 · [Resumen](requirements.md) «Decisiones pendientes», punto 2 |
| Autoría | Con una cuenta autorizada, registrar a C y volver a abrir su expediente. En la auditoría se puede identificar quién realizó el registro y el acceso. | [ERS](levantamiento-uteq.tex) RF-006, RF-007, RNF-005 |
| Sin integración externa | Con las consultas externas deshabilitadas, buscar a A en los registros existentes y abrir su expediente. En un escenario independiente, registrar a C con tipo y número de documento, nombres y apellidos según RF-008. Ambas acciones se completan sin consultar un servicio externo. | [ERS](levantamiento-uteq.tex) RF-008, RF-009, PV-003 y «Funcionalidades condicionadas» |
| Búsqueda interrumpida | Se pierde la conexión antes de que termine la búsqueda de A. La médica puede distinguir el fallo de una búsqueda sin coincidencias. Al reintentar se recupera el expediente original de A. | Propuesta derivada de RF-010 y RNF-010. Pendiente de validación. |

### Dos escenarios adicionales para validar el alcance

El equipo indicó que la población comprende a toda la comunidad UTEQ. Se proponen dos casos para discutir con la médica antes de fijar los campos obligatorios o los servicios por grupo.

| Caso | Resultado propuesto | Referencias |
|---|---|---|
| Estudiante sin empleo en la UTEQ | Si le corresponde atención diaria, se puede registrar sin inventar un puesto de trabajo ni emitir una evaluación de ingreso. | [Resumen](requirements.md) F4 · RF-008 y RF-022 |
| Estudiante que también trabaja en la UTEQ | Al confirmar su identidad se recupera un solo expediente. La médica determina qué atención procede. Un segundo vínculo con la institución no genera una segunda persona. | [Resumen](requirements.md) F4 · RF-010, RF-011 y RN-001 |

## Preguntas pendientes

| A quién consultar | Qué falta acordar | Referencias |
|---|---|---|
| Médica | ¿Qué servicios recibe cada grupo de la comunidad universitaria y qué datos personales y laborales son indispensables en cada caso? | [Resumen](requirements.md) F4 y «Decisiones pendientes», puntos 1 y 2 · [ERS](levantamiento-uteq.tex) RF-008 |
| Médica y TIC | ¿Qué dato confirma la identidad? ¿Cómo proceder si falta o si los datos visibles no permiten distinguir a dos personas? | [Resumen](requirements.md) EXP-03 y «Decisiones pendientes», punto 2 · [ERS](levantamiento-uteq.tex) CA-01 |
| Médica y TIC | ¿Quién puede buscar, registrar, corregir o consultar el historial? ¿Qué datos puede ver cada perfil en los resultados? | [ERS](levantamiento-uteq.tex) PV-008, PV-011 · [Resumen](requirements.md) «Decisiones pendientes», punto 2 |
| TIC | ¿Qué consultas institucionales están disponibles y autorizadas? La ERS contempla que el flujo funcione también sin Registro Civil, SGA ni Talento Humano. | [ERS](levantamiento-uteq.tex) PV-003 y «Funcionalidades condicionadas» · [Resumen](requirements.md) «Alcance de referencia» |
| Médica y TIC | ¿Desde qué consultorios, sedes o redes se necesita acceso? ¿Hay alguna tarea que exija acceso fuera de la universidad? ¿Cómo se mantiene la atención si se pierde la conexión? | [ERS](levantamiento-uteq.tex) RNF-001, RNF-003, PV-010 y PV-011. La ERS exige cifrado en el entorno institucional. El acceso remoto queda por confirmar. |
