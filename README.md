# Sistema Web de Gestión Médica Ocupacional — UTEQ

> Plataforma web para centralizar el expediente clínico ocupacional del Departamento Médico de la Universidad Técnica Estatal de Quevedo (UTEQ)

---

## Descripción

El **Sistema Web de Gestión Médica Ocupacional** es una aplicación web institucional que se desarrolla como proyecto de **prácticas preprofesionales** de la Carrera de Ingeniería de Software de la UTEQ. Reúne en un expediente único por persona la historia clínica ocupacional, las atenciones médicas, los exámenes, las recetas, los certificados y el seguimiento de casos. Hoy esa información está repartida en carpetas, hojas de cálculo y formularios separados.

> **Estado actual:** análisis y diseño. La ERS v0.3 incorpora la revisión documental. El equipo debe acordar el cierre de la fase 1 y validar el alcance con el Departamento Médico. La implementación sigue pendiente.

---

## Repositorio

| Repositorio | Descripción |
|---|---|
| [`aldhair00/Sistema-m-dico-ocupacional`](https://github.com/aldhair00/Sistema-m-dico-ocupacional) | Repositorio de desarrollo del proyecto |

---

## Stack tecnológico (propuesto)

| Capa | Tecnología |
|---|---|
| Backend | Python + Django |
| Frontend | Django Templates, HTML, CSS, Bootstrap, JavaScript |
| Base de datos | PostgreSQL |
| Documentos PDF | WeasyPrint (recetas, certificados e informes) |
| Almacenamiento | Almacenamiento privado de archivos con referencias en BD |
| Pruebas | Django Test / pytest, Playwright |
| Diagramas | PlantUML (C4 y UML) |
| Control de versiones | Git + GitHub |

> **Nota:** el stack es una propuesta técnica. Se confirmará mediante los ADR correspondientes antes de iniciar la implementación.

---

## Áreas funcionales (3)

| # | Área | Contenido principal |
|---|---|---|
| 1 | Historia clínica ocupacional | Registro y búsqueda de pacientes, datos laborales, ficha médica ocupacional (FEMO), antecedentes, exámenes adjuntos, diagnósticos CIE-10, certificado de aptitud |
| 2 | Atención médica diaria | Atenciones sucesivas, signos vitales, motivo y evolución, diagnósticos, tratamientos, recetas, certificados, historial cronológico |
| 3 | Vigilancia y seguimiento | Seguimiento de casos, controles y alertas, reintegros, informes ocupacionales, matriz de riesgos laborales, vigilancia epidemiológica y reportes |

Las tres áreas comparten el expediente del paciente, la gestión de usuarios, los permisos y la auditoría.

---

## Roles del sistema (propuestos)

| Rol | Descripción |
|---|---|
| `MEDICO_OCUPACIONAL` | Funciones clínicas: historia clínica, atenciones, recetas, certificados, informes y seguimiento |
| `ADMINISTRADOR` | Gestión de cuentas, roles, estados y configuración. **No tiene acceso por defecto a los expedientes clínicos** |

Cada profesional tiene su propia cuenta. Al desactivar una cuenta se conserva la autoría de todos los registros que hizo.

---

## Alcance de la primera versión

**MVP propuesto** (pendiente de validación):

- Usuarios individuales, roles y auditoría básica
- Registro, búsqueda y expediente centralizado de pacientes
- Historia clínica ocupacional inicial
- Atención médica diaria con CIE-10 y catálogo de medicamentos
- Recetas y certificados generados con los datos de cada atención
- Exámenes y documentos adjuntos con control de acceso
- Seguimientos con alertas de controles pendientes y vencidos

**Fuera del alcance:**

- Programas de promoción de la salud
- Migración masiva de expedientes históricos
- Módulo especializado de accidentes laborales
- Aplicación móvil nativa y portal de pacientes
- Integraciones con Registro Civil, SGA o Talento Humano sin autorización institucional

---

## Arquitectura

**Monolito modular organizado por capas** (presentación, aplicación, dominio, persistencia e integraciones), con límites explícitos entre módulos.

```text
├── apps/
│   ├── usuarios/            # Cuentas, roles y permisos
│   ├── pacientes/           # Identidad y datos básicos
│   ├── historia_clinica/    # Expediente, antecedentes, evaluaciones FEMO
│   ├── atenciones/          # Consultas, diagnósticos, recetas y certificados
│   ├── vigilancia/          # Seguimientos, alertas e informes
│   ├── riesgos/             # Puestos de trabajo y matriz de riesgos
│   ├── reportes/            # Estadísticas y vigilancia epidemiológica
│   └── auditoria/           # Trazabilidad de accesos y cambios
├── config/                  # Configuración del proyecto
├── templates/               # Plantillas HTML
├── static/                  # CSS, JavaScript e imágenes
├── tests/                   # Pruebas automatizadas
├── docs/
│   ├── requisitos/          # ERS y validaciones
│   ├── arquitectura/        # arc42, C4, ADR y modelo de datos
│   ├── pruebas/             # Plan y casos de prueba
│   └── manuales/            # Manuales de usuario y despliegue
├── .env.example             # Variables de entorno de referencia (sin secretos)
└── README.md
```

---

## Documentación

| Documento | Ubicación | Estado |
|---|---|---|
| Especificación de Requisitos de Software (ERS) — 50 RF, 16 RNF, 10 RN | [ERS](docs/requisitos/levantamiento-uteq.tex) | v0.3 — versión para validación |
| Matriz de trazabilidad — 76 elementos y 18 escenarios | [Matriz](docs/requisitos/Matriz%20de%20trazabilidad.md) | Verificaciones propuestas |
| [Revisión y cierre de la fase 1](docs/requisitos/Revisión%20y%20cierre%20de%20la%20fase%201.md) | Seguimiento de diez hallazgos | Acuerdo del equipo pendiente |
| Documento de arquitectura (arc42) | `docs/arquitectura/arquitectura-arc42.md` | Pendiente |
| Diagramas C4 (contexto, contenedores, componentes) | `docs/arquitectura/c4/` | Pendiente |
| Registros de decisiones (ADR) | `docs/arquitectura/adr/` | Pendiente |
| Modelo de datos (ERD) | `docs/arquitectura/modelo-datos/` | Pendiente |
| Plan de pruebas | `docs/pruebas/` | Pendiente |

---

## Hoja de ruta

| Fase | Objetivo principal | Estado |
|---|---|---|
| 1 | Levantamiento, ERS v0.3 y matriz de trazabilidad | Documentado, pendiente de revisión del equipo |
| 2 | Validación de la ERS y del MVP con el Departamento Médico | En curso |
| 3 | Arquitectura: C4, arc42 y ADR | Pendiente |
| 4 | Modelo de datos y prototipos de interfaz | Pendiente |
| 5 | Implementación por incrementos | Pendiente |
| 6 | Pruebas, validación y despliegue | Pendiente |

---

## Privacidad y manejo de datos

- No se suben al repositorio datos reales de pacientes, expedientes ni documentos médicos.
- No se versionan credenciales ni secretos: `.env` queda fuera de Git y solo se usa `.env.example` como referencia.
- En desarrollo y pruebas se usan únicamente datos sintéticos o desidentificados.

---

## Requisitos previos y ejecución

> Se documentarán al iniciar la fase de implementación, una vez confirmado el stack.

---

## Equipo de desarrollo

| Nombre | Rol |
|---|---|
| Calderón Saltos Joseph | Estudiante en prácticas |
| Herrera Barco Humberto | Estudiante en prácticas |
| Zambrano Triviño Leonel | Estudiante en prácticas |

**Institución:** Universidad Técnica Estatal de Quevedo — Departamento Médico / Salud Ocupacional  
**Carrera:** Ingeniería de Software — Prácticas preprofesionales, periodo 2026–2027
