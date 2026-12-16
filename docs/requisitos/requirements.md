# Requisitos del sistema médico ocupacional de la UTEQ

**Estado** · Versión para validación del 16 de diciembre de 2026 · [ERS v0.3](levantamiento-uteq.tex) · [Matriz de trazabilidad](Matriz%20de%20trazabilidad.md). El equipo informó de una reunión de validación con la doctora. Falta recoger los acuerdos por requisito y confirmar el alcance aprobado.

## Problema y fuentes

La información está dispersa y la doctora vuelve a registrar los mismos datos en distintos procesos. El resultado buscado es encontrar a una persona y consultar su historial desde un expediente común que vincule evaluaciones, consultas, tratamientos, exámenes e informes.

- **F1.** Resumen de las reuniones de prácticas y transcripciones `audio 1.md`, `audio 2.md` y `audio 3.md` aportadas por el usuario. La transcripción del segundo audio termina cortada.
- **F2.** La ERS v0.1 se encuentra íntegra en el apéndice del documento maestro aportado por el usuario y sigue pendiente de aprobación. Cotejar los identificadores provisionales contra la ERS antes de incorporarlos.
- **F3.** Los archivos `modelo de certificado 1.docx` y `RECETA Y CERTIFICADO MANUAL.docx` son ejemplos aportados para el levantamiento. Su aporte y las referencias ISO del proyecto se registran en [la ERS en LaTeX](levantamiento-uteq.tex).
- **F4.** Aclaración del equipo del 12 de diciembre de 2026. La población de referencia abarca a toda la comunidad universitaria de la UTEQ. Falta precisar los servicios que recibe cada grupo y las excepciones.
- **F5.** Transcripción privada de la revisión de requisitos y de la maqueta, recibida el 12 de diciembre de 2026. El archivo y su encabezado indican 9 de diciembre de 2027. Confirmar el año antes de fechar la reunión. El texto no identifica a cada interlocutor y el final queda cortado.

## Alcance de referencia

Se contempla a estudiantes, docentes y personal administrativo y de servicios de la UTEQ. La pertenencia a la comunidad universitaria por sí sola no concede permisos de consulta clínica ni determina que corresponda una evaluación ocupacional. Para las personas sin vínculo laboral se propone permitir el registro sin puesto de trabajo, sujeto a validación de la médica.

| Área | Necesidad levantada según F1 |
|---|---|
| Historia clínica ocupacional | Reutilizar datos personales y laborales, registrar antecedentes y evaluaciones, adjuntar exámenes como archivos o fotos, consultar CIE-10 y emitir el certificado de aptitud. Puede haber receta si se indica tratamiento. |
| Atención médica diaria | Abrir una consulta desde el expediente, registrar signos vitales, enfermedad actual, diagnóstico y tratamiento, y emitir receta o certificado médico según corresponda. |
| Vigilancia y seguimiento | Programar controles y alertas, registrar evoluciones e informes, consultar riesgos por puesto y obtener estadísticas de antecedentes y diagnósticos. La doctora redacta la valoración, el pronóstico y las recomendaciones. |

La promoción de salud queda fuera de la primera versión según F1. Las integraciones con Registro Civil, SGA y Talento Humano quedan condicionadas a confirmar disponibilidad, autorización y alcance. El consentimiento se definirá según el proceso y el uso de los datos. El diseño visual definitivo seguirá la identidad de la UTEQ. La maqueta sirve para conversar sobre los flujos. La arquitectura con Django y PostgreSQL sigue como propuesta técnica.

## Primer flujo para validar · Buscar o registrar a la persona y abrir el expediente

La doctora es la usuaria principal propuesta. Está pendiente confirmar quién más puede buscar, registrar, corregir o consultar datos. RF-009 contempla buscar por cédula, nombres o apellidos. Se propone verificar la identidad antes de abrir o crear el expediente. Los identificadores EXP son provisionales y los ejemplos utilizan datos ficticios.

El [análisis del primer flujo](ficha-inicial.md) relaciona estos escenarios con la ERS y las transcripciones. El [glosario](../../GLOSSARY.md) distingue el primer registro digital, la ficha médica ocupacional inicial y la evaluación de ingreso.

