# Matriz de trazabilidad · ERS v0.3

**16 de diciembre de 2026 · Versión para validación con el Departamento Médico**

La [ERS](levantamiento-uteq.tex) contiene la redacción de referencia de los 50 requisitos funcionales, 16 requisitos de calidad y 10 reglas de negocio. Esta matriz permite partir de una necesidad, localizar el proceso afectado y revisar el resultado esperado. Todas las verificaciones están propuestas y pendientes de ejecución.

## Cómo leer la matriz

- Cada fila hereda **F2**, el requisito o regla del documento maestro v0.1. La columna de evidencia añade apoyos recogidos en el [registro del levantamiento](requirements.md). «Solo F2» indica que falta corroboración independiente.
- **F1** reúne las entrevistas iniciales, **F3** los modelos de documentos, **F4** la aclaración de población y **F5** la revisión parcial de la maqueta. Los números tras F5 indican líneas de la transcripción privada. La fecha de esa reunión sigue abierta.
- **D1** identifica la propuesta de registro manual y precarga de la periódica. Las precisiones derivadas requieren revisión. Las fuentes respaldan la necesidad general y pueden dejar abiertos detalles de la solución.
- **CU** identifica un proceso propuesto. **CA** remite a los escenarios del apéndice de la ERS. **PV** identifica una decisión abierta. PV-012 se aplica a toda la selección del MVP. La prioridad y la inclusión en la primera entrega se deciden por separado.

## Procesos de referencia

| Área | Casos de uso propuestos | Modelo de apoyo |
|---|---|---|
| Expediente | CU-01 buscar y abrir · CU-02 registrar manualmente | [Flujo de apertura](flujo-expediente.svg) |
| Evaluación ocupacional | CU-03 registrar evaluación · CU-04 consultar anteriores · CU-05 emitir aptitud | [Actividad de evaluación periódica](Diagrama%20de%20actividades%20de%20evaluación%20periódica.svg) |
| Atención diaria | CU-06 registrar consulta · CU-07 consultar historial · CU-08 emitir receta de consulta · CU-09 emitir certificado médico | [Actividad](04%20Actividades%20de%20atención%20médica%20diaria.svg) y [secuencia](07%20Secuencia%20de%20consulta%20y%20emisión%20de%20documentos.svg) |
| Acceso | CU-10 iniciar y cerrar sesión · CU-11 administrar cuentas y roles | [Casos de uso generales](Diagrama%20general%20de%20casos%20de%20uso.svg) |
| Seguimiento | CU-12 abrir caso · CU-13 programar controles y revisar alertas · CU-14 registrar evolución · CU-15 generar informe | [Mapa de módulos](../arquitectura/mapa-modulos.svg) |
| Riesgos y reportes | CU-16 gestionar y consultar riesgos · CU-17 consultar y exportar reportes | [Mapa de módulos](../arquitectura/mapa-modulos.svg) |

Los modelos apoyan la validación. Cada integrante revisa las vistas de su módulo. La receta desde la evaluación se propone como variante de CU-03. La gestión de vigencia laboral asociada a CU-16 requiere delimitar responsabilidades en PV-013. Se integran las [fichas CU-01 a CU-05](Casos%20de%20uso%20de%20historia%20clínica%20ocupacional.md) y la [secuencia 06](06%20Secuencia%20de%20evaluación%20ocupacional%20y%20certificado%20de%20aptitud.svg). La secuencia comienza con la selección del expediente existente. Si falta, se aplica CU-02 antes de iniciar la evaluación. Queda pendiente integrar CU-06 a CU-17.

## Requisitos funcionales


### Acceso y auditoría

| ID | Necesidad | Evidencia | Proceso | Escenario | Decisión |
|---|---|---|---|---|---|
| RF-001 | Sesión individual | Solo F2 | CU-10 | CA-07 | PV-008 |
| RF-002 | Cierre seguro | Solo F2 | CU-10 | CA-07 | PV-008 |
| RF-003 | Cuentas y roles | Solo F2 | CU-11 | CA-07 | PV-008 |
| RF-004 | Desactivación e historial | Solo F2 | CU-11 | CA-07, CA-08 | PV-008 |
| RF-005 | Permisos por operación | Solo F2 | CU-11, CU-17 | CA-07, CA-17 | PV-008, PV-011 |
| RF-006 | Autor de la operación | Solo F2 | CU-03, CU-06, CU-14 | CA-08 | PV-011 |
| RF-007 | Auditoría de accesos y cambios | Solo F2 | CU-01, CU-11 | CA-08 | PV-011 |

### Expediente y evaluación ocupacional