| ID provisional | Requisito o propuesta | Fuente y estado | Criterio de aceptación propuesto |
|---|---|---|---|
| EXP-01 | Buscar y abrir un expediente existente. | F1 · Necesidad levantada. Campos de búsqueda y permisos por validar. | Si la persona ya está registrada, la doctora selecciona la coincidencia correcta y abre el expediente con los datos guardados. |
| EXP-02 | Registrar el expediente si la persona todavía no tiene uno. | F1 · Necesidad levantada. RF-008 y CA-05 proponen tipo y número de documento, nombres y apellidos. Validar excepciones en PV-014. | Al registrar por primera vez en el sistema a una persona con años de trabajo en la UTEQ, se abre su expediente sin generar automáticamente una evaluación de ingreso. |
| EXP-03 | Resolver coincidencias ambiguas y prevenir expedientes duplicados. | Derivado de F1 · Propuesta, pendiente de validar. | Si dos personas comparten nombre, hay información autorizada para distinguirlas. Si al registrar se detecta un identificador que ya corresponde a una persona, se ofrece revisar el expediente existente. |
| EXP-04 | Reutilizar la identificación e iniciar el proceso que corresponda desde el expediente. | F1 · Necesidad levantada. Elegibilidad y permisos por validar. | Al iniciar una consulta diaria o una evaluación ocupacional para una persona elegible, el nuevo evento queda vinculado al mismo expediente que sus atenciones anteriores y reutiliza los datos de identificación. |

## Revisión de la maqueta y los requisitos · F5

Las referencias de línea corresponden a la transcripción recibida. Se registran comentarios sobre la maqueta y propuestas para revisar la ERS v0.1. La [versión vigente](levantamiento-uteq.tex) incorpora las precisiones registradas. La aprobación del alcance y las prioridades sigue pendiente.

| Tema y líneas de F5 | Evidencia de la entrevista | Implicación para la revisión |
|---|---|---|
| Antecedentes y reportes · 7–15 | Se pide prioridad alta para localizar por antecedente a las personas afectadas, contarlas y poder identificarlas. Se mencionan estadísticas mensuales de atenciones. | Validar el cambio propuesto de media a alta en RF-048 y distinguir el recuento de personas del total de atenciones de RF-045. Confirmar por separado los permisos de consulta nominal y exportación de RF-050. |
| Evaluación previa al ingreso · 25–49 y 93–119 | Se desea recuperar datos mediante la cédula. Quien llega para la evaluación de ingreso puede aún no constar en los registros institucionales. | EXP-02 y RF-008 contemplan el alta manual. Confirmar las excepciones en PV-014. El acceso al SGA, Registro Civil o Talento Humano y la carga desde Excel siguen como opciones por evaluar en PV-003 y PV-009. |
| Salida de un servidor · 51–59 | Se necesita conocer el número exacto de servidores activos y reflejar las salidas. | RF-041 y CA-15 proponen registrar el fin del vínculo conservando el expediente. RF-004 se refiere a cuentas de acceso. Falta definir quién confirma las altas y bajas, su fecha efectiva y el tratamiento de reingresos y vínculos simultáneos. |
| Seguimiento e informes · 3–7 y 63 | Se revisan controles, alertas, reintegros y generación de informes a partir de información existente. | Mantener la distinción de F1 entre datos reutilizables y valoración redactada por la médica. Precisar cómo se revisa, guarda e imprime el informe de RF-038 y RF-039. |
| Recetas y certificados · 3 y 65–79 | Se distingue el certificado de aptitud del certificado de consulta. Se cuestiona el formato de la receta y se pide simplificarlo. | Solicitar la plantilla vigente y confirmar sus campos obligatorios antes de modificar RF-028 o dar por resuelto PV-002. |

### Casos propuestos para la próxima validación

1. **Ingreso pendiente.** Una persona acude a evaluación antes de constar en el SGA. Con la identificación acordada puede registrarse la evaluación sin sumarla al personal activo. Si después se incorpora, se reutiliza su expediente.
2. **Fin del vínculo.** Si dos personas están activas y termina el único vínculo laboral de una, el recuento posterior es uno. El personal clínico autorizado puede recuperar las atenciones previas de ambas.
3. **Consulta por antecedente.** Una persona con el antecedente buscado registra tres consultas en el mes. El recuento por antecedente devuelve una persona y el de atenciones devuelve tres. Un perfil autorizado únicamente para estadísticas agregadas no puede consultar ni exportar nombres.

## Decisiones pendientes