| ID | Necesidad | Evidencia | Proceso | Escenario | Decisión |
|---|---|---|---|---|---|
| RF-008 | Alta manual mínima | F1, F4, F5 25–49 y 93–119, D1 | CU-02 | CA-01, CA-02, CA-05, CA-18 | PV-003, PV-009, PV-014 |
| RF-009 | Búsqueda por identidad | F1, F5 25–49 | CU-01 | CA-01, CA-05 | PV-014 |
| RF-010 | Prevención de duplicados | D1 | CU-01, CU-02 | CA-01, CA-05, CA-18 | PV-014 |
| RF-011 | Expediente e historial | F1 | CU-01 | CA-01, CA-05 | PV-008, PV-011 |
| RF-012 | Ficha inicial | F1 | CU-03 | CA-02, CA-09 | PV-002, PV-014 |
| RF-013 | Precarga y revisión del FEMO | F1, D1 | CU-03 | CA-03, CA-06, CA-09 | PV-001, PV-002 |
| RF-014 | Antecedentes | F1 | CU-03 | CA-09 | PV-002 |
| RF-015 | Signos y examen físico | F1 | CU-03 | CA-09 | PV-002 |
| RF-016 | Adjuntos de exámenes | F1 | CU-03 | CA-04, CA-09 | PV-011 |
| RF-017 | Diagnóstico ocupacional CIE-10 | F1 | CU-03 | CA-09 | PV-004 |
| RF-018 | Aptitud ocupacional | F1, F5 65–79 | CU-05 | CA-03, CA-06, CA-09 | PV-002 |
| RF-019 | Evaluaciones anteriores | F1, D1 | CU-04 | CA-06 | PV-001 |
| RF-020 | Tipo de evaluación | F1 | CU-03 | CA-02, CA-06, CA-09 | PV-001, PV-002 |
| RF-021 | Profesional responsable | F3 | CU-03, CU-06 | CA-08, CA-09 | PV-008 |

### Atención diaria

| ID | Necesidad | Evidencia | Proceso | Escenario | Decisión |
|---|---|---|---|---|---|
| RF-022 | Consulta en expediente | F1, F4 | CU-06 | CA-10 | PV-014 |
| RF-023 | Signos en consulta | F1 | CU-06 | CA-10 | PV-014 |
| RF-024 | Motivo, enfermedad y evolución | F1 | CU-06 | CA-10 | PV-014 |
| RF-025 | CIE-10 en consulta | F1 | CU-06 | CA-10 | PV-004 |
| RF-026 | Tratamiento y recomendaciones | F1 | CU-06 | CA-10 | PV-004 |
| RF-027 | Catálogo de medicamentos | Solo F2 | CU-06 | CA-10 | PV-004 |
| RF-028 | Receta según evento | F1, F3, F5 65–79 | CU-03, CU-08 | CA-03, CA-10, CA-11 | PV-002 |
| RF-029 | Certificado de consulta | F1, F3, F5 65–79 | CU-09 | CA-03, CA-10 | PV-002 |
| RF-030 | Historial cronológico | F1 | CU-07 | CA-03, CA-10 | PV-011 |
| RF-031 | Evento único de origen de cada documento | F1, F3 | CU-03, CU-05, CU-08, CU-09 | CA-03, CA-06, CA-10, CA-11 | PV-002 |

### Seguimiento

| ID | Necesidad | Evidencia | Proceso | Escenario | Decisión |
|---|---|---|---|---|---|
| RF-032 | Apertura de caso | F1, F5 3–7 | CU-12 | CA-12 | PV-014 |
| RF-033 | Contenido del seguimiento | F1 | CU-12, CU-14 | CA-12, CA-13 | PV-011 |
| RF-034 | Fecha de control | F1 | CU-13 | CA-12 | PV-006 |
| RF-035 | Alertas pendientes y vencidas | F1, F5 3–7 | CU-13 | CA-12 | PV-006 |
| RF-036 | Evolución del caso | F1 | CU-14 | CA-12, CA-13 | PV-011 |
| RF-037 | Reintegro y adaptación | F5 3–7 y 63 | CU-14 | CA-13 | PV-014 |
| RF-038 | Redacción del informe | F1, F5 63 | CU-15 | CA-13 | PV-007 |
| RF-039 | Informe en expediente | F1 | CU-15 | CA-13 | PV-007, PV-011 |

### Riesgos laborales