1. **Servicios por grupo.** Confirmar qué grupos reciben consulta diaria, evaluación ocupacional y seguimiento. Aclarar cómo se atiende a quien estudia y trabaja en la UTEQ sin duplicar su expediente.
2. **Identificación y registro.** Confirmar el dato que identifica de forma fiable a cada persona, qué ocurre si falta y cuáles son los campos mínimos. Confirmar quién crea o corrige el expediente y qué roles pueden ver contenido clínico.
3. **Evaluaciones y consultas.** Aclarar tipos y periodicidad, campos obligatorios, cierre y corrección. Mantener el certificado de aptitud asociado a la evaluación y el certificado médico asociado a la consulta.
4. **Vigilancia.** Confirmar estados del seguimiento, destinatarios de alertas e informes, catálogo de riesgos y métricas. Distinguir personas únicas, consultas, diagnósticos y antecedentes.

## Registro de avance

| Fecha | Avance | Evidencia y pendiente |
|---|---|---|
| 2026-12-08 | Se retomó el levantamiento y se documentó el primer flujo para validar. | F1 y escenarios EXP-01 a EXP-04. Pendientes la confirmación de población, el cotejo con la ERS y la validación con la doctora. |
| 2026-12-12 | Se cotejaron EXP-01 a EXP-04 con la ERS y las transcripciones. Se separó la apertura del expediente de la evaluación de ingreso. | [Primer flujo](ficha-inicial.md) y [glosario](../../GLOSSARY.md). Pendientes los acuerdos sobre población, identificación, campos mínimos, perfiles y lugares de acceso. |
| 2026-12-12 | Se contrastó F5 con el primer flujo y la ERS v0.1. | Pendientes la fecha de la entrevista, las reglas de vigencia laboral, la prioridad de RF-048 y las plantillas definitivas. |
| 2026-12-16 | Se consolidó la ERS v0.2 con 18 escenarios y se trazaron 50 RF, 16 RNF y 10 RN. | [Matriz de trazabilidad](Matriz%20de%20trazabilidad.md). Pendientes la revisión del equipo y la validación de PV-001 a PV-015 con los responsables. |
| 2026-12-16 | ERS v0.3. Se separaron cuenta y vínculo laboral, se precisó el origen de los documentos y se corrigió el ejemplo estadístico. CA-06 incluye la emisión de aptitud de la periódica. | [Seguimiento de H01 a H10](Revisión%20y%20cierre%20de%20la%20fase%201.md). Pendientes la decisión del equipo, el contraste de modelos y los acuerdos institucionales. |
| 2026-12-16 | Fase 2. Se documentaron CU-01 a CU-05 y la secuencia 06 según la ERS v0.3. | Pendientes la revisión cruzada, la validación con la médica y la decisión sobre la receta de evaluación en PV-012. |

Este registro respalda la evidencia de prácticas. Las horas se incorporarán a partir del tiempo efectivamente registrado.

## Diagramas de trabajo del 12 de diciembre de 2026

- [Flujo de búsqueda y apertura](flujo-expediente.svg). Revisa con la médica qué hacer ante homónimos, registros duplicados e interrupciones de la conexión.
- [Mapa de módulos](../arquitectura/mapa-modulos.svg). Agrupa las responsabilidades propuestas en RF-001 a RF-050. Quedan pendientes la revisión del equipo y las decisiones de arquitectura.

## Fichas de casos de uso

- [CU-01 a CU-05 · Historia clínica ocupacional](Casos%20de%20uso%20de%20historia%20clínica%20ocupacional.md). Incluyen búsqueda, registro manual, evaluación, consulta de antecedentes ocupacionales y emisión de aptitud.
- [06 · Secuencia de evaluación ocupacional y certificado de aptitud](06%20Secuencia%20de%20evaluación%20ocupacional%20y%20certificado%20de%20aptitud.svg) · [Fuente PlantUML](06%20Secuencia%20de%20evaluación%20ocupacional%20y%20certificado%20de%20aptitud.puml). Recorrido de la periódica con historial opcional, cierre y emisión.
- CU-12 a CU-17 pendientes de integrar para vigilancia, riesgos y reportes.
- Fichas CU-06 a CU-11 pendientes de incorporar al repositorio. La [matriz](Matriz%20de%20trazabilidad.md) recoge la atención diaria, el historial, la emisión de documentos, el inicio y cierre de sesión y la administración de cuentas y roles.