| ID | Necesidad | Evidencia | Proceso | Escenario | Decisión |
|---|---|---|---|---|---|
| RF-040 | Puestos y factores | F1 | CU-16 | CA-14 | PV-005 |
| RF-041 | Puesto y vigencia del vínculo | F1, F5 51–59 | CU-16 | CA-14, CA-15 | PV-013 |
| RF-042 | Peligros, niveles y controles | Solo F2 | CU-16 | CA-14 | PV-005 |
| RF-043 | Consulta de riesgos | F1 | CU-16 | CA-14 | PV-005, PV-008 |
| RF-044 | Histórico de riesgos | Solo F2 | CU-16 | CA-14 | PV-005 |

### Reportes

| ID | Necesidad | Evidencia | Proceso | Escenario | Decisión |
|---|---|---|---|---|---|
| RF-045 | Atenciones por período | F5 7–15 | CU-17 | CA-16 | PV-015 |
| RF-046 | Frecuencia de diagnósticos | F1 | CU-17 | CA-16 | PV-015 |
| RF-047 | Sexo y tipo de paciente | Solo F2 | CU-17 | CA-16 | PV-014, PV-015 |
| RF-048 | Personas por antecedente o diagnóstico | F1, F5 7–15 | CU-17 | CA-16, CA-17 | PV-011, PV-015 |
| RF-049 | Filtros de fecha y dependencia | F5 7–15 | CU-17 | CA-16 | PV-013, PV-015 |
| RF-050 | Exportación autorizada | Solo F2 | CU-17 | CA-17 | PV-007, PV-011, PV-015 |

## Requisitos de calidad

El origen común es F2. Las comprobaciones técnicas se realizarán en fases posteriores. Las que dependen de una decisión institucional identifican qué falta acordar antes de evaluar el resultado.

| ID | Aplicación | Evidencia que se debe obtener |
|---|---|---|
| RNF-001 | CU-10 y toda la sesión | Comprobar en el entorno acordado en PV-010 que las conexiones están cifradas y que el acceso sin cifrar no entrega información clínica. |
| RNF-002 | CU-10, CU-11 | Revisar la configuración de almacenamiento y verificar con dos cuentas sintéticas de igual clave que se guardan hashes distintos y se omite la clave en claro. |
| RNF-003 | RF-005, RF-011 | CA-07 y CA-17. Comparar el acceso efectivo de cada perfil con los permisos definidos en PV-008 y PV-011. |
| RNF-004 | RF-016, RF-039 | CA-04. Repetir la consulta directa del adjunto y del informe con un perfil sin acceso y verificar la denegación de ambos. |
| RNF-005 | RF-006, RF-007 | CA-08. Contrastar las operaciones registradas con la lista de eventos sensibles acordada en PV-011. |
| RNF-006 | RF-004, RF-021 | CA-08. La autoría histórica sigue visible tras desactivar la cuenta. |
| RNF-007 | Todos los CU | Revisar el mapa de módulos y verificar que cada responsabilidad tiene un módulo responsable e interfaces identificadas. |
| RNF-008 | RF-027, RF-028 | Revisar el impacto de añadir un formato de receta. Documentar los módulos afectados y comprobar que se conservan los flujos ajenos al cambio. |
| RNF-009 | RF-011, RF-016 | Restaurar un respaldo aislado y comparar registros y adjuntos con el conjunto original. Medir tiempo y pérdida frente a los límites por acordar en PV-010. |
| RNF-010 | RF-008 | CA-18. La persona identifica y corrige el error sin volver a introducir los demás campos. |
| RNF-011 | CU-01, CU-03, CU-06 | Repetir CA-01, CA-06 y CA-10 en cada navegador y versión de escritorio que acuerde la UTEQ en PV-010. |
| RNF-012 | RF-018, RF-028, RF-029 | CA-03 y CA-09. Cotejar campos, formato y asociación con las plantillas que se aprueben en PV-002. |
| RNF-013 | Entorno de todos los CU | Cambiar la configuración entre dos entornos aislados sin modificar fuentes ni versionar secretos. |
| RNF-014 | RF-007, RF-021 | CA-08. Recuperar valor anterior y corregido, responsable, fecha y motivo según PV-011. |
| RNF-015 | CU-02, CU-03, CU-06 | Ejecutar dos veces las futuras pruebas automatizadas de CA-05, CA-06 y CA-10 con datos reiniciados y comparar resultados. |
| RNF-016 | CU-01, CU-06, CU-17 | Acordar carga, volumen y umbrales en PV-010. Medir concurrencia y percentil 95 de respuesta por operación antes del despliegue. |

## Reglas de negocio

| ID | Origen adicional | Requisitos relacionados | Comprobación propuesta |
|---|---|---|---|
| RN-001 | F1 | RF-011, RF-022, RF-039 | CA-03, CA-10 y CA-13 sobre la misma persona. Recuperar todos los eventos desde un único expediente. |
| RN-002 | F3 | RF-006, RF-021, RF-022 | CA-08 y CA-10. Cada atención identifica al profesional correspondiente. |
| RN-003 | Solo F2 | RF-004, RF-021 | CA-08. La desactivación preserva lo registrado. |
| RN-004 | Solo F2 | RF-005, RF-048 | CA-07 y CA-17. Un usuario sin permiso clínico no ve datos nominales. |
| RN-005 | F1, F3 | RF-018, RF-028, RF-029, RF-031 | CA-03, CA-06 y CA-11. Verificar persona, profesional y un único evento en cada documento. |
| RN-006 | F1 | RF-034, RF-035 | CA-12. Comparar la fecha indicada por la médica con la guardada y denegar cambios a perfiles sin permiso. |
| RN-007 | F1 | RF-017, RF-025, RF-027 | CA-09 y CA-10. La selección del catálogo requiere confirmación profesional para incorporarse al registro. |
| RN-008 | F3 | RF-012, RF-018, RF-029 | CA-09 y CA-10. Revisar los campos exigidos en cada formato aprobado en PV-002. |
| RN-009 | Solo F2 | RF-007, RNF-014 | CA-08. La corrección conserva la versión anterior y la autoría. |
| RN-010 | Solo F2 | RF-038, RF-050 | CA-13 y CA-17. Comparar campos compartidos con lo permitido para cada destinatario en PV-007 y PV-011. |

## Cambios de la ERS v0.3

| Hallazgo | Requisitos y casos | Resultado que se revisará |
|---|---|---|
| H01 | RF-004, RF-041 · CU-11 y CU-16 | CA-07, CA-08 y CA-15 distinguen acceso, autoría y vigencia laboral. La autoridad sobre altas y bajas se decide en PV-013. |
| H02 | RF-028, RF-031, RN-005 · CU-03 y CU-08 | CA-10 y CA-11 distinguen los orígenes posibles. Una receta de evaluación no crea una consulta. Revisar el modelo 11 tras PV-012. |
| H03 | RF-045 a RF-049 · CU-17 | CA-16 cuenta dos consultas y una persona para A. Confirmar las métricas con PV-015. |
| H04 y H09 | RF-005, RF-007, RF-050, RNF-014 · CU-11 y CU-17 | CA-08 y CA-17 describen permisos y evidencia esperada. Acordar perfiles y rectificaciones en PV-007, PV-008 y PV-011. |
| H05 y H06 | RF-008, RF-010, RF-013 y RF-018 · CU-01 a CU-05 | CA-01, CA-05, CA-06 y CA-18 cubren apertura y emisión. Resolver excepciones de identidad, reanudación y formatos en PV-001, PV-002 y PV-014. |
| H07 y H08 | RF-020, RF-034 a RF-037 · CU-03, CU-13 y CU-14 | CA-12 y CA-13 se completarán con los acuerdos sobre alertas y reintegro de PV-001, PV-002 y PV-006. |
| H10 | RF-034 y RF-041 · CU-13 y CU-16 | CA-12 y CA-15 distinguen control y vínculo. Resolver simultaneidad y reingreso en PV-013. |

## Revisión de la fase 1

Antes de aceptar esta versión, el equipo debe revisar las relaciones propuestas, especialmente las filas con solo F2. Para la validación con el Departamento Médico se registrará la fecha, el rol que decide, los identificadores afectados, el acuerdo o ajuste y la evidencia autorizada en el [registro de avance](requirements.md). Los cambios de alcance requieren actualizar la ERS y esta matriz en la misma revisión.

| Tema | Decisión que debe quedar documentada |
|---|---|
| Apertura y población | Confirmar los mínimos de RF-008 y las excepciones por servicio. Resolver PV-003, PV-009 y PV-014. |
| Documentos clínicos | Recorrer CA-06, CA-09, CA-10 y CA-11 con plantillas vigentes. Acordar PV-001, PV-002 y PV-004. |
| Seguimiento y riesgos | Revisar CA-12 a CA-15, responsables de bajas, alertas y destinatarios. Resolver PV-005, PV-006, PV-007 y PV-013. |
| Accesos y operación | Acordar perfiles, rectificación, conservación, respaldo y objetivos de servicio en PV-008, PV-010 y PV-011. |
| Prioridad y alcance | Distinguir personas y atenciones con CA-16 y CA-17. Resolver PV-015 y documentar qué entra y qué se difiere en PV-012. |
