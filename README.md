<style>
@media print { @page { size: A4 portrait; margin: 14mm; } }
body { max-width: 100%; }
table { width: 100% !important; table-layout: fixed; border-collapse: collapse; font-size: 9pt; word-wrap: break-word; overflow-wrap: anywhere; }
th, td { padding: 3px 5px; vertical-align: top; }
img { max-width: 100%; height: auto; }
pre, code { white-space: pre-wrap; word-break: break-word; }
</style>

<br><br><br>

<div align="center">

  
<img src="assets/img/logo-upc.png" width="40">

Universidad Peruana de Ciencias Aplicadas  
Carrera de Ingeniería de Software  
<br>

**1ASI0729**  


**Desarrollo de Aplicaciones Open Source**  
NRC  
**7753**  
### **Informe del Trabajo Final**  
Docente  
**Bautista Ubillús, Efrain Ricardo**
<br><br>

Equipo  
**InnovaCorp**  
Proyecto  
**Reliant**
<br><br>

**Integrantes**

<table align="center" style="display: inline-table; width: auto; border-collapse: collapse; border: none; margin: 0 auto;">    <tbody>
        <tr style="border: none;">
            <td align="center" style="border: none; padding: 4px 20px;">
                <strong>Código</strong>
            </td>
            <td align="center" style="border: none; padding: 4px 20px;">
                <strong>Apellidos y Nombres</strong>
            </td>
        </tr>
        <tr style="border: none;">
            <td align="center" style="border: none; padding: 4px 20px;">
                u20241b962
            </td>
            <td align="center" style="border: none; padding: 4px 20px;">
                Navarro Aldoradin, Carolina Celeste
            </td>
        </tr>
        <tr style="border: none;">
            <td align="center" style="border: none; padding: 4px 20px;">
                u20241f577
            </td>
            <td align="center" style="border: none; padding: 4px 20px;">
                Rivera Aguilar, Scarlet Josefina
            </td>
        </tr>
    </tbody>
</table>

<br>

**Periodo 202620**  
<br>
**Noviembre, 2026**

</div>

<div style="page-break-after: always"></div>

# Registro de Versiones del Informe

| Versión | Fecha | Autor | Descripción de modificación |
|---------|-------|-------|-----------------------------|
| 1.0.1 | 2026-09-18 | Equipo InnovaCorp | Entrega AV1: capítulos I a IV (Startup Profile, Solution Profile, Requirements Elicitation & Analysis, Requirements Specification y Product Design) y sección 5.1 Software Configuration Management. |
| 2.0.0 | 2026-10-02 | Rivera Aguilar, Scarlet Josefina | Retiro de los dos integrantes que dejaron el equipo de los perfiles de integrantes; corrección de la fila duplicada y de los datos de Fernandez Seer, Mario Alonso. |
| 2.0.0 | 2026-10-05 | Navarro Aldoradin, Carolina Celeste | Retiro de los integrantes que dejaron el equipo de la carátula y del Student Outcome; acciones del TB1 en el Student Outcome; corrección de las rutas de imágenes tras la reorganización de `assets/`. |
| 2.0.0 | 2026-10-05 | Navarro Aldoradin, Carolina Celeste | Capítulo III: User Stories US65 (navegación), US66 (cambio de idioma de la aplicación) y US67 (gestión de la sesión), Epic E13, Escenario 3 de US22 y Product Backlog priorizado con Story Points. |
| 2.0.0 | 2026-10-05 | Navarro Aldoradin, Carolina Celeste | Capítulo IV: tipo de gráfico de los elementos de reporte (`viewType` / `view_type`) en 4.7.1 y 4.8.1. |
| 2.0.0 | 2026-10-05 | Navarro Aldoradin, Carolina Celeste | Sección 5.1: repositorios reales de la organización, herramientas del Sprint 2 y 5.1.4 Software Deployment Configuration actualizado a Azure App Service con GitHub Actions. |
| 2.0.0 | 2026-10-05 | Navarro Aldoradin, Carolina Celeste | Sección 5.2.2 Sprint 2 completa: Sprint Planning, LACX, Sprint Backlog, Development, Execution, Services Documentation y Software Deployment Evidence, y Team Collaboration Insights. |
| 2.0.0 | 2026-10-05 | Navarro Aldoradin, Carolina Celeste | Conclusiones y recomendaciones del Sprint 2, referencias bibliográficas de las tecnologías usadas y Anexo de Videos de Exposiciones. |
| 2.0.0 | 2026-10-05 | Navarro Aldoradin, Carolina Celeste | Capítulo I: Lean UX Canvas. Capítulo II: registro de la entrevista a Jhuol, análisis de entrevistas, fichas faltantes de User Persona, Journey Maps y Empathy Map, y tablero OPEN del Big Picture en filas. Capítulo III: Impact Map consolidado y Story Points alineados con el Product Backlog en Trello. |
| 2.0.0 | 2026-10-05 | Rivera Aguilar, Scarlet Josefina | Capítulo I: elaboración del Lean UX Canvas (1.2.2.4), incluyendo la identificación de usuarios, problemas, resultados esperados, beneficios y supuestos que orientan la propuesta de valor de la solución. |
| 2.0.0 | 2026-10-05 | Rivera Aguilar, Scarlet Josefina | Capítulo II: desarrollo de las entrevistas (2.2), incluyendo el diseño de entrevistas (2.2.1), registro de entrevistas (2.2.2) y análisis de entrevistas (2.2.3), organizando la información recopilada para identificar necesidades, comportamientos y oportunidades de mejora de los usuarios. |
| 2.0.0 | 2026-10-05 | Rivera Aguilar, Scarlet Josefina | Capítulo IV: desarrollo de Style Guidelines (4.1), incluyendo General Style Guidelines y Web Style Guidelines, estableciendo criterios de diseño visual, tipografía, colores y consistencia para las interfaces del producto. |
| 2.0.0 | 2026-10-05 | Rivera Aguilar, Scarlet Josefina | Capítulo IV: elaboración de Information Architecture (4.2), incluyendo Organization Systems (4.2.1), Labeling Systems (4.2.2), SEO Tags and Meta Tags (4.2.3), Searching Systems (4.2.4) y Navigation Systems (4.2.5), definiendo la organización, clasificación, búsqueda y navegación de los contenidos de la plataforma. |
| 2.0.0 | 2026-10-05 | Navarro Aldoradin, Carolina Celeste | Capítulo IV: Design-Level Event Storming (Candidate Context Discovery, Domain Message Flows y Bounded Context Canvases). |
| 2.0.0 | 2026-10-05 | Navarro Aldoradin, Carolina Celeste | Capítulo V: Sprint 1 (Landing Page v0.1.0), evidencia de la internacionalización del Landing Page en el Sprint 2, diseño de las entrevistas de validación y secciones de videos. |
| 2.0.0 | 2026-10-05 | Navarro Aldoradin, Carolina Celeste | Capítulo IV: User Flow Diagrams de la Web Application rehechos por objetivo de usuario, Single Page Application en el diagrama de contenedores y diagramas de componentes renderizados, incluido el de los bounded contexts de la Single Page Application. |
| 2.0.0 | 2026-10-05 | Navarro Aldoradin, Carolina Celeste | Capítulos III y V: capturas del Product Backlog y del Sprint Backlog 2 en Trello, detalles de los Sprint Planning 1 y 2, URL del Landing Page desplegado en GitHub Pages y Anexo de links importantes. |
| 2.0.0 | 2026-10-05 | Navarro Aldoradin, Carolina Celeste | Organización de `assets/`: códigos de diagramas en `assets/scripts` e imágenes en `assets/img`. |
| 2.0.1 | 2026-10-26 | Rivera Aguilar, Scarlet Josefina | Capítulo IV: mock-ups actualizados del Landing Page y de la Web Application; Capítulo II: evidencias de las entrevistas de validación. |
| 2.0.1 | 2026-10-26 | Rivera Aguilar, Scarlet Josefina | Capítulo IV: elaboración del Landing Page Wireframe (4.3.1), definiendo la estructura, distribución de contenidos y organización de los elementos visuales de la página de presentación del producto. |
| 2.0.1 | 2026-10-26 | Rivera Aguilar, Scarlet Josefina | Capítulo IV: desarrollo de Web Applications Wireframes (4.4.1) y Web Applications Wireflow Diagrams (4.4.2), representando la estructura de las interfaces y las relaciones entre pantallas y acciones de los usuarios. |
| 2.0.1 | 2026-10-26 | Rivera Aguilar, Scarlet Josefina | Capítulo IV: elaboración y actualización de Web Applications Mock-ups (4.4.3), incorporando las propuestas visuales de las interfaces de la aplicación web y manteniendo la consistencia con los lineamientos de diseño establecidos. |
| 2.0.1 | 2026-10-26 | Rivera Aguilar, Scarlet Josefina | Capítulo IV: elaboración de Web Applications User Flow Diagrams (4.4.4), representando los recorridos de los usuarios y las secuencias de interacción necesarias para cumplir los diferentes objetivos dentro de la aplicación. |
| 2.1.0 | 2026-11-13 | Navarro Aldoradin, Carolina Celeste | Carátula; Student Outcome reescrito para el ABET Student Outcome 3 del curso con las acciones de AV1, TB1 y AV2; Project Report Collaboration Insights del AV2. |
| 2.1.0 | 2026-11-13 | Navarro Aldoradin, Carolina Celeste | Capítulo I: Problem Statement e Hypothesis Statements con formato uniforme en español. |
| 2.1.0 | 2026-11-13 | Navarro Aldoradin, Carolina Celeste | Capítulo IV: Landing Page 2.1.0 en 4.3, enlaces de Figma y del prototipo en 4.4 y 4.5, diagramas de componentes renombrados (Backend / Frontend) y actualizados a MySQL, imágenes centradas, diagramas de clases del Frontend por bounded context en 4.7.1 y base de datos en MySQL en 4.8. |
| 2.1.0 | 2026-11-13 | Navarro Aldoradin, Carolina Celeste | Sección 5.1: herramientas del Sprint 3 y 5.1.4 Software Deployment Configuration de los Web Services en Azure App Service con Azure Database for MySQL. |
| 2.1.0 | 2026-11-13 | Navarro Aldoradin, Carolina Celeste | Sección 5.2.3 Sprint 3 completa: Sprint Planning, LACX, Sprint Backlog, Development, Execution, Services Documentation y Software Deployment Evidence, y Team Collaboration Insights. |
| 2.1.0 | 2026-11-13 | Rivera Aguilar, Scarlet Josefina | Capítulo IV: desarrollo y actualización de Web Applications Prototyping (4.5), integrando las propuestas de diseño y los flujos de interacción en prototipos navegables para representar el comportamiento y la experiencia de uso de la aplicación web. |
| 2.1.0 | 2026-11-13 | Rivera Aguilar, Scarlet Josefina | Capítulo V: desarrollo de Validation Interviews (5.3), incluyendo el diseño de entrevistas de validación (5.3.1) y el registro de entrevistas realizadas (5.3.2), documentando la retroalimentación recopilada y las observaciones obtenidas durante el proceso de validación de la solución. |
| 2.1.0 | 2026-11-13 | Rivera Aguilar, Scarlet Josefina | Sección 5.3.3: participación en el desarrollo de la evaluación heurística de la Web Application 2.0.0, incluyendo la identificación y análisis de problemas de usabilidad, recopilación de evidencias, clasificación de severidad y elaboración de recomendaciones de mejora según las heurísticas de User Experience. |
| 2.1.0 | 2026-11-13 | Navarro Aldoradin, Carolina Celeste | Sección 5.3.3 evaluación heurística de la Web Application 2.0.0; 5.4 y Video About-the-Team; conclusiones y recomendaciones del Sprint 3; bibliografía; anexos con los enlaces de la plataforma desplegada, Figma y videos. |
| 2.1.1 | 2026-11-13 | Navarro Aldoradin, Carolina Celeste | Sección 5.3.3 reescrita con el formato de evaluación de User Experience según heurísticas (Anexo D): tareas incluidas y excluidas, escala de severidad, tabla resumen y descripción de 11 problemas con capturas y recomendaciones. |
| 2.1.1 | 2026-11-13 | Rivera Aguilar, Scarlet Josefina | Sección 5.3.3: participación en la revisión, organización y documentación de la evaluación heurística según el formato de evaluación de User Experience (Anexo D), incluyendo la revisión de las tareas, clasificación de los problemas identificados y recomendaciones de mejora. |
| 2.1.2 | 2026-11-13 | Navarro Aldoradin, Carolina Celeste | Enlaces finales de despliegue (Web Services en Azure), videos About the Product / About the Team, gráficos de contribuidores del Sprint 3, Landing Page 3.0.0, Anexo A con el Trabajo de Responsabilidad Social y Anexo B. |
| 2.1.2 | 2026-11-13 | Rivera Aguilar, Scarlet Josefina | Elaboración de la presentación Keynote correspondiente al Avance 2, integrando los contenidos, resultados y evidencias del desarrollo del proyecto para su exposición. |
| 2.1.2 | 2026-11-13 | Rivera Aguilar, Scarlet Josefina | Actualización de las conclusiones y recomendaciones del proyecto, incorporando los resultados obtenidos durante el desarrollo y validación de la solución, así como las oportunidades de mejora identificadas para los siguientes avances. |
| 2.1.2 | 2026-11-13 | Rivera Aguilar, Scarlet Josefina | Anexo B: incorporación y organización del video de la exposición del Avance 2 como evidencia de la presentación y sustentación del proyecto. |
| 2.1.3 | 2026-11-25 | Rivera Aguilar, Scarlet Josefina | Implementación de un interceptor HTTP en Angular para incorporar automáticamente el idioma seleccionado por el usuario en el encabezado `Accept-Language` de las solicitudes HTTP. Asimismo, ampliación del manejo de errores para procesar respuestas Problem Details conforme a RFC 9457, contemplando los campos `detail`, `invalidParams`, `errors`, `details` y `title`. |
| 2.1.3 | 2026-11-25 | Rivera Aguilar, Scarlet Josefina | Implementación de la funcionalidad para restaurar las reglas de fallas predeterminadas en la Web Application, mediante la integración con el endpoint `POST /api/v1/fault-rules/defaults`, la incorporación del método `restoreDefaultFaultRules()` en `FaultDiagnosisApi`, su integración en el store y la implementación de la acción de restauración en la interfaz de usuario. |
| 2.1.3 | 2026-11-25 | Rivera Aguilar, Scarlet Josefina | Verificación de los cambios implementados en la Web Application mediante la ejecución de `npm run build`, comprobando que el proyecto finalizara correctamente la compilación. |
| 3.0.0 | 2026-11-29 | Navarro Aldoradin, Carolina Celeste | Entrega final: retiro del integrante que dejó el equipo al cierre del Sprint 3 (carátula, perfiles, Student Outcome, Sprint 4); Sprint Goals en español y en lenguaje de negocio; Sprint Backlogs completos con estado por tarea; sección 5.2.4 Sprint 4 (Web Services 2.1.x y Web Application 3.0.0); diagramas de componentes, clases y base de datos ordenados del núcleo del negocio a IAM; Anexo C con usuarios de prueba por segmento. |


# Project Report Collaboration Insights

El URL del repositorio para el Project Report en la organización de github es el siguiente:
[https://github.com/upc-pre-202620-1asi0729-7753-innovacorp/reliant-report](https://github.com/upc-pre-202620-1asi0729-7753-innovacorp/reliant-report)

Para la entrega TB1, el informe se actualizó siguiendo el mismo flujo de Git Flow que los demás repositorios del equipo: cada sección se trabajó en una rama `feature/tb1-*` creada desde `develop`, con commits en formato Conventional Commits, y se integró en `develop` mediante merge. Las secciones del Capítulo I y II fueron redactadas principalmente por Rivera Aguilar, Scarlet Josefina; los Capítulos III, IV y V por Navarro Aldoradin, Carolina Celeste; y el Capítulo II (user personas, task matrix y journey maps) y el Product Backlog por Fernandez Seer, Mario Alonso.

Para la entrega AV2, el informe se trabajó en la rama `feature/av2-report` creada desde `develop` y se publicó con las ramas `release/2.1.x`. Rivera Aguilar, Scarlet Josefina actualizó los mock-ups del Landing Page y de la Web Application y las evidencias de las entrevistas de validación (78 commits); Navarro Aldoradin, Carolina Celeste reescribió el Student Outcome, unificó los statements del Capítulo I, actualizó los diagramas del Capítulo IV (componentes, clases del Frontend y base de datos), la configuración de despliegue y redactó la sección del Sprint 3, la evaluación heurística, las conclusiones y los anexos; Fernandez Seer, Mario Alonso aportó la documentación del reporte de sesión y las conclusiones de la evaluación heurística.

Para la entrega final (TB2), el informe se trabajó en ramas `feature/*` creadas desde `develop` (sprint goals en lenguaje de negocio, sprint backlogs con estado por tarea, sección 5.2.4 del Sprint 4, orden de los diagramas del núcleo del negocio a IAM, Anexo C de usuarios de prueba y retiro del integrante que dejó el equipo) y se publicó con la rama `release/3.0.0`. Navarro Aldoradin, Carolina Celeste redactó la sección del Sprint 4 y las correcciones de la revisión del docente; Rivera Aguilar, Scarlet Josefina actualizó las evidencias de las entrevistas de validación, la carátula y los videos. El gráfico de contribuidores de GitHub de `reliant-report` al cierre del TB2 muestra 364 commits de scarletriveraaguilar-spec y 177 de genixmvp en el periodo del curso.

Gráficos de contribuidores de GitHub (Insights → Contributors) al cierre de la entrega final:

**Informe — `reliant-report`**

<p align="center"><img src="assets/img/5.chapter-v/report-contributors-tf.png" alt="Contribuidores de reliant-report" width="720"></p>

**Web Services — `reliant-platform`**

<p align="center"><img src="assets/img/5.chapter-v/report-contributors-platform-tf.png" alt="Contribuidores de reliant-platform" width="720"></p>

**Web Application — `reliant-webapp`**

<p align="center"><img src="assets/img/5.chapter-v/report-contributors-webapp-tf.png" alt="Contribuidores de reliant-webapp" width="720"></p>

**Landing Page — `reliant-website`**

<p align="center"><img src="assets/img/5.chapter-v/report-contributors-website-tf.png" alt="Contribuidores de reliant-website" width="720"></p>

# Contenido

- [Registro de Versiones del Informe](#registro-de-versiones-del-informe)
- [Project Report Collaboration Insights](#project-report-collaboration-insights)
- [Contenido](#contenido)
- [Student Outcome](#student-outcome)
- [Capítulo I: Introducción](#capítulo-i-introducción)
  - [1.1. Startup Profile](#11-startup-profile)
    - [1.1.1. Descripción de la Startup](#111-descripción-de-la-startup)
    - [1.1.2. Perfiles de integrantes del equipo](#112-perfiles-de-integrantes-del-equipo)
  - [1.2. Solution Profile](#12-solution-profile)
    - [1.2.1 Antecedentes y problemática](#121-antecedentes-y-problemática)
    - [1.2.2 Lean UX Process.](#122-lean-ux-process)
      - [1.2.2.1. Lean UX Problem Statements.](#1221-lean-ux-problem-statements)
      - [1.2.2.2. Lean UX Assumptions.](#1222-lean-ux-assumptions)
      - [1.2.2.3. Lean UX Hypothesis Statements.](#1223-lean-ux-hypothesis-statements)
      - [1.2.2.4. Lean UX Canvas.](#1224-lean-ux-canvas)
  - [1.3. Segmentos objetivo.](#13-segmentos-objetivo)
- [Capítulo II: Requirements Elicitation & Analysis](#capítulo-ii-requirements-elicitation--analysis)
  - [2.1. Competidores.](#21-competidores)
    - [2.1.1. Análisis competitivo.](#211-análisis-competitivo)
    - [2.1.2. Estrategias y tácticas frente a competidores.](#212-estrategias-y-tácticas-frente-a-competidores)
  - [2.2. Entrevistas.](#22-entrevistas)
    - [2.2.1. Diseño de entrevistas.](#221-diseño-de-entrevistas)
    - [2.2.2. Registro de entrevistas.](#222-registro-de-entrevistas)
    - [2.2.3. Análisis de entrevistas.](#223-análisis-de-entrevistas)
  - [2.3. Needfinding.](#23-needfinding)
    - [2.3.1. User Personas.](#231-user-personas)
    - [2.3.2. User Task Matrix.](#232-user-task-matrix)
    - [2.3.3. User Journey Mapping.](#233-user-journey-mapping)
    - [2.3.4. Empathy Mapping.](#234-empathy-mapping)
  - [2.4. Big Picture Event Storming.](#24-big-picture-event-storming)
  - [2.5. Ubiquitous Language.](#25-ubiquitous-language)
    - [2.5.1. Organizaciones y roles](#251-organizaciones-y-roles)
    - [2.5.2. Componentes y trazabilidad](#252-componentes-y-trazabilidad)
    - [2.5.3. Vida útil y desempeño en campo](#253-vida-útil-y-desempeño-en-campo)
    - [2.5.4. Sistema HVOF y sus partes](#254-sistema-hvof-y-sus-partes)
    - [2.5.5. Proceso de rociado y monitoreo](#255-proceso-de-rociado-y-monitoreo)
    - [2.5.6. Fallas y diagnóstico](#256-fallas-y-diagnóstico)
    - [2.5.7. Alertas y evidencia de calidad](#257-alertas-y-evidencia-de-calidad)
    - [2.5.8. Control industrial y red de la celda](#258-control-industrial-y-red-de-la-celda)
    - [2.5.9. Tags, umbrales y lógica del PLC](#259-tags-umbrales-y-lógica-del-plc)
    - [2.5.10. Proceso HVOF y calidad del recubrimiento](#2510-proceso-hvof-y-calidad-del-recubrimiento)
    - [2.5.11. Contexto de los componentes mineros](#2511-contexto-de-los-componentes-mineros)
- [Capítulo III: Requirements Specification](#capítulo-iii-requirements-specification)
  - [3.1. User Stories](#31-user-stories)
  - [3.2. Impact Mapping.](#32-impact-mapping)
  - [3.3. Product Backlog](#33-product-backlog)
- [Capítulo IV: Product Design](#capítulo-iv-product-design)
  - [4.1. Style Guidelines.](#41-style-guidelines)
    - [4.1.1. General Style Guidelines.](#411-general-style-guidelines)
    - [4.1.2. Web Style Guidelines.](#412-web-style-guidelines)
  - [4.2. Information Architecture.](#42-information-architecture)
    - [4.2.1. Organization Systems.](#421-organization-systems)
    - [4.2.2. Labeling Systems.](#422-labeling-systems)
    - [4.2.3. SEO Tags and Meta Tags](#423-seo-tags-and-meta-tags)
    - [4.2.4. Searching Systems.](#424-searching-systems)
    - [4.2.5. Navigation Systems.](#425-navigation-systems)
  - [4.3. Landing Page UI Design.](#43-landing-page-ui-design)
    - [4.3.1. Landing Page Wireframe.](#431-landing-page-wireframe)
    - [4.3.2. Landing Page Mock-up.](#432-landing-page-mock-up)
  - [4.4. Web Applications UX/UI Design.](#44-web-applications-uxui-design)
    - [4.4.1. Web Applications Wireframes.](#441-web-applications-wireframes)
    - [4.4.2. Web Applications Wireflow Diagrams.](#442-web-applications-wireflow-diagrams)
    - [4.4.3. Web Applications Mock-ups.](#443-web-applications-mock-ups)
    - [4.4.4. Web Applications User Flow Diagrams.](#444-web-applications-user-flow-diagrams)
  - [4.5. Web Applications Prototyping.](#45-web-applications-prototyping)
  - [4.6. Domain-Driven Software Architecture.](#46-domain-driven-software-architecture)
    - [4.6.1. Design-Level Event Storming.](#461-design-level-event-storming)
      - [4.6.1.1. Candidate Context Discovery.](#4611-candidate-context-discovery)
      - [4.6.1.2. Domain Message Flows Modeling.](#4612-domain-message-flows-modeling)
      - [4.6.1.3. Bounded Context Canvases.](#4613-bounded-context-canvases)
    - [4.6.2. Software Architecture Context Diagram.](#462-software-architecture-context-diagram)
    - [4.6.3. Software Architecture Container Diagrams.](#463-software-architecture-container-diagrams)
    - [4.6.4. Software Architecture Components Diagrams.](#464-software-architecture-components-diagrams)
  - [4.7. Software Object-Oriented Design.](#47-software-object-oriented-design)
    - [4.7.1. Class Diagrams.](#471-class-diagrams)
  - [4.8. Database Design.](#48-database-design)
    - [4.8.1. Database Diagrams.](#481-database-diagrams)
- [Capítulo V: Product Implementation, Validation & Deployment](#capítulo-v-product-implementation-validation--deployment)
  - [5.1. Software Configuration Management.](#51-software-configuration-management)
    - [5.1.1. Software Development Environment Configuration.](#511-software-development-environment-configuration)
    - [5.1.2. Source Code Management.](#512-source-code-management)
    - [5.1.3. Source Code Style Guide & Conventions.](#513-source-code-style-guide--conventions)
    - [5.1.4. Software Deployment Configuration.](#514-software-deployment-configuration)
  - [5.2. Landing Page, Services & Applications Implementation.](#52-landing-page-services--applications-implementation)
    - [5.2.1. Sprint 1](#521-sprint-1)
      - [5.2.1.1. Sprint Planning 1.](#5211-sprint-planning-1)
      - [5.2.1.2. Aspect Leaders and Collaborators.](#5212-aspect-leaders-and-collaborators)
      - [5.2.1.3. Sprint Backlog 1.](#5213-sprint-backlog-1)
      - [5.2.1.4. Development Evidence for Sprint Review.](#5214-development-evidence-for-sprint-review)
      - [5.2.1.5. Execution Evidence for Sprint Review.](#5215-execution-evidence-for-sprint-review)
      - [5.2.1.6. Services Documentation Evidence for Sprint Review.](#5216-services-documentation-evidence-for-sprint-review)
      - [5.2.1.7. Software Deployment Evidence for Sprint Review.](#5217-software-deployment-evidence-for-sprint-review)
      - [5.2.1.8. Team Collaboration Insights during Sprint.](#5218-team-collaboration-insights-during-sprint)
    - [5.2.2. Sprint 2](#522-sprint-2)
      - [5.2.2.1. Sprint Planning 2.](#5221-sprint-planning-2)
      - [5.2.2.2. Aspect Leaders and Collaborators.](#5222-aspect-leaders-and-collaborators)
      - [5.2.2.3. Sprint Backlog 2.](#5223-sprint-backlog-2)
      - [5.2.2.4. Development Evidence for Sprint Review.](#5224-development-evidence-for-sprint-review)
      - [5.2.2.5. Execution Evidence for Sprint Review.](#5225-execution-evidence-for-sprint-review)
      - [5.2.2.6. Services Documentation Evidence for Sprint Review.](#5226-services-documentation-evidence-for-sprint-review)
      - [5.2.2.7. Software Deployment Evidence for Sprint Review.](#5227-software-deployment-evidence-for-sprint-review)
      - [5.2.2.8. Team Collaboration Insights during Sprint.](#5228-team-collaboration-insights-during-sprint)
    - [5.2.3. Sprint 3](#523-sprint-3)
      - [5.2.3.1. Sprint Planning 3.](#5231-sprint-planning-3)
      - [5.2.3.2. Aspect Leaders and Collaborators.](#5232-aspect-leaders-and-collaborators)
      - [5.2.3.3. Sprint Backlog 3.](#5233-sprint-backlog-3)
      - [5.2.3.4. Development Evidence for Sprint Review.](#5234-development-evidence-for-sprint-review)
      - [5.2.3.5. Execution Evidence for Sprint Review.](#5235-execution-evidence-for-sprint-review)
      - [5.2.3.6. Services Documentation Evidence for Sprint Review.](#5236-services-documentation-evidence-for-sprint-review)
      - [5.2.3.7. Software Deployment Evidence for Sprint Review.](#5237-software-deployment-evidence-for-sprint-review)
      - [5.2.3.8. Team Collaboration Insights during Sprint.](#5238-team-collaboration-insights-during-sprint)
    - [5.2.4. Sprint 4](#524-sprint-4)
      - [5.2.4.1. Sprint Planning 4.](#5241-sprint-planning-4)
      - [5.2.4.2. Aspect Leaders and Collaborators.](#5242-aspect-leaders-and-collaborators)
      - [5.2.4.3. Sprint Backlog 4.](#5243-sprint-backlog-4)
      - [5.2.4.4. Development Evidence for Sprint Review.](#5244-development-evidence-for-sprint-review)
      - [5.2.4.5. Execution Evidence for Sprint Review.](#5245-execution-evidence-for-sprint-review)
      - [5.2.4.6. Services Documentation Evidence for Sprint Review.](#5246-services-documentation-evidence-for-sprint-review)
      - [5.2.4.7. Software Deployment Evidence for Sprint Review.](#5247-software-deployment-evidence-for-sprint-review)
      - [5.2.4.8. Team Collaboration Insights during Sprint.](#5248-team-collaboration-insights-during-sprint)
  - [5.3. Validation Interviews.](#53-validation-interviews)
    - [5.3.1. Diseño de Entrevistas.](#531-diseño-de-entrevistas)
    - [5.3.2. Registro de Entrevistas.](#532-registro-de-entrevistas)
    - [5.3.3. Evaluaciones según heurísticas.](#533-evaluaciones-según-heurísticas)
  - [5.4. Video About-the-Product.](#54-video-about-the-product)
- [Conclusiones](#conclusiones)
  - [Conclusiones y recomendaciones.](#conclusiones-y-recomendaciones)
  - [Video About-the-Team.](#video-about-the-team)
- [Bibliografía](#bibliografía)
- [Anexos](#anexos)
  - [Anexo A: Links importantes](#anexo-a-links-importantes)
  - [Anexo B: Videos de Exposiciones](#anexo-b-videos-de-exposiciones)
  - [Anexo C: Usuarios de prueba por segmento](#anexo-c-usuarios-de-prueba-por-segmento)

# Student Outcome

El curso contribuye al cumplimiento del Student Outcome ABET:

**ABET – EAC - Student Outcome 3**

**Criterio:** Capacidad de comunicarse efectivamente con un rango de audiencias.

En el siguiente cuadro se describe las acciones realizadas y enunciados de conclusiones por parte del grupo, que permiten sustentar el haber alcanzado el logro del ABET – EAC - Student Outcome 3.


| Criterio específico | Acciones realizadas | Conclusiones |
|---|---|---|
| Comunica oralmente con efectividad a diferentes rangos de audiencia. | **Navarro Aldoradin, Carolina Celeste**<br>**AV1:** Condujo las entrevistas de necesidades con personal de operaciones, calidad y mantenimiento de una empresa de recubrimiento HVOF y con personal de confiabilidad del cliente minero, adaptando el lenguaje técnico del rociado térmico al rol de cada entrevistado; expuso en el video de la entrega el problema, los segmentos y la propuesta de valor.<br>**TB1:** Presentó en el video de exposición la arquitectura de software (C4, bounded contexts y diagramas de clases) para una audiencia técnica y el flujo de la Web Application para una audiencia de negocio; grabó el video de navegación del producto del Sprint 2.<br>**AV2:** Explicó en la exposición el diseño de los Web Services (DDD, seguridad JWT, eventos de dominio entre bounded contexts) y demostró el flujo de extremo a extremo desde el Quick Start hasta el certificado en PDF; grabó su participación en los videos About the Product y About the Team.<br>**TB2:** Presentó en el video About the Product del Sprint 4 el cierre del backlog con el lenguaje de cada audiencia: para el proveedor, la sesión abierta por la telemetría, las alertas y el retorno de campo; para la minera, la vista consolidada, los certificados y el cumplimiento PCR; y para la audiencia técnica, el bounded context Notifications y los eventos de integración.<br><br>**Rivera Aguilar, Scarlet Josefina**<br>**AV1:** Expuso el Lean UX Process (problem statement, assumptions e hipótesis) y el análisis de competidores en el video de la entrega, con ejemplos del dominio minero para una audiencia no especializada.<br>**TB1:** Presentó en el video de exposición el diseño UX/UI (style guidelines, wireframes, mock-ups y prototipo interactivo) explicando las decisiones de diseño a una audiencia mixta.<br>**AV2:** Expuso la nueva identidad visual del Landing Page y de la Web Application (tema, navegación y tablero) y las razones de cada cambio frente a los hallazgos de las entrevistas de validación; participó en el video About the Team.<br>**TB2:** Condujo las entrevistas de validación con participantes de ambos segmentos sobre la Web Application desplegada, moderando las tareas y recogiendo los aspectos más y menos valorados, y grabó los videos About the Product y About the Team del Sprint 4 publicados en el Landing Page 4.0.0. | Las exposiciones por entrega obligaron al equipo a preparar un guion por audiencia: los diagramas de arquitectura se explican con el vocabulario del dominio HVOF cuando el receptor es el usuario del taller y con el vocabulario de DDD cuando el receptor es el docente o un desarrollador. Grabar los videos de exposición y de producto permitió ensayar, cortar y volver a grabar hasta que cada mensaje fuera claro y entrara en el tiempo asignado. Las entrevistas mostraron que la comunicación oral efectiva empieza por escuchar: adaptar las preguntas al rol del entrevistado produjo hallazgos que no se habían previsto en la guía. Al cierre de la entrega final, el equipo es capaz de presentar el mismo producto a una audiencia técnica y a una de negocio sin perder precisión: el video del Sprint 4 recorre las 37 historias cerradas con el lenguaje del proveedor, el de la minera y el del desarrollador. |
| Comunica por escrito con efectividad a diferentes rangos de audiencia. | **Navarro Aldoradin, Carolina Celeste**<br>**AV1:** Redactó la descripción de la startup, los antecedentes y la problemática con la técnica 5W2H, el EventStorming y el lenguaje ubicuo, además de las User Stories con criterios de aceptación en formato Gherkin.<br>**TB1:** Documentó los diagramas de arquitectura (contexto, contenedores, componentes), los diagramas de clases y de base de datos, la gestión de configuración de software (ramas, convenciones y despliegue) y las evidencias de los Sprints 1 y 2 en el informe.<br>**AV2:** Escribió la documentación de los Web Services (README, CHANGELOG, guía de despliegue en Azure paso a paso y documentación OpenAPI con descripciones por endpoint), la sección del Sprint 3 del informe y los mensajes de commit bajo Conventional Commits en inglés.<br>**TB2:** Redactó la sección del Sprint 4 (planning, sprint backlog con estado por tarea, evidencias de desarrollo, servicios y despliegue), reescribió los Sprint Goals en lenguaje de negocio, documentó las releases 1.1.0 a 2.1.1 de los Web Services (CHANGELOG, README, ADR-0012 a ADR-0019, variables de despliegue) y la 3.0.0 de la Web Application, y el Anexo C con los usuarios de prueba por segmento.<br><br>**Rivera Aguilar, Scarlet Josefina**<br>**AV1:** Redactó el Lean UX Process (problem statement, assumptions, hypothesis statements y canvas), el análisis competitivo y las estrategias frente a competidores.<br>**TB1:** Documentó las style guidelines, los wireframes, mock-ups y user flows del Landing Page y de la Web Application, y el registro de entrevistas.<br>**AV2:** Actualizó los mock-ups y el registro de evidencias de las entrevistas de validación en el informe, redactó la documentación de las recetas y los subsistemas en los Web Services y las traducciones EN/ES de la Web Application.<br>**TB2:** Documentó el registro y el análisis de las entrevistas de validación con sus evidencias, el registro de versiones del informe para la entrega final y las notas de la release 4.0.0 del Landing Page. | El informe se escribe para dos lectores a la vez: el docente, que evalúa el proceso, y un futuro integrante o cliente, que necesita entender el producto. Por eso cada artefacto va precedido de un párrafo que explica qué es, cómo se construyó y cómo se lee. Separar los idiomas por audiencia (español en el informe y en las entrevistas; inglés en el código, los commits, la documentación OpenAPI y la interfaz por defecto) evitó ambigüedades y mantuvo la coherencia con la internacionalización del producto. La guía de despliegue y los README permitieron que un integrante repitiera el despliegue sin asistencia, lo que confirma que la comunicación escrita fue efectiva. Al cierre de la entrega final, el equipo mantiene un registro de versiones del informe, un CHANGELOG y un conjunto de ADR por producto que comunican los cambios y sus razones a cualquier lector, y un Anexo de usuarios de prueba que permite a un evaluador recorrer la plataforma sin asistencia. |


# Capítulo I: Introducción
## 1.1. Startup Profile
### 1.1.1. Descripción de la Startup
**InnovaCorp** es una startup tecnológica peruana enfocada en resolver problemas de grandes organizaciones, especialmente del sector Minero e Industrial, de manera ágil e innovadora. Nace de la experiencia directa en planta, donde identificamos que procesos críticos de alta especialización siguen operando con información dispersa, registros manuales y diagnósticos que dependen del conocimiento tácito de pocas personas. Combinamos conocimiento de procesos industriales con desarrollo de software moderno para convertir datos que hoy se pierden en decisiones que evitan fallas y paradas no programadas.

*Misión*
Nuestra misión es brindar a las empresas del sector minero e industrial soluciones tecnológicas que transformen los datos de sus procesos productivos en información accionable, permitiéndoles anticipar fallas, garantizar la trazabilidad de sus operaciones y sostener con evidencia la calidad que sus clientes exigen. Buscamos que ninguna organización dependa del conocimiento tácito ni de registros manuales para tomar decisiones críticas sobre sus procesos.

*Visión*
Ser la plataforma de referencia en Latinoamérica para el monitoreo y la trazabilidad de procesos industriales de alta especialización, reconocida por acercar la analítica de datos a operaciones que históricamente han quedado fuera de la transformación digital, y por convertir cada proceso ejecutado en conocimiento que mejora el siguiente.


### 1.1.2. Perfiles de integrantes del equipo
| Foto de participante                                                    | Nombres y apellidos                | Código de estudiante  | Descripción de carrera                                            | Principales conocimiento técnicos y habilidades                                                                                                                                           |
|:------------------------------------------------------------------------|------------------------------------|-----------------------|-------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <img src="assets/img/1.chapter-i/1.1.startup-profile/1.1.2.team-members-profiles/carolina-navarro.jpeg">  | Carolina Celeste Navarro Aldoradin | u20241b962            | Ingeniería de Software, Universidad Peruana de Ciencias Aplicadas | Cuento con conocimiento del lenguaje Java, C#, C++, Javascript, Python y Ladder. Asimismo, cuento con experiencia en proyectos de integración, monitoreo e IoT en entornos industriales.  |
| <img src="assets/img/1.chapter-i/1.1.startup-profile/1.1.2.team-members-profiles/scarlet-rivera.png"> | Scarlet Josefina Rivera Aguilar    | u20241f577            | Ingeniería de Software, Universidad Peruana de Ciencias Aplicadas | Durante mi formación en Ingeniería de Software, actualmente en quinto ciclo, he desarrollado conocimientos en distintos lenguajes de programación, organización y planificación de proyectos. Asimismo, he participado en proyectos académicos relacionados con el desarrollo de aplicaciones web, diseño de interfaces y elaboración de prototipos. |


## 1.2. Solution Profile

### 1.2.1 Antecedentes y problemática
La minería constituye el principal motor exportador de la economía peruana. Según el Boletín Estadístico Minero del Ministerio de Energía y Minas, las exportaciones de productos mineros totalizaron US$ 62,848 millones durante 2025, un crecimiento de 27.2 % respecto al año anterior, y representaron alrededor del 67.5 % del valor total exportado por el país. Esta magnitud implica que cualquier interrupción en la cadena de operación minera tiene un impacto directo sobre la economía nacional.

Para sostener esa operación, las mineras dependen de componentes sometidos a desgaste abrasivo severo: ejes de bombas de lodo, rodillos, válvulas e impulsores. Una de las tecnologías más empleadas para extender la vida útil de estas piezas es el recubrimiento por proyección térmica de alta velocidad (HVOF, High Velocity Oxygen Fuel), que deposita capas metálicas de alta densidad y resistencia al desgaste. En el Perú, este servicio no lo ejecuta la minera directamente, sino empresas especializadas que operan como proveedores del sector.

La calidad del recubrimiento depende críticamente de los parámetros de proceso. Khan, Shah y Shamim (2019) establecieron que la calidad del recubrimiento HVOF depende en gran medida de las condiciones operativas seleccionadas durante la aplicación, y estudios posteriores confirman que variables como la tasa de alimentación de polvo, la distancia de proyección, la relación combustible-oxígeno y el flujo total de gases inciden directamente sobre propiedades clave como porosidad, dureza y resistencia al desgaste. Fabricantes de equipos advierten que estas variables deben tratarse como parámetros de proceso con valores y tolerancias formalmente definidos, ya que sin ese control la calidad del recubrimiento puede verse afectada de formas inesperadas y costosas.

Pese a ello, el monitoreo en tiempo real del proceso sigue siendo un desafío técnico. Malamousi, Delibasis y Kamnis (2024) señalan que la proyección térmica es difícil de monitorear en tiempo real debido a las altas velocidades y temperaturas involucradas y al movimiento continuo de la pistola o de la pieza, y que los equipos de monitoreo estáticos existentes no logran seguir la antorcha, lo que dificulta asegurar parámetros óptimos de proceso. En paralelo, la literatura reciente sobre Industria 4.0 aplicada a proyección térmica plantea la necesidad de implementar un control de proceso más inteligente que integre datos de sensores con parámetros de máquina, características del material de aporte y métricas de calidad posteriores a la deposición, para cumplir requisitos de confiabilidad y repetibilidad.

En el contexto peruano, los proveedores de recuperación y sus clientes mineros enfrentan cuatro problemas concurrentes.

Primero, pérdida de trazabilidad del proceso. Los parámetros de operación se generan en el PLC de la máquina, pero se conservan en registros locales o en formatos no consultables. Cuando el cliente exige evidencia de que un lote fue recubierto dentro de tolerancias, la empresa carece de un respaldo estructurado que vincule la orden de fabricación (OF) y la orden de trabajo (WO) con las condiciones reales de la sesión de rociado. Esta dependencia de registros dispersos es un problema documentado en la industria: los procesos basados en papel introducen riesgos de lectura errónea, registro inconsistente e información fragmentada, que retrasan la detección y resolución de incidencias.

Segundo, diagnóstico de fallas dependiente de conocimiento tácito. Cuando el equipo se detiene por una falla, como bloqueo del alimentador, sobrepresión de tolva, paro por temporizador, la identificación de la causa raíz depende de la experiencia de pocos técnicos y de la revisión manual de registros crudos. No existe un mecanismo que correlacione automáticamente la falla con el subsistema o parte del sistema HVOF responsable, lo que prolonga el tiempo de diagnóstico y dificulta detectar patrones recurrentes.

Tercero, imposibilidad de análisis retrospectivo contra el PCR. Las piezas recubiertas se entregan con una expectativa de vida útil formalizada en el Planned Component Replacement (PCR). Cuando una pieza retorna del campo antes de alcanzar ese objetivo, no es posible reconstruir con qué parámetros fue recubierta ni determinar si la falla prematura tuvo origen en el proceso de recubrimiento, en el material, o en las condiciones de operación en mina.

Cuarto, ausencia de una vista consolidada del desempeño de los componentes recuperados. Una empresa minera trabaja con varios proveedores de recuperación y recibe de cada uno la evidencia en su propio formato. No dispone de un medio para comparar, con datos, qué proveedor entrega componentes que alcanzan su PCR con mayor frecuencia, ni para registrar de forma estructurada el retorno de campo de cada pieza. Como resultado, las decisiones de renovación o cambio de proveedor se sustentan en percepción y no en evidencia, y el conocimiento sobre el desempeño real de los componentes se dispersa entre hojas de cálculo y correos.

El costo de esta brecha de información es significativo. El reporte True Cost of Downtime de Siemens estima que las 500 mayores empresas del mundo pierden alrededor del 11 % de sus ingresos por paradas no planificadas, equivalente a USD 1.4 billones anuales, y la falla de componentes críticos representa el 45 % de los casos reportados de downtime. En el sector minero específicamente, estimaciones de la industria sitúan el costo promedio de una parada de equipo en torno a US$ 180,000 por incidente.

En síntesis, existe una desconexión entre los datos que la máquina HVOF ya genera y la capacidad de la organización para convertirlos en trazabilidad verificable, diagnóstico oportuno y aprendizaje sobre el desempeño en campo. Reliant se propone cerrar esa brecha mediante una plataforma que capture la telemetría del proceso, la vincule a la orden de trabajo y a la pieza del cliente, con el subsistema o parte del sistema HVOF implicado, y ofrezca al propietario del activo una vista consolidada del cumplimiento de PCR por proveedor, modelo y tipo de componente.

A continuación, se muestra un árbol de problemas que ordena visualmente las causas y efectos del problema mencionados anteriormente.

```mermaid
flowchart BT

classDef efectoFinal fill:#C62828,stroke:#8E0000,stroke-width:2px,color:#FFFFFF
classDef efectoDirecto fill:#EF9A9A,stroke:#C62828,stroke-width:1px,color:#000000
classDef central fill:#FFB300,stroke:#E65100,stroke-width:3px,color:#000000
classDef causaDirecta fill:#90CAF9,stroke:#1565C0,stroke-width:1px,color:#000000
classDef causaRaiz fill:#C8E6C9,stroke:#2E7D32,stroke-width:1px,color:#000000

PC["<b>PROBLEMA CENTRAL</b><br/><br/>Las empresas de servicio de recubrimiento HVOF<br/>no logran convertir los datos que genera el proceso<br/>en trazabilidad verificable, diagnostico oportuno<br/>ni aprendizaje sobre el desempeno en campo"]

CR1["La telemetria del PLC se guarda<br/>en archivos locales no consultables"]
CR2["No existe vinculo entre el dato de proceso<br/>y la OF / WO / cliente / modelo"]
CR3["El registro de la sesion de rociado<br/>se lleva de forma manual o en papel"]

CR4["No hay catalogo formal de reglas<br/>causa-efecto para las fallas"]
CR5["La falla no se correlaciona<br/>con el subsistema o parte del sistema HVOF responsable"]
CR6["El diagnostico exige revision manual<br/>de logs crudos del PLC"]

CR7["El PCR comprometido no se registra<br/>de forma digital ni consultable"]
CR8["El retorno de la pieza desde mina<br/>no se vincula a su sesion de rociado"]

CR9["Las recetas del controlador definen umbrales<br/>de seguridad, pero no la banda de calidad<br/>que exige el cliente"]
CR10["El PLC solo alarma al cruzar el umbral de parada;<br/>una desviacion dentro de ese margen<br/>pasa inadvertida"]
CR11["Cada proveedor entrega su evidencia<br/>en su propio formato"]
CR12["El retorno de campo se registra en hojas<br/>de calculo, sin vinculo con la pieza"]

CD1["<b>C1.</b> Perdida de trazabilidad<br/>del proceso de rociado"]
CD2["<b>C2.</b> Diagnostico de fallas dependiente<br/>del conocimiento tacito de pocas personas"]
CD3["<b>C3.</b> Imposibilidad de analisis retrospectivo<br/>del desempeno en campo contra el PCR"]
CD4["<b>C4.</b> Deteccion tardia de desviaciones<br/>durante la operacion"]
CD5["<b>C5.</b> Sin vista consolidada del desempeno<br/>de componentes por proveedor"]

ED1["<b>E1.</b> Imposible emitir evidencia documentada<br/>de calidad al cliente minero"]
ED2["<b>E2.</b> Tiempo de diagnostico prolongado<br/>ante cada parada del equipo"]
ED3["<b>E3.</b> Fallas recurrentes no detectadas<br/>ni atribuidas a un componente"]
ED4["<b>E4.</b> Piezas recubiertas fuera de tolerancia<br/>sin que se advierta a tiempo"]
ED5["<b>E5.</b> No se puede determinar el origen<br/>de una falla prematura en campo"]
ED6["<b>E6.</b> Decisiones de contrato con proveedores<br/>basadas en percepcion, no en datos"]

EF1["<b>EF1.</b> Paradas no planificadas<br/>y sobrecosto operativo"]
EF2["<b>EF2.</b> Componentes que fallan<br/>antes de alcanzar su PCR"]
EF3["<b>EF3.</b> Perdida de confianza y de contratos<br/>con clientes del sector minero"]
EF4["<b>EF4.</b> El conocimiento del proceso no se acumula:<br/>cada falla se resuelve desde cero"]

CR1 --> CD1
CR2 --> CD1
CR3 --> CD1

CR4 --> CD2
CR5 --> CD2
CR6 --> CD2

CR7 --> CD3
CR8 --> CD3

CR9 --> CD4
CR10 --> CD4

CR11 --> CD5
CR12 --> CD5

PC --> ED6
ED6 --> EF3
ED6 --> EF4

CD1 --> PC
CD2 --> PC
CD3 --> PC
CD4 --> PC
CD5 --> PC

%% Main problem

PC --> ED1
PC --> ED2
PC --> ED3
PC --> ED4
PC --> ED5

ED1 --> EF3
ED2 --> EF1
ED3 --> EF1
ED3 --> EF4
ED4 --> EF2
ED5 --> EF2
ED5 --> EF4
ED4 --> EF3

%% Styles

class PC central
class CD1,CD2,CD3,CD4,CD5 causaDirecta
class CR1,CR2,CR3,CR4,CR5,CR6,CR7,CR8,CR9,CR10,CR11,CR12 causaRaiz
class ED1,ED2,ED3,ED4,ED5,ED6 efectoDirecto
class EF1,EF2,EF3,EF4 efectoFinal
```

### 1.2.2 Lean UX Process.

El Lean UX Process permite a InnovaCorp validar de forma temprana las creencias que sustentan Reliant, evitando construir funcionalidad sobre supuestos no verificados. El proceso parte de un enunciado único del problema para todo el proyecto, del cual se derivan los assumptions organizados en cinco categorías, y de estos, específicamente de los feature assumptions, se formulan los hypothesis statements que el equipo someterá a validación durante los sprints. Se aplica la versión del template Brand new initiative, dado que Reliant no constituye la evolución de un producto existente sino una iniciativa nueva.

#### 1.2.2.1. Lean UX Problem Statements.

Siguiendo la indicación del enunciado, se elabora un único Problem Statement para todo el proyecto, considerando en él ambos segmentos objetivo. Se sigue el template de Lean UX (estado actual, brecha, propuesta, enfoque inicial y criterio de éxito).

| Elemento del template | Enunciado |
|---|---|
| **El estado actual de** | el mercado de recubrimientos industriales por rociado térmico HVOF se ha centrado en entregar el recubrimiento como un servicio físico a clientes mineros y de industria pesada, en la experiencia del operador como mecanismo principal para detectar desviaciones del proceso y en flujos de trabajo donde los parámetros generados por el PLC de la máquina permanecen en registros locales que nunca se vinculan con la orden de trabajo, el componente del cliente ni su vida útil esperada. |
| **Lo que los productos y servicios existentes no logran resolver es** | la brecha entre la telemetría que el equipo HVOF ya produce y la capacidad de la organización para convertirla en trazabilidad verificable, en un diagnóstico oportuno de fallas que señale el subsistema o la parte específica del sistema HVOF involucrada, y en aprendizaje retrospectivo sobre cómo se desempeñan realmente en campo los componentes recubiertos frente a su objetivo de Planned Component Replacement (PCR). |
| **Nuestro producto o servicio abordará esta brecha** | con una plataforma web que ingesta la telemetría del proceso de rociado en tiempo real a través de un RESTful API, vincula cada sesión de rociado con su orden de fabricación (OF), orden de trabajo (WO), cliente y modelo de componente, genera alertas cuando los parámetros salen de la banda de calidad definida en la receta cargada para ese componente, incluso cuando el PLC no ha disparado ninguna alarma en sus propios umbrales de advertencia o de parada, aplica un catálogo configurable de reglas causa-efecto para identificar el subsistema o la parte probablemente involucrada en una falla, y registra el retorno de campo de cada componente para compararlo con su PCR. |
| **Nuestro enfoque inicial será** | los proveedores especializados de servicios de recubrimiento HVOF (Recuperation Suppliers) que operan en el Perú, atienden a clientes mineros y deben demostrar la calidad de su proceso; y, de forma secundaria, las propias empresas mineras (Asset Owners), que reciben los componentes recuperados, conocen su desempeño real en campo y necesitan una vista consolidada del cumplimiento del PCR de todos sus proveedores de recubrimiento. |
| **Sabremos que tenemos éxito cuando veamos** | a los proveedores de servicios de recubrimiento emitiendo evidencia de calidad generada por la plataforma para al menos el 80 % de sus órdenes de trabajo entregadas, una reducción de al menos el 40 % en el tiempo necesario para determinar la causa probable de una parada del equipo y al menos el 60 % de los componentes retornados con su vida útil en campo registrada y comparada contra su objetivo de PCR dentro de la plataforma. |


#### 1.2.2.2. Lean UX Assumptions.

A continuación se enumeran las creencias resultantes de la sesión de discusión del equipo, organizadas según los cinco tipos de assumptions establecidos en Lean UX. Estos enunciados constituyen creencias, no preguntas de discusión.

**Business Assumptions**

1. Creemos que existe en el Perú un número suficiente de empresas de servicio especializado en recubrimiento HVOF y de empresas mineras que reciben componentes recuperados de múltiples proveedores como para sostener un modelo de suscripción B2B con dos planes.
2. Creemos que la presión por trazabilidad proviene del cliente final (minera) y se transfiere contractualmente al proveedor de recubrimiento, lo que convierte la evidencia de proceso en un requisito comercial y no en una mejora opcional.
3. Creemos que los proveedores de recuperación están dispuestos a pagar una suscripción mensual por sistema HVOF monitoreado, y las mineras una suscripción por volumen de componentes bajo seguimiento, siempre que el costo sea marginal frente al de una parada no planificada o de una falla prematura en campo.
4. Creemos que Innovacorp puede construir y operar la plataforma con tecnologías open source (Spring Boot, Angular, MySQL) sin incurrir en costos de licenciamiento que comprometan el margen.
5. Creemos que la integración con el equipo HVOF puede realizarse mediante un gateway que exponga la telemetría vía API REST, sin requerir modificar el PLC ni el software del fabricante del equipo.
6. Creemos que el conocimiento del dominio industrial que posee el equipo constituye una barrera de entrada frente a competidores de software genérico de mantenimiento.
7. Creemos que las mineras pagarán por una vista consolidada del desempeño de sus componentes recuperados porque ningún proveedor individual puede ofrecerles la comparación entre proveedores.

**Business Outcome Assumptions**
1. Creemos que el éxito se evidenciará en la cantidad de órdenes de trabajo cerradas en la plataforma con certificado de calidad emitido.
2. Creemos que el éxito se evidenciará en la reducción del tiempo promedio entre la ocurrencia de una falla y la identificación de su causa probable.
3. Creemos que el éxito se evidenciará en la tasa de renovación de la suscripción al término del primer año.
4. Creemos que el éxito se evidenciará en el número de componentes retornados de campo cuyo desempeño real fue registrado y contrastado contra su PCR.
5. Creemos que el éxito se evidenciará en la cantidad de sesiones de rociado registradas por mes y por sistema HVOF, como indicador de adopción sostenida.
6. Creemos que el éxito se evidenciará en la reducción del número de reclamos de clientes por fallas prematuras que no pudieron ser explicadas.
7. Creemos que el éxito se evidenciará en el número de organizaciones Asset Owner que consultan el reporte de cumplimiento de PCR por proveedor para sustentar una decisión contractual.

**User Assumptions**
1. Creemos que el usuario principal del segmento de empresas de servicio es el Ingeniero de Calidad o Jefe de Procesos, responsable de que el recubrimiento cumpla las especificaciones acordadas con el cliente.
2. Creemos que el usuario principal del segmento Asset Owner es el Ingeniero de Confiabilidad o Planner de Mantenimiento de la minera, responsable de la vida útil de los componentes en operación, con el Analista de Compras como usuario secundario para la evaluación de proveedores.
3. Creemos que el operador de la cabina de rociado es un usuario secundario que interactúa con la plataforma principalmente para iniciar y cerrar sesiones, y para atender alertas.
4. Creemos que los perfiles de ambos segmentos poseen alta competencia en el dominio industrial pero competencia media en herramientas de software, por lo que la curva de aprendizaje debe ser mínima.
5. Creemos que estos usuarios acceden a la plataforma principalmente desde computadores de escritorio en oficina o taller, y de forma secundaria desde dispositivos móviles para consultar alertas.
6. Creemos que el técnico de mantenimiento no requiere que el sistema le indique qué hacer, sino dónde mirar: qué subsistema o parte del sistema HVOF responsable está implicado en la falla.

**User Outcome and Benefit Assumptions**
1. Creemos que el Ingeniero de Calidad busca poder respaldar ante su cliente que un lote fue recubierto dentro de tolerancias, sin depender de reconstruir información desde registros dispersos.
2. Creemos que el Supervisor de Mantenimiento de máquina busca reducir el tiempo que dedica a determinar por qué se detuvo el sistema HVOF.
3. Creemos que ambos perfiles buscan anticipar fallas recurrentes antes de que impacten una ventana de producción comprometida.
4. Creemos que el usuario obtiene valor al poder responder, frente a una falla prematura en campo, si el origen estuvo en el proceso de recubrimiento o fue ajeno a él.
5. Creemos que el usuario valora que el conocimiento sobre fallas quede registrado en el sistema y no dependa de la permanencia de un especialista en la organización.
6. Creemos que el operador obtiene valor al ser advertido de una desviación mientras la sesión está en curso, y no al finalizarla.
7. Creemos que el Ingeniero de Confiabilidad de la minera obtiene valor al registrar el retorno de campo de cada componente en un solo lugar y saber de inmediato si alcanzó su PCR.
8. Creemos que el Analista de Compras obtiene valor al comparar proveedores con datos de cumplimiento de PCR en lugar de con percepción.

**Feature Assumptions**
1. Creemos que un endpoint REST de ingesta de telemetría que registre las lecturas de proceso durante la sesión de rociado permitirá conservar el dato que hoy se pierde.
2. Creemos que vincular cada sesión de rociado con su OF, WO, cliente y modelo de componente permitirá reconstruir la historia completa de cualquier pieza.
3. Creemos que definir recetas por sistema HVOF con setpoints y bandas de umbral (calidad, advertencia y parada), vinculadas a los tipos y modelos de componente a los que aplican, permitirá detectar desviaciones de calidad que el PLC no alarma y advertir cuando la receta cargada no corresponde al componente de la orden.
4. Creemos que un módulo de alertas en tiempo real notificará al responsable en el momento en que la desviación ocurre.
5. Creemos que un catálogo configurable de reglas causa-efecto que identifique el subsistema o parte del sistema HVOF sospechoso reducirá el tiempo de diagnóstico.
6. Creemos que la detección de patrones recurrentes de falla por subsistema o parte permitirá anticipar problemas antes de que provoquen una parada mayor.
7. Creemos que la generación exportable de certificados de calidad por orden de trabajo permitirá entregar evidencia documentada al cliente.
8. Creemos que el registro de vida útil en campo contrastado contra el PCR comprometido permitirá evaluar el desempeño real del recubrimiento a lo largo del tiempo.
9. Creemos que reportes de tasa de falla y cumplimiento de PCR agrupados por proveedor, cliente, modelo y tipo de componente revelarán patrones que hoy no son visibles para la organización.
10. Creemos que una vista consolidada de todos los componentes recuperados de una minera, sin importar qué proveedor los trabajó, eliminará el cruce manual de información entre formatos distintos.
11. Creemos que plantillas de reporte personalizables con logo, layout, variables, tipos de vista y unidades, compartibles dentro de la organización, harán que los reportes se adopten en lugar de rehacerse en Excel.

### 1.2.2.3. Lean UX Hypothesis Statements.

Se formula un hypothesis statement por cada feature assumption enunciado en la sección anterior, siguiendo el template de Lean UX: *Creemos que lograremos [resultado de negocio] si [usuario] alcanza [beneficio] con [feature]*. Todos los enunciados se presentan con el mismo formato.

| # | Hypothesis Statement | Creemos que lograremos | Si | Alcanzan | Con |
|---|---|---|---|---|---|
| 01 | Ingesta de telemetría de proceso | un aumento en el número de sesiones de rociado con registros completos de proceso almacenados en la plataforma | los Ingenieros de Calidad de los Recuperation Suppliers y los Ingenieros de Confiabilidad de los Asset Owners | un registro permanente y consultable de las condiciones en que se ejecutó cada sesión de rociado | un endpoint RESTful de ingesta de telemetría que registra las lecturas del proceso durante toda la sesión de rociado. |
| 02 | Vinculación de la sesión con OF, WO, cliente y modelo | un aumento en el porcentaje de órdenes de trabajo que pueden trazarse por completo desde el cliente hasta las condiciones del proceso | los Ingenieros de Calidad de los proveedores de servicios de recubrimiento HVOF | la capacidad de reconstruir bajo demanda el historial completo de cualquier componente recubierto | la vinculación de cada sesión de rociado con su orden de fabricación, orden de trabajo, cliente y modelo de componente. |
| 03 | Recetas y bandas de umbral | una reducción de los componentes recubiertos fuera de la banda de calidad sin ser detectados y de las sesiones ejecutadas con la receta equivocada | los Ingenieros de Calidad y los Operadores de la cabina de rociado | la identificación automática de condiciones fuera de tolerancia sin depender de una supervisión manual continua | recetas por sistema que definen setpoints y bandas de umbral vinculadas a los tipos y modelos de componente aplicables, con clasificación automática de cada lectura por banda y advertencias de receta incorrecta. |
| 04 | Alertas en tiempo real | una reducción del tiempo promedio entre una desviación del proceso y la respuesta del responsable | los Operadores de la cabina de rociado y los Supervisores de Mantenimiento | conocer una desviación mientras la sesión sigue en curso y no después de terminarla | un módulo de alertas en tiempo real que notifica al usuario responsable cuando se detecta una desviación o una falla. |
| 05 | Diagnóstico asistido por reglas causa-efecto | una reducción de al menos el 40 % en el tiempo necesario para determinar la causa probable de una parada del equipo | los Supervisores de Mantenimiento y los técnicos de mantenimiento | un diagnóstico que señala el subsistema o la parte específica del sistema HVOF involucrada, en lugar de un código de falla sin contexto | un catálogo configurable de reglas causa-efecto que correlaciona la falla con un subsistema o una parte sospechosa. |
| 06 | Detección de patrones recurrentes de falla | una reducción de las paradas no planificadas durante las ventanas de producción comprometidas | los Supervisores de Mantenimiento de los Recuperation Suppliers | visibilidad temprana de las partes del sistema HVOF que fallan de forma repetida | la detección automática de patrones recurrentes de falla agrupados por subsistema, parte y sistema HVOF. |
| 07 | Certificados de calidad por orden de trabajo | evidencia de calidad generada por la plataforma para al menos el 80 % de las órdenes de trabajo entregadas | los Ingenieros de Calidad de los proveedores de servicios de recubrimiento HVOF | la capacidad de entregar a sus clientes mineros una prueba documentada de que el lote fue recubierto dentro de tolerancias | la generación de certificados de calidad exportables por orden de trabajo. |
| 08 | Registro de vida útil contra PCR | la vida útil en campo registrada y comparada contra el PCR para al menos el 60 % de los componentes retornados | los Ingenieros de Confiabilidad de los Asset Owners y los Ingenieros de Calidad de los Recuperation Suppliers | la capacidad de determinar si una falla prematura en campo se originó en el proceso de recubrimiento o fuera de él | el registro de la vida útil en campo contrastado con el objetivo de Planned Component Replacement comprometido. |
| 09 | Reportes de tasa de falla por cliente y modelo | un aumento en el número de decisiones de mejora de proceso sustentadas en evidencia histórica | los Ingenieros de Confiabilidad y los Analistas de Compras de los Asset Owners, y los Ingenieros de Calidad de los Recuperation Suppliers | visibilidad de patrones de falla que no se observan desde órdenes de trabajo individuales | reportes de tasa de falla y de cumplimiento del PCR agrupados por proveedor, cliente, modelo de máquina y tipo de componente. |
| 10 | Vista consolidada multiproveedor | la adopción del plan Asset Owner por parte de las empresas mineras | los Ingenieros de Confiabilidad y los Analistas de Compras de los Asset Owners | una vista única de cada componente recuperado en operación, sin importar qué proveedor lo recuperó | una vista consolidada de componentes vinculada al certificado de calidad y al registro de retorno de campo de cada proveedor. |
| 11 | Plantillas de reporte personalizables | un aumento de los reportes generados y compartidos desde la plataforma en lugar de reconstruidos en hojas de cálculo | los Ingenieros de Calidad y los Ingenieros de Confiabilidad | reportes que llevan la identidad de su organización y muestran solo las variables, vistas y unidades que necesitan | plantillas de reporte personalizables que pueden compartirse dentro de la organización. |


### 1.2.2.4. Lean UX Canvas.
A continuación, se presenta el Lean UX Canvas (versión 2 de Jeff Gothelf) elaborado por el equipo. Este artefacto consolida el problema de negocio, los resultados esperados, los usuarios, los beneficios, las soluciones propuestas y las hipótesis del proyecto Reliant. Asimismo, las secciones 7 y 8 establecen las prioridades de aprendizaje y el trabajo mínimo necesario para validar los supuestos durante el primer ciclo de experimentación.

**1. Business Problem**
Las organizaciones que operan procesos de recubrimiento térmico HVOF generan información relevante durante cada sesión de rociado mediante el PLC del equipo. Sin embargo, estos datos permanecen frecuentemente en registros locales, archivos aislados o formatos manuales que no se encuentran vinculados con la orden de fabricación (OF), la orden de trabajo (WO), el componente, la receta utilizada ni su desempeño posterior en campo.
Esta situación limita la trazabilidad del proceso, dificulta demostrar que un componente fue recubierto dentro de las condiciones establecidas y obliga a reconstruir manualmente la información cuando ocurre una falla o un reclamo. Asimismo, el diagnóstico de fallas depende en gran medida del conocimiento tácito de técnicos experimentados y de la revisión manual de registros del controlador.
En consecuencia, el problema de negocio identificado es que las organizaciones que operan procesos HVOF no logran transformar los datos generados durante el proceso en trazabilidad verificable, diagnóstico oportuno y conocimiento reutilizable que contribuya a mejorar futuras operaciones.
  
**2. Business Outcomes**
Los resultados de negocio que se esperan alcanzar mediante Reliant son los siguientes:

- Incrementar el porcentaje de órdenes de trabajo cuyo proceso puede reconstruirse completamente desde la recepción del componente hasta las condiciones reales de su sesión de rociado.
- Lograr que al menos el 80 % de las órdenes de trabajo entregadas cuenten con evidencia de calidad generada desde la plataforma.
- Reducir al menos en un 40 % el tiempo requerido para determinar la causa probable de una parada del sistema HVOF.
- Lograr que al menos el 60 % de los componentes retornados tengan su vida útil registrada y comparada con su Planned Component Replacement (PCR).
- Incrementar la cantidad de sesiones de rociado registradas por sistema HVOF como indicador de adopción sostenida.
- Reducir la dependencia del conocimiento tácito mediante el registro estructurado de fallas, causas y acciones correctivas.
- Favorecer la continuidad del uso de la plataforma mediante la renovación de suscripciones y el uso recurrente de reportes y certificados.
**3. Users**
Reliant está dirigido principalmente a organizaciones que operan procesos de recubrimiento térmico HVOF.
Segmento principal: empresas de servicio especializado en recubrimiento HVOF
Son organizaciones que realizan procesos de recuperación de componentes para terceros y necesitan demostrar que el recubrimiento fue ejecutado dentro de las condiciones acordadas con sus clientes. Sus principales usuarios son:
- Ingeniero de Calidad o Jefe de Procesos.
- Supervisor de Mantenimiento.
- Supervisor de Operaciones.
- Operador HVOF.
- Técnico de mantenimiento.
Segmento secundario: plantas industriales con línea de recubrimiento HVOF in-house
Son organizaciones que utilizan equipos HVOF como parte de sus procesos internos de mantenimiento y cuya principal necesidad es asegurar la disponibilidad y confiabilidad del equipo. Sus principales usuarios son:
Jefe o Supervisor de Mantenimiento.
- Ingeniero de Confiabilidad.
- Técnico de mantenimiento.
- Planner de mantenimiento.

En ambos segmentos, los usuarios poseen un alto conocimiento del entorno industrial, pero presentan una competencia digital media. Por ello, requieren una plataforma de baja complejidad de uso y con una curva de aprendizaje reducida.
**4. User Outcomes and Benefits**
Los principales resultados y beneficios esperados por los usuarios son los siguientes:

- Ingeniero de Calidad: disponer de evidencia verificable de que un componente fue recubierto dentro de las condiciones establecidas, sin tener que reconstruir la información desde registros dispersos.
- Supervisor de Mantenimiento: reducir el tiempo necesario para identificar el subsistema o la parte del sistema HVOF posiblemente responsable de una falla.
- Operador HVOF: recibir alertas durante la ejecución de una sesión cuando un parámetro se desvía de la banda definida por la receta.
- Ingeniero de Confiabilidad: relacionar el desempeño real del componente en campo con su historial de recuperación y con el PCR establecido.
- Organización: conservar el conocimiento generado durante cada falla, evitando que dependa exclusivamente de la experiencia de determinados especialistas.
**5. Solutions**
A partir de los problemas y necesidades identificados, se proponen las siguientes soluciones:

- Capturar automáticamente la telemetría generada por los controladores del sistema HVOF mediante una API REST.
- Vincular cada sesión de rociado con la OF, WO, cliente, componente, modelo, sistema HVOF y receta utilizada.
- Definir recetas con valores nominales y bandas de advertencia y parada.
- Clasificar automáticamente las lecturas según las bandas establecidas en la receta.
- Generar alertas en tiempo real ante desviaciones de parámetros o fallas críticas.
- Proporcionar diagnóstico asistido mediante reglas causa-efecto para identificar el subsistema o la parte posiblemente responsable.
- Detectar patrones recurrentes de falla.
- Generar certificados de calidad y reportes de sesiones.
- Registrar la vida útil alcanzada por los componentes y compararla con su PCR.
- Consultar históricos de sesiones, fallas y desempeño de componentes.
- Crear plantillas de reportes personalizables según las necesidades de cada organización.
 
**6. Hypotheses**
Las principales hipótesis que sustentan la propuesta de Reliant son las siguientes:

- H1. Trazabilidad del proceso. Creemos que aumentará el porcentaje de órdenes completamente trazables si los Ingenieros de Calidad pueden reconstruir el historial de cada componente mediante la vinculación de la sesión de rociado con su OF, WO, cliente y modelo.
- H2. Control de desviaciones. Creemos que disminuirán los componentes recubiertos fuera de las condiciones esperadas si los operadores reciben alertas cuando las lecturas abandonan las bandas definidas por la receta durante la sesión.
- H3. Diagnóstico de fallas. Creemos que el tiempo requerido para determinar la causa probable de una parada se reducirá al menos en un 40 % si los Supervisores de Mantenimiento reciben una sugerencia del subsistema o parte posiblemente involucrada mediante reglas causa-efecto.
- H4. Evidencia de calidad. Creemos que al menos el 80 % de las órdenes entregadas podrán contar con evidencia de calidad generada por la plataforma si los datos del proceso se almacenan y relacionan automáticamente con la orden correspondiente.
- H5. Seguimiento contra PCR. Creemos que al menos el 60 % de los componentes retornados podrán registrar su vida útil y contrastarla con su PCR si el historial del componente se encuentra centralizado en la plataforma.
- H6. Gestión del conocimiento. Creemos que se reducirá la dependencia del conocimiento tácito si las fallas, causas confirmadas y acciones correctivas permanecen registradas y disponibles para futuros casos similares.

**7. What Is the Most Important Thing We Need to Learn First?**
La principal incertidumbre que el equipo debe validar es si la falta de trazabilidad, la dificultad para reconstruir información histórica y la dependencia del conocimiento de especialistas representan problemas suficientemente relevantes para justificar la adopción de Reliant dentro del flujo de trabajo de las organizaciones que operan HVOF.

Durante el primer ciclo de validación se debe comprobar principalmente:

- Si los usuarios necesitan recuperar información de sesiones anteriores ante reclamos, auditorías o fallas.
- Si la búsqueda y reconstrucción manual de esta información representa actualmente un esfuerzo significativo.
- Si el diagnóstico de fallas depende de pocos especialistas y de la revisión manual de registros.
- Si los usuarios consideran útil recibir alertas durante la ejecución de la sesión.
- Si la vinculación entre telemetría, OF, WO y componente genera un valor suficiente frente al proceso actual.
- Si la integración con los controladores existentes puede realizarse sin modificar directamente el PLC.

**8. What Is the Least Amount of Work We Need to Do to Learn the Next Most Important Thing?**
Para validar las hipótesis de mayor riesgo no es necesario desarrollar todas las funcionalidades de Reliant. El equipo puede implementar inicialmente un MVP que permita:

- Registrar un componente y una orden de trabajo.
- Asociar una sesión de rociado con su OF y WO.
- Recibir datos históricos, reales o simulados del controlador.
- Visualizar los principales parámetros del proceso.
- Comparar las lecturas con las bandas definidas en una receta.
- Generar una alerta básica ante una desviación.
- Consultar el historial de una sesión vinculada al componente.
- Simular un caso de falla e indicar el subsistema o parte posiblemente responsable.
- Generar una evidencia básica del proceso registrado.

Este MVP deberá ser presentado a representantes de los segmentos definidos con el propósito de observar si pueden comprender el flujo, encontrar la información requerida y determinar si la solución aporta valor frente al proceso actual.


Los resultados obtenidos permitirán validar o rechazar las principales hipótesis antes de continuar con funcionalidades de mayor complejidad, como análisis históricos avanzados, detección de patrones recurrentes, seguimiento detallado del PCR y personalización completa de reportes.
## 1.3. Segmentos objetivo.

Reliant se dirige a organizaciones que **operan** un proceso de recubrimiento térmico HVOF, no a quienes consumen sus resultados. Esta distinción es determinante: las empresas mineras son las que exigen la garantía de vida útil y las que sufren el costo de una falla prematura, pero no operan equipos HVOF ni serían las usuarias directas de la plataforma. Actúan como la fuente de presión contractual que motiva la adquisición del producto, no como segmento de usuario. En consecuencia, se han definido dos segmentos objetivo diferenciados por el **tipo de operación** que realizan y no por su tamaño, ya que es el tipo de operación—servicio a terceros frente a operación interna, el que genera necesidades y motivaciones de compra distintas.



### Contexto de mercado

La minería constituye el principal motor exportador de la economía peruana. Según el Boletín Estadístico Minero del Ministerio de Energía y Minas, las exportaciones de productos mineros totalizaron **US$ 62,848 millones durante 2025**, un crecimiento de **27.2 %** respecto al año anterior, y representaron alrededor del **67.5 %** del valor total exportado por el país (MINEM, 2026). A octubre de 2025 existían en el Perú **19,151 titulares mineros** con derechos sobre **55,783 concesiones** (CooperAcción, 2025), lo que dimensiona la escala de la actividad que demanda servicios de mantenimiento y recuperación de componentes.

El ecosistema de proveedores que atiende a este sector tiene además una trayectoria de crecimiento proyectada. De acuerdo con estimaciones de la Sociedad Nacional de Industrias, el aporte de los proveedores mineros al PBI nacional se sitúa actualmente entre **3.5 % y 3.8 %**, y podría alcanzar hasta el **12 % para 2030** si se ejecuta la cartera de proyectos mineros estimada en **US$ 52,000 millones** (Energiminas, 2025).

El costo del problema que Reliant atiende también está documentado. El reporte *True Cost of Downtime* de Siemens estima que las 500 mayores empresas del mundo pierden alrededor del **11 % de sus ingresos** por paradas no planificadas, y la falla de componentes críticos representa el **45 %** de los casos reportados de downtime. En el sector minero específicamente, estimaciones de la industria sitúan el costo promedio de una parada de equipo en torno a **US$ 180,000 por incidente** (Innovapptive, 2024).

---

### Segmento 1: Recuperation Supplier — Empresas de servicio especializado en recubrimiento HVOF

**Descripción**

Empresas que recuperan componentes de terceros mediante recubrimiento térmico HVOF, operando uno o más sistemas HVOF y atendiendo simultáneamente a varios clientes industriales, principalmente del sector minero. Su negocio depende de la capacidad de demostrar que el recubrimiento se ejecutó dentro de la especificación acordada, ya que el cliente vincula la vida útil esperada de la pieza (PCR) a la calidad del proceso. En el mercado peruano este segmento es reducido y altamente especializado: pocos actores, contratos de alto valor y fuerte dependencia de la reputación técnica.

**Características demográficas y organizacionales**

| Variable | Descripción |
|---|---|
| Tipo de organización | Empresa de servicios industriales / metalmecánica especializada, o división de recuperación de componentes de un distribuidor de maquinaria pesada |
| Tamaño | Mediana y gran empresa; entre 50 y 500 colaboradores en la unidad de recuperación |
| Ubicación | Lima Metropolitana y Callao (zonas industriales), con presencia comercial en regiones mineras (Arequipa, Cajamarca, Áncash, Junín) |
| Sector económico | Servicios de mantenimiento y recuperación de componentes industriales |
| Clientes principales | Empresas mineras de gran y mediana minería, oil & gas, generación eléctrica |
| Antigüedad | Organizaciones consolidadas, típicamente con más de 10 años de operación |
| Nivel de digitalización | Medio; cuentan con ERP administrativo, pero los datos de proceso permanecen en el controlador del sistema HVOF, en registros locales o en papel |
| Plan de suscripción | **Operator**, por sistema HVOF monitoreado |

**Perfil del usuario dentro de la organización**

| Variable | Descripción |
|---|---|
| Rol principal | Ingeniero de Calidad e Investigación (define recetas y PCR, emite certificados) |
| Roles secundarios | Supervisor de operación (órdenes de recuperación, cierre y entrega), Supervisor de mantenimiento de máquina (sistema HVOF, subsistemas, tags, diagnóstico de fallas), Operador HVOF (sesiones de rociado, alertas) |
| Edad | 28 a 50 años |
| Formación | Ingeniería Mecánica, Metalúrgica, Industrial o de Materiales; personal técnico con formación en institutos tecnológicos |
| Competencia en el dominio | Alta |
| Competencia digital | Media; usuario habitual de hojas de cálculo y ERP, no de herramientas analíticas |
| Dispositivo de preferencia | Computador de escritorio o laptop en oficina y taller; móvil para consulta de alertas |
| Idioma de trabajo | Español, con manejo de terminología técnica en inglés |

**Motivación de compra**

Este segmento adquiere Reliant porque **sin trazabilidad no puede sostener la garantía que sus clientes le exigen** y porque **cada parada del sistema HVOF se diagnostica desde cero**. La presión es comercial y operativa a la vez: la incapacidad de entregar evidencia documentada del proceso compromete la renovación de contratos con clientes mineros que auditan a sus proveedores, y el diagnóstico dependiente de pocos especialistas prolonga cada parada.

---

### Segmento 2: Asset Owner — Empresas mineras propietarias de los componentes recuperados

**Descripción**

Empresas mineras que envían a recuperar componentes críticos de su flota (front rods, cylinder blocks, ejes, impulsores) a uno o más proveedores de recubrimiento y los reincorporan a la operación con una expectativa de vida útil formalizada en el PCR. Hoy reciben de cada proveedor la evidencia en su propio formato, registran el retorno de campo en hojas de cálculo y evalúan a los proveedores por percepción. Su interés en la plataforma no es operar el proceso HVOF, sino disponer de una **vista consolidada del desempeño de sus componentes recuperados, sin importar qué proveedor los trabajó**, y contrastar ese desempeño contra el PCR comprometido. En el Perú este segmento está formado por operaciones de gran y mediana minería como Cerro Verde, Chinalco o Las Bambas, que concentran el volumen de componentes recuperados del país.

**Características demográficas y organizacionales**

| Variable | Descripción |
|---|---|
| Tipo de organización | Empresa minera de gran o mediana minería, con área de mantenimiento y confiabilidad propia |
| Tamaño | Gran empresa; más de 1,000 colaboradores |
| Ubicación | Regiones mineras del Perú (Arequipa, Junín, Apurímac, Áncash, Cajamarca, Moquegua) con oficinas corporativas en Lima |
| Sector económico | Minería metálica |
| Relación con el proceso | Cliente del servicio de recuperación; trabaja con dos o más proveedores en paralelo |
| Nivel de digitalización | Alto; cuentan con SAP PM o CMMS para gestión de mantenimiento, sin integración con la evidencia de proceso que entrega el proveedor |
| Plan de suscripción | **Asset Owner**, por volumen de componentes bajo seguimiento |

**Perfil del usuario dentro de la organización**

| Variable | Descripción |
|---|---|
| Rol principal | Ingeniero de Confiabilidad / Planner de Mantenimiento (registra el retorno de campo, consulta certificados y cumplimiento de PCR) |
| Roles secundarios | Analista de compras o contratos (evalúa y compara proveedores), Jefe de Mantenimiento |
| Edad | 30 a 55 años |
| Formación | Ingeniería Mecánica, Industrial o de Minas; especialización en confiabilidad o gestión de activos |
| Competencia en el dominio del spray | Baja a media; conocen el componente y su desempeño, no el proceso de recubrimiento |
| Competencia digital | Alta; usuarios habituales de SAP PM, CMMS y herramientas de análisis |
| Dispositivo de preferencia | Computador de escritorio en oficina de mantenimiento o corporativa; móvil o tablet en campo |
| Idioma de trabajo | Español, con manejo de terminología técnica en inglés |

**Motivación de compra**

Este segmento adquiere Reliant porque **una falla prematura de un componente recuperado cuesta más que cualquier suscripción** y porque **ningún proveedor individual puede ofrecerle la comparación entre proveedores**. La presión es económica y contractual: necesita sustentar con datos la renovación o el cambio de un proveedor, saber si una falla prematura tuvo origen en el recubrimiento, y eliminar el cruce manual de evidencias en formatos distintos.

---

### Síntesis comparativa

| Criterio | Segmento 1: Recuperation Supplier | Segmento 2: Asset Owner |
|---|---|---|
| Rol en la cadena | Ejecuta la recuperación | Recibe y opera el componente recuperado |
| Quién decide la compra | Gerencia General / Gerencia de Operaciones del proveedor | Gerencia de Mantenimiento / Confiabilidad de la minera |
| Dolor principal | Pérdida de contratos por falta de evidencia de calidad; paradas del sistema HVOF diagnosticadas desde cero | Fallas prematuras sin explicación; evaluación de proveedores por percepción |
| Usuario primario | Ingeniero de Calidad e Investigación | Ingeniero de Confiabilidad / Planner |
| Prioridad de features | Recetas y bandas de umbral, trazabilidad OF/WO, diagnóstico por subsistema y parte, certificados de calidad | Vista consolidada multi-proveedor, retorno de campo contra PCR, cumplimiento de PCR por proveedor, consulta de certificados |
| Plan y unidad de cobro | Operator, por sistema HVOF monitoreado | Asset Owner, por componentes bajo seguimiento |
| Presencia en Perú | Nicho concentrado, pocos actores | Gran y mediana minería, alto volumen de componentes |
| Rol en la estrategia | Segmento de entrada: genera los datos | Segmento de consolidación: genera la demanda de evidencia |

Ambos segmentos comparten la cadena de trazabilidad de la plataforma: la sesión de rociado que registra el proveedor es la misma que sustenta el certificado que consulta la minera, y el retorno de campo que registra la minera es el que permite al proveedor explicar una falla prematura. Esta dependencia mutua es la que sostiene el modelo de dos planes y justifica el orden de entrada al mercado: primero el Recuperation Supplier, cuyo dolor es más agudo y cuya adopción alimenta de datos la plataforma, y sobre esa base el Asset Owner, para quien el valor crece con cada proveedor incorporado.
# Capítulo II: Requirements Elicitation & Analysis
## 2.1. Competidores.

El dominio del monitoreo de procesos de recubrimiento térmico presenta una particularidad competitiva relevante: **no existe actualmente un producto de software SaaS que cubra de extremo a extremo la trazabilidad del proceso HVOF vinculada a la orden de trabajo y al desempeño en campo del componente**. La oferta existente se concentra en dos extremos del espectro. Por un lado, fabricantes de sensórica industrial especializada que resuelven la medición del proceso con hardware propietario de alto costo, sin capa de gestión ni trazabilidad documental. Por otro, plataformas genéricas de MES, QMS y CMMS que resuelven la trazabilidad y la gestión de mantenimiento, pero desconocen por completo el dominio del thermal spray y no interpretan sus parámetros ni sus modos de falla.

Reliant se ubica deliberadamente en el espacio intermedio. Por ello, el análisis considera dos competidores directos —empresas que ofrecen monitoreo específico de procesos de thermal spray, y un competidor indirecto, plataforma de trazabilidad industrial genérica con oferta parcialmente similar—, conforme a lo establecido en el enunciado del proyecto.

| # | Competidor | Tipo | Origen | Naturaleza de la oferta |
|---|---|---|---|---|
| C1 | **Tecnar Automation** (Accuraspray 4.0 / DPV evolution) | Directo | Canadá | Sensórica en línea para monitoreo de pluma y partículas en vuelo |
| C2 | **Oerlikon Metco** (sistemas de control de proceso) | Directo | Suiza | Fabricante de equipos HVOF con software de control y hojas de parámetros |
| C3 | **DELMIAWorks** (Dassault Systèmes) | Indirecto | Francia / EE. UU. | MES/QMS con trazabilidad de manufactura genérica |

### 2.1.1. Análisis competitivo.

#### Competitive Analysis Landscape

**¿Por qué llevar a cabo este análisis?**

> Determinar si existe en el mercado una solución que resuelva simultáneamente la trazabilidad del proceso HVOF vinculada a la orden de trabajo, el diagnóstico de fallas orientado al subsistema o parte del sistema HVOF responsable, el contraste del desempeño en campo contra el PCR y la comparación entre proveedores de recuperación desde el lado del propietario del activo; e identificar en qué medida las alternativas actuales resultan accesibles para empresas de recubrimiento peruanas de tamaño mediano y para sus clientes mineros. El objetivo es validar que existe un espacio no atendido y establecer sobre qué dimensiones Reliant puede sostener una ventaja competitiva defendible.

| | **InnovaCorp — Reliant** | **C1. Tecnar Automation** | **C2. Oerlikon Metco** | **C3. DELMIAWorks** |
|---|---|---|---|---|
| **PERFIL** | | | | |
| Overview | Startup peruana que ofrece una plataforma web SaaS para monitoreo, trazabilidad y diagnóstico de procesos HVOF, que conecta al proveedor de recuperación con el propietario del activo. Construida sobre tecnologías open source y desplegada en cloud. | Fabricante canadiense de sensores en línea para procesos de proyección térmica. Su producto Accuraspray 4.0 mide temperatura, velocidad, dimensión y estabilidad de la pluma de rociado. | Fabricante suizo líder mundial de equipos y consumibles para thermal spray. Provee pistolas, polvos y sistemas de control de proceso propietarios asociados a sus equipos. | División de Dassault Systèmes que ofrece un MES/ERP con módulos de gestión de calidad y trazabilidad de manufactura para industria discreta. |
| Ventaja competitiva / ¿Qué valor ofrece a los clientes? | Conecta el dato de proceso con la orden de trabajo, el cliente y el desempeño real de la pieza en campo, y es la única que sirve a ambos lados de la relación: el proveedor demuestra calidad y la minera compara proveedores con datos. Conocimiento profundo del dominio HVOF en contexto minero peruano. Costo de entrada bajo, sin hardware propietario y agnóstica al fabricante del equipo y del controlador. | Precisión metrológica certificada y calibración trazable a NIST. Es el estándar de facto para caracterización de pluma en investigación y desarrollo de parámetros. | Integración nativa con su propio equipo. Respaldo de marca global y soporte técnico especializado en toda la cadena (equipo, consumible, parámetro). | Cobertura funcional muy amplia: trazabilidad de lote, control de calidad, planificación y ejecución de manufactura en una sola plataforma. |
| **PERFIL DE MARKETING** | | | | |
| Mercado objetivo | Proveedores de recuperación de componentes mediante HVOF (Recuperation Suppliers) y empresas mineras propietarias de los componentes recuperados (Asset Owners), en Perú y Latinoamérica. | Talleres de thermal spray, centros de investigación y fabricantes aeroespaciales a nivel global. | Compradores de equipos HVOF a nivel global; industria aeroespacial, energía, automotriz y petróleo y gas. | Manufactura discreta de mediano y gran tamaño a nivel global; automotriz, plásticos, dispositivos médicos. |
| Estrategias de marketing | Venta consultiva directa al proveedor, apoyada en conocimiento de dominio y casos reales de diagnóstico de fallas; venta al propietario del activo apoyada en el cumplimiento de PCR por proveedor. Presencia en ferias del sector minero y de proveedores mineros. Landing Page con sección y call-to-action por segmento. | Marketing técnico basado en publicaciones científicas, presencia en conferencias internacionales de thermal spray y red de distribuidores por región. | Marketing de ecosistema: el software se posiciona como complemento del equipo. Fuerte inversión en contenido técnico y capacitación. | Marketing de plataforma empresarial: casos de éxito, webinars, red de partners e integradores. |
| **PERFIL DE PRODUCTO** | | | | |
| Productos y servicios | Plataforma web SaaS con Landing Page, Web Application y RESTful API. Ingesta de telemetría, recetas con bandas de umbral, alertas, diagnóstico asistido por subsistema y parte, certificados de calidad, análisis PCR, vista consolidada multi-proveedor para el propietario del activo y plantillas de reporte personalizables y compartibles. | Sensores de hardware (Accuraspray 4.0, DPV evolution, Shotmeter) con software de visualización asociado. | Equipos HVOF, consumibles, hojas de parámetros y sistemas de control de proceso. Servicios de ingeniería. | Suite MES/ERP modular con trazabilidad, QMS y APQP. Se despliega on-premise o en cloud. |
| Precios y costos | Dos planes de suscripción mensual: Operator, por sistema HVOF monitoreado, para proveedores; y Asset Owner, por volumen de componentes bajo seguimiento, para mineras. Sin costo de hardware propietario. Orientado a ser marginal frente al costo de una parada o de una falla prematura en campo. | Inversión de capital elevada por sensor, más mantenimiento y calibración periódica. Barrera de entrada alta para empresas medianas. | Costo elevado, generalmente asociado a la compra o actualización del equipo completo. | Licenciamiento empresarial de costo alto, con proyecto de implementación e integración prolongado. |
| Canales de distribución (Web y/o Móvil) | Web responsive (Landing Page + Web Application), accesible desde escritorio y móvil. Distribución 100 % digital. | Venta directa y distribuidores. El software opera localmente junto al sensor; sin experiencia web multiusuario. | Venta directa y red global de representantes. Software vinculado al equipo, sin acceso web abierto. | Venta directa y partners de implementación. Interfaz web y cliente de escritorio. |

### 2.1.2. Estrategias y tácticas frente a competidores.

A partir del análisis anterior, InnovaCorp establece cinco estrategias con sus tácticas asociadas, orientadas a aprovechar las debilidades identificadas en los competidores y a mitigar las amenazas sobre la propia posición.

- **Estrategia 1. Especialización de dominio frente a plataformas genéricas**
  Frente a la amplitud funcional de DELMIAWorks y otras plataformas MES/QMS, Reliant compite por profundidad y no por cobertura. La ventaja no consiste en tener más módulos, sino en que el sistema entiende qué significa un feedrate en cero, una sobrepresión de tolva o una receta cargada que no corresponde al componente.
  **Tácticas**: incorporar en el producto un catálogo de reglas causa-efecto construido a partir de fallas reales documentadas en operación; modelar el sistema HVOF por subsistemas y partes para que el diagnóstico señale dónde mirar; emplear en toda la interfaz el ubiquitous language del dominio (OF, WO, PCR, receta, sesión de rociado) en lugar de terminología genérica de manufactura; y sustentar la propuesta comercial mostrando un diagnóstico concreto que una plataforma genérica no podría producir.

- **Estrategia 2. Costo de entrada bajo frente a soluciones intensivas en hardware**
  Frente a Tecnar y Oerlikon Metco, cuyas soluciones exigen inversión de capital significativa, Reliant compite por accesibilidad, aprovechando la telemetría que el controlador del sistema HVOF ya genera.
  **Tácticas**: adoptar un modelo de suscripción mensual por sistema HVOF monitoreado, sin inversión inicial en hardware; ofrecer un periodo de prueba operando sobre datos históricos del propio cliente; e integrarse mediante un gateway con API REST que no requiere modificar el PLC ni el software del fabricante del equipo.

- **Estrategia 3. Neutralidad frente al fabricante del equipo y del controlador**
  Frente a Oerlikon Metco, cuyo software está vinculado a su propio parque de equipos, Reliant compite por independencia: los talleres de recuperación suelen operar sistemas de distintas marcas y generaciones, con controladores de distintos fabricantes.
  **Tácticas**: modelar cada sistema HVOF con sus subsistemas, partes y controladores de forma agnóstica a la marca; importar el catálogo de tags del controlador y proponer automáticamente su mapeo a subsistemas y parámetros, con confirmación del supervisor; normalizar los tipos de dato de Allen-Bradley, Siemens, Schneider, Mitsubishi, Delta y Omron a un modelo canónico; definir recetas con bandas de umbral por sistema en lugar de asumir un modelo único; y posicionar comercialmente la neutralidad como argumento frente a talleres con parque mixto.

- **Estrategia 4. Cierre del ciclo hacia el desempeño en campo**
  Ningún competidor identificado conecta el proceso de recubrimiento con lo que ocurre después con la pieza. Esta es la dimensión donde Reliant no tiene competencia directa y donde concentra su diferenciación.
  **Tácticas**: hacer del análisis PCR el eje del discurso comercial y del Landing Page; permitir que el propietario del activo registre el retorno de campo y que el sistema lo contraste automáticamente contra el PCR; construir reportes de cumplimiento de PCR por proveedor, cliente, modelo y tipo de componente que ningún otro actor puede ofrecer; y desarrollar casos documentados en los que la plataforma permita explicar el origen de una falla prematura en campo a partir de la sesión de rociado original.

- **Estrategia 5. Plataforma de dos segmentos con efecto de red**
  Ningún competidor atiende al comprador del servicio. Reliant convierte a la minera en usuario pagante mediante una vista consolidada que ningún proveedor individual puede ofrecer, y usa esa demanda para acelerar la adopción del lado proveedor.
  **Tácticas**: ofrecer el plan Asset Owner con vista consolidada de componentes recuperados sin importar qué proveedor los trabajó; vincular automáticamente al cliente registrado por un proveedor con la organización Asset Owner cuando esta se suscribe con el mismo RUC; entregar a la minera plantillas de reporte con su propia marca para que la evidencia circule internamente en su formato; y posicionar ante las mineras la exigencia de reportar por Reliant como estándar para todos sus proveedores de recuperación.

**Mitigación de amenazas identificadas**

Ante la falta de trayectoria de la startup, la táctica consiste en apoyarse en evidencia técnica verificable, casos reales de diagnóstico, en lugar de en referencias comerciales inexistentes. Ante la sensibilidad de las empresas respecto de sus parámetros de proceso, se incorporarán desde el inicio términos y condiciones explícitos sobre titularidad y confidencialidad de los datos, expuestos en el footer del Landing Page y de la aplicación, y una regla de visibilidad por la cual el propietario del activo accede al certificado y al cumplimiento por banda, nunca a los valores crudos de telemetría del proveedor. Ante la resistencia cultural al registro digital, el diseño priorizará una curva de aprendizaje mínima, la detección automática de pasadas de rociado desde los tags de estado para reducir la intervención del operador, y flujos con menos pasos que el registro manual actual.


## 2.2. Entrevistas
Esta sección presenta el proceso de investigación primaria realizado con representantes de los dos segmentos objetivo definidos en la sección 1.3: Recuperation Supplier y Asset Owner. Las entrevistas constituyen la fuente de información a partir de la cual se construyen los User Personas, el User Task Matrix, los User Journey Maps y los Empathy Maps del proceso de Needfinding (sección 2.3), y permiten contrastar los assumptions e hypothesis statements formulados en el Lean UX Process (sección 1.2.2) con el comportamiento real de los segmentos.

### 2.2.1. Diseño de entrevistas.


### Objetivos del diseño
El diseño de las entrevistas persigue dos propósitos simultáneos. El primero es recolectar la información objetiva y subjetiva necesaria para construir arquetipos verosímiles de cada segmento: características demográficas, personalidad, habilidades, marcas e influencias, dispositivos y canales digitales de preferencia, objetivos, frustraciones y trayectoria profesional. El segundo es comprender el estado actual del proceso de recuperación de componentes desde la perspectiva de cada segmento, sin condicionar las respuestas con la solución propuesta, a fin de validar o refutar las hipótesis de mayor riesgo identificadas en el Lean UX Canvas.


### Buenas prácticas aplicadas

| Práctica | Aplicación en el diseño |
|---|---|
| Formato semiestructurado | Se definió un conjunto fijo de preguntas principales para garantizar comparabilidad entre entrevistados, con preguntas complementarias que permiten profundizar en hallazgos no anticipados. |
| Preguntas abiertas y no inductivas | Ninguna pregunta sugiere la respuesta esperada ni menciona la solución. Los términos "software", "plataforma" y "sistema" se evitan hasta el bloque de cierre. |
| Preguntas sobre episodios reales | Se privilegia la fórmula "cuénteme la última vez que…" sobre preguntas hipotéticas del tipo "¿usaría usted…?", dado que las declaraciones sobre conducta futura tienen bajo valor predictivo. |
| Orden de los bloques | El perfil personal se aborda primero, en tono conversacional, para establecer confianza antes de tratar temas operativos que pueden resultar sensibles (fallas, reclamos de clientes, auditorías). |
| Captura del lenguaje del dominio | El entrevistador anota los términos propios que utiliza el entrevistado (nombres de documentos, códigos, siglas, fallas), los cuales alimentan el Ubiquitous Language de la sección 2.5. |
| Consentimiento informado | Al inicio de cada sesión se informa al entrevistado sobre la grabación en video y su uso académico, y se solicita su consentimiento explícito. |
| Duración | Entre 20 y 25 minutos por entrevista, editadas posteriormente a segmentos de 3 a 5 minutos para el video consolidado de evidencia. |


### Información a recolectar para la construcción de arquetipos

De acuerdo con lo requerido para la elaboración de User Personas, cada entrevista recolecta la siguiente información, común a ambos segmentos:

| Categoría | Información principal | Información complementaria |
|---|---|---|
| Demográfica | Nombre, edad, género, distrito de residencia | Régimen de trabajo (en el caso de personal de mina), modalidad de traslado |
| Familiar | Estado civil, personas con quienes vive | Familia a su cargo, impacto del horario laboral en la vida personal |
| Profesional | Formación, cargo actual, antigüedad, línea de reporte | Trayectoria hasta el puesto, certificaciones posteriores |
| Personalidad y habilidades | Estilo de trabajo (planificación vs. resolución sobre la marcha, individual vs. en equipo) | Fortalezas y dificultades en el desempeño del rol |
| Tecnología | Dispositivos de trabajo, navegador, lugar de acceso (oficina o planta) | Herramientas de software de uso cotidiano, percepción sobre ellas |
| Canales digitales | Medio de comunicación habitual con el equipo | Medio preferido para asuntos urgentes |
| Marcas e influencias | Fuentes de actualización profesional | Marcas, proveedores o referentes del sector que considera confiables |
| Objetivos y frustraciones | Aspectos más satisfactorios del trabajo | Aspectos más frustrantes del trabajo |


### Estructura de la entrevista

La guía se organiza en tres bloques. El Bloque A es común a ambos segmentos y recolecta el perfil del entrevistado. El Bloque B contiene las preguntas específicas de cada segmento sobre su proceso actual y sus problemas. El Bloque C cierra la entrevista abriendo la conversación hacia necesidades no cubiertas y toma de decisiones.


### Bloque A — Perfil del entrevistado (ambos segmentos, 5 minutos)

| # | Dato requerido | Pregunta principal | Pregunta complementaria |
|---|---|---|---|
| A1 | Nombre, edad, género | ¿Podría presentarse? | — |
| A2 | Distrito, traslado | ¿Dónde vive y cómo llega al trabajo? | En el caso de personal de mina: ¿qué régimen tiene? |
| A3 | Estado civil, familia | ¿Con quién vive? | ¿Tiene familia a su cargo? |
| A4 | Formación, background | ¿Qué estudió? | ¿Cómo llegó a su puesto actual? |
| A5 | Ocupación, cargo | ¿Cuál es su cargo? | ¿Hace cuánto lo ocupa? ¿A quién reporta? |
| A6 | Personalidad | ¿Es más de planificar o de resolver sobre la marcha? | ¿Trabaja mejor solo o en equipo? |
| A7 | Habilidades | ¿Qué es lo que mejor sabe hacer en su trabajo? | ¿Qué le cuesta más? |
| A8 | Dispositivos, browser | ¿Desde qué dispositivo trabaja? | ¿Qué navegador usa? ¿Desde oficina o planta? |
| A9 | Canales digitales | ¿Por qué medio se comunica con su equipo? | ¿Y en urgencias? |
| A10 | Marcas e influencias | ¿Cómo se mantiene actualizado? | ¿Qué marcas o referentes del sector respeta? |
| A11 | Objetivos, frustraciones | ¿Qué le gusta más de su trabajo? | ¿Qué le frustra? |


### Bloque B1 — Segmento Recuperation Supplier (15 minutos)

Perfiles entrevistados: operador HVOF, supervisor de operación, supervisor de mantenimiento de máquina, ingeniero de investigación y calidad.

| # | Pregunta principal | Preguntas complementarias | Propósito |
|---|---|---|---|
| B1.1 | Cuénteme qué pasa desde que llega una pieza del cliente hasta que sale recuperada. | ¿Cómo la identifican en el taller? ¿Qué documento la acompaña? | Comprender el journey actual (As-Is) y el sistema de identificación de piezas |
| B1.2 | Durante una corrida de rociado, ¿qué información queda guardada y dónde? | ¿Quién la revisa después? ¿Alguna vez buscó una corrida antigua? | Validar el assumption sobre pérdida de trazabilidad del proceso |
| B1.3 | ¿Qué le pide el cliente cuando le entregan el trabajo? | ¿Certificado, informe? ¿Le han hecho auditoría? | Validar H-07: aceptación de evidencia documentada por el cliente |
| B1.4 | Cuénteme la última vez que un cliente cuestionó la calidad de algo entregado. | ¿Qué tuvo que reunir? ¿Cuánto demoró? ¿Tuvo consecuencias? | Cuantificar el impacto de la falta de evidencia |
| B1.5 | ¿Existe un compromiso sobre cuánto debe durar la pieza recuperada? | ¿Cómo lo llaman? ¿Quién lo define? | Confirmar el término PCR en el lenguaje del entrevistado |
| B1.6 | Cuénteme la última vez que la máquina se detuvo sin esperarlo. | ¿Cómo hallaron la causa? ¿Qué parte falló? ¿Cuánto demoró? | Validar H-05: tiempo de diagnóstico y atribución a parte de máquina |
| B1.7 | ¿Hay fallas que se repiten? | ¿Cómo lo saben? ¿Está anotado en algún lado? | Validar H-06: detección de patrones recurrentes |
| B1.8 | Cuando una pieza suya falla en el cliente, ¿cómo se enteran? | ¿Pueden saber si fue el recubrimiento? ¿Qué les faltaría? | Validar H-08: análisis retrospectivo contra PCR |


### Bloque B2 — Segmento Asset Owner (15 minutos)

Perfiles entrevistados: ingeniero de confiabilidad, planner de mantenimiento, supervisor de mantenimiento, analista de contratos y compras.

| # | Pregunta principal | Preguntas complementarias | Propósito |
|---|---|---|---|
| B2.1 | Cuénteme cómo funciona la recuperación de componentes en su operación. | ¿Qué piezas? ¿Con cuántos proveedores trabajan? | Comprender el contexto y confirmar el escenario multi-proveedor |
| B2.2 | ¿Manejan una expectativa de cuánto debe durar un componente recuperado? | ¿Cómo lo llaman? ¿Cómo le hacen seguimiento? | Confirmar el término PCR y su seguimiento actual |
| B2.3 | Cuénteme la última vez que un componente recuperado falló antes de lo previsto. | ¿Qué pasó en la operación? ¿Cuánto costó? ¿Supieron por qué? | Cuantificar el impacto de la falla prematura; validar H-08 |
| B2.4 | ¿Qué le entrega el proveedor junto con la pieza? | ¿Quién lo revisa? ¿Dónde se guarda? ¿Le sirvió alguna vez después? | Validar H-07 desde el lado del cliente |
| B2.5 | ¿Cómo evalúan a un proveedor de recuperación? | ¿Con qué datos? ¿Han cambiado de proveedor? ¿Por qué? | Validar H-09: evaluación de proveedores con datos |
| B2.6 | ¿Dónde registran la información de los componentes recuperados? | ¿SAP, CMMS, Excel? ¿Está todo en un solo lugar? | Identificar sistemas actuales y competencia indirecta |
| B2.7 | Si quisiera comparar qué proveedor entrega piezas que duran más, ¿cómo lo haría hoy? | ¿Lo ha intentado? ¿Cuánto le tomó? | Sustentar el valor de la vista consolidada (plan Asset Owner) |
| B2.8 | ¿Auditan a sus proveedores? | ¿Qué revisan? ¿Qué les piden que demuestren? | Identificar los requisitos de evidencia que se trasladan al proveedor |


### Bloque C — Cierre (ambos segmentos, 3 minutos)

| # | Pregunta principal | Pregunta complementaria | Propósito |
|---|---|---|---|
| C1 | De todo esto, ¿qué es lo que más tiempo o dolor de cabeza le genera? | ¿Por qué eso? | Priorizar pain points para el Empathy Map |
| C2 | ¿Qué información le gustaría tener y hoy no tiene? | ¿Qué haría con ella? | Identificar necesidades no anticipadas |
| C3 | ¿Quién decidiría en su empresa adoptar una nueva herramienta? | ¿Qué tendría que demostrarle? | Identificar al decisor de compra para cada segmento |
| C4 | ¿Algo que no le pregunté y debería saber? | — | Cierre abierto |

### 2.2.2. Registro de entrevistas.


| Segmento: RecuperationSupplier | Entrevista #1 |
|:--:|:--:|
| Nombres y Apellidos | Cristian Rimac |
| Edad | 29 años |
| Distrito | San Miguel |
| Ocupacion | Ingeniero de Proyectos |
| Timing inicio | 00:00 minutos |
| Duracion | 16:13 minutos |
| URL | https://acortar.link/WwyN4w |
| Screenshot |  <br/><img src="assets/img/chapter-ii/needfinding/carolina_entrevista1_segmento1.png"> |


| Segmento: RecuperationSupplier | Entrevista #2 |
|:--:|:--:|
| Nombres y Apellidos | Aron Ramirez |
| Edad | 30 años |
| Distrito | Surquillo |
| Ocupacion | Especialista en investigación de desarrollo |
| Timing inicio | 16:13 minutos |
| Duracion | 8:49 minutos |
| URL | https://acortar.link/WwyN4w |
| Screenshot | <img src="assets/img/chapter-ii/needfinding/carolina_entrevista2_segmento1.png"> |


| Segmento: RecuperationSupplier | Entrevista #3 |
|:--:|:--:|
| Nombres y Apellidos | Belisa Paredes |
| Edad | 46 años |
| Distrito | Surquillo |
| Ocupacion | Supervisora |
| Timing inicio | 25:02 minutos |
| Duracion | 16:59 minutos |
| URL | https://acortar.link/WwyN4w |
| Screenshot | <img src="assets/img/chapter-ii/needfinding/francisco_entrevista_segmento1.png"> |



| Segmento: AssetOwner | Entrevista #1 |
|:--:|:--:|
| Nombres y Apellidos | Rivaldo Muñoz |
| Edad | 25 años |
| Distrito | Lima |
| Ocupación | Supervisor de equipos y componentes |
| Timing inicio | 42:02 minutos |
| Duración | 08:22 minutos |
| URL | https://acortar.link/WwyN4w |
| Screenshot | <img src="assets/img/chapter-ii/needfinding/scarlet_entrevista_segmento2.png"> |



| Segmento: AssetOwner | Entrevista #2 |
|:--:|:--:|
| Nombres y Apellidos | Wilson Bardales |
| Edad | 65 años |
| Distrito | Lima |
| Ocupacion | Gerente de procesos |
| Timing inicio | 50:23 minutos |
| Duracion | 9:05 minutos |
| URL | https://acortar.link/WwyN4w |
| Screenshot | <img src="assets/img/chapter-ii/needfinding/benjamin_entrevista_segmento2.png"> |


| Segmento: AssetOwner | Entrevista #3 |
|:--:|:--:|
| Nombres y Apellidos | Valeria Aranguri |
| Edad | 21 años |
| Distrito | Surco |
| Ocupacion | Asistente de construcción y proyectos con experiencia en operaciones mineras |
| Timing inicio | 59:29 minutos |
| Duracion | 13:40 minutos |
| URL | https://acortar.link/WwyN4w |
| Screenshot | <img src="assets/img/chapter-ii/needfinding/mario_entrevista_segmento2.png"> |


### 2.2.3. Análisis de entrevistas

El análisis se realizó agrupando la información disponible de las entrevistas de los dos segmentos objetivo de InnovaCorp según las etapas del proceso de recuperación de componentes industriales. Se consideraron la recepción e identificación de las piezas, el registro de los procesos de recuperación, la documentación de calidad, la gestión de fallas y el seguimiento del desempeño de los componentes.
Los hallazgos se organizaron por segmento para identificar necesidades operativas, dificultades y oportunidades de mejora. Asimismo, se contrastaron con los assumptions del Lean UX Process (sección 1.2.2.2), diferenciando los aspectos respaldados por la información disponible de aquellos que requieren una validación adicional.


**Segmento 1: Recuperation Supplier**

| Etapa | Hallazgos | Entrevistas que lo mencionan |
|---|---|---|
| Recepción e identificación | La identificación y localización de los componentes forman parte del proceso operativo. La información disponible señala dificultades relacionadas con la trazabilidad de las piezas y la consulta de registros. | Cristian Rimac, Aron Ramirez |
| Registro de la corrida | Se identifican dificultades en la organización de los registros del proceso de recuperación y en la consulta de información histórica. | Cristian Rimac, Aron Ramirez |
| Evidencia para el cliente | La documentación y la evidencia de calidad son relevantes para respaldar los trabajos de recuperación y atender consultas o reclamos del cliente. | Aron Ramirez, según el resumen disponible |
| Fallas del equipo | El análisis considera la necesidad de organizar la información de las fallas y facilitar la consulta de antecedentes para investigar problemas recurrentes. | Aron Ramirez, según el resumen disponible |
| Desempeño en campo | El seguimiento de los componentes recuperados requiere relacionar la información del proceso con los antecedentes de las piezas y las incidencias reportadas después de su entrega. | Aron Ramirez, según el resumen disponible |


**Segmento 2: Asset Owner**

| Etapa | Hallazgos | Entrevistas que lo mencionan |
|---|---|---|
| Impacto de las fallas | Las fallas de los equipos y componentes son relevantes para la operación y para la planificación del mantenimiento. | Valeria Aranguri, según el resumen disponible |
| Seguimiento de componentes | El seguimiento de los componentes y la disponibilidad de información técnica son aspectos importantes para gestionar los activos y coordinar el mantenimiento. | Wilson Bardales, Valeria Aranguri |
| Evaluación de proveedores | La evaluación de los proveedores y la disponibilidad de antecedentes del servicio son relevantes para apoyar las decisiones de gestión de activos. | Wilson Bardales, Valeria Aranguri, según la información disponible |
| Fallas prematuras | La investigación de fallas y el seguimiento del desempeño de los componentes recuperados son relevantes para comprender su comportamiento durante la operación. | Wilson Bardales, según el resumen disponible |
| Necesidades de información | Se identificó la importancia de contar con información organizada y accesible para facilitar el seguimiento de componentes, la gestión de activos y la toma de decisiones. | Wilson Bardales, Valeria Aranguri |



**Contraste con los assumptions**

| Assumption (sección 1.2.2.2) | Resultado del análisis |
|---|---|
| Los parámetros de proceso se pierden o no son consultables (Feature Assumption 1). | Parcialmente respaldado: los resúmenes disponibles mencionan dificultades para organizar y consultar registros históricos. Se requiere revisar las entrevistas completas para determinar el alcance del problema. |
| Vincular cada sesión con su OF, WO y componente permite reconstruir la historia de la pieza (Feature Assumption 2). | Respaldado: las dificultades de trazabilidad descritas justifican la relación entre componentes, órdenes de trabajo y registros de recuperación; en las entrevistas de validación (sección 5.3) consultar el historial y las lecturas de un componente desde una misma plataforma fue lo más valorado por los participantes. |
| La presión por trazabilidad proviene del cliente minero (Business Assumption 2). | Respaldado parcialmente: la documentación y la evidencia de calidad aparecen como necesidades relevantes para el segmento Recuperation Supplier. Se necesita revisar los testimonios completos para precisar las exigencias de los clientes. |
| Las fallas recurrentes no se detectan ni se atribuyen a una parte (Feature Assumption 6). | Respaldado por el relato del caso: el diagnóstico depende de pocos técnicos y la bitácora en papel no permite ver recurrencias; el producto lo resuelve con el catálogo de reglas causa-efecto y la detección de patrones recurrentes (tres casos del mismo parámetro y banda en treinta días, configurable por organización). |
| El registro de vida útil contra el PCR permite evaluar el desempeño real (Feature Assumption 8). | Relevante para investigar: el seguimiento del desempeño de los componentes y el análisis de fallas prematuras aparecen como temas de interés. La evidencia disponible no permite confirmar completamente el supuesto. |
| La minera necesita una vista consolidada de sus componentes, sin importar el proveedor (Feature Assumption 10). | Respaldado como necesidad general de información organizada: se identifica la importancia del seguimiento de componentes y de los antecedentes para tomar decisiones. La necesidad de una vista consolidada multi-proveedor debe validarse con las entrevistas completas. |


**Conclusiones del análisis**

1. La trazabilidad y la organización de la información son aspectos relevantes para el proceso de recuperación de componentes. Por ello, resulta pertinente evaluar en el Product Backlog el registro vinculado de componentes, órdenes de recuperación y sesiones de rociado (Epics E03, E04 y E05), contrastando su prioridad con la evidencia completa de las entrevistas.

2. La documentación de calidad y la disponibilidad de antecedentes son importantes para respaldar los trabajos realizados y facilitar la atención de consultas o reclamos. Esto justifica evaluar las funcionalidades relacionadas con los certificados de calidad y los reportes de sesión (Epic E08).

3. El seguimiento de los componentes y el análisis de las fallas prematuras representan oportunidades de mejora para ambos segmentos. Conviene evaluar el registro del retorno de campo, su relación con el PCR y la consulta de los antecedentes del proceso de recuperación (Epic E09).

4. El segmento Asset Owner necesita información organizada para realizar el seguimiento de los componentes, gestionar los activos y tomar decisiones. Por ello, una vista consolidada de la información de los componentes y sus proveedores constituye una propuesta que debe validarse con los usuarios del segmento.

## 2.3. Needfinding.

A partir del análisis de las entrevistas de la sección 2.2 se construyeron tres User Personas. El segmento Recuperation Supplier está representado por dos personas, porque en el proveedor coexisten dos usuarios primarios con objetivos distintos y que rara vez coinciden en la misma persona: quien responde por la calidad del recubrimiento ante el cliente y quien responde por la disponibilidad del sistema HVOF. El segmento Asset Owner está representado por una persona de la empresa minera. Los roles secundarios de cada segmento (operador HVOF, supervisor de operación, analista de compras) se reflejan en las tareas que estas tres personas comparten o delegan.

### 2.3.1. User Personas.

Las fichas se elaboraron en UXPressia con la información recolectada en el Bloque A de las entrevistas (perfil demográfico, dispositivos, canales, marcas e influencias) y con los objetivos y frustraciones expresados en los Bloques B y C.

#### Ficha de User Persona 1 — Segmento Recuperation Supplier: Rosa Miranda Alegria, Ingeniera de Calidad e Investigación

<p align="center"><img src="assets/img/2.chapter-ii/2.3.needfinding/User_Persona-Rosa_Miranda_Alegria.png" alt="Rosa Miranda Alegria"></p>

| Campo | Contenido de la ficha |
|---|---|
| Nombre / edad | Rosa Miranda Alegria, 36 años |
| Cargo / empresa | Ingeniera de Calidad e Investigación en un proveedor de recuperación de componentes mediante HVOF (Lima – Callao) |
| Formación | Ingeniería de Materiales; 9 años en procesos de recubrimiento |
| Cita | "Cuando el cliente pregunta con qué parámetros se roció su pieza, la respuesta no puede tardar tres días." |
| Objetivos | Demostrar con datos que cada lote fue recubierto dentro de la especificación; definir y controlar las recetas por tipo de componente; explicar el origen de una falla prematura en campo |
| Frustraciones | Registros dispersos entre PLC, papel y memoria del personal; desviaciones que el PLC no alarma porque solo actúa en los límites de parada; reportes rehechos en Excel para cada cliente |
| Motivaciones | Renovación de contratos con clientes mineros; reputación técnica del taller |
| Tecnología | Laptop en oficina y taller, Excel avanzado, ERP administrativo; móvil para alertas; Chrome |
| Canales | Correo corporativo, WhatsApp con supervisores, reuniones semanales de calidad |
| Marcas e influencias | Oerlikon Metco, Praxair, ASM Thermal Spray Society, normas ISO 9001 y AS9100 |

#### Ficha de User Persona 2 — Segmento Recuperation Supplier: Jorge Salinas Paredes, Supervisor de Mantenimiento de máquina

<p align="center"><img src="assets/img/2.chapter-ii/2.3.needfinding/User_Persona-Jorge_Salinas_Paredes.png" alt="Jorge Salinas Paredes"></p>

| Campo | Contenido de la ficha |
|---|---|
| Nombre / edad | Jorge Salinas Paredes, 44 años |
| Cargo / empresa | Supervisor de Mantenimiento de máquina del mismo proveedor de recuperación; responsable de la disponibilidad de los sistemas HVOF |
| Formación | Técnico electromecánico (instituto tecnológico); 15 años en mantenimiento industrial, 6 en sistemas de proyección térmica |
| Cita | "El PLC me dice que hubo una falla, no me dice qué parte revisar." |
| Objetivos | Reducir el tiempo entre la parada del sistema HVOF y la identificación de la causa; saber qué subsistema y qué parte intervenir antes de ir a la máquina; anticipar fallas recurrentes |
| Frustraciones | Códigos de falla del PLC sin correlación con la parte responsable; diagnóstico dependiente de dos técnicos senior; bitácora en papel que nadie consulta |
| Motivaciones | Cumplir la ventana de producción comprometida; que el conocimiento del equipo no se vaya con las personas |
| Tecnología | PC de escritorio en taller, RSLogix / Studio 5000 para revisar el PLC, hojas de cálculo básicas; móvil para alertas; Edge |
| Canales | Radio y WhatsApp en planta, correo para reportes, contacto directo con el fabricante del equipo |
| Marcas e influencias | Allen-Bradley (Rockwell), Siemens, Oerlikon Metco, foros de mantenimiento industrial |

#### Ficha de User Persona 3 — Segmento Asset Owner: Lucía Torres Quispe, Ingeniera de Confiabilidad

<p align="center"><img src="assets/img/2.chapter-ii/2.3.needfinding/User_Persona-Lucia_Torres_Quispe.png" alt="Lucía Torres Quispe"></p>

| Campo | Contenido de la ficha |
|---|---|
| Nombre / edad | Lucía Torres Quispe, 39 años |
| Cargo / empresa | Ingeniera de Confiabilidad en una operación de gran minería del sur del país; régimen 14×7 |
| Formación | Ingeniería Mecánica, especialización en gestión de activos y confiabilidad (CMRP) |
| Cita | "Tengo tres proveedores de recuperación y tres formatos distintos de evidencia; comparar quién dura más es un trabajo de fin de semana." |
| Objetivos | Saber si cada componente recuperado alcanzó su PCR; comparar proveedores con datos de cumplimiento y no por percepción; determinar si una falla prematura se originó en el recubrimiento |
| Frustraciones | Retornos de campo registrados en hojas de cálculo sin vínculo con la pieza; certificados en PDF que llegan por correo y se pierden; reclamos al proveedor sin datos que los sustenten |
| Motivaciones | Disponibilidad de la flota; sustentar contratos de recuperación ante compras y gerencia |
| Tecnología | Laptop corporativa con SAP PM y Power BI; tablet en campo; Chrome |
| Canales | Correo corporativo, Teams, reuniones mensuales con proveedores y área de compras |
| Marcas e influencias | Caterpillar, Komatsu, SMRP, Ferreyros, publicaciones de confiabilidad y mantenimiento centrado en confiabilidad (RCM) |

### 2.3.2. User Task Matrix.

La matriz consolida las tareas que realizan los User Personas para cumplir sus objetivos, con independencia de la existencia de Reliant. Se califica la frecuencia y la importancia de cada tarea para cada persona.

| Tarea | Rosa — Frec. | Rosa — Imp. | Jorge — Frec. | Jorge — Imp. | Lucía — Frec. | Lucía — Imp. |
|---|---|---|---|---|---|---|
| Definir los parámetros y tolerancias (receta) con que debe recubrirse cada tipo de componente | Media | Alta | Baja | Media | N/A | N/A |
| Verificar que los parámetros de proceso se mantengan dentro de especificación durante la corrida | Alta | Alta | Media | Alta | N/A | N/A |
| Registrar a qué pieza, cliente y orden corresponde cada sesión ejecutada | Alta | Alta | Baja | Media | N/A | N/A |
| Sustentar ante el cliente que un lote fue recubierto dentro de tolerancias | Alta | Alta | N/A | N/A | N/A | N/A |
| Determinar la causa de una parada o falla del sistema HVOF | Baja | Media | Alta | Alta | N/A | N/A |
| Decidir qué subsistema o parte de la máquina requiere intervención o repuesto | Baja | Media | Alta | Alta | N/A | N/A |
| Anticipar fallas recurrentes del sistema HVOF | Media | Media | Alta | Alta | N/A | N/A |
| Registrar el retorno de campo de un componente y las horas que trabajó | Baja | Media | N/A | N/A | Alta | Alta |
| Verificar si un componente recuperado alcanzó su PCR | Media | Alta | N/A | N/A | Alta | Alta |
| Revisar la evidencia de calidad entregada por el proveedor | N/A | N/A | N/A | N/A | Media | Alta |
| Comparar el desempeño de los proveedores de recuperación | N/A | N/A | N/A | N/A | Media | Alta |
| Explicar el origen de una falla prematura en campo | Media | Alta | Baja | Media | Alta | Alta |
| Reportar métricas de calidad, disponibilidad o confiabilidad a la gerencia | Media | Alta | Media | Alta | Alta | Alta |
| Transferir el conocimiento del proceso o del equipo entre personas | Media | Media | Media | Alta | Baja | Media |

**Tareas con mayor frecuencia e importancia.** Para Rosa, sustentar ante el cliente que un lote fue recubierto dentro de tolerancias y registrar la correspondencia entre sesión, pieza, cliente y orden: ambas son diarias y determinan la continuidad del contrato. Para Jorge, determinar la causa de una parada y decidir qué subsistema o parte atender, porque de ellas depende la disponibilidad del sistema HVOF. Para Lucía, registrar el retorno de campo y verificar el cumplimiento del PCR, que alimentan directamente la evaluación de proveedores y el reporte a gerencia.

**Coincidencias.** Las tres personas comparten como tarea de alta importancia explicar el origen de una falla prematura y reportar métricas a la gerencia. Rosa y Lucía coinciden además en verificar el cumplimiento del PCR: la misma pieza es evaluada por quien la recubrió y por quien la opera, pero hoy con información que no se cruza. Esta coincidencia es la que sostiene el modelo de dos segmentos sobre una única cadena de trazabilidad.

**Diferencias.** Rosa y Jorge actúan sobre el proceso y el equipo dentro del taller; Lucía actúa sobre el componente una vez que vuelve a operar en mina y nunca sobre el sistema HVOF. Dentro del proveedor, Rosa documenta y sustenta ante un tercero, mientras que Jorge diagnostica y decide sobre el propio equipo. Estas diferencias determinan que las tres personas necesiten vistas distintas de la misma información: la receta y el certificado para Rosa, el subsistema y la parte sospechosa para Jorge, y el cumplimiento de PCR por proveedor para Lucía.

### 2.3.3. User Journey Mapping.

Los Journey Maps describen la experiencia actual (as-is) de cada persona en la tarea de mayor peso identificada en la matriz, sin considerar la existencia de Reliant. Se elaboraron en UXPressia; se presenta su contenido y la captura correspondiente.

#### Journey Map 1 — Rosa Miranda: sustentar ante el cliente minero que un lote fue recubierto dentro de tolerancias

<p align="center"><img src="assets/img/2.chapter-ii/2.3.needfinding/Journey_Map-Rosa_Miranda_Alegria.png" alt="Journey Map Rosa Miranda"></p>

| Fase | Acciones | Pensamientos | Emociones | Puntos de dolor |
|---|---|---|---|---|
| Solicitud del cliente | Recibe el pedido de sustento y ubica la OF/WO | "Espero que esta vez el registro esté completo" | Neutral, con algo de incertidumbre | No sabe de antemano si el dato existe o está completo |
| Búsqueda de evidencia | Revisa archivos del PLC y bitácoras en papel, consulta al supervisor de operación | "¿Dónde quedó el registro de esa fecha exacta y con qué receta se corrió?" | Tensión creciente | Información dispersa entre PLC, papel y memoria del personal; la receta usada no quedó registrada |
| Reconstrucción manual | Arma el reporte cruzando fuentes y lo adapta al formato que exige el cliente | "Esto me toma horas que no tengo, y cada cliente pide un formato distinto" | Frustración | Alto esfuerzo manual, riesgo de error al cruzar datos, reporte rehecho en Excel |
| Entrega | Envía el reporte, a veces fuera de plazo | "Espero que esto no afecte la renovación del contrato" | Ansiedad | Retraso percibido por el cliente como falta de control de proceso |

#### Journey Map 2 — Jorge Salinas: diagnosticar una parada no programada del sistema HVOF

<p align="center"><img src="assets/img/2.chapter-ii/2.3.needfinding/Journey_Map-Jorge_Salinas_Paredes.png" alt="Journey Map Jorge Salinas"></p>

| Fase | Acciones | Pensamientos | Emociones | Puntos de dolor |
|---|---|---|---|---|
| Detección | El operador reporta la parada; Jorge revisa el código de falla en el HMI | "¿Es la misma falla del mes pasado?" | Alerta, preocupación | El código de falla del PLC no indica el subsistema ni la parte responsable |
| Diagnóstico | Revisa la bitácora en papel, llama al técnico senior, escala al fabricante | "Ojalá el técnico que sabe de esto esté disponible" | Impaciencia | El diagnóstico depende del conocimiento tácito de pocas personas |
| Intervención | Interviene la parte señalada y verifica la operación | "Vamos a ver si esto realmente era el problema" | Incertidumbre | Sin correlación automática entre falla y parte, la intervención es prueba y error |
| Registro y aprendizaje | Documenta la solución de forma informal | "Espero acordarme la próxima vez que pase esto" | Resignación | El aprendizaje no queda registrado ni es consultable; la recurrencia no se detecta |

#### Journey Map 3 — Lucía Torres: evaluar un componente recuperado que falló antes de su PCR

<p align="center"><img src="assets/img/2.chapter-ii/2.3.needfinding/Journey_Map-Lucia_Torres_Quispe.png" alt="Journey Map Lucía Torres"></p>

| Fase | Acciones | Pensamientos | Emociones | Puntos de dolor |
|---|---|---|---|---|
| Falla en campo | Mantenimiento retira el componente antes de lo previsto; Lucía recibe el aviso y el horómetro | "Este front rod debía durar 6,000 horas y no llegó a 3,500" | Preocupación | El dato de retorno llega por correo o radio y se anota en una hoja de cálculo personal |
| Búsqueda de evidencia | Busca el certificado del proveedor entre correos y carpetas compartidas; identifica cuál de los tres proveedores lo recuperó | "¿Quién trabajó esta pieza y con qué evidencia me la entregó?" | Impaciencia | Evidencia en formatos distintos por proveedor, sin vínculo con el número de serie de la pieza |
| Reclamo al proveedor | Envía el reclamo con el horómetro alcanzado; el proveedor responde días después | "Me van a decir que fue la operación, y no tengo cómo demostrar lo contrario" | Frustración | Ninguna de las partes puede determinar si el origen estuvo en el recubrimiento o en la operación |
| Evaluación de proveedores | Prepara la comparación de proveedores para compras y gerencia cruzando hojas de cálculo | "Esto lo hago cada trimestre y siempre salen números distintos" | Resignación | La decisión contractual se sustenta en percepción; el cruce manual consume días y no es reproducible |

### 2.3.4. Empathy Mapping.

Los Empathy Maps sintetizan lo que cada persona dice, piensa, hace y siente en relación con el problema, a partir de las citas y observaciones recogidas en las entrevistas. Se elaboraron en UXPressia; se presenta la captura y el contenido de cada cuadrante.

#### Empathy Map — Rosa Miranda (Recuperation Supplier)

<p align="center"><img src="assets/img/2.chapter-ii/2.3.needfinding/Empathy_Map-Rosa_Miranda_Alegria.png" alt="Empathy Map Rosa Miranda"></p>

| Cuadrante | Contenido |
|---|---|
| Dice | "El cliente me pide evidencia y yo tengo que armarla a mano." · "El PLC no alarma hasta que ya es tarde." |
| Piensa | Que cada reclamo sin respuesta rápida pone en riesgo el contrato; que la receta correcta depende de que el operador la cargue bien |
| Hace | Cruza archivos del PLC con bitácoras en papel; define parámetros por tipo de pieza en hojas de cálculo; rehace reportes por cliente |
| Siente | Presión comercial, frustración por el tiempo perdido, inseguridad al firmar un certificado sin todos los datos |
| Dolores | Trazabilidad reconstruida a mano; desviaciones de calidad no detectadas; formatos de reporte distintos por cliente |
| Ganancias | Evidencia generada desde el dato de proceso; alerta cuando la lectura sale de la banda de calidad; reportes con la estructura que exige cada cliente |

#### Empathy Map — Jorge Salinas (Recuperation Supplier)

<p align="center"><img src="assets/img/2.chapter-ii/2.3.needfinding/Empathy_Map-Jorge_Salinas_Paredes.png" alt="Empathy Map Jorge Salinas"></p>

| Cuadrante | Contenido |
|---|---|
| Dice | "El código de falla no me dice qué revisar." · "Si el técnico que sabe está de vacaciones, la máquina espera." |
| Piensa | Que la misma falla ya ocurrió antes pero nadie lo anotó; que el fabricante cobra por diagnósticos que él podría hacer con la información correcta |
| Hace | Revisa el HMI y el PLC, llama al técnico senior, prueba y error sobre la máquina, anota la solución en un cuaderno |
| Siente | Impaciencia por la ventana de producción, resignación ante la falta de registro, orgullo cuando resuelve sin ayuda externa |
| Dolores | Diagnóstico dependiente de pocas personas; sin correlación falla–parte; recurrencias invisibles |
| Ganancias | Caso de falla abierto con síntomas y parte sospechosa; conocimiento registrado y consultable; aviso antes de una parada mayor |

#### Empathy Map — Lucía Torres (Asset Owner)

<p align="center"><img src="assets/img/2.chapter-ii/2.3.needfinding/Empathy_Map-Lucia_Torres_Quispe.png" alt="Empathy Map Lucía Torres"></p>

| Cuadrante | Contenido |
|---|---|
| Dice | "Tengo tres proveedores y tres formatos de evidencia." · "Cuando reclamo, me dicen que fue la operación." |
| Piensa | Que está renovando contratos por costumbre y no por desempeño; que una falla prematura mal atribuida se repetirá |
| Hace | Registra retornos en una hoja de cálculo; busca certificados en el correo; cruza datos cada trimestre para compras |
| Siente | Frustración por el trabajo manual, desconfianza hacia la evidencia del proveedor, presión de gerencia por sustentar decisiones |
| Dolores | Retorno de campo sin vínculo con la pieza; evidencia dispersa; evaluación de proveedores por percepción |
| Ganancias | Vista consolidada de sus componentes sin importar el proveedor; cumplimiento de PCR calculado automáticamente; comparación de proveedores con datos |

## 2.4. Big Picture Event Storming.

En esta sección se introduce y resume el proceso realizado por nuestro equipo, presentando las evidencias y explicaciones de las etapas del Big Picture Event Storming. En una sesión colaborativa, nuestro equipo se enfocó en entender el dominio del negocio en general, plasmando los eventos significativos y sus relaciones. Es una primera aproximación visual de alto nivel que explora el landscape del negocio, identificando procesos clave y exponiendo potenciales problemas u oportunidades del proceso de recuperación de componentes mediante recubrimiento HVOF, desde la recepción de la pieza del cliente hasta la evaluación de su desempeño en campo. La sesión siguió la guía paso a paso del Event Storming Journal (Bourgau, 2022) y fue documentada con diagramas Mermaid, alternativa permitida por el enunciado del proyecto para Diagram-as-Code. Se conservó la convención de colores del método: naranja para Domain Events, amarillo para Actors, azul para External Systems y rosado para Problems (hotspots).

### Paso 1. Preparación del tablero

Dado que la sesión se realizó de forma remota, la "sala" fue un tablero compartido. El equipo preparó con anticipación:

- El espacio de diseño dividido en tres zonas, siguiendo la guía: *Open* (generación libre), *Explore* (ordenamiento y enriquecimiento) y *Close* (resultados).
- La agenda visual con los nueve pasos de la guía.
- La leyenda de colores.
- Un Domain Event inicial preparado por la facilitadora (*SpraySessionStarted*), siguiendo el truco de Alberto Brandolini de "encender" la sesión con un evento ya colocado en el centro del tablero.

```mermaid
flowchart LR
    classDef evento fill:#FFA726,stroke:#E65100,color:#000
    classDef actor fill:#FFF176,stroke:#F9A825,color:#000
    classDef externo fill:#64B5F6,stroke:#1565C0,color:#000
    classDef problema fill:#F48FB1,stroke:#AD1457,color:#000
    classDef zona fill:#FAFAFA,stroke:#BDBDBD,color:#616161

    subgraph L["Leyenda de la sesión"]
        direction LR
        E["Domain Event<br/>(algo que ya ocurrió, en pasado)"]:::evento
        A["Actor<br/>(persona con un rol)"]:::actor
        X["External System<br/>(sistema fuera de nuestro control)"]:::externo
        P["Problem / Hotspot<br/>(duda, conflicto o riesgo)"]:::problema
    end

    subgraph T["Tablero"]
        direction LR
        O["OPEN<br/>Generación de eventos"]:::zona
        EX["EXPLORE<br/>Ordenar · Actores · Externos · Storytelling"]:::zona
        C["CLOSE<br/>Definiciones · Problemas · Siguientes pasos"]:::zona
        S0["SpraySessionStarted"]:::evento
        O --> EX --> C
        S0 -.- EX
    end
```

### Paso 2. Energizante

La sesión inició con una dinámica breve de cinco minutos en la que cada integrante describió, en una frase y sin usar términos técnicos, qué pasa con una pieza minera desde que se desgasta hasta que vuelve a operar. El ejercicio sirvió para nivelar el vocabulario entre los integrantes con experiencia en planta y los que no la tenían, y para dejar claro desde el inicio que el tablero se llenaría con hechos del negocio y no con funciones de software.

### Paso 3. Briefing y agenda

La facilitadora (Carolina) presentó el objetivo, el alcance y los casos de uso de la sesión:

| Elemento | Definición acordada |
|---|---|
| Objetivo | Entender de extremo a extremo cómo un componente pasa por el proceso de recuperación HVOF y cómo se conoce su resultado en campo |
| Alcance | Desde la recepción del componente del cliente hasta el registro de su retorno de campo y la evaluación contra el PCR. Incluye la operación del sistema HVOF y el diagnóstico de sus fallas. Excluye la gestión de mantenimiento correctivo/preventivo del sistema HVOF |
| Casos de uso guía | (1) Recuperar un front rod de un cliente minero y entregarlo con evidencia de calidad. (2) Diagnosticar por qué el sistema HVOF se detuvo durante una corrida. (3) Determinar si una pieza que falló en mina antes de su PCR fue mal recubierta |
| Convenciones | Eventos en inglés, en pasado, en PascalCase. Un evento por post-it. Se permite duplicar; se depura al ordenar |

### Paso 4. Generación de Domain Events

Durante veinticinco minutos cada integrante colocó, de forma individual y sin discutir, todos los eventos que recordaba del dominio. La tasa de generación decayó hacia el minuto veinte, señal de pasar al siguiente paso. Se obtuvieron setenta y nueve post-its, incluidos duplicados y eventos que después se reformularon. El tablero, tal como quedó antes de ordenar:

```mermaid
flowchart TB
    classDef evento fill:#FFA726,stroke:#E65100,color:#000

    subgraph W["Tablero — zona OPEN (sin orden)"]
        direction TB
        subgraph R1 [" "]
            direction LR
            a1["ComponentReceived"]:::evento
            a2["QualityCertificateIssued"]:::evento
            a3["FeederZeroFeedrateAborted"]:::evento
            a4["SpraySessionStarted"]:::evento
            a5["ComponentReturnedFromField"]:::evento
            a6["RoleAssigned"]:::evento
            a7["PlcTagFileImported"]:::evento
            a8["AlertAcknowledged"]:::evento
            a1 ~~~ a2 ~~~ a3 ~~~ a4 ~~~ a5 ~~~ a6 ~~~ a7 ~~~ a8
        end
        subgraph R2 [" "]
            direction LR
            b1["HvofSystemRegistered"]:::evento
            b2["PrematureFailureDetected"]:::evento
            b3["ParameterOutOfRangeDetected"]:::evento
            b4["RecuperationCreated"]:::evento
            b5["RootCauseConfirmed"]:::evento
            b6["SubscriptionActivated"]:::evento
            b7["HopperOverpressureBlocked"]:::evento
            b8["PcrComplianceReportGenerated"]:::evento
            b1 ~~~ b2 ~~~ b3 ~~~ b4 ~~~ b5 ~~~ b6 ~~~ b7 ~~~ b8
        end
        subgraph R3[" "]
            direction LR
            c1["TelemetryBatchIngested"]:::evento
            c2["OrganizationRegistered"]:::evento
            c3["SuspectPartIdentified"]:::evento
            c4["ComponentDelivered"]:::evento
            c5["RecipeDefined"]:::evento
            c6["CriticalFaultAlertRaised"]:::evento
            c7["ServiceLifeRecorded"]:::evento
            c8["SpraySessionCompleted"]:::evento
            c1 ~~~ c2 ~~~ c3 ~~~ c4 ~~~ c5 ~~~ c6 ~~~ c7 ~~~ c8
        end
        subgraph R4[" "]
            direction LR
            d1["FaultCaseOpened"]:::evento
            d2["CustomerRegistered"]:::evento
            d3["TagMappingConfirmed"]:::evento
            d4["SpindleRotationFaulted"]:::evento
            d5["PcrTargetDefined"]:::evento
            d6["OutOfRangeAlertRaised"]:::evento
            d7["RecuperationClosed"]:::evento
            d8["DiagnosticRulesApplied"]:::evento
            d1 ~~~ d2 ~~~ d3 ~~~ d4 ~~~ d5 ~~~ d6 ~~~ d7 ~~~ d8
        end
        subgraph R5[" "]
            direction LR
            e1["PlanSelected"]:::evento
            e2["RecurringFaultPatternDetected"]:::evento
            e3["ProcessReadingRecorded"]:::evento
            e4["TimedShutdownFaultTriggered"]:::evento
            e5["SessionReportGenerated"]:::evento
            e6["HvofSubsystemRegistered"]:::evento
            e7["ProbableCauseSuggested"]:::evento
            e8["UserAuthenticated"]:::evento
            e9["HvofPartRegistered"]:::evento
            e1 ~~~ e2 ~~~ e3 ~~~ e4 ~~~ e5 ~~~ e6 ~~~ e7 ~~~ e8 ~~~ e9
        end
        subgraph R6[" "]
            direction LR
            f1["SpraySessionAborted"]:::evento
            f2["TagMappingProposed"]:::evento
            f3["PcrTargetMet"]:::evento
            f4["FaultCaseClosed"]:::evento
            f5["EvidenceExported"]:::evento
            f6["AlertDelivered"]:::evento
            f7["TelemetryStreamInterrupted"]:::evento
            f8["DustHouseOverloaded"]:::evento
            f1 ~~~ f2 ~~~ f3 ~~~ f4 ~~~ f5 ~~~ f6 ~~~ f7 ~~~ f8
        end
        subgraph R7[" "]
            direction LR
            g1["FaultFlagActivated"]:::evento
            g2["PrematureFailureCorrelatedWithSession"]:::evento
            g3["DiagnosticRuleCreated"]:::evento
            g4["HvofSystemStatusChanged"]:::evento
            g5["FaultFrequencyReportGenerated"]:::evento
            g6["AlertEscalated"]:::evento
            g7["VisitorSubscribedToNewsletter"]:::evento
            g8["ManualDiagnosisRequired"]:::evento
            g1 ~~~ g2 ~~~ g3 ~~~ g4 ~~~ g5 ~~~ g6 ~~~ g7 ~~~ g8
        end
        subgraph R8[" "]
            direction LR
            h1["SubscriptionExpired"]:::evento
            h2["NotificationPreferenceUpdated"]:::evento
            h3["FaultSymptomsRecorded"]:::evento
            h4["XAxisMotionFaulted"]:::evento
            h5["AccessDenied"]:::evento
            h6["FlameTemperatureOutOfRange"]:::evento
            h7["HourmeterAtDeliveryRecorded"]:::evento
            h8["ComponentMarkedInProcess"]:::evento
            h1 ~~~ h2 ~~~ h3 ~~~ h4 ~~~ h5 ~~~ h6 ~~~ h7 ~~~ h8
        end
        subgraph R9[" "]
            direction LR
            i1["RecipeApplicabilityDefined"]:::evento
            i2["RecipeApproved"]:::evento
            i3["DerivedParameterDefined"]:::evento
            i4["UnitPreferenceUpdated"]:::evento
            i5["SprayingStarted"]:::evento
            i6["SprayingStopped"]:::evento
            i7["UnassignedSessionOpened"]:::evento
            i8["RecipeMismatchDetected"]:::evento
            i1 ~~~ i2 ~~~ i3 ~~~ i4 ~~~ i5 ~~~ i6 ~~~ i7 ~~~ i8
        end
        subgraph R10[" "]
            direction LR
            j1["RecipeVerified"]:::evento
            j2["DerivedParameterComputed"]:::evento
            j3["ReportTemplateCreated"]:::evento
            j4["ReportTemplateShared"]:::evento
            j5["ReportGeneratedFromTemplate"]:::evento
            j6["RecipeNotFoundFaulted"]:::evento
            j1 ~~~ j2 ~~~ j3 ~~~ j4 ~~~ j5 ~~~ j6
        end
        R1 ~~~ R2 ~~~ R3 ~~~ R4 ~~~ R5 ~~~ R6 ~~~ R7 ~~~ R8 ~~~ R9 ~~~ R10
    end
```

Durante la depuración se tomaron dos decisiones que quedaron registradas para el paso siguiente:

- Los eventos de falla específicos del PLC (*FeederZeroFeedrateAborted*, *HopperOverpressureBlocked*, *SpindleRotationFaulted*, *XAxisMotionFaulted*, *TimedShutdownFaultTriggered*, *DustHouseOverloaded*, *RecipeNotFoundFaulted*) se agruparon bajo un evento genérico *FaultFlagActivated* con el tipo de falla como atributo. Esto evita que el tablero tenga un post-it por cada uno de los más de treinta tags de falla del PLC y refleja cómo lo procesa el sistema: el tag mapeado como indicador de falla se activa, y eso abre el caso.
- *FlameTemperatureOutOfRange* se absorbió en *ParameterOutOfRangeDetected*, por la misma razón. Este evento lleva como atributo la banda alcanzada (advertencia o parada), ya que la receta define bandas de umbral y no un único rango.

### Paso 5. Ordenamiento cronológico

Aquí comenzó la discusión. El equipo ordenó los eventos de izquierda a derecha y, al hacerlo, aparecieron dos flujos concurrentes que se representaron como carriles: mientras la sesión de rociado registra lecturas, en paralelo pueden abrirse casos de falla y generarse alertas. También aparecieron dos flujos alternativos: la sesión puede terminar completada o abortada, y puede abrirse sin orden asignada cuando el PLC reporta rociado activo sin que el operador haya iniciado una sesión.

```mermaid
flowchart LR
    classDef evento fill:#FFA726,stroke:#E65100,color:#000
    classDef fase fill:#FAFAFA,stroke:#BDBDBD,color:#616161

    subgraph F0["0. Configuración"]
        direction TB
        OrganizationRegistered:::evento --> PlanSelected:::evento --> SubscriptionActivated:::evento --> RoleAssigned:::evento --> UnitPreferenceUpdated:::evento
        HvofSystemRegistered:::evento --> HvofSubsystemRegistered:::evento --> HvofPartRegistered:::evento --> PlcTagFileImported:::evento --> TagMappingProposed:::evento --> TagMappingConfirmed:::evento
        TagMappingConfirmed --> RecipeDefined:::evento --> RecipeApplicabilityDefined:::evento --> RecipeApproved:::evento
        TagMappingConfirmed --> DerivedParameterDefined:::evento
        CustomerRegistered:::evento --> PcrTargetDefined:::evento
        DiagnosticRuleCreated:::evento
        ReportTemplateCreated:::evento --> ReportTemplateShared:::evento
    end

    subgraph F1["1. Recepción"]
        direction TB
        ComponentReceived:::evento --> RecuperationCreated:::evento --> ComponentMarkedInProcess:::evento
    end

    subgraph F2["2. Corrida de rociado"]
        direction TB
        SpraySessionStarted:::evento --> RecipeVerified:::evento --> TelemetryBatchIngested:::evento --> ProcessReadingRecorded:::evento
        ProcessReadingRecorded --> DerivedParameterComputed:::evento
        ProcessReadingRecorded --> SprayingStarted:::evento --> SprayingStopped:::evento
        SprayingStopped --> SpraySessionCompleted:::evento
        SprayingStopped --> SpraySessionAborted:::evento
        UnassignedSessionOpened:::evento -. requiere vincular orden .-> SpraySessionStarted
    end

    subgraph F2B["2b. Carril concurrente — Desviaciones y fallas"]
        direction TB
        ParameterOutOfRangeDetected:::evento --> OutOfRangeAlertRaised:::evento --> AlertDelivered:::evento --> AlertAcknowledged:::evento
        RecipeMismatchDetected:::evento --> CriticalFaultAlertRaised:::evento
        FaultFlagActivated:::evento --> FaultCaseOpened:::evento --> FaultSymptomsRecorded:::evento --> DiagnosticRulesApplied:::evento
        DiagnosticRulesApplied --> ProbableCauseSuggested:::evento --> SuspectPartIdentified:::evento --> CriticalFaultAlertRaised
        DiagnosticRulesApplied --> ManualDiagnosisRequired:::evento
        SuspectPartIdentified --> RootCauseConfirmed:::evento --> FaultCaseClosed:::evento
        ManualDiagnosisRequired --> RootCauseConfirmed
        FaultCaseClosed --> RecurringFaultPatternDetected:::evento
        TelemetryStreamInterrupted:::evento
    end

    subgraph F3["3. Cierre y entrega"]
        direction TB
        RecuperationClosed:::evento --> HourmeterAtDeliveryRecorded:::evento --> QualityCertificateIssued:::evento --> ComponentDelivered:::evento
        SessionReportGenerated:::evento
    end

    subgraph F4["4. Campo y PCR"]
        direction TB
        ComponentReturnedFromField:::evento --> ServiceLifeRecorded:::evento
        ServiceLifeRecorded --> PcrTargetMet:::evento
        ServiceLifeRecorded --> PrematureFailureDetected:::evento --> PrematureFailureCorrelatedWithSession:::evento
    end

    subgraph F5["5. Reportes"]
        direction TB
        ReportGeneratedFromTemplate:::evento
        EvidenceExported:::evento
        FaultFrequencyReportGenerated:::evento
        PcrComplianceReportGenerated:::evento
    end

    F0 --> F1 --> F2 --> F3 --> F4 --> F5
    ProcessReadingRecorded -. dispara .-> ParameterOutOfRangeDetected
    DerivedParameterComputed -. dispara .-> ParameterOutOfRangeDetected
    ProcessReadingRecorded -. dispara .-> FaultFlagActivated
    RecipeVerified -. si no aplica .-> RecipeMismatchDetected
    SpraySessionCompleted --> RecuperationClosed
    SpraySessionAborted -. requiere nueva corrida .-> SpraySessionStarted
```

Al ordenar, el equipo hizo explícitas cinco cosas que estaban implícitas:

- *HourmeterAtDeliveryRecorded* no existía en la generación inicial de todos; apareció cuando se preguntó "¿contra qué se compara el horómetro de retorno?". Sin ese dato, *ServiceLifeRecorded* no puede calcular horas logradas.
- *ManualDiagnosisRequired* apareció al preguntar "¿y si ninguna regla coincide?". Es el flujo alternativo de *DiagnosticRulesApplied*.
- *SpraySessionAborted* no cierra la orden: obliga a una nueva corrida. Por eso la flecha punteada regresa a *SpraySessionStarted*.
- *SprayingStarted* y *SprayingStopped* dividen la sesión en pasadas. La sesión la abre el operador porque el PLC no conoce la OF/WO, pero el rociado efectivo lo detecta el tag de estado de rociado activo.
- *RecipeVerified* ocurre entre el inicio de la sesión y la primera lectura: el sistema compara la receta cargada en el controlador con el tipo y modelo del componente de la orden. Si no corresponde, se dispara *RecipeMismatchDetected*.

### Paso 6. Actores y sistemas externos

Con la historia ya ordenada, el equipo identificó quién dispara cada cadena de eventos (post-its amarillos) y qué sistemas fuera de la plataforma participan (post-its azules). Siguiendo la guía, se colocó un actor al inicio de cada cadena y no en cada evento.

```mermaid
flowchart LR
    classDef evento fill:#FFA726,stroke:#E65100,color:#000
    classDef actor fill:#FFF176,stroke:#F9A825,color:#000
    classDef externo fill:#64B5F6,stroke:#1565C0,color:#000

    subgraph AC["Actores"]
        direction TB
        Adm["Administrador de organización"]:::actor
        Op["Operador HVOF"]:::actor
        SupOp["Supervisor de operación"]:::actor
        SupMant["Supervisor de mantenimiento de máquina"]:::actor
        IngCal["Ingeniero de calidad"]:::actor
        IngConf["Ingeniero de confiabilidad"]:::actor
        Compras["Analista de compras"]:::actor
        Vis["Visitante"]:::actor
    end

    subgraph EX["Sistemas externos"]
        direction TB
        Gw["Gateway PLC<br/>(Raspberry Pi + pylogix / simulador)"]:::externo
        Plc["PLC CompactLogix<br/>del sistema HVOF"]:::externo
        Mc["Mailchimp"]:::externo
    end

    subgraph EV["Inicio de cada cadena de eventos"]
        direction TB
        e1["OrganizationRegistered"]:::evento
        e2["PlanSelected"]:::evento
        e3["RoleAssigned"]:::evento
        e4["HvofSystemRegistered"]:::evento
        e5["PlcTagFileImported"]:::evento
        e6["TagMappingConfirmed"]:::evento
        e7["RecipeDefined"]:::evento
        e8["DerivedParameterDefined"]:::evento
        e9["DiagnosticRuleCreated"]:::evento
        e10["CustomerRegistered"]:::evento
        e11["PcrTargetDefined"]:::evento
        e12["ComponentReceived"]:::evento
        e13["RecuperationCreated"]:::evento
        e14["SpraySessionStarted"]:::evento
        e15["TelemetryBatchIngested"]:::evento
        e16["SprayingStarted"]:::evento
        e17["FaultFlagActivated"]:::evento
        e18["RootCauseConfirmed"]:::evento
        e19["SpraySessionCompleted / Aborted"]:::evento
        e20["RecuperationClosed"]:::evento
        e21["QualityCertificateIssued"]:::evento
        e22["ComponentReturnedFromField"]:::evento
        e23["PcrComplianceReportGenerated"]:::evento
        e24["ReportTemplateCreated"]:::evento
        e25["UnitPreferenceUpdated"]:::evento
        e26["AlertDelivered (EMAIL)"]:::evento
        e27["VisitorSubscribedToNewsletter"]:::evento
    end

    Adm --> e1 & e2 & e3
    SupMant --> e4 & e5 & e6 & e18
    IngCal --> e7 & e8 & e9 & e11 & e21 & e24
    SupOp --> e10 & e13 & e20
    Op --> e12 & e14 & e19
    IngConf --> e22 & e24 & e25
    Compras --> e23
    Vis --> e27

    Plc --> Gw --> e15
    Plc -. tag de falla .-> e17
    Plc -. tag SPRAY_ACTIVE .-> e16
    e26 --> Mc
    e27 --> Mc
```

Tres decisiones surgieron en este paso:

- El **PLC** y el **gateway** se modelaron como dos sistemas externos distintos. El PLC es la fuente del dato; el gateway es quien lo lee vía EtherNet/IP y lo envía a la plataforma por REST. Para la demostración del curso, el gateway será un simulador que expone el mismo contrato, de modo que la plataforma no distingue si el origen es hardware real o simulado.
- El **ingeniero de confiabilidad** de la minera (Asset Owner) es quien dispara *ComponentReturnedFromField*, no el proveedor. Es el único que sabe cuántas horas trabajó la pieza en mina. Esta observación fue la que consolidó a la minera como segundo segmento pagante.
- El **PLC** dispara *SprayingStarted* a través del tag de estado de rociado activo, y no el operador. Esto define que la sesión la abre una persona, pero las pasadas de rociado dentro de ella las detecta la máquina.

### Paso 7. Storytelling

Un integrante narró la historia completa recorriendo el tablero de izquierda a derecha, usando el caso de uso guía del front rod. La audiencia interrumpió cuando algo no cuadraba. Las incoherencias que no se pudieron resolver en la sesión se estacionaron como post-its rosados (hotspots).

```mermaid
flowchart LR
    classDef evento fill:#FFA726,stroke:#E65100,color:#000
    classDef problema fill:#F48FB1,stroke:#AD1457,color:#000

    TagMappingConfirmed:::evento
    P1["¿Qué pasa con una lectura cuyo tag<br/>aún no tiene mapeo confirmado?<br/>→ Se almacena como pendiente, no se descarta"]:::problema
    TagMappingConfirmed -.- P1

    RecuperationClosed:::evento
    P2["¿Se puede cerrar una orden cuya<br/>única sesión fue abortada?<br/>→ No. Requiere al menos una completada"]:::problema
    RecuperationClosed -.- P2

    QualityCertificateIssued:::evento
    P3["¿Se emite certificado si hubo lecturas<br/>fuera de la banda nominal de la receta?<br/>→ Sí, con no conformidad y justificación"]:::problema
    QualityCertificateIssued -.- P3

    ServiceLifeRecorded:::evento
    P4["¿PCR se mide en horas de horómetro<br/>o en meses calendario?<br/>→ Horas. Requiere horómetro de entrega"]:::problema
    ServiceLifeRecorded -.- P4

    PrematureFailureCorrelatedWithSession:::evento
    P5["¿La minera ve los parámetros crudos<br/>del proveedor?<br/>→ No. Ve cumplimiento por banda, no valores"]:::problema
    PrematureFailureCorrelatedWithSession -.- P5

    RecurringFaultPatternDetected:::evento
    P6["¿Quién define el umbral de recurrencia<br/>y en qué ventana de tiempo?<br/>→ Resuelto en el diseño: 3 casos del mismo parámetro<br/>y banda en 30 días, configurable por organización"]:::problema
    RecurringFaultPatternDetected -.- P6

    SuspectPartIdentified:::evento
    P7["¿Y si dos reglas coinciden con<br/>partes distintas?<br/>→ Gana la de mayor prioridad; ambas quedan registradas"]:::problema
    SuspectPartIdentified -.- P7

    SpraySessionStarted:::evento
    P8["¿Cómo sabe el sistema que empezó a rociar,<br/>si el PLC no conoce la OF/WO?<br/>→ La sesión la abre el operador; las pasadas<br/>las detecta el tag SPRAY_ACTIVE"]:::problema
    SpraySessionStarted -.- P8

    RecipeVerified:::evento
    P9["¿Y si el operador cargó la receta<br/>del cylinder block para un front rod?<br/>→ Alerta RECIPE_MISMATCH al iniciar la sesión"]:::problema
    RecipeVerified -.- P9
```

Ocho de los nueve hotspots se resolvieron en la sesión y sus decisiones se trasladaron directamente a los criterios de aceptación de las User Stories (US11, US18, US35, US40, US41, US26, US57 y US56 respectivamente). El hotspot P6 se resolvió al diseñar el bounded context Fault Diagnosis: un patrón se considera recurrente cuando el mismo parámetro sale de la misma banda en tres casos dentro de treinta días, con ambos valores configurables por organización (US29).

Durante la narración se capturaron también las primeras definiciones del lenguaje ubicuo, que se desarrollan en la sección 2.5:

| Término | Definición capturada en la sesión |
|---|---|
| Component | Pieza del cliente que se recupera (front rod, cylinder block). No confundir con las partes del sistema HVOF |
| HVOF Subsystem / HVOF Part | Subsistema del sistema HVOF (alimentador de polvo, consola de gases, chiller, manipulación, colector de polvo) y parte física dentro de él (hopper, disco dosificador, boquilla, spindle) |
| Recuperation | Orden de recuperación identificada por OF y WO; es el trabajo sobre un componente |
| Recipe | Conjunto de setpoints y bandas de umbral cargado en el controlador, aplicable a uno o más tipos y modelos de componente |
| Spray Session | Una corrida de rociado sobre un componente en un sistema HVOF. Una orden puede tener varias |
| Spray Pass | Intervalo de rociado efectivo dentro de una sesión, detectado desde el tag de estado del PLC |
| PCR Target | Horas de operación esperadas para el componente recuperado (Planned Component Replacement) |
| Fault Case | Caso abierto cuando un tag de falla se activa; se diagnostica, se confirma y se cierra |
| Suspect Part | Parte del sistema HVOF que las reglas señalan como probable responsable de la falla |

### Paso 8. Reverse storytelling

Como fase opcional, el equipo tomó el evento de mayor valor de negocio, *PrematureFailureDetected*, y recorrió la historia hacia atrás preguntando repetidamente "¿qué tuvo que ocurrir antes para que esto pasara?". El ejercicio confirmó la cadena de trazabilidad completa y reveló un evento que faltaba.

```mermaid
flowchart RL
    classDef evento fill:#FFA726,stroke:#E65100,color:#000
    classDef nuevo fill:#FFA726,stroke:#AD1457,stroke-width:3px,color:#000

    A["PrematureFailureDetected"]:::evento
    B["ServiceLifeRecorded"]:::evento
    C["ComponentReturnedFromField"]:::evento
    D["ComponentDelivered"]:::evento
    E["HourmeterAtDeliveryRecorded"]:::evento
    F["QualityCertificateIssued"]:::evento
    G["RecuperationClosed"]:::evento
    H["SpraySessionCompleted"]:::evento
    I["ProcessReadingRecorded"]:::evento
    J["RecipeVerified"]:::evento
    K["SpraySessionStarted"]:::evento
    L["RecuperationCreated"]:::evento
    M["ComponentReceived"]:::evento
    N["PcrTargetDefined"]:::evento
    O["CustomerLinkedToAssetOwnerOrganization"]:::nuevo

    A -->|"¿qué lo disparó?"| B -->|"¿qué lo disparó?"| C
    C -->|"¿qué debió existir?"| D --> E --> F --> G --> H --> I --> J --> K --> L --> M
    B -->|"¿contra qué se comparó?"| N
    C -->|"¿quién pudo registrarlo?"| O
```

El evento descubierto, *CustomerLinkedToAssetOwnerOrganization*, resuelve una pregunta que nadie había hecho: ¿cómo puede un ingeniero de confiabilidad de la minera registrar el retorno de una pieza si la minera fue registrada como *Customer* por Fesa y no tiene cuenta propia? La respuesta es que cuando una organización Asset Owner se suscribe con el mismo RUC que un cliente ya registrado por un proveedor, ambos registros se vinculan. Este evento dio origen al segundo escenario de la US13.

### Paso 9. Cierre

Al terminar la sesión el equipo evaluó los resultados contra los tres criterios que propone la guía:

**Entendimiento compartido del dominio.** Los integrantes sin experiencia en planta pudieron narrar la historia completa del front rod sin ayuda al final de la sesión. La distinción entre *Component* (pieza del cliente) y *HVOF Part* (parte física de un subsistema del sistema HVOF), que había generado confusión en reuniones previas, quedó resuelta.

**Problemas identificados.** Nueve hotspots, ocho resueltos en sesión y uno resuelto durante el diseño del bounded context Fault Diagnosis. Las decisiones tomadas se convirtieron en criterios de aceptación, lo que evitó que las ambigüedades llegaran a la implementación.

**Primeras definiciones del lenguaje ubicuo.** Nueve términos capturados, que constituyen el punto de partida del glosario de la sección 2.5.

**Trazabilidad hacia las User Stories.** Los eventos ordenados en el Paso 5 se distribuyen en las épicas del Capítulo III de la siguiente forma:

| Fase del tablero | Eventos | Épica | User Stories |
|---|---|---|---|
| 0. Configuración | OrganizationRegistered, RoleAssigned, PlanSelected, SubscriptionActivated, UnitPreferenceUpdated | E01, E02 | US01–US06, US58 |
| 0. Configuración | HvofSystemRegistered, HvofSubsystemRegistered, HvofPartRegistered, PlcTagFileImported … TagMappingConfirmed, RecipeDefined … RecipeApproved, DerivedParameterDefined, DiagnosticRuleCreated | E03, E06 | US07–US12, US53–US55, US28 |
| 0. Configuración | CustomerRegistered, PcrTargetDefined | E04 | US13, US16 |
| 0. Configuración | ReportTemplateCreated, ReportTemplateShared | E08 | US59–US61, US63 |
| 1. Recepción | ComponentReceived, RecuperationCreated | E04 | US14, US15 |
| 2. Corrida | SpraySessionStarted, RecipeVerified, SprayingStarted/Stopped, UnassignedSessionOpened, DerivedParameterComputed … SpraySessionCompleted/Aborted | E05 | US19–US24, US55–US57 |
| 2b. Desviaciones | ParameterOutOfRangeDetected, RecipeMismatchDetected, OutOfRangeAlertRaised, AlertDelivered | E05, E07 | US21, US31–US34, US56 |
| 2b. Fallas | FaultFlagActivated … RecurringFaultPatternDetected | E06 | US25–US30 |
| 3. Cierre y entrega | RecuperationClosed, QualityCertificateIssued, ComponentDelivered | E04, E08 | US17, US18, US35, US36 |
| 4. Campo y PCR | ComponentReturnedFromField … PrematureFailureCorrelatedWithSession | E09 | US39–US43 |
| 5. Reportes | ReportGeneratedFromTemplate, EvidenceExported, FaultFrequencyReportGenerated, PcrComplianceReportGenerated | E08, E09 | US37, US38, US42, US62, US64 |
| Externos | AlertDelivered (EMAIL), VisitorSubscribedToNewsletter | E11, E10 | US49, US51, US52 |

**Siguientes pasos acordados.** (1) Validar el hotspot P6 en las entrevistas con supervisores de mantenimiento. (2) Llevar el tablero ordenado al Design-Level Event Storming para identificar Commands, Aggregates, Policies y Read Models por bounded context. (3) Completar el glosario de lenguaje ubicuo. Responsable de los siguientes pasos: la facilitadora de la sesión.


## 2.5. Ubiquitous Language.

El siguiente glosario reúne los términos del dominio de recuperación de componentes mediante recubrimiento HVOF, tal como los utilizan los especialistas de las empresas de servicio y los responsables de mantenimiento y confiabilidad de las mineras. Su propósito es que todos los integrantes del equipo y los stakeholders se refieran a cada concepto con una sola palabra y un solo significado, y que ese mismo vocabulario se refleje en las User Stories, los diagramas y el código. Se excluyen deliberadamente términos de ingeniería de software; solo se incluyen conceptos del negocio.

Los términos se presentan en inglés, con su equivalente en español entre paréntesis cuando difiere, y agrupados por área del dominio. Las primeras definiciones fueron capturadas durante el Big Picture Event Storming (sección 2.4) y refinadas a partir de las entrevistas con los segmentos objetivo.

Las definiciones de proceso y recubrimiento se basan en el glosario de proyección térmica de Gordon England (s.f.), en la guía de parámetros de proceso de Oerlikon Metco (2025) y en la literatura sobre control de calidad HVOF (Khan et al., 2019; Mauer, 2022). Los términos de control industrial y comunicación con el PLC se toman de la documentación de Rockwell Automation (2019, 2025) y de ODVA (2015, 2020). Los conceptos de alarma y gestión de alarmas siguen la norma ANSI/ISA-18.2 (International Society of Automation, 2016). Los términos de reemplazo planificado de componentes se basan en la documentación de gestión de equipos mineros de Caterpillar (2017) y en la literatura de gestión de activos (AMS, 2025). Los términos propios de la operación del proveedor (OF, WO, segmento, operación, nomenclatura de tags) provienen del conocimiento directo de planta del equipo y de las entrevistas de needfinding (sección 2.2).

### 2.5.1. Organizaciones y roles

| Término | Definición |
|---|---|
| **Recuperation Supplier** (Proveedor de recuperación) | Empresa que ofrece el servicio de recuperación de componentes mediante recubrimiento HVOF a terceros. Opera una o más celdas HVOF y atiende a varios clientes. Es el primer segmento objetivo. |
| **Asset Owner** (Propietario de activos) | Empresa, típicamente minera, dueña de los componentes que se envían a recuperar. Recibe la pieza recuperada, la pone en operación y conoce su desempeño real en campo. Es el segundo segmento objetivo. |
| **Organization** (Organización) | Empresa registrada en la plataforma, ya sea como Recuperation Supplier o como Asset Owner. Cada organización tiene sus propios usuarios, celdas, componentes y suscripción. |
| **Customer** (Cliente) | Empresa a la que un Recuperation Supplier le presta el servicio. Un Customer puede existir sin tener cuenta en la plataforma; cuando la misma empresa se registra como Asset Owner, ambos registros se vinculan por RUC. |
| **HVOF Operator** (Operador HVOF) | Técnico que opera el sistema HVOF: inicia y finaliza las corridas, monta la pieza y atiende las alertas durante la operación. |
| **Operation Supervisor** (Supervisor de operación) | Responsable del flujo de trabajo del taller: registra clientes y órdenes de recuperación, cierra las órdenes y valida los reportes de sesión. |
| **Machine Maintenance Supervisor** (Supervisor de mantenimiento de máquina) | Responsable de la disponibilidad del sistema HVOF: registra la celda y sus partes, carga y confirma el mapeo de tags del PLC, y confirma la causa raíz de los casos de falla. |
| **Quality Engineer** (Ingeniero de calidad) | Responsable de que el recubrimiento cumpla la especificación: define rangos nominales, PCR objetivo y reglas de diagnóstico, y emite los certificados de calidad. |
| **Reliability Engineer** (Ingeniero de confiabilidad) | Especialista del Asset Owner que da seguimiento a la vida útil de los componentes en operación y registra su retorno de campo. |
| **Procurement Analyst** (Analista de compras) | Responsable del Asset Owner que evalúa el desempeño de los proveedores de recuperación para sustentar decisiones contractuales. |
| **Plan** | Modalidad de suscripción a la plataforma. El plan **Operator** está dirigido a Recuperation Suppliers y se cobra por celda monitoreada; el plan **Asset Owner** está dirigido a propietarios de activos y se cobra por volumen de componentes bajo seguimiento. |
| **Subscription** (Suscripción) | Vínculo vigente entre una organización y un plan, con fecha de inicio y fin. Determina qué capacidades de la plataforma están habilitadas. |

### 2.5.2. Componentes y trazabilidad

| Término | Definición |
|---|---|
| **Component** (Componente / Pieza) | Pieza física del cliente que se somete al proceso de recuperación: front rod, cylinder block, rod assembly, rear cylinder. Se identifica por número de serie y part number. **No debe confundirse con HVOF Cell Part.** |
| **Component Type** (Tipo de componente) | Clasificación funcional del componente según su forma y aplicación (por ejemplo, front rod o cylinder block). Junto con el modelo de máquina, define el PCR objetivo. |
| **Machine Model** (Modelo de máquina) | Modelo del equipo minero al que pertenece el componente (por ejemplo, Caterpillar 797F o 793D). Un mismo tipo de componente tiene distinto PCR según el modelo. |
| **Part Number** | Código del fabricante que identifica el diseño del componente. Dos componentes con el mismo part number son intercambiables. |
| **Serial Number** (Número de serie) | Identificador único de una unidad física de componente. Dos componentes con el mismo part number tienen distinto número de serie. |
| **Recuperation** (Recuperación / Orden de recuperación) | Trabajo de recubrimiento realizado sobre un componente, identificado por su OF y su WO. Registra el horómetro de ingreso, el peso, el lote de polvo y las sesiones de rociado ejecutadas. Una recuperación puede requerir más de una sesión. |
| **Manufacturing Order — OF** (Orden de fabricación) | Identificador que el proveedor asigna al trabajo en su sistema de planta. Es el código con el que la pieza circula por el taller. |
| **Work Order — WO** (Orden de trabajo) | Identificador del servicio acordado con el cliente. Es el código con el que el cliente reconoce el trabajo. Una recuperación tiene exactamente una OF y una WO. |
| **Hourmeter** (Horómetro) | Contador de horas de operación acumuladas de un componente. Se registra al ingreso al taller y al momento de la entrega, y sirve como referencia para calcular la vida útil lograda en campo. |
| **Powder Lot** (Lote de polvo) | Identificación del material de aporte utilizado en el recubrimiento: proveedor, número de lote y composición química. Se vincula a la recuperación para trazabilidad del material. |
| **Delivery** (Entrega) | Momento en que el componente recuperado sale del taller hacia el cliente. Marca el inicio de su periodo de operación en campo. |

### 2.5.3. Vida útil y desempeño en campo

| Término | Definición |
|---|---|
| **PCR — Planned Component Replacement** (Reemplazo planificado de componentes) | Práctica de las mineras de reemplazar componentes críticos en un momento planificado, antes de que fallen, según una vida útil esperada. |
| **PCR Target** (PCR objetivo) | Cantidad de horas de operación que un componente recuperado debería alcanzar antes de su siguiente reemplazo planificado. Se define por tipo de componente y modelo de máquina. Es el estándar contra el cual se evalúa el desempeño real. |
| **Field Return** (Retorno de campo) | Momento en que un componente que estaba en operación en la mina regresa al proveedor, ya sea porque alcanzó su PCR o porque falló antes. Lo registra el Asset Owner, que es quien conoce el horómetro real. |
| **Service Life** (Vida útil lograda) | Horas de operación efectivamente alcanzadas por un componente recuperado, calculadas como la diferencia entre el horómetro al retorno y el horómetro a la entrega. |
| **PCR Met** (PCR alcanzado) | Condición en la que la vida útil lograda es igual o superior al PCR objetivo. Indica que el recubrimiento cumplió su propósito. |
| **Premature Failure** (Falla prematura) | Condición en la que un componente retorna de campo con una vida útil lograda inferior al PCR objetivo. Es el evento de mayor valor analítico del dominio, porque obliga a revisar si el origen estuvo en el proceso de recubrimiento. |
| **PCR Compliance Rate** (Tasa de cumplimiento de PCR) | Proporción de componentes que alcanzaron su PCR sobre el total de componentes retornados en un periodo. Puede calcularse por proveedor, por modelo de máquina o por tipo de componente. |
| **Supplier Performance** (Desempeño de proveedor) | Evaluación que hace el Asset Owner de un Recuperation Supplier en función de la tasa de cumplimiento de PCR de los componentes que este recuperó. |

### 2.5.4. Sistema HVOF y sus partes

| Término | Definición |
|---|---|
| **HVOF — High Velocity Oxygen Fuel** | Proceso de proyección térmica en el que un polvo metálico es fundido y proyectado a alta velocidad mediante la combustión de oxígeno y combustible, para depositar una capa protectora sobre la superficie de un componente. |
| **Thermal Spray** (Proyección térmica) | Familia de procesos de recubrimiento a la que pertenece HVOF. En este dominio se usa como sinónimo del proceso de recuperación. |
| **HVOF System** (Sistema HVOF) | Unidad completa de equipo que ejecuta el proceso: pistola, alimentador, sistema de gases, manipulador de ejes, colector de polvo y PLC de control. Es el activo que el Recuperation Supplier opera y que la plataforma monitorea. |
| **HVOF Subsystem / HVOF Part** (Subsistema o parte del sistema) | Subsistema del sistema HVOF (feeder, consola de gases, chiller, ejes…) y parte física dentro de él, que puede ser origen de una falla: feeder, hopper, spindle, ejes, dust collector, nozzle, unidad de enfriamiento. **No debe confundirse con Component**, que es la pieza del cliente. |
| **Powder Feeder** (Alimentador de polvo) | Parte que dosifica el polvo metálico hacia la pistola a una tasa controlada. Su falla más frecuente es la detención por feedrate cero. |
| **Hopper** (Tolva) | Depósito de polvo que alimenta al feeder. Una sobrepresión en la tolva indica bloqueo aguas abajo. |
| **Spindle** (Husillo) | Eje rotatorio que hace girar el componente durante el rociado para lograr un recubrimiento uniforme. |
| **X Axis / Z Axis** (Ejes X / Z) | Ejes del manipulador que desplazan la pistola a lo largo y en profundidad respecto al componente. |
| **Dust Collector / Dust House** (Colector de polvo) | Sistema de extracción que captura el polvo no adherido. Su sobrecarga afecta la calidad del recubrimiento. |
| **Nozzle** (Boquilla) | Extremo de la pistola por donde sale el chorro de partículas. Es una parte de desgaste. |
| **Equipment Status** (Estado de la celda) | Condición operativa de la celda: activa, en mantenimiento o fuera de servicio. Solo una celda activa puede iniciar sesiones de rociado. |

### 2.5.5. Proceso de rociado y monitoreo

| Término | Definición |
|---|---|
| **Spray Session** (Sesión de rociado / Corrida) | Ejecución continua del proceso de rociado sobre un componente en una celda, con inicio y fin definidos. Pertenece a una recuperación y es operada por un operador HVOF. Termina completada o abortada. |
| **Process Parameter** (Parámetro de proceso) | Magnitud física que caracteriza el proceso y cuyo valor determina la calidad del recubrimiento: presión de oxígeno, presión de combustible, presión de gas portador, temperatura de llama, feedrate, presión de tolva, velocidad del spindle, posición de ejes. |
| **Nominal Range** (Rango nominal) | Intervalo de valores mínimo y máximo dentro del cual un parámetro de proceso se considera correcto para una celda determinada. Lo define el ingeniero de calidad. |
| **Process Reading** (Lectura de proceso) | Valor de un parámetro en un instante determinado durante una sesión de rociado, con su marca de tiempo y su unidad. |
| **Telemetry** (Telemetría) | Flujo de lecturas de proceso que llega automáticamente desde el PLC de la celda a la plataforma durante una sesión. |
| **Deviation** (Desviación) | Lectura de proceso cuyo valor está fuera del rango nominal de su parámetro. Genera una alerta al operador. |
| **PLC — Programmable Logic Controller** (Controlador lógico programable) | Controlador industrial de la celda HVOF que gobierna el proceso y expone en tiempo real los valores de los parámetros y los indicadores de falla. |
| **PLC Tag** | Variable nombrada dentro del PLC que contiene un valor del proceso o un indicador de estado o falla. Cada celda tiene su propio conjunto de tags con nombres definidos por el integrador. |
| **Tag Mapping** (Mapeo de tags) | Asociación entre un tag del PLC y la parte de la celda y el parámetro de proceso que representa. La plataforma lo propone automáticamente a partir del nombre del tag y el supervisor lo confirma. |
| **Fault Flag** (Indicador de falla) | Tag del PLC de tipo booleano que se activa cuando ocurre una condición de falla en una parte de la celda. Su activación abre un caso de falla. |
| **Gateway** | Dispositivo o software que lee los tags del PLC y los envía a la plataforma. En operación real es un equipo conectado a la red industrial; en la demostración, un simulador que expone el mismo contrato. |

### 2.5.6. Fallas y diagnóstico

| Término | Definición |
|---|---|
| **Fault Case** (Caso de falla) | Registro que se abre automáticamente cuando un indicador de falla se activa durante una sesión. Agrupa los síntomas, la causa probable sugerida, la parte sospechosa y la causa raíz confirmada. Pasa por los estados abierto, diagnosticado, confirmado y cerrado. |
| **Fault Type** (Tipo de falla) | Clasificación de la falla según el indicador que la originó: detención del feeder por feedrate cero, sobrepresión de tolva, falla de rotación del spindle, falla de movimiento de eje, paro por temporizador, parada de emergencia, entre otros. |
| **Symptom** (Síntoma) | Valor de un parámetro de proceso registrado en el momento en que ocurrió la falla. El conjunto de síntomas es la evidencia sobre la que se aplican las reglas de diagnóstico. |
| **Diagnostic Rule** (Regla de diagnóstico / Regla causa-efecto) | Relación definida por el ingeniero de calidad entre un tipo de falla, una condición sobre un parámetro, una causa probable y una parte sospechosa. Es conocimiento experto formalizado. |
| **Probable Cause** (Causa probable) | Explicación de la falla sugerida por la regla de diagnóstico que coincidió con los síntomas. No es definitiva hasta que el supervisor la confirme. |
| **Suspect Part** (Parte sospechosa) | Parte de la celda que la regla de diagnóstico señala como probable origen de la falla. Es lo que le indica a mantenimiento qué revisar. |
| **Root Cause** (Causa raíz) | Causa real de la falla, confirmada por el supervisor de mantenimiento tras la revisión física. Puede coincidir o no con la causa probable sugerida. |
| **Corrective Action** (Acción correctiva) | Intervención realizada sobre la celda para resolver la causa raíz. Se registra al confirmar el caso. |
| **Recurring Fault Pattern** (Patrón de falla recurrente) | Condición en la que una misma parte acumula casos de falla del mismo tipo por encima de un umbral dentro de un periodo. Anticipa un problema mayor. |

### 2.5.7. Alertas y evidencia de calidad

| Término | Definición |
|---|---|
| **Alert** (Alerta) | Aviso dirigido a un usuario cuando ocurre una desviación, una falla crítica, un patrón recurrente o una falla prematura. Se entrega en la plataforma y, opcionalmente, por correo electrónico. |
| **Severity** (Severidad) | Nivel de importancia de una alerta: informativa, advertencia o crítica. Determina a quién se dirige y si escala en caso de no atenderse. |
| **Alert Rule** (Regla de alerta) | Configuración que define, para una organización, qué tipos de evento generan alertas, con qué severidad y por qué canal. |
| **Acknowledgement** (Atención de alerta) | Acción de un usuario que marca una alerta como revisada. Una alerta crítica no atendida en el tiempo configurado escala al administrador. |
| **Quality Certificate** (Certificado de calidad) | Documento emitido por el ingeniero de calidad al cerrar una recuperación, que resume el cumplimiento de cada parámetro de proceso respecto a su rango nominal durante las sesiones ejecutadas. Es la evidencia que el proveedor entrega al cliente. |
| **Parameter Compliance** (Cumplimiento por parámetro) | Indicación, dentro del certificado, de si las lecturas de un parámetro se mantuvieron dentro del rango nominal durante toda la recuperación. |
| **Non-conformity** (No conformidad) | Condición del certificado cuando uno o más parámetros presentaron desviaciones. Requiere una justificación del ingeniero de calidad para poder emitirse. |
| **Session Report** (Reporte de sesión) | Resumen de una sesión de rociado: total de lecturas, desviaciones por parámetro y casos de falla ocurridos. |
| **Evidence Export** (Exportación de evidencia) | Conjunto de sesiones y certificados de un periodo, exportado para presentarse en una auditoría del cliente. |

### 2.5.8. Control industrial y red de la celda

| Término | Definición |
|---|---|
| **Allen-Bradley** | Marca de automatización industrial de Rockwell Automation. Es el fabricante del PLC que controla la celda HVOF. |
| **CompactLogix** | Familia de PLCs de Allen-Bradley utilizada en la celda. Expone sus tags en red mediante EtherNet/IP y organiza la lógica en programas y rutinas. |
| **EtherNet/IP** | Protocolo industrial abierto (basado en CIP) sobre Ethernet que permite leer y escribir tags del PLC desde un equipo externo. Es el medio por el que el gateway obtiene la telemetría. |
| **CIP — Common Industrial Protocol** | Protocolo de aplicación sobre el que funciona EtherNet/IP. Define cómo se identifican y consultan los tags. |
| **HMI — Human Machine Interface** (Interfaz hombre-máquina) | Pantalla táctil de la celda desde la que el operador ve valores de proceso, alarmas y arranca o detiene la máquina. Es la única fuente de información del operador cuando no existe la plataforma. |
| **Industrial Network Segment** (Segmento de red industrial) | Red aislada de la celda donde conviven el PLC, la HMI, los variadores y los módulos de comunicación. Tiene su propio rango de direcciones IP y no está expuesta a la red corporativa. |
| **IP Address of the PLC** (Dirección IP del PLC) | Dirección única del PLC dentro del segmento industrial. Es el dato de configuración que necesita el gateway para conectarse. |
| **Slot** | Posición del módulo procesador dentro del chasis del PLC. Junto con la IP, identifica el destino de la conexión. |
| **Communication Module / Anybus** (Módulo de comunicación) | Dispositivo que traduce entre protocolos industriales distintos dentro del segmento (por ejemplo, entre el PLC y un equipo que no habla EtherNet/IP). |
| **VFD — Variable Frequency Drive** (Variador de frecuencia) | Equipo que controla la velocidad de un motor. En la celda gobierna el spindle y los ejes; sus fallas se reportan al PLC como indicadores propios (por ejemplo, falla de velocidad del spindle). |
| **Gateway** (Puerta de enlace) | Equipo conectado al segmento industrial que lee los tags del PLC vía EtherNet/IP y los envía a la plataforma por red corporativa. En Fesa es un Raspberry Pi; en la demostración, un simulador con el mismo contrato. |
| **Polling Interval** (Intervalo de muestreo) | Frecuencia con la que el gateway lee los tags del PLC. En operación real es de 500 milisegundos; define la resolución temporal de la telemetría. |
| **Link Flapping** | Pérdida y recuperación intermitente del enlace de red entre el gateway y el PLC, generalmente por cableado defectuoso. Produce interrupciones en la telemetría. |

### 2.5.9. Tags, umbrales y lógica del PLC

| Término | Definición |
|---|---|
| **Tag** | Variable nombrada del PLC. Un PLC de celda HVOF puede tener más de diez mil tags; la plataforma solo monitorea el subconjunto relevante para el proceso y las fallas (alrededor de doscientos). |
| **Controller Tag / Program Tag** | Ámbito del tag dentro del PLC. Los controller tags son globales; los program tags pertenecen a un programa específico y se identifican con el prefijo del programa. |
| **Tag Path** (Ruta del tag) | Nombre completo con el que se accede a un tag, incluyendo su estructura (por ejemplo, `Mach_FLT.TimedShutdownFlt` o `Spindle.VFD.HSDFlt`). Es lo que la plataforma mapea a una parte y un parámetro. |
| **UDT — User Defined Type** (Tipo definido por el usuario) | Estructura de datos creada por el integrador que agrupa varios tags bajo un mismo nombre (por ejemplo, `Mach_FLT` agrupa todos los indicadores de falla de la máquina). El nombre del UDT suele indicar el subsistema, y por eso sirve para el mapeo automático. |
| **Tag Kind** (Tipo de tag) | Clasificación que hace la plataforma al mapear: lectura analógica (valor continuo de un parámetro), indicador de falla (booleano que abre un caso) o estado (booleano informativo, como *Running* o *Ready*). |
| **Setpoint — SP** (Consigna) | Valor objetivo de un parámetro que el operador o la receta fija en el PLC. |
| **Process Value — PV** (Valor de proceso) | Valor real medido del parámetro. La diferencia entre PV y SP indica qué tan bien controlado está el proceso. |
| **Warning Threshold — HW / LW** (Umbral de advertencia alto / bajo) | Límite del PLC a partir del cual se genera una alarma en la HMI sin detener el proceso. |
| **Shutdown Threshold — HSD / LSD** (Umbral de parada alto / bajo) | Límite del PLC a partir del cual la máquina se detiene automáticamente por seguridad. Un tag como `HSDFlt` indica que el valor superó el umbral alto de parada. |
| **Threshold Bands** (Bandas de umbral) | Relación entre los tres niveles de control: el rango nominal de la plataforma es el más estrecho (calidad), los umbrales de advertencia son intermedios (operación) y los de parada son los más amplios (seguridad). Una lectura puede estar fuera del rango nominal sin que el PLC haya generado alarma alguna. |
| **Alarm** (Alarma) | Aviso generado por el PLC en la HMI cuando un parámetro cruza un umbral de advertencia. No detiene la máquina. **No debe confundirse con Alert**, que es el aviso generado por la plataforma. |
| **Fault** (Falla) | Condición detectada por el PLC que impide continuar la operación. Se representa con un tag booleano de tipo indicador de falla. |
| **Timed Shutdown Fault** (Paro por temporizador) | Falla que el PLC declara cuando una condición anormal persiste más allá de un tiempo límite. Es la clase de falla más frecuente en la celda y suele tener como causa raíz un problema del feeder. |
| **Motion Fault** (Falla de movimiento) | Falla reportada por el control de un eje cuando este no alcanza la posición o velocidad comandada. |
| **Interlock** (Enclavamiento) | Condición de seguridad que debe cumplirse para permitir una acción (por ejemplo, puerta cerrada para permitir ignición). Su incumplimiento bloquea el proceso. |
| **Permissive** (Permisivo) | Conjunto de condiciones que deben ser verdaderas para que el PLC autorice arrancar o continuar el proceso. |
| **E-Stop — Emergency Stop** (Parada de emergencia) | Botón físico que corta la operación de forma inmediata. Su activación se registra como falla de máxima severidad. |
| **Fault Reset** (Reinicio de falla) | Acción del operador en la HMI para borrar una falla una vez resuelta su causa. Marca el fin del episodio de falla en el PLC. |
| **Machine State** (Estado de máquina) | Condición operativa reportada por el PLC: *Idle*, *Ready*, *Running*, *Faulted*. La plataforma la usa para saber si una sesión puede iniciar. |
| **Scan Cycle** (Ciclo de escaneo) | Tiempo que tarda el PLC en ejecutar toda su lógica y actualizar sus tags. Es el límite inferior de resolución de cualquier lectura. |

### 2.5.10. Proceso HVOF y calidad del recubrimiento

| Término | Definición |
|---|---|
| **Metalizado** (término coloquial) | Nombre con el que en el Perú se conoce al recubrimiento por proyección térmica en general. Los clientes suelen pedir "metalizar" una pieza cuando se refieren al servicio HVOF. |
| **Combustion Chamber** (Cámara de combustión) | Parte de la pistola donde se queman oxígeno y combustible para generar el chorro de gases a alta velocidad. |
| **Fuel** (Combustible) | Gas o líquido que se quema con oxígeno en la pistola (según el equipo, queroseno, propano o hidrógeno). Su presión es uno de los parámetros críticos del proceso. |
| **Oxygen** (Oxígeno) | Comburente del proceso. La relación oxígeno-combustible determina la temperatura y velocidad del chorro. |
| **Carrier Gas** (Gas portador) | Gas inerte, normalmente nitrógeno, que transporta el polvo desde el feeder hasta la pistola. Su presión afecta la estabilidad de la alimentación. |
| **Powder** (Polvo) | Material de aporte en forma de partículas finas que se funde y proyecta. En aplicaciones mineras predominan los carburos de tungsteno con cobalto o cromo. **No debe confundirse con Dust**, que es el residuo no adherido. |
| **Feedrate** (Tasa de alimentación) | Cantidad de polvo por unidad de tiempo que el feeder entrega a la pistola. Un feedrate cero durante la corrida indica bloqueo o vaciado del feeder. |
| **Ignition** (Ignición) | Encendido de la llama en la pistola al inicio de la corrida. Su falla impide comenzar el rociado. |
| **Flame** (Llama) | Chorro de gases en combustión que funde y acelera el polvo. Su temperatura es un parámetro de control. |
| **Spray Distance / Standoff** (Distancia de rociado) | Distancia entre la salida de la pistola y la superficie del componente. Afecta la temperatura y velocidad con que las partículas impactan. |
| **Traverse Speed** (Velocidad de traslación) | Velocidad con la que la pistola se desplaza a lo largo del componente durante la corrida. Determina el espesor por pasada. |
| **Rotation Speed / RPM** (Velocidad de rotación) | Velocidad a la que el spindle hace girar el componente. Junto con la traslación, define la uniformidad del recubrimiento. |
| **Pass** (Pasada) | Recorrido completo de la pistola a lo largo del componente. Un recubrimiento se construye con múltiples pasadas. |
| **Coating** (Recubrimiento) | Capa de material depositada sobre el componente. Es el producto final del proceso. |
| **Coating Thickness** (Espesor de recubrimiento) | Grosor de la capa depositada, medido después del rociado. Es la principal característica de aceptación del cliente. |
| **Porosity** (Porosidad) | Proporción de vacíos dentro del recubrimiento. Un recubrimiento HVOF de calidad tiene porosidad muy baja. |
| **Bond Strength** (Adherencia) | Resistencia de la unión entre el recubrimiento y el componente. Depende de la preparación superficial y de los parámetros de proceso. |
| **Surface Preparation / Grit Blasting** (Preparación superficial / Arenado) | Limpieza y rugosidad de la superficie del componente antes del rociado, mediante proyección de partículas abrasivas. Es condición para una buena adherencia. |
| **Masking** (Enmascarado) | Protección de las zonas del componente que no deben recibir recubrimiento. |
| **Finishing / Grinding** (Acabado / Rectificado) | Mecanizado posterior al rociado para llevar el componente a la dimensión final. No forma parte de la sesión de rociado pero sí de la recuperación. |
| **Rework** (Reproceso) | Repetición del rociado sobre un componente cuyo recubrimiento no cumplió la especificación. Requiere una nueva sesión dentro de la misma recuperación. |
| **Dust** (Residuo de polvo) | Partículas de polvo que no se adhirieron al componente y son capturadas por el colector. **No debe confundirse con Powder**. |
| **Deposition Efficiency** (Eficiencia de deposición) | Proporción del polvo alimentado que efectivamente queda adherido al componente. Un valor bajo indica desperdicio de material. |
| **Recipe / Parameter Set** (Receta) | Conjunto de setpoints definidos para un tipo de componente y un tipo de polvo. Es el origen de los rangos nominales que la plataforma monitorea. |

### 2.5.11. Contexto de los componentes mineros

| Término | Definición |
|---|---|
| **Mining Truck** (Camión minero) | Vehículo de acarreo de gran tonelaje (por ejemplo, Caterpillar 797F, 793D o 785C) al que pertenecen la mayoría de componentes recuperados. |
| **Suspension Cylinder / Strut** (Cilindro de suspensión) | Conjunto hidráulico que absorbe la carga del camión. Sus partes internas (front rod, rear cylinder, rod assembly) sufren desgaste abrasivo y son las que se recubren. |
| **Front Rod** (Vástago delantero) | Vástago del cilindro de suspensión delantero. Es el componente que con mayor frecuencia se envía a recuperar. |
| **Cylinder Block** (Bloque de cilindro) | Cuerpo del cilindro de suspensión. Se recubre en su superficie interna. |
| **Wear** (Desgaste) | Pérdida de material de la superficie del componente por fricción o abrasión durante la operación. Es la razón por la que se requiere el recubrimiento. |
| **Segment** (Segmento de negocio) | Línea de negocio del proveedor a la que pertenece el trabajo (por ejemplo, minería o construcción). Se registra en la recuperación. |
| **Operation** (Operación) | Taller o línea de servicio del proveedor que ejecuta el trabajo. Se registra en la recuperación. |
| **Mine Site** (Unidad minera) | Ubicación operativa del Asset Owner donde trabaja el componente. Un mismo cliente puede tener varias unidades con condiciones de desgaste distintas. |
| **Fleet** (Flota) | Conjunto de equipos del mismo modelo que opera una unidad minera. La tasa de falla prematura suele analizarse por flota. |
| **Planned Shutdown** (Parada de planta programada) | Periodo en el que la mina detiene una línea de producción para mantenimiento. Es la ventana en la que se concentran los reemplazos planificados de componentes. |

# Capítulo III: Requirements Specification
## 3.1. User Stories

**Total:** 13 Epics, 66 User Stories y 23 Technical Stories.

A continuación se presenta el conjunto de Epics, User Stories y Technical Stories identificados a partir del análisis de entrevistas de Needfinding, el Big Picture Event Storming (sección 2.4) y los Hypothesis Statements del Lean UX Process, para los segmentos objetivo Recuperation Supplier y Asset Owner de la plataforma Reliant, desarrollada por InnovaCorp.

Las Epics E01 a E09 corresponden a los ocho bounded contexts del dominio: IAM, Billing, Equipment, Traceability, Process Monitoring, Fault Diagnosis, Notifications y Reporting, apoyados por un Shared Kernel transversal. La Epic E10 agrupa las User Stories del sitio web estático (rol visitante); la Epic E11 cubre la integración con servicios de terceros (Mailchimp para correo y newsletter, y el cliente de telemetría conectado al controlador del sistema HVOF); y la Epic E12 agrupa las Technical Stories del RESTful API (rol developer).

Las historias se agrupan por Epic y conservan el identificador con el que se crearon en el Product Backlog, por lo que dentro de una Epic pueden aparecer identificadores no consecutivos: las historias US53 a US64 y TS19 a TS23 se incorporaron tras el refinamiento del modelo de dominio (subsistemas y partes del sistema HVOF, recetas con bandas de umbral, parámetros derivados, pasadas de rociado, unidades preferidas y plantillas de reporte personalizables). Las historias US65 a US67 y la Epic E13 se incorporaron en el Sprint 2 para cubrir la navegación, el cambio de idioma y la gestión de la sesión de la Web Application, y el Escenario 3 de US22 describe la actualización automática de las lecturas en vivo. La historia US09 (rangos nominales por equipo) fue absorbida por US54, dado que los límites de proceso pasaron a definirse por receta y no por máquina.

Los Criterios de Aceptación se redactan en formato Gherkin (Given-When-Then), en tiempo presente y tercera persona, sin referencia a detalles de interfaz de usuario. Cada User Story incluye al menos dos escenarios: el flujo principal y un flujo alternativo o de excepción. Las Technical Stories especifican el recurso, el verbo HTTP y la URL en inglés, siguiendo el estilo arquitectónico RESTful con versionado bajo el prefijo `/api/v1` y respuestas basadas en códigos de estado HTTP estándar.

| Epic / Story ID | Título | Descripción | Criterios de Aceptación | Relacionado con (Epic ID) |
|---|---|---|---|---|
| **E01** | **Identidad y acceso (IAM)** | Épica que agrupa las historias de identidad, acceso y preferencias de usuario. | — | — |
| US01 | Registro de organización | Como administrador de una organización, deseo registrar mi organización indicando su tipo (Recuperation Supplier o Asset Owner), para habilitar el acceso de mi equipo a la plataforma. | *Escenario 1:* **Given** que el administrador ingresa razón social, RUC válido y tipo de organización, **When** solicita el registro, **Then** el sistema crea la organización en estado activo y la cuenta de administrador asociada. **And** el sistema registra la fecha de creación y la zona horaria de la organización.<br><br>*Escenario 2:* **Given** que ya existe una organización registrada con el mismo RUC, **When** solicita el registro, **Then** el sistema rechaza la solicitud e informa que el RUC ya está registrado. | E01 |
| US02 | Inicio de sesión | Como usuario registrado, deseo iniciar sesión con mis credenciales, para acceder a las funciones que corresponden a mi rol. | *Escenario 1:* **Given** que el usuario tiene una cuenta activa, **When** ingresa correo y contraseña correctos, **Then** el sistema autentica al usuario y habilita las funciones de su rol. **And** el sistema registra la fecha y hora del acceso.<br><br>*Escenario 2:* **Given** que el usuario ingresa credenciales incorrectas, **When** intenta iniciar sesión, **Then** el sistema rechaza el acceso sin indicar cuál de los dos datos es incorrecto. | E01 |
| US67 | Gestión de la sesión del usuario | Como usuario registrado, deseo ver con qué cuenta estoy conectado y cerrar mi sesión, para proteger el acceso a la información de mi organización cuando dejo de usar la plataforma. | *Escenario 1:* **Given** que el usuario inició sesión, **When** abre el menú de su cuenta, **Then** el sistema muestra su nombre, su correo, el tipo de su organización y la opción de cerrar sesión.<br><br>*Escenario 2:* **Given** que el usuario inició sesión, **When** cierra sesión, **Then** el sistema elimina la sesión almacenada y lo dirige a la vista de inicio de sesión.<br><br>*Escenario 3:* **Given** que no existe una sesión activa, **When** el usuario intenta acceder a una ruta protegida, **Then** el sistema lo dirige a la vista de inicio de sesión.<br><br>*Escenario 4:* **Given** que el usuario inició sesión, **When** recarga la página, **Then** el sistema conserva su sesión hasta que la cierre. | E01 |
| US03 | Asignación de roles | Como administrador de organización, deseo asignar roles a los usuarios de mi organización, para que cada uno acceda solo a las funciones que le corresponden. | *Escenario 1:* **Given** que existe un usuario perteneciente a la organización del administrador, **When** el administrador le asigna un rol, **Then** el sistema actualiza los permisos del usuario según el rol asignado. **And** el sistema conserva el registro de quién realizó la asignación.<br><br>*Escenario 2:* **Given** que el usuario pertenece a otra organización, **When** el administrador intenta asignarle un rol, **Then** el sistema rechaza la operación. | E01 |
| US04 | Restricción de acceso por rol | Como administrador de organización, deseo que las funciones de la plataforma se restrinjan según el rol del usuario, para proteger la información de la organización. | *Escenario 1:* **Given** que un usuario no posee el rol requerido para una función, **When** intenta ejecutarla, **Then** el sistema deniega la operación e informa que no cuenta con permisos.<br><br>*Escenario 2:* **Given** que un usuario pertenece a una organización, **When** consulta información, **Then** el sistema solo retorna datos pertenecientes a su organización o compartidos con ella. | E01 |
| US58 | Configuración de unidades de medida preferidas | Como usuario de la plataforma, deseo configurar las unidades en que se me presentan los parámetros de proceso (por ejemplo psi o bar, ░C o ░F, g/min o lb/h), para leer la información en las unidades a las que estoy acostumbrado sin alterar el dato almacenado. | *Escenario 1:* **Given** que el usuario selecciona una unidad para una magnitud (presión, temperatura, caudal, velocidad), **When** consulta lecturas, recetas o reportes, **Then** el sistema convierte los valores a la unidad preferida e indica la unidad presentada. **And** el dato almacenado permanece en la unidad canónica registrada en la ingesta.<br><br>*Escenario 2:* **Given** que el usuario no ha configurado preferencias, **When** consulta información, **Then** el sistema presenta los valores en las unidades por defecto de su organización.<br><br>*Escenario 3:* **Given** que el usuario selecciona una unidad que no corresponde a la magnitud, **When** intenta guardar la preferencia, **Then** el sistema rechaza la operación e indica las unidades válidas para esa magnitud. | E01 |
| **E02** | **Facturación y suscripciones (Billing)** | Épica que agrupa las historias de planes y suscripciones de ambos segmentos. | — | — |
| US05 | Selección de plan | Como administrador de organización, deseo seleccionar el plan correspondiente a mi tipo de organización (Operator, por sistema HVOF monitoreado, o Asset Owner, por componentes en seguimiento), para activar las capacidades de la plataforma. | *Escenario 1:* **Given** que la organización está registrada y sin suscripción activa, **When** el administrador selecciona un plan compatible con su tipo de organización, **Then** el sistema crea la suscripción en estado activo con su fecha de inicio y fin. **And** el sistema habilita las funciones y los límites incluidos en el plan.<br><br>*Escenario 2:* **Given** que el administrador selecciona un plan no compatible con el tipo de su organización, **When** confirma la selección, **Then** el sistema rechaza la operación e indica los planes disponibles para su tipo. | E02 |
| US06 | Consulta y vigencia de suscripción | Como administrador de organización, deseo consultar el estado y la vigencia de mi suscripción, para anticipar su renovación. | *Escenario 1:* **Given** que la organización tiene una suscripción activa, **When** el administrador consulta su suscripción, **Then** el sistema retorna el plan, la fecha de vencimiento y los límites contratados (sistemas HVOF o componentes).<br><br>*Escenario 2:* **Given** que la suscripción ha vencido, **When** un usuario intenta registrar nuevas sesiones o componentes, **Then** el sistema restringe las operaciones de escritura y mantiene disponible la consulta de información histórica. | E02 |
| **E03** | **Gestión de sistemas HVOF, controladores y recetas (Equipment)** | Épica que agrupa las historias de sistemas HVOF, subsistemas, partes, controladores, catálogo de tags, recetas y parámetros derivados. | — | — |
| US07 | Registro de sistema HVOF y sus controladores | Como supervisor de mantenimiento de máquina, deseo registrar un sistema HVOF con su código, fabricante y modelo, y los controladores (PLC) que lo gobiernan con su marca, modelo y dirección IP, para que las sesiones y fallas se asocien a un equipo identificado. | *Escenario 1:* **Given** que el supervisor ingresa código único, fabricante y modelo del sistema, **When** registra el sistema HVOF, **Then** el sistema lo crea en estado activo asociado a su organización.<br><br>*Escenario 2:* **Given** que existe un sistema HVOF registrado, **When** el supervisor agrega un controlador indicando marca (por ejemplo Allen-Bradley), modelo y dirección IPv4 válida, **Then** el sistema asocia el controlador al sistema HVOF y lo deja disponible para importar su catálogo de tags.<br><br>*Escenario 3:* **Given** que ya existe un sistema con el mismo código en la organización o la dirección IP no es una IPv4 válida, **When** intenta registrarlo, **Then** el sistema rechaza la operación e informa el motivo. | E03 |
| US08 | Registro de subsistemas del sistema HVOF | Como supervisor de mantenimiento de máquina, deseo registrar los subsistemas que componen un sistema HVOF (alimentador de polvo, manipulador de pistola, colector de polvo, distribuidor de gases, entre otros) con el alias que usa el controlador (FDR, GM, DH, GD), para que las fallas se atribuyan al subsistema correcto. | *Escenario 1:* **Given** que existe un sistema HVOF registrado, **When** el supervisor agrega un subsistema indicando tipo, alias del controlador y descripción, **Then** el sistema asocia el subsistema al sistema HVOF. **And** el sistema permite consultar los subsistemas por tipo o por alias.<br><br>*Escenario 2:* **Given** que se intenta agregar un subsistema con un tipo no reconocido, **When** se registra, **Then** el sistema rechaza la operación e indica los tipos válidos.<br><br>*Escenario 3:* **Given** que ya existe un subsistema con el mismo alias en el sistema HVOF, **When** se registra, **Then** el sistema rechaza la operación e informa el duplicado. | E03 |
| US53 | Registro de partes de un subsistema | Como supervisor de mantenimiento de máquina, deseo registrar las partes físicas de cada subsistema (motor del alimentador, tolva, spindle, ejes, filtros, entre otras) con su número de serie, fabricante y fecha de instalación, para que el diagnóstico pueda señalar una parte específica y el conteo de fallas se reinicie cuando se reemplace. | *Escenario 1:* **Given** que existe un subsistema registrado, **When** el supervisor agrega una parte indicando nombre, tipo, número de serie, fabricante y fecha de instalación, **Then** el sistema asocia la parte al subsistema. **And** el sistema permite consultar las partes del subsistema por tipo.<br><br>*Escenario 2:* **Given** que una parte fue reemplazada, **When** el supervisor registra el reemplazo con la nueva parte y su fecha de instalación, **Then** el sistema marca la parte anterior como retirada, conserva su historial de fallas y asocia la nueva parte al subsistema.<br><br>*Escenario 3:* **Given** que se intenta registrar una parte con número de serie ya existente en la organización, **When** se registra, **Then** el sistema rechaza la operación e informa el duplicado. | E03 |
| US10 | Importación del catálogo de tags del controlador | Como supervisor de mantenimiento de máquina, deseo importar el archivo de tags exportado del controlador (CSV o JSON) al catálogo de tags del controlador, para que el sistema normalice los tipos de dato del fabricante y proponga a qué subsistema, parámetro o rol de estado corresponde cada tag. | *Escenario 1:* **Given** que el archivo cumple el formato esperado, **When** se procesa el archivo, **Then** el sistema crea el catálogo con el árbol de tags del controlador, conservando el tipo de dato del fabricante y su tipo canónico normalizado (booleano, entero, real, cadena). **And** para cada tag cuyo nombre incluye un alias de subsistema reconocido (por ejemplo FDR o GM) propone el subsistema correspondiente y lo clasifica como lectura analógica.<br><br>*Escenario 2:* **Given** que el archivo contiene un tag cuyo nombre termina en un sufijo de falla (por ejemplo Flt o Fault), **When** se procesa el archivo, **Then** el sistema lo clasifica como indicador de falla y propone el subsistema según el alias que lo precede.<br><br>*Escenario 3:* **Given** que el archivo contiene un tag cuyo nombre indica un estado de máquina (por ejemplo SprayActive o RecipeNumber), **When** se procesa el archivo, **Then** el sistema lo clasifica como tag de estado y propone el rol correspondiente (rociado activo, número de receta).<br><br>*Escenario 4:* **Given** que el archivo contiene un tipo de dato del fabricante no reconocido o no cumple el formato esperado, **When** se intenta cargar, **Then** el sistema asigna tipo canónico desconocido al tag y lo marca como pendiente, o rechaza el archivo indicando el motivo si el formato es inválido. | E03 |
| US11 | Confirmación de mapeo de tags | Como supervisor de mantenimiento de máquina, deseo confirmar o corregir el mapeo propuesto para cada tag (subsistema, parte, parámetro o rol de estado y tipo de tag), para asegurar que las lecturas y fallas se atribuyan correctamente. | *Escenario 1:* **Given** que existe una propuesta de mapeo pendiente para un tag, **When** el supervisor la confirma, **Then** el sistema asocia el tag al subsistema, la parte, el parámetro o rol de estado y el tipo de tag propuestos.<br><br>*Escenario 2:* **Given** que el supervisor modifica el subsistema, la parte, el parámetro o el rol propuestos, **When** guarda la corrección, **Then** el sistema almacena el mapeo corregido y descarta la propuesta original. **And** el sistema registra quién realizó la corrección.<br><br>*Escenario 3:* **Given** que un tag no tiene mapeo confirmado, **When** se recibe una lectura de ese tag, **Then** el sistema la almacena sin asociarla a un parámetro y la marca como pendiente de mapeo, sin descartarla. | E03 |
| US54 | Definición de recetas con bandas de umbral y componentes aplicables | Como ingeniero de calidad, deseo definir recetas de rociado por sistema HVOF con el valor nominal y las bandas de umbral (advertencia y parada, inferior y superior) de cada parámetro, indicando a qué tipos de componente, modelos de máquina y posiciones aplican, para que cada lectura se evalúe contra la especificación de la pieza que se recubre y no solo contra los límites de parada de la máquina. | *Escenario 1:* **Given** que existe un sistema HVOF con parámetros mapeados, **When** el ingeniero define una receta con nombre, número de receta del controlador y, por cada parámetro, valor nominal, límites de advertencia inferior y superior, límites de parada inferior y superior y unidad, **Then** el sistema almacena la receta en estado borrador asociada al sistema HVOF.<br><br>*Escenario 2:* **Given** que los límites de un parámetro no cumplen el orden parada inferior < advertencia inferior < nominal < advertencia superior < parada superior, **When** intenta guardar la receta, **Then** el sistema rechaza la operación e identifica el parámetro inconsistente.<br><br>*Escenario 3:* **Given** que la receta tiene al menos una aplicabilidad (tipo de componente, modelo de máquina y posición), **When** el ingeniero la aprueba, **Then** el sistema la deja vigente y disponible para las sesiones de órdenes cuyo componente coincide con su aplicabilidad. **And** el sistema conserva las versiones anteriores de la receta con su fecha de vigencia. | E03 |
| US55 | Definición de parámetros derivados | Como ingeniero de calidad, deseo definir parámetros derivados mediante una fórmula sobre los tags mapeados del controlador (por ejemplo relación combustible-oxígeno o flujo total de gases), para monitorear variables que el controlador no expone directamente. | *Escenario 1:* **Given** que existen tags mapeados como lectura analógica, **When** el ingeniero define nombre, unidad y expresión que referencia dichos tags, **Then** el sistema valida la expresión y almacena el parámetro derivado asociado al sistema HVOF. **And** al recibir lecturas de los tags referenciados durante una sesión, el sistema calcula el valor y lo registra como lectura derivada evaluable contra la receta.<br><br>*Escenario 2:* **Given** que la expresión referencia un tag inexistente o tiene sintaxis inválida, **When** intenta guardar el parámetro derivado, **Then** el sistema rechaza la operación e indica el error de la expresión.<br><br>*Escenario 3:* **Given** que en un intervalo de muestreo falta la lectura de alguno de los tags referenciados, **When** se evalúa la expresión, **Then** el sistema omite el cálculo para ese instante sin detener la ingesta. | E03 |
| US12 | Cambio de estado de sistema HVOF | Como supervisor de mantenimiento de máquina, deseo cambiar el estado de un sistema HVOF (activo, en mantenimiento, fuera de servicio), para impedir que se inicien sesiones en un equipo no disponible. | *Escenario 1:* **Given** que el sistema HVOF no tiene una sesión de rociado activa, **When** el supervisor cambia su estado, **Then** el sistema actualiza el estado y registra la fecha del cambio.<br><br>*Escenario 2:* **Given** que el sistema HVOF tiene una sesión de rociado activa, **When** el supervisor intenta ponerlo en mantenimiento o fuera de servicio, **Then** el sistema rechaza el cambio hasta que la sesión finalice. | E03 |
| **E04** | **Trazabilidad de componentes y órdenes de recuperación (Traceability)** | Épica que agrupa las historias de clientes, componentes, órdenes de recuperación (OF/WO) y PCR. | — | — |
| US13 | Registro de cliente | Como supervisor de operación, deseo registrar los clientes de mi organización con su razón social, RUC y sede, para vincular cada componente a su propietario. | *Escenario 1:* **Given** que el supervisor ingresa razón social, RUC válido y sede, **When** registra el cliente, **Then** el sistema crea el cliente asociado a la organización.<br><br>*Escenario 2:* **Given** que existe una organización Asset Owner registrada con el mismo RUC, **When** se registra el cliente, **Then** el sistema vincula el cliente con dicha organización para habilitar el acceso a su información compartida. | E04 |
| US14 | Registro de componente recibido | Como operador HVOF, deseo registrar un componente recibido con su número de serie, part number, tipo, modelo de máquina, posición y cliente, para identificarlo durante todo el proceso y seleccionar la receta que le corresponde. | *Escenario 1:* **Given** que el operador ingresa los datos del componente y selecciona un cliente existente, **When** registra el componente, **Then** el sistema lo crea en estado recibido con la fecha de ingreso.<br><br>*Escenario 2:* **Given** que ya existe un componente con el mismo número de serie para el mismo cliente, **When** intenta registrarlo, **Then** el sistema rechaza la operación e informa el duplicado. | E04 |
| US15 | Registro de orden de recuperación | Como supervisor de operación, deseo registrar la orden de recuperación con su OF y WO, horómetro de ingreso, peso y lote de polvo, para trazar el trabajo realizado sobre el componente. | *Escenario 1:* **Given** que existe un componente en estado recibido, **When** el supervisor registra la orden con OF, WO y datos de ingreso, **Then** el sistema crea la orden vinculada al componente y al cliente. **And** el sistema cambia el estado del componente a en proceso.<br><br>*Escenario 2:* **Given** que ya existe una orden con la misma OF o la misma WO, **When** intenta registrarla, **Then** el sistema rechaza la operación e informa cuál identificador está duplicado. | E04 |
| US16 | Definición de PCR objetivo | Como ingeniero de calidad, deseo definir el PCR objetivo en horas por tipo y modelo de componente, para contar con el estándar contra el cual se evaluará el desempeño en campo. | *Escenario 1:* **Given** que existe un tipo y modelo de componente, **When** el ingeniero define el PCR objetivo, **Then** el sistema almacena el valor como vigente para ese tipo y modelo.<br><br>*Escenario 2:* **Given** que ya existe un PCR vigente, **When** el ingeniero lo modifica, **Then** el sistema conserva el valor anterior con su fecha de vigencia y aplica el nuevo solo a componentes registrados a partir de ese momento. | E04 |
| US17 | Consulta de historial de componente | Como ingeniero de calidad, deseo consultar el historial completo de un componente por su número de serie, OF o WO, para responder ante un cuestionamiento del cliente. | *Escenario 1:* **Given** que el componente tiene órdenes y sesiones registradas, **When** el ingeniero lo consulta por cualquiera de sus identificadores, **Then** el sistema retorna las órdenes, sesiones, recetas aplicadas, casos de falla y certificados asociados en orden cronológico.<br><br>*Escenario 2:* **Given** que el identificador consultado no existe, **When** se realiza la consulta, **Then** el sistema informa que no se encontró el componente. | E04 |
| US18 | Cierre y entrega de orden | Como supervisor de operación, deseo cerrar la orden de recuperación y marcar el componente como entregado, para habilitar la emisión del certificado y el seguimiento en campo. | *Escenario 1:* **Given** que la orden tiene al menos una sesión completada y ninguna activa, **When** el supervisor cierra la orden, **Then** el sistema cambia el estado de la orden a cerrada y el del componente a entregado. **And** el sistema registra la fecha de entrega y el horómetro de salida.<br><br>*Escenario 2:* **Given** que la orden tiene una sesión de rociado activa o solo sesiones abortadas, **When** intenta cerrarla, **Then** el sistema rechaza el cierre e informa el motivo. | E04 |
| **E05** | **Monitoreo de proceso en tiempo real (Process Monitoring)** | Épica que agrupa las historias de sesiones de rociado, pasadas, ingesta de lecturas y evaluación por bandas de umbral. | — | — |
| US19 | Inicio de sesión de rociado | Como operador HVOF, deseo iniciar una sesión de rociado seleccionando el sistema HVOF, la orden de recuperación y la receta aplicable al componente, para que las lecturas del proceso se asocien al componente correcto y se evalúen contra su especificación. | *Escenario 1:* **Given** que el sistema HVOF está activo, la orden está en proceso y existe una receta vigente aplicable al componente, **When** el operador inicia la sesión, **Then** el sistema crea la sesión en estado iniciada con fecha y hora, vinculada al sistema HVOF, la orden, la receta y el operador.<br><br>*Escenario 2:* **Given** que el sistema HVOF está en mantenimiento o fuera de servicio, **When** el operador intenta iniciar una sesión, **Then** el sistema rechaza la operación e informa el estado del equipo.<br><br>*Escenario 3:* **Given** que el sistema HVOF ya tiene una sesión activa, **When** el operador intenta iniciar otra, **Then** el sistema rechaza la operación. | E05 |
| US20 | Ingesta automática de lecturas | Como supervisor de operación, deseo que las lecturas del proceso lleguen automáticamente desde el cliente de telemetría conectado al controlador durante la sesión, para no depender de registros manuales. | *Escenario 1:* **Given** que existe una sesión activa, **When** el cliente de telemetría envía un lote de lecturas con marca de tiempo del controlador, tag y valor, **Then** el sistema almacena cada lectura asociada a la sesión y al parámetro mapeado del tag.<br><br>*Escenario 2:* **Given** que la sesión indicada está completada o abortada, **When** el cliente de telemetría envía un lote, **Then** el sistema rechaza el lote e informa el estado de la sesión.<br><br>*Escenario 3:* **Given** que no se reciben lecturas durante un intervalo mayor al intervalo de muestreo configurado, **When** transcurre dicho intervalo, **Then** el sistema marca la telemetría de la sesión como interrumpida. | E05 |
| US57 | Detección de pasadas de rociado y sesiones no asignadas | Como operador HVOF, deseo que el sistema detecte automáticamente el inicio y fin de cada pasada de rociado a partir del tag de estado del controlador, y que conserve en una sesión no asignada las lecturas que lleguen sin una sesión abierta, para no perder telemetría cuando la sesión no se abrió a tiempo. | *Escenario 1:* **Given** que existe una sesión activa y un tag mapeado con el rol rociado activo, **When** el tag cambia a activo y luego a inactivo, **Then** el sistema abre una pasada con la hora de inicio y la cierra con la hora de fin y el número de lecturas registradas.<br><br>*Escenario 2:* **Given** que el sistema HVOF no tiene una sesión activa, **When** llegan lecturas del controlador, **Then** el sistema abre una sesión en estado no asignada, asocia las lecturas a ella y notifica al supervisor de operación.<br><br>*Escenario 3:* **Given** que existe una sesión no asignada, **When** el supervisor la asigna a una orden de recuperación y una receta, **Then** el sistema cambia la sesión a asignada, conserva sus lecturas y pasadas y las reevalúa contra la receta. | E05 |
| US56 | Advertencia por receta no correspondiente al componente | Como supervisor de operación, deseo que el sistema advierta cuando la receta cargada en el controlador no corresponde al componente de la orden en curso, para evitar recubrir una pieza con los parámetros de otra. | *Escenario 1:* **Given** que la sesión está iniciada y el controlador tiene un tag mapeado con el rol número de receta, **When** se recibe una lectura cuyo número de receta no coincide con ninguna receta aplicable al componente de la orden, **Then** el sistema registra la discrepancia en la sesión y genera una alerta de advertencia dirigida al operador y al supervisor de operación.<br><br>*Escenario 2:* **Given** que el número de receta recibido coincide con la receta seleccionada, **When** se recibe la lectura, **Then** el sistema marca la receta de la sesión como verificada.<br><br>*Escenario 3:* **Given** que el controlador no tiene un tag mapeado con el rol número de receta, **When** se inicia la sesión, **Then** el sistema utiliza la receta seleccionada por el operador y señala que la verificación automática no está disponible. | E05 |
| US21 | Clasificación de lecturas por banda de umbral | Como ingeniero de calidad, deseo que el sistema clasifique cada lectura según la banda de la receta vigente de la sesión (nominal, advertencia o parada, inferior o superior), para detectar desviaciones que el controlador no alarma porque solo actúa en los límites de parada. | *Escenario 1:* **Given** que la sesión tiene una receta asociada, **When** se registra una lectura fuera del rango nominal pero dentro de los límites de parada, **Then** el sistema marca la lectura con la banda de advertencia correspondiente y registra la desviación.<br><br>*Escenario 2:* **Given** que la sesión tiene una receta asociada, **When** se registra una lectura fuera de los límites de parada, **Then** el sistema marca la lectura con la banda de parada correspondiente y registra la desviación como crítica.<br><br>*Escenario 3:* **Given** que el parámetro de la lectura no está definido en la receta, **When** se registra la lectura, **Then** el sistema la almacena sin evaluar y la señala como parámetro sin límites definidos. | E05 |
| US22 | Visualización de lecturas en vivo | Como operador HVOF, deseo ver los valores actuales de los parámetros durante la sesión, para reaccionar ante una desviación mientras la corrida está en curso. | *Escenario 1:* **Given** que existe una sesión activa con lecturas recibidas, **When** el operador consulta la sesión, **Then** el sistema retorna el último valor de cada parámetro, incluidos los derivados, con su banda respecto a la receta y en las unidades preferidas del usuario.<br><br>*Escenario 2:* **Given** que un parámetro se encuentra en banda de advertencia o parada, **When** el operador consulta la sesión, **Then** el sistema distingue dicho parámetro de los que están en banda nominal.<br><br>*Escenario 3:* **Given** que la sesión está activa y el operador mantiene abierta la vista de la sesión, **When** llegan nuevas lecturas, **Then** el sistema actualiza los valores de cada parámetro sin que el operador recargue la vista. **And** muestra el total de lecturas por banda y la hora de la última actualización. | E05 |
| US23 | Finalización o aborto de sesión | Como operador HVOF, deseo completar o abortar una sesión indicando el motivo, para dejar constancia del resultado de la corrida. | *Escenario 1:* **Given** que existe una sesión activa, **When** el operador la completa, **Then** el sistema cambia el estado a completada y registra la hora de fin y el número de pasadas.<br><br>*Escenario 2:* **Given** que existe una sesión activa, **When** el operador la aborta indicando un motivo, **Then** el sistema cambia el estado a abortada, registra el motivo y notifica al supervisor de operación. | E05 |
| US24 | Historial de sesiones por sistema HVOF | Como supervisor de operación, deseo consultar el historial de sesiones de un sistema HVOF filtrando por fecha y orden de recuperación, para revisar corridas pasadas. | *Escenario 1:* **Given** que existen sesiones registradas para el sistema HVOF, **When** el supervisor consulta con un rango de fechas, **Then** el sistema retorna las sesiones del periodo con su estado, orden asociada, receta aplicada y cantidad de desviaciones por banda.<br><br>*Escenario 2:* **Given** que no existen sesiones en el periodo consultado, **When** se realiza la consulta, **Then** el sistema retorna una colección vacía. | E05 |
| **E06** | **Diagnóstico de fallas (Fault Diagnosis)** | Épica que agrupa las historias de casos de falla, reglas causa-efecto y patrones recurrentes. | — | — |
| US25 | Apertura automática de caso de falla | Como supervisor de mantenimiento de máquina, deseo que el sistema abra un caso de falla cuando un tag clasificado como indicador de falla se active durante una sesión, para no depender de que el operador lo reporte. | *Escenario 1:* **Given** que un tag mapeado como indicador de falla cambia a activo durante una sesión, **When** se recibe la lectura, **Then** el sistema abre un caso de falla vinculado a la sesión, el sistema HVOF y el subsistema y la parte asociados al tag. **And** el sistema registra los valores de los parámetros en el momento de la falla como síntomas.<br><br>*Escenario 2:* **Given** que ya existe un caso abierto para la misma falla en la misma sesión, **When** el tag vuelve a activarse, **Then** el sistema agrega la ocurrencia al caso existente sin abrir uno nuevo. | E06 |
| US26 | Diagnóstico asistido por reglas causa-efecto | Como supervisor de mantenimiento de máquina, deseo que el sistema aplique el catálogo de reglas causa-efecto al caso de falla abierto, para obtener una causa probable y el subsistema o parte sospechosa. | *Escenario 1:* **Given** que existe un caso abierto y al menos una regla coincide con sus síntomas, **When** el sistema aplica el catálogo, **Then** el caso queda en estado diagnosticado con la causa probable y la parte sospechosa de la regla de mayor prioridad, y las demás coincidencias quedan registradas.<br><br>*Escenario 2:* **Given** que ninguna regla coincide con los síntomas, **When** el sistema aplica el catálogo, **Then** el caso permanece abierto sin sugerencia y se informa que requiere diagnóstico manual. | E06 |
| US27 | Confirmación de causa raíz | Como supervisor de mantenimiento de máquina, deseo confirmar o corregir la causa raíz y registrar la acción correctiva de un caso de falla, para que el conocimiento quede documentado en el sistema. | *Escenario 1:* **Given** que existe un caso diagnosticado, **When** el supervisor confirma la causa sugerida y registra la acción correctiva, **Then** el sistema cambia el caso a confirmado y registra al usuario responsable.<br><br>*Escenario 2:* **Given** que el supervisor determina una causa distinta a la sugerida, **When** registra la causa raíz real, **Then** el sistema almacena ambas, la sugerida y la confirmada, para retroalimentar el catálogo de reglas.<br><br>*Escenario 3:* **Given** que el caso está confirmado, **When** el supervisor lo cierra, **Then** el sistema cambia el estado a cerrado y registra la fecha de cierre. | E06 |
| US28 | Gestión del catálogo de reglas | Como ingeniero de calidad, deseo crear, editar y desactivar reglas causa-efecto indicando el tag o parámetro disparador, la condición, la causa probable y el subsistema o parte sospechosa, para adaptar el diagnóstico a cada sistema HVOF. | *Escenario 1:* **Given** que el ingeniero define una regla con todos sus campos y su prioridad, **When** la guarda, **Then** el sistema la almacena activa y la considera en los siguientes diagnósticos.<br><br>*Escenario 2:* **Given** que una regla está en uso en casos históricos, **When** el ingeniero la desactiva, **Then** el sistema deja de aplicarla a nuevos casos sin alterar los casos ya diagnosticados. | E06 |
| US29 | Detección de patrón recurrente | Como supervisor de mantenimiento de máquina, deseo que el sistema identifique cuando una misma parte acumula fallas del mismo tipo dentro de un periodo, para anticipar un problema mayor. | *Escenario 1:* **Given** que una parte acumula un número de casos del mismo tipo igual o superior al umbral configurado dentro del periodo, **When** se abre el caso que alcanza el umbral, **Then** el sistema marca el patrón como recurrente y registra el evento.<br><br>*Escenario 2:* **Given** que la parte fue reemplazada, **When** se registra el reemplazo, **Then** el sistema reinicia el conteo de ocurrencias para la nueva parte. | E06 |
| US30 | Consulta de casos de falla | Como supervisor de mantenimiento de máquina, deseo consultar los casos de falla filtrando por sistema HVOF, subsistema, parte, tipo y estado, para dar seguimiento a los pendientes. | *Escenario 1:* **Given** que existen casos registrados, **When** el supervisor consulta con uno o más filtros, **Then** el sistema retorna los casos que cumplen los criterios ordenados por fecha de detección.<br><br>*Escenario 2:* **Given** que el supervisor consulta un caso específico, **When** accede al detalle, **Then** el sistema retorna sus síntomas, la causa sugerida, la confirmada y la sesión de origen. | E06 |
| **E07** | **Alertas y notificaciones (Notifications)** | Épica que agrupa las historias de alertas, preferencias de notificación y atención de alertas. | — | — |
| US31 | Alerta por desviación de parámetro | Como operador HVOF, deseo recibir una alerta en la plataforma cuando un parámetro salga de la banda nominal de la receta, con severidad distinta si alcanza la banda de advertencia o la de parada, para actuar mientras la corrida está en curso. | *Escenario 1:* **Given** que se registra una lectura en banda de advertencia en una sesión activa, **When** el sistema procesa el evento, **Then** el sistema genera una alerta de severidad advertencia dirigida al operador de la sesión.<br><br>*Escenario 2:* **Given** que se registra una lectura en banda de parada, **When** el sistema procesa el evento, **Then** el sistema genera una alerta de severidad crítica dirigida al operador y al supervisor de operación.<br><br>*Escenario 3:* **Given** que el mismo parámetro permanece en la misma banda, **When** se registran nuevas lecturas, **Then** el sistema no genera alertas adicionales hasta que el parámetro regrese a la banda nominal o cambie de banda. | E07 |
| US32 | Alerta por falla crítica o patrón recurrente | Como supervisor de mantenimiento de máquina, deseo recibir una alerta cuando se abra un caso de falla crítica o se detecte un patrón recurrente, para intervenir oportunamente. | *Escenario 1:* **Given** que se abre un caso de falla de tipo crítico, **When** el sistema procesa el evento, **Then** el sistema genera una alerta de severidad crítica dirigida a los usuarios con rol de supervisor de mantenimiento de la organización.<br><br>*Escenario 2:* **Given** que se detecta un patrón recurrente, **When** el sistema procesa el evento, **Then** la alerta incluye el subsistema, la parte afectada y el número de ocurrencias en el periodo. | E07 |
| US33 | Preferencias de notificación | Como usuario de la plataforma, deseo configurar qué tipos de alerta recibo y por qué canal, para recibir únicamente lo relevante para mi rol. | *Escenario 1:* **Given** que el usuario habilita un tipo de alerta y un canal, **When** se genera una alerta de ese tipo, **Then** el sistema la entrega por el canal habilitado.<br><br>*Escenario 2:* **Given** que el usuario deshabilita un tipo de alerta, **When** se genera una alerta de ese tipo, **Then** el sistema la registra pero no la entrega a ese usuario. | E07 |
| US34 | Atención de alertas | Como usuario de la plataforma, deseo marcar una alerta como atendida, para distinguir las pendientes de las ya revisadas. | *Escenario 1:* **Given** que existe una alerta en estado generada, **When** el usuario la marca como atendida, **Then** el sistema registra el usuario y la hora de atención.<br><br>*Escenario 2:* **Given** que una alerta crítica no ha sido atendida en el tiempo configurado, **When** vence dicho tiempo, **Then** el sistema la escala a los usuarios con rol de administrador. | E07 |
| **E08** | **Evidencia de calidad, plantillas y reportes (Reporting)** | Épica que agrupa las historias de certificados de calidad, plantillas de reporte personalizables y reportes generados. | — | — |
| US35 | Emisión de certificado de calidad | Como ingeniero de calidad, deseo emitir el certificado de calidad de una orden de recuperación a partir de las sesiones registradas y la receta aplicada, para entregar al cliente evidencia documentada de que la pieza fue recubierta dentro de la especificación. | *Escenario 1:* **Given** que la orden está cerrada y todas las lecturas de sus sesiones se mantuvieron en la banda nominal de la receta, **When** el ingeniero emite el certificado, **Then** el sistema genera el documento con los datos del componente, la OF, la WO, la receta aplicada y el resumen de cumplimiento por parámetro (porcentaje de lecturas en banda nominal), en estado emitido.<br><br>*Escenario 2:* **Given** que alguna sesión presenta lecturas en banda de advertencia o de parada, **When** el ingeniero emite el certificado, **Then** el documento señala los parámetros con desviación y la banda alcanzada, y el ingeniero debe registrar una justificación antes de emitirlo.<br><br>*Escenario 3:* **Given** que la orden no tiene sesiones completadas, **When** se intenta emitir el certificado, **Then** el sistema rechaza la operación e informa el motivo. | E08 |
| US36 | Reporte de sesión | Como supervisor de operación, deseo generar el reporte de una sesión con el resumen de lecturas por banda, pasadas, desviaciones y fallas, para revisar el resultado de la corrida. | *Escenario 1:* **Given** que la sesión está completada o abortada, **When** el supervisor genera el reporte, **Then** el sistema retorna el total de lecturas, la distribución por banda de cada parámetro, las pasadas registradas y los casos de falla abiertos durante la sesión.<br><br>*Escenario 2:* **Given** que la sesión está activa, **When** se intenta generar el reporte, **Then** el sistema informa que el reporte solo está disponible para sesiones finalizadas. | E08 |
| US37 | Exportación de evidencia para auditoría | Como ingeniero de calidad, deseo exportar el historial de sesiones y certificados de un periodo en formato CSV o PDF, para presentarlo durante una auditoría del cliente. | *Escenario 1:* **Given** que existen sesiones y certificados en el periodo, **When** el ingeniero solicita la exportación, **Then** el sistema genera el archivo con los identificadores de componente, OF, WO, receta y el resumen de cada sesión.<br><br>*Escenario 2:* **Given** que el periodo no contiene registros, **When** se solicita la exportación, **Then** el sistema informa que no hay información para exportar. | E08 |
| US38 | Reporte de frecuencia de fallas | Como supervisor de mantenimiento de máquina, deseo consultar la frecuencia de fallas por sistema HVOF, subsistema y parte en un periodo, para priorizar las intervenciones. | *Escenario 1:* **Given** que existen casos de falla en el periodo, **When** el supervisor consulta el reporte, **Then** el sistema retorna el número de casos por tipo, subsistema y parte, ordenados de mayor a menor.<br><br>*Escenario 2:* **Given** que el supervisor selecciona una parte del reporte, **When** accede al detalle, **Then** el sistema retorna los casos que la involucran. | E08 |
| US59 | Creación de plantilla de reporte mediante formulario | Como ingeniero de calidad, deseo crear una plantilla de reporte mediante un formulario, indicando el tipo de reporte, sus secciones, las variables de cada sección, el tipo de vista (tabla, gráfico o indicador) y la unidad, para que los reportes de mi organización tengan la estructura que exige el cliente. | *Escenario 1:* **Given** que el ingeniero selecciona un tipo de reporte (sesión, certificado de calidad, frecuencia de fallas o cumplimiento PCR), **When** agrega secciones con título, variables disponibles para ese tipo, tipo de vista y unidad, **Then** el sistema guarda la plantilla en estado borrador asociada a su organización y al usuario propietario.<br><br>*Escenario 2:* **Given** que el ingeniero agrega una variable que no está disponible para el tipo de reporte, **When** guarda la sección, **Then** el sistema rechaza la operación e indica las variables válidas.<br><br>*Escenario 3:* **Given** que la plantilla no tiene secciones, **When** el ingeniero intenta publicarla, **Then** el sistema rechaza la operación e informa que se requiere al menos una sección. | E08 |
| US60 | Personalización de identidad visual y layout de la plantilla | Como ingeniero de calidad, deseo personalizar el logo, los colores, la tipografía y la orientación de página de una plantilla, para que el reporte refleje la identidad de mi organización. | *Escenario 1:* **Given** que existe una plantilla de la organización, **When** el ingeniero carga un logo en formato PNG o SVG y define color primario, color secundario, tipografía y orientación, **Then** el sistema almacena la configuración y la aplica a todos los reportes generados con esa plantilla.<br><br>*Escenario 2:* **Given** que el archivo del logo no es PNG ni SVG o supera el tamaño máximo permitido, **When** intenta cargarlo, **Then** el sistema rechaza el archivo e indica el motivo. | E08 |
| US61 | Compartición de plantillas | Como ingeniero de calidad, deseo compartir una plantilla con toda mi organización o con usuarios específicos, para que otros generen reportes con la misma estructura sin duplicarla. | *Escenario 1:* **Given** que existe una plantilla privada del ingeniero, **When** cambia su visibilidad a organización, **Then** todos los usuarios de la organización pueden usarla para generar reportes y solo el propietario puede editarla.<br><br>*Escenario 2:* **Given** que el ingeniero comparte la plantilla con usuarios específicos, **When** un usuario incluido consulta las plantillas disponibles, **Then** el sistema la incluye en su lista, y no la incluye para los usuarios no compartidos.<br><br>*Escenario 3:* **Given** que un usuario de otra organización conoce el identificador de la plantilla, **When** intenta acceder a ella, **Then** el sistema deniega el acceso. | E08 |
| US62 | Generación y descarga de reportes desde plantilla | Como supervisor de operación, deseo generar un reporte a partir de una plantilla indicando su objeto (sesión, orden de recuperación, sistema HVOF o periodo) y descargarlo en PDF o CSV, para entregarlo al cliente o a la gerencia. | *Escenario 1:* **Given** que existe una plantilla publicada y el objeto indicado tiene datos, **When** el supervisor solicita generar el reporte, **Then** el sistema crea el reporte generado con fecha, plantilla, usuario y los datos vigentes al momento de la generación, y lo deja disponible para descarga en PDF.<br><br>*Escenario 2:* **Given** que el supervisor solicita el formato CSV, **When** descarga el reporte, **Then** el sistema entrega las variables tabulares de las secciones de tipo tabla.<br><br>*Escenario 3:* **Given** que el objeto indicado no tiene datos (sesión activa o periodo sin registros), **When** se solicita generar el reporte, **Then** el sistema informa que no hay información para el reporte. | E08 |
| US63 | Plantilla predeterminada por tipo de reporte | Como ingeniero de calidad, deseo marcar una plantilla como predeterminada para cada tipo de reporte de mi organización, para que los reportes se generen con ella cuando no se indique otra. | *Escenario 1:* **Given** que existen varias plantillas del mismo tipo en la organización, **When** el ingeniero marca una como predeterminada, **Then** el sistema retira la marca de la anterior y usa la nueva en las generaciones que no indiquen plantilla.<br><br>*Escenario 2:* **Given** que la organización no tiene plantilla predeterminada para un tipo, **When** se genera un reporte sin indicar plantilla, **Then** el sistema utiliza la plantilla base provista por la plataforma. | E08 |
| US64 | Diseño de plantilla mediante editor visual drag & drop | Como ingeniero de calidad, deseo diseñar la plantilla arrastrando y soltando secciones y widgets sobre un lienzo con vista previa, para ajustar la disposición del reporte sin editar los campos uno por uno. | *Escenario 1:* **Given** que la plantilla está en edición, **When** el ingeniero arrastra un widget al lienzo, **Then** el sistema lo agrega a la sección de destino con su posición y actualiza la vista previa.<br><br>*Escenario 2:* **Given** que la plantilla tiene varias secciones, **When** el ingeniero las reordena arrastrándolas, **Then** el sistema conserva el nuevo orden al guardar y lo refleja en los reportes generados.<br><br>*Escenario 3:* **Given** que el widget arrastrado usa una variable no disponible para el tipo de reporte, **When** el ingeniero intenta soltarlo, **Then** el sistema no permite la operación e informa el motivo. | E08 |
| **E09** | **Desempeño en campo y evaluación de proveedores (Traceability / Reporting)** | Épica que agrupa las historias del segmento Asset Owner: retorno de campo, cumplimiento de PCR y evaluación de proveedores. | — | — |
| US39 | Vista consolidada de componentes recuperados | Como analista de compras, deseo consultar en una sola vista todos los componentes recuperados de mi organización con su proveedor, estado y fecha de entrega, para eliminar el cruce manual de información. | *Escenario 1:* **Given** que existen componentes entregados por uno o más proveedores, **When** el analista consulta el listado, **Then** el sistema retorna cada componente con su proveedor, modelo, fecha de entrega y estado en campo.<br><br>*Escenario 2:* **Given** que el analista aplica filtros por proveedor, tipo o modelo, **When** ejecuta la consulta, **Then** el sistema retorna únicamente los componentes que cumplen los criterios. | E09 |
| US40 | Registro de retorno de campo | Como ingeniero de confiabilidad, deseo registrar el retorno de un componente indicando el horómetro alcanzado y el motivo, para que el sistema evalúe si alcanzó su PCR. | *Escenario 1:* **Given** que el componente está en estado entregado y tiene PCR objetivo definido, **When** el ingeniero registra el retorno con horómetro y motivo, **Then** el sistema calcula las horas logradas y determina si el PCR fue alcanzado.<br><br>*Escenario 2:* **Given** que las horas logradas son menores al PCR objetivo, **When** se registra el retorno, **Then** el sistema marca el componente como falla prematura y notifica al proveedor que lo recuperó.<br><br>*Escenario 3:* **Given** que el componente no tiene PCR objetivo definido, **When** se registra el retorno, **Then** el sistema almacena las horas logradas y señala que no es posible evaluar el cumplimiento. | E09 |
| US41 | Consulta de certificado por el cliente | Como ingeniero de confiabilidad, deseo consultar el certificado de calidad de un componente entregado por mi proveedor, para verificar que fue recubierto dentro de tolerancia. | *Escenario 1:* **Given** que el componente pertenece a la organización del ingeniero y tiene certificado emitido, **When** el ingeniero lo consulta, **Then** el sistema retorna el certificado con el resumen de cumplimiento por parámetro, sin exponer los valores crudos de telemetría ni la receta del proveedor.<br><br>*Escenario 2:* **Given** que el componente aún no tiene certificado emitido, **When** se realiza la consulta, **Then** el sistema informa que el certificado está pendiente de emisión. | E09 |
| US42 | Cumplimiento de PCR por proveedor | Como ingeniero de confiabilidad, deseo consultar la tasa de cumplimiento de PCR agrupada por proveedor, modelo de máquina y tipo de componente, para sustentar la renovación o cambio de contratos con datos. | *Escenario 1:* **Given** que existen componentes retornados de dos o más proveedores en el periodo, **When** el ingeniero consulta el reporte agrupado por proveedor, **Then** el sistema retorna, por proveedor, el total de componentes, los que alcanzaron el PCR y la tasa de cumplimiento, ordenados de mayor a menor.<br><br>*Escenario 2:* **Given** que el ingeniero cambia la agrupación a modelo o tipo, **When** ejecuta la consulta, **Then** el sistema recalcula los indicadores según la agrupación seleccionada. | E09 |
| US43 | Correlación de falla prematura con sesión de origen | Como ingeniero de calidad, deseo que al registrarse una falla prematura el sistema me presente la sesión de rociado original del componente, para determinar si el origen estuvo en el recubrimiento. | *Escenario 1:* **Given** que un cliente registra una falla prematura de un componente recuperado por mi organización, **When** el sistema procesa el evento, **Then** el sistema notifica al ingeniero de calidad y vincula la falla con la orden y las sesiones de origen.<br><br>*Escenario 2:* **Given** que el ingeniero accede a la falla, **When** consulta el detalle, **Then** el sistema retorna la receta aplicada, las lecturas fuera de banda nominal y los casos de falla ocurridos durante las sesiones de ese componente. | E09 |
| **E10** | **Landing Page (visitante)** | Épica que agrupa las historias del sitio web estático dirigido al visitante. | — | — |
| US44 | Conocer la propuesta de valor | Como visitante, deseo conocer el problema que resuelve Reliant y sus beneficios desde la página principal, para decidir si la solución es relevante para mi organización. | *Escenario 1:* **Given** que el visitante accede al Landing Page, **When** visualiza la sección principal, **Then** el sistema presenta la propuesta de valor, los segmentos atendidos y un medio de contacto.<br><br>*Escenario 2:* **Given** que el visitante avanza por la página, **When** llega a la sección de producto, **Then** el sistema presenta el video About the Product incrustado. | E10 |
| US45 | Información para Recuperation Supplier | Como visitante del segmento Recuperation Supplier, deseo acceder a la información específica para empresas que operan procesos HVOF, para identificar si la propuesta responde a mis necesidades. | *Escenario 1:* **Given** que el visitante navega el Landing Page, **When** accede a la sección dirigida a proveedores de recuperación, **Then** el sistema presenta los beneficios de trazabilidad, diagnóstico y certificación para ese segmento.<br><br>*Escenario 2:* **Given** que el visitante lee la sección, **When** llega al final, **Then** el sistema presenta un call-to-action propio del segmento. | E10 |
| US46 | Información para Asset Owner | Como visitante del segmento Asset Owner, deseo acceder a la información específica para empresas propietarias de activos, para identificar si la propuesta responde a mis necesidades. | *Escenario 1:* **Given** que el visitante navega el Landing Page, **When** accede a la sección dirigida a propietarios de activos, **Then** el sistema presenta los beneficios de vista consolidada, cumplimiento PCR y evaluación de proveedores.<br><br>*Escenario 2:* **Given** que el visitante lee la sección, **When** llega al final, **Then** el sistema presenta un call-to-action propio del segmento. | E10 |
| US47 | Registro desde call-to-action segmentado | Como visitante, deseo iniciar el registro desde el call-to-action de mi segmento, para llegar directamente a la vista de registro correspondiente en la Web Application. | *Escenario 1:* **Given** que el visitante selecciona el call-to-action de Recuperation Supplier, **When** confirma la acción, **Then** el sistema lo redirige a la vista de registro de la Web Application con el tipo de organización preseleccionado.<br><br>*Escenario 2:* **Given** que el visitante selecciona el call-to-action de Asset Owner, **When** confirma la acción, **Then** el sistema lo redirige a la vista de registro de la Web Application con el tipo Asset Owner preseleccionado. | E10 |
| US48 | Cambio de idioma | Como visitante, deseo cambiar el idioma del Landing Page entre inglés y español, para leer el contenido en el idioma de mi preferencia. | *Escenario 1:* **Given** que el visitante accede al Landing Page, **When** no ha seleccionado idioma, **Then** el sistema presenta el contenido en inglés.<br><br>*Escenario 2:* **Given** que el visitante selecciona español, **When** cambia el idioma, **Then** el sistema presenta todo el contenido en español y conserva la selección durante la navegación. | E10 |
| US49 | Suscripción al newsletter | Como visitante, deseo suscribirme al newsletter de InnovaCorp con mi correo electrónico, para recibir novedades sobre Reliant y el sector. | *Escenario 1:* **Given** que el visitante ingresa un correo electrónico válido en el formulario de suscripción, **When** confirma la suscripción, **Then** el sistema registra el correo en la audiencia de Mailchimp y confirma la suscripción.<br><br>*Escenario 2:* **Given** que el correo ya está suscrito, **When** confirma la suscripción, **Then** el sistema informa que el correo ya se encuentra registrado sin duplicarlo. | E10 |
| US50 | Acceso a Términos y Condiciones | Como visitante, deseo acceder a los Términos y Condiciones del servicio desde el pie de página, para conocer las reglas de uso y el tratamiento de la información antes de registrarme. | *Escenario 1:* **Given** que el visitante se encuentra en cualquier sección del Landing Page, **When** selecciona el enlace de Términos y Condiciones del pie de página, **Then** el sistema presenta el documento completo en el idioma seleccionado.<br><br>*Escenario 2:* **Given** que el usuario se encuentra en la Web Application, **When** selecciona el enlace del pie de página, **Then** el sistema presenta el mismo documento. | E10 |
| **E13** | **Navegación y experiencia común de la Web Application (Shared)** | Épica que agrupa las historias de navegación, idioma y elementos comunes de la Web Application. | — | — |
| US65 | Navegación por la aplicación | Como usuario de la plataforma, deseo navegar entre las secciones de la Web Application desde una barra de navegación común, para llegar a las funciones de mi rol sin perderme. | *Escenario 1:* **Given** que el usuario inició sesión, **When** accede a la aplicación, **Then** el sistema muestra la barra de navegación solo con las opciones que corresponden al tipo de su organización y a su rol.<br><br>*Escenario 2:* **Given** que el usuario está en cualquier vista, **When** selecciona una opción de la barra de navegación, **Then** el sistema presenta la vista correspondiente **And** actualiza el título de la página.<br><br>*Escenario 3:* **Given** que el usuario ingresa una ruta que no existe, **When** la aplicación la procesa, **Then** el sistema muestra una vista de recurso no encontrado con la opción de volver al inicio. | E13 |
| US66 | Cambio de idioma de la aplicación | Como usuario de la plataforma, deseo cambiar el idioma de la Web Application entre español e inglés, para trabajar en el idioma de mi preferencia. | *Escenario 1:* **Given** que el usuario accede a la aplicación, **When** no ha seleccionado idioma, **Then** el sistema presenta la interfaz en español.<br><br>*Escenario 2:* **Given** que el usuario está en cualquier vista, **When** selecciona otro idioma en el selector, **Then** el sistema presenta de inmediato todas las etiquetas, mensajes y opciones en el idioma elegido sin recargar la página **And** conserva el idioma mientras el usuario navega.<br><br>*Escenario 3:* **Given** que un texto no tiene traducción en el idioma elegido, **When** el sistema presenta la vista, **Then** muestra ese texto en inglés. | E13 |
| **E11** | **Integración con servicios externos (Mailchimp / cliente de telemetría)** | Épica que agrupa las historias de integración con Mailchimp y con el cliente de telemetría conectado al controlador del sistema HVOF. | — | — |
| US51 | Entrega de alertas por correo electrónico | Como supervisor de mantenimiento de máquina, deseo recibir por correo electrónico las alertas críticas mediante el servicio externo Mailchimp, para enterarme sin estar frente a la plataforma. | *Escenario 1:* **Given** que el usuario tiene habilitado el canal de correo para alertas críticas, **When** se genera una alerta crítica, **Then** el sistema envía el correo a través de Mailchimp con el sistema HVOF, el subsistema, la parte y la hora de la falla.<br><br>*Escenario 2:* **Given** que el servicio de Mailchimp no está disponible, **When** se intenta el envío, **Then** el sistema registra el intento fallido y conserva la alerta disponible en la plataforma. | E11 |
| US52 | Recepción de telemetría desde el cliente del controlador | Como supervisor de operación, deseo que la plataforma reciba la telemetría desde un cliente externo (gateway o simulador) conectado al controlador del sistema HVOF, para que el registro del proceso no dependa de intervención humana. | *Escenario 1:* **Given** que el cliente de telemetría está autenticado con las credenciales de la organización, **When** envía lotes de lecturas a intervalos regulares, **Then** el sistema los acepta y los asocia a la sesión activa del sistema HVOF, o a una sesión no asignada si no existe una activa.<br><br>*Escenario 2:* **Given** que el cliente de telemetría envía lecturas de un tag sin mapeo confirmado, **When** se recibe el lote, **Then** el sistema las almacena como pendientes de mapeo y no las descarta. | E11 |
| **E12** | **Technical Stories — RESTful API (rol Developer)** | Épica que agrupa las historias técnicas de los Web Services consumidos por la Web Application y el cliente de telemetría. | — | — |
| TS01 | Registro de organización y administrador | Como developer, deseo consumir el endpoint POST /api/v1/authentication/sign-up, para registrar una organización y su usuario administrador desde la Web Application. | *Escenario 1:* **Given** un cuerpo de petición con razón social, RUC, tipo de organización, correo y contraseña válidos, **When** se envía una petición POST a /api/v1/authentication/sign-up, **Then** el servicio responde con estado 201, el recurso de la organización creada y el header Location. **And** el cuerpo de la respuesta no incluye la contraseña ni su hash.<br><br>*Escenario 2:* **Given** un RUC o correo ya registrado, **When** se envía la petición, **Then** el servicio responde con estado 409 e indica el campo en conflicto.<br><br>*Escenario 3:* **Given** un cuerpo con campos inválidos o faltantes, **When** se envía la petición, **Then** el servicio responde con estado 400 y el detalle de los campos inválidos. | E12 |
| TS02 | Autenticación de usuario | Como developer, deseo consumir el endpoint POST /api/v1/authentication/sign-in, para obtener el token de acceso que autoriza las demás peticiones. | *Escenario 1:* **Given** credenciales válidas en el cuerpo de la petición, **When** se envía una petición POST a /api/v1/authentication/sign-in, **Then** el servicio responde con estado 200, el token JWT, su vigencia y los roles del usuario.<br><br>*Escenario 2:* **Given** credenciales inválidas, **When** se envía la petición, **Then** el servicio responde con estado 401 sin indicar cuál dato es incorrecto.<br><br>*Escenario 3:* **Given** una petición a cualquier endpoint protegido sin header Authorization válido, **When** se envía la petición, **Then** el servicio responde con estado 401. | E12 |
| TS03 | Registro de sistema HVOF | Como developer, deseo consumir el endpoint POST /api/v1/hvof-systems, para registrar un sistema HVOF con su código, fabricante y modelo. | *Escenario 1:* **Given** un cuerpo con código, fabricante y modelo válidos, **When** se envía una petición POST a /api/v1/hvof-systems, **Then** el servicio responde con estado 201, el recurso creado y el header Location con /api/v1/hvof-systems/{systemId}.<br><br>*Escenario 2:* **Given** un código de sistema ya existente en la organización, **When** se envía la petición, **Then** el servicio responde con estado 409. | E12 |
| TS04 | Registro de controlador del sistema HVOF | Como developer, deseo consumir el endpoint POST /api/v1/hvof-systems/{systemId}/controllers, para registrar un controlador (PLC) con su marca, modelo y dirección IP. | *Escenario 1:* **Given** un systemId existente y un cuerpo con marca, modelo, dirección IPv4 y puerto válidos, **When** se envía una petición POST a /api/v1/hvof-systems/{systemId}/controllers, **Then** el servicio responde con estado 201 y el recurso del controlador con /api/v1/controllers/{controllerId} en el header Location.<br><br>*Escenario 2:* **Given** una dirección IP que no cumple el formato IPv4, **When** se envía la petición, **Then** el servicio responde con estado 400 e identifica el campo inválido.<br><br>*Escenario 3:* **Given** un systemId inexistente, **When** se envía la petición, **Then** el servicio responde con estado 404. | E12 |
| TS05 | Importación del catálogo de tags del controlador | Como developer, deseo consumir el endpoint POST /api/v1/controllers/{controllerId}/tag-catalog/imports, para cargar el archivo de tags y obtener el catálogo normalizado con las propuestas de mapeo. | *Escenario 1:* **Given** un controllerId existente y un archivo CSV o JSON válido enviado como multipart/form-data, **When** se envía una petición POST a /api/v1/controllers/{controllerId}/tag-catalog/imports, **Then** el servicio responde con estado 201 y el catálogo con sus nodos (nombre, tipo de dato del fabricante, tipo canónico) y las propuestas de mapeo con subsistema sugerido, parámetro o rol sugerido y tipo de tag.<br><br>*Escenario 2:* **Given** un archivo con formato no soportado, **When** se envía la petición, **Then** el servicio responde con estado 415.<br><br>*Escenario 3:* **Given** un archivo sin tags reconocibles, **When** se envía la petición, **Then** el servicio responde con estado 201 y una colección de propuestas sin sugerencia, marcadas como pendientes. | E12 |
| TS06 | Confirmación de mapeo de tag | Como developer, deseo consumir el endpoint PUT /api/v1/controllers/{controllerId}/tag-mappings/{tagId}, para confirmar o corregir el mapeo de un tag. | *Escenario 1:* **Given** un tagId con propuesta pendiente y un cuerpo con subsistema, parte opcional, parámetro o rol de estado y tipo de tag, **When** se envía una petición PUT a /api/v1/controllers/{controllerId}/tag-mappings/{tagId}, **Then** el servicio responde con estado 200 y el mapeo confirmado.<br><br>*Escenario 2:* **Given** un subsistema, parámetro o rol fuera de los valores permitidos, **When** se envía la petición, **Then** el servicio responde con estado 400 y los valores válidos. | E12 |
| TS07 | Registro de componente | Como developer, deseo consumir el endpoint POST /api/v1/components, para registrar un componente recibido del cliente. | *Escenario 1:* **Given** un cuerpo con número de serie, part number, tipo, modelo de máquina, posición y customerId válidos, **When** se envía una petición POST a /api/v1/components, **Then** el servicio responde con estado 201, el recurso creado y el header Location con /api/v1/components/{componentId}.<br><br>*Escenario 2:* **Given** un customerId inexistente, **When** se envía la petición, **Then** el servicio responde con estado 404 e indica que el cliente no existe. | E12 |
| TS08 | Registro de orden de recuperación | Como developer, deseo consumir el endpoint POST /api/v1/recuperations, para crear la orden de recuperación con su OF y WO vinculada a un componente. | *Escenario 1:* **Given** un cuerpo con componentId, OF, WO, horómetro de ingreso, peso y lote de polvo válidos, **When** se envía una petición POST a /api/v1/recuperations, **Then** el servicio responde con estado 201 y el recurso creado.<br><br>*Escenario 2:* **Given** una OF o WO ya registrada, **When** se envía la petición, **Then** el servicio responde con estado 409 e indica el identificador duplicado. | E12 |
| TS09 | Inicio de sesión de rociado | Como developer, deseo consumir el endpoint POST /api/v1/spray-sessions, para iniciar una sesión vinculada a un sistema HVOF, una orden de recuperación y una receta. | *Escenario 1:* **Given** un cuerpo con hvofSystemId, recuperationId, recipeId y operatorId válidos, el sistema activo y sin sesión en curso, **When** se envía una petición POST a /api/v1/spray-sessions, **Then** el servicio responde con estado 201 y el recurso de la sesión en estado STARTED.<br><br>*Escenario 2:* **Given** un recipeId cuya receta no es aplicable al componente de la orden, **When** se envía la petición, **Then** el servicio responde con estado 422 e indica las recetas aplicables.<br><br>*Escenario 3:* **Given** un sistema en estado distinto de ACTIVE o con sesión en curso, **When** se envía la petición, **Then** el servicio responde con estado 409 e indica el motivo. | E12 |
| TS10 | Ingesta de lecturas de telemetría | Como developer, deseo consumir el endpoint POST /api/v1/spray-sessions/{sessionId}/readings, para enviar lotes de lecturas del controlador a una sesión. | *Escenario 1:* **Given** un sessionId con sesión activa y un cuerpo con una colección de lecturas con plcTimestamp, tagPath y value, **When** se envía una petición POST a /api/v1/spray-sessions/{sessionId}/readings, **Then** el servicio responde con estado 202 y el número de lecturas aceptadas, su distribución por banda, las derivadas calculadas y las pendientes de mapeo.<br><br>*Escenario 2:* **Given** un sessionId cuya sesión está completada o abortada, **When** se envía la petición, **Then** el servicio responde con estado 409 e indica el estado actual de la sesión.<br><br>*Escenario 3:* **Given** un lote con más lecturas que el máximo configurado, **When** se envía la petición, **Then** el servicio responde con estado 413. | E12 |
| TS11 | Consulta de lecturas de una sesión | Como developer, deseo consumir el endpoint GET /api/v1/spray-sessions/{sessionId}/readings, para obtener las lecturas de una sesión y mostrarlas en la vista de monitoreo. | *Escenario 1:* **Given** un sessionId existente, **When** se envía una petición GET a /api/v1/spray-sessions/{sessionId}/readings?parameter={parameter}&from={from}&to={to}, **Then** el servicio responde con estado 200 y la colección de lecturas ordenadas por marca de tiempo, indicando en cada una su banda respecto a la receta y si es derivada.<br><br>*Escenario 2:* **Given** un sessionId inexistente, **When** se envía la petición, **Then** el servicio responde con estado 404. | E12 |
| TS12 | Consulta de casos de falla | Como developer, deseo consumir el endpoint GET /api/v1/fault-cases, para listar los casos de falla con filtros de sistema HVOF, subsistema, parte, tipo y estado. | *Escenario 1:* **Given** parámetros de consulta opcionales hvofSystemId, subsystemId, partId, faultType y status, **When** se envía una petición GET a /api/v1/fault-cases, **Then** el servicio responde con estado 200 y la colección de casos que cumplen los filtros, con causa sugerida y parte sospechosa.<br><br>*Escenario 2:* **Given** un valor de status fuera de los permitidos, **When** se envía la petición, **Then** el servicio responde con estado 400. | E12 |
| TS13 | Confirmación de causa raíz | Como developer, deseo consumir el endpoint PATCH /api/v1/fault-cases/{faultCaseId}/root-cause, para registrar la causa raíz confirmada y la acción correctiva. | *Escenario 1:* **Given** un faultCaseId en estado DIAGNOSED u OPEN y un cuerpo con causa raíz y acción correctiva, **When** se envía una petición PATCH a /api/v1/fault-cases/{faultCaseId}/root-cause, **Then** el servicio responde con estado 200 y el caso en estado CONFIRMED.<br><br>*Escenario 2:* **Given** un faultCaseId en estado CLOSED, **When** se envía la petición, **Then** el servicio responde con estado 409. | E12 |
| TS14 | Emisión de certificado de calidad | Como developer, deseo consumir el endpoint POST /api/v1/recuperations/{recuperationId}/quality-certificate, para emitir el certificado de una orden cerrada. | *Escenario 1:* **Given** un recuperationId con orden cerrada y sesiones completadas, **When** se envía una petición POST a /api/v1/recuperations/{recuperationId}/quality-certificate, **Then** el servicio responde con estado 201 y el recurso del certificado con la receta aplicada y su resumen de cumplimiento por parámetro.<br><br>*Escenario 2:* **Given** una orden sin sesiones completadas, **When** se envía la petición, **Then** el servicio responde con estado 409 e indica el motivo.<br><br>*Escenario 3:* **Given** una petición GET al mismo recurso con header Accept application/pdf, **When** se envía la petición, **Then** el servicio responde con estado 200 y el certificado en formato PDF. | E12 |
| TS15 | Registro de retorno de campo | Como developer, deseo consumir el endpoint POST /api/v1/components/{componentId}/field-returns, para registrar el retorno de un componente y su evaluación contra el PCR. | *Escenario 1:* **Given** un componentId en estado DELIVERED y un cuerpo con horómetro de retorno y motivo, **When** se envía una petición POST a /api/v1/components/{componentId}/field-returns, **Then** el servicio responde con estado 201 e incluye las horas logradas, el PCR objetivo y el indicador de cumplimiento.<br><br>*Escenario 2:* **Given** un componentId en estado distinto de DELIVERED, **When** se envía la petición, **Then** el servicio responde con estado 409. | E12 |
| TS16 | Reporte de cumplimiento PCR | Como developer, deseo consumir el endpoint GET /api/v1/reports/pcr-compliance, para obtener la tasa de cumplimiento agrupada por proveedor, modelo o tipo de componente. | *Escenario 1:* **Given** los parámetros de consulta groupBy, from y to, **When** se envía una petición GET a /api/v1/reports/pcr-compliance?groupBy={groupBy}&from={from}&to={to}, **Then** el servicio responde con estado 200 y, por cada grupo, el total de componentes, los que alcanzaron el PCR, las fallas prematuras y la tasa de cumplimiento.<br><br>*Escenario 2:* **Given** un valor de groupBy no permitido o un rango de fechas inválido, **When** se envía la petición, **Then** el servicio responde con estado 400. | E12 |
| TS17 | Consulta de alertas del usuario | Como developer, deseo consumir el endpoint GET /api/v1/alerts, para obtener las alertas dirigidas al usuario autenticado y su estado. | *Escenario 1:* **Given** un token válido y el parámetro opcional status, **When** se envía una petición GET a /api/v1/alerts, **Then** el servicio responde con estado 200 y la colección de alertas del usuario ordenadas por fecha, con tipo, severidad y estado.<br><br>*Escenario 2:* **Given** una petición PATCH a /api/v1/alerts/{alertId}/acknowledge, **When** se envía la petición, **Then** el servicio responde con estado 200 y la alerta en estado ACKNOWLEDGED con la hora de atención. | E12 |
| TS18 | Suscripción al newsletter vía Mailchimp | Como developer, deseo consumir el endpoint POST /api/v1/newsletter/subscriptions, para registrar un correo en la audiencia de Mailchimp desde el Landing Page. | *Escenario 1:* **Given** un cuerpo con un correo electrónico válido, **When** se envía una petición POST a /api/v1/newsletter/subscriptions, **Then** el servicio registra el correo en Mailchimp y responde con estado 201.<br><br>*Escenario 2:* **Given** un correo con formato inválido, **When** se envía la petición, **Then** el servicio responde con estado 400.<br><br>*Escenario 3:* **Given** que Mailchimp no está disponible, **When** se envía la petición, **Then** el servicio responde con estado 503 e indica que la suscripción no pudo completarse. | E12 |
| TS19 | Gestión de recetas del sistema HVOF | Como developer, deseo consumir los endpoints POST /api/v1/hvof-systems/{systemId}/recipes y PUT /api/v1/recipes/{recipeId}, para crear y actualizar recetas con sus parámetros, bandas de umbral y aplicabilidad. | *Escenario 1:* **Given** un systemId existente y un cuerpo con nombre, número de receta, colección de parámetros con nominal, límites de advertencia y parada y unidad, y colección de aplicabilidades, **When** se envía una petición POST a /api/v1/hvof-systems/{systemId}/recipes, **Then** el servicio responde con estado 201, el recurso de la receta en estado DRAFT y el header Location con /api/v1/recipes/{recipeId}.<br><br>*Escenario 2:* **Given** un parámetro cuyos límites no cumplen el orden parada inferior < advertencia inferior < nominal < advertencia superior < parada superior, **When** se envía la petición POST o PUT, **Then** el servicio responde con estado 400 e identifica el parámetro inválido.<br><br>*Escenario 3:* **Given** un recipeId en estado APPROVED, **When** se envía una petición PUT a /api/v1/recipes/{recipeId} con cambios en sus parámetros, **Then** el servicio responde con estado 201 y una nueva versión de la receta, conservando la anterior. | E12 |
| TS20 | Definición de parámetros derivados | Como developer, deseo consumir el endpoint POST /api/v1/hvof-systems/{systemId}/derived-parameters, para registrar un parámetro derivado con su expresión sobre los tags mapeados. | *Escenario 1:* **Given** un systemId existente y un cuerpo con nombre, unidad y expresión que referencia tags mapeados, **When** se envía una petición POST a /api/v1/hvof-systems/{systemId}/derived-parameters, **Then** el servicio valida la expresión, responde con estado 201 y el recurso creado.<br><br>*Escenario 2:* **Given** una expresión con sintaxis inválida o que referencia un tag no mapeado, **When** se envía la petición, **Then** el servicio responde con estado 400 y el detalle del error de la expresión. | E12 |
| TS21 | Preferencias de unidades del usuario | Como developer, deseo consumir el endpoint PUT /api/v1/users/{userId}/unit-preferences, para almacenar las unidades preferidas por magnitud del usuario autenticado. | *Escenario 1:* **Given** un userId igual al del usuario autenticado y un cuerpo con pares magnitud-unidad válidos, **When** se envía una petición PUT a /api/v1/users/{userId}/unit-preferences, **Then** el servicio responde con estado 200 y la colección de preferencias vigentes.<br><br>*Escenario 2:* **Given** una unidad que no corresponde a la magnitud indicada, **When** se envía la petición, **Then** el servicio responde con estado 400 e indica las unidades válidas.<br><br>*Escenario 3:* **Given** un userId distinto del usuario autenticado, **When** se envía la petición, **Then** el servicio responde con estado 403. | E12 |
| TS22 | Gestión de plantillas de reporte | Como developer, deseo consumir los endpoints POST /api/v1/report-templates, PUT /api/v1/report-templates/{templateId}/sections, POST /api/v1/report-templates/{templateId}/logo y POST /api/v1/report-templates/{templateId}/shares, para crear, estructurar, personalizar y compartir plantillas. | *Escenario 1:* **Given** un cuerpo con nombre, tipo de reporte y visibilidad, **When** se envía una petición POST a /api/v1/report-templates, **Then** el servicio responde con estado 201, el recurso de la plantilla en estado DRAFT y el header Location con /api/v1/report-templates/{templateId}.<br><br>*Escenario 2:* **Given** un templateId propio y una colección de secciones con título, variables, tipo de vista y unidad, **When** se envía una petición PUT a /api/v1/report-templates/{templateId}/sections, **Then** el servicio responde con estado 200 y la plantilla actualizada, o con estado 400 si alguna variable no está disponible para el tipo de reporte.<br><br>*Escenario 3:* **Given** un archivo PNG o SVG dentro del tamaño permitido enviado como multipart/form-data, **When** se envía una petición POST a /api/v1/report-templates/{templateId}/logo, **Then** el servicio responde con estado 200 y la configuración de identidad visual actualizada, o con estado 415 si el formato no es admitido.<br><br>*Escenario 4:* **Given** un cuerpo con visibilidad ORGANIZATION o una colección de userIds de la misma organización, **When** se envía una petición POST a /api/v1/report-templates/{templateId}/shares, **Then** el servicio responde con estado 200 y la lista de usuarios con acceso, o con estado 403 si el solicitante no es el propietario. | E12 |
| TS23 | Generación y descarga de reportes | Como developer, deseo consumir los endpoints POST /api/v1/reports y GET /api/v1/reports/{reportId}, para generar un reporte a partir de una plantilla y descargarlo en el formato solicitado. | *Escenario 1:* **Given** un cuerpo con templateId accesible para el usuario, tipo de objeto y objectId (sesión, orden, sistema HVOF o periodo), **When** se envía una petición POST a /api/v1/reports, **Then** el servicio responde con estado 201, el recurso del reporte generado con fecha, plantilla y usuario, y el header Location con /api/v1/reports/{reportId}.<br><br>*Escenario 2:* **Given** un reportId existente, **When** se envía una petición GET a /api/v1/reports/{reportId}?format=pdf o ?format=csv, **Then** el servicio responde con estado 200 y el archivo en el formato solicitado con el header Content-Disposition.<br><br>*Escenario 3:* **Given** un templateId que no está compartido con el usuario o un objectId sin datos, **When** se envía la petición POST, **Then** el servicio responde con estado 403 o 422 respectivamente, indicando el motivo. | E12 |

## 3.2. Impact Mapping.


El Impact Map de Reliant conecta los objetivos de negocio de InnovaCorp con los User Personas de la sección 2.3.1, los cambios de comportamiento que se espera provocar en ellos (impacts), los entregables del producto que provocan esos cambios (deliverables) y las User Stories de la sección 3.1 que los materializan. El artefacto se elaboró en UXPressia a partir de las fichas de User Persona creadas previamente en la misma herramienta; a continuación se presenta su contenido, una representación en Mermaid por cada Business Goal para su lectura dentro del informe y la captura del mapa completo.

Los Business Goals cumplen los criterios SMART: son específicos, medibles, alcanzables con el alcance del producto, relevantes para el modelo de suscripción de dos segmentos (plan Operator y plan Asset Owner) y acotados en el tiempo. Los Actors corresponden a los tres User Personas: **Rosa Miranda**, Ingeniera de Calidad e Investigación de un Recuperation Supplier; **Jorge Salinas**, Supervisor de Mantenimiento de máquina del mismo segmento; y **Lucía Torres**, Ingeniera de Confiabilidad de una empresa minera (Asset Owner). Cuando el comportamiento esperado corresponde a un rol secundario del segmento (operador HVOF, supervisor de operación, analista de compras, visitante del Landing Page), se indica junto al persona que lo representa. Las métricas de los goals se derivan de los Business Outcome Assumptions y de los Hypothesis Statements de la sección 1.2.2.

<p align="center"><img src="assets/img/3.chapter-iii/3.2.impact-mapping/Impact_Map-Reliant.png" alt="Impact Map de Reliant"></p>

### Business Goal 1 — Adopción del segmento Recuperation Supplier

> **Lograr que cinco empresas de servicio de recubrimiento HVOF en el Perú suscriban el plan Operator y registren al menos el 90 % de sus sesiones de rociado en Reliant dentro de los doce meses posteriores al lanzamiento.**

| Actor | Impact | Deliverable | User Stories |
|---|---|---|---|
| Rosa Miranda (Ingeniera de Calidad) | Deja de reconstruir la historia de una pieza desde registros dispersos y consulta su trazabilidad completa en un solo lugar | Registro de componentes y órdenes de recuperación vinculadas a OF/WO, cliente, modelo y receta | Como operador HVOF, deseo registrar un componente recibido con su número de serie, part number, tipo, modelo de máquina, posición y cliente, para identificarlo durante todo el proceso y seleccionar la receta que le corresponde (US14). Como supervisor de operación, deseo registrar la orden de recuperación con su OF y WO, horómetro de ingreso, peso y lote de polvo, para trazar el trabajo realizado sobre el componente (US15). Como ingeniero de calidad, deseo consultar el historial completo de un componente por su número de serie, OF o WO, para responder ante un cuestionamiento del cliente (US17). |
| Rosa Miranda (Ingeniera de Calidad) | Evalúa cada corrida contra la especificación de la pieza que se recubre, y no solo contra los límites de parada de la máquina | Recetas por sistema HVOF con valor nominal, bandas de umbral y componentes aplicables; clasificación automática de cada lectura por banda | Como ingeniero de calidad, deseo definir recetas de rociado por sistema HVOF con el valor nominal y las bandas de umbral de cada parámetro, indicando a qué tipos de componente, modelos de máquina y posiciones aplican, para que cada lectura se evalúe contra la especificación de la pieza que se recubre (US54). Como ingeniero de calidad, deseo que el sistema clasifique cada lectura según la banda de la receta vigente de la sesión, para detectar desviaciones que el controlador no alarma porque solo actúa en los límites de parada (US21). Como ingeniero de calidad, deseo definir parámetros derivados mediante una fórmula sobre los tags mapeados del controlador, para monitorear variables que el controlador no expone directamente (US55). |
| Rosa Miranda, representando al operador HVOF y al supervisor de operación | Abre la sesión desde la plataforma y confía en que las lecturas y las pasadas quedan registradas sin intervención manual, incluso si olvidó abrirla | Sesión de rociado con ingesta automática de telemetría, detección de pasadas y sesiones no asignadas | Como operador HVOF, deseo iniciar una sesión de rociado seleccionando el sistema HVOF, la orden de recuperación y la receta aplicable al componente, para que las lecturas del proceso se asocien al componente correcto (US19). Como supervisor de operación, deseo que las lecturas del proceso lleguen automáticamente desde el cliente de telemetría conectado al controlador durante la sesión, para no depender de registros manuales (US20). Como operador HVOF, deseo que el sistema detecte automáticamente el inicio y fin de cada pasada de rociado y conserve en una sesión no asignada las lecturas que lleguen sin una sesión abierta, para no perder telemetría (US57). Como supervisor de operación, deseo que la plataforma reciba la telemetría desde un cliente externo conectado al controlador del sistema HVOF, para que el registro del proceso no dependa de intervención humana (US52). |
| Rosa Miranda, representando al operador HVOF | Reacciona a una desviación o a una receta equivocada mientras la corrida está en curso, y no al revisar el registro al día siguiente | Lecturas en vivo por banda, alertas de desviación con severidad y verificación de receta | Como operador HVOF, deseo ver los valores actuales de los parámetros durante la sesión, para reaccionar ante una desviación mientras la corrida está en curso (US22). Como operador HVOF, deseo recibir una alerta en la plataforma cuando un parámetro salga de la banda nominal de la receta, con severidad distinta si alcanza la banda de advertencia o la de parada, para actuar mientras la corrida está en curso (US31). Como supervisor de operación, deseo que el sistema advierta cuando la receta cargada en el controlador no corresponde al componente de la orden en curso, para evitar recubrir una pieza con los parámetros de otra (US56). |
| Rosa Miranda, representando al visitante del segmento | Reconoce en el Landing Page que la plataforma resuelve su problema de trazabilidad y solicita el registro | Landing Page con propuesta de valor, sección y call-to-action específicos para Recuperation Supplier | Como visitante, deseo conocer el problema que resuelve Reliant y sus beneficios desde la página principal, para decidir si la solución es relevante para mi organización (US44). Como visitante del segmento Recuperation Supplier, deseo acceder a la información específica para empresas que operan procesos HVOF, para identificar si la propuesta responde a mis necesidades (US45). Como visitante, deseo iniciar el registro desde el call-to-action de mi segmento, para llegar directamente a la vista de registro correspondiente en la Web Application (US47). |

```mermaid
flowchart LR
    classDef goal fill:#1F3A5F,stroke:#0D1F33,color:#fff
    classDef actor fill:#FFF176,stroke:#F9A825,color:#000
    classDef impact fill:#B3E5FC,stroke:#0277BD,color:#000
    classDef deliv fill:#C8E6C9,stroke:#2E7D32,color:#000

    G1["BG1 · 5 Recuperation Suppliers<br/>en el plan Operator con 90 %<br/>de sesiones registradas · 12 meses"]:::goal
    A1["Rosa Miranda<br/>Ingeniera de Calidad"]:::actor
    A1b["Rosa Miranda<br/>(operador y supervisor de operación)"]:::actor
    A1c["Rosa Miranda<br/>(visitante del segmento)"]:::actor

    I1["Consulta la trazabilidad<br/>completa en un solo lugar"]:::impact
    I2["Evalúa la corrida contra la<br/>especificación de la pieza"]:::impact
    I3["Confía en que lecturas y pasadas<br/>quedan registradas sin intervención"]:::impact
    I4["Reacciona a la desviación o receta<br/>equivocada durante la corrida"]:::impact
    I5["Reconoce la propuesta<br/>y solicita el registro"]:::impact

    D1["Componentes y órdenes OF/WO<br/>US14 · US15 · US17"]:::deliv
    D2["Recetas, bandas de umbral y<br/>parámetros derivados<br/>US54 · US21 · US55"]:::deliv
    D3["Sesión con ingesta automática,<br/>pasadas y sesiones no asignadas<br/>US19 · US20 · US57 · US52"]:::deliv
    D4["Lecturas en vivo, alertas de<br/>desviación y verificación de receta<br/>US22 · US31 · US56"]:::deliv
    D5["Landing Page con propuesta de valor<br/>y CTA Recuperation Supplier<br/>US44 · US45 · US47"]:::deliv

    G1 --> A1 --> I1 --> D1
    A1 --> I2 --> D2
    G1 --> A1b --> I3 --> D3
    A1b --> I4 --> D4
    G1 --> A1c --> I5 --> D5
```

### Business Goal 2 — Evidencia de calidad aceptada por el cliente minero

> **Lograr que el 80 % de las órdenes de recuperación entregadas por los Recuperation Suppliers activos cuenten con un certificado de calidad emitido desde Reliant, y que al menos el 70 % de los reportes que entregan a sus clientes se generen desde plantillas de la plataforma, dentro de los seis meses posteriores a su incorporación.**

| Actor | Impact | Deliverable | User Stories |
|---|---|---|---|
| Rosa Miranda (Ingeniera de Calidad) | Emite la evidencia de calidad en minutos, a partir de la receta y las lecturas ya registradas, en lugar de armarla a mano | Emisión de certificado de calidad por orden de recuperación con cumplimiento por banda | Como ingeniero de calidad, deseo emitir el certificado de calidad de una orden de recuperación a partir de las sesiones registradas y la receta aplicada, para entregar al cliente evidencia documentada de que la pieza fue recubierta dentro de la especificación (US35). Como supervisor de operación, deseo cerrar la orden de recuperación y marcar el componente como entregado, para habilitar la emisión del certificado y el seguimiento en campo (US18). |
| Rosa Miranda (Ingeniera de Calidad) | Responde a una auditoría del cliente con evidencia exportable en lugar de con registros en papel | Reporte de sesión y exportación de historial de sesiones y certificados por periodo | Como supervisor de operación, deseo generar el reporte de una sesión con el resumen de lecturas por banda, pasadas, desviaciones y fallas, para revisar el resultado de la corrida (US36). Como ingeniero de calidad, deseo exportar el historial de sesiones y certificados de un periodo en formato CSV o PDF, para presentarlo durante una auditoría del cliente (US37). |
| Rosa Miranda (Ingeniera de Calidad) | Entrega al cliente reportes con la estructura, la identidad visual y las unidades que este exige, sin rehacerlos en una hoja de cálculo | Plantillas de reporte personalizables, compartibles y con generación en PDF/CSV | Como ingeniero de calidad, deseo crear una plantilla de reporte mediante un formulario, indicando el tipo de reporte, sus secciones, variables, tipo de vista y unidad, para que los reportes de mi organización tengan la estructura que exige el cliente (US59). Como ingeniero de calidad, deseo personalizar el logo, los colores, la tipografía y la orientación de página de una plantilla, para que el reporte refleje la identidad de mi organización (US60). Como ingeniero de calidad, deseo compartir una plantilla con toda mi organización o con usuarios específicos, para que otros generen reportes con la misma estructura sin duplicarla (US61). Como supervisor de operación, deseo generar un reporte a partir de una plantilla y descargarlo en PDF o CSV, para entregarlo al cliente o a la gerencia (US62). Como ingeniero de calidad, deseo marcar una plantilla como predeterminada para cada tipo de reporte, para que los reportes se generen con ella cuando no se indique otra (US63). |
| Lucía Torres (Ingeniera de Confiabilidad) | Acepta el certificado de Reliant como respaldo formal del trabajo del proveedor y lo lee en las unidades de su operación | Consulta de certificados por el cliente, con cumplimiento por parámetro y sin exposición de valores crudos ni de la receta, en unidades preferidas | Como ingeniero de confiabilidad, deseo consultar el certificado de calidad de un componente entregado por mi proveedor, para verificar que fue recubierto dentro de tolerancia (US41). Como usuario de la plataforma, deseo configurar las unidades en que se me presentan los parámetros de proceso, para leer la información en las unidades a las que estoy acostumbrado sin alterar el dato almacenado (US58). |

```mermaid
flowchart LR
    classDef goal fill:#1F3A5F,stroke:#0D1F33,color:#fff
    classDef actor fill:#FFF176,stroke:#F9A825,color:#000
    classDef impact fill:#B3E5FC,stroke:#0277BD,color:#000
    classDef deliv fill:#C8E6C9,stroke:#2E7D32,color:#000

    G2["BG2 · 80 % de órdenes con certificado<br/>y 70 % de reportes desde plantilla<br/>À 6 meses"]:::goal
    A1["Rosa Miranda<br/>Ingeniera de Calidad"]:::actor
    A3["Lucía Torres<br/>Ingeniera de Confiabilidad"]:::actor

    I1["Emite la evidencia en minutos<br/>desde receta y lecturas registradas"]:::impact
    I2["Responde auditorías con<br/>evidencia exportable"]:::impact
    I3["Entrega reportes con la estructura<br/>e identidad que exige el cliente"]:::impact
    I4["Acepta el certificado como respaldo<br/>y lo lee en sus unidades"]:::impact

    D1["Certificado de calidad<br/>por orden<br/>US35 · US18"]:::deliv
    D2["Reporte de sesión y<br/>exportación de evidencia<br/>US36 · US37"]:::deliv
    D3["Plantillas de reporte<br/>personalizables<br/>US59 · US60 · US61 · US62 · US63"]:::deliv
    D4["Consulta de certificados<br/>y unidades preferidas<br/>US41 · US58"]:::deliv

    G2 --> A1 --> I1 --> D1
    A1 --> I2 --> D2
    A1 --> I3 --> D3
    G2 --> A3 --> I4 --> D4
```

### Business Goal 3 — Reducción del tiempo de diagnóstico de fallas

> **Reducir en al menos 40 % el tiempo promedio entre la detención de un sistema HVOF y la identificación de la causa probable de la falla, en los clientes del plan Operator, dentro de los nueve meses posteriores a su incorporación.**

| Actor | Impact | Deliverable | User Stories |
|---|---|---|---|
| Jorge Salinas (Supervisor de Mantenimiento de máquina) | Describe su máquina en la plataforma tal como la conoce, subsistema por subsistema, para que cada tag y cada falla tengan un lugar al que apuntar | Registro del sistema HVOF con controladores, subsistemas con alias y partes; catálogo de tags del controlador con mapeo asistido | Como supervisor de mantenimiento de máquina, deseo registrar un sistema HVOF con su código, fabricante y modelo, y los controladores que lo gobiernan, para que las sesiones y fallas se asocien a un equipo identificado (US07). Como supervisor de mantenimiento de máquina, deseo registrar los subsistemas que componen un sistema HVOF con el alias que usa el controlador, para que las fallas se atribuyan al subsistema correcto (US08). Como supervisor de mantenimiento de máquina, deseo registrar las partes físicas de cada subsistema con su número de serie, fabricante y fecha de instalación, para que el diagnóstico pueda señalar una parte específica (US53). Como supervisor de mantenimiento de máquina, deseo importar el archivo de tags exportado del controlador al catálogo de tags, para que el sistema normalice los tipos de dato y proponga a qué subsistema, parámetro o rol corresponde cada tag (US10). Como supervisor de mantenimiento de máquina, deseo confirmar o corregir el mapeo propuesto para cada tag, para asegurar que las lecturas y fallas se atribuyan correctamente (US11). |
| Jorge Salinas (Supervisor de Mantenimiento de máquina) | Recibe el caso de falla ya abierto con sus síntomas, en lugar de reconstruirlo desde los registros del controlador | Apertura automática de casos de falla a partir de indicadores de falla del controlador | Como supervisor de mantenimiento de máquina, deseo que el sistema abra un caso de falla cuando un tag clasificado como indicador de falla se active durante una sesión, para no depender de que el operador lo reporte (US25). |
| Jorge Salinas (Supervisor de Mantenimiento de máquina) | Sabe qué subsistema y qué parte revisar antes de ir a la máquina | Diagnóstico asistido por reglas causa-efecto con identificación de subsistema y parte sospechosa | Como supervisor de mantenimiento de máquina, deseo que el sistema aplique el catálogo de reglas causa-efecto al caso de falla abierto, para obtener una causa probable y el subsistema o parte sospechosa (US26). Como ingeniero de calidad, deseo crear, editar y desactivar reglas causa-efecto indicando el tag o parámetro disparador, la condición, la causa probable y el subsistema o parte sospechosa, para adaptar el diagnóstico a cada sistema HVOF (US28). |
| Jorge Salinas (Supervisor de Mantenimiento de máquina) | Registra la causa raíz confirmada para que el conocimiento no se pierda cuando cambie el personal | Confirmación de causa raíz y consulta de casos | Como supervisor de mantenimiento de máquina, deseo confirmar o corregir la causa raíz y registrar la acción correctiva de un caso de falla, para que el conocimiento quede documentado en el sistema (US27). Como supervisor de mantenimiento de máquina, deseo consultar los casos de falla filtrando por sistema HVOF, subsistema, parte, tipo y estado, para dar seguimiento a los pendientes (US30). |
| Jorge Salinas (Supervisor de Mantenimiento de máquina) | Interviene una parte antes de que provoque una parada mayor y se entera aunque no esté frente a la plataforma | Detección de patrones recurrentes, alertas críticas y entrega por correo | Como supervisor de mantenimiento de máquina, deseo que el sistema identifique cuando una misma parte acumula fallas del mismo tipo dentro de un periodo, para anticipar un problema mayor (US29). Como supervisor de mantenimiento de máquina, deseo recibir una alerta cuando se abra un caso de falla crítica o se detecte un patrón recurrente, para intervenir oportunamente (US32). Como supervisor de mantenimiento de máquina, deseo recibir por correo electrónico las alertas críticas mediante el servicio externo Mailchimp, para enterarme sin estar frente a la plataforma (US51). Como supervisor de mantenimiento de máquina, deseo consultar la frecuencia de fallas por sistema HVOF, subsistema y parte en un periodo, para priorizar las intervenciones (US38). |

```mermaid
flowchart LR
    classDef goal fill:#1F3A5F,stroke:#0D1F33,color:#fff
    classDef actor fill:#FFF176,stroke:#F9A825,color:#000
    classDef impact fill:#B3E5FC,stroke:#0277BD,color:#000
    classDef deliv fill:#C8E6C9,stroke:#2E7D32,color:#000

    G3["BG3 · −40 % tiempo de<br/>diagnóstico de fallas<br/>À 9 meses"]:::goal
    A2["Jorge Salinas<br/>Supervisor de Mantenimiento<br/>de máquina"]:::actor

    I1["Describe su máquina subsistema<br/>por subsistema en la plataforma"]:::impact
    I2["Recibe el caso ya abierto<br/>con sus síntomas"]:::impact
    I3["Sabe qué subsistema y parte<br/>revisar antes de ir a la máquina"]:::impact
    I4["Registra la causa raíz para<br/>que el conocimiento no se pierda"]:::impact
    I5["Interviene antes de una parada<br/>mayor, aun lejos de la plataforma"]:::impact

    D1["Sistema HVOF, subsistemas, partes<br/>y catálogo de tags<br/>US07 · US08 · US53 · US10 · US11"]:::deliv
    D2["Apertura automática<br/>de casos de falla<br/>US25"]:::deliv
    D3["Diagnóstico por reglas<br/>causa-efecto<br/>US26 · US28"]:::deliv
    D4["Confirmación de causa raíz<br/>y consulta de casos<br/>US27 · US30"]:::deliv
    D5["Patrones recurrentes, alertas<br/>críticas y correo<br/>US29 · US32 · US51 · US38"]:::deliv

    G3 --> A2
    A2 --> I1 --> D1
    A2 --> I2 --> D2
    A2 --> I3 --> D3
    A2 --> I4 --> D4
    A2 --> I5 --> D5
```

### Business Goal 4 — Adopción del segmento Asset Owner

> **Lograr que tres empresas mineras suscriban el plan Asset Owner y registren el retorno de campo de al menos el 60 % de sus componentes recuperados dentro de los dieciocho meses posteriores al lanzamiento.**

| Actor | Impact | Deliverable | User Stories |
|---|---|---|---|
| Lucía Torres (Ingeniera de Confiabilidad) | Registra el retorno de cada componente en la plataforma en lugar de en una hoja de cálculo propia | Registro de retorno de campo con evaluación automática contra el PCR | Como ingeniero de confiabilidad, deseo registrar el retorno de un componente indicando el horómetro alcanzado y el motivo, para que el sistema evalúe si alcanzó su PCR (US40). Como ingeniero de calidad, deseo definir el PCR objetivo en horas por tipo y modelo de componente, para contar con el estándar contra el cual se evaluará el desempeño en campo (US16). |
| Lucía Torres (Ingeniera de Confiabilidad) | Ve en una sola vista todos los componentes recuperados de la mina, sin importar qué proveedor los trabajó | Vista consolidada multi-proveedor de componentes recuperados y vinculación automática cliente–organización | Como analista de compras, deseo consultar en una sola vista todos los componentes recuperados de mi organización con su proveedor, estado y fecha de entrega, para eliminar el cruce manual de información (US39). Como supervisor de operación, deseo registrar los clientes de mi organización con su razón social, RUC y sede, para vincular cada componente a su propietario (US13). |
| Lucía Torres, representando al analista de compras | Sustenta la renovación o el cambio de un proveedor con datos de cumplimiento de PCR en lugar de con percepción | Reporte de cumplimiento de PCR agrupado por proveedor, modelo y tipo | Como ingeniero de confiabilidad, deseo consultar la tasa de cumplimiento de PCR agrupada por proveedor, modelo de máquina y tipo de componente, para sustentar la renovación o cambio de contratos con datos (US42). |
| Rosa Miranda (Ingeniera de Calidad) | Analiza la sesión de origen de cada falla prematura reportada por la mina, en lugar de enterarse por un reclamo sin datos | Correlación automática de falla prematura con la sesión de rociado original | Como ingeniero de calidad, deseo que al registrarse una falla prematura el sistema me presente la sesión de rociado original del componente, para determinar si el origen estuvo en el recubrimiento (US43). |
| Lucía Torres, representando al visitante del segmento | Reconoce en el Landing Page el valor de la vista consolidada y solicita el registro con el plan Asset Owner | Landing Page con sección y call-to-action para Asset Owner; selección de plan por tipo de organización | Como visitante del segmento Asset Owner, deseo acceder a la información específica para empresas propietarias de activos, para identificar si la propuesta responde a mis necesidades (US46). Como administrador de organización, deseo seleccionar el plan correspondiente a mi tipo de organización, para activar las capacidades de la plataforma (US05). |

```mermaid
flowchart LR
    classDef goal fill:#1F3A5F,stroke:#0D1F33,color:#fff
    classDef actor fill:#FFF176,stroke:#F9A825,color:#000
    classDef impact fill:#B3E5FC,stroke:#0277BD,color:#000
    classDef deliv fill:#C8E6C9,stroke:#2E7D32,color:#000

    G4["BG4 · 3 mineras en el plan Asset Owner<br/>y 60 % de retornos registrados<br/>À 18 meses"]:::goal
    A3["Lucía Torres<br/>Ingeniera de Confiabilidad"]:::actor
    A3b["Lucía Torres<br/>(analista de compras)"]:::actor
    A1["Rosa Miranda<br/>Ingeniera de Calidad"]:::actor
    A3c["Lucía Torres<br/>(visitante del segmento)"]:::actor

    I1["Registra el retorno en la<br/>plataforma, no en Excel"]:::impact
    I2["Ve todos sus componentes<br/>sin importar el proveedor"]:::impact
    I3["Decide contratos con datos<br/>de cumplimiento PCR"]:::impact
    I4["Analiza la sesión de origen<br/>de cada falla prematura"]:::impact
    I5["Reconoce el valor y se registra<br/>con el plan Asset Owner"]:::impact

    D1["Retorno de campo con<br/>evaluación contra PCR<br/>US40 · US16"]:::deliv
    D2["Vista consolidada multi-proveedor<br/>y vinculación cliente–organización<br/>US39 · US13"]:::deliv
    D3["Reporte de cumplimiento<br/>PCR por proveedor<br/>US42"]:::deliv
    D4["Correlación falla prematura<br/>con sesión de origen<br/>US43"]:::deliv
    D5["Landing Page con CTA Asset Owner<br/>y selección de plan<br/>US46 · US05"]:::deliv

    G4 --> A3 --> I1 --> D1
    A3 --> I2 --> D2
    G4 --> A3b --> I3 --> D3
    G4 --> A1 --> I4 --> D4
    G4 --> A3c --> I5 --> D5
```

### Síntesis

Los cuatro Business Goals se refuerzan entre sí. BG1 y BG4 miden la adopción de cada segmento pagante; BG2 y BG3 miden el valor que cada segmento obtiene una vez adoptada la plataforma y son, a la vez, los mecanismos que sostienen la renovación de las suscripciones. El mapa hace visible además la dependencia entre segmentos: los deliverables de BG4 (vista consolidada, cumplimiento de PCR, correlación de fallas prematuras) solo producen impacto cuando los Recuperation Suppliers ya registran sesiones y emiten certificados (BG1 y BG2), lo que explica el orden del Product Backlog de la sección 3.3. Las historias no referenciadas en los mapas (autenticación, roles, vigencia de suscripción, cambio de estado del sistema HVOF, cierre de sesión e historial de sesiones, preferencias y atención de alertas, cambio de idioma, newsletter, términos y condiciones, editor drag & drop y las Technical Stories) son habilitadoras de los deliverables anteriores y no provocan por sí mismas un cambio de comportamiento en los actores.

## 3.3. Product Backlog

El Product Backlog de Reliant ordena todas las User Stories y Technical Stories de la sección 3.1 según su prioridad para el negocio. El orden responde a la estrategia de entrada al mercado descrita en 1.3: primero las historias del Landing Page (Sprint 1), luego las que permiten a un Recuperation Supplier registrar su organización, su equipamiento, sus recetas y sus órdenes de recuperación y ejecutar una sesión de rociado de extremo a extremo (Sprint 2), y a continuación las Technical Stories del RESTful API, la ingesta automática de telemetría, las alertas, el diagnóstico de fallas, la evidencia de calidad y las funciones del segmento Asset Owner.

La estimación se expresa en Story Points sobre la escala de Fibonacci (1, 2, 3, 5, 8), considerando la complejidad, el esfuerzo y la incertidumbre de cada historia relativa a las demás. Las historias incorporadas desde la versión AV1 conservan la estimación acordada por el equipo en ese entregable.

El Product Backlog se gestiona en Trello, con una lista por Sprint y una etiqueta por Epic: [https://trello.com/b/aDFKmtGp/reliant-product-backlog](https://trello.com/b/aDFKmtGp/reliant-product-backlog). Cada tarjeta indica sus Story Points entre paréntesis.

<p align="center"><img src="assets/img/3.chapter-iii/3.3.product-backlog/3.3-trello-product-backlog.png" alt="Product Backlog de Reliant en Trello: Epics, Product Backlog, Sprint 1 y Sprint 2"></p>

<p align="center"><img src="assets/img/3.chapter-iii/3.3.product-backlog/3.3-trello-product-backlog-sprints.png" alt="Listas de Sprint del Product Backlog de Reliant en Trello"></p>

| # Orden | User Story Id | Título | Descripción | Story Points (1 / 2 / 3 / 5 / 8) |
|---|---|---|---|---|
| 1 | US44 | Conocer la propuesta de valor | Como visitante, deseo conocer el problema que resuelve Reliant y sus beneficios desde la página principal, para decidir si la solución es relevante para mi organización. | 3 |
| 2 | US45 | Información para Recuperation Supplier | Como visitante del segmento Recuperation Supplier, deseo acceder a la información específica para empresas que operan procesos HVOF, para identificar si la propuesta responde a mis necesidades. | 2 |
| 3 | US46 | Información para Asset Owner | Como visitante del segmento Asset Owner, deseo acceder a la información específica para empresas propietarias de activos, para identificar si la propuesta responde a mis necesidades. | 2 |
| 4 | US47 | Registro desde call-to-action segmentado | Como visitante, deseo iniciar el registro desde el call-to-action de mi segmento, para llegar directamente a la vista de registro correspondiente en la Web Application. | 2 |
| 5 | US48 | Cambio de idioma | Como visitante, deseo cambiar el idioma del Landing Page entre inglés y español, para leer el contenido en el idioma de mi preferencia. | 3 |
| 6 | US49 | Suscripción al newsletter | Como visitante, deseo suscribirme al newsletter de InnovaCorp con mi correo electrónico, para recibir novedades sobre Reliant y el sector. | 3 |
| 7 | US50 | Acceso a Términos y Condiciones | Como visitante, deseo acceder a los Términos y Condiciones del servicio desde el pie de página, para conocer las reglas de uso y el tratamiento de la información antes de registrarme. | 1 |
| 8 | US65 | Navegación por la aplicación | Como usuario de la plataforma, deseo navegar entre las secciones de la Web Application desde una barra de navegación común, para llegar a las funciones de mi rol sin perderme. | 3 |
| 9 | US66 | Cambio de idioma de la aplicación | Como usuario de la plataforma, deseo cambiar el idioma de la Web Application entre español e inglés, para trabajar en el idioma de mi preferencia. | 2 |
| 10 | US01 | Registro de organización | Como administrador de una organización, deseo registrar mi organización indicando su tipo (Recuperation Supplier o Asset Owner), para habilitar el acceso de mi equipo a la plataforma. | 3 |
| 11 | US02 | Inicio de sesión | Como usuario registrado, deseo iniciar sesión con mis credenciales, para acceder a las funciones que corresponden a mi rol. | 3 |
| 12 | US67 | Gestión de la sesión del usuario | Como usuario registrado, deseo ver con qué cuenta estoy conectado y cerrar mi sesión, para proteger el acceso a la información de mi organización cuando dejo de usar la plataforma. | 2 |
| 13 | US03 | Asignación de roles | Como administrador de organización, deseo asignar roles a los usuarios de mi organización, para que cada uno acceda solo a las funciones que le corresponden. | 3 |
| 14 | US04 | Restricción de acceso por rol | Como administrador de organización, deseo que las funciones de la plataforma se restrinjan según el rol del usuario, para proteger la información de la organización. | 3 |
| 15 | US05 | Selección de plan | Como administrador de organización, deseo seleccionar el plan correspondiente a mi tipo de organización (Operator, por sistema HVOF monitoreado, o Asset Owner, por componentes en seguimiento), para activar las capacidades de la plataforma. | 3 |
| 16 | US06 | Consulta y vigencia de suscripción | Como administrador de organización, deseo consultar el estado y la vigencia de mi suscripción, para anticipar su renovación. | 2 |
| 17 | US13 | Registro de cliente | Como supervisor de operación, deseo registrar los clientes de mi organización con su razón social, RUC y sede, para vincular cada componente a su propietario. | 2 |
| 18 | US14 | Registro de componente recibido | Como operador HVOF, deseo registrar un componente recibido con su número de serie, part number, tipo, modelo de máquina, posición y cliente, para identificarlo durante todo el proceso y seleccionar la receta que le corresponde. | 3 |
| 19 | US15 | Registro de orden de recuperación | Como supervisor de operación, deseo registrar la orden de recuperación con su OF y WO, horómetro de ingreso, peso y lote de polvo, para trazar el trabajo realizado sobre el componente. | 5 |
| 20 | US07 | Registro de sistema HVOF y sus controladores | Como supervisor de mantenimiento de máquina, deseo registrar un sistema HVOF con su código, fabricante y modelo, y los controladores (PLC) que lo gobiernan con su marca, modelo y dirección IP, para que las sesiones y fallas se asocien a un equipo identificado. | 3 |
| 21 | US12 | Cambio de estado de sistema HVOF | Como supervisor de mantenimiento de máquina, deseo cambiar el estado de un sistema HVOF (activo, en mantenimiento, fuera de servicio), para impedir que se inicien sesiones en un equipo no disponible. | 2 |
| 22 | US08 | Registro de subsistemas del sistema HVOF | Como supervisor de mantenimiento de máquina, deseo registrar los subsistemas que componen un sistema HVOF (alimentador de polvo, manipulador de pistola, colector de polvo, distribuidor de gases, entre otros) con el alias que usa el controlador (FDR, GM, DH, GD), para que las fallas se atribuyan al subsistema correcto. | 3 |
| 23 | US53 | Registro de partes de un subsistema | Como supervisor de mantenimiento de máquina, deseo registrar las partes físicas de cada subsistema (motor del alimentador, tolva, spindle, ejes, filtros, entre otras) con su número de serie, fabricante y fecha de instalación, para que el diagnóstico pueda señalar una parte específica y el conteo de fallas se reinicie cuando se reemplace. | 3 |
| 24 | US54 | Definición de recetas con bandas de umbral y componentes aplicables | Como ingeniero de calidad, deseo definir recetas de rociado por sistema HVOF con el valor nominal y las bandas de umbral (advertencia y parada, inferior y superior) de cada parámetro, indicando a qué tipos de componente, modelos de máquina y posiciones aplican, para que cada lectura se evalúe contra la especificación de la pieza que se recubre y no solo contra los límites de parada de la máquina. | 8 |
| 25 | US19 | Inicio de sesión de rociado | Como operador HVOF, deseo iniciar una sesión de rociado seleccionando el sistema HVOF, la orden de recuperación y la receta aplicable al componente, para que las lecturas del proceso se asocien al componente correcto y se evalúen contra su especificación. | 3 |
| 26 | US21 | Clasificación de lecturas por banda de umbral | Como ingeniero de calidad, deseo que el sistema clasifique cada lectura según la banda de la receta vigente de la sesión (nominal, advertencia o parada, inferior o superior), para detectar desviaciones que el controlador no alarma porque solo actúa en los límites de parada. | 5 |
| 27 | US22 | Visualización de lecturas en vivo | Como operador HVOF, deseo ver los valores actuales de los parámetros durante la sesión, para reaccionar ante una desviación mientras la corrida está en curso. | 5 |
| 28 | US23 | Finalización o aborto de sesión | Como operador HVOF, deseo completar o abortar una sesión indicando el motivo, para dejar constancia del resultado de la corrida. | 2 |
| 29 | US24 | Historial de sesiones por sistema HVOF | Como supervisor de operación, deseo consultar el historial de sesiones de un sistema HVOF filtrando por fecha y orden de recuperación, para revisar corridas pasadas. | 3 |
| 30 | TS01 | Registro de organización y administrador | Como developer, deseo consumir el endpoint POST /api/v1/authentication/sign-up, para registrar una organización y su usuario administrador desde la Web Application. | 3 |
| 31 | TS02 | Autenticación de usuario | Como developer, deseo consumir el endpoint POST /api/v1/authentication/sign-in, para obtener el token de acceso que autoriza las demás peticiones. | 3 |
| 32 | TS03 | Registro de sistema HVOF | Como developer, deseo consumir el endpoint POST /api/v1/hvof-systems, para registrar un sistema HVOF con su código, fabricante y modelo. | 3 |
| 33 | TS04 | Registro de controlador del sistema HVOF | Como developer, deseo consumir el endpoint POST /api/v1/hvof-systems/{systemId}/controllers, para registrar un controlador (PLC) con su marca, modelo y dirección IP. | 3 |
| 34 | TS07 | Registro de componente | Como developer, deseo consumir el endpoint POST /api/v1/components, para registrar un componente recibido del cliente. | 3 |
| 35 | TS08 | Registro de orden de recuperación | Como developer, deseo consumir el endpoint POST /api/v1/recuperations, para crear la orden de recuperación con su OF y WO vinculada a un componente. | 3 |
| 36 | TS09 | Inicio de sesión de rociado | Como developer, deseo consumir el endpoint POST /api/v1/spray-sessions, para iniciar una sesión vinculada a un sistema HVOF, una orden de recuperación y una receta. | 3 |
| 37 | TS10 | Ingesta de lecturas de telemetría | Como developer, deseo consumir el endpoint POST /api/v1/spray-sessions/{sessionId}/readings, para enviar lotes de lecturas del controlador a una sesión. | 8 |
| 38 | TS11 | Consulta de lecturas de una sesión | Como developer, deseo consumir el endpoint GET /api/v1/spray-sessions/{sessionId}/readings, para obtener las lecturas de una sesión y mostrarlas en la vista de monitoreo. | 3 |
| 39 | TS19 | Gestión de recetas del sistema HVOF | Como developer, deseo consumir los endpoints POST /api/v1/hvof-systems/{systemId}/recipes y PUT /api/v1/recipes/{recipeId}, para crear y actualizar recetas con sus parámetros, bandas de umbral y aplicabilidad. | 5 |
| 40 | US10 | Importación del catálogo de tags del controlador | Como supervisor de mantenimiento de máquina, deseo importar el archivo de tags exportado del controlador (CSV o JSON) al catálogo de tags del controlador, para que el sistema normalice los tipos de dato del fabricante y proponga a qué subsistema, parámetro o rol de estado corresponde cada tag. | 8 |
| 41 | US11 | Confirmación de mapeo de tags | Como supervisor de mantenimiento de máquina, deseo confirmar o corregir el mapeo propuesto para cada tag (subsistema, parte, parámetro o rol de estado y tipo de tag), para asegurar que las lecturas y fallas se atribuyan correctamente. | 5 |
| 42 | TS05 | Importación del catálogo de tags del controlador | Como developer, deseo consumir el endpoint POST /api/v1/controllers/{controllerId}/tag-catalog/imports, para cargar el archivo de tags y obtener el catálogo normalizado con las propuestas de mapeo. | 8 |
| 43 | TS06 | Confirmación de mapeo de tag | Como developer, deseo consumir el endpoint PUT /api/v1/controllers/{controllerId}/tag-mappings/{tagId}, para confirmar o corregir el mapeo de un tag. | 3 |
| 44 | US20 | Ingesta automática de lecturas | Como supervisor de operación, deseo que las lecturas del proceso lleguen automáticamente desde el cliente de telemetría conectado al controlador durante la sesión, para no depender de registros manuales. | 8 |
| 45 | US52 | Recepción de telemetría desde el cliente del controlador | Como supervisor de operación, deseo que la plataforma reciba la telemetría desde un cliente externo (gateway o simulador) conectado al controlador del sistema HVOF, para que el registro del proceso no dependa de intervención humana. | 5 |
| 46 | US57 | Detección de pasadas de rociado y sesiones no asignadas | Como operador HVOF, deseo que el sistema detecte automáticamente el inicio y fin de cada pasada de rociado a partir del tag de estado del controlador, y que conserve en una sesión no asignada las lecturas que lleguen sin una sesión abierta, para no perder telemetría cuando la sesión no se abrió a tiempo. | 8 |
| 47 | US56 | Advertencia por receta no correspondiente al componente | Como supervisor de operación, deseo que el sistema advierta cuando la receta cargada en el controlador no corresponde al componente de la orden en curso, para evitar recubrir una pieza con los parámetros de otra. | 3 |
| 48 | US55 | Definición de parámetros derivados | Como ingeniero de calidad, deseo definir parámetros derivados mediante una fórmula sobre los tags mapeados del controlador (por ejemplo relación combustible-oxígeno o flujo total de gases), para monitorear variables que el controlador no expone directamente. | 5 |
| 49 | TS20 | Definición de parámetros derivados | Como developer, deseo consumir el endpoint POST /api/v1/hvof-systems/{systemId}/derived-parameters, para registrar un parámetro derivado con su expresión sobre los tags mapeados. | 3 |
| 50 | US31 | Alerta por desviación de parámetro | Como operador HVOF, deseo recibir una alerta en la plataforma cuando un parámetro salga de la banda nominal de la receta, con severidad distinta si alcanza la banda de advertencia o la de parada, para actuar mientras la corrida está en curso. | 5 |
| 51 | US32 | Alerta por falla crítica o patrón recurrente | Como supervisor de mantenimiento de máquina, deseo recibir una alerta cuando se abra un caso de falla crítica o se detecte un patrón recurrente, para intervenir oportunamente. | 3 |
| 52 | US34 | Atención de alertas | Como usuario de la plataforma, deseo marcar una alerta como atendida, para distinguir las pendientes de las ya revisadas. | 2 |
| 53 | TS17 | Consulta de alertas del usuario | Como developer, deseo consumir el endpoint GET /api/v1/alerts, para obtener las alertas dirigidas al usuario autenticado y su estado. | 3 |
| 54 | US33 | Preferencias de notificación | Como usuario de la plataforma, deseo configurar qué tipos de alerta recibo y por qué canal, para recibir únicamente lo relevante para mi rol. | 3 |
| 55 | US51 | Entrega de alertas por correo electrónico | Como supervisor de mantenimiento de máquina, deseo recibir por correo electrónico las alertas críticas mediante el servicio externo Mailchimp, para enterarme sin estar frente a la plataforma. | 5 |
| 56 | US16 | Definición de PCR objetivo | Como ingeniero de calidad, deseo definir el PCR objetivo en horas por tipo y modelo de componente, para contar con el estándar contra el cual se evaluará el desempeño en campo. | 3 |
| 57 | US17 | Consulta de historial de componente | Como ingeniero de calidad, deseo consultar el historial completo de un componente por su número de serie, OF o WO, para responder ante un cuestionamiento del cliente. | 5 |
| 58 | US18 | Cierre y entrega de orden | Como supervisor de operación, deseo cerrar la orden de recuperación y marcar el componente como entregado, para habilitar la emisión del certificado y el seguimiento en campo. | 3 |
| 59 | US25 | Apertura automática de caso de falla | Como supervisor de mantenimiento de máquina, deseo que el sistema abra un caso de falla cuando un tag clasificado como indicador de falla se active durante una sesión, para no depender de que el operador lo reporte. | 8 |
| 60 | US26 | Diagnóstico asistido por reglas causa-efecto | Como supervisor de mantenimiento de máquina, deseo que el sistema aplique el catálogo de reglas causa-efecto al caso de falla abierto, para obtener una causa probable y el subsistema o parte sospechosa. | 8 |
| 61 | US27 | Confirmación de causa raíz | Como supervisor de mantenimiento de máquina, deseo confirmar o corregir la causa raíz y registrar la acción correctiva de un caso de falla, para que el conocimiento quede documentado en el sistema. | 3 |
| 62 | US28 | Gestión del catálogo de reglas | Como ingeniero de calidad, deseo crear, editar y desactivar reglas causa-efecto indicando el tag o parámetro disparador, la condición, la causa probable y el subsistema o parte sospechosa, para adaptar el diagnóstico a cada sistema HVOF. | 5 |
| 63 | TS12 | Consulta de casos de falla | Como developer, deseo consumir el endpoint GET /api/v1/fault-cases, para listar los casos de falla con filtros de sistema HVOF, subsistema, parte, tipo y estado. | 3 |
| 64 | TS13 | Confirmación de causa raíz | Como developer, deseo consumir el endpoint PATCH /api/v1/fault-cases/{faultCaseId}/root-cause, para registrar la causa raíz confirmada y la acción correctiva. | 2 |
| 65 | US29 | Detección de patrón recurrente | Como supervisor de mantenimiento de máquina, deseo que el sistema identifique cuando una misma parte acumula fallas del mismo tipo dentro de un periodo, para anticipar un problema mayor. | 5 |
| 66 | US30 | Consulta de casos de falla | Como supervisor de mantenimiento de máquina, deseo consultar los casos de falla filtrando por sistema HVOF, subsistema, parte, tipo y estado, para dar seguimiento a los pendientes. | 3 |
| 67 | US35 | Emisión de certificado de calidad | Como ingeniero de calidad, deseo emitir el certificado de calidad de una orden de recuperación a partir de las sesiones registradas y la receta aplicada, para entregar al cliente evidencia documentada de que la pieza fue recubierta dentro de la especificación. | 8 |
| 68 | TS14 | Emisión de certificado de calidad | Como developer, deseo consumir el endpoint POST /api/v1/recuperations/{recuperationId}/quality-certificate, para emitir el certificado de una orden cerrada. | 5 |
| 69 | US36 | Reporte de sesión | Como supervisor de operación, deseo generar el reporte de una sesión con el resumen de lecturas por banda, pasadas, desviaciones y fallas, para revisar el resultado de la corrida. | 3 |
| 70 | US37 | Exportación de evidencia para auditoría | Como ingeniero de calidad, deseo exportar el historial de sesiones y certificados de un periodo en formato CSV o PDF, para presentarlo durante una auditoría del cliente. | 5 |
| 71 | US38 | Reporte de frecuencia de fallas | Como supervisor de mantenimiento de máquina, deseo consultar la frecuencia de fallas por sistema HVOF, subsistema y parte en un periodo, para priorizar las intervenciones. | 3 |
| 72 | US40 | Registro de retorno de campo | Como ingeniero de confiabilidad, deseo registrar el retorno de un componente indicando el horómetro alcanzado y el motivo, para que el sistema evalúe si alcanzó su PCR. | 5 |
| 73 | TS15 | Registro de retorno de campo | Como developer, deseo consumir el endpoint POST /api/v1/components/{componentId}/field-returns, para registrar el retorno de un componente y su evaluación contra el PCR. | 3 |
| 74 | US41 | Consulta de certificado por el cliente | Como ingeniero de confiabilidad, deseo consultar el certificado de calidad de un componente entregado por mi proveedor, para verificar que fue recubierto dentro de tolerancia. | 3 |
| 75 | US39 | Vista consolidada de componentes recuperados | Como analista de compras, deseo consultar en una sola vista todos los componentes recuperados de mi organización con su proveedor, estado y fecha de entrega, para eliminar el cruce manual de información. | 5 |
| 76 | US42 | Cumplimiento de PCR por proveedor | Como ingeniero de confiabilidad, deseo consultar la tasa de cumplimiento de PCR agrupada por proveedor, modelo de máquina y tipo de componente, para sustentar la renovación o cambio de contratos con datos. | 8 |
| 77 | TS16 | Reporte de cumplimiento PCR | Como developer, deseo consumir el endpoint GET /api/v1/reports/pcr-compliance, para obtener la tasa de cumplimiento agrupada por proveedor, modelo o tipo de componente. | 5 |
| 78 | US43 | Correlación de falla prematura con sesión de origen | Como ingeniero de calidad, deseo que al registrarse una falla prematura el sistema me presente la sesión de rociado original del componente, para determinar si el origen estuvo en el recubrimiento. | 5 |
| 79 | US58 | Configuración de unidades de medida preferidas | Como usuario de la plataforma, deseo configurar las unidades en que se me presentan los parámetros de proceso (por ejemplo psi o bar, ░C o ░F, g/min o lb/h), para leer la información en las unidades a las que estoy acostumbrado sin alterar el dato almacenado. | 3 |
| 80 | TS21 | Preferencias de unidades del usuario | Como developer, deseo consumir el endpoint PUT /api/v1/users/{userId}/unit-preferences, para almacenar las unidades preferidas por magnitud del usuario autenticado. | 2 |
| 81 | US59 | Creación de plantilla de reporte mediante formulario | Como ingeniero de calidad, deseo crear una plantilla de reporte mediante un formulario, indicando el tipo de reporte, sus secciones, las variables de cada sección, el tipo de vista (tabla, gráfico o indicador) y la unidad, para que los reportes de mi organización tengan la estructura que exige el cliente. | 5 |
| 82 | US60 | Personalización de identidad visual y layout de la plantilla | Como ingeniero de calidad, deseo personalizar el logo, los colores, la tipografía y la orientación de página de una plantilla, para que el reporte refleje la identidad de mi organización. | 5 |
| 83 | US61 | Compartición de plantillas | Como ingeniero de calidad, deseo compartir una plantilla con toda mi organización o con usuarios específicos, para que otros generen reportes con la misma estructura sin duplicarla. | 3 |
| 84 | US62 | Generación y descarga de reportes desde plantilla | Como supervisor de operación, deseo generar un reporte a partir de una plantilla indicando su objeto (sesión, orden de recuperación, sistema HVOF o periodo) y descargarlo en PDF o CSV, para entregarlo al cliente o a la gerencia. | 8 |
| 85 | US63 | Plantilla predeterminada por tipo de reporte | Como ingeniero de calidad, deseo marcar una plantilla como predeterminada para cada tipo de reporte de mi organización, para que los reportes se generen con ella cuando no se indique otra. | 2 |
| 86 | US64 | Diseño de plantilla mediante editor visual drag & drop | Como ingeniero de calidad, deseo diseñar la plantilla arrastrando y soltando secciones y widgets sobre un lienzo con vista previa, para ajustar la disposición del reporte sin editar los campos uno por uno. | 8 |
| 87 | TS22 | Gestión de plantillas de reporte | Como developer, deseo consumir los endpoints POST /api/v1/report-templates, PUT /api/v1/report-templates/{templateId}/sections, POST /api/v1/report-templates/{templateId}/logo y POST /api/v1/report-templates/{templateId}/shares, para crear, estructurar, personalizar y compartir plantillas. | 5 |
| 88 | TS23 | Generación y descarga de reportes | Como developer, deseo consumir los endpoints POST /api/v1/reports y GET /api/v1/reports/{reportId}, para generar un reporte a partir de una plantilla y descargarlo en el formato solicitado. | 5 |
| 89 | TS18 | Suscripción al newsletter vía Mailchimp | Como developer, deseo consumir el endpoint POST /api/v1/newsletter/subscriptions, para registrar un correo en la audiencia de Mailchimp desde el Landing Page. | 3 |

# Capítulo IV: Product Design
Este capítulo abarca los aspectos relacionados con el diseño de la solución, incluyendo el estilo visual, los diagramas C4, los diagramas de clases y los modelos de bases de datos.

## 4.1. Style Guidelines.
Durante el desarrollo de Reliant, es fundamental establecer lineamientos visuales que garanticen la coherencia y uniformidad de las interfaces del producto. La falta de consistencia en el uso de colores, tipografías, componentes y estilos de interacción puede dificultar la comprensión de la información y afectar la experiencia de los usuarios. En este contexto, las Style Guidelines definen los criterios visuales y funcionales que orientan el diseño de la Landing Page y la Web Application de Reliant. Estas directrices se adaptan a las necesidades de los usuarios involucrados en la gestión y el monitoreo de procesos, equipos, componentes y recursos de los sectores industrial y minero. Asimismo, buscan garantizar una interfaz clara, organizada y consistente, que facilite la navegación, la consulta de información, el seguimiento de alertas y la gestión eficiente de los distintos módulos de la plataforma.

### 4.1.1. General Style Guidelines
Las General Style Guidelines establecen las normas visuales que orientan el diseño de las interfaces de Reliant. Estas directrices definen los criterios de identidad visual, tipografía, colores, espaciado y tono de comunicación, con el propósito de mantener la consistencia entre la Landing Page y la Web Application, facilitar la comprensión de la información y garantizar una experiencia de usuario clara y organizada.

**Branding**

**Brand Overview:**
Reliant es una plataforma digital orientada a la gestión y el monitoreo de procesos, equipos, componentes y recursos de los sectores industrial y minero. Su propuesta busca facilitar el acceso a la información operativa, el seguimiento de alertas y la gestión de los distintos módulos de la plataforma mediante interfaces claras y organizadas. La identidad visual se fundamenta en los conceptos de innovación, control y eficiencia, priorizando una presentación ordenada de los datos y una interacción intuitiva que permita a los usuarios realizar sus actividades de manera eficiente.

- **Misión:** Facilitar la gestión y el monitoreo de procesos, equipos, componentes y recursos industriales y mineros mediante una plataforma digital que permita consultar información, realizar seguimiento de alertas y gestionar las operaciones de manera clara y eficiente.
- **Visión:** Consolidarse como una plataforma de referencia para la gestión y el monitoreo de recursos en los sectores industrial y minero, promoviendo la eficiencia operativa mediante una experiencia digital organizada, confiable y accesible.

<p align="center"><img src="assets/img/chapter-ii/needfinding/logo_grupo.png"></p>

**Brand Name:**
El nombre Reliant representa la identidad de una solución digital orientada a la gestión y el monitoreo de procesos en los sectores industrial y minero. Su identidad busca transmitir confianza, control y eficiencia, atributos fundamentales para una plataforma que facilita la consulta de información operativa y el seguimiento de equipos, componentes y recursos. Estos conceptos se reflejan en una propuesta visual organizada y funcional, diseñada para mantener una presentación coherente en las diferentes interfaces del producto.

<p align="center"><img src="assets/img/chapter-ii/needfinding/logo_producto.png"></p>

**Colores:**
La selección de colores constituye un elemento fundamental para establecer la identidad visual de Reliant y facilitar la identificación de los componentes de la interfaz. La paleta cromática utiliza el marrón oscuro en textos y elementos principales, mientras que el crema claro y el blanco se emplean en fondos y espacios visuales para mantener una presentación limpia y equilibrada. Asimismo, el naranja se utiliza para destacar botones, acciones principales y elementos relevantes, permitiendo establecer una jerarquía visual que facilite la identificación de las opciones disponibles y la interacción con los diferentes módulos de la plataforma.

<p align="center"><img src="assets/img/chapter-ii/needfinding/colors.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/colors1.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/colors2.png"></p>

**Tipografía:**
La tipografía cumple un papel importante en la legibilidad de los contenidos y en la jerarquización de la información presentada en las interfaces de Reliant. Para el proyecto, se han seleccionado las fuentes Balsamiq Sans, Goblin One y Kaushan Script, cada una con una función específica dentro de la identidad visual. Balsamiq Sans se utiliza en textos generales, etiquetas y componentes informativos, favoreciendo la lectura del contenido. Goblin One se emplea en títulos y elementos destacados, mientras que Kaushan Script se reserva para elementos decorativos o distintivos de la identidad visual. Esta combinación permite diferenciar los niveles de información y mantener una presentación coherente tanto en la Landing Page como en la Web Application.

<p align="center"><img src="assets/img/chapter-ii/needfinding/tipoletra.png"></p>

**Spacing:**
El sistema de espaciado de Reliant establece criterios para distribuir los elementos de la interfaz de manera ordenada y evitar la saturación visual. Se consideran separaciones consistentes entre títulos, textos, botones, formularios, tablas y componentes de navegación, con el objetivo de mejorar la legibilidad y facilitar la identificación de la información. La configuración de estos espacios se realiza mediante las herramientas de diseño de Figma, teniendo en cuenta la disposición de los componentes y las necesidades de las diferentes vistas de la plataforma.

**Tone of Voice:**
El tono de comunicación de Reliant es profesional, claro, directo y orientado a la eficiencia operativa. Debido a que la plataforma está enfocada en la gestión y el monitoreo de procesos industriales y mineros, los mensajes deben transmitir confianza, control y confiabilidad. Para ello, se prioriza el uso de expresiones comprensibles y precisas, evitando términos excesivamente técnicos cuando no sean necesarios. Asimismo, las etiquetas, alertas y notificaciones deben informar de manera clara sobre las acciones disponibles y los estados de los registros, equipos y componentes, facilitando la interpretación de la información y la toma de decisiones.

### 4.1.2. Web Style Guidelines
El diseño web de Reliant se basa en la claridad, la organización y la eficiencia en la gestión de procesos y recursos de los sectores industrial y minero. Las interfaces de la Landing Page y la Web Application se estructuran en secciones y módulos que facilitan la navegación, la consulta de información y el acceso a las funcionalidades disponibles. La Landing Page presenta las principales características de la plataforma e incorpora opciones de ingreso y registro, mientras que la Web Application organiza las funciones de gestión mediante una barra superior y un menú lateral que permite acceder a los módulos de Usuarios, Equipos, Componentes, Señales, Alertas, Reportes e Inventario.

- **Imágenes:**
En el diseño web de Reliant, las imágenes y los recursos gráficos se utilizan de manera estratégica para reforzar la identidad visual del producto y facilitar la comprensión de sus funcionalidades. En la Landing Page, estos elementos permiten presentar la propuesta de valor de la plataforma y contextualizar su aplicación en los sectores industrial y minero. En la Web Application, se prioriza la presentación de información operativa mediante indicadores, estados y elementos visuales relacionados con los equipos, componentes y alertas. Se busca evitar el uso excesivo de imágenes decorativas que puedan distraer al usuario de las tareas principales, manteniendo una interfaz organizada y funcional.

- **Botones:**
Los botones de Reliant siguen los criterios establecidos en las General Style Guidelines, utilizando una jerarquía visual que permite distinguir las acciones principales de las secundarias. El color naranja (#E2942E) se emplea para destacar acciones relevantes, como ingresar a la plataforma, registrar información, guardar cambios o iniciar una operación. Asimismo, los botones presentan estados visuales de interacción, como hover y focus, que proporcionan retroalimentación al usuario. Su ubicación y diseño buscan facilitar la identificación de las acciones disponibles y mantener una interacción coherente en los diferentes módulos de la plataforma.

- **Pantallas Emergentes:**
Las pantallas emergentes de Reliant se utilizan para presentar mensajes de confirmación, advertencias e información relevante durante la interacción con la plataforma. Estos elementos permiten confirmar acciones importantes, especialmente aquellas relacionadas con la modificación o eliminación de registros de usuarios, equipos, componentes e información de inventario. Su contenido debe ser claro y directo, indicando la acción que se realizará y sus posibles consecuencias cuando corresponda. De esta manera, se busca reducir errores durante la gestión de la información y proporcionar al usuario mayor claridad antes de completar operaciones relevantes.

- **Formularios:**
Los formularios de Reliant están diseñados para facilitar el registro y la actualización de información dentro de los distintos módulos de la Web Application. Cada campo cuenta con etiquetas visibles, una distribución ordenada y espacios adecuados que favorecen la lectura y la identificación de los datos requeridos. Asimismo, los mensajes de validación permiten informar al usuario cuando existen campos incompletos o datos incorrectos, orientándolo para corregir los errores antes de continuar con el proceso.

- **Tarjetas y componentes de información:**
Las tarjetas se utilizan para presentar indicadores, estados de equipos, alertas y otros datos relevantes de manera organizada. Cada componente mantiene una estructura visual consistente que facilita la identificación y comparación de la información. Esta organización permite distribuir los registros y los indicadores en secciones diferenciadas, favoreciendo la consulta de datos y el seguimiento de la información operativa.

- **Diseño adaptable:**
Las interfaces web de Reliant consideran la adaptación de sus componentes a diferentes tamaños de pantalla. En equipos de escritorio, la Web Application utiliza una estructura que combina una barra superior, un menú lateral y áreas de contenido destinadas a la gestión de registros e indicadores. En pantallas de menor tamaño, la distribución de los elementos debe ajustarse para conservar la legibilidad, evitar desbordamientos horizontales y facilitar la interacción con los botones, formularios y componentes de información.

- **Accesibilidad:**
El diseño web de Reliant considera criterios de accesibilidad orientados a facilitar la comprensión y el uso de la plataforma. Para ello, se prioriza el contraste entre el texto y el fondo, el uso de etiquetas descriptivas en los formularios, los nombres comprensibles en los botones y una jerarquía visual clara. Asimismo, los estados de interacción deben permitir identificar los elementos activos y las opciones disponibles, contribuyendo a una experiencia de uso más clara y consistente.

## 4.2. Information Architecture
La arquitectura de información de Reliant permite organizar y estructurar los contenidos de la plataforma para facilitar la identificación de las funcionalidades y el acceso a la información requerida. Debido a que la solución está orientada a la gestión y el monitoreo de procesos, equipos, componentes y recursos de los sectores industrial y minero, resulta fundamental establecer una distribución clara de los módulos y las acciones disponibles. La Landing Page presenta la propuesta de valor y las principales características del producto, mientras que la Web Application permite consultar y administrar información operativa mediante módulos específicos. Esta organización facilita la navegación y contribuye a una experiencia de usuario coherente durante la interacción con las diferentes interfaces de la plataforma.

### 4.2.1. Organization System
El sistema de organización de Reliant está diseñado para estructurar visualmente los contenidos y facilitar el acceso a las diferentes funcionalidades de la plataforma mediante una organización jerárquica y temática.
En la Landing Page, el contenido se distribuye desde la presentación inicial de InnovaCorp y la propuesta de valor de Reliant hacia las secciones informativas About Us, How does it work?, FAQs y Contact. Esta estructura permite que los usuarios conozcan la solución, comprendan su funcionamiento y encuentren información adicional de manera ordenada.
En la Web Application, la información se organiza en módulos correspondientes a las principales funciones de gestión y monitoreo: Usuarios, Equipos, Componentes, Señales, Alertas, Reportes e Inventario. Cada módulo agrupa los registros y las operaciones relacionadas con su finalidad, facilitando la consulta y administración de la información.
Asimismo, las vistas de gestión presentan los elementos de acuerdo con su importancia y función, priorizando los datos relevantes y las acciones disponibles. En los procesos de registro y actualización, la información se organiza mediante campos y acciones claramente identificados, permitiendo ingresar datos, validar la información y confirmar las operaciones correspondientes. Esta estructura busca mantener una presentación ordenada y facilitar el seguimiento de las actividades realizadas en la plataforma.

### 4.2.2. Labeling System
El sistema de etiquetado de Reliant establece denominaciones claras y consistentes para identificar las secciones, los módulos y las acciones disponibles en la plataforma. Los nombres utilizados deben permitir que los usuarios comprendan la finalidad de cada elemento antes de interactuar con él.
En la Landing Page, las etiquetas principales incluyen Home, About Us, How does it work?, FAQs y Contact. Estas denominaciones permiten distinguir las secciones informativas y facilitan el acceso a la información relacionada con la propuesta de valor y el funcionamiento de Reliant. Asimismo, las opciones Login, Sign Up y Empezar ya permiten identificar los accesos relacionados con la interacción inicial con la plataforma.
En la Web Application, las etiquetas corresponden a los módulos Usuarios, Equipos, Componentes, Señales, Alertas, Reportes e Inventario. Cada denominación identifica el tipo de información que puede consultarse o administrarse en la sección correspondiente.
Las acciones disponibles utilizan etiquetas orientadas a las tareas, como Registrar, Guardar, Editar, Consultar, Filtrar y Generar reporte, según las funcionalidades definidas para cada módulo. La utilización consistente de estas denominaciones permite reducir ambigüedades, facilitar la comprensión de las opciones y mantener una experiencia de navegación uniforme.

### 4.2.3. SEO Tags and Meta Tags
Las etiquetas SEO y los metadatos de Reliant permiten describir el contenido de las páginas web e identificar su propósito mediante información incorporada en el código HTML. Estos elementos contribuyen a comunicar la identidad de InnovaCorp, la finalidad de Reliant y su relación con la gestión y el monitoreo de procesos industriales. Para ello, se definen los atributos correspondientes a la codificación, la visualización en dispositivos, el título, la descripción, las palabras clave y la autoría de cada interfaz.
Las etiquetas propuestas para la Landing Page y la Web Application se presentan en los siguientes cuadros.

| Módulo | Criterios de búsqueda | Funcionalidad |
|---|---|---|
| Usuarios | Nombre, código y estado | Permite localizar y consultar usuarios registrados. |
| Equipos | Nombre, código y categoría | Facilita encontrar equipos registrados en la plataforma. |
| Componentes | Nombre, código y estado | Permite identificar componentes y consultar sus datos. |
| Señales | Nombre, categoría y fecha | Facilita localizar señales registradas y consultar su información. |
| Alertas | Tipo, estado y fecha | Permite identificar alertas y revisar su situación actual. |
| Reportes | Nombre, categoría y fecha | Facilita localizar reportes generados en la plataforma. |
| Inventario | Nombre, código y categoría | Permite encontrar elementos registrados en el inventario. |

| Interfaz | Elemento de navegación | Destino o función |
|---|---|---|
| Landing Page | Home | Permite regresar a la sección de inicio. |
| Landing Page | About Us | Presenta información sobre InnovaCorp. |
| Landing Page | How does it work? | Explica el funcionamiento de Reliant. |
| Landing Page | FAQs | Presenta respuestas a preguntas frecuentes. |
| Landing Page | Contact | Facilita el acceso a la información de contacto. |
| Landing Page | Login | Permite acceder a la plataforma. |
| Landing Page | Sign Up | Dirige al registro de nuevos usuarios. |
| Landing Page | Empezar ya | Facilita el acceso al inicio de la experiencia del producto. |
| Web Application | Menú lateral | Permite acceder a los módulos Usuarios, Equipos, Componentes, Señales, Alertas, Reportes e Inventario. |
| Web Application | Barra superior | Agrupa elementos generales de navegación y acceso a la plataforma. |
| Web Application | Pie de página | Complementa la navegación con información institucional y enlaces adicionales. |

Los valores presentados constituyen una propuesta inicial que debe verificarse durante la implementación. El atributo Charset define la codificación de caracteres, mientras que Viewport permite adaptar la visualización a las dimensiones del dispositivo. El atributo Title establece el título de la página y Description proporciona una síntesis de su contenido. Por su parte, Keywords reúne términos relacionados con la solución y Author identifica al responsable del contenido.
El atributo CSS Link representa la referencia a la hoja de estilos utilizada en la interfaz y debe ajustarse a la ruta real del archivo dentro del proyecto. Estos metadatos se incorporan en el elemento head del documento HTML. En la Landing Page, se prioriza la presentación de la propuesta de valor de Reliant, mientras que en la Web Application se describen las principales funciones de gestión y monitoreo.

### 4.2.4. Searching Systems
El sistema de búsqueda de Reliant está orientado a facilitar la localización de información de acuerdo con las necesidades de cada interfaz.
En la Landing Page, no se considera necesaria una barra de búsqueda principal, debido a que el contenido se distribuye en secciones informativas accesibles mediante la navegación superior. Los usuarios pueden dirigirse a About Us, How does it work?, FAQs y Contact para encontrar información sobre el producto y su funcionamiento.
En la Web Application, la búsqueda adquiere mayor relevancia debido a la cantidad de registros relacionados con usuarios, equipos, componentes, señales, alertas, reportes e inventario. Por ello, se consideran campos de búsqueda y filtros que permitan localizar información específica según las características de cada módulo.
Los criterios de búsqueda pueden incluir nombres, códigos, categorías, estados y fechas, siempre que estos atributos correspondan a los registros gestionados. Los resultados deben presentarse de manera organizada para facilitar la identificación de los elementos y el acceso a sus detalles. Asimismo, los filtros deben contar con etiquetas comprensibles y permitir modificar o restablecer los criterios seleccionados, facilitando la consulta de información sin generar complejidad innecesaria.

### 4.2.5. Navigation Systems
El sistema de navegación de Reliant permite desplazarse entre las diferentes secciones de la Landing Page y los módulos de la Web Application mediante una estructura clara y consistente.
En la Landing Page, la barra de navegación se ubica en la parte superior e incluye los accesos Home, About Us, How does it work?, FAQs y Contact. Estos enlaces permiten acceder a las secciones informativas correspondientes. Además, las opciones Login, Sign Up y Empezar ya facilitan el acceso a los puntos de interacción definidos en los mockups. El pie de página complementa la navegación mediante información institucional y enlaces relacionados con el contenido del sitio.
En la Web Application, la navegación se organiza mediante una barra superior y un menú lateral que permite acceder a los módulos Usuarios, Equipos, Componentes, Señales, Alertas, Reportes e Inventario. Esta distribución facilita el acceso a las funcionalidades de gestión y monitoreo, manteniendo una estructura reconocible entre las diferentes vistas.
Asimismo, la navegación debe permitir que los usuarios identifiquen la sección en la que se encuentran y comprendan las acciones disponibles en cada módulo. En las pantallas de menor tamaño, los elementos de navegación deben reorganizarse para conservar su legibilidad y facilitar la interacción. De esta manera, Reliant busca ofrecer recorridos claros y consistentes, desde la consulta inicial de información hasta la gestión de los registros dentro de la plataforma.

## 4.3. Landing Page UI Design
El diseño de la interfaz de la Landing Page de Reliant representa visualmente la propuesta de valor de InnovaCorp y comunica las principales características de la solución orientada a la gestión y el monitoreo de procesos industriales. Su desarrollo considera los lineamientos visuales y la arquitectura de información definidos previamente, con el propósito de mantener una presentación coherente, facilitar la comprensión de los contenidos y permitir el acceso a las principales secciones del producto.
La propuesta contempla las interfaces para escritorio y dispositivos móviles, organizando la información en cuatro secciones principales: Inicio, Servicios, Planes y Quiénes somos. Esta estructura permite presentar la propuesta de valor, describir las funcionalidades de Reliant, comunicar las alternativas disponibles y dar a conocer la identidad de InnovaCorp mediante una distribución clara y consistente.

### 4.3.1. Landing Page Wireframe
Los wireframes de la Landing Page de Reliant permiten definir la estructura y distribución de los elementos que conforman la interfaz antes de establecer su diseño visual definitivo. Mediante estas representaciones se identifican la ubicación del logotipo, los elementos de navegación, los bloques de contenido, las imágenes y los botones de acción. Su elaboración permite revisar la organización de las secciones y establecer una base estructural para el desarrollo de los mockups.

**Desktop Web Browser**
Los wireframes para escritorio presentan una distribución horizontal que permite organizar los elementos de navegación en la parte superior y distribuir los contenidos en secciones diferenciadas. La estructura contempla las vistas de Inicio, Servicios, Planes y Quiénes somos, manteniendo una secuencia que facilita el recorrido por la información. Asimismo, se considera la ubicación de los elementos principales y del pie de página para conservar una organización uniforme a lo largo de la Landing Page.

<p align="center"><img src="assets/img/chapter-ii/needfinding/landing-wireframe1.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/landing-wireframe2.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/landing-wireframe3.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/landing-wireframe4.png"></p>

**Mobile Web Browser**
Los wireframes para dispositivos móviles adaptan la estructura de la Landing Page a las dimensiones reducidas de la pantalla, reorganizando los contenidos en una disposición vertical. La navegación se concentra en la parte superior, mientras que los bloques informativos, las imágenes y las acciones se distribuyen de manera secuencial. Esta organización permite conservar la relación entre las secciones de escritorio y móvil, priorizando la legibilidad y el acceso a los contenidos sin sobrecargar el espacio disponible.

<p align="center"><img src="assets/img/chapter-ii/needfinding/mobile-wireframe1.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/mobile-wireframe2.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/mobile-wireframe3.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/mobile-wireframe4.png"></p>

### 4.3.2. Landing Page Mock-up
Los mockups de la Landing Page de Reliant presentan la propuesta visual de las interfaces mediante la aplicación de las tipografías, los colores, las imágenes y los componentes definidos en las General Style Guidelines. Estas representaciones permiten evaluar la jerarquía visual, la distribución de los contenidos y la consistencia de los elementos de navegación antes de la implementación de la interfaz.

<p align="center"><img src="assets/img/chapter-ii/needfinding/landing-mockup1.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/landing-mockup2.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/landing-mockup3.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/landing-mockup4.png"></p>

**Mobile Web Browser**
Los mockups para dispositivos móviles mantienen la identidad visual de Reliant y adaptan la presentación de los contenidos a una estructura vertical. La parte superior incorpora el logotipo y un menú desplegable que permite acceder a las diferentes secciones. En la pantalla de Inicio se presenta el mensaje principal, una descripción breve de la propuesta de valor, un botón de acción y una imagen representativa del monitoreo industrial.
La sección Servicios distribuye las funcionalidades en bloques informativos y complementa la descripción con una imagen relacionada con los procesos industriales. En la sección Planes, las alternativas se presentan mediante tarjetas verticales que facilitan la consulta de sus características y precios. Finalmente, la pantalla Quiénes somos incorpora una imagen principal y tarjetas diferenciadas para presentar la misión, la visión y los valores de InnovaCorp. El pie de página conserva la información institucional y los enlaces complementarios, adaptándose al espacio disponible en dispositivos móviles.

<p align="center"><img src="assets/img/chapter-ii/needfinding/mobile-mockup1.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/mobile-mockup2.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/mobile-mockup3.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/mobile-mockup4.png"></p>

**Landing Page 3.0.0 (AV2).** En el Sprint 3 el Landing Page se rediseñó con la identidad visual definitiva de InnovaCorp (tipografía Poppins, paleta azul marino `#060C1F` y naranja `#BF6B0C`, logotipo y fotografía del taller HVOF) a partir de los mock-ups elaborados en Figma por Rivera Aguilar, Scarlet Josefina, conservando la internacionalización, las páginas legales y las secciones por segmento de la versión 2.0.0. Los call-to-action de cada segmento abren el registro de la Web Application con el tipo de organización correspondiente. Diseño en Figma: [https://www.figma.com/design/eJgrioPA9K4FTQD0pXAUI1/Mockup-Innovacor](https://www.figma.com/design/eJgrioPA9K4FTQD0pXAUI1/Mockup-Innovacor).

<p align="center"><img src="assets/img/4.chapter-iv/4.3.landing-page-ui-design/landing-2.1.0-desktop.png" alt="Landing Page 3.0.0 en Desktop Web Browser"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.3.landing-page-ui-design/landing-2.1.0-mobile.png" alt="Landing Page 3.0.0 en Mobile Web Browser" width="360"></p>

## 4.4. Web Applications UX/UI Design
El diseño UX/UI de la Web Application de Reliant, desarrollada por InnovaCorp, se basa en los resultados obtenidos durante el proceso de investigación de usuarios, los User Stories definidos en el Product Backlog y los lineamientos visuales establecidos previamente. Su propósito es representar la estructura de las interfaces y facilitar la comprensión de las funcionalidades relacionadas con la gestión y el monitoreo de procesos industriales.
La propuesta contempla la organización de las pantallas, los componentes de interacción y los recorridos que permiten acceder a las diferentes funcionalidades de la plataforma. Para ello, se utilizan wireframes, wireflow diagrams, mockups y user flow diagrams, que permiten analizar la distribución de los elementos y la secuencia de las acciones. Estos recursos consideran los módulos de Usuarios, Equipos, Componentes, Señales, Alertas, Reportes e Inventario, manteniendo una estructura visual coherente con la identidad de Reliant.

### 4.4.1. Web Applications Wireframes
Los wireframes de la Web Application de Reliant presentan la estructura preliminar de las pantallas de la plataforma antes de incorporar los estilos visuales definitivos. Estas representaciones permiten identificar la ubicación de los elementos de navegación, los formularios, los botones, las tablas y las áreas de contenido, facilitando la revisión de la organización de las interfaces.
Para facilitar su análisis, las pantallas se presentan en el orden establecido en el diseño original y se agrupan de acuerdo con su secuencia. Esta organización permite observar la evolución de la estructura desde las pantallas iniciales hasta las vistas relacionadas con la gestión de información y las operaciones de la plataforma.

**Desktop Web Browser**

**Pantallas iniciales y acceso a la plataforma**
Las primeras pantallas permiten examinar la distribución de los elementos de acceso y los componentes iniciales de la interfaz. En esta etapa se considera la ubicación de los campos de entrada, las etiquetas y los botones, procurando que los elementos necesarios para interactuar con la plataforma sean reconocibles y mantengan una disposición ordenada.

<p align="center"><img src="assets/img/chapter-ii/needfinding/wireframe1.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/wireframe2.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/wireframe3.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/wireframe4.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/wireframe5.png"></p>

**Pantallas de consulta y gestión de información**
Las siguientes pantallas permiten observar la distribución de los contenidos y los componentes destinados a la consulta y gestión de información. La organización de los campos, las áreas de contenido y los controles busca facilitar la identificación de los datos y las acciones disponibles en cada vista.

<p align="center"><img src="assets/img/chapter-ii/needfinding/wireframe6.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/wireframe7.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/wireframe8.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/wireframe9.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/wireframe10.png"></p>

**Pantallas de registro y operaciones**
En este grupo se presentan las estructuras correspondientes a las pantallas siguientes del diseño. Los wireframes permiten revisar la ubicación de los campos, las etiquetas y los botones asociados con las operaciones, manteniendo una distribución uniforme entre los diferentes elementos de la interfaz.

<p align="center"><img src="assets/img/chapter-ii/needfinding/wireframe11.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/wireframe12.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/wireframe13.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/wireframe14.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/wireframe15.png"></p>

**Pantallas complementarias de la plataforma**
Las últimas pantallas completan la representación estructural de la Web Application. Su revisión permite observar la disposición de los componentes restantes y comprobar la consistencia de la estructura visual a lo largo de las distintas vistas de Reliant.

<p align="center"><img src="assets/img/chapter-ii/needfinding/wireframe16.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/wireframe17.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/wireframe18.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/wireframe19.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/wireframe20.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/wireframe21.png"></p>

### 4.4.2. Web Applications Wireflow Diagrams
Los wireflow diagrams de Reliant representan la conexión entre las pantallas de la Web Application y las transiciones que permiten al usuario desplazarse entre ellas. Estos diagramas combinan la estructura de los wireframes con las conexiones que indican la secuencia de navegación, facilitando la comprensión de cómo se relacionan las diferentes interfaces durante la interacción con la plataforma.
La representación se basa en los wireframes definidos para Reliant y conserva la distribución de las pantallas y las conexiones establecidas en el diseño original. Para facilitar su lectura, se presenta primero el diagrama completo y, posteriormente, sus ampliaciones, que permiten examinar con mayor detalle las relaciones entre las interfaces.

**Diagrama general del recorrido**
La siguiente imagen presenta el wireflow completo de Reliant, mostrando la distribución de las pantallas y las conexiones entre ellas. Esta vista permite comprender la estructura general de los recorridos de navegación definidos para la Web Application.

<p align="center"><img src="assets/img/chapter-ii/needfinding/wireflow.png"></p>

**Detalle 1: Pantallas iniciales y acceso**
Este primer detalle permite observar las pantallas iniciales del recorrido y las conexiones establecidas entre las interfaces correspondientes. Su propósito es facilitar la revisión de la secuencia de navegación representada en esta parte del diagrama.

<p align="center"><img src="assets/img/chapter-ii/needfinding/wireflow1.png"></p>

**Detalle 2: Transiciones entre interfaces**
Este segundo detalle amplía otra sección del wireflow para facilitar la identificación de las pantallas conectadas y la dirección de las transiciones. Permite examinar cómo continúa el recorrido representado en el diseño original.

<p align="center"><img src="assets/img/chapter-ii/needfinding/wireflow2.png"></p>

**Detalle 3: Continuidad de la navegación**
El tercer detalle permite revisar las conexiones entre las pantallas que forman parte de la siguiente sección del recorrido. Esta ampliación facilita la lectura de las relaciones entre las interfaces sin perder de vista la secuencia establecida en el diagrama general.

<p align="center"><img src="assets/img/chapter-ii/needfinding/wireflow3.png"></p>

**Detalle 4: Conexiones entre pantallas**
El cuarto detalle muestra otra parte de las conexiones definidas en el wireflow. Su revisión permite identificar la continuidad de los recorridos y la relación entre las diferentes estructuras de interfaz representadas.

<p align="center"><img src="assets/img/chapter-ii/needfinding/wireflow4.png"></p>

**Detalle 5: Pantallas finales del recorrido**
El último detalle complementa la visualización del diagrama y permite examinar la parte final de las conexiones representadas. En conjunto con las ampliaciones anteriores, facilita la revisión integral de la navegación planteada para Reliant.

<p align="center"><img src="assets/img/chapter-ii/needfinding/wireflow5.png"></p>

### 4.4.3. Web Applications Mock-ups

Los mock-ups de la Web Application se elaboraron en Figma y se actualizaron en el Sprint 3 con la identidad visual de InnovaCorp aplicada en la versión 2.0.0: [https://www.figma.com/design/eJgrioPA9K4FTQD0pXAUI1/Mockup-Innovacor](https://www.figma.com/design/eJgrioPA9K4FTQD0pXAUI1/Mockup-Innovacor).
Los mockups de la Web Application de Reliant presentan las pantallas con los estilos visuales aplicados, incorporando la paleta cromática, las tipografías, los botones, los formularios y los demás componentes definidos en las General Style Guidelines. Estas representaciones permiten evaluar la jerarquía visual, la distribución de los contenidos y la consistencia de las interfaces antes de su implementación.
Las pantallas se presentan en el mismo orden que los wireframes para facilitar la comparación entre la estructura preliminar y la propuesta visual. Esta correspondencia permite observar cómo se aplican los lineamientos de diseño a las diferentes vistas de la plataforma.

**Desktop Web Browser**

**Pantallas iniciales y acceso a la plataforma**
Las primeras pantallas permiten examinar la distribución de los elementos de acceso y los componentes iniciales de la interfaz. En esta etapa se considera la ubicación de los campos de entrada, las etiquetas y los botones, procurando que los elementos necesarios para interactuar con la plataforma sean reconocibles y mantengan una disposición ordenada.

<p align="center"><img src="assets/img/chapter-ii/needfinding/mockup1.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/mockup2.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/mockup3.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/mockup4.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/mockup5.png"></p>

**Pantallas de consulta y gestión de información**
Estas pantallas permiten observar la organización de la información y los componentes destinados a facilitar la consulta y gestión de los datos dentro de la plataforma.

<p align="center"><img src="assets/img/chapter-ii/needfinding/mockup6.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/mockup7.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/mockup8.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/mockup9.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/mockup10.png"></p>

**Pantallas de registro y operaciones**
Estas pantallas muestran la disposición de los formularios y componentes utilizados para registrar información y realizar operaciones dentro de la plataforma. La distribución de los elementos busca facilitar la identificación de las acciones disponibles y mantener una estructura visual coherente.

<p align="center"><img src="assets/img/chapter-ii/needfinding/mockup11.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/mockup12.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/mockup13.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/mockup14.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/mockup15.png"></p>

**Pantallas complementarias de la plataforma**
Las últimas pantallas muestran la continuidad de los criterios visuales en las vistas restantes de Reliant. La aplicación uniforme de los colores, la tipografía y los componentes permite mantener una identidad visual consistente en las distintas interfaces de gestión y consulta.

<p align="center"><img src="assets/img/chapter-ii/needfinding/mockup16.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/mockup17.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/mockup18.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/mockup19.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/mockup20.png"></p>

<p align="center"><img src="assets/img/chapter-ii/needfinding/mockup21.png"></p>

### 4.4.4. Web Applications User Flow Diagrams
Los User Flow Diagrams de Reliant representan los recorridos que sigue el usuario para interactuar con las funcionalidades de la Web Application. Los diagramas se han organizado por procesos para facilitar la comprensión de las relaciones entre las pantallas y las acciones involucradas en cada recorrido. Para su elaboración, se consideran los mockups de la plataforma, manteniendo correspondencia con los módulos y las operaciones representadas en el diseño UX/UI.

**Acceso a la plataforma y navegación inicial**
Este recorrido presenta las pantallas relacionadas con el acceso a la plataforma, la navegación inicial y la suscripción, de acuerdo con la secuencia representada en los diseños.

<p align="center"><img src="assets/img/chapter-ii/needfinding/userflow1.png"></p>

**Gestión y configuración de equipos HVOF**
Este diagrama representa el recorrido relacionado con los equipos HVOF y las pantallas destinadas a su configuración y gestión.

<p align="center"><img src="assets/img/chapter-ii/needfinding/userflow2.png"></p>

**Gestión de componentes y órdenes PCR**
Este recorrido muestra las relaciones entre las pantallas vinculadas con la gestión de componentes y las órdenes PCR, siguiendo la organización establecida en los mockups.

<p align="center"><img src="assets/img/chapter-ii/needfinding/userflow3.png"></p>

**Sesiones, monitoreo, fallas y alertas**
Este diagrama presenta el recorrido asociado con las sesiones, el monitoreo y la consulta de información relacionada con fallas y alertas.

<p align="center"><img src="assets/img/chapter-ii/needfinding/userflow4.png"></p>

**Reportes y cierre de procesos**
Este último recorrido representa las pantallas relacionadas con los reportes y las etapas finales contempladas en el flujo de la plataforma.

<p align="center"><img src="assets/img/chapter-ii/needfinding/userflow5.png"></p>

### 4.5. Web Applications Prototyping
Para desarrollar los prototipos de la interfaz de usuario de Reliant para Desktop y Mobile Web Browser, se consideraron criterios de interacción orientados a facilitar la navegación, organizar la información y permitir que los usuarios realicen sus tareas de manera clara y eficiente. Las decisiones de diseño se relacionan con la arquitectura de información y el sistema de navegación definidos previamente, considerando los siguientes principios:

1. Simplicidad y usabilidad: Se busca que la navegación sea clara y consistente, facilitando el acceso a las principales funcionalidades de Reliant, como la gestión de usuarios, equipos HVOF, componentes recuperados, órdenes de trabajo, sesiones de recubrimiento, monitoreo de parámetros, diagnóstico de fallas y consulta de reportes.
2. Diseño adaptable: La propuesta considera la visualización de la interfaz en diferentes tamaños de pantalla, tanto en Desktop como en Mobile Web Browser, procurando mantener la legibilidad de la información y facilitar la interacción según el dispositivo utilizado.
3. Enfoque en la información clave: Las interfaces priorizan los datos relevantes para las tareas de los usuarios, como el estado de los componentes, los parámetros de operación, el historial de sesiones y las alertas, facilitando el seguimiento de los procesos de recuperación.
4. Navegación e interacción coherentes: Las conexiones entre las pantallas se definieron tomando como referencia los User Flow Diagrams y el sistema de navegación de Reliant, permitiendo representar los recorridos principales entre las funcionalidades de la aplicación.

A continuación, se presenta una captura del prototipo interactivo de Reliant en modo de presentación de Figma, correspondiente a la interfaz de gestión de usuarios de la organización.

<p align="center"><img src="assets/img/chapter-ii/needfinding/prototipo-relient.png"></p>

**Enlace al prototipo interactivo:**

[Visualizar el prototipo de Reliant en Figma](https://www.figma.com/proto/eJgrioPA9K4FTQD0pXAUI1/Mockup-Innovacor?node-id=205-460&t=SXgGHtrz1Kx1MBpN-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=205%3A301&show-proto-sidebar=1)

**Video de demostración del prototipo interactivo:**

[Ver el video de demostración de Reliant](https://drive.google.com/file/d/1zf1c5jWL4qMQMxFodapUbAed3S3XQiYO/view?usp=sharing)






























## 4.6. Domain-Driven Software Architecture.
### 4.6.1. Design-Level Event Storming.

El Design-Level Event Storming parte del tablero ordenado del Big Picture Event Storming (sección 2.4), tal como se acordó en su cierre: sobre cada grupo de eventos se identifican los Commands que los provocan, el Aggregate que decide, las Policies que reaccionan a otros eventos y los Read Models que consumen los usuarios. El resultado define los bounded contexts que se modelan en las secciones 4.6.2 a 4.8.

#### 4.6.1.1. Candidate Context Discovery.

Para descubrir los bounded contexts candidatos el equipo aplicó la técnica *look-for-pivotal-events* sobre el tablero del Big Picture. Los eventos pivote marcan un cambio de responsabilidad en el negocio: *OrganizationRegistered* separa la configuración de la organización de su operación; *SubscriptionActivated* separa la facturación del uso de la plataforma; *HvofSystemRegistered* y *RecipeApproved* cierran la configuración del equipamiento; *RecuperationCreated* abre la trazabilidad de la pieza; *SpraySessionStarted* y *SpraySessionCompleted* delimitan el monitoreo del proceso; *FaultCaseOpened* inicia el diagnóstico; *OutOfRangeAlertRaised* inicia la notificación; y *QualityCertificateIssued* y *PcrComplianceReportGenerated* producen la evidencia y los reportes. Los eventos agrupados entre pivotes, junto con el lenguaje que usa cada actor, dieron lugar a ocho bounded contexts y un Shared Kernel transversal:

| Bounded Context | Responsabilidad | Eventos pivote | Épicas |
|---|---|---|---|
| IAM | Organizaciones, usuarios, roles y preferencias | OrganizationRegistered, UserAuthenticated | E01 |
| Billing | Planes y suscripciones | PlanSelected, SubscriptionActivated | E02 |
| Equipment | Sistemas HVOF, controladores, tags y recetas | HvofSystemRegistered, RecipeApproved | E03 |
| Traceability | Clientes, componentes, órdenes de recuperación y PCR | RecuperationCreated, RecuperationClosed, ServiceLifeRecorded | E04, E09 |
| Process Monitoring | Sesiones de rociado, lecturas y bandas | SpraySessionStarted, ParameterOutOfRangeDetected, SpraySessionCompleted | E05 |
| Fault Diagnosis | Casos de falla, reglas y patrones | FaultCaseOpened, RootCauseConfirmed | E06 |
| Notifications | Alertas, preferencias y newsletter | OutOfRangeAlertRaised, AlertDelivered | E07, E11 |
| Reporting | Certificados, plantillas y reportes | QualityCertificateIssued, PcrComplianceReportGenerated | E08, E09 |

#### 4.6.1.2. Domain Message Flows Modeling.

El flujo principal del dominio es la recuperación de un componente desde su recepción hasta la evidencia de calidad. El siguiente diagrama muestra los mensajes que intercambian los bounded contexts en ese escenario: los comandos llegan desde los usuarios o el cliente de telemetría, y los bounded contexts se comunican mediante eventos de integración y consultas a través de sus Context Facades.

```mermaid
sequenceDiagram
    autonumber
    actor Op as Operador HVOF
    participant TR as Traceability
    participant PM as Process Monitoring
    participant EQ as Equipment
    participant FD as Fault Diagnosis
    participant NT as Notifications
    participant RP as Reporting
    actor QE as Ingeniera de calidad
    Op->>TR: RegisterComponent / CreateRecuperation
    Op->>PM: StartSpraySession(sistema, orden, receta)
    PM->>EQ: recipeAppliesTo / fetchRecipeLimits
    PM->>TR: fetchComponentSpec(orden)
    Note over PM: IngestTelemetry desde el cliente del PLC
    PM-->>NT: ParameterOutOfRangeDetected
    NT-->>Op: OutOfRangeAlertRaised
    PM-->>FD: FaultFlagActivated
    FD->>EQ: fetchSubsystemAndPart
    FD-->>NT: FaultCaseOpened
    Op->>PM: CompleteSpraySession
    PM-->>TR: SpraySessionCompleted
    QE->>TR: CloseRecuperation
    QE->>RP: IssueQualityCertificate
    RP->>TR: fetchLinkedSessionIds
    RP->>PM: fetchOutOfRangeSummary
    RP-->>QE: QualityCertificateIssued
```

#### 4.6.1.3. Bounded Context Canvases.

Cada canvas resume, por bounded context, los comandos que recibe, el Aggregate que los procesa, los eventos que emite, las Policies que reaccionan a eventos de otros contextos y los Read Models que alimenta. La leyenda de colores sigue la del Big Picture Event Storming:

| Elemento | Color |
|---|---|
| Actor | Amarillo claro |
| Command | Azul |
| Aggregate | Amarillo |
| Domain Event | Naranja |
| Policy | Lila |
| Read Model | Verde |
| Sistema externo u otro bounded context | Rosado |

**IAM**: Identidad, registro de organizaciones, autenticación, roles y preferencias de unidades.

```mermaid
flowchart LR
    classDef actor fill:#FFF9C4,stroke:#F9A825,color:#000
    classDef command fill:#90CAF9,stroke:#1565C0,color:#000
    classDef aggregate fill:#FFF176,stroke:#F9A825,color:#000
    classDef evento fill:#FFA726,stroke:#E65100,color:#000
    classDef policy fill:#CE93D8,stroke:#6A1B9A,color:#000
    classDef readmodel fill:#A5D6A7,stroke:#2E7D32,color:#000
    classDef external fill:#F48FB1,stroke:#AD1457,color:#000
    A1(["Administrador de organización"]):::actor --> C1["SignUp"]:::command --> G1["Organization / User"]:::aggregate --> E1["OrganizationRegistered"]:::evento
    A2(["Usuario registrado"]):::actor --> C2["SignIn"]:::command --> G1 --> E2["UserAuthenticated"]:::evento
    A1 --> C3["AssignRole"]:::command --> G1 --> E3["RoleAssigned"]:::evento
    A2 --> C4["UpdateUnitPreference"]:::command --> G2["UserPreference"]:::aggregate --> E4["UnitPreferenceUpdated"]:::evento
    E1 --> P1{{"Cuando se registra una organización, vincular los clientes con el mismo RUC"}}:::policy
    E2 --> R1[/"Sesión y roles del usuario"/]:::readmodel
```

**Billing**: Planes Operator y Asset Owner, selección de plan y vigencia de la suscripción.

```mermaid
flowchart LR
    classDef actor fill:#FFF9C4,stroke:#F9A825,color:#000
    classDef command fill:#90CAF9,stroke:#1565C0,color:#000
    classDef aggregate fill:#FFF176,stroke:#F9A825,color:#000
    classDef evento fill:#FFA726,stroke:#E65100,color:#000
    classDef policy fill:#CE93D8,stroke:#6A1B9A,color:#000
    classDef readmodel fill:#A5D6A7,stroke:#2E7D32,color:#000
    classDef external fill:#F48FB1,stroke:#AD1457,color:#000
    A1(["Administrador de organización"]):::actor --> C1["SelectPlan"]:::command --> G1["Subscription"]:::aggregate --> E1["PlanSelected"]:::evento --> E2["SubscriptionActivated"]:::evento
    X1["Reloj del sistema"]:::external --> C2["ExpireSubscription"]:::command --> G1 --> E3["SubscriptionExpired"]:::evento
    E2 --> P1{{"Al registrar un sistema HVOF, verificar el cupo del plan Operator"}}:::policy
    G1 --> R1[/"Estado y vigencia de la suscripción"/]:::readmodel
```

**Equipment**: Sistemas HVOF, subsistemas, partes, controladores, catálogo de tags, recetas y parámetros derivados.

```mermaid
flowchart LR
    classDef actor fill:#FFF9C4,stroke:#F9A825,color:#000
    classDef command fill:#90CAF9,stroke:#1565C0,color:#000
    classDef aggregate fill:#FFF176,stroke:#F9A825,color:#000
    classDef evento fill:#FFA726,stroke:#E65100,color:#000
    classDef policy fill:#CE93D8,stroke:#6A1B9A,color:#000
    classDef readmodel fill:#A5D6A7,stroke:#2E7D32,color:#000
    classDef external fill:#F48FB1,stroke:#AD1457,color:#000
    A1(["Supervisor de mantenimiento de máquina"]):::actor --> C1["RegisterHvofSystem"]:::command --> G1["HVOFSystem"]:::aggregate --> E1["HvofSystemRegistered"]:::evento
    A1 --> C2["RegisterSubsystem / RegisterPart"]:::command --> G1 --> E2["HvofSubsystemRegistered / HvofPartRegistered"]:::evento
    A1 --> C3["ImportControllerTags"]:::command --> G2["ControllerTagCatalog"]:::aggregate --> E3["PlcTagFileImported"]:::evento --> P1{{"Proponer el mapeo de cada tag con las TagMappingRule"}}:::policy --> E4["TagMappingProposed"]:::evento
    A1 --> C4["ConfirmTagMapping"]:::command --> G1 --> E5["TagMappingConfirmed"]:::evento
    A2(["Ingeniera de calidad"]):::actor --> C5["CreateRecipe"]:::command --> G3["Recipe"]:::aggregate --> E6["RecipeDefined / RecipeApplicabilityDefined"]:::evento
    A2 --> C6["ApproveRecipe"]:::command --> G3 --> E7["RecipeApproved"]:::evento
    A2 --> C7["DefineDerivedParameter"]:::command --> G1 --> E8["DerivedParameterDefined"]:::evento
    G3 --> R1[/"Límites de la receta por parámetro"/]:::readmodel
```

**Traceability**: Clientes, componentes, órdenes de recuperación con OF y WO, PCR objetivo y retorno de campo.

```mermaid
flowchart LR
    classDef actor fill:#FFF9C4,stroke:#F9A825,color:#000
    classDef command fill:#90CAF9,stroke:#1565C0,color:#000
    classDef aggregate fill:#FFF176,stroke:#F9A825,color:#000
    classDef evento fill:#FFA726,stroke:#E65100,color:#000
    classDef policy fill:#CE93D8,stroke:#6A1B9A,color:#000
    classDef readmodel fill:#A5D6A7,stroke:#2E7D32,color:#000
    classDef external fill:#F48FB1,stroke:#AD1457,color:#000
    A1(["Supervisor de operación"]):::actor --> C1["RegisterCustomer"]:::command --> G1["Customer"]:::aggregate --> E1["CustomerRegistered"]:::evento
    A2(["Operador HVOF"]):::actor --> C2["RegisterComponent"]:::command --> G2["Component"]:::aggregate --> E2["ComponentReceived"]:::evento
    A1 --> C3["CreateRecuperation"]:::command --> G3["Recuperation"]:::aggregate --> E3["RecuperationCreated"]:::evento
    X1["SpraySessionCompleted (Process Monitoring)"]:::external --> P1{{"Vincular la sesión a la orden y marcar el componente en proceso"}}:::policy --> E4["ComponentMarkedInProcess"]:::evento
    A1 --> C4["CloseRecuperation"]:::command --> G3 --> E5["RecuperationClosed"]:::evento --> E6["ComponentDelivered"]:::evento
    A3(["Ingeniera de confiabilidad"]):::actor --> C5["RecordFieldReturn"]:::command --> G2 --> E7["ServiceLifeRecorded"]:::evento --> P2{{"Si las horas no alcanzan el PCR, detectar falla prematura"}}:::policy --> E8["PrematureFailureDetected"]:::evento
    G2 --> R1[/"Historial del componente"/]:::readmodel
```

**Process Monitoring**: Sesiones de rociado, ingesta de telemetría, pasadas, clasificación por banda y verificación de receta.

```mermaid
flowchart LR
    classDef actor fill:#FFF9C4,stroke:#F9A825,color:#000
    classDef command fill:#90CAF9,stroke:#1565C0,color:#000
    classDef aggregate fill:#FFF176,stroke:#F9A825,color:#000
    classDef evento fill:#FFA726,stroke:#E65100,color:#000
    classDef policy fill:#CE93D8,stroke:#6A1B9A,color:#000
    classDef readmodel fill:#A5D6A7,stroke:#2E7D32,color:#000
    classDef external fill:#F48FB1,stroke:#AD1457,color:#000
    A1(["Operador HVOF"]):::actor --> C1["StartSpraySession"]:::command --> G1["SpraySession"]:::aggregate --> E1["SpraySessionStarted"]:::evento --> P1{{"Verificar que la receta aplique al componente de la orden"}}:::policy
    P1 --> E2["RecipeVerified"]:::evento
    P1 --> E3["RecipeMismatchDetected"]:::evento
    X1["Cliente de telemetría del PLC"]:::external --> C2["IngestTelemetry"]:::command --> G1 --> E4["ProcessReadingRecorded"]:::evento --> P2{{"Clasificar cada lectura según las bandas de la receta"}}:::policy --> E5["ParameterOutOfRangeDetected"]:::evento
    G1 --> E6["SprayingStarted / SprayingStopped"]:::evento
    G1 --> E7["FaultFlagActivated"]:::evento
    X1 --> P3{{"Si no hay sesión abierta, abrir una sesión no asignada"}}:::policy --> E8["UnassignedSessionOpened"]:::evento
    A1 --> C3["CompleteSpraySession / AbortSpraySession"]:::command --> G1 --> E9["SpraySessionCompleted / SpraySessionAborted"]:::evento
    G1 --> R1[/"Lecturas en vivo por banda"/]:::readmodel
```

**Fault Diagnosis**: Casos de falla, reglas causa-efecto, causa raíz y patrones recurrentes.

```mermaid
flowchart LR
    classDef actor fill:#FFF9C4,stroke:#F9A825,color:#000
    classDef command fill:#90CAF9,stroke:#1565C0,color:#000
    classDef aggregate fill:#FFF176,stroke:#F9A825,color:#000
    classDef evento fill:#FFA726,stroke:#E65100,color:#000
    classDef policy fill:#CE93D8,stroke:#6A1B9A,color:#000
    classDef readmodel fill:#A5D6A7,stroke:#2E7D32,color:#000
    classDef external fill:#F48FB1,stroke:#AD1457,color:#000
    X1["FaultFlagActivated (Process Monitoring)"]:::external --> P1{{"Abrir un caso de falla por cada indicador activado"}}:::policy --> C1["OpenFaultCase"]:::command --> G1["FaultCase"]:::aggregate --> E1["FaultCaseOpened"]:::evento
    E1 --> P2{{"Aplicar el catálogo de reglas causa-efecto"}}:::policy --> G2["DiagnosticRule"]:::aggregate --> E2["ProbableCauseSuggested / SuspectPartIdentified"]:::evento
    A1(["Supervisor de mantenimiento de máquina"]):::actor --> C2["ConfirmRootCause"]:::command --> G1 --> E3["RootCauseConfirmed"]:::evento --> E4["FaultCaseClosed"]:::evento
    E3 --> P3{{"Si la misma parte acumula fallas del mismo tipo, detectar patrón"}}:::policy --> G3["FaultPattern"]:::aggregate --> E5["RecurringFaultPatternDetected"]:::evento
    A2(["Ingeniera de calidad"]):::actor --> C3["CreateDiagnosticRule"]:::command --> G2 --> E6["DiagnosticRuleCreated"]:::evento
    G1 --> R1[/"Casos de falla por sistema, subsistema y parte"/]:::readmodel
```

**Notifications**: Alertas en la plataforma y por correo, preferencias de notificación y newsletter.

```mermaid
flowchart LR
    classDef actor fill:#FFF9C4,stroke:#F9A825,color:#000
    classDef command fill:#90CAF9,stroke:#1565C0,color:#000
    classDef aggregate fill:#FFF176,stroke:#F9A825,color:#000
    classDef evento fill:#FFA726,stroke:#E65100,color:#000
    classDef policy fill:#CE93D8,stroke:#6A1B9A,color:#000
    classDef readmodel fill:#A5D6A7,stroke:#2E7D32,color:#000
    classDef external fill:#F48FB1,stroke:#AD1457,color:#000
    X1["ParameterOutOfRangeDetected / RecipeMismatchDetected / UnassignedSessionOpened"]:::external --> P1{{"Alertar al operador según la severidad de la banda"}}:::policy --> C1["RaiseAlert"]:::command --> G1["Alert"]:::aggregate --> E1["OutOfRangeAlertRaised"]:::evento
    X2["FaultCaseOpened / RecurringFaultPatternDetected / PrematureFailureDetected"]:::external --> P2{{"Alertar al supervisor de mantenimiento y a calidad"}}:::policy --> C1
    G1 --> E2["CriticalFaultAlertRaised"]:::evento --> P3{{"Si la preferencia incluye correo, entregar por Mailchimp"}}:::policy --> X3["Mailchimp"]:::external --> E3["AlertDelivered"]:::evento
    A1(["Usuario de la plataforma"]):::actor --> C2["AcknowledgeAlert"]:::command --> G1 --> E4["AlertAcknowledged"]:::evento
    A1 --> C3["UpdateNotificationPreference"]:::command --> G2["NotificationPreference"]:::aggregate --> E5["NotificationPreferenceUpdated"]:::evento
    A2(["Visitante"]):::actor --> C4["SubscribeToNewsletter"]:::command --> G3["NewsletterSubscription"]:::aggregate --> E6["VisitorSubscribedToNewsletter"]:::evento
```

**Reporting**: Certificados de calidad, reportes de sesión, plantillas de reporte y cumplimiento de PCR.

```mermaid
flowchart LR
    classDef actor fill:#FFF9C4,stroke:#F9A825,color:#000
    classDef command fill:#90CAF9,stroke:#1565C0,color:#000
    classDef aggregate fill:#FFF176,stroke:#F9A825,color:#000
    classDef evento fill:#FFA726,stroke:#E65100,color:#000
    classDef policy fill:#CE93D8,stroke:#6A1B9A,color:#000
    classDef readmodel fill:#A5D6A7,stroke:#2E7D32,color:#000
    classDef external fill:#F48FB1,stroke:#AD1457,color:#000
    X1["RecuperationClosed (Traceability)"]:::external --> P1{{"Habilitar la emisión del certificado de la orden"}}:::policy
    A1(["Ingeniera de calidad"]):::actor --> C1["IssueQualityCertificate"]:::command --> G1["QualityCertificate"]:::aggregate --> E1["QualityCertificateIssued"]:::evento
    P1 --> C1
    A1 --> C2["CreateReportTemplate / ShareReportTemplate"]:::command --> G2["ReportTemplate"]:::aggregate --> E2["ReportTemplateCreated / ReportTemplateShared"]:::evento
    A2(["Supervisor de operación"]):::actor --> C3["GenerateReport"]:::command --> G3["GeneratedReport"]:::aggregate --> E3["ReportGeneratedFromTemplate / SessionReportGenerated"]:::evento
    A3(["Ingeniera de confiabilidad"]):::actor --> C4["GeneratePcrComplianceReport"]:::command --> G4["PcrComplianceReport"]:::aggregate --> E4["PcrComplianceReportGenerated"]:::evento
    G4 --> R1[/"Cumplimiento de PCR por proveedor, modelo y tipo"/]:::readmodel
```

### 4.6.2. Software Architecture Context Diagram.

<p align="center"><img src="assets/img/4.chapter-iv/4.6.domain-driven-software-architecture/4.6.2.software-architecture-context-diagram/Context-Reliant___Context_Diagram.png"></p>

### 4.6.3. Software Architecture Container Diagrams.

<p align="center"><img src="assets/img/4.chapter-iv/4.6.domain-driven-software-architecture/4.6.3.software-architecture-container-diagrams/Containers-Reliant___Container_Diagram.png"></p>

### 4.6.4. Software Architecture Components Diagrams.

Los diagramas de componentes descomponen los contenedores de la sección 4.6.3 en sus componentes principales. Los bounded contexts se presentan del núcleo del negocio hacia los de soporte: Equipment, Process Monitoring, Fault Diagnosis, Traceability, Reporting y Notifications primero, y los genéricos Billing e IAM al final; el mismo orden se mantiene en los diagramas de clases (4.7.1) y de base de datos (4.8.1). El primero muestra la Single Page Application tal como se implementó en el Sprint 2, organizada por bounded context; los siguientes muestran el diseño de la Web Application y de los Web Services para los ocho bounded contexts del dominio.

#### Single Page Application (Sprint 2)

La Single Page Application organiza su código en cinco bounded contexts y un contexto Shared. Cada bounded context extiende las clases base de Shared para sus entidades, assemblers, endpoints y formularios; IAM protege las rutas de los demás contextos con sus guards, agrega el token de sesión a todas las peticiones con `iamInterceptor` y entrega la organización del usuario autenticado a los stores; y Process Monitoring consulta los sistemas HVOF y las recetas de Equipment y las órdenes de recuperación de Traceability para iniciar y evaluar cada sesión de rociado.

<p align="center"><img src="assets/img/4.chapter-iv/4.6.domain-driven-software-architecture/4.6.4.software-architecture-components-diagrams/reliant-c4-components-spa-bounded-contexts.png" alt="Component diagram of the Single Page Application"></p>

#### Frontend (Web Application)

<p align="center"><img src="assets/img/4.chapter-iv/4.6.domain-driven-software-architecture/4.6.4.software-architecture-components-diagrams/reliant-c4-components-web-application.png" alt="Web Application component diagram"></p>

**Equipment**

<p align="center"><img src="assets/img/4.chapter-iv/4.6.domain-driven-software-architecture/4.6.4.software-architecture-components-diagrams/reliant-c4-components-equipment-web-application.png" alt="Equipment web application component diagram"></p>

**Process Monitoring**

<p align="center"><img src="assets/img/4.chapter-iv/4.6.domain-driven-software-architecture/4.6.4.software-architecture-components-diagrams/reliant-c4-components-processmonitoring-web-application.png" alt="Process Monitoring web application component diagram"></p>

**Fault Diagnosis**

<p align="center"><img src="assets/img/4.chapter-iv/4.6.domain-driven-software-architecture/4.6.4.software-architecture-components-diagrams/reliant-c4-components-faultdiagnosis-web-application.png" alt="Fault Diagnosis web application component diagram"></p>

**Traceability**

<p align="center"><img src="assets/img/4.chapter-iv/4.6.domain-driven-software-architecture/4.6.4.software-architecture-components-diagrams/reliant-c4-components-traceability-web-application.png" alt="Traceability web application component diagram"></p>

**Reporting**

<p align="center"><img src="assets/img/4.chapter-iv/4.6.domain-driven-software-architecture/4.6.4.software-architecture-components-diagrams/reliant-c4-components-reporting-web-application.png" alt="Reporting web application component diagram"></p>

**Notifications**

<p align="center"><img src="assets/img/4.chapter-iv/4.6.domain-driven-software-architecture/4.6.4.software-architecture-components-diagrams/reliant-c4-components-notifications-web-application.png" alt="Notifications web application component diagram"></p>

**Billing**

<p align="center"><img src="assets/img/4.chapter-iv/4.6.domain-driven-software-architecture/4.6.4.software-architecture-components-diagrams/reliant-c4-components-billing-web-application.png" alt="Billing web application component diagram"></p>

**IAM**

<p align="center"><img src="assets/img/4.chapter-iv/4.6.domain-driven-software-architecture/4.6.4.software-architecture-components-diagrams/reliant-c4-components-iam-web-application.png" alt="IAM web application component diagram"></p>

#### Backend (Web Services)

<p align="center"><img src="assets/img/4.chapter-iv/4.6.domain-driven-software-architecture/4.6.4.software-architecture-components-diagrams/reliant-c4-components-web-services.png" alt="Web Services component diagram"></p>

**Equipment**

<p align="center"><img src="assets/img/4.chapter-iv/4.6.domain-driven-software-architecture/4.6.4.software-architecture-components-diagrams/reliant-c4-components-equipment-web-services.png" alt="Equipment web services component diagram"></p>

**Process Monitoring**

<p align="center"><img src="assets/img/4.chapter-iv/4.6.domain-driven-software-architecture/4.6.4.software-architecture-components-diagrams/reliant-c4-components-processmonitoring-web-services.png" alt="Process Monitoring web services component diagram"></p>

**Fault Diagnosis**

<p align="center"><img src="assets/img/4.chapter-iv/4.6.domain-driven-software-architecture/4.6.4.software-architecture-components-diagrams/reliant-c4-components-faultdiagnosis-web-services.png" alt="Fault Diagnosis web services component diagram"></p>

**Traceability**

<p align="center"><img src="assets/img/4.chapter-iv/4.6.domain-driven-software-architecture/4.6.4.software-architecture-components-diagrams/reliant-c4-components-traceability-web-services.png" alt="Traceability web services component diagram"></p>

**Reporting**

<p align="center"><img src="assets/img/4.chapter-iv/4.6.domain-driven-software-architecture/4.6.4.software-architecture-components-diagrams/reliant-c4-components-reporting-web-services.png" alt="Reporting web services component diagram"></p>

**Notifications**

<p align="center"><img src="assets/img/4.chapter-iv/4.6.domain-driven-software-architecture/4.6.4.software-architecture-components-diagrams/reliant-c4-components-notifications-web-services.png" alt="Notifications web services component diagram"></p>

**Billing**

<p align="center"><img src="assets/img/4.chapter-iv/4.6.domain-driven-software-architecture/4.6.4.software-architecture-components-diagrams/reliant-c4-components-billing-web-services.png" alt="Billing web services component diagram"></p>

**IAM**

<p align="center"><img src="assets/img/4.chapter-iv/4.6.domain-driven-software-architecture/4.6.4.software-architecture-components-diagrams/reliant-c4-components-iam-web-services.png" alt="IAM web services component diagram"></p>

## 4.7. Software Object-Oriented Design.
### 4.7.1. Class Diagrams.

El diagrama de clases traduce los agregados del Event Storming (4.6.1) al modelo de objetos que sustentará la implementación en el Capítulo V.
Debido a la complejidad del sistema, a la cantidad de Bounded Contexts definidos y a la cantidad de clases por capa de Domain-Driven Design, se muestra el diagrama de clases subdividido para una mejor visualización. La primera parte corresponde al Backend (Web Services en Spring Boot), con un diagrama por capa de cada bounded context; la segunda, al Frontend (Web Application en Angular), con un diagrama por bounded context que agrupa sus capas Domain, Application, Infrastructure y Presentation.

#### Backend (Web Services)

##### Equipment

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/equipment/Reliant_Equipment_Domain.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/equipment/Reliant_Equipment_Application.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/equipment/Reliant_Equipment_Interfaces.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/equipment/Reliant_Equipment_Infrastructure.png"></p>

##### ProcessMonitoring
<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/process-monitoring/Reliant_ProcessMonitoring_Domain.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/process-monitoring/Reliant_ProcessMonitoring_Application.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/process-monitoring/Reliant_ProcessMonitoring_Interfaces.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/process-monitoring/Reliant_ProcessMonitoring_Infrastructure.png"></p>

##### FaultDiagnosis
<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/fault-diagnosis/Reliant_FaultDiagnosis_Domain.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/fault-diagnosis/Reliant_FaultDiagnosis_Application.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/fault-diagnosis/Reliant_FaultDiagnosis_Interfaces.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/fault-diagnosis/Reliant_FaultDiagnosis_Infrastructure.png"></p>

##### Traceability
<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/traceability/Reliant_Traceability_Domain.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/traceability/Reliant_Traceability_Application.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/traceability/Reliant_Traceability_Interfaces.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/traceability/Reliant_Traceability_Infrastructure.png"></p>

##### Reporting

En el bounded context Reporting, el tipo de gráfico de cada elemento de una plantilla se modela con el atributo `viewType` del Value Object `ReportWidget`, cuyo enum `ViewTypeEnum` incluye los gráficos de línea (`LINE_CHART`), de barras (`BAR_CHART`) y de indicador (`GAUGE`), además de las vistas tabulares y de resumen (`TABLE`, `KPI_CARD`, `MIN_MAX_AVG`, `BAND_TIMELINE`).

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/reporting/Reliant_Reporting_Domain.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/reporting/Reliant_Reporting_Application.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/reporting/Reliant_Reporting_Interfaces.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/reporting/Reliant_Reporting_Infrastructure.png"></p>

##### Notifications
<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/notifications/Reliant_Notifications_Domain.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/notifications/Reliant_Notifications_Application.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/notifications/Reliant_Notifications_Interfaces.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/notifications/Reliant_Notifications_Infrastructure.png"></p>

##### Billing
<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/billing/Reliant_Billing_Domain.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/billing/Reliant_Billing_Application.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/billing/Reliant_Billing_Interfaces.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/billing/Reliant_Billing_Infrastructure.png"></p>

##### IAM
<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/iam/Reliant_IAM_Domain.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/iam/Reliant_IAM_Application.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/iam/Reliant_IAM_Interfaces.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/iam/Reliant_IAM_Infrastructure.png"></p>

##### Shared
<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/shared-kernel/Reliant_SharedKernel_Domain.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/shared-kernel/Reliant_SharedKernel_Application.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/shared-kernel/Reliant_SharedKernel_Interfaces.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/shared-kernel/Reliant_SharedKernel_Infrastructure.png"></p>

#### Frontend (Web Application)

Los diagramas siguientes se generaron a partir del código de `reliant-webapp` (versión 2.0.0). Cada bounded context sigue la misma organización: en Domain, las entidades y tipos del modelo; en Application, los stores basados en signals y los servicios de aplicación; en Infrastructure, los endpoints que extienden `BaseApiEndpoint` y los assemblers que extienden `BaseAssembler`; y en Presentation, los componentes standalone de las vistas. Las clases del paquete Shared se referencian como externas en cada diagrama.

##### Equipment

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/frontend/Reliant_Frontend_Equipment.png" alt="Reliant - Frontend Equipment Class Diagram"></p>

##### Process Monitoring

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/frontend/Reliant_Frontend_ProcessMonitoring.png" alt="Reliant - Frontend Process Monitoring Class Diagram"></p>

##### Fault Diagnosis

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/frontend/Reliant_Frontend_FaultDiagnosis.png" alt="Reliant - Frontend Fault Diagnosis Class Diagram"></p>

##### Traceability

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/frontend/Reliant_Frontend_Traceability.png" alt="Reliant - Frontend Traceability Class Diagram"></p>

##### Reporting

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/frontend/Reliant_Frontend_Reporting.png" alt="Reliant - Frontend Reporting Class Diagram"></p>

##### Billing

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/frontend/Reliant_Frontend_Billing.png" alt="Reliant - Frontend Billing Class Diagram"></p>

##### IAM

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/frontend/Reliant_Frontend_IAM.png" alt="Reliant - Frontend IAM Class Diagram"></p>

##### Shared

<p align="center"><img src="assets/img/4.chapter-iv/4.7.software-object-oriented-design/4.7.1.class-diagrams/frontend/Reliant_Frontend_Shared.png" alt="Reliant - Frontend Shared Class Diagram"></p>

## 4.8. Database Design.
### 4.8.1. Database Diagrams.

El modelo relacional se despliega sobre MySQL 8.0 (Azure Database for MySQL Flexible Server en producción) y refleja de forma directa el diagrama de clases de 4.7.1, con tablas puente derivadas de las relaciones muchos-a-muchos implícitas en el dominio.


<p align="center"><img src="assets/img/4.chapter-iv/4.8.database-design/4.8.1.database-diagrams/Reliant_Equipment_Database.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.8.database-design/4.8.1.database-diagrams/Reliant_ProcessMonitoring_Database.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.8.database-design/4.8.1.database-diagrams/Reliant_FaultDiagnosis_Database.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.8.database-design/4.8.1.database-diagrams/Reliant_Reporting_Database.png"></p>

En la tabla `report_widgets`, la columna `view_type` almacena el tipo de gráfico de cada elemento de la plantilla (`LINE_CHART`, `BAR_CHART`, `GAUGE`, `TABLE`, `KPI_CARD`, `MIN_MAX_AVG` o `BAND_TIMELINE`), como valor del enum `ViewTypeEnum` persistido en texto.

<p align="center"><img src="assets/img/4.chapter-iv/4.8.database-design/4.8.1.database-diagrams/Reliant_Traceability_Database.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.8.database-design/4.8.1.database-diagrams/Reliant_Notifications_Database.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.8.database-design/4.8.1.database-diagrams/Reliant_Billing_Database.png"></p>

<p align="center"><img src="assets/img/4.chapter-iv/4.8.database-design/4.8.1.database-diagrams/Reliant_IAM_Database.png"></p>

# Capítulo V: Product Implementation, Validation & Deployment
## 5.1. Software Configuration Management.

En esta sección se establecen las decisiones y convenciones que permiten mantener la consistencia del proyecto Reliant durante todo su ciclo de vida: las herramientas que utiliza el equipo de InnovaCorp, el esquema de control de versiones, las guías de estilo para cada lenguaje y la configuración de despliegue de cada producto. Todas las decisiones aplican por igual a los cuatro repositorios del proyecto: el informe, el Landing Page, la Frontend Web Application y los Web Services.

### 5.1.1. Software Development Environment Configuration.

A continuación se especifican los productos de software que utilizan los miembros del equipo, agrupados por tipo de actividad, con su propósito en el proyecto y la ruta de referencia o descarga.

**Project Management**

| Producto | Propósito en el proyecto | Ruta |
|---|---|---|
| Trello | Product Backlog priorizado, Sprint Backlogs con tasks por historia y tablero de estado (To Do / In Process / To Review / Done) | https://trello.com |
| Agile Tools by Corrello (Power-Up) | Story Points en las tarjetas y suma por lista para calcular la velocity | https://trello.com/power-ups |
| Microsoft Teams | Reuniones de Sprint Planning, Review y Retrospective; comunicación con el docente | https://www.microsoft.com/microsoft-teams |
| WhatsApp | Coordinación diaria del equipo | https://www.whatsapp.com |

**Requirements Management**

| Producto | Propósito en el proyecto | Ruta |
|---|---|---|
| GitHub (repositorio del informe) | Redacción colaborativa del informe en Markdown, con historial de versiones por commit | https://github.com |
| Trello | Registro de User Stories y Technical Stories con estimación y prioridad | https://trello.com |

**Product UX/UI Design**

| Producto | Propósito en el proyecto | Ruta |
|---|---|---|
| UXPressia | User Personas, Empathy Maps, User Journey Maps e Impact Map | https://uxpressia.com |
| Figma | Wireframes, mock-ups y prototipos del Landing Page y la Web Application | https://www.figma.com |
| FigJam | Wireflows y User Flows | https://www.figma.com/figjam |
| Mermaid | Big Picture y Design-Level Event Storming, árbol de problemas | https://mermaid.js.org |
| PlantUML | Diagramas de clases y de base de datos (Diagram-as-Code) | https://plantuml.com |
| Structurizr | Diagramas C4 (Context, Container, Component) | https://structurizr.com |

**Software Development**

| Producto | Propósito en el proyecto | Ruta |
|---|---|---|
| Java Development Kit 21 (LTS) | Lenguaje y runtime de los Web Services | https://adoptium.net |
| Spring Boot 3.x + Spring Data JPA | Framework del RESTful API, persistencia y seguridad | https://spring.io/projects/spring-boot |
| Apache Maven | Gestión de dependencias y construcción del backend | https://maven.apache.org |
| IntelliJ IDEA Community | IDE para el desarrollo del backend | https://www.jetbrains.com/idea |
| Node.js 24 LTS + npm | Runtime y gestor de paquetes de la Web Application y del fake API | https://nodejs.org |
| Angular CLI 22 | Framework de la Frontend Web Application (componentes standalone y signals) | https://angular.dev |
| ngx-translate | Internacionalización de la Web Application (inglés y español) | https://github.com/ngx-translate/core |
| json-server 0.17.4 | Fake API REST que sirve los datos de prueba de la Web Application durante el Sprint 2 | https://github.com/typicode/json-server |
| WebStorm | IDE para la Web Application y el fake API, con soporte para Git Flow | https://www.jetbrains.com/webstorm |
| Angular Material | Biblioteca de componentes UI basada en Material Design | https://material.angular.io |
| Visual Studio Code | Editor para el Landing Page (HTML5, CSS3, JavaScript) y la Web Application | https://code.visualstudio.com |
| MySQL 8.0 | Base de datos relacional de los Web Services (Azure Database for MySQL Flexible Server en producción) | https://www.mysql.com |
| MySQL Community Server / MySQL Workbench | Base de datos local de desarrollo de los Web Services | https://dev.mysql.com/downloads/ |
| Postman | Pruebas manuales de los endpoints | https://www.postman.com |
| Python 3.12 | Simulador de telemetría del gateway PLC | https://www.python.org |

**Software Deployment**

| Producto | Propósito en el proyecto | Ruta |
|---|---|---|
| GitHub Pages | Despliegue del Landing Page desde la rama `main` del repositorio `reliant-website` | https://pages.github.com |
| Microsoft Azure App Service (Linux) | Despliegue de la Frontend Web Application y del fake API como Web Apps independientes | https://azure.microsoft.com/products/app-service |
| PM2 | Servidor de archivos estáticos en modo SPA para la Web Application dentro de App Service | https://pm2.keymetrics.io |
| GitHub Actions | Integración y despliegue continuo: build, pruebas y publicación en Azure en cada push a `main` | https://github.com/features/actions |
| Azure Database for MySQL Flexible Server | Base de datos gestionada de los Web Services en producción | https://azure.microsoft.com/products/mysql |

**Software Documentation**

| Producto | Propósito en el proyecto | Ruta |
|---|---|---|
| Markdown | Formato del informe y de los README de cada repositorio | https://www.markdownguide.org |
| OpenAPI / Swagger UI (springdoc) | Documentación interactiva de los endpoints del RESTful API | https://springdoc.org |
| Mailchimp | Servicio externo para newsletter y alertas por correo | https://mailchimp.com |
| OBS Studio y Clipchamp | Grabación y edición de los videos de exposición, entrevistas y About-the-Product | https://obsproject.com · https://clipchamp.com |
| Microsoft Stream | Publicación de los videos del proyecto | https://www.microsoft.com/microsoft-stream |

### 5.1.2. Source Code Management.

El equipo utiliza GitHub como plataforma de control de versiones bajo la organización [upc-pre-202620-1asi0729-7753-innovacorp](https://github.com/upc-pre-202620-1asi0729-7753-innovacorp). Cada producto tiene su propio repositorio:

| Repositorio | Contenido | URL |
|---|---|---|
| `reliant-report` | Informe del proyecto en Markdown (README.md principal y archivos por capítulo) | https://github.com/upc-pre-202620-1asi0729-7753-innovacorp/reliant-report |
| `reliant-website` | Sitio web estático (Landing Page) en HTML5, CSS3 y JavaScript | https://github.com/upc-pre-202620-1asi0729-7753-innovacorp/reliant-website |
| `reliant-webapp` | Frontend Web Application en Angular | https://github.com/upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp |
| `reliant-platform-mock` | Fake API en json-server que expone los datos de prueba bajo `/api/v1` mientras no existen los Web Services | https://github.com/upc-pre-202620-1asi0729-7753-innovacorp/reliant-platform-mock |
| `reliant-platform` | RESTful API en Spring Boot, con pruebas unitarias y de integración (se crea en el Sprint 3) | — |

**GitFlow como workflow de control de versiones**

Se aplica el modelo de ramas propuesto por Vincent Driessen. Las ramas y sus convenciones de nombre son:

| Rama | Propósito | Convención de nombre | Ejemplo |
|---|---|---|---|
| `main` | Código en producción. Solo recibe merges desde `release/*` y `hotfix/*`. Cada merge se etiqueta con una versión | `main` | — |
| `develop` | Rama de integración. Recibe los merges de las `feature/*` terminadas | `develop` | — |
| `feature/*` | Una rama por User Story o Technical Story. Nace de `develop` y vuelve a `develop` por pull request | `feature/<story-id>-<descripcion-kebab>` | `feature/US07-register-hvof-system` |
| `release/*` | Preparación de una versión: correcciones menores, versión en `pom.xml` / `package.json`. Nace de `develop`, se fusiona en `main` y `develop` | `release/v<MAJOR>.<MINOR>.<PATCH>` | `release/v1.2.0` |
| `hotfix/*` | Corrección urgente sobre producción. Nace de `main`, se fusiona en `main` y `develop` | `hotfix/v<MAJOR>.<MINOR>.<PATCH>` | `hotfix/v1.2.1` |

Cada `feature/*` se integra mediante pull request con al menos una revisión de otro integrante antes del merge. No se realizan commits directos sobre `main` ni `develop`.

**Semantic Versioning para los releases**

Los releases siguen Semantic Versioning 2.0.0 con el formato `vMAJOR.MINOR.PATCH`:

| Componente | Se incrementa cuando |
|---|---|
| MAJOR | Se introduce un cambio incompatible en el API (por ejemplo, cambio de contrato de un endpoint en uso) |
| MINOR | Se agrega funcionalidad compatible (una nueva User Story implementada) |
| PATCH | Se corrige un error sin cambiar funcionalidad |

Versiones publicadas a la fecha: `v0.1.0` del Landing Page (AV1) y `1.0.0` y `1.0.1` de la Frontend Web Application (TB1, Sprint 2). En la Web Application, la rama de release y la etiqueta usan el número de versión sin prefijo (`release/1.0.1`, etiqueta `1.0.1`), que coincide con el campo `version` de `package.json`.

**Conventional Commits para los mensajes**

Todo mensaje de commit sigue la especificación Conventional Commits con la estructura `<tipo>(<alcance>): <descripción>`, en inglés, en imperativo y en minúsculas. El alcance es opcional y, cuando se usa, corresponde al bounded context o al producto afectado.

| Tipo | Uso | Ejemplo |
|---|---|---|
| `feat` | Nueva funcionalidad | `feat(equipment): add recipe applicability by component model` |
| `fix` | Corrección de un error | `fix(processmonitoring): evaluate band only on value change` |
| `docs` | Cambios en documentación o en el informe | `docs(report): add design-level event storming section` |
| `style` | Formato, sin cambio de lógica | `style(webapp): apply prettier to iam module` |
| `refactor` | Cambio de código que no agrega funcionalidad ni corrige errores | `refactor(traceability): extract WorkOrderNumber value object` |
| `test` | Pruebas nuevas o corregidas | `test(faultdiagnosis): cover rule priority resolution` |
| `chore` | Tareas de mantenimiento, dependencias | `chore: bump spring boot to 3.3.4` |
| `ci` | Cambios en la integración continua | `ci: add maven build workflow` |
| `build` | Cambios en el sistema de construcción o despliegue | `build(platform): add multi-stage dockerfile` |

Los cambios incompatibles se señalan con `!` después del tipo o con un pie `BREAKING CHANGE:`, y elevan la versión MAJOR.

### 5.1.3. Source Code Style Guide & Conventions.

Toda la nomenclatura del código (identificadores, archivos, paquetes, rutas, tablas, mensajes de commit) se redacta en inglés. Las convenciones adoptadas por lenguaje son:

**HTML5 y CSS3 (Landing Page y templates de Angular)**

Se sigue la HTML Style Guide de W3Schools y la Google HTML/CSS Style Guide.

| Regla | Aplicación |
|---|---|
| Declarar `<!DOCTYPE html>`, `lang` y `charset` | `<html lang="en">`, `<meta charset="utf-8">` |
| Elementos y atributos en minúsculas; valores de atributo entre comillas dobles | `<section class="hero">` |
| Semántica antes que `div` genéricos | `header`, `nav`, `main`, `section`, `article`, `footer` |
| Atributo `alt` en toda imagen y atributos ARIA en controles interactivos | `aria-label`, `aria-expanded`, `role` |
| Clases en kebab-case con nomenclatura BEM cuando hay variantes | `.plan-card`, `.plan-card--featured`, `.plan-card__price` |
| Sin estilos inline; colores, tipografía y espaciado como variables CSS | `--color-primary`, `--font-heading`, `--space-md` |
| Indentación de dos espacios | — |

**JavaScript y TypeScript**

Se sigue la Google TypeScript Style Guide.

| Regla | Aplicación |
|---|---|
| `camelCase` para variables, funciones y propiedades; `PascalCase` para clases, interfaces y tipos; `UPPER_SNAKE_CASE` para constantes | `sprayEnergy`, `SpraySession`, `MAX_READINGS_PER_BATCH` |
| `const` por defecto, `let` solo cuando hay reasignación; nunca `var` | — |
| Tipado explícito en firmas públicas; sin `any` | `handle(command: StartSpraySessionCommand): Observable<SpraySession>` |
| Comillas simples, punto y coma obligatorio, dos espacios de indentación | — |
| Un módulo por concepto; importaciones ordenadas (Angular, terceros, propias) | — |

**Angular**

Se sigue la Angular Coding Style Guide oficial.

| Regla | Aplicación |
|---|---|
| Nombres de archivo en kebab-case con sufijo por tipo | `spray-session-card.component.ts`, `iam.facade.ts`, `process-monitoring-api.service.ts` |
| Selectores de componente con prefijo de la aplicación | `app-spray-session-card` |
| Estructura por bounded context con capas | `src/app/<bc>/presentation`, `application`, `domain`, `infrastructure` |
| Un componente nunca hace HTTP directo: delega en la facade, que usa el servicio de infraestructura | `component → facade → api service` |
| Componentes standalone, `OnPush` y signals para el estado | — |
| Solo Angular Material como biblioteca de componentes | — |

**Java y Spring Boot**

Se sigue la Google Java Style Guide y las convenciones de Spring Boot.

| Regla | Aplicación |
|---|---|
| Paquetes en minúsculas, sin guiones bajos; `PascalCase` para clases, `camelCase` para métodos y atributos, `UPPER_SNAKE_CASE` para constantes y valores de enum | `com.innovacorp.reliant.equipment.domain.model.aggregates.HVOFSystem` |
| Siglas tratadas como palabras en nombres compuestos | `HvofSystemController`, `JwtTokenService` |
| Estructura por bounded context con cuatro capas | `<bc>/domain`, `application`, `infrastructure`, `interfaces` |
| Sufijos por rol DDD | `*Command`, `*Query`, `*Event`, `*CommandServiceImpl`, `*QueryServiceImpl`, `*Repository`, `*Resource`, `*Assembler`, `*ContextFacade`, `External*Service` |
| Value Objects como `record`; enums con `EnumType.STRING` | `record IpAddressV4(String value)` |
| Indentación de dos espacios, límite de 100 columnas, llaves en la misma línea | — |
| Inyección por constructor; sin `@Autowired` en campos | — |
| Endpoints REST: `/api/v1`, sustantivos en plural, kebab-case, verbos HTTP semánticos y códigos de estado estándar | `POST /api/v1/spray-sessions/{sessionId}/readings` → `202 Accepted` |
| Base de datos: tablas y columnas en snake_case, tablas en plural, generadas con `SnakeCasePhysicalNamingStrategy` | `spray_sessions`, `hvof_system_id` |

**Gherkin (criterios de aceptación y pruebas de aceptación)**

Se siguen las Gherkin Conventions for Readable Specifications: un escenario por comportamiento, pasos `Given / When / Then / And` en tercera persona y tiempo presente, sin detalles de interfaz de usuario, y `Feature` nombrada igual que la User Story que cubre.

**Python (simulador de telemetría)**

Se sigue PEP 8: `snake_case` para funciones y variables, `PascalCase` para clases, cuatro espacios de indentación, y tipado con anotaciones en las funciones públicas.

### 5.1.4. Software Deployment Configuration.

El Landing Page se publica en **GitHub Pages** directamente desde la rama `main` de su repositorio. En el Sprint 2 la Frontend Web Application y su fake API se despliegan en **Microsoft Azure App Service** sobre Linux, cada una como un Web App independiente dentro del grupo de recursos `reliant-rg`. Cada Web App se conecta a su repositorio de GitHub desde el **Deployment Center**, que genera un workflow de **GitHub Actions** en la rama `main`: cada push a `main` construye el proyecto y lo publica en Azure. Se descartó **Azure Static Web Apps** porque la política de regiones de la suscripción de estudiante rechazó la creación del recurso (`RequestDisallowedByAzure`); por esa razón el archivo `public/staticwebapp.config.json` que se agregó en la versión 1.0.1 de la Web Application quedó sin uso.

| Recurso de Azure | Producto | Repositorio | Workflow de GitHub Actions | URL pública |
|---|---|---|---|---|
| Web App `reliant-mockapi` | Fake API (json-server) | [`reliant-platform-mock`](https://github.com/upc-pre-202620-1asi0729-7753-innovacorp/reliant-platform-mock) | `.github/workflows/main_reliant-mockapi.yml` | https://reliant-mockapi-ajh4eqgkf7hxg2fx.eastus-01.azurewebsites.net/api/v1 |
| Web App `reliant-web-application` | Frontend Web Application (Angular) | [`reliant-webapp`](https://github.com/upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp) | `.github/workflows/main_reliant-web-application.yml` | https://reliant-web-application-hsa3asb7axaph6hf.chilecentral-01.azurewebsites.net |
| GitHub Pages `reliant-website` | Landing Page (sitio estático) | [`reliant-website`](https://github.com/upc-pre-202620-1asi0729-7753-innovacorp/reliant-website) | No requiere: GitHub Pages publica cada push a `main` | https://upc-pre-202620-1asi0729-7753-innovacorp.github.io/reliant-website/ |

**Landing Page → GitHub Pages**

| Paso | Descripción |
|---|---|
| 1 | El repositorio `reliant-website` contiene el sitio estático en la raíz (`index.html`, `assets/`, `legal/`), sin proceso de construcción |
| 2 | En Settings → Pages se selecciona **Deploy from a branch**, la rama `main` y la carpeta `/ (root)` |
| 3 | Cada merge a `main` (por ejemplo, el cierre de un release con Git Flow) publica automáticamente el sitio en https://upc-pre-202620-1asi0729-7753-innovacorp.github.io/reliant-website/ |
| 4 | Los call-to-action de cada segmento dirigen a la vista de registro de la Web Application desplegada con el tipo de organización como parámetro (`/iam/sign-up?organizationType=RECUPERATION_SUPPLIER`, `/iam/sign-up?organizationType=ASSET_OWNER`); el encabezado ofrece además *Sign in* y *Get started* |

**Fake API → Azure App Service (`reliant-mockapi`)**

| Paso | Descripción |
|---|---|
| 1 | El repositorio `reliant-platform-mock` contiene el fake API como proyecto Node.js independiente. La clase `MockApiServer` crea el servidor de json-server 0.17.4, expone `GET /api/v1/health` y reescribe `/api/v1/*` hacia las colecciones de `db.json`; la clase `MockApiServerConfig` toma el puerto de la variable `PORT` que inyecta App Service y la ruta del archivo de datos de `JSON_SERVER_DB_PATH` |
| 2 | `package.json` define `"start": "node server.js"` y `"engines": { "node": ">=24" }`, por lo que App Service inicia el servidor con `npm start` sin Startup Command adicional |
| 3 | En Azure Portal se crea el Web App `reliant-mockapi`: publicación **Code**, runtime **Node 24 LTS**, sistema operativo **Linux**, grupo de recursos `reliant-rg`, región **East US**, plan **Basic B1** (el plan gratuito F1 no habilita el despliegue continuo desde GitHub Actions) |
| 4 | En Deployment Center se elige GitHub como origen, la organización del equipo, el repositorio `reliant-platform-mock` y la rama `main`. Azure agrega el workflow `main_reliant-mockapi.yml` al repositorio y ejecuta el primer despliegue |
| 5 | Se verifica el servicio en `https://reliant-mockapi-ajh4eqgkf7hxg2fx.eastus-01.azurewebsites.net/api/v1/health` y en las colecciones, por ejemplo `/api/v1/components` |

**Frontend Web Application → Azure App Service (`reliant-web-application`)**

| Paso | Descripción |
|---|---|
| 1 | En `src/environments/environment.ts` (configuración de producción) se define `platformProviderApiBaseUrl` con la URL del fake API desplegado y se mantiene `useFakeIam: true`, de modo que el registro y el inicio de sesión usan los adapters `FakeSignUpApiEndpoint` y `FakeSignInApiEndpoint` contra las colecciones `/users` y `/organizations`. Los adapters reales (`SignUpApiEndpoint`, `SignInApiEndpoint`) quedan listos para los Web Services en Spring Boot |
| 2 | Se publica el release `1.0.1` con Git Flow; `main` queda con la versión desplegable y las etiquetas `1.0.0` y `1.0.1` |
| 3 | En Azure Portal se crea el Web App `reliant-web-application`: publicación **Code**, runtime **Node 24 LTS**, sistema operativo **Linux**, grupo de recursos `reliant-rg`, región **Chile Central** |
| 4 | En Deployment Center se conecta el repositorio `reliant-webapp` y la rama `main`. El workflow generado, `main_reliant-web-application.yml`, instala dependencias, ejecuta `npm run build` (que produce `dist/reliant-webapp/browser`) y publica el resultado con `azure/webapps-deploy` |
| 5 | En Configuration → General settings se define el Startup Command, para que PM2 sirva el build de Angular como Single Page Application y redirija cualquier ruta a `index.html`: |

```bash
pm2 serve /home/site/wwwroot/dist/reliant-webapp/browser --no-daemon --spa
```

| Paso | Descripción |
|---|---|
| 6 | Se verifica la aplicación en `https://reliant-web-application-hsa3asb7axaph6hf.chilecentral-01.azurewebsites.net`, incluida la recarga directa de una ruta interna como `/equipment/hvof-systems` |

**Web Services → Azure App Service (`reliant-platform`) + Azure Database for MySQL**

En el Sprint 3 los Web Services reemplazaron al fake API. El RESTful API en Spring Boot se despliega como un Web App de Azure App Service sobre Java 21 y la base de datos en Azure Database for MySQL Flexible Server, ambos en el grupo de recursos `rg-reliant`. La guía completa, paso a paso, está versionada en [`docs/azure-deployment.md`](https://github.com/upc-pre-202620-1asi0729-7753-innovacorp/reliant-platform/blob/main/docs/azure-deployment.md).

| Recurso de Azure | Producto | Repositorio | Workflow de GitHub Actions | URL pública |
|---|---|---|---|---|
| Web App `reliant-platform` (Java 21, Java SE, Linux, West US 3) | Web Services (Spring Boot 4) | [`reliant-platform`](https://github.com/upc-pre-202620-1asi0729-7753-innovacorp/reliant-platform) | `.github/workflows/main_reliant-platform.yml` | https://reliant-platform-fubjgrh4hvakahgk.westus3-01.azurewebsites.net |
| Azure Database for MySQL Flexible Server `edgewatch-mysql` (compartido) | Base de datos `reliant-os` (MySQL 8.0) | — | — | `edgewatch-mysql.mysql.database.azure.com:3306` |

| Paso | Descripción |
|---|---|
| 1 | La suscripción Azure for Students admite un único servidor MySQL Flexible Server gratuito, por lo que se reutiliza el servidor `edgewatch-mysql` (MySQL 8.0, Burstable B1ms, East US) con acceso público permitido para los servicios de Azure, creando en él la base de datos independiente `reliant-os` con juego de caracteres `utf8mb4` |
| 2 | Se crea el Web App `reliant-platform`: publicación **Code**, runtime **Java 21**, servidor **Java SE (Embedded Web Server)**, sistema operativo **Linux**, grupo de recursos `rg-reliant` |
| 3 | En Settings → Environment variables se definen `SPRING_PROFILES_ACTIVE=prod`, `DATABASE_URL`, `DATABASE_PORT`, `DATABASE_NAME`, `DATABASE_USER`, `DATABASE_PASSWORD`, `JWT_SECRET` (mínimo 32 caracteres), `CORS_ALLOWED_ORIGINS` (URL de la Web Application desplegada), `PORT=8080` y `WEBSITES_PORT=8080` |
| 4 | En Deployment Center se conecta el repositorio `reliant-platform` y la rama `main`; Azure genera `main_reliant-platform.yml`, que compila con Maven (`java-version: '21'`) y publica el `.jar` en cada push a `main` |
| 5 | Al arrancar, Hibernate crea o actualiza el esquema (`spring.jpa.hibernate.ddl-auto=update`) y el `RoleSeeder` registra los siete roles; la documentación OpenAPI queda publicada en `/swagger-ui.html` |
| 6 | En `reliant-webapp` se apunta `platformProviderApiBaseUrl` a `https://reliant-platform-fubjgrh4hvakahgk.westus3-01.azurewebsites.net/api/v1`, se publica el release 2.0.0 y el workflow de la Web Application la redespliega |

**Perfiles de Spring Boot**

| Archivo | Uso |
|---|---|
| `application.properties` | Configuración base: perfil por defecto `dev`, driver MySQL, `SnakeCaseWithPluralizedTablePhysicalNamingStrategy`, springdoc, mensajes localizados (`messages_en`, `messages_es`), hilos virtuales |
| `application-dev.properties` | Base de datos MySQL local (`reliant-os`), CORS a `http://localhost:4200`, `ddl-auto=update`; el archivo está en `.gitignore` y cada integrante mantiene el suyo a partir de `application-dev.properties.example` |
| `application-prod.properties` | Variables de entorno de Azure (`DATABASE_*`, `JWT_SECRET`, `CORS_ALLOWED_ORIGINS`, `PORT`), `useSSL=true` hacia Azure Database for MySQL, `ddl-auto=update`, `open-in-view=false` |

**Simulador de telemetría**

Durante las demostraciones las lecturas se generan desde la propia Web Application (botón *Simular ráfaga* de la sesión en vivo), que envía lotes de lecturas por `POST /api/v1/spray-sessions/{sessionId}/readings` autenticada con el token del usuario; el gateway del PLC usará el mismo endpoint.

## 5.2. Landing Page, Services & Applications Implementation.
### 5.2.1. Sprint 1

#### 5.2.1.1. Sprint Planning 1.

El Sprint 1 tuvo como propósito presentar Reliant a sus dos segmentos objetivo mediante un Landing Page estático, mientras el equipo completaba los capítulos de investigación, especificación y diseño del informe para la entrega AV1. El Landing Page se publicó como release `v0.1.0` en el repositorio `reliant-website` el 13 de setiembre de 2026, y el informe se publicó como release `1.0.1` el 18 de setiembre de 2026.

| Sprint # | Sprint 1 |
|---|---|
| **Sprint Planning Background** | |
| Date | 2026-08-28 |
| Time | 08:00 PM – 09:30 PM (GMT-5) |
| Location | Reunión virtual en Microsoft Teams |
| Prepared By | Navarro Aldoradin, Carolina Celeste |
| Attendees (to planning meeting) | Navarro Aldoradin, Carolina Celeste / Rivera Aguilar, Scarlet Josefina / Fernandez Seer, Mario Alonso |
| Sprint 0 Review Summary | No aplica: el Sprint 1 es el primer sprint del proyecto. |
| Sprint 0 Retrospective Summary | No aplica: el Sprint 1 es el primer sprint del proyecto. |
| **Sprint Goal & User Stories** | |
| Sprint 1 Goal | Nuestro foco está en dar a conocer Reliant a las empresas de recuperación por HVOF y a las mineras dueñas de los componentes. Creemos que esto les permitirá entender, en su propio lenguaje, cómo Reliant les ayuda a demostrar la calidad de cada recuperación y a decidir con evidencia. Esto quedará confirmado cuando un visitante de cada segmento encuentre la información dirigida a su perfil y solicite registrarse. |
| Sprint 1 Velocity | 19 |
| Sum of Story Points | 19 (US44–US50 y TS18, según el Product Backlog en Trello) |

#### 5.2.1.2. Aspect Leaders and Collaborators.

| Team Member (Last Name, First Name) | GitHub Username | Landing Page UX/UI Design Leader (L) / Collaborator (C) | Landing Page Development Leader (L) / Collaborator (C) | Project Report Leader (L) / Collaborator (C) |
|---|---|:-:|:-:|:-:|
| Navarro Aldoradin, Carolina Celeste | genixmvp | – | – | L |
| Rivera Aguilar, Scarlet Josefina | scarletriveraaguilar-spec | L | – | C |
| Fernandez Seer, Mario Alonso | MrBaru | C | – | C |

El desarrollo del Landing Page del Sprint 1 estuvo a cargo de integrantes que luego se retiraron del equipo, por lo que ningún integrante actual figura como líder o colaborador de ese aspecto.

#### 5.2.1.3. Sprint Backlog 1.

El Sprint Backlog 1 corresponde a la lista "Sprint 1" del Product Backlog en Trello ([https://trello.com/b/aDFKmtGp/reliant-product-backlog](https://trello.com/b/aDFKmtGp/reliant-product-backlog)). Las tareas se derivan del contenido del release `v0.1.0` registrado en el `CHANGELOG.md` del repositorio; el Landing Page de este sprint fue desarrollado por integrantes que luego se retiraron del equipo (ver 5.2.1.2), por lo que las tareas de desarrollo figuran asignadas a ellos y las de internacionalización y newsletter se trasladaron a sprints posteriores.

| Sprint # | Sprint 1 | | | | | | |
|---|---|---|---|---|---|---|---|
| **User Story Id** | **User Story Title** | **Work-Item / Task Id** | **Title** | **Description** | **Estimation (Hours)** | **Assigned To** | **Status (To-do / In-Process / To-Review / Done)** |
| US44 | Conocer la propuesta de valor | T001 | Set up the Landing Page project | Create the `reliant-website` repository with the static HTML5/CSS3/JavaScript structure, the asset folders and the GitHub Pages publication. | 2 | Integrantes retirados del equipo | Done |
| US44 | Conocer la propuesta de valor | T002 | Build the hero and value proposition | Lay out the hero, the value proposition and the "How it works" section with the brand colors and typography. | 4 | Integrantes retirados del equipo | Done |
| US45 | Información para Recuperation Supplier | T003 | Build the Recuperation Supplier segment card | Lay out the segment card with the benefits for HVOF recuperation suppliers. | 2 | Integrantes retirados del equipo | Done |
| US46 | Información para Asset Owner | T004 | Build the Asset Owner segment card | Lay out the segment card with the benefits for mining asset owners. | 2 | Integrantes retirados del equipo | Done |
| US47 | Registro desde call-to-action segmentado | T005 | Add the segmented call-to-action and mobile navigation | Implement the navigation bar, the mobile menu and the call-to-action buttons that pass the segment as a parameter to the registration view. | 3 | Integrantes retirados del equipo | Done |
| US50 | Acceso a Términos y Condiciones | T006 | Publish the Terms and Conditions and Privacy Policy pages | Write and publish both legal pages and link them from the footer. | 2 | Integrantes retirados del equipo | Done |
| US44 · US45 · US46 | Propuesta de valor e información por segmento | T007 | Apply responsive styles | Apply the mobile-first styles with CSS variables, breakpoints and the shared spacing scale. | 3 | Integrantes retirados del equipo | Done |
| US48 | Cambio de idioma | T008 | Internationalize the Landing Page | Externalize the texts to English and Spanish dictionaries and add the language switcher. | 3 | Integrantes retirados del equipo | Done (completada en el Sprint 2) |
| US49 · TS18 | Suscripción al newsletter | T009 | Connect the newsletter form | Post the newsletter form to the platform so that the e-mail is added to the Mailchimp audience. | 2 | Navarro Aldoradin, Carolina Celeste | Done (completada en el Sprint 4 con los Web Services 2.1.0) |
| — | Release y despliegue | T010 | Release v0.1.0 | Tag the release, write the CHANGELOG entry and verify the GitHub Pages publication. | 1 | Integrantes retirados del equipo | Done |

#### 5.2.1.4. Development Evidence for Sprint Review.

**Landing Page — `reliant-website`**

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-website | feature/landing-page-initial-version | 4a05639 | chore: initialize Reliant landing page repository |  | 2026-09-13 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-website | feature/landing-page-initial-version | ccec211 | docs(landing): add changelog for v0.1.0 |  | 2026-09-13 |

**Informe — `reliant-report`** (commits de integración en `develop` hasta el release `1.0.1`)

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | develop | 547e685 | chore: initial commit. |  | 2026-08-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | develop | 01777e8 | docs: add report cover page |  | 2026-08-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | develop | 9ce0127 | Merge branch 'feature/document-structure' into develop |  | 2026-09-01 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | develop | 5474b15 | Merge branch 'feature/chapteri/add-startup-description' into develop |  | 2026-09-01 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | develop | 89d3b8b | Merge branch 'feature/chapteri/Carolina_team_member_profile' into develop |  | 2026-09-01 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | develop | f129d9a | Merge branch 'feature/chapter-i/solution-profile' into develop |  | 2026-09-01 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | develop | d1a11c5 | Merge branch 'feature/student-outcome' into develop |  | 2026-09-10 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | develop | e31dbf8 | Merge branch 'feature/chapter-i/lean-ux-process' into develop |  | 2026-09-10 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | develop | bf6314c | Merge branch 'feature/chapter-ii/requirements-elicitation' into develop |  | 2026-09-10 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | develop | 32c8a3b | Merge branch 'feature/chapter-i/update-background-problem-statement' into develop |  | 2026-09-13 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | develop | 3443217 | Merge branch 'feature/chapter-i/lean-ux-process' into develop |  | 2026-09-13 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | develop | 8df4689 | Update README with new student entry | Added new entry for Scarlet Josefina in the table. | 2026-09-14 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | develop | bffefe1 | Update team member profiles in README | Added team member profile for Scarlet Josefina Rivera Aguilar. | 2026-09-14 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | develop | ec85a3a | Add files via upload |  | 2026-09-14 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | develop | 7124cd8 | Update README.md |  | 2026-09-14 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | develop | 2d3c212 | Merge pull request #1 from upc-pre-202620-1asi0729-7753-innovacorp/feature/chapter-i/big-picture-event-storming | Feature/chapter i/big picture event storming | 2026-09-14 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | develop | 9ac9f88 | Merge branch 'feature/team-members-basic-info' into develop |  | 2026-09-15 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | develop | 6d4f383 | Merge branch 'feature/cover-new-format' into develop |  | 2026-09-15 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | develop | f072e00 | add member profile and Asset Owner interview |  | 2026-09-17 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | develop | d842adc | Merge pull request #2 from upc-pre-202620-1asi0729-7753-innovacorp/feature/chapter-iv/class-diagram | Feature/chapter iv/class diagram | 2026-09-18 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | develop | 8ba7d65 | Merge pull request #3 from upc-pre-202620-1asi0729-7753-innovacorp/feature/startup-profile-yopla | Feature/startup profile yopla | 2026-09-18 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | develop | c01fa84 | Merge pull request #4 from upc-pre-202620-1asi0729-7753-innovacorp/feature/chapter-iv/class-diagram | Feature/chapter iv/class diagram | 2026-09-18 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | develop | 3ea6490 | Merge branch 'feature/chapter-iv/database-diagram' into develop |  | 2026-09-18 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | develop | f575766 | Merge pull request #5 from upc-pre-202620-1asi0729-7753-innovacorp/feature/startup-profile-yopla | Feature/startup profile yopla | 2026-09-18 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | develop | cd55b01 | dding student outcomes |  | 2026-09-18 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | develop | fd39773 | git push origin developMerge branch 'develop' of https://github.com/upc-pre-202620-1asi0729-7753-innovacorp/reliant-report into develop |  | 2026-09-18 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | develop | 32cf70d | Merge pull request #7 from upc-pre-202620-1asi0729-7753-innovacorp/feature/chapter-i/big-picture-event-storming | Feature/chapter i/big picture event storming | 2026-09-18 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | develop | c97adc2 | Merge pull request #8 from upc-pre-202620-1asi0729-7753-innovacorp/feature/chapter-iv/domain-driven-software-architecture | feat(chapter-iv): add c4 diagrams. | 2026-09-18 |

#### 5.2.1.5. Execution Evidence for Sprint Review.

Al cierre del Sprint 1 el Landing Page presenta la propuesta de valor de Reliant, la información específica de cada segmento con su call-to-action de registro, los pasos de uso de la plataforma y los enlaces a Términos y Condiciones y Política de Privacidad, con un diseño responsive. Las capturas corresponden al release `v0.1.0`.

| User Story | Evidencia | Descripción |
|---|---|---|
| US44 · US47 | <img src="assets/img/5.chapter-v/5.2.1.5-landing-hero.png" width="480"> | Sección principal con la propuesta de valor y los call-to-action para cada segmento. |
| US44 | <img src="assets/img/5.chapter-v/5.2.1.5-landing-value-proposition.png" width="480"> | Beneficios de Reliant ("Why teams choose Reliant"). |
| US45 · US46 · US47 | <img src="assets/img/5.chapter-v/5.2.1.5-landing-segments.png" width="480"> | Información específica para Recuperation Supplier y Asset Owner, con un call-to-action por segmento. |
| US44 · US47 | <img src="assets/img/5.chapter-v/5.2.1.5-landing-how-it-works.png" width="480"> | Pasos de uso de la plataforma y llamado final al registro. |
| US50 | <img src="assets/img/5.chapter-v/5.2.1.5-landing-terms.png" width="480"> | Términos y Condiciones enlazados desde el pie de página. |
| US44 | <img src="assets/img/5.chapter-v/5.2.1.5-landing-mobile.png" width="480"> | Vista móvil del Landing Page (diseño mobile-first). |

#### 5.2.1.6. Services Documentation Evidence for Sprint Review.

En el Sprint 1 no se desarrollaron ni consumieron Web Services: el Landing Page es un sitio estático en HTML5, CSS3 y JavaScript, y sus call-to-action dirigen a la URL de registro de la Web Application.

#### 5.2.1.7. Software Deployment Evidence for Sprint Review.

El Landing Page se versionó con Git Flow: la rama `feature/landing-page-initial-version` se integró en `develop`, se preparó el release en `release/0.1.0` y se publicó en `main` con la etiqueta `v0.1.0`. Al ser un sitio estático, no requiere proceso de construcción.

El sitio se publica en GitHub Pages desde la rama `main`, con la configuración descrita en la sección 5.1.4, y está disponible en https://upc-pre-202620-1asi0729-7753-innovacorp.github.io/reliant-website/. La captura muestra la versión desplegada actualmente, que incluye el selector de idioma incorporado en el Sprint 2.

<p align="center"><img src="assets/img/5.chapter-v/5.2.1.7-landing-deployed.png" alt="Landing Page desplegado en GitHub Pages" width="720"></p>

#### 5.2.1.8. Team Collaboration Insights during Sprint.

Durante el Sprint 1 la colaboración de los integrantes actuales se concentró en el informe: hasta el release `1.0.1` del 18 de setiembre de 2026, el repositorio `reliant-report` registra 115 commits de genixmvp, 57 de scarletriveraaguilar-spec y 1 de MrBaru, sin contar merges. Los commits del Landing Page de ese sprint corresponden a integrantes que se retiraron del equipo.


### 5.2.2. Sprint 2

#### 5.2.2.1. Sprint Planning 2.

El Sprint 2 tuvo como objetivo construir la primera versión de la Frontend Web Application de Reliant sobre los bounded contexts que sostienen el flujo principal del segmento Recuperation Supplier: IAM, Billing, Equipment, Traceability y Process Monitoring. Al no existir aún los Web Services, la aplicación consume un fake API en json-server cuyos datos reproducen un caso real de recuperación con un sistema HVOF, una receta con bandas de umbral y sesiones de rociado con sus lecturas de proceso. Además, el equipo continuó el trabajo sobre el Landing Page en los aspectos de diseño e internacionalización. Según el historial de commits de `reliant-webapp`, el desarrollo se realizó entre el 29 de setiembre y el 4 de octubre de 2026, y cerró con el release 1.0.1 desplegado en Azure App Service.

| Sprint # | Sprint 2 |
|---|---|
| **Sprint Planning Background** | |
| Date | 2026-09-28 |
| Time | 08:00 PM – 09:30 PM (GMT-5) |
| Location | Reunión virtual en Microsoft Teams |
| Prepared By | Navarro Aldoradin, Carolina Celeste |
| Attendees (to planning meeting) | Navarro Aldoradin, Carolina Celeste / Rivera Aguilar, Scarlet Josefina / Fernandez Seer, Mario Alonso |
| Sprint 1 Review Summary | En el Sprint 1 se publicó la primera versión del Landing Page (`v0.1.0`, repositorio `reliant-website`), con las secciones de propuesta de valor, información por segmento y Términos y Condiciones. El cambio de idioma (US48) se completó en el Sprint 2 y la suscripción al newsletter (US49 y TS18) en el Sprint 4, con los Web Services. En la revisión se validó que los call-to-action de cada segmento dirigen a la vista de registro y se acordó que el Landing Page debía estar disponible en inglés y español. |
| Sprint 1 Retrospective Summary | Lo que funcionó: la investigación con usuarios, el Big Picture Event Storming y el diseño se integraron en el informe con Git Flow, y se cumplió la entrega de AV1. Lo que se debe mejorar: varios cambios se hicieron directamente en `main` desde la interfaz de GitHub, la reorganización de `assets/` rompió rutas de imágenes y el trabajo del Landing Page dependió de integrantes que luego se retiraron. Acuerdos: integrar todo cambio mediante ramas `feature/*` hacia `develop`, asignar un líder por aspecto en la matriz LACX y revisar las rutas de imágenes antes de cada release. |
| **Sprint Goal & User Stories** | |
| Sprint 2 Goal | Nuestro foco está en que un proveedor de recuperación pueda dejar registro de sus equipos, sus recetas de rociado y las órdenes que atiende, y acompañar una sesión de rociado de principio a fin. Creemos que esto le dará control sobre su proceso y trazabilidad de cada componente recuperado, y a la minera visibilidad sobre lo que recibe. Esto quedará confirmado cuando un supervisor complete una sesión de rociado en la aplicación y pueda mostrar a su cliente qué pasó con su componente. |
| Sprint 2 Velocity | 69 |
| Sum of Story Points | 69 (21 User Stories de la Web Application, según los Story Points de la sección 3.3) |

#### 5.2.2.2. Aspect Leaders and Collaborators.

La siguiente matriz LACX (Leadership-and-Collaboration Matrix) identifica, para cada aspecto trabajado en el Sprint 2, al integrante que lo lideró (L) y a quienes colaboraron (C). Los seis primeros aspectos corresponden a la Frontend Web Application, organizada por bounded context; los dos últimos corresponden al Landing Page.

| Team Member (Last Name, First Name) | GitHub Username | Shared & Navigation Leader (L) / Collaborator (C) | IAM Leader (L) / Collaborator (C) | Equipment Leader (L) / Collaborator (C) | Traceability Leader (L) / Collaborator (C) | Process Monitoring Leader (L) / Collaborator (C) | Billing Leader (L) / Collaborator (C) | Landing Page Design Leader (L) / Collaborator (C) | Landing Page i18n Leader (L) / Collaborator (C) |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Navarro Aldoradin, Carolina Celeste | genixmvp | L | L | L | L | L | L | C | C |
| Rivera Aguilar, Scarlet Josefina | scarletriveraaguilar-spec | – | – | – | – | – | – | L | C |
| Fernandez Seer, Mario Alonso | MrBaru | – | – | – | – | – | – | C | L |

#### 5.2.2.3. Sprint Backlog 2.

El Sprint Backlog 2 descompone las User Stories del Sprint 2 en tareas de implementación. Las tareas de la Frontend Web Application siguen la estructura por bounded context y por capa con la que se construyó cada feature en su rama `feature/*`: entidad del dominio, contrato de respuesta, assembler y endpoint en infraestructura, store en la capa de aplicación, vistas y rutas en presentación, y traducciones en inglés y español. Las 72 tareas de la Web Application, con 171 horas estimadas, quedaron en estado Done al cierre del Sprint. Las tareas del Landing Page corresponden a los aspectos de diseño e internacionalización de la matriz LACX.

El tablero del Sprint 2 se gestiona en Trello con las listas To-do, In Progress, To Review y Done: [https://trello.com/b/ccOu9yk5/reliant-sprint-2](https://trello.com/b/ccOu9yk5/reliant-sprint-2). El archivo [`docs/trello-sprint-2.csv`](docs/trello-sprint-2.csv) contiene las mismas tareas en formato tabular.

<p align="center"><img src="assets/img/5.chapter-v/5.2.2.3-trello-sprint-2.png" alt="Sprint Backlog 2 de Reliant en Trello"></p>

| Sprint # | Sprint 2 | | | | | | |
|---|---|---|---|---|---|---|---|
| **User Story Id** | **User Story Title** | **Work-Item / Task Id** | **Title** | **Description** | **Estimation (Hours)** | **Assigned To** | **Status (To-do / In-Process / To-Review / Done)** |
| US65 | Navegación por la aplicación | T01 | Set up the Angular project | Create the Angular project and add Angular Material, ngx-translate and json-server, with the environment files and endpoint paths. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US65 | Navegación por la aplicación | T02 | Prepare the fake API data | Load db.json with the Fesa recuperation case, the /api/v1 routes and the fake API launcher script. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US65 | Navegación por la aplicación | T03 | Customize the Material theme | Apply the Azure/Blue Material theme and the shared spacing class. | 1 | Navarro Aldoradin, Carolina Celeste | Done |
| US65 | Navegación por la aplicación | T04 | Add Home, About and PageNotFound views | Create the shared views, including the way back home from an unknown route. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US65 | Navegación por la aplicación | T05 | Add bounded context list views and routes | Create the list views for traceability, equipment and process monitoring and register their lazy-loaded routes with page titles. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US65 | Navegación por la aplicación | T06 | Add the Layout component | Build the toolbar with the navigation options and show the Layout in the App shell; update the App test with the router. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US66 | Cambio de idioma de la aplicación | T07 | Add English and Spanish translations | Create en.json and es.json with the shared keys. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US66 | Cambio de idioma de la aplicación | T08 | Provide TranslateService | Register the supported languages, Spanish as default and English as fallback. | 1 | Navarro Aldoradin, Carolina Celeste | Done |
| US66 | Cambio de idioma de la aplicación | T09 | Add LanguageSwitcher and FooterContent | Create both components and wire them into the Layout. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US66 | Cambio de idioma de la aplicación | T10 | Translate the existing views | Translate Home, About, PageNotFound and the bounded context list views; update the App test. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US13 | Registro de cliente | T11 | Add the shared base classes | Create BaseEntity, BaseResponse, BaseAssembler, ErrorHandlingEnabledBaseType, BaseApiEndpoint, BaseApi and BaseForm. | 4 | Navarro Aldoradin, Carolina Celeste | Done |
| US13 | Registro de cliente | T12 | Add the Customer entity and infrastructure | Create the Customer entity, the customers response, CustomerAssembler, CustomersApiEndpoint and TraceabilityApi. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US13 | Registro de cliente | T13 | Add TraceabilityStore for customers | Keep the customers state with signals and expose create, update and delete. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US13 | Registro de cliente | T14 | Add customer translations | Add the English and Spanish keys for customers. | 1 | Navarro Aldoradin, Carolina Celeste | Done |
| US13 | Registro de cliente | T15 | Add CustomerList and CustomerForm views | List customers with edit and delete actions and add the form with create and edit modes and its routes. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US14 | Registro de componente recibido | T16 | Add the RecoveredComponent entity and infrastructure | Create the entity, the components response, ComponentAssembler and ComponentsApiEndpoint, and add them to TraceabilityApi. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US14 | Registro de componente recibido | T17 | Add components to TraceabilityStore | Keep the components state and its operations. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US14 | Registro de componente recibido | T18 | Add component translations | Add the English and Spanish keys for components. | 1 | Navarro Aldoradin, Carolina Celeste | Done |
| US14 | Registro de componente recibido | T19 | Add ComponentList and ComponentForm views | List components and add the form with create and edit modes and its routes. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US15 | Registro de orden de recuperación | T20 | Add the Recuperation entity and infrastructure | Create the entity, the recuperations response, RecuperationAssembler and RecuperationsApiEndpoint, and add them to TraceabilityApi. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US15 | Registro de orden de recuperación | T21 | Add recuperations to TraceabilityStore | Keep the recuperation orders state and its operations. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US15 | Registro de orden de recuperación | T22 | Add recuperation translations | Add the English and Spanish keys for recuperation orders. | 1 | Navarro Aldoradin, Carolina Celeste | Done |
| US15 | Registro de orden de recuperación | T23 | Add RecuperationList and RecuperationForm views | List recuperation orders with OF and WO and add the form with create and edit modes and its routes. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US07 | Registro de sistema HVOF y sus controladores | T24 | Add the HvofSystem and Controller entities | Create both entities. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US07 | Registro de sistema HVOF y sus controladores | T25 | Add HVOF system and controller infrastructure | Create the responses, assemblers, endpoints and EquipmentApi. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US07 | Registro de sistema HVOF y sus controladores | T26 | Add EquipmentStore for systems and controllers | Keep the HVOF systems and controllers state. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US07 | Registro de sistema HVOF y sus controladores | T27 | Add HVOF system and controller translations | Add the English and Spanish keys. | 1 | Navarro Aldoradin, Carolina Celeste | Done |
| US07 | Registro de sistema HVOF y sus controladores | T28 | Add HvofSystemList, HvofSystemForm and ControllerForm views | List systems with their status and add the system form and the controller form. | 4 | Navarro Aldoradin, Carolina Celeste | Done |
| US07 | Registro de sistema HVOF y sus controladores | T29 | Add HvofSystemDetail with the controllers tab | Show the system detail with its controllers and register the routes. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US08 · US53 | Registro de subsistemas del sistema HVOF · Registro de partes de un subsistema | T30 | Add the HvofSubsystem and HvofPart entities and infrastructure | Create the entities, responses, assemblers and endpoints and add them to EquipmentApi. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US08 · US53 | Registro de subsistemas del sistema HVOF · Registro de partes de un subsistema | T31 | Add subsystems and parts to EquipmentStore | Keep the subsystems and parts state. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US08 · US53 | Registro de subsistemas del sistema HVOF · Registro de partes de un subsistema | T32 | Add subsystem and part translations | Add the English and Spanish keys. | 1 | Navarro Aldoradin, Carolina Celeste | Done |
| US08 · US53 | Registro de subsistemas del sistema HVOF · Registro de partes de un subsistema | T33 | Add HvofSubsystemForm and HvofPartForm views | Create both forms and their routes. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US08 · US53 | Registro de subsistemas del sistema HVOF · Registro de partes de un subsistema | T34 | Add the subsystems tab to HvofSystemDetail | Show the subsystems and their parts in the system detail. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US54 | Definición de recetas con bandas de umbral y componentes aplicables | T35 | Add the Recipe entity and infrastructure | Create the entity with parameter bands and applicabilities, its response, assembler, endpoint and API methods. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US54 | Definición de recetas con bandas de umbral y componentes aplicables | T36 | Add recipes to EquipmentStore and translations | Keep the recipes state and add the English and Spanish keys. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US54 | Definición de recetas con bandas de umbral y componentes aplicables | T37 | Add the threshold order validator | Validate that shutdown, warning and nominal limits are ordered. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US54 | Definición de recetas con bandas de umbral y componentes aplicables | T38 | Add the RecipeForm view | Edit applicabilities and parameter bands, with its routes. | 4 | Navarro Aldoradin, Carolina Celeste | Done |
| US54 | Definición de recetas con bandas de umbral y componentes aplicables | T39 | Add the recipes tab to HvofSystemDetail | Show the recipes of the system. | 1 | Navarro Aldoradin, Carolina Celeste | Done |
| US19 | Inicio de sesión de rociado | T40 | Add the SpraySession entity and infrastructure | Create the entity, the response, assembler, endpoint and ProcessMonitoringApi. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US19 | Inicio de sesión de rociado | T41 | Add ProcessMonitoringStore for sessions | Keep the spray sessions state. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US19 | Inicio de sesión de rociado | T42 | Add spray session translations | Add the English and Spanish keys. | 1 | Navarro Aldoradin, Carolina Celeste | Done |
| US19 | Inicio de sesión de rociado | T43 | Add SpraySessionList and SpraySessionStart views | List sessions and start a session selecting the HVOF system, the recuperation order and the recipe, with its routes. | 4 | Navarro Aldoradin, Carolina Celeste | Done |
| US22 · US21 | Visualización de lecturas en vivo · Clasificación de lecturas por banda de umbral | T44 | Add the ProcessReading entity and band classifier | Classify each reading as nominal, out of nominal, warning or shutdown against the recipe. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US22 · US21 | Visualización de lecturas en vivo · Clasificación de lecturas por banda de umbral | T45 | Add process readings infrastructure | Create the response, assembler, endpoint and API methods. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US22 · US21 | Visualización de lecturas en vivo · Clasificación de lecturas por banda de umbral | T46 | Add readings polling and band counts to the store | Refresh the readings periodically and count them by band. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US22 · US21 | Visualización de lecturas en vivo · Clasificación de lecturas por banda de umbral | T47 | Add ParameterCard and SpraySessionDetail | Show the live parameter cards, the band summary and the last update, with the session detail route and translations. | 4 | Navarro Aldoradin, Carolina Celeste | Done |
| US23 | Finalización o aborto de sesión | T48 | Add completeSession and abortSession to the store | Close the session as completed or aborted with its end time. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US23 | Finalización o aborto de sesión | T49 | Add the AbortSessionDialog component | Ask for the abort reason before closing the session. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US23 | Finalización o aborto de sesión | T50 | Add complete and abort actions to SpraySessionDetail | Add the actions and the finish session translations. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US23 | Finalización o aborto de sesión | T51 | Test the session flow against db.json | Run the start, monitor and finish flow on the fake API data. | 1 | Navarro Aldoradin, Carolina Celeste | Done |
| US24 | Historial de sesiones por sistema HVOF | T52 | Add the per-session deviation count | Count the readings outside the nominal band for each session. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US24 | Historial de sesiones por sistema HVOF | T53 | Add filters to SpraySessionList | Filter sessions by HVOF system, recuperation order and date range and show the deviation count. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US01 | Registro de organización | T54 | Add the Organization, User and Role entities | Create the IAM entities and the SignUpCommand. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US01 | Registro de organización | T55 | Add the sign-up port with real and fake adapters | Create the request, response, assembler, SignUpApiEndpoint and FakeSignUpApiEndpoint, and provide the port in IamApi. | 4 | Navarro Aldoradin, Carolina Celeste | Done |
| US01 | Registro de organización | T56 | Add IamStore for sign-up and IAM translations | Keep the sign-up state and add the English and Spanish keys. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US01 | Registro de organización | T57 | Add the SignUpForm view and IAM routes | Register the organization with its type and administrator. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US02 · US67 | Inicio de sesión · Gestión de la sesión del usuario | T58 | Add the sign-in port with real and fake adapters | Create the SignInCommand, request, response, assembler, SignInApiEndpoint and FakeSignInApiEndpoint. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US02 · US67 | Inicio de sesión · Gestión de la sesión del usuario | T59 | Add session state, signIn and signOut to IamStore | Persist the session and token and clear them on sign-out. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US02 · US67 | Inicio de sesión · Gestión de la sesión del usuario | T60 | Add the SignInForm view and protect the routes | Add the sign-in route, the guards and the iamInterceptor. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US02 · US67 | Inicio de sesión · Gestión de la sesión del usuario | T61 | Add the AuthenticationSection component | Show the user menu with the sign-out option and filter the toolbar by session and organization type. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US02 · US67 | Inicio de sesión · Gestión de la sesión del usuario | T62 | Filter data by organization | Inject IamStore in the other stores, filter by organization id and fix the circular dependency. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US03 · US04 | Asignación de roles · Restricción de acceso por rol | T63 | Add users and roles to IamApi and IamStore | Add the endpoints, state and translations; add the operations supervisor and procurement analyst roles to the fake API. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US03 · US04 | Asignación de roles · Restricción de acceso por rol | T64 | Add UserList and UserRoleForm views | List the organization users and edit their roles. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US03 · US04 | Asignación de roles · Restricción de acceso por rol | T65 | Add role guards | Guard the user routes and restrict equipment and session actions by role. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US05 · US06 | Selección de plan · Consulta y vigencia de suscripción | T66 | Add the Plan and Subscription entities and BillingApi | Create the entities, responses, assemblers and endpoints. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US05 · US06 | Selección de plan · Consulta y vigencia de suscripción | T67 | Add BillingStore and billing translations | Keep plans and subscription state and add the English and Spanish keys. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US05 · US06 | Selección de plan · Consulta y vigencia de suscripción | T68 | Add PlanSelection and SubscriptionDetail views | Select the plan for the organization type and show the subscription status, with routes and toolbar option. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| — | Release y despliegue (1.0.0 · 1.0.1) | T69 | Release 1.0.0 | Close the release branch, update CHANGELOG and tag 1.0.0. | 1 | Navarro Aldoradin, Carolina Celeste | Done |
| — | Release y despliegue (1.0.0 · 1.0.1) | T70 | Create and deploy the mock API project | Create reliant-platform-mock and deploy it to Azure App Service with GitHub Actions. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| — | Release y despliegue (1.0.0 · 1.0.1) | T71 | Point production at the deployed mock API | Update the production environment and keep the fake IAM adapters; release 1.0.1. | 1 | Navarro Aldoradin, Carolina Celeste | Done |
| — | Release y despliegue (1.0.0 · 1.0.1) | T72 | Deploy the web application to Azure App Service | Create the Web App, connect GitHub Actions and set the pm2 startup command. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US44 · US45 · US46 | Propuesta de valor e información por segmento (Landing Page) | T73 | Design the Landing Page wireframes | Update the desktop and mobile wireframes of the Landing Page. | 3 | Rivera Aguilar, Scarlet Josefina | Done (completado en el Sprint 3: commit `d8afec9` de `reliant-website`) |
| US44 · US45 · US46 | Propuesta de valor e información por segmento (Landing Page) | T74 | Design the Landing Page mock-ups | Update the desktop and mobile mock-ups following the style guidelines. | 4 | Rivera Aguilar, Scarlet Josefina | Done (completado en el Sprint 3: commit `d8afec9` de `reliant-website`) |
| US48 | Cambio de idioma (Landing Page) | T75 | Externalize the Landing Page texts | Move the Landing Page texts to English and Spanish resources. | 3 | Fernandez Seer, Mario Alonso | Done |
| US48 | Cambio de idioma (Landing Page) | T76 | Add the Landing Page language switcher | Switch the content between English and Spanish. | 2 | Fernandez Seer, Mario Alonso | Done |

#### 5.2.2.4. Development Evidence for Sprint Review.

En esta sección se presentan los commits realizados durante el Sprint 2 en los repositorios de la organización. La Frontend Web Application se construyó en el repositorio `reliant-webapp` con una rama `feature/*` por cada una de las 16 features del Sprint, integradas en `develop` y publicadas en `main` mediante los releases `1.0.0` y `1.0.1`. El fake API se separó en su propio repositorio, `reliant-platform-mock`, para desplegarlo como servicio independiente. Los mensajes siguen Conventional Commits; los dos commits titulados "Add or update the Azure App Service build and deployment workflow config" fueron generados por el Deployment Center de Azure al conectar cada repositorio con GitHub Actions.

**Frontend Web Application — `reliant-webapp`**

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | develop | e65cfed | chore: initial commit. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | develop | 516c590 | chore: update project metadata. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | develop | f8da5d1 | chore: add angular material dependency. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | develop | 96e9076 | chore: add ngx-translate dependency. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | develop | 10e919a | chore: add environment files. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | develop | b590473 | chore: add json-server dependency. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | develop | 210c083 | chore: update environment files with endpoints. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | develop | 834fbcb | chore: add fake API data. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | develop | 7c1a8ed | chore: add reliant logo. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | develop | a301ad4 | chore: update fake API data. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | develop | ef5a81c | chore: add fake API routes. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | develop | 4ae3ac1 | chore: add fake API launcher script. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/navigate-the-application | 1a802f1 | style: customize the Material theme. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/navigate-the-application | 58fb93a | style: add the shared spacing class. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/navigate-the-application | 2f8141b | feat(shared): add Home view. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/navigate-the-application | 43fc4a0 | feat(shared): add About view. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/navigate-the-application | 87f1767 | feat(traceability): add CustomerList, ComponentList and RecuperationList views. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/navigate-the-application | 98928d2 | feat(equipment): add HvofSystemList view. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/navigate-the-application | c99018a | feat(process-monitoring): add SpraySessionList view. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/navigate-the-application | 42a5468 | feat(shared): add PageNotFound view with the way back home. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/navigate-the-application | b9e2aab | feat: add traceability, equipment and process-monitoring routes. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/navigate-the-application | e221f81 | feat(shared): add application routes. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/navigate-the-application | 0834151 | feat(shared): add Layout component. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/navigate-the-application | 6065d5d | feat(app): show Layout in the App shell. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/navigate-the-application | 4af5040 | test(app): provide the router in the App test. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/switch-application-language | e66dd03 | feat(shared): add English translations. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/switch-application-language | 707c953 | feat(shared): add Spanish translations. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/switch-application-language | af4889f | feat(app): provide TranslateService and register the supported languages. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/switch-application-language | 77114a7 | feat(shared): add LanguageSwitcher component. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/switch-application-language | 5cf51f4 | feat(shared): add FooterContent component. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/switch-application-language | fc6d059 | feat(shared): wire LanguageSwitcher and FooterContent into Layout. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/switch-application-language | a05f7a1 | feat(shared): translate Home, About and PageNotFound views. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/switch-application-language | 37e0be6 | feat: translate the bounded-context list views. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/switch-application-language | 5b4c68a | test(app): provide TranslateService in the App test. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/switch-application-language | aca7ee6 | test(app): provide TranslateService in the App test. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-customers | 7e999af | feat(shared): add BaseEntity interface. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-customers | c83f028 | feat(traceability): add Customer entity. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-customers | b4fd2fd | feat(shared): add BaseResponse and BaseResource. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-customers | 129a769 | feat(traceability): add customers API contract. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-customers | 3cc6020 | feat(shared): add BaseAssembler interface. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-customers | 351d7bb | feat(traceability): add CustomerAssembler. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-customers | 208dfad | feat(shared): add ErrorHandlingEnabledBaseType. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-customers | e6f815e | feat(shared): add BaseApiEndpoint. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-customers | a736236 | feat(traceability): add CustomersApiEndpoint. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-customers | 699ee5f | feat(shared): add BaseApi. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-customers | fef8e68 | feat(traceability): add TraceabilityApi and provide HttpClient. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-customers | bd86ba4 | feat(traceability): add customer translations in English. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-customers | 1cba4f8 | feat(traceability): add customer translations in Spanish. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-customers | 0316d0f | feat(traceability): add TraceabilityStore, customers only. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-customers | 2572edc | feat(shared): add BaseForm. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-customers | 7911cad | feat(traceability): fill in the CustomerList view with edit and delete actions. |  | 2026-09-29 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-customers | b721033 | feat(traceability): add CustomerForm view with create and edit modes. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-customers | 1a08bd9 | feat(traceability): add the create and edit customer routes. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-components | cccc695 | feat(traceability): add RecoveredComponent entity. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-components | a916606 | feat(traceability): add components API contract. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-components | 0894bb2 | feat(traceability): add ComponentAssembler. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-components | c9904d2 | feat(traceability): add ComponentsApiEndpoint. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-components | 4d22e8f | feat(traceability): add components to TraceabilityApi. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-components | fb0fb67 | feat(traceability): add component translations in English. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-components | dcf7d93 | feat(traceability): add component translations in Spanish. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-components | dee7cfc | feat(traceability): add components to TraceabilityStore. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-components | 5569505 | feat(traceability): full in the ComponentList view. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-components | 61e7959 | feat(traceability): add ComponentForm view with create and edit modes. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-components | 4d75eab | feat(traceability): add the create and edit component routes. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-components | c97f1d8 | feat(traceability): add the create and edit component routes. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-recuperations | 68284e7 | feat(traceability): add Recuperation entity. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-recuperations | 4740c08 | feat(traceability): add recuperations API contract. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-recuperations | 036b2b3 | feat(traceability): add RecuperationAssembler. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-recuperations | 41fdba4 | feat(traceability): add RecuperationsApiEndpoint. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-recuperations | 9a28f3a | feat(traceability): add recuperations to TraceabilityApi. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-recuperations | a391d64 | feat(traceability): add recuperation translations in English. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-recuperations | 1e7c614 | feat(traceability): add recuperation translations in Spanish. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-recuperations | 24c30e9 | feat(traceability): add recuperations to TraceabilityStore. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-recuperations | 8563ba3 | feat(traceability): fill in the RecuperationList view. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-recuperations | 3b1914b | feat(traceability): add RecuperationForm view with create and edit modes. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-recuperations | c66401c | feat(traceability): add the create and edit recuperation routes. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-hvof-systems | b97f777 | feat(equipment): add HvofSystem entity. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-hvof-systems | d22e8e1 | feat(equipment): add Controller entity. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-hvof-systems | 7299aa4 | feat(equipment): add hvof systems and controllers API contracts. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-hvof-systems | 3b56f45 | feat(equipment): add HvofSystemAssembler and ControllerAssembler. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-hvof-systems | 7b8c5f8 | feat(equipment): add HvofSystemsApiEndpoint and ControllersApiEndpoint. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-hvof-systems | faef005 | feat(equipment): add EquipmentApi. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-hvof-systems | f813662 | feat(equipment): add HVOF system and controller translations in English. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-hvof-systems | 20d65d7 | feat(equipment): add HVOF system and controller translations in Spanish. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-hvof-systems | 2f2aa67 | feat(equipment): add EquipmentStore, systems and controllers. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-hvof-systems | 30e90b9 | feat(equipment): fill in the HvofSystemList view. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-hvof-systems | ea0be7a | feat(equipment): add HvofSystemForm view with create and edit modes. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-hvof-systems | a6c04b0 | feat(equipment): add ControllerForm view. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-hvof-systems | f443178 | feat(equipment): add HvofSystemDetail view with the controllers tab. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-hvof-systems | 81c8632 | feat(equipment): add HVOF system and controller routes. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-hvof-subsystems | 8030450 | feat(equipment): add HvofSubsystem and HvofPart entities. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-hvof-subsystems | dc9d992 | feat(equipment): add subsystem and part contracts, assemblers and endpoints. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-hvof-subsystems | 4fe3e40 | feat(equipment): add subsystems and parts to EquipmentApi. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-hvof-subsystems | e2ac6e2 | feat(equipment): add subsystem and part translations. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-hvof-subsystems | 8cd941a | feat(equipment): add subsystems and parts to EquipmentStore. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-hvof-subsystems | 61ec034 | feat(equipment): add HvofSubsystemForm view. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-hvof-subsystems | 057fe7a | feat(equipment): add HvofPartForm view. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-hvof-subsystems | 3907ee0 | feat(equipment): add the subsystems tab to HvofSystemDetail. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-hvof-subsystems | 8cb2045 | feat(equipment): add subsystem and part routes. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-recipes | 00c3cb6 | feat(equipment): add Recipe entity. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-recipes | 87822fb | feat(equipment): add recipes contract, assembler, endpoint and API methods. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-recipes | ca5c10e | feat(equipment): add recipe translations. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-recipes | f6a801a | feat(equipment): add recipes to EquipmentStore. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-recipes | 58b245a | feat(equipment): add threshold order validator. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-recipes | 8df17a6 | feat(equipment): add RecipeForm view with applicabilities and parameter bands. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-recipes | b8ef137 | feat(equipment): add the recipes tab to HvofSystemDetail. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-recipes | acd58f3 | feat(equipment): add recipe routes. |  | 2026-09-30 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/start-spray-session | 5dbe789 | feat(process-monitoring): add SpraySession entity. |  | 2026-10-01 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/start-spray-session | 83d7ffa | feat(process-monitoring): add spray sessions contract, assembler and endpoint. |  | 2026-10-01 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/start-spray-session | 8f0777e | feat(process-monitoring): add ProcessMonitoringApi, sessions only. |  | 2026-10-01 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/start-spray-session | 9519793 | feat(process-monitoring): add spray session translations. |  | 2026-10-01 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/start-spray-session | 4ff39c3 | feat(process-monitoring): add ProcessMonitoringStore, sessions only. |  | 2026-10-01 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/start-spray-session | 22570df | feat(process-monitoring): fill in the SpraySessionList view. |  | 2026-10-01 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/start-spray-session | 0f71889 | feat(process-monitoring): add SpraySessionStart view. |  | 2026-10-01 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/start-spray-session | 61e294e | feat(process-monitoring): add spray session routes. |  | 2026-10-01 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/start-spray-session | dcc40e8 | feat(process-monitoring): add spray session routes. |  | 2026-10-01 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/monitor-live-readings | 9ef2f78 | feat(process-monitoring): add ProcessReading entity and band classifier. |  | 2026-10-01 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/monitor-live-readings | a59bfc5 | feat(process-monitoring): add process readings contract, assembler, endpoint and API methods. |  | 2026-10-01 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/monitor-live-readings | dcaa8c4 | feat(process-monitoring): add session detail translations. |  | 2026-10-01 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/monitor-live-readings | 7f07f3c | feat(process-monitoring): add readings, polling and band counts to ProcessMonitoringStore. |  | 2026-10-01 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/monitor-live-readings | 3d554d7 | feat(process-monitoring): add ParameterCard component. |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/monitor-live-readings | 4f8195b | feat(process-monitoring): add SpraySessionDetail view with live parameter cards. |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/monitor-live-readings | b3b072f | feat(process-monitoring): add the session detail route. |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/finish-spray-session | 2c3b6fc | feat(process-monitoring): add finish session translations. |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/finish-spray-session | e81ed06 | feat(process-monitoring): add completeSession and abortSession to ProcessMonitoringStore. |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/finish-spray-session | 029b312 | feat(process-monitoring): add AbortSessionDialog component. |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/finish-spray-session | 6928be6 | feat(process-monitoring): add complete and abort actions to SpraySessionDetail. |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/finish-spray-session | 351d8eb | chore: run changes and try db.json for spray sessions. |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/browse-session-history | 073c388 | feat(process-monitoring): add per-session deviation count. |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/browse-session-history | 049bf13 | feat(process-monitoring): add filters and deviation count to SpraySessionList. |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/browse-session-history | 51cd208 | fix: fix mat input module import. |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/register-a-new-organization | a28fde6 | feat(iam): add Organization, User and Role entities. |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/register-a-new-organization | 10d0abe | feat(iam): add SignUpCommand. |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/register-a-new-organization | db87e15 | feat(iam): add sign-up request, response and assembler. |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/register-a-new-organization | bcf51e1 | feat(iam): add sign up port with real and fake adapters. |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/register-a-new-organization | 7381a21 | feat(iam): add IamApi and provide the sign-up port. |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/register-a-new-organization | 5b212ab | feat(iam): add IAM translations. |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/register-a-new-organization | 11fa018 | feat(iam): add IamStore, sign-up only. |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/register-a-new-organization | 36841d1 | feat(iam): add SignUpForm view. |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/register-a-new-organization | a23d578 | feat(iam): add IAM routes and mount them in the application. |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/sign-in-and-manage-the-session | 82b9b04 | feat(iam): add SignInCommand. |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/sign-in-and-manage-the-session | 699f003 | feat(iam): add sign-in request, response, assembler and port. |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/sign-in-and-manage-the-session | 29e789b | feat(iam): add SignInApiEndpoint and FakeSignInApiEndpoint. |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/sign-in-and-manage-the-session | 935e83b | feat(iam): add sign-in to IamApi and provide the sign-in port. |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/sign-in-and-manage-the-session | 27e62fa | feat(iam): add session state, signIn and signOut to IamStore. |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/sign-in-and-manage-the-session | d0eda9f | feat(iam): add SignInForm view and route. |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/sign-in-and-manage-the-session | 7d6b4fa | feat(iam): protect the application routes. |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/sign-in-and-manage-the-session | 382d978 | feat(iam): add and register the iamInterceptor. |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/sign-in-and-manage-the-session | 0dd3078 | feat(iam): add AuthenticationSection component. |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/sign-in-and-manage-the-session | 4c71ee3 | feat(shared): filter the toolbar options by session and organization type. |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/sign-in-and-manage-the-session | 196e641 | feat(iam): inject iam store in stores and filter by organization id. |  | 2026-10-04 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/sign-in-and-manage-the-session | 515710c | refactor: take organization and operator from IamStore. |  | 2026-10-04 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/sign-in-and-manage-the-session | ce666f2 | test(app): provide HttpClient and the IAM ports in the App test. |  | 2026-10-04 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/sign-in-and-manage-the-session | 5be78dd | fix(iam): fix circular dependecy in iam store. |  | 2026-10-04 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-user-roles | 81df0fc | chore: add operations supervisor and procurement analyst roles to the fake API. |  | 2026-10-04 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-user-roles | c60b98d | feat(iam): add users and roles endpoints to IamApi. |  | 2026-10-04 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-user-roles | 6b376dc | feat(iam): add user and role translations. |  | 2026-10-04 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-user-roles | ec648ce | feat(iam): add users and roles to IamStore. |  | 2026-10-04 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-user-roles | 58e690f | feat(iam): add UserList and UserRoleForm views. |  | 2026-10-04 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/manage-user-roles | 6d02b3b | feat(iam): add user routes guarded by role and role-based access to equipment and sessions. |  | 2026-10-04 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/select-subscription-plan | bbdfd3a | feat(billing): add Plan and Subscription entities. |  | 2026-10-04 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/select-subscription-plan | 78d69d3 | feat(billing): add plans and subscriptions infrastructure and BillingApi. |  | 2026-10-04 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/select-subscription-plan | 2414b07 | feat(billing): add billing translations. |  | 2026-10-04 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/select-subscription-plan | 648e1e7 | feat(billing): add BillingStore. |  | 2026-10-04 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/select-subscription-plan | ba35ec0 | feat(billing): add PlanSelection and SubscriptionDetail views. |  | 2026-10-04 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | feature/select-subscription-plan | 10f69f8 | feat(billing): add billing routes and the subscription toolbar option. |  | 2026-10-04 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | release/1.0.0 | d87b56b | chore(release): 1.0.0. |  | 2026-10-04 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | release/1.0.1 | 1abc987 | feat(environment): point production at the deployed mock API and keep fake IAM adapters. |  | 2026-10-04 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | release/1.0.1 | a5b244f | chore: add Azure Static Web Apps SPA fallback rule. |  | 2026-10-04 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | release/1.0.1 | b72dafd | chore(release): 1.0.1. |  | 2026-10-04 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp | main | b7b1539 | Add or update the Azure App Service build and deployment workflow config |  | 2026-10-04 |

**Fake API — `reliant-platform-mock`**

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-platform-mock | main | 71e588f | chore: add the mock API as its  own deployable project. |  | 2026-10-04 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-platform-mock | main | 0c2f6cb | Add or update the Azure App Service build and deployment workflow config |  | 2026-10-04 |

**Landing Page — `reliant-website`**

En el repositorio `reliant-website` se integró la internacionalización del Landing Page en la rama `feature/landing-i18n`: el texto de cada sección se carga en inglés o español según el selector de idioma, que recuerda la elección del visitante.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-website | feature/landing-i18n | 9edfcb8 | feat(i18n): add English and Spanish internationalization |  | 2026-10-05 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-website | feature/landing-i18n | e5b9c15 | fix(i18n): align language switcher in legal page headers |  | 2026-10-05 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-website | feature/landing-i18n | 247c677 | docs(i18n): document internationalization support |  | 2026-10-05 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-website | develop | 303d033 | chore(merge): integrate feature/landing-i18n into develop |  | 2026-10-05 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-website | main | c3ece13 | chore(merge): integrate develop into main |  | 2026-10-05 |


**Informe — `reliant-report`**

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | main | ab75064 | Fix duplicate participant entry in README | Removed duplicate entry for Scarlet Josefina Rivera Aguilar. | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | main | d2cb360 | Remove Yopla's profile from README | Removed Jonathan Alberto Yopla Romero's profile from the README. | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | main | 8a95d2d | Fix participant details for Mario Alonso Fernández |  | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | main | 153954d | Update README to remove student entries | Removed two student entries from the list. | 2026-10-02 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | develop | 9c4d280 | chore: add evidence images of basic forms and lists. |  | 2026-10-04 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | feature/tb1-cover | ec5492c | docs(cover): remove withdrawn members from cover and team profiles and fix asset paths. |  | 2026-10-05 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | feature/tb1-student-outcome | f0b5b6e | docs(student-outcome): remove withdrawn members and add tb1 actions. |  | 2026-10-05 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | feature/tb1-user-stories | 1cbddfc | docs(requirements): add us65 to us67, us22 scenario 3 and the product backlog. |  | 2026-10-05 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | feature/tb1-class-diagrams | 569d437 | docs(design): document the report widget chart type in class and database diagrams. |  | 2026-10-05 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | feature/tb1-deployment-configuration | 5263457 | docs(deployment): describe the azure app service deployment configuration. |  | 2026-10-05 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | feature/tb1-sprint-planning | e2762f3 | docs(sprint-2): add sprint planning 2 and aspect leaders and collaborators. |  | 2026-10-05 |
| upc-pre-202620-1asi0729-7753-innovacorp/reliant-report | feature/tb1-sprint-backlog | 685bdd4 | docs(sprint-2): add sprint backlog 2 and the trello board tasks. |  | 2026-10-05 |

#### 5.2.2.5. Execution Evidence for Sprint Review.

Al cierre del Sprint 2, la Frontend Web Application de Reliant permite a un Recuperation Supplier registrar su organización e iniciar sesión, gestionar sus clientes, componentes y órdenes de recuperación, registrar su sistema HVOF con controladores, subsistemas, partes y recetas con bandas de umbral, y ejecutar una sesión de rociado de extremo a extremo: iniciarla, seguir sus lecturas clasificadas por banda, completarla o abortarla y consultarla luego en el historial. El administrador de la organización gestiona además los roles de sus usuarios y su plan de suscripción, y toda la interfaz está disponible en español e inglés.

Las capturas siguientes se tomaron ejecutando la versión 1.0.1 en el entorno local de desarrollo (`ng serve` contra el fake API en json-server con los mismos datos de `db.json`), con el usuario administrador de la organización de prueba. En el entorno local la vista de una sesión activa muestra además el botón "Simular lectura", que solo existe en desarrollo para generar lecturas sin el gateway del PLC. La sección 5.2.2.7 muestra la misma aplicación desplegada en Azure App Service.

URL de la aplicación desplegada: https://reliant-web-application-hsa3asb7axaph6hf.chilecentral-01.azurewebsites.net

Video de demostración del prototipo y navegación del producto: https://drive.google.com/file/d/1zf1c5jWL4qMQMxFodapUbAed3S3XQiYO/view?usp=sharing

| Feature · User Story | Evidencia | Descripción |
|---|---|---|
| F13 register-a-new-organization · US01 | <img src="assets/img/5.chapter-v/5.2.2.5-sign-up.png" width="480"> | Registro de una nueva organización: el administrador indica el tipo de organización (Recuperation Supplier o Asset Owner) y sus datos de acceso. |
| F14 sign-in-and-manage-the-session · US02 | <img src="assets/img/5.chapter-v/5.2.2.5-sign-in.png" width="480"> | Inicio de sesión con correo y contraseña. En el Sprint 2 la autenticación se resuelve con los adapters fake contra las colecciones `/users` y `/organizations` del fake API. |
| F1 navigate-the-application · F14 · US65 · US67 | <img src="assets/img/5.chapter-v/5.2.2.5-user-menu.png" width="480"> | Vista de inicio después de iniciar sesión: la barra de navegación muestra solo las opciones de un Recuperation Supplier con rol administrador, y el menú de la cuenta presenta el correo, el tipo de organización y la opción de salir. |
| F3 manage-customers · US13 | <img src="assets/img/5.chapter-v/5.2.2.5-customers.png" width="480"> | Clientes de la organización con sus acciones de edición y eliminación. |
| F4 manage-components · US14 | <img src="assets/img/5.chapter-v/5.2.2.5-components.png" width="480"> | Componentes recibidos con su número de serie, part number, tipo, modelo de máquina, cliente y PCR objetivo. |
| F5 manage-recuperations · US15 | <img src="assets/img/5.chapter-v/5.2.2.5-recuperations.png" width="480"> | Órdenes de recuperación con su WO y OF, componente, cliente y estado. |
| F6 manage-hvof-systems · US07 | <img src="assets/img/5.chapter-v/5.2.2.5-hvof-systems-es.png" width="480"> | Sistemas HVOF de la organización (HVOF-01, Oerlikon Metco MultiCoat / Diamond Jet 2700). |
| F6 manage-hvof-systems · US07 | <img src="assets/img/5.chapter-v/5.2.2.5-hvof-system-detail.png" width="480"> | Detalle del sistema HVOF con la pestaña de controladores. |
| F7 manage-hvof-subsystems · US08 · US53 | <img src="assets/img/5.chapter-v/5.2.2.5-hvof-subsystems.png" width="480"> | Subsistemas del sistema HVOF y sus partes. |
| F8 manage-recipes · US54 | <img src="assets/img/5.chapter-v/5.2.2.5-recipes.png" width="480"> | Recetas del sistema HVOF: receta 12, WC-10Co-4Cr sobre vástago hidráulico, con nueve parámetros. |
| F8 manage-recipes · US54 | <img src="assets/img/5.chapter-v/5.2.2.5-recipe-form.png" width="480"> | Edición de la receta con sus componentes aplicables y las bandas de umbral de cada parámetro (parada, advertencia, nominal y setpoint). |
| F9 start-spray-session · US19 | <img src="assets/img/5.chapter-v/5.2.2.5-spray-session-start.png" width="480"> | Inicio de una sesión de rociado: se elige el sistema HVOF, la orden de recuperación y una receta activa del sistema. |
| F10 monitor-live-readings · US21 · US22 | <img src="assets/img/5.chapter-v/5.2.2.5-spray-session-readings.png" width="480"> | Lecturas de la sesión 3: último valor de cada parámetro con su banda respecto a la receta, conteo de lecturas por banda y hora de la última actualización. |
| F10 monitor-live-readings · F11 finish-spray-session · US22 · US23 | <img src="assets/img/5.chapter-v/5.2.2.5-spray-session-active.png" width="480"> | Sesión activa: la vista se actualiza periódicamente y ofrece las acciones de completar y abortar la sesión. |
| F11 finish-spray-session · US23 | <img src="assets/img/5.chapter-v/5.2.2.5-abort-session-dialog.png" width="480"> | Diálogo para abortar una sesión indicando el motivo. |
| F12 browse-session-history · US24 | <img src="assets/img/5.chapter-v/5.2.2.5-spray-session-history.png" width="480"> | Historial de sesiones con filtros por sistema HVOF, orden y rango de fechas, estado de cada sesión y número de desviaciones. |
| F15 manage-user-roles · US03 | <img src="assets/img/5.chapter-v/5.2.2.5-users.png" width="480"> | Usuarios de la organización con sus roles. |
| F15 manage-user-roles · US03 · US04 | <img src="assets/img/5.chapter-v/5.2.2.5-user-roles.png" width="480"> | Asignación de roles a un usuario de la organización. |
| F16 select-subscription-plan · US05 | <img src="assets/img/5.chapter-v/5.2.2.5-plans.png" width="480"> | Selección de plan: solo se habilita el plan que corresponde al tipo de organización. |
| F16 select-subscription-plan · US06 | <img src="assets/img/5.chapter-v/5.2.2.5-subscription.png" width="480"> | Estado y vigencia de la suscripción de la organización. |
| F2 switch-application-language · US66 | <img src="assets/img/5.chapter-v/5.2.2.5-hvof-systems-en.png" width="480"> | La misma vista de sistemas HVOF después de cambiar el idioma a inglés con el selector EN / ES. |
| F1 navigate-the-application · US65 | <img src="assets/img/5.chapter-v/5.2.2.5-page-not-found.png" width="480"> | Vista de recurso no encontrado con la opción de volver al inicio. |

#### 5.2.2.6. Services Documentation Evidence for Sprint Review.

En el Sprint 2 el equipo no desarrolló Web Services propios: el RESTful API en Spring Boot se construyó en el Sprint 3. Para que la Frontend Web Application trabaje contra un API real desde el primer día, se publicó un fake API con json-server 0.17.4 en el repositorio `reliant-platform-mock`, desplegado en Azure App Service. El fake API expone cada colección de `db.json` como recurso REST bajo el prefijo `/api/v1`, con soporte para los verbos GET, POST, PUT, PATCH y DELETE, filtros por cualquier atributo (`?organizationId=1`) y ordenamiento (`_sort`, `_order`). Además expone `GET /api/v1/health` para verificar el servicio.

URL base: `https://reliant-mockapi-ajh4eqgkf7hxg2fx.eastus-01.azurewebsites.net/api/v1`

El archivo `db.json` contiene 34 colecciones que reproducen un caso de recuperación de un proveedor de recubrimiento HVOF y su cliente minero: el sistema HVOF-01 con su controlador CompactLogix, subsistemas, partes y mapeo de tags; la receta 12 (WC-10Co-4Cr sobre vástago hidráulico) con nueve parámetros; tres órdenes de recuperación; sesiones de rociado de setiembre de 2026 terminadas como abortada, completada e interrumpida, con sus pasadas de rociado y lecturas de proceso; y usuarios con los roles de administrador, ingeniero de calidad, supervisor de mantenimiento, operador HVOF e ingeniero de confiabilidad. Las colecciones de Fault Diagnosis, Notifications y Reporting ya están cargadas, pero la Web Application del Sprint 2 aún no las consume.

La tabla siguiente lista los endpoints que consume la Web Application, agrupados por bounded context. Los nombres de colección conservan el formato camelCase de json-server; en los Web Services se publicarán en kebab-case según la convención de 5.1.3 (por ejemplo, `/api/v1/hvof-systems`).

| Bounded Context | Verbo HTTP | Endpoint (`/api/v1` + ruta) | Uso en la Web Application | Parámetros de consulta |
|---|---|---|---|---|
| IAM | POST | `/organizations` | Registro de la organización (adapter `FakeSignUpApiEndpoint`) | — |
| IAM | POST | `/users` | Registro del administrador de la organización recién creada (adapter `FakeSignUpApiEndpoint`) | — |
| IAM | GET | `/users` | Inicio de sesión (adapter `FakeSignInApiEndpoint`) y lista de usuarios de la organización | `email`, `password` · `organizationId` |
| IAM | GET | `/organizations/{id}` | Tipo de la organización del usuario que inicia sesión | — |
| IAM | PATCH | `/users/{id}` | Asignación de roles a un usuario (`roleIds`) | — |
| IAM | GET | `/roles` | Catálogo de roles | — |
| Billing | GET | `/plans` | Planes disponibles (Operator y Asset Owner) | — |
| Billing | GET | `/subscriptions` | Suscripción de la organización | `organizationId` |
| Billing | POST | `/subscriptions` | Selección de plan | — |
| Traceability | GET | `/customers` | Clientes del Recuperation Supplier | `supplierOrganizationId` |
| Traceability | GET · POST · PUT · DELETE | `/customers · /customers/{id}` | Consulta, registro, edición y eliminación de clientes | — |
| Traceability | GET · POST · PUT | `/components · /components/{id}` | Consulta, registro y edición de componentes | — |
| Traceability | GET · POST · PUT | `/recuperations · /recuperations/{id}` | Consulta, registro y edición de órdenes de recuperación | `supplierOrganizationId` |
| Equipment | GET · POST · PUT | `/hvofSystems · /hvofSystems/{id}` | Consulta, registro y edición de sistemas HVOF | `organizationId` |
| Equipment | GET · POST · PUT | `/controllers · /controllers/{id}` | Controladores de un sistema HVOF | `hvofSystemId` |
| Equipment | GET · POST · PUT | `/hvofSubsystems · /hvofSubsystems/{id}` | Subsistemas de un sistema HVOF | — |
| Equipment | GET · POST · DELETE | `/hvofParts · /hvofParts/{id}` | Partes de un subsistema | — |
| Equipment | GET · POST · PUT | `/recipes · /recipes/{id}` | Recetas con componentes aplicables y bandas de umbral | — |
| Process Monitoring | GET · POST | `/spraySessions · /spraySessions/{id}` | Historial, detalle e inicio de sesiones de rociado | — |
| Process Monitoring | PATCH | `/spraySessions/{id}` | Completar o abortar una sesión (`status`, `endedAt`, `abortReason`) | — |
| Process Monitoring | GET | `/processReadings` | Lecturas de una sesión, ordenadas en el tiempo, y conteo de desviaciones | `spraySessionId`, `_sort=epochMillis`, `_order=asc` · `band` |
| Process Monitoring | POST | `/processReadings` | Lectura simulada (solo en el entorno de desarrollo) | — |

**Ejemplo 1 — Consulta de los clientes de un Recuperation Supplier**

```http
GET /api/v1/customers?supplierOrganizationId=1
```

Respuesta `200 OK` (primer elemento):

```json
[
  {
    "id": 1,
    "supplierOrganizationId": 1,
    "linkedAssetOwnerOrganizationId": 2,
    "legalName": "Sociedad Minera Cerro Verde S.A.A.",
    "ruc": "20170072465",
    "mineSite": "Cerro Verde - Arequipa"
  }
]
```

**Ejemplo 2 — Inicio de una sesión de rociado**

```http
POST /api/v1/spraySessions
Content-Type: application/json
```

```json
{
  "hvofSystemId": 1,
  "recuperationId": 3,
  "operatorId": 4,
  "recipeNumber": 12,
  "startedAt": "2026-10-02T23:49:41.144Z",
  "endedAt": null,
  "timeZone": "America/Lima",
  "status": "active",
  "abortReason": null
}
```

Respuesta `201 Created`: el mismo recurso con el identificador asignado (`"id": 5`).

**Ejemplo 3 — Lecturas de proceso de una sesión**

```http
GET /api/v1/processReadings?spraySessionId=1&_sort=epochMillis&_order=asc
```

Respuesta `200 OK` (primer elemento):

```json
[
  {
    "id": 1,
    "spraySessionId": 1,
    "epochMillis": 1788918823000,
    "plcClockOffsetMillis": 0,
    "tagPath": "FuelGas.Flow.Actual",
    "parameter": "fuel_gas_flow",
    "subsystemId": 1,
    "partId": 1,
    "value": 14.1,
    "unitSymbol": "SCFH",
    "unitCategory": "flow",
    "band": "shutdown",
    "derived": false,
    "mappingPending": false
  }
]
```

**Ejemplo 4 — Aborto de una sesión de rociado**

```http
PATCH /api/v1/spraySessions/{id}
Content-Type: application/json
```

```json
{
  "status": "aborted",
  "endedAt": "<fecha y hora de cierre>",
  "abortReason": "<motivo seleccionado>"
}
```

Respuesta `200 OK`: la sesión con los atributos actualizados.

La documentación OpenAPI con Swagger UI (springdoc) se publicó en el Sprint 3, junto con los Web Services en Spring Boot que reemplazaron al fake API. En ese momento la Web Application cambiará `useFakeIam` a `false` para usar los endpoints `POST /api/v1/authentication/sign-up` y `POST /api/v1/authentication/sign-in` descritos en las Technical Stories TS01 y TS02.

#### 5.2.2.7. Software Deployment Evidence for Sprint Review.

En el Sprint 2 se desplegaron en Microsoft Azure App Service el fake API y la Frontend Web Application, ambos con despliegue continuo desde GitHub Actions. La configuración resultante se describe en la sección 5.1.4; a continuación se narran los pasos tal como se ejecutaron el 4 de octubre de 2026, incluidos los problemas encontrados y cómo se resolvieron.

| Producto | URL pública |
|---|---|
| Fake API (`reliant-platform-mock`) | https://reliant-mockapi-ajh4eqgkf7hxg2fx.eastus-01.azurewebsites.net/api/v1 |
| Frontend Web Application (`reliant-webapp`, versión 1.0.1) | https://reliant-web-application-hsa3asb7axaph6hf.chilecentral-01.azurewebsites.net |
| Landing Page (`reliant-website`) | https://upc-pre-202620-1asi0729-7753-innovacorp.github.io/reliant-website/ |

**Paso 1. Separar el fake API en su propio repositorio.** Durante el desarrollo, el fake API vivía dentro de `reliant-webapp` (carpeta `server/`, ejecutada con `json-server --watch db.json --routes routes.json`). Para desplegarlo como servicio independiente se creó el repositorio `reliant-platform-mock` (commit `71e588f`, "chore: add the mock API as its own deployable project."), con las clases `MockApiServer` y `MockApiServerConfig`, el punto de entrada `server.js` y el script `npm start`.

**Paso 2. Crear el Web App del fake API.** En Azure Portal se creó el Web App `reliant-mockapi` (Linux, Node 24 LTS) en el grupo de recursos `reliant-rg`. El primer intento falló porque la suscripción de estudiante solo permite crear recursos en un conjunto de regiones, por lo que se eligió una región permitida. Se usó el plan Basic B1, porque el plan gratuito F1 no permitía habilitar el despliegue continuo con GitHub Actions.


**Paso 3. Conectar GitHub Actions al fake API.** Desde Deployment Center se conectó el repositorio `reliant-platform-mock` y la rama `main`. Azure agregó el workflow `main_reliant-mockapi.yml` (commit `0c2f6cb`) y su primera ejecución, "Build and deploy Node.js app to Azure Web App - reliant-mockapi #1", terminó correctamente en 1 min 44 s.

<p align="center"><img src="assets/img/5.chapter-v/5.2.2.7-github-actions-mock.png" alt="GitHub Actions del fake API" width="720"></p>

El fake API desplegado responde con las colecciones de `db.json`; por ejemplo, `GET /api/v1/components`:

<p align="center"><img src="assets/img/5.chapter-v/5.2.2.7-mock-api-components.png" alt="Colección components del fake API desplegado" width="720"></p>

**Paso 4. Preparar el release de la Web Application.** Se cerró el release `1.0.0` con Git Flow y, en el release `1.0.1`, se apuntó el entorno de producción al fake API desplegado manteniendo los adapters fake de IAM (commit `1abc987`). Las ramas `main` y `develop` y la etiqueta `1.0.0` quedaron publicadas en GitHub:

<p align="center"><img src="assets/img/5.chapter-v/5.2.2.7-webapp-branches.png" alt="Ramas principales de reliant-webapp" width="720"></p>

<p align="center"><img src="assets/img/5.chapter-v/5.2.2.7-webapp-tags.png" alt="Etiqueta 1.0.0 de reliant-webapp" width="720"></p>

**Paso 5. Intento con Azure Static Web Apps.** Como la Web Application es una SPA estática, primero se intentó publicarla con Azure Static Web Apps; para ello el release `1.0.1` incluyó el archivo `public/staticwebapp.config.json` con la regla de fallback a `index.html` (commit `a5b244f`). La creación del recurso fue rechazada por la política de la suscripción de estudiante (`RequestDisallowedByAzure`), por lo que se optó por un segundo Web App de App Service y el archivo quedó sin uso.


**Paso 6. Crear el Web App de la Frontend Web Application y conectar GitHub Actions.** Se creó el Web App `reliant-web-application` (Linux, Node 24 LTS) en `reliant-rg` y se conectó desde Deployment Center al repositorio `reliant-webapp`, rama `main`. Azure agregó el workflow `main_reliant-web-application.yml` (commit `b7b1539`), que construye la aplicación con `npm run build` y publica el resultado; su primera ejecución terminó correctamente.

<p align="center"><img src="assets/img/5.chapter-v/5.2.2.7-github-actions-webapp.png" alt="GitHub Actions de la Web Application" width="720"></p>

**Paso 7. Configurar el Startup Command.** Con el despliegue terminado, el sitio respondía `503 Service Unavailable`: App Service no tenía un proceso que sirviera los archivos estáticos generados por Angular.

<p align="center"><img src="assets/img/5.chapter-v/5.2.2.7-webapp-503.png" alt="Respuesta 503 antes de configurar el Startup Command" width="720"></p>

Se configuró en Configuration → General settings el Startup Command siguiente, para que PM2 sirva el build como Single Page Application y redirija cualquier ruta a `index.html`:

```bash
pm2 serve /home/site/wwwroot/dist/reliant-webapp/browser --no-daemon --spa
```


**Paso 8. Verificar la aplicación desplegada.** Tras reiniciar el Web App, la aplicación respondió en su URL pública, incluida la carga directa de la ruta `/equipment/hvof-systems`, en inglés y en español:

<p align="center"><img src="assets/img/5.chapter-v/5.2.2.7-webapp-deployed-en.png" alt="Web Application desplegada en inglés" width="720"></p>

<p align="center"><img src="assets/img/5.chapter-v/5.2.2.7-webapp-deployed-es.png" alt="Web Application desplegada en español" width="720"></p>

Las herramientas de desarrollo del navegador muestran que la aplicación desplegada consume las colecciones del fake API en Azure (`hvofSystems`, `controllers`, `hvofSubsystems`, `hvofParts`, `recipes`):

<p align="center"><img src="assets/img/5.chapter-v/5.2.2.7-webapp-requests-to-mock-api.png" alt="Solicitudes de la Web Application al fake API desplegado" width="720"></p>

#### 5.2.2.8. Team Collaboration Insights during Sprint.

Durante el Sprint 2 el trabajo se distribuyó según la matriz LACX de la sección 5.2.2.2. Navarro Aldoradin, Carolina Celeste lideró los seis aspectos de la Frontend Web Application y desarrolló la totalidad del repositorio `reliant-webapp`: los 171 commits sin merge de las 16 ramas `feature/*` y de los releases `1.0.0` y `1.0.1`. También creó y desplegó el repositorio `reliant-platform-mock`. Fernandez Seer, Mario Alonso lideró el aspecto Landing Page i18n e implementó la internacionalización del Landing Page en la rama `feature/landing-i18n` de `reliant-website`, que Navarro Aldoradin, Carolina Celeste revisó, ajustó e integró en `develop` y `main`. Rivera Aguilar, Scarlet Josefina lideró el aspecto Landing Page Design; a la fecha de este informe, el repositorio `reliant-website` no registra commits de ese aspecto. En el repositorio del informe, además de las secciones del Sprint 2, Rivera Aguilar, Scarlet Josefina registró el 2 de octubre de 2026 las correcciones de los perfiles de integrantes en la rama `main`.

La tabla resume las contribuciones de los integrantes actuales del equipo registradas por GitHub en cada repositorio de la organización (Insights → Contributors, contribuciones acumuladas a la fecha de redacción):

| Repositorio | Contribuidor (usuario de GitHub) | Commits |
|---|---|---|
| `reliant-webapp` | genixmvp | 192 |
| `reliant-platform-mock` | genixmvp | 2 |
| `reliant-report` | genixmvp | 137 |
| `reliant-report` | scarletriveraaguilar-spec | 60 |
| `reliant-report` | MrBaru | 1 |
| `reliant-website` | genixmvp | 4 |
| `reliant-website` | MrBaru | 1 |

La concentración del desarrollo de la Web Application en una sola integrante es el principal riesgo de colaboración identificado en este Sprint. Para el Sprint 3 se recomienda distribuir los bounded contexts de los Web Services entre los tres integrantes y mantener el flujo de Git Flow con una rama `feature/*` por historia, de modo que la contribución de cada integrante quede registrada en los repositorios.


### 5.2.3. Sprint 3

#### 5.2.3.1. Sprint Planning 3.

El Sprint 3 tuvo como objetivo publicar la primera versión de los Web Services de Reliant (RESTful API en Spring Boot, repositorio `reliant-platform`), conectar la Frontend Web Application a ese API en reemplazo del fake API del Sprint 2 y entregar una nueva versión del Landing Page con la identidad visual definitiva de InnovaCorp. El alcance de los Web Services se acotó a los seis bounded contexts que sostienen el flujo de extremo a extremo de un Recuperation Supplier: IAM, Equipment, Traceability, Process Monitoring, Fault Diagnosis y Reporting; Billing y Notifications se mantienen en el backlog para el Sprint 4. En la Web Application el Sprint agregó el diagnóstico de fallas, el análisis de sesión, el constructor de plantillas de reporte con generación de PDF, el tablero de operaciones con indicadores en vivo y un Quick Start que aprovisiona una planta de demostración con un clic.

| Sprint # | Sprint 3 |
|---|---|
| **Sprint Planning Background** | |
| Date | 2026-10-26 |
| Time | 08:00 PM – 09:30 PM (GMT-5) |
| Location | Reunión virtual en Microsoft Teams |
| Prepared By | Navarro Aldoradin, Carolina Celeste |
| Attendees (to planning meeting) | Navarro Aldoradin, Carolina Celeste / Rivera Aguilar, Scarlet Josefina / Fernandez Seer, Mario Alonso |
| Sprint 2 Review Summary | En el Sprint 2 se publicó la Frontend Web Application 1.0.1 en Azure App Service, conectada al fake API `reliant-mockapi`, con 16 features sobre los bounded contexts IAM, Billing, Equipment, Traceability y Process Monitoring. El cambio de estado de un sistema HVOF (US12) y las historias del segmento Asset Owner se completaron en el Sprint 4, y el reemplazo de los adapters fake de IAM por la autenticación real en el Sprint 3. |
| Sprint 2 Retrospective Summary | Lo que funcionó: la organización por bounded context y por capas permitió avanzar en paralelo y dejó listos los contratos que ahora implementan los Web Services. Lo que se debe mejorar: el desarrollo de la Web Application se concentró en una sola integrante y el Landing Page no registró commits de diseño; para el Sprint 3 se acordó repartir los bounded contexts del backend y las vistas nuevas entre los tres integrantes, con una rama `feature/*` por historia. |
| **Sprint Goal & User Stories** | |
| Sprint 3 Goal | Nuestro foco está en que la información de cada recuperación quede guardada de forma permanente y respaldada: cuando un parámetro del proceso se salga de la banda de calidad, Reliant debe abrir el caso de falla por sí solo y el proveedor debe poder emitir el reporte de calidad de esa sesión. Creemos que esto convierte la trazabilidad en una evidencia verificable para el proveedor y para su cliente minero. Esto quedará confirmado cuando un proveedor registre su operación, ejecute una sesión de rociado real, vea el caso de falla abierto automáticamente y entregue el reporte de calidad generado por la plataforma. |
| Sprint 3 Velocity | 139 |
| Sum of Story Points | 139 (35 User Stories: 27 de los Web Services, 4 de la Web Application y 4 del Landing Page, según los Story Points de la sección 3.3) |

#### 5.2.3.2. Aspect Leaders and Collaborators.

La matriz LACX del Sprint 3 distribuye los bounded contexts de los Web Services y los frentes de la Web Application y del Landing Page entre los tres integrantes. Los aspectos de los Web Services corresponden a los bounded contexts implementados en `reliant-platform`; los aspectos de la Web Application agrupan las vistas nuevas de `reliant-webapp`; y el aspecto Landing Page Redesign corresponde a la versión 3.0.0 de `reliant-website`.

Leyenda: **L** = Leader, **C** = Collaborator, **–** = sin participación; **WS** = Web Services (`reliant-platform`), **WA** = Web Application (`reliant-webapp`), **LP** = Landing Page (`reliant-website`).

| Team Member (Last Name, First Name) | GitHub Username | IAM & Security (WS) | Equipment (WS) | Traceability (WS) | Process Monitoring (WS) | Fault Diagnosis (WS) | Reporting (WS) | Platform Integration & Deployment | Dashboard, Theme & Charts (WA) | Session Reports & CSV Export (WA) | Fault Diagnosis, Reporting & Quick Start (WA) | Landing Page Redesign (LP) |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Navarro Aldoradin, Carolina Celeste | genixmvp | L | C | L | L | L | L | L | C | C | L | L |
| Rivera Aguilar, Scarlet Josefina | scarletriveraaguilar-spec | – | L | – | – | – | – | C | L | – | – | C |
| Fernandez Seer, Mario Alonso | MrBaru | – | – | – | C | – | – | – | – | L | – | – |

#### 5.2.3.3. Sprint Backlog 3.

El Sprint Backlog 3 descompone las User Stories del Sprint en tareas de implementación. En los Web Services cada bounded context se construyó en su rama `feature/*` siguiendo las capas de Domain-Driven Design: agregado y value objects del dominio con sus commands, queries y eventos; command y query services de la capa de aplicación; entidades de persistencia, assemblers y repositorios JPA en infraestructura; y controladores REST con resources, assemblers y claves de mensajes localizadas en interfaces. En la Web Application cada feature agrega el modelo, el endpoint, el store y las vistas de su bounded context.

El tablero del Sprint 3 se gestiona en Trello con las listas To-do, In Progress, To Review y Done: [https://trello.com/b/aDFKmtGp/reliant-product-backlog](https://trello.com/b/aDFKmtGp/reliant-product-backlog) (lista Sprint 3).

| Sprint # | Sprint 3 | | | | | | |
|---|---|---|---|---|---|---|---|
| **User Story Id** | **User Story Title** | **Work-Item / Task Id** | **Title** | **Description** | **Estimation (Hours)** | **Assigned To** | **Status (To-do / In-Process / To-Review / Done)** |
| US01 | Registro de organización | T101 | Set up the Spring Boot project | Create the `reliant-platform` project with Spring Boot 4, Spring Data JPA, Validation, springdoc OpenAPI, the `dev`/`prod` profiles driven by environment variables and the snake-case pluralized naming strategy. | 4 | Navarro Aldoradin, Carolina Celeste | Done |
| US01 | Registro de organización | T102 | Implement the IAM domain model | Add the Organization, User and Role aggregates with the Ruc, EmailAddress and OrganizationType value objects, the sign-up and seed-roles commands and the repository contracts. | 4 | Navarro Aldoradin, Carolina Celeste | Done |
| US01 | Registro de organización | T103 | Implement sign-up | Add the user command service with BCrypt hashing, role seeding on startup, the JPA persistence entities and the `POST /api/v1/users` endpoint with localized messages. | 4 | Navarro Aldoradin, Carolina Celeste | Done |
| US02 | Inicio de sesión | T104 | Implement sign-in with JWT | Add the JWT token service, the sign-in command handling and the `POST /api/v1/tokens` and `GET /api/v1/users/me` endpoints. | 4 | Navarro Aldoradin, Carolina Celeste | Done |
| US04 | Restricción de acceso por rol | T105 | Secure the API with Spring Security | Add the bearer authorization filter, the user details service, the web security configuration, the 403 problem detail and the bearer scheme in OpenAPI. | 4 | Navarro Aldoradin, Carolina Celeste | Done |
| US03 | Asignación de roles | T106 | Implement users and roles endpoints | Add the user query service, the assign-roles command and the `GET /users`, `GET /users/{id}`, `PUT /users/{id}/roles` and `GET /roles` endpoints restricted to administrators. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US07 | Registro de sistema HVOF y sus controladores | T107 | Implement the HVOF system aggregate | Add the HvofSystem aggregate with its code, fuel type and status value objects, the register command and the query service. | 4 | Navarro Aldoradin, Carolina Celeste | Done |
| US07 | Registro de sistema HVOF y sus controladores | T108 | Expose HVOF systems endpoints | Add the `POST/GET /hvof-systems` and `GET /hvof-systems/{id}` endpoints with resources, assemblers and the Accept-Language header in OpenAPI. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US07 | Registro de sistema HVOF y sus controladores | T109 | Implement controllers | Add the Controller entity with its network endpoint embeddable, persistence and the `POST/GET /hvof-systems/{id}/controllers` sub-resource. | 4 | Rivera Aguilar, Scarlet Josefina | Done |
| US08 | Registro de subsistemas del sistema HVOF | T110 | Implement subsystems | Add the HvofSubsystem entity, its persistence and the `POST/GET /hvof-systems/{id}/subsystems` sub-resource, with domain tests. | 4 | Rivera Aguilar, Scarlet Josefina | Done |
| US54 | Definición de recetas con bandas de umbral y componentes aplicables | T111 | Implement the Recipe aggregate | Add the Recipe aggregate with RecipeParameter, the ParameterBands, Unit and Status value objects, the applicability rules, events, commands, queries and repository port. | 6 | Rivera Aguilar, Scarlet Josefina | Done |
| US54 | Definición de recetas con bandas de umbral y componentes aplicables | T112 | Expose recipes endpoints | Add the recipe persistence, command and query services and the `POST/GET /recipes`, `GET /recipes/{id}` and `PATCH /recipes/{id}/publication` endpoints. | 5 | Rivera Aguilar, Scarlet Josefina | Done |
| US54 | Definición de recetas con bandas de umbral y componentes aplicables | T113 | Add the Equipment context facade | Expose recipe band snapshots and HVOF system lookups to the other bounded contexts through an anti-corruption layer. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US13 | Registro de cliente | T114 | Implement customers | Add the Customer aggregate, persistence, command and query services and the `POST/GET/PUT /customers` endpoints. | 4 | Navarro Aldoradin, Carolina Celeste | Done |
| US14 | Registro de componente recibido | T115 | Implement recovered components | Add the RecoveredComponent aggregate, persistence, services and the `POST/GET /components?customerId=` endpoints. | 4 | Navarro Aldoradin, Carolina Celeste | Done |
| US15 | Registro de orden de recuperación | T116 | Implement recuperations | Add the Recuperation aggregate with its status transitions and linked sessions, persistence, services and the `POST/GET /recuperations` endpoints. | 5 | Navarro Aldoradin, Carolina Celeste | Done |
| US18 | Cierre y entrega de orden | T117 | Complete a recuperation | Add the completion command and the `PATCH /recuperations/{id}/completion` endpoint, and the Traceability context facade. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US19 | Inicio de sesión de rociado | T118 | Implement the SpraySession aggregate | Add the SpraySession aggregate with the frozen recipe bands, passes, readings, commands, queries and events. | 6 | Navarro Aldoradin, Carolina Celeste | Done |
| US20 | Ingesta automática de lecturas | T119 | Ingest readings | Add the readings persistence and the `POST/GET /spray-sessions/{id}/readings` endpoints that accept batches of readings from the gateway or the simulator. | 4 | Navarro Aldoradin, Carolina Celeste | Done |
| US21 | Clasificación de lecturas por banda de umbral | T120 | Classify readings and publish deviations | Evaluate each reading against the nominal, warning and shutdown bands, publish the out-of-band reading event and expose `GET /spray-sessions/{id}/deviations`. | 4 | Navarro Aldoradin, Carolina Celeste | Done |
| US23 | Finalización o aborto de sesión | T121 | Complete or abort a session | Add the `PATCH /spray-sessions/{id}/completion` and `PATCH /spray-sessions/{id}/abortion` endpoints and the `POST /spray-sessions/{id}/passes` endpoint. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US24 | Historial de sesiones por sistema HVOF | T122 | List spray sessions | Add the spray session query service and the `GET /spray-sessions` endpoint filtered by HVOF system and recuperation. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US28 | Gestión del catálogo de reglas | T123 | Implement fault rules | Add the FaultRule aggregate, persistence, command and query services with the default FESA rules and the `GET/POST/PUT /fault-rules` endpoints. | 5 | Navarro Aldoradin, Carolina Celeste | Done |
| US25 | Apertura automática de caso de falla | T124 | Open fault cases from deviations | Add the FaultCase aggregate and the out-of-band reading event handler that matches a rule, applies the cooldown and opens the case with its probable cause and recommended action. | 5 | Navarro Aldoradin, Carolina Celeste | Done |
| US27 | Confirmación de causa raíz | T125 | Acknowledge and resolve fault cases | Add the acknowledge and resolve transitions and the `PATCH /fault-cases/{id}/acknowledgement` and `PATCH /fault-cases/{id}/resolution` endpoints. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US30 | Consulta de casos de falla | T126 | List fault cases | Add the `GET /fault-cases?spraySessionId=&status=` endpoint with resources and assemblers. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US59 | Creación de plantilla de reporte mediante formulario | T127 | Implement report templates | Add the ReportTemplate aggregate with its widgets, persistence, services with the default templates and the `GET/POST/PUT /report-templates` and `PATCH /report-templates/{id}/status` endpoints. | 5 | Navarro Aldoradin, Carolina Celeste | Done |
| US62 | Generación y descarga de reportes desde plantilla | T128 | Register generated reports | Add the GeneratedReport aggregate, persistence, services and the `POST/GET /generated-reports` endpoints. | 4 | Navarro Aldoradin, Carolina Celeste | Done |
| US01 | Registro de organización | T129 | Prepare the production profile and release 1.0.0 | Add the `prod` profile for Azure (MySQL Flexible Server, JWT secret and CORS from environment variables), the README, the CHANGELOG, the Azure deployment guide and publish release 1.0.0. | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US65 | Navegación por la aplicación | T130 | Apply the Reliant brand theme | Configure the Angular Material theme with the InnovaCorp palettes, load Poppins, add the global styles and the responsive, segment-aware side navigation with its translations. | 6 | Rivera Aguilar, Scarlet Josefina | Done |
| US22 | Visualización de lecturas en vivo | T131 | Add the parameter trend chart | Install chart.js and ng2-charts, create the shared chart theme and the parameter trend chart with its status legend in the session detail. | 5 | Rivera Aguilar, Scarlet Josefina | Done |
| US65 | Navegación por la aplicación | T132 | Build the dashboard | Add the user preferences API, the dashboard preferences store, the reusable chart widget, the monitoring summary statistics and the home view with recent sessions. | 6 | Rivera Aguilar, Scarlet Josefina | Done |
| US36 | Reporte de sesión | T133 | Add the session report and CSV export | Add the session report route and table, load the readings, export them as CSV and localize the actions in English and Spanish. | 5 | Fernandez Seer, Mario Alonso | Done |
| US22 | Visualización de lecturas en vivo | T134 | Harden session polling | Select the latest readings by timestamp, recover polling after transient failures and expose the completion actions in production. | 3 | Fernandez Seer, Mario Alonso | Done |
| US02 | Inicio de sesión | T135 | Connect the Web Application to the platform | Point the environments to the Reliant platform, authenticate against `/tokens`, surface problem details, and load equipment, traceability and process monitoring data through the real endpoints. | 6 | Navarro Aldoradin, Carolina Celeste | Done |
| US30 | Consulta de casos de falla | T136 | Add the fault diagnosis views | Add the fault case and fault rule model, endpoints and store, the fault case list and detail with acknowledgement and resolution, and the rule form. | 6 | Navarro Aldoradin, Carolina Celeste | Done |
| US65 | Navegación por la aplicación | T137 | Add Quick Start | Define the demo plant and the idempotent quick start service that provisions the HVOF system, subsystems, recipe, customer, component, recuperation and session with one click, with its checklist view and the rebuilt operations dashboard. | 5 | Navarro Aldoradin, Carolina Celeste | Done |
| US59 | Creación de plantilla de reporte mediante formulario | T138 | Add the report template builder | Add the reporting model, endpoints and store, the template builder with live preview, the generate dialog and the generated report list. | 6 | Navarro Aldoradin, Carolina Celeste | Done |
| US62 | Generación y descarga de reportes desde plantilla | T139 | Render PDF reports | Resolve the report data from the session, render the PDF with jsPDF and jspdf-autotable and generate PDF reports from the session detail. | 5 | Navarro Aldoradin, Carolina Celeste | Done |
| US24 | Historial de sesiones por sistema HVOF | T140 | Add the session analysis view | Add the session analysis with statistics, normalized deviations, fault cases and exports, fix the footer overlap and publish release 2.0.0. | 4 | Navarro Aldoradin, Carolina Celeste | Done |
| US44 | Conocer la propuesta de valor | T141 | Design the new Landing Page | Design the desktop and mobile wireframes and mock-ups of the Landing Page with the InnovaCorp identity (Poppins, navy and orange palette, hero photography) in Figma and prototype them in HTML/CSS. | 6 | Rivera Aguilar, Scarlet Josefina | Done |
| US44 | Conocer la propuesta de valor | T142 | Rebuild the Landing Page with the new identity | Merge the new design into the main Landing Page keeping the EN/ES internationalization, the legal pages and the segment sections; add Services, Plans, About us and Contact. | 5 | Navarro Aldoradin, Carolina Celeste | Done |
| US47 | Registro desde call-to-action segmentado | T143 | Point the calls to action to the Web Application | Make every call to action open the deployed Web Application sign-up with the `organizationType` of the segment, and add Sign in / Get started to the header. | 1 | Navarro Aldoradin, Carolina Celeste | Done |
| US45 | Información para Recuperation Supplier | T144 | Embed the About videos and publish release 3.0.0 | Add the About the Product and About the Team sections with YouTube embeds, update the README and CHANGELOG and publish release 3.0.0 to GitHub Pages. | 2 | Navarro Aldoradin, Carolina Celeste | Done |

#### 5.2.3.4. Development Evidence for Sprint Review.

En esta sección se presentan los commits realizados durante el Sprint 3 en los repositorios de la organización. Los Web Services se construyeron en el repositorio `reliant-platform` con una rama `feature/*` por bounded context o capacidad (`feature/sign-up`, `feature/sign-in`, `feature/jwt-authentication-and-authorization`, `feature/list-users-and-assign-roles`, `feature/get-available-roles`, `feature/manage-recipes`, `feature/register-subsystems-and-controllers`, `feature/add-equipment-context-facade`, `feature/manage-customers`, `feature/manage-components`, `feature/manage-recuperations`, `feature/monitor-spray-sessions`, `feature/manage-fault-rules`, `feature/diagnose-faults`, `feature/add-reporting-bounded-context`), integradas en `develop` y publicadas en `main` con la rama `release/1.0.0` y la etiqueta `v1.0.0`. La Web Application continuó en `reliant-webapp` con las ramas `feature/apply-reliant-brand-theme`, `feature/navigate-with-side-menu`, `feature/improve-process-monitoring`, `feature/connect-platform-api`, `feature/diagnose-faults`, `feature/add-quick-start`, `feature/add-reporting`, `feature/add-session-analysis` y `fix/footer-overlap`, publicadas con `release/2.0.0` y la etiqueta `2.0.0`. El Landing Page se rediseñó en `reliant-website` con las ramas `feature/update-landing-page` y `feature/merge-scarlet-design`, publicadas con `release/3.0.0` y la etiqueta `3.0.0`.

| Repositorio | Release del Sprint 3 | Etiqueta | Ramas |
|---|---|---|---|
| `reliant-platform` | 1.0.0 — primera versión de los Web Services | `v1.0.0` | `main`, `develop`, `release/1.0.0`, `hotfix/azure-workflow`, 15 ramas `feature/*` (con pull requests de los tres integrantes) |
| `reliant-webapp` | 2.0.0 — Web Application conectada a los Web Services | `2.0.0` | `main`, `develop`, `release/2.0.0`, 8 ramas `feature/*`, `fix/footer-overlap` |
| `reliant-website` | 3.0.0 — rediseño del Landing Page y videos About | `3.0.0` | `main`, `develop`, `release/3.0.0`, `feature/update-landing-page`, `feature/merge-scarlet-design`, `feature/add-about-videos` |

**Web Services — `reliant-platform`**

| Repositorio | Rama | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| reliant-platform | develop | 377bc2f | chore: initial commit. |  | 2026-10-28 |
| reliant-platform | develop | 99c400a | docs: add license. |  | 2026-10-28 |
| reliant-platform | develop | 18ba37e | docs: add readme and license. |  | 2026-10-28 |
| reliant-platform | develop | 0233be0 | feat(equipment): add hvof system code, fuel type and status value objects. |  | 2026-10-28 |
| reliant-platform | develop | 6212848 | feat(equipment): add register hvof system command. |  | 2026-10-28 |
| reliant-platform | develop | e966445 | feat(equipment): add hvof system aggregate. |  | 2026-10-28 |
| reliant-platform | develop | a214406 | feat(equipment): add hvof system command failure and repository. |  | 2026-10-28 |
| reliant-platform | develop | eff88f8 | feat(equipment): implement register hvof system with duplicate handling. |  | 2026-10-28 |
| reliant-platform | develop | b8b5a3d | feat(equipment): add register hvof system request and hvof system response resources. |  | 2026-10-28 |
| reliant-platform | develop | 4ddeece | feat(equipment): add hvof system command, resource and response entity assemblers. |  | 2026-10-28 |
| reliant-platform | develop | 69bf140 | feat(equipment): add hvof systems controller with register endpoint and localized messages. |  | 2026-10-28 |
| reliant-platform | develop | f7b1500 | feat(equipment): add accept language header to open api configuration. |  | 2026-10-28 |
| reliant-platform | develop | 7838d0b | feat(equipment): add hvof system queries. |  | 2026-10-28 |
| reliant-platform | develop | bbbdf3c | feat(equipment): add hvof system query service. |  | 2026-10-28 |
| reliant-platform | develop | 0a6acb1 | feat(equipment): add get hvof system by id and list by organization endpoints. |  | 2026-10-28 |
| reliant-platform | develop | e3fb09e | fix(equipment): fix duplicated constructor in hvof systems controller. |  | 2026-10-28 |
| reliant-platform | develop | 81ca5b8 | build: pin dependency versions, add maven wrapper and comment out security starter. |  | 2026-11-04 |
| reliant-platform | develop | a1a4982 | chore: align spring profiles with environment-driven configuration. |  | 2026-11-04 |
| reliant-platform | develop | 8942684 | refactor(shared): remove catch-up style base classes superseded by the hexagonal kernel. |  | 2026-11-04 |
| reliant-platform | develop | 1bbfb0f | feat(shared): add snake case pluralized table naming strategy. |  | 2026-11-04 |
| reliant-platform | develop | a3c64f6 | feat(shared): add auditable abstract persistence entity. |  | 2026-11-04 |
| reliant-platform | develop | 99f0718 | feat(shared): add abstract domain aggregate root. |  | 2026-11-04 |
| reliant-platform | develop | 53b5b2f | feat(shared): add domain event publisher. |  | 2026-11-04 |
| reliant-platform | develop | 01fb196 | feat(shared): add application error. |  | 2026-11-04 |
| reliant-platform | develop | 5a503e2 | feat(shared): add result. |  | 2026-11-04 |
| reliant-platform | develop | 038b0b0 | feat(equipment): add recipe aggregate, recipe parameter entity, bands/unit/status value objects, events, commands, queries and repository port. |  | 2026-11-05 |
| reliant-platform | develop | dbcb25a | feat(equipment): add hvof system id persistence converter. |  | 2026-11-05 |
| reliant-platform | develop | 0a57b85 | feat(equipment): add parameter bands persistence embeddable. |  | 2026-11-05 |
| reliant-platform | develop | c03280f | feat(equipment): add recipe applicability persistence embeddable. |  | 2026-11-05 |
| reliant-platform | develop | 173fe69 | feat(equipment): add recipe parameter persistence entity. |  | 2026-11-05 |
| reliant-platform | develop | a248cc6 | feat(equipment): add recipe persistence entity. |  | 2026-11-05 |
| reliant-platform | develop | 49623d3 | feat(equipment): add recipe persistence assembler. |  | 2026-11-05 |
| reliant-platform | develop | 76ede02 | feat(equipment): add recipe persistence repository. |  | 2026-11-05 |
| reliant-platform | develop | 45b8f01 | feat(equipment): add recipe repository implementation. |  | 2026-11-05 |
| reliant-platform | develop | ff4787f | feat(equipment): add recipe command service. |  | 2026-11-05 |
| reliant-platform | develop | 990558e | feat(equipment): add recipe query service. |  | 2026-11-05 |
| reliant-platform | develop | c7dff00 | fix(equipment): align recipe command service with application result. |  | 2026-11-05 |
| reliant-platform | develop | bce97d1 | feat(equipment): add recipe command service implementation. |  | 2026-11-05 |
| reliant-platform | develop | ada740a | fix(equipment): add active recipe query to recipe query service. |  | 2026-11-05 |
| reliant-platform | develop | 35b11a5 | feat(equipment): add recipe query service implementation. |  | 2026-11-05 |
| reliant-platform | develop | c768d1f | feat(equipment): add recipe parameter resource. |  | 2026-11-05 |
| reliant-platform | develop | af34360 | feat(equipment): add recipe applicability resource. |  | 2026-11-05 |
| reliant-platform | develop | f75d54e | feat(equipment): add create recipe resource. |  | 2026-11-05 |
| reliant-platform | develop | 643a3ce | feat(equipment): add recipe response resource. |  | 2026-11-05 |
| reliant-platform | develop | f406595 | feat(equipment): add create recipe command assembler. |  | 2026-11-05 |
| reliant-platform | develop | e5e3f4b | feat(equipment): add recipe resource assembler. |  | 2026-11-05 |
| reliant-platform | develop | 8b13572 | feat(equipment): add recipes controller. |  | 2026-11-05 |
| reliant-platform | develop | 411da80 | feat(equipment): add recipe message keys. |  | 2026-11-05 |
| reliant-platform | develop | 845ed2e | fix(equipment): correct recipe persistence compilation. |  | 2026-11-05 |
| reliant-platform | develop | a91517b | feat(equipment): add hvof subsystem and controller domain model. |  | 2026-11-05 |
| reliant-platform | develop | b3cae02 | feat(equipment): add network endpoint persistence embeddable. |  | 2026-11-05 |
| reliant-platform | develop | ac4f1cd | feat(equipment): add hvof subsystem persistence entity. |  | 2026-11-05 |
| reliant-platform | develop | 1f8f529 | feat(equipment): add controller persistence entity. |  | 2026-11-05 |
| reliant-platform | develop | 07eaee1 | refactor(equipment): map subsystems and controllers in the hvof system persistence entity and assembler. |  | 2026-11-05 |
| reliant-platform | develop | c345bac | feat(equipment): add subsystem and controller registration to hvof system command service. |  | 2026-11-05 |
| reliant-platform | develop | 3916b27 | feat(equipment): add subsystem and controller queries to hvof system query service. |  | 2026-11-05 |
| reliant-platform | develop | bbf8e40 | fix(equipment): remove utf-8 bom from persistence files |  | 2026-11-05 |
| reliant-platform | develop | 2393060 | feat(equipment): add subsystem resources and assemblers. |  | 2026-11-05 |
| reliant-platform | develop | 8fefa8e | feat(equipment): add controller resources and assemblers. |  | 2026-11-05 |
| reliant-platform | develop | 684a0bd | feat(equipment): add subsystem and controller message keys. |  | 2026-11-05 |
| reliant-platform | develop | 5256fc4 | feat(equipment): add subsystem and controller sub-resource endpoints to hvof systems controller. |  | 2026-11-05 |
| reliant-platform | develop | 620e7ad | feat(equipment): add recipe published event listener |  | 2026-11-05 |
| reliant-platform | develop | f9e4db2 | test(f4): add subsystem and controller domain tests |  | 2026-11-05 |
| reliant-platform | develop | 5a6d7f7 | feat(shared): add message resource. |  | 2026-11-05 |
| reliant-platform | develop | 0de6358 | feat(shared): add problem detail from application error assembler. |  | 2026-11-05 |
| reliant-platform | develop | a805d40 | feat(shared): add error message keys. |  | 2026-11-05 |
| reliant-platform | develop | b4da216 | feat(shared): add jakarta validation message keys. |  | 2026-11-05 |
| reliant-platform | develop | 7faaa0b | feat(shared): add response entity assembler. |  | 2026-11-05 |
| reliant-platform | develop | 3004bbd | feat(shared): add global exception handler. |  | 2026-11-05 |
| reliant-platform | develop | b1c79c3 | feat(shared): add openapi configuration. |  | 2026-11-05 |
| reliant-platform | develop | a6149c2 | feat(shared): add locale configuration. |  | 2026-11-05 |
| reliant-platform | develop | e7ef48a | feat(shared): add virtual threads configuration. |  | 2026-11-05 |
| reliant-platform | develop | 4eeae44 | feat(shared): add organization id value object. |  | 2026-11-05 |
| reliant-platform | develop | f1df785 | feat(shared): add organization id persistence converter. |  | 2026-11-05 |
| reliant-platform | develop | e66c8e3 | feat(shared): add cors web configuration. |  | 2026-11-05 |
| reliant-platform | develop | a340042 | refactor(equipment): remove jpa-annotated aggregate and catch-up style assemblers. |  | 2026-11-06 |
| reliant-platform | develop | 762ee1b | feat(equipment): add hvof system aggregate, its code/fuel/status value objects, registered event, command, queries and repository port. |  | 2026-11-06 |
| reliant-platform | develop | 6455810 | feat(equipment): add hvof system code persistence converter. |  | 2026-11-06 |
| reliant-platform | develop | 05cbdc4 | feat(equipment): add hvof system persistence entity. |  | 2026-11-06 |
| reliant-platform | develop | d5cf989 | feat(equipment): add hvof system persistence assembler. |  | 2026-11-06 |
| reliant-platform | develop | 80c068a | feat(equipment): add hvof system persistence repository. |  | 2026-11-06 |
| reliant-platform | develop | 17b4dc1 | feat(equipment): add hvof system repository implementation. |  | 2026-11-06 |
| reliant-platform | develop | ee9c57d | feat(equipment): add hvof system command service. |  | 2026-11-06 |
| reliant-platform | develop | 948e569 | feat(equipment): add hvof system command service implementation. |  | 2026-11-06 |
| reliant-platform | develop | 41dea87 | feat(equipment): add hvof system query service. |  | 2026-11-06 |
| reliant-platform | develop | 0fb7b0f | feat(equipment): add hvof system query service implementation. |  | 2026-11-06 |
| reliant-platform | develop | 5d59ae8 | feat(equipment): add register hvof system resource. |  | 2026-11-06 |
| reliant-platform | develop | f30e4a2 | feat(equipment): add hvof system resource. |  | 2026-11-06 |
| reliant-platform | develop | 4e11ee2 | feat(equipment): add register hvof system command from resource assembler. |  | 2026-11-06 |
| reliant-platform | develop | ca526ee | feat(equipment): add hvof system resource from entity assembler. |  | 2026-11-06 |
| reliant-platform | develop | 91e8034 | feat(equipment): add hvof systems controller. |  | 2026-11-06 |
| reliant-platform | develop | 2f6e9f0 | Complete HVOF subsystems and controllers integration |  | 2026-11-06 |
| reliant-platform | develop | 1d71e59 | feat(iam): add roles enum, role entity, seed roles command and role repository port. |  | 2026-11-07 |
| reliant-platform | develop | ee99048 | feat(iam): add roles enum, role entity, seed roles command and role repository port. |  | 2026-11-07 |
| reliant-platform | develop | ae1b48c | feat(iam): add role persistence repository. |  | 2026-11-07 |
| reliant-platform | develop | 82832a1 | feat(iam): add role repository implementation. |  | 2026-11-07 |
| reliant-platform | develop | 7b53753 | feat(iam): add role command service. |  | 2026-11-07 |
| reliant-platform | develop | 654106c | feat(iam): add role command service implementation. |  | 2026-11-07 |
| reliant-platform | develop | f10695c | feat(iam): add application ready event handler. |  | 2026-11-07 |
| reliant-platform | develop | 52e5842 | build: add spring security crypto dependency. |  | 2026-11-07 |
| reliant-platform | develop | c31cfab | feat(iam): add hashing service. |  | 2026-11-07 |
| reliant-platform | develop | 7829c6c | feat(iam): add hashing service implementation. |  | 2026-11-07 |
| reliant-platform | develop | fd6512f | feat(iam): add email address value object. |  | 2026-11-07 |
| reliant-platform | develop | 427b56c | feat(iam): add ruc value object. |  | 2026-11-07 |
| reliant-platform | develop | ace63a7 | feat(iam): add organization type value object. |  | 2026-11-07 |
| reliant-platform | develop | 3180903 | feat(iam): add organization status value object. |  | 2026-11-07 |
| reliant-platform | develop | ce31673 | feat(iam): add user status value object. |  | 2026-11-07 |
| reliant-platform | develop | 3100856 | feat(iam): add organization registered event. |  | 2026-11-07 |
| reliant-platform | develop | 71ccd03 | feat(iam): add user signed up event. |  | 2026-11-07 |
| reliant-platform | develop | bb1a1ec | feat(iam): add organization aggregate. |  | 2026-11-07 |
| reliant-platform | develop | 905843e | feat(iam): add user aggregate. |  | 2026-11-07 |
| reliant-platform | develop | 5a6462b | feat(iam): add sign up command. |  | 2026-11-07 |
| reliant-platform | develop | 3e64f7c | feat(iam): add organization repository port. |  | 2026-11-07 |
| reliant-platform | develop | 86a32c3 | feat(iam): add user repository port. |  | 2026-11-07 |
| reliant-platform | develop | c4c5723 | feat(iam): add email address persistence converter. |  | 2026-11-07 |
| reliant-platform | develop | df937d1 | feat(iam): add ruc persistence converter. |  | 2026-11-07 |
| reliant-platform | develop | c0fa06c | feat(iam): add organization persistence entity. |  | 2026-11-07 |
| reliant-platform | develop | 74cdbac | feat(iam): add user persistence entity. |  | 2026-11-07 |
| reliant-platform | develop | 39dae1b | feat(iam): add organization persistence assembler. |  | 2026-11-07 |
| reliant-platform | develop | 2b3fb3f | feat(iam): add user persistence assembler. |  | 2026-11-07 |
| reliant-platform | develop | b3b486b | feat(iam): add organization persistence repository. |  | 2026-11-07 |
| reliant-platform | develop | ffe7d41 | feat(iam): add user persistence repository. |  | 2026-11-07 |
| reliant-platform | develop | ad43892 | feat(iam): add organization repository implementation. |  | 2026-11-07 |
| reliant-platform | develop | 2067e9a | feat(iam): add user repository implementation. |  | 2026-11-07 |
| reliant-platform | develop | 1e59b08 | feat(iam): add user command service. |  | 2026-11-07 |
| reliant-platform | develop | e1c46b8 | feat(iam): add user command service implementation. |  | 2026-11-07 |
| reliant-platform | develop | 05b3f99 | feat(iam): add sign up resource. |  | 2026-11-07 |
| reliant-platform | develop | a1ff53e | feat(iam): add role resource. |  | 2026-11-07 |
| reliant-platform | develop | 4307e0b | feat(iam): add user resource. |  | 2026-11-07 |
| reliant-platform | develop | 5b7c511 | feat(iam): add sign up command resource assembler. |  | 2026-11-07 |
| reliant-platform | develop | d4a1fbe | feat(iam): add role resource assembler. |  | 2026-11-07 |
| reliant-platform | develop | a3854bf | feat(iam): add user resource assembler. |  | 2026-11-07 |
| reliant-platform | develop | f78b287 | feat(iam): add application ready event handler. |  | 2026-11-07 |
| reliant-platform | develop | d1d3f2c | feat(iam): add users controller. |  | 2026-11-07 |
| reliant-platform | develop | 81bbb52 | feat(iam): add sign up message keys. |  | 2026-11-07 |
| reliant-platform | develop | a8a4085 | feat(iam): add sign up Spanish message keys. |  | 2026-11-07 |
| reliant-platform | develop | 81b731d | feat(iam): add sign up Spanish message keys. |  | 2026-11-07 |
| reliant-platform | develop | 242fdd5 | feat(iam): add get all roles query. |  | 2026-11-07 |
| reliant-platform | develop | b635865 | feat(iam): add role query service. |  | 2026-11-07 |
| reliant-platform | develop | bc68a1a | feat(iam): add role query service implementation. |  | 2026-11-07 |
| reliant-platform | develop | 90b03b5 | feat(iam): add roles controller. |  | 2026-11-07 |
| reliant-platform | develop | 6d5d0c3 | build: add commons lang3 dependency. |  | 2026-11-07 |
| reliant-platform | develop | 45bbeba | feat(iam): add token service. |  | 2026-11-07 |
| reliant-platform | develop | 72fe2ae | feat(iam): add token service implementation. |  | 2026-11-07 |
| reliant-platform | develop | cf59b89 | feat(iam): add sign in command. |  | 2026-11-07 |
| reliant-platform | develop | ef9158e | feat(iam): add sign in command to user command service. |  | 2026-11-07 |
| reliant-platform | develop | 738aba9 | feat(iam): add sign in command handling. |  | 2026-11-07 |
| reliant-platform | develop | 2907da3 | feat(iam): add get organization by id query. |  | 2026-11-07 |
| reliant-platform | develop | b5c895a | feat(iam): add organization query service interface. |  | 2026-11-07 |
| reliant-platform | develop | 8797a15 | feat(iam): add organization query service implementation. |  | 2026-11-07 |
| reliant-platform | develop | 80d5958 | feat(iam): add sign in resource. |  | 2026-11-07 |
| reliant-platform | develop | cb751ea | feat(iam): add role id resource. |  | 2026-11-07 |
| reliant-platform | develop | 8c4b9e0 | feat(iam): add authenticated user resource. |  | 2026-11-07 |
| reliant-platform | develop | 812c269 | feat(iam): add sign in command assembler. |  | 2026-11-07 |
| reliant-platform | develop | f2770db | feat(iam): add authenticated user resource assembler. |  | 2026-11-07 |
| reliant-platform | develop | a235340 | feat(iam): add tokens controller. |  | 2026-11-07 |
| reliant-platform | develop | ec6e89d | feat(iam): add get all users by organization query. |  | 2026-11-07 |
| reliant-platform | develop | 61b4e61 | feat(iam): add get user by id query. |  | 2026-11-07 |
| reliant-platform | develop | db33fbb | feat(iam): add get user by email query. |  | 2026-11-07 |
| reliant-platform | develop | d8527ee | feat(iam): add assign roles to user command. |  | 2026-11-07 |
| reliant-platform | develop | 3b4d198 | feat(iam): add user query service interface. |  | 2026-11-07 |
| reliant-platform | develop | 3fd2eb5 | feat(iam): add user query service implementation. |  | 2026-11-07 |
| reliant-platform | develop | fde2576 | feat(iam): add assign roles command handling. |  | 2026-11-07 |
| reliant-platform | develop | 935b025 | feat(iam): add assign roles resource and assembler. |  | 2026-11-07 |
| reliant-platform | develop | 9bdb189 | feat(iam): add list, get by id and assign roles endpoints to users controller. |  | 2026-11-07 |
| reliant-platform | develop | 32da629 | feat(iam): add user not found message keys. |  | 2026-11-07 |
| reliant-platform | develop | 29694b6 | build: enable spring security starter. |  | 2026-11-07 |
| reliant-platform | develop | 7a3a137 | build: enable spring security starter. |  | 2026-11-07 |
| reliant-platform | develop | cb5c1af | feat(shared): enable bearer auth security scheme in openapi configuration. |  | 2026-11-07 |
| reliant-platform | develop | b878054 | feat(iam): add bcrypt hashing service contract. |  | 2026-11-07 |
| reliant-platform | develop | 70b449e | feat(iam): add bearer token service contract and http helpers. |  | 2026-11-07 |
| reliant-platform | develop | 8767aa5 | feat(iam): add user details model and service. |  | 2026-11-07 |
| reliant-platform | develop | abe26a6 | feat(iam): add user details model and service. |  | 2026-11-07 |
| reliant-platform | develop | 937103a | feat(iam): add authentication token builder and unauthorized entry point. |  | 2026-11-07 |
| reliant-platform | develop | a0b057f | feat(iam): add bearer authorization request filter. |  | 2026-11-07 |
| reliant-platform | develop | 0e2cc80 | feat(iam): add web security configuration. |  | 2026-11-07 |
| reliant-platform | develop | 613889e | feat(iam): require bearer token on protected endpoints and admin role on user management. |  | 2026-11-07 |
| reliant-platform | develop | c3f87fa | feat(iam): require bearer token on protected endpoints and admin role on user management. |  | 2026-11-07 |
| reliant-platform | develop | e2f98a9 | feat(iam): require bearer token on protected endpoints and admin role on user management. |  | 2026-11-07 |
| reliant-platform | develop | 57f71aa | feat(iam): add authenticated user endpoint. |  | 2026-11-07 |
| reliant-platform | develop | cf77900 | feat(shared): add current user context contract. |  | 2026-11-07 |
| reliant-platform | develop | d6d6291 | feat(iam): add current user provider as acl for other bounded contexts. |  | 2026-11-07 |
| reliant-platform | develop | ce56a28 | feat(shared): map access denied to a 403 problem detail. |  | 2026-11-07 |
| reliant-platform | develop | 3fd0caa | fix(shared): finalize access denied exception handling. |  | 2026-11-07 |
| reliant-platform | develop | b7f8b54 | feat(traceability): add customer RUC value object |  | 2026-11-08 |
| reliant-platform | develop | 2f859af | feat(traceability): add customer ID value object |  | 2026-11-08 |
| reliant-platform | develop | e8eaf27 | feat(traceability): add customer registration command |  | 2026-11-08 |
| reliant-platform | develop | 61a7fc7 | feat(traceability): add customer update command |  | 2026-11-08 |
| reliant-platform | develop | 432a036 | feat(traceability): add customer aggregate and registration event |  | 2026-11-08 |
| reliant-platform | develop | 7dbff73 | feat(traceability): add customer lookup query |  | 2026-11-08 |
| reliant-platform | develop | 0a3c578 | feat(traceability): add supplier customer query |  | 2026-11-08 |
| reliant-platform | develop | 70abcf1 | feat(traceability): add linked asset owner customer query |  | 2026-11-08 |
| reliant-platform | develop | ac34649 | feat(traceability): add customer repository port |  | 2026-11-08 |
| reliant-platform | develop | 3e7ae6f | feat(traceability): add RUC persistence converter |  | 2026-11-08 |
| reliant-platform | develop | f8dbb82 | feat(traceability): add customer ID persistence converter |  | 2026-11-08 |
| reliant-platform | develop | edd503b | feat(traceability): add customer persistence entity |  | 2026-11-08 |
| reliant-platform | develop | 01cfefb | feat(traceability): add customer persistence assembler |  | 2026-11-08 |
| reliant-platform | develop | 2322000 | feat(traceability): add customer JPA repository |  | 2026-11-08 |
| reliant-platform | develop | 85bba79 | feat(traceability): add customer repository adapter |  | 2026-11-08 |
| reliant-platform | develop | ab4bcf7 | feat(traceability): add customer query service |  | 2026-11-08 |
| reliant-platform | develop | 57e484f | feat(traceability): implement customer query service |  | 2026-11-08 |
| reliant-platform | develop | d7b9a60 | feat(traceability): add customer command service |  | 2026-11-08 |
| reliant-platform | develop | d29249b | feat(traceability): implement customer command service |  | 2026-11-08 |
| reliant-platform | develop | f9cc85f | feat(traceability): add customer registration request |  | 2026-11-08 |
| reliant-platform | develop | fee1cc5 | feat(traceability): add customer update request |  | 2026-11-08 |
| reliant-platform | develop | 3d8c02e | feat(traceability): add customer response resource |  | 2026-11-08 |
| reliant-platform | develop | d1cabf3 | feat(traceability): add customer registration assembler |  | 2026-11-08 |
| reliant-platform | develop | 88bfa04 | feat(traceability): add customer update assembler |  | 2026-11-08 |
| reliant-platform | develop | 7fc694c | feat(traceability): add customer response assembler |  | 2026-11-08 |
| reliant-platform | develop | 13ec9a9 | feat(traceability): add customers REST controller |  | 2026-11-08 |
| reliant-platform | develop | 6cb8562 | feat(traceability): add English customer messages |  | 2026-11-08 |
| reliant-platform | develop | 3e3390b | feat(traceability): add Spanish customer messages |  | 2026-11-08 |
| reliant-platform | develop | 412b254 | fix(traceability): correct RUC value object syntax |  | 2026-11-08 |
| reliant-platform | develop | ff28054 | feat(traceability): add recovered component types |  | 2026-11-08 |
| reliant-platform | develop | bce2e8c | feat(traceability): add recovered component statuses |  | 2026-11-08 |
| reliant-platform | develop | d24d850 | feat(traceability): add component registration command |  | 2026-11-08 |
| reliant-platform | develop | 7347fd8 | feat(traceability): add recovered component aggregate and registration event |  | 2026-11-08 |
| reliant-platform | develop | 158deec | feat(traceability): add component lookup query |  | 2026-11-08 |
| reliant-platform | develop | 3d0ab71 | feat(traceability): add components by customer query |  | 2026-11-08 |
| reliant-platform | develop | 610f007 | feat(traceability): add recovered component repository port |  | 2026-11-08 |
| reliant-platform | develop | c203fd6 | feat(traceability): add recovered component persistence entity |  | 2026-11-08 |
| reliant-platform | develop | 4a5552c | feat(traceability): add recovered component persistence assembler |  | 2026-11-08 |
| reliant-platform | develop | 32c198e | feat(traceability): add recovered component JPA repository |  | 2026-11-08 |
| reliant-platform | develop | 65706c9 | feat(traceability): add recovered component repository adapter |  | 2026-11-08 |
| reliant-platform | develop | 626485f | feat(traceability): add component command service |  | 2026-11-08 |
| reliant-platform | develop | e78e9e2 | feat(traceability): implement component command service |  | 2026-11-08 |
| reliant-platform | develop | 6eb1edb | feat(traceability): add component query service |  | 2026-11-08 |
| reliant-platform | develop | 4fa7e52 | feat(traceability): implement component query service |  | 2026-11-08 |
| reliant-platform | develop | 12a903d | feat(traceability): add component registration request |  | 2026-11-08 |
| reliant-platform | develop | 6d227d4 | feat(traceability): add component response resource |  | 2026-11-08 |
| reliant-platform | develop | 20a73c6 | feat(traceability): add component registration assembler |  | 2026-11-08 |
| reliant-platform | develop | 3c481ff | feat(traceability): add component response assembler |  | 2026-11-08 |
| reliant-platform | develop | da23cfc | feat(traceability): add components REST controller |  | 2026-11-08 |
| reliant-platform | develop | febd1df | feat(traceability): add localized component error messages |  | 2026-11-08 |
| reliant-platform | develop | 8797544 | feat(traceability): add work order number value object |  | 2026-11-10 |
| reliant-platform | develop | 05080a9 | feat(traceability): add component ID value object |  | 2026-11-10 |
| reliant-platform | develop | 43d08a7 | feat(traceability): add recuperation statuses |  | 2026-11-10 |
| reliant-platform | develop | 0bb7446 | feat(traceability): add open recuperation command |  | 2026-11-10 |
| reliant-platform | develop | d8c6c7a | feat(traceability): add complete recuperation command |  | 2026-11-10 |
| reliant-platform | develop | 6c4ef12 | feat(traceability): add link session to recuperation command |  | 2026-11-10 |
| reliant-platform | develop | f04bae0 | feat(traceability): add recuperation aggregate and lifecycle events |  | 2026-11-10 |
| reliant-platform | develop | ebac156 | feat(traceability): add recuperation lookup query |  | 2026-11-10 |
| reliant-platform | develop | 8c8b95c | feat(traceability): add supplier recuperations query |  | 2026-11-10 |
| reliant-platform | develop | 1e32f81 | feat(traceability): add customer recuperations query |  | 2026-11-10 |
| reliant-platform | develop | 2bdc0ce | feat(traceability): add recuperation repository port |  | 2026-11-10 |
| reliant-platform | develop | a6f0e74 | feat(traceability): add work order number persistence converter |  | 2026-11-10 |
| reliant-platform | develop | 0bc6ce2 | feat(traceability): add component ID persistence converter |  | 2026-11-10 |
| reliant-platform | develop | 4b54282 | feat(traceability): add recuperation persistence entity |  | 2026-11-10 |
| reliant-platform | develop | 4b5bdc5 | feat(traceability): add recuperation persistence assembler |  | 2026-11-10 |
| reliant-platform | develop | b2f2590 | feat(traceability): add recuperation JPA repository |  | 2026-11-10 |
| reliant-platform | develop | 9160035 | feat(traceability): add recuperation repository adapter |  | 2026-11-10 |
| reliant-platform | develop | 1393d10 | feat(traceability): add recuperation command service |  | 2026-11-10 |
| reliant-platform | develop | 2cfbe0f | feat(traceability): implement recuperation command service |  | 2026-11-10 |
| reliant-platform | develop | 93ede86 | feat(traceability): add recuperation query service |  | 2026-11-10 |
| reliant-platform | develop | 7a3ab4b | feat(traceability): implement recuperation query service |  | 2026-11-10 |
| reliant-platform | develop | b50a375 | feat(traceability): add traceability context facade |  | 2026-11-10 |
| reliant-platform | develop | fa582bc | feat(traceability): implement traceability context facade |  | 2026-11-10 |
| reliant-platform | develop | ef67cfb | feat(traceability): add open recuperation request |  | 2026-11-10 |
| reliant-platform | develop | 9bbf81f | feat(traceability): add linked session resource |  | 2026-11-10 |
| reliant-platform | develop | 4725cf0 | feat(traceability): add recuperation response resource |  | 2026-11-10 |
| reliant-platform | develop | f3975af | feat(traceability): add open recuperation assembler |  | 2026-11-10 |
| reliant-platform | develop | 6e5bdb5 | feat(traceability): add recuperation response assembler |  | 2026-11-10 |
| reliant-platform | develop | abde862 | feat(traceability): add recuperations REST controller |  | 2026-11-10 |
| reliant-platform | develop | 10a77e8 | feat(traceability): add localized recuperation error messages |  | 2026-11-10 |
| reliant-platform | develop | 550fee0 | feat(equipment): add recipe band snapshot |  | 2026-11-11 |
| reliant-platform | develop | 7676db7 | feat(equipment): add equipment context facade |  | 2026-11-11 |
| reliant-platform | develop | 3923efe | feat(equipment): implement equipment context facade |  | 2026-11-11 |
| reliant-platform | develop | 433a885 | fix(equipment): use unit category conversion in context facade |  | 2026-11-11 |
| reliant-platform | develop | e769426 | chore(equipment): keep the datasource in the dev profile and drop the review notes. |  | 2026-11-11 |
| reliant-platform | develop | 7832aa2 | build: add spring security crypto dependency. |  | 2026-11-11 |
| reliant-platform | develop | ff90eb7 | feat(iam): add organization, user and role domain model with sign-up and seed roles commands. |  | 2026-11-11 |
| reliant-platform | develop | f64fa7a | feat(iam): add role and user command services with bcrypt hashing and role seeding on startup. |  | 2026-11-11 |
| reliant-platform | develop | a987090 | feat(iam): add organization, user and role persistence entities, assemblers and repositories. |  | 2026-11-11 |
| reliant-platform | develop | a1233c9 | feat(iam): add users controller with sign-up and localized message keys. |  | 2026-11-11 |
| reliant-platform | develop | 42d6df6 | feat(iam): add role queries and query service. |  | 2026-11-11 |
| reliant-platform | develop | 9c598f5 | feat(iam): add roles controller. |  | 2026-11-11 |
| reliant-platform | develop | b68529c | build: add commons lang3 dependency. |  | 2026-11-11 |
| reliant-platform | develop | f081887 | feat(iam): add jwt token service. |  | 2026-11-11 |
| reliant-platform | develop | d72419c | feat(iam): add sign in command handling and organization query service. |  | 2026-11-11 |
| reliant-platform | develop | ab615fb | feat(iam): add tokens controller with the authenticated user resource. |  | 2026-11-11 |
| reliant-platform | develop | ca26d67 | feat(iam): add user queries and assign roles command. |  | 2026-11-11 |
| reliant-platform | develop | ffc2aa2 | feat(iam): add user query service and assign roles command handling. |  | 2026-11-11 |
| reliant-platform | develop | 944db86 | feat(iam): add list, get by id and assign roles endpoints to users controller. |  | 2026-11-11 |
| reliant-platform | develop | a5b25f7 | build: enable spring security starter. |  | 2026-11-11 |
| reliant-platform | develop | 9ec6241 | feat(shared): enable bearer auth security scheme in openapi configuration. |  | 2026-11-11 |
| reliant-platform | develop | 2776b0c | feat(iam): add bcrypt hashing and bearer token contracts for spring security. |  | 2026-11-11 |
| reliant-platform | develop | a0556ca | feat(iam): add spring security user details, bearer authorization filter and web security configuration. |  | 2026-11-11 |
| reliant-platform | develop | 1d15fc2 | feat(iam): require bearer token on protected endpoints, admin role on user management and add the authenticated user endpoint. |  | 2026-11-11 |
| reliant-platform | develop | d6ae2f9 | feat(shared): add the current user provider as the iam anti-corruption layer. |  | 2026-11-11 |
| reliant-platform | develop | d13c6bd | feat(shared): map access denied to a 403 problem detail. |  | 2026-11-11 |
| reliant-platform | develop | 29fc87f | feat(traceability): add customer aggregate, value objects, commands, queries and repository contract. |  | 2026-11-11 |
| reliant-platform | develop | 6b6710f | feat(traceability): add recovered component aggregate, value objects, commands, queries and repository contract. |  | 2026-11-11 |
| reliant-platform | develop | af398d4 | feat(traceability): add customer persistence entity, converters, assembler and repository implementation. |  | 2026-11-11 |
| reliant-platform | develop | 05a1dc1 | feat(traceability): add recovered component persistence entity, assembler and repository implementation. |  | 2026-11-11 |
| reliant-platform | develop | 9adcd59 | feat(traceability): add customer command and query services. |  | 2026-11-11 |
| reliant-platform | develop | d19a65c | feat(traceability): add recovered component command and query services. |  | 2026-11-11 |
| reliant-platform | develop | d29aa8e | feat(traceability): add customers controller with resources, assemblers and message keys. |  | 2026-11-11 |
| reliant-platform | develop | ae91ba6 | feat(traceability): add components controller with resources, assemblers and message keys. |  | 2026-11-11 |
| reliant-platform | develop | 6b98f46 | feat(traceability): add recuperation aggregate with status transitions, linked sessions, commands, queries and events. |  | 2026-11-11 |
| reliant-platform | develop | adfcb8f | feat(traceability): add recuperation persistence entity, converters, assembler and repository implementation. |  | 2026-11-11 |
| reliant-platform | develop | 7cd8170 | feat(traceability): add recuperation command and query services. |  | 2026-11-11 |
| reliant-platform | develop | 18e0bf5 | feat(traceability): add traceability context facade. |  | 2026-11-11 |
| reliant-platform | develop | 2dd6c3a | feat(traceability): add recuperations controller with resources, assemblers and message keys. |  | 2026-11-11 |
| reliant-platform | develop | 8af77a7 | feat(equipment): add equipment context facade with recipe band snapshots. |  | 2026-11-11 |
| reliant-platform | develop | ee39937 | feat(process-monitoring): add spray session aggregate with frozen recipe bands, readings, passes, commands, queries and events. |  | 2026-11-11 |
| reliant-platform | develop | 057f691 | feat(process-monitoring): add spray session, pass and reading persistence entities, converters, assemblers and repositories. |  | 2026-11-11 |
| reliant-platform | develop | cfc0433 | feat(process-monitoring): add external equipment and traceability services and the out of band reading event handler. |  | 2026-11-11 |
| reliant-platform | develop | dde699d | feat(process-monitoring): add spray session command and query services. |  | 2026-11-11 |
| reliant-platform | develop | fea9813 | feat(process-monitoring): add spray sessions controller with reading and pass resources, assemblers and message keys. |  | 2026-11-11 |
| reliant-platform | develop | 8447d1d | feat(fault-diagnosis): add fault rule aggregate, value objects, commands, queries and repository contract. |  | 2026-11-11 |
| reliant-platform | develop | f61bcc8 | feat(fault-diagnosis): add fault rule persistence entity, assembler and repository implementation. |  | 2026-11-11 |
| reliant-platform | develop | f15a22d | feat(fault-diagnosis): add fault rule command and query services with the default rules. |  | 2026-11-11 |
| reliant-platform | develop | f2723a4 | feat(fault-diagnosis): add fault rules controller with resources, assemblers and message keys. |  | 2026-11-11 |
| reliant-platform | develop | c190a47 | feat(fault-diagnosis): add fault case aggregate with acknowledge and resolve transitions, commands, queries and events. |  | 2026-11-11 |
| reliant-platform | develop | 0a3b143 | feat(fault-diagnosis): add fault case persistence entity, converters, assembler and repository implementation. |  | 2026-11-11 |
| reliant-platform | develop | 9393f51 | feat(fault-diagnosis): add fault case services with rule matching, cooldown and the out of band reading event handler. |  | 2026-11-11 |
| reliant-platform | develop | 042d548 | feat(fault-diagnosis): add fault cases controller with resources, assembler and message keys. |  | 2026-11-11 |
| reliant-platform | develop | 1c21ac6 | feat(reporting): add report template and generated report domain model |  | 2026-11-12 |
| reliant-platform | develop | 896afb2 | feat(reporting): add JPA persistence for report templates and generated reports |  | 2026-11-12 |
| reliant-platform | develop | 27e8634 | feat(reporting): add report template and generated report services with default templates |  | 2026-11-12 |
| reliant-platform | develop | ed08f36 | feat(reporting): expose report templates and generated reports endpoints |  | 2026-11-12 |
| reliant-platform | develop | b15afc2 | feat(processmonitoring): add spray session value objects and recipe band classification |  | 2026-11-12 |
| reliant-platform | develop | 843d756 | feat(processmonitoring): add spray pass and process reading entities |  | 2026-11-12 |
| reliant-platform | develop | 234a562 | feat(processmonitoring): add spray session and reading commands |  | 2026-11-12 |
| reliant-platform | develop | d12b18e | feat(processmonitoring): add spray session aggregate and domain events |  | 2026-11-12 |
| reliant-platform | develop | 20b9a21 | feat(processmonitoring): add spray session queries and repository ports |  | 2026-11-12 |
| reliant-platform | develop | 24e5433 | feat(processmonitoring): add HVOF system ID persistence converter |  | 2026-11-12 |
| reliant-platform | develop | 4e39d03 | feat(processmonitoring): add recuperation ID persistence converter |  | 2026-11-12 |
| reliant-platform | develop | 81c2661 | feat(processmonitoring): map recipe band snapshots for persistence |  | 2026-11-12 |
| reliant-platform | develop | 69e3966 | feat(processmonitoring): map spray session and pass entities |  | 2026-11-12 |
| reliant-platform | develop | cb93547 | feat(processmonitoring): map process reading entity |  | 2026-11-12 |
| reliant-platform | develop | 3cac321 | feat(processmonitoring): map spray sessions and passes between domain and JPA |  | 2026-11-12 |
| reliant-platform | develop | de1c4f5 | feat(processmonitoring): map process readings between domain and JPA |  | 2026-11-12 |
| reliant-platform | develop | 913e879 | feat(processmonitoring): add Spring Data repositories for sessions and readings |  | 2026-11-12 |
| reliant-platform | develop | 311c48e | feat(processmonitoring): implement spray session repository |  | 2026-11-12 |
| reliant-platform | develop | 0feb4bd | feat(processmonitoring): implement process reading repository |  | 2026-11-12 |
| reliant-platform | develop | 2e888ab | feat(processmonitoring): add equipment integration service |  | 2026-11-12 |
| reliant-platform | develop | 08d3c9d | feat(processmonitoring): add traceability integration service |  | 2026-11-12 |
| reliant-platform | develop | f3e2192 | feat(processmonitoring): add out-of-band reading integration event |  | 2026-11-12 |
| reliant-platform | develop | 5eeb901 | feat(processmonitoring): publish out-of-band reading integration event |  | 2026-11-12 |
| reliant-platform | develop | 72e89bb | feat(processmonitoring): add spray session command service |  | 2026-11-12 |
| reliant-platform | develop | 54c08a2 | feat(processmonitoring): implement spray session commands |  | 2026-11-12 |
| reliant-platform | develop | bb590c9 | feat(processmonitoring): add spray session query service |  | 2026-11-12 |
| reliant-platform | develop | 696c4a9 | feat(processmonitoring): implement spray session queries |  | 2026-11-12 |
| reliant-platform | develop | 06eaa46 | feat(processmonitoring): add start spray session request |  | 2026-11-12 |
| reliant-platform | develop | 03be963 | feat(processmonitoring): add abort spray session request |  | 2026-11-12 |
| reliant-platform | develop | dea377f | feat(processmonitoring): add spray session response |  | 2026-11-12 |
| reliant-platform | develop | 11f848d | feat(processmonitoring): add process reading request |  | 2026-11-12 |
| reliant-platform | develop | 2938141 | feat(processmonitoring): add process reading response |  | 2026-11-12 |
| reliant-platform | develop | ac439f0 | feat(processmonitoring): add register spray pass request |  | 2026-11-12 |
| reliant-platform | develop | 7df2199 | feat(processmonitoring): add spray pass response |  | 2026-11-12 |
| reliant-platform | develop | 04e530d | feat(processmonitoring): add deviation counts response |  | 2026-11-12 |
| reliant-platform | develop | fda1c49 | feat(processmonitoring): map start spray session requests |  | 2026-11-12 |
| reliant-platform | develop | dc9bf4f | feat(processmonitoring): map spray session responses |  | 2026-11-12 |
| reliant-platform | develop | 38c07e8 | feat(processmonitoring): map process reading ingestion requests |  | 2026-11-12 |
| reliant-platform | develop | d0719d0 | feat(processmonitoring): map process reading responses |  | 2026-11-12 |
| reliant-platform | develop | 7d35195 | feat(processmonitoring): map register spray pass requests |  | 2026-11-12 |
| reliant-platform | develop | 127758b | feat(processmonitoring): map spray pass responses |  | 2026-11-12 |
| reliant-platform | develop | 3d43f10 | feat(processmonitoring): expose spray session monitoring endpoints |  | 2026-11-12 |
| reliant-platform | develop | e9e0215 | feat(processmonitoring): add localized spray session error messages |  | 2026-11-12 |
| reliant-platform | develop | 62ad123 | chore(release): 1.0.0 with production profile for Azure and updated documentation |  | 2026-11-13 |
| reliant-platform | develop | 188fced | docs: add the Azure App Service deployment guide |  | 2026-11-13 |
| reliant-platform | develop | 2903385 | Add or update the Azure App Service build and deployment workflow config |  | 2026-11-13 |
| reliant-platform | develop | d380070 | ci: skip tests in the Azure build workflow and update setup-java |  | 2026-11-13 |

**Frontend Web Application — `reliant-webapp`**

| Repositorio | Rama | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| reliant-webapp | develop | e361e79 | feat(theme): configure the reliant material theme |  | 2026-10-29 |
| reliant-webapp | develop | d23d25f | style(theme): add reliant global styles |  | 2026-10-29 |
| reliant-webapp | develop | b84c4dc | style(theme): load poppins and set reliant page title |  | 2026-10-29 |
| reliant-webapp | develop | 37341fd | feat(theme): generate reliant color palettes |  | 2026-10-29 |
| reliant-webapp | develop | b13bbd4 | feat(layout): add segment-aware side navigation |  | 2026-10-29 |
| reliant-webapp | develop | 9a5ceed | feat(layout): add responsive side navigation template |  | 2026-10-29 |
| reliant-webapp | develop | 8f7ab9d | style(layout): add responsive reliant sidebar |  | 2026-10-29 |
| reliant-webapp | develop | 767e208 | feat(i18n): persist selected language |  | 2026-10-29 |
| reliant-webapp | develop | 505ea6c | feat(i18n): default to English and restore saved language |  | 2026-10-29 |
| reliant-webapp | develop | 8618a37 | feat(i18n): add English side navigation translations |  | 2026-10-29 |
| reliant-webapp | develop | 543062a | feat(i18n): add Spanish side navigation translations |  | 2026-10-29 |
| reliant-webapp | develop | 48e3481 | chore: install chart.js and ng2-charts |  | 2026-10-29 |
| reliant-webapp | develop | 25b790d | chore(charts): configure chart.js providers |  | 2026-10-29 |
| reliant-webapp | develop | c8400b2 | feat(charts): add shared Reliant chart theme |  | 2026-10-29 |
| reliant-webapp | develop | 1846469 | feat(charts): create parameter trend chart component |  | 2026-10-29 |
| reliant-webapp | develop | ee65f8b | feat(charts): create parameter trend chart component |  | 2026-10-29 |
| reliant-webapp | develop | 9f677cb | feat(charts): add trend chart template and legend |  | 2026-10-29 |
| reliant-webapp | develop | 6687626 | style(charts): style trend chart and status legend |  | 2026-10-29 |
| reliant-webapp | develop | 86fa521 | feat(process-monitoring): integrate parameter trend chart |  | 2026-10-29 |
| reliant-webapp | develop | f3933fe | feat(process-monitoring): connect trend chart to session detail |  | 2026-10-29 |
| reliant-webapp | develop | e68f3f6 | feat(process-monitoring): translate parameter trend labels |  | 2026-10-29 |
| reliant-webapp | develop | 281fbd3 | feat(dashboard): define customizable chart widgets |  | 2026-10-29 |
| reliant-webapp | develop | 5c60161 | feat(dashboard): configure user preferences endpoint |  | 2026-10-29 |
| reliant-webapp | develop | ede6fb5 | feat(dashboard): seed default dashboard chart preferences |  | 2026-10-29 |
| reliant-webapp | develop | 58b996f | feat(dashboard): define default dashboard widgets |  | 2026-10-29 |
| reliant-webapp | develop | 2e9bdcb | fix(process-monitoring): select latest readings by timestamp |  | 2026-10-29 |
| reliant-webapp | develop | be2345d | fix(process-monitoring): recover polling after transient request failures |  | 2026-10-29 |
| reliant-webapp | develop | 61f5cdc | fix(process-monitoring): expose session completion actions in production |  | 2026-10-29 |
| reliant-webapp | develop | cb80578 | feat(dashboard): add user preferences API |  | 2026-10-29 |
| reliant-webapp | develop | 825825d | feat(dashboard): add user preferences entity |  | 2026-10-29 |
| reliant-webapp | develop | b0ad628 | feat(dashboard): define user preferences response |  | 2026-10-29 |
| reliant-webapp | develop | b96ad8d | feat(dashboard): add user preferences assembler |  | 2026-10-29 |
| reliant-webapp | develop | d572e8b | feat(dashboard): add user preferences API endpoint |  | 2026-10-29 |
| reliant-webapp | develop | 5c3d42a | feat(dashboard): add user preferences API |  | 2026-10-29 |
| reliant-webapp | develop | 8ea2694 | feat(dashboard): add dashboard preferences store |  | 2026-10-29 |
| reliant-webapp | develop | 60c075d | feat(dashboard): add reusable chart widget |  | 2026-10-29 |
| reliant-webapp | develop | ec64f64 | feat(dashboard): add chart widget template |  | 2026-10-29 |
| reliant-webapp | develop | 032dd35 | feat(dashboard): add chart widget styles |  | 2026-10-29 |
| reliant-webapp | develop | c2bd895 | feat(dashboard): add monitoring summary statistics |  | 2026-10-29 |
| reliant-webapp | develop | 6a21ea8 | feat(dashboard): connect home view to dashboard stores |  | 2026-10-29 |
| reliant-webapp | develop | 89307e1 | feat(dashboard): style recent sessions table |  | 2026-10-29 |
| reliant-webapp | develop | 4b98194 | feat(dashboard): add dashboard translations |  | 2026-10-29 |
| reliant-webapp | develop | f20e8a5 | feat(dashboard): add Spanish dashboard translations |  | 2026-10-29 |
| reliant-webapp | develop | a298953 | fix(dashboard): finalize dashboard view and chart styles |  | 2026-10-29 |
| reliant-webapp | develop | 7822062 | feat(process-monitoring): add session report table template |  | 2026-11-04 |
| reliant-webapp | develop | 1297acf | feat(process-monitoring): load readings for the session report |  | 2026-11-04 |
| reliant-webapp | develop | 6d5ddb2 | feat(i18n): localize the session report in English and Spanish |  | 2026-11-04 |
| reliant-webapp | develop | 23f81d5 | feat(process-monitoring): register the session report route |  | 2026-11-04 |
| reliant-webapp | develop | 07837ac | feat(process-monitoring): add navigation to session reports |  | 2026-11-04 |
| reliant-webapp | develop | 34291fb | feat(process-monitoring): show the report action in the session list |  | 2026-11-04 |
| reliant-webapp | develop | 8fe998f | feat(process-monitoring): add CSV export for session readings |  | 2026-11-04 |
| reliant-webapp | develop | dd641ab | feat(process-monitoring): connect CSV export to the session report |  | 2026-11-04 |
| reliant-webapp | develop | 741ec39 | feat(i18n): localize the CSV download action |  | 2026-11-04 |
| reliant-webapp | develop | 1370ddd | feat(process-monitoring): show the CSV download button |  | 2026-11-04 |
| reliant-webapp | develop | 615ba13 | chore: connect frontend to local backend |  | 2026-11-06 |
| reliant-webapp | develop | 076fadc | feat(shared): point environments to the Reliant platform and surface problem details |  | 2026-11-12 |
| reliant-webapp | develop | 968480f | feat(iam): authenticate against platform tokens and assign roles through the users endpoint |  | 2026-11-12 |
| reliant-webapp | develop | 9a862da | feat(equipment): load subsystems, controllers and recipes per HVOF system and publish recipes |  | 2026-11-12 |
| reliant-webapp | develop | 4446436 | feat(traceability): load components per customer and complete recuperations |  | 2026-11-12 |
| reliant-webapp | develop | 63a57f3 | feat(process-monitoring): ingest readings, complete and abort sessions through the platform |  | 2026-11-12 |
| reliant-webapp | develop | a18daf8 | refactor(shared): keep dashboard preferences locally, hide billing and translate the new session actions |  | 2026-11-12 |
| reliant-webapp | develop | cd68ab4 | feat(fault-diagnosis): add fault case and fault rule model with platform endpoints |  | 2026-11-13 |
| reliant-webapp | develop | 397968e | feat(fault-diagnosis): add fault diagnosis store |  | 2026-11-13 |
| reliant-webapp | develop | f73761a | feat(fault-diagnosis): add fault case list and detail with acknowledgement, resolution and rule management |  | 2026-11-13 |
| reliant-webapp | develop | bc0f6ee | feat(shared): add demo plant definition and idempotent quick start provisioning |  | 2026-11-13 |
| reliant-webapp | develop | 6b56c90 | feat(shared): add quick start view with plant checklist and one-click demo |  | 2026-11-13 |
| reliant-webapp | develop | 8905dc3 | feat(shared): rebuild the operations dashboard with live KPIs, recent sessions and fault charts |  | 2026-11-13 |
| reliant-webapp | develop | c164962 | feat(reporting): add report template and generated report model with platform endpoints |  | 2026-11-13 |
| reliant-webapp | develop | dcc9102 | feat(reporting): add reporting store, report data resolution and PDF rendering with jsPDF |  | 2026-11-13 |
| reliant-webapp | develop | 5223371 | feat(reporting): add template builder with live preview, generated report list and generate dialog |  | 2026-11-13 |
| reliant-webapp | develop | 5061113 | feat(process-monitoring): generate PDF reports from the session detail |  | 2026-11-13 |
| reliant-webapp | develop | cc9fb38 | feat(process-monitoring): add session analysis with statistics, normalized deviations, fault cases and exports |  | 2026-11-13 |
| reliant-webapp | develop | bff565e | fix(shared): keep the footer below the page content instead of overlapping it |  | 2026-11-13 |
| reliant-webapp | develop | 3bd99d9 | chore(release): 2.0.0 |  | 2026-11-13 |

**Landing Page — `reliant-website`**

| Repositorio | Rama | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| reliant-website | develop | 60a2430 | feat(landing): redesign landing page with InnovaCorp visual identity | - Poppins typography, navy/orange palette, logo, hero photo and icon cards - Services, Plans, About us (product/team videos) and Contact sections - CTAs open th | 2026-11-13 |
| reliant-website | develop | 9d8d403 | chore(release): prepare release 3.0.0 |  | 2026-11-13 |

#### 5.2.3.5. Execution Evidence for Sprint Review.

Al cierre del Sprint 3, la Web Application 2.0.0 trabaja contra los Web Services 1.0.0: el registro y el inicio de sesión emiten y validan tokens JWT, los datos de equipos, clientes, componentes, órdenes y sesiones se persisten en MySQL y las lecturas fuera de banda abren casos de falla desde el backend. El flujo que se muestra en el video de exposición y en el video About-the-Product es el siguiente: registro de la organización e inicio de sesión → Quick Start (crea el sistema HVOF-01 Diamond Jet 2700 con sus cuatro subsistemas, la receta WC-10Co-4Cr con sus bandas, el cliente Cerro Verde, un vástago de CAT 797F y su orden de recuperación, e inicia la sesión) → tablero de operaciones con indicadores en vivo → sesión en vivo con las pestañas Live y Trends y la simulación de una ráfaga de lecturas → casos de falla abiertos automáticamente con causa probable y acción recomendada → análisis de sesión → plantilla de reporte con vista previa → generación del certificado de calidad en PDF.

URL de la aplicación desplegada: https://reliant-web-application-hsa3asb7axaph6hf.chilecentral-01.azurewebsites.net

| Feature · User Story | Evidencia | Descripción |
|---|---|---|
| sign-in · US02 | <img src="assets/img/5.chapter-v/5.2.3.5-sign-in.png" width="520"> | Inicio de sesión contra `POST /api/v1/tokens`; el token JWT se adjunta a todas las peticiones siguientes mediante un interceptor. |
| quick-start · US65 | <img src="assets/img/5.chapter-v/5.2.3.5-quick-start.png" width="520"> | Quick Start: lista de verificación de la planta y aprovisionamiento idempotente de la planta de demostración FESA (sistema HVOF-01, subsistemas, controlador, receta #12, cliente, componente, orden de recuperación y sesión). |
| dashboard · US65 | <img src="assets/img/5.chapter-v/5.2.3.5-dashboard.png" width="520"> | Tablero de operaciones con la sesión activa, casos de falla abiertos, sesiones recientes y gráficos configurables por el usuario. |
| monitor-spray-session · US22 | <img src="assets/img/5.chapter-v/5.2.3.5-session-live.png" width="520"> | Sesión en vivo: lectura actual de cada parámetro clasificada por banda (nominal, fuera de nominal, advertencia, parada) con su setpoint y banda nominal. |
| monitor-spray-session · US22 | <img src="assets/img/5.chapter-v/5.2.3.5-session-trends.png" width="520"> | Pestaña Trends: tendencia del parámetro sobre las bandas de la receta congeladas al iniciar la sesión. |
| diagnose-faults · US25 · US30 | <img src="assets/img/5.chapter-v/5.2.3.5-fault-cases.png" width="520"> | Casos de falla abiertos automáticamente por los Web Services a partir de las lecturas fuera de banda, con filtro por estado. |
| diagnose-faults · US27 | <img src="assets/img/5.chapter-v/5.2.3.5-fault-case-detail.png" width="520"> | Detalle del caso: valor medido, causa probable, acción recomendada, reconocimiento y resolución con notas. |
| session-analysis · US24 | <img src="assets/img/5.chapter-v/5.2.3.5-session-analysis.png" width="520"> | Análisis de sesión: cumplimiento nominal, estadísticas por parámetro, lecturas fuera de banda, casos asociados y exportación a CSV. |
| report-templates · US59 | <img src="assets/img/5.chapter-v/5.2.3.5-report-template-builder.png" width="520"> | Constructor de plantillas de reporte: secciones y widgets con vista previa en vivo, identidad de la organización y configuración de página. |
| generate-report · US62 | <img src="assets/img/5.chapter-v/5.2.3.5-generate-report-dialog.png" width="520"> | Generación de un reporte desde la sesión: tipo de reporte y plantilla; el PDF se renderiza en el navegador con los datos reales de la sesión y se registra en la plataforma. |
| generate-report · US62 | <img src="assets/img/5.chapter-v/5.2.3.5-generated-report-pdf.png" width="420"> <img src="assets/img/5.chapter-v/5.2.3.5-session-report-pdf.png" width="420"> | Certificado de calidad y reporte de sesión generados en PDF desde las plantillas estándar. |
| register-hvof-system · US07 | <img src="assets/img/5.chapter-v/5.2.3.5-hvof-systems.png" width="520"> | Sistemas HVOF de la organización persistidos por los Web Services. |
| landing-page · US44 · US47 | <img src="assets/img/5.chapter-v/5.2.3.5-landing-2.1.0.png" width="520"> | Landing Page 3.0.0 con la identidad visual de InnovaCorp; los call-to-action abren el registro de la Web Application con el tipo de organización del segmento. |

Las capturas se tomaron con la Web Application 2.0.0 ejecutada contra los Web Services 1.0.0 en el entorno de desarrollo, con la planta de demostración del Quick Start y lecturas simuladas desde la propia sesión.


#### 5.2.3.6. Services Documentation Evidence for Sprint Review.

Los Web Services 1.0.0 exponen su documentación OpenAPI 3 con springdoc en `/swagger-ui.html` (`/v3/api-docs` en JSON). Todos los endpoints viven bajo `/api/v1`; salvo el registro (`POST /users`) y el inicio de sesión (`POST /tokens`), requieren un token `Bearer` y operan dentro de la organización del usuario autenticado, que actúa como límite de tenant. Los mensajes de error siguen RFC 9457 (Problem Details) y se localizan según el header `Accept-Language` (inglés por defecto, español).

URL base: `https://reliant-platform-fubjgrh4hvakahgk.westus3-01.azurewebsites.net/api/v1` — documentación: `https://reliant-platform-fubjgrh4hvakahgk.westus3-01.azurewebsites.net/swagger-ui.html`

| Bounded Context | Verbo HTTP | Endpoint (`/api/v1` + ruta) | Descripción | Historia |
|---|---|---|---|---|
| IAM | POST | `/users` | Registro de la organización y de su administrador (sign-up) | US01 |
| IAM | POST | `/tokens` | Inicio de sesión; devuelve el token JWT | US02 |
| IAM | GET | `/users/me` | Usuario autenticado, su organización y roles | US67 |
| IAM | GET | `/users`, `/users/{id}` | Usuarios de la organización | US03 |
| IAM | PUT | `/users/{id}/roles` | Asignación de roles (solo administradores) | US03 |
| IAM | GET | `/roles` | Catálogo de roles | US03 |
| Equipment | POST / GET | `/hvof-systems`, `/hvof-systems/{id}` | Registro y consulta de sistemas HVOF | US07 |
| Equipment | POST / GET | `/hvof-systems/{id}/subsystems` | Subsistemas del sistema HVOF | US08 |
| Equipment | POST / GET | `/hvof-systems/{id}/controllers` | Controladores del sistema HVOF | US07 |
| Equipment | POST / GET | `/recipes`, `/recipes/{id}` | Recetas con sus parámetros y bandas de umbral | US54 |
| Equipment | PATCH | `/recipes/{id}/publication` | Publicación de una receta | US54 |
| Traceability | POST / GET / PUT | `/customers` | Clientes de la organización | US13 |
| Traceability | POST / GET | `/components?customerId=` | Componentes recibidos por cliente | US14 |
| Traceability | POST / GET | `/recuperations` | Órdenes de recuperación (OF / WO) | US15 |
| Traceability | PATCH | `/recuperations/{id}/completion` | Cierre y entrega de la orden | US18 |
| Process Monitoring | POST / GET | `/spray-sessions` | Inicio y consulta de sesiones de rociado | US19, US24 |
| Process Monitoring | POST / GET | `/spray-sessions/{id}/readings` | Ingesta y consulta de lecturas | US20, US22 |
| Process Monitoring | GET | `/spray-sessions/{id}/deviations` | Lecturas fuera de banda de la sesión | US21 |
| Process Monitoring | POST | `/spray-sessions/{id}/passes` | Registro de pasadas de rociado | US57 |
| Process Monitoring | PATCH | `/spray-sessions/{id}/completion`, `/spray-sessions/{id}/abortion` | Finalización o aborto de la sesión | US23 |
| Fault Diagnosis | GET / POST / PUT | `/fault-rules` | Catálogo de reglas causa-efecto (siembra las reglas por defecto) | US28 |
| Fault Diagnosis | GET | `/fault-cases?spraySessionId=&status=` | Casos de falla | US30 |
| Fault Diagnosis | PATCH | `/fault-cases/{id}/acknowledgement`, `/fault-cases/{id}/resolution` | Reconocimiento y resolución del caso | US27 |
| Reporting | GET / POST / PUT | `/report-templates` | Plantillas de reporte (siembra las plantillas estándar) | US59 |
| Reporting | PATCH | `/report-templates/{id}/status` | Activación o archivo de una plantilla | US63 |
| Reporting | POST / GET | `/generated-reports` | Registro y consulta de reportes generados | US62 |

Las lecturas fuera de banda publican un evento de dominio (`OutOfBandReadingDetectedEvent`) que el bounded context Fault Diagnosis consume para abrir el caso de falla con la causa probable y la acción recomendada de la regla que coincide, respetando el tiempo de enfriamiento de la regla.

| Evidencia | Descripción |
|---|---|
| <img src="assets/img/5.chapter-v/5.2.3.6-swagger-overview.png" width="720"> | Swagger UI de los Web Services 1.0.0 con los controladores de los seis bounded contexts. |


#### 5.2.3.7. Software Deployment Evidence for Sprint Review.

En el Sprint 3 se desplegaron en Microsoft Azure los Web Services (Web App `reliant-platform` sobre Java 21 en West US 3, con base de datos `reliant-os` en Azure Database for MySQL Flexible Server) y la nueva versión de la Web Application, y se publicó la versión 3.0.0 del Landing Page en GitHub Pages. La configuración completa se describe en la sección 5.1.4; la guía paso a paso usada por el equipo está versionada en [`docs/azure-deployment.md`](https://github.com/upc-pre-202620-1asi0729-7753-innovacorp/reliant-platform/blob/main/docs/azure-deployment.md) del repositorio `reliant-platform`.

| Producto | Versión | URL pública |
|---|---|---|
| Web Services (`reliant-platform`) | 1.0.0 | https://reliant-platform-fubjgrh4hvakahgk.westus3-01.azurewebsites.net/swagger-ui.html |
| Frontend Web Application (`reliant-webapp`) | 2.0.0 | https://reliant-web-application-hsa3asb7axaph6hf.chilecentral-01.azurewebsites.net |
| Landing Page (`reliant-website`) | 3.0.0 | https://upc-pre-202620-1asi0729-7753-innovacorp.github.io/reliant-website/ |

**Paso 1. Preparar el perfil de producción.** El perfil `prod` de Spring Boot lee la conexión a MySQL (`DATABASE_URL`, `DATABASE_PORT`, `DATABASE_NAME`, `DATABASE_USER`, `DATABASE_PASSWORD`), el secreto JWT (`JWT_SECRET`), los orígenes permitidos por CORS (`CORS_ALLOWED_ORIGINS`) y el puerto (`PORT`) de variables de entorno; Hibernate crea y actualiza el esquema al arrancar (`spring.jpa.hibernate.ddl-auto=update`). El proyecto compila con `--release 21` porque App Service no ofrece un runtime de Java más reciente.

**Paso 2. Crear la base de datos.** La suscripción Azure for Students solo permite un servidor MySQL Flexible Server gratuito, por lo que se creó la base de datos `reliant-os` (`utf8mb4`) en el servidor existente `edgewatch-mysql` (MySQL 8.0, Burstable B1ms), con acceso público desde los servicios de Azure; los datos de Reliant quedan aislados en su propia base.

**Paso 3. Crear el Web App de los Web Services.** Se creó el Web App `reliant-platform` (Code, Java 21, Java SE embebido, Linux) con las variables de entorno del paso 1 más `SPRING_PROFILES_ACTIVE=prod` y `WEBSITES_PORT=8080`.

**Paso 4. Conectar GitHub Actions.** Desde Deployment Center se conectó el repositorio `reliant-platform` y la rama `main`; Azure agregó el workflow `main_reliant-platform.yml`, que compila con Maven y Java 21 y publica el `.jar` en cada push a `main`.

**Paso 5. Redesplegar la Web Application.** En `reliant-webapp` se actualizó `environment.ts` con la URL de los Web Services, se publicó el release 2.0.0 y el workflow `main_reliant-web-application.yml` redesplegó el sitio; en el Web App del platform se agregó la URL de la Web Application a `CORS_ALLOWED_ORIGINS`.

**Paso 6. Publicar el Landing Page.** El cierre del release 3.0.0 en `main` publicó la nueva versión en GitHub Pages.

| Evidencia | Descripción |
|---|---|
| <img src="assets/img/5.chapter-v/5.2.3.7-platform-web-app-overview.png" width="720"> | Web App `reliant-platform` en Azure App Service (Java 21 SE, Linux, West US 3) con el último despliegue exitoso desde GitHub Actions. |
| <img src="assets/img/5.chapter-v/5.2.3.7-platform-swagger-deployed.png" width="720"> | Swagger UI servido desde Azure. |
| <img src="assets/img/5.chapter-v/5.2.3.7-landing-deployed-2.1.0.png" width="720"> | Landing Page 3.0.0 publicado en GitHub Pages (https://upc-pre-202620-1asi0729-7753-innovacorp.github.io/reliant-website/). |


#### 5.2.3.8. Team Collaboration Insights during Sprint.

Durante el Sprint 3 el trabajo se distribuyó según la matriz LACX de la sección 5.2.3.2 y, a diferencia del Sprint 2, los tres integrantes registraron commits en todos los repositorios de producto. Navarro Aldoradin, Carolina Celeste construyó los bounded contexts IAM, Traceability, Process Monitoring, Fault Diagnosis y Reporting de los Web Services, la seguridad con JWT, el perfil de producción, la guía y el despliegue en Azure, y en la Web Application la conexión al platform, el diagnóstico de fallas, el Quick Start, el reporting con PDF y el análisis de sesión, además de integrar el rediseño del Landing Page. Rivera Aguilar, Scarlet Josefina implementó en los Web Services las recetas, los subsistemas y los controladores del bounded context Equipment y los mensajes localizados de Traceability, y en la Web Application el tema visual de Reliant, la navegación lateral, los gráficos de tendencia y el tablero con preferencias de usuario; además diseñó los wireframes y mock-ups del nuevo Landing Page y actualizó el informe con ellos y con las evidencias de las entrevistas. Fernandez Seer, Mario Alonso implementó en los Web Services los mapeos de requests y responses y los mensajes localizados de Process Monitoring y Traceability (integrados mediante pull requests a `develop`), y en la Web Application el reporte de sesión con exportación a CSV y las correcciones del sondeo de lecturas. Las ramas `feature/*` de los Web Services fueron trabajadas por más de un integrante y se integraron en `develop` mediante pull requests y merges, lo que explica que los tres aparezcan como contribuidores del mismo bounded context.

El gráfico resume los commits (sin merges) por integrante y repositorio registrados en las ramas `develop` entre el 6 de octubre y el 13 de noviembre de 2026:

<p align="center"><img src="assets/img/5.chapter-v/5.2.3.8-sprint-3-commits-by-member.png" alt="Commits del Sprint 3 por integrante y repositorio"></p>

| Repositorio | Contribuidor (usuario de GitHub) | Commits del Sprint 3 |
|---|---|---|
| `reliant-platform` | scarletriveraaguilar-spec | 131 |
| `reliant-platform` | MrBaru | 123 |
| `reliant-platform` | genixmvp | 110 |
| `reliant-webapp` | scarletriveraaguilar-spec | 42 |
| `reliant-webapp` | genixmvp | 25 |
| `reliant-webapp` | MrBaru | 13 |
| `reliant-website` | genixmvp | 4 |
| `reliant-website` | scarletriveraaguilar-spec | 1 |
| `reliant-report` | scarletriveraaguilar-spec | 173 |
| `reliant-report` | genixmvp | 8 |

Los gráficos de contribuidores por repositorio se generaron a partir del historial de commits publicado en GitHub (equivalente a Insights → Contributors, sin merges, rango 2026-10-06 a 2026-11-13):

| Repositorio | Contribuidores (commits por semana) |
|---|---|
| `reliant-platform` | <img src="assets/img/5.chapter-v/5.2.3.8-platform-contributors.png" width="720"> |
| `reliant-webapp` | <img src="assets/img/5.chapter-v/5.2.3.8-webapp-contributors.png" width="720"> |
| `reliant-website` | <img src="assets/img/5.chapter-v/5.2.3.8-website-contributors.png" width="720"> |
| `reliant-report` | <img src="assets/img/5.chapter-v/5.2.3.8-report-contributors.png" width="720"> |


La distribución del Sprint 3 corrige en parte el riesgo señalado en el Sprint 2: los tres integrantes contribuyeron a los productos, aunque el backend sigue concentrado en dos personas. Para el Sprint 4 se asignarán los bounded contexts Billing y Notifications de los Web Services y las historias del segmento Asset Owner a Rivera Aguilar y Fernandez Seer, manteniendo una rama `feature/*` por historia.


### 5.2.4. Sprint 4

#### 5.2.4.1. Sprint Planning 4.

El Sprint 4 cerró el Product Backlog del producto. En los Web Services (`reliant-platform`, releases 1.1.0 → 2.0.0 → 2.1.0/2.1.1) se añadieron Billing, los eventos de integración entre bounded contexts, las fachadas ACL de solo consulta, los mensajes de validación localizados, el despliegue con Docker y, en el cierre, las historias que la 2.0.0 aún no cubría: preferencias de usuario, catálogo y mapeo de tags del controlador, parámetros derivados y estado del sistema HVOF, ingesta de telemetría con sesiones sin asignar y verificación de receta, retornos de campo y cumplimiento PCR, patrones recurrentes y frecuencia de fallas, el bounded context Notifications (alertas in-app, escalamiento, correo y newsletter con Mailchimp) y la compartición de plantillas con los certificados visibles para el cliente. En la Web Application (`reliant-webapp`, release 3.0.0) se retiró el fake API, se conectó cada vista nueva a esos endpoints y se abrió la vista consolidada al asset owner. El Landing Page (`reliant-website`, release 4.0.0) actualizó los videos About the Product y About the Team.

| Sprint # | Sprint 4 |
|---|---|
| **Sprint Planning Background** | |
| Date | 2026-11-16 |
| Time | 08:00 PM – 09:30 PM (GMT-5) |
| Location | Reunión virtual en Microsoft Teams |
| Prepared By | Navarro Aldoradin, Carolina Celeste |
| Attendees (to planning meeting) | Navarro Aldoradin, Carolina Celeste / Rivera Aguilar, Scarlet Josefina |
| Sprint 3 Review Summary | En el Sprint 3 se publicaron los Web Services 1.0.0 en Azure App Service con seis bounded contexts (IAM, Equipment, Traceability, Process Monitoring, Fault Diagnosis, Reporting), la Web Application 2.0.0 conectada a ellos y el Landing Page 3.0.0. El Quick Start (registro de organización, sistema HVOF, receta, orden, sesión de rociado con casos de falla y reporte de calidad) se completó de extremo a extremo contra datos persistidos. Billing en el backend, las alertas, la telemetría automática desde el controlador, los retornos de campo y la vista del asset owner se planificaron para el Sprint 4, donde se completaron. |
| Sprint 3 Retrospective Summary | Lo que funcionó: construir cada bounded context en su rama `feature/*` por capas permitió que los tres integrantes avanzaran en paralelo y que los pull requests se revisaran por contexto. Lo que se debe mejorar: varias historias se dieron por cubiertas en la Web Application cuando el backend aún no las implementaba; en este sprint cada historia se cierra primero en los Web Services y recién después en la Web Application, y cada feature termina con el build en verde y sus pruebas unitarias. |
| **Sprint Goal & User Stories** | |
| Sprint 4 Goal | Nuestro foco está en que Reliant acompañe la recuperación completa de un componente sin intervención manual: que la telemetría del equipo llegue sola a la sesión correcta, que la plataforma avise a quien corresponde cuando algo se sale de la banda de calidad o se repite una falla, y que el cliente minero pueda ver sus componentes, sus certificados y cuánto duraron en campo. Creemos que esto convierte a Reliant en la evidencia que el proveedor entrega y en la fuente con la que la minera decide. Esto quedará confirmado cuando una sesión abierta por la telemetría termine asignada, alertada, certificada y comparada con su PCR en la plataforma desplegada. |
| Sprint 4 Velocity | 161 |
| Sum of Story Points | 161 (37 historias cerradas en los Web Services y la Web Application: US05, US06, US10–US12, US17, US20, US24, US29, US31–US34, US37–US43, US49, US51, US52, US55–US58, US61 y las technical stories TS05, TS06, TS10, TS15–TS18, TS20, TS21, según los Story Points de la sección 3.3) |

#### 5.2.4.2. Aspect Leaders and Collaborators.

El equipo del Sprint 4 lo conforman dos integrantes: Fernandez Seer, Mario Alonso se retiró del curso al cierre del Sprint 3, por lo que no figura en esta matriz ni en las evidencias del sprint.

Leyenda: **L** = Leader, **C** = Collaborator, **–** = sin participación; **WS** = Web Services (`reliant-platform`), **WA** = Web Application (`reliant-webapp`), **LP** = Landing Page (`reliant-website`).

| Team Member (Last Name, First Name) | GitHub Username | Integration Events, Facades & Localization (WS) | Billing & Docker (WS) | Equipment & Process Monitoring closure (WS) | Traceability & Fault Diagnosis closure (WS) | Notifications & Reporting closure (WS) | Localized errors & default rules (WA) | Billing & asset owner link (WA) | Backlog closure views (WA) | Videos & release 4.0.0 (LP) | Project Report |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Navarro Aldoradin, Carolina Celeste | genixmvp | C | L | L | L | L | C | L | L | – | L |
| Rivera Aguilar, Scarlet Josefina | scarletriveraaguilar-spec | L | – | C | C | – | L | C | C | L | C |

#### 5.2.4.3. Sprint Backlog 4.

El Sprint Backlog 4 descompone las historias cerradas en el sprint en las features con las que se implementaron: cada tarea corresponde a una rama `feature/*` de los repositorios (Git Flow), con su merge a `develop` y su inclusión en la release indicada. El tablero se gestiona en Trello en la lista Sprint 4 del Product Backlog: [https://trello.com/b/aDFKmtGp/reliant-product-backlog](https://trello.com/b/aDFKmtGp/reliant-product-backlog).

| Sprint # | Sprint 4 | | | | | | |
|---|---|---|---|---|---|---|---|
| **User Story Id** | **User Story Title** | **Work-Item / Task Id** | **Title** | **Description** | **Estimation (Hours)** | **Assigned To** | **Status (To-do / In-Process / To-Review / Done)** |
| TS01 · TS02 | Modelo de dominio sin setters | T201 | Reconstitute aggregates from persistence | Replace the public setters of every aggregate with `reconstitute` factories used only by the persistence assemblers (`feature/aggregate-reconstitution`, WS 1.1.0). | 6 | Rivera Aguilar, Scarlet Josefina | Done |
| TS03 | Errores localizados | T202 | Localize the validation messages | Make the domain guards throw message keys resolved from `messages.properties` / `messages_es.properties` by `Accept-Language` and map them to RFC 9457 problem details (`feature/localized-validation-messages`, WS 1.1.0). | 5 | Rivera Aguilar, Scarlet Josefina | Done |
| US28 · US01 | Reglas por defecto al registrar la organización | T203 | Publish the organization registered integration event | Translate the IAM domain event to `OrganizationRegisteredIntegrationEvent` and seed the FESA default fault rules when a supplier registers; expose `POST /fault-rules/defaults` (`feature/organization-registered-integration-event`, WS 1.1.0). | 5 | Rivera Aguilar, Scarlet Josefina | Done |
| US16 · US19 | Vínculo sesión–orden por evento | T204 | Publish the spray session started integration event | Link spray sessions to recuperations by reacting to `SpraySessionStartedIntegrationEvent` instead of calling Traceability directly; make the facades query-only (`feature/spray-session-started-integration-event`, WS 1.1.0). | 5 | Rivera Aguilar, Scarlet Josefina | Done |
| US13 · US39 | Cliente vinculado a su organización asset owner | T205 | Add the IAM context facade | Resolve the asset owner organization of a customer by RUC through `IamContextFacade` and link existing customers when the organization signs up (`feature/iam-context-facade`, WS 1.1.0). | 4 | Navarro Aldoradin, Carolina Celeste | Done |
| US54 | Publicación de receta | T206 | Move the recipe published reaction to an event handler | React to `RecipePublishedEvent` from an application-layer handler (`feature/recipe-published-event-handler`, WS 1.1.0). | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| TS23 | Despliegue reproducible | T207 | Add the Docker deployment | Multi-stage `Dockerfile`, `docker-compose` for a containerized database, for the production image and for the Azure image, with environment-driven profiles (`feature/local-docker-deployment`, WS 1.1.0). | 4 | Navarro Aldoradin, Carolina Celeste | Done |
| TS22 | Pruebas unitarias | T208 | Cover the domain and the facades with unit tests | JUnit 5 and Mockito tests for `Result`, problem details, recipe events, customer linking, the IAM facade and the integration event handlers (`feature/unit-tests`, WS 1.1.0). | 4 | Navarro Aldoradin, Carolina Celeste | Done |
| US05 · US06 | Selección de plan · Consulta y vigencia de suscripción | T209 | Add the Billing bounded context | Plan catalog seeded on startup, subscriptions with one active per organization, 30-day trial on sign-up, `GET /plans`, `GET/POST /subscriptions` and their tests (`feature/add-billing-bounded-context`, WS 2.0.0). | 8 | Navarro Aldoradin, Carolina Celeste | Done |
| US33 · US58 · TS21 | Preferencias de notificación · Unidades de medida preferidas | T210 | Add user preferences | `UserPreferences` aggregate, `GET/PUT /users/me/preferences` and `IamContextFacade.fetchEmailAlertRecipients` (`feature/user-preferences`, WS 2.1.0). | 4 | Navarro Aldoradin, Carolina Celeste | Done |
| US10 · US11 · TS05 · TS06 | Importación del catálogo de tags · Confirmación de mapeo | T211 | Add the controller tag catalog | `ControllerTag` entity, import with normalized types and proposed roles, mapping confirmation with one tag per parameter (`feature/controller-tag-catalog`, WS 2.1.0). | 6 | Navarro Aldoradin, Carolina Celeste | Done |
| US55 · TS20 · US12 | Parámetros derivados · Cambio de estado de sistema HVOF | T212 | Add derived parameters and the HVOF system status | `DerivedParameter` value object on recipes, `PUT /recipes/{id}/derived-parameters`, `PATCH /hvof-systems/{id}/status` and the new facade queries (`feature/derived-parameters-and-system-status`, WS 2.1.0). | 4 | Navarro Aldoradin, Carolina Celeste | Done |
| US52 · TS10 · US57 · US56 · US24 · US20 | Telemetría desde el controlador · Sesiones no asignadas · Receta no correspondiente · Historial por sistema | T213 | Add telemetry ingress and recipe verification | `POST /hvof-systems/{id}/readings`, UNASSIGNED sessions, `PATCH /spray-sessions/{id}/assignment`, recipe verification, automatic passes, `GET /hvof-systems/{id}/spray-sessions` and the telemetry simulator (`feature/telemetry-ingress-and-recipe-verification`, WS 2.1.0). | 8 | Navarro Aldoradin, Carolina Celeste | Done |
| US40 · TS15 · US42 · TS16 · US43 · US17 · US39 | Retorno de campo · Cumplimiento PCR · Falla prematura · Historial de componente · Vista consolidada | T214 | Add field returns and PCR compliance | `FieldReturn` aggregate with `PcrOutcome`, `PrematureFailureDetectedEvent`, `GET /pcr-compliance`, `GET /components/{id}/history` and the consolidated component list for asset owners (`feature/field-returns-and-pcr-compliance`, WS 2.1.0). | 7 | Navarro Aldoradin, Carolina Celeste | Done |
| US29 · US38 · US32 | Patrón recurrente · Frecuencia de fallas | T215 | Add recurring patterns and the fault frequency report | Recurrence threshold and period, `RecurringFaultPatternDetectedEvent`, `GET /fault-cases/frequency`, `GET /fault-cases/recurring-patterns` (`feature/recurring-patterns-and-fault-frequency`, WS 2.1.0). | 4 | Navarro Aldoradin, Carolina Celeste | Done |
| US31 · US32 · US34 · US51 · TS17 · US49 · TS18 | Alertas · Atención y escalamiento · Correo · Newsletter | T216 | Add the Notifications bounded context | `Alert` aggregate raised from six integration events, deduplication, `GET /alerts`, `PATCH /alerts/{id}/attention`, escalation job, Mailchimp Transactional e-mail, `POST /newsletter/subscriptions` with the Mailchimp audience (`feature/notifications-bounded-context`, WS 2.1.0). | 8 | Navarro Aldoradin, Carolina Celeste | Done |
| US61 · US41 · US37 | Compartición de plantillas · Certificado para el cliente | T217 | Add template sharing and customer certificates | `TemplateVisibility`, `PATCH /report-templates/{id}/sharing`, `GET /generated-reports?componentId=` for asset owners (`feature/report-sharing-and-customer-certificates`, WS 2.1.0). | 4 | Navarro Aldoradin, Carolina Celeste | Done |
| TS22 | Pruebas unitarias | T218 | Cover the backlog-closure aggregates with unit tests | Tests for `UserPreferences`, `Controller` tag mapping, `DerivedParameter`, `SpraySession`, `FieldReturn`, `FaultCase`, `Alert`, `AlertCommandServiceImpl` and `ReportTemplate` visibility (`feature/unit-tests-for-backlog-closure`, WS 2.1.0). | 4 | Navarro Aldoradin, Carolina Celeste | Done |
| — | Releases de los Web Services | T219 | Release 1.1.0, 2.0.0, 2.1.0 and hotfix 2.1.1 | Version bumps, CHANGELOG, README, ADR-0012 to ADR-0019, Docker image tags, GitHub releases and Azure deployment. | 4 | Navarro Aldoradin, Carolina Celeste | Done |
| TS03 | Errores localizados | T220 | Add the Accept-Language interceptor | Send the UI language on every request and surface the localized problem details (`feature/accept-language-interceptor`, WA 3.0.0). | 2 | Rivera Aguilar, Scarlet Josefina | Done |
| US28 | Gestión del catálogo de reglas | T221 | Restore the default fault rules from the UI | "Restore FESA defaults" action and empty state in the rules view (`feature/restore-default-fault-rules`, WA 3.0.0). | 2 | Rivera Aguilar, Scarlet Josefina | Done |
| US13 · US39 | Cliente vinculado a su asset owner | T222 | Show the asset owner link of a customer | "Asset owner" column and RUC hint in the customer views (`feature/link-asset-owner-by-ruc`, WA 3.0.0). | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US05 · US06 | Billing real | T223 | Remove the fake API | Drop `json-server`, point Billing to the platform and list the subscriptions of the signed-in organization (`feature/remove-fake-api`, WA 3.0.0). | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US06 | Consulta y vigencia de suscripción | T224 | Show the subscription in the account menu | Subscription banner, account menu links, change-plan action and trial notice at sign-up (`feature/show-subscription-in-account-menu`, WA 3.0.0). | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US31 · US34 · US33 · US58 | Alertas · Preferencias | T225 | Add the alerts view and the user preferences form | Notifications context with the toolbar bell, alerts view with filters and attention, preferences form for units and alert channels (`feature/alerts-and-user-preferences`, WA 3.0.0). | 6 | Navarro Aldoradin, Carolina Celeste | Done |
| US10 · US11 · US12 | Tags del controlador · Estado del sistema | T226 | Add the controller tag mapping view and the status change | Catalog import, role review and mapping confirmation per tag; status chip with menu (`feature/controller-tag-mapping-and-system-status`, WA 3.0.0). | 5 | Navarro Aldoradin, Carolina Celeste | Done |
| US55 | Parámetros derivados | T227 | Add the derived parameters dialog | Define the derived parameters of a draft recipe from the recipes tab (`feature/recipe-derived-parameters`, WA 3.0.0). | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US52 · US57 · US56 · US24 | Sesiones de telemetría | T228 | Show and assign telemetry sessions | Unassigned status and banner, assignment dialog, recipe verification chips, live spraying indicator and the sessions tab per HVOF system (`feature/telemetry-sessions-and-assignment`, WA 3.0.0). | 5 | Navarro Aldoradin, Carolina Celeste | Done |
| US40 · US42 · US43 · US17 · US39 | Retornos de campo · PCR · Vista del asset owner | T229 | Add field returns, component history and PCR compliance | Component detail with history and field return registration, PCR compliance report, consolidated list for asset owners (`feature/field-returns-and-pcr-compliance`, WA 3.0.0). | 6 | Navarro Aldoradin, Carolina Celeste | Done |
| US29 · US38 | Patrones recurrentes · Frecuencia de fallas | T230 | Add the fault frequency report | Recurring patterns with period and threshold, frequency chart and table, recurring badge in the case list (`feature/fault-frequency-and-recurring-patterns`, WA 3.0.0). | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| US61 · US41 | Compartir plantillas · Certificados del cliente | T231 | Add template sharing and the component certificates | Share dialog (private / organization / users), read-only foreign templates, certificates section in the component detail (`feature/template-sharing-and-customer-certificates`, WA 3.0.0). | 3 | Navarro Aldoradin, Carolina Celeste | Done |
| — | Release de la Web Application | T232 | Release 3.0.0 | CHANGELOG, `package.json`, production build, GitHub release and Azure deployment. | 2 | Navarro Aldoradin, Carolina Celeste | Done |
| US44 · US45 | Videos About | T233 | Update the About videos and release 4.0.0 | Embed the Sprint 4 About the Product and About the Team videos in the Landing Page (`release/4.0.0`, LP 4.0.0). | 2 | Rivera Aguilar, Scarlet Josefina | Done |
| — | Informe | T234 | Update the project report for the final delivery | Sprint 4 section, sprint goals in business language, complete sprint backlogs, core-first ordering of the architecture diagrams, domain class diagrams per aggregate and the test users annex. | 6 | Navarro Aldoradin, Carolina Celeste | Done |

#### 5.2.4.4. Development Evidence for Sprint Review.

Los commits del Sprint 4 se realizaron en ramas `feature/*` integradas a `develop` con merges `--no-ff` y publicadas con ramas `release/*` (y un `hotfix/*`) según Git Flow; las ramas se conservan en GitHub. Entre el 2026-11-14 y el 2026-11-29 `reliant-platform` registra 120 commits sin contar merges (61 de genixmvp y 59 de scarletriveraaguilar-spec), `reliant-webapp` 29 (17 de genixmvp y 12 de scarletriveraaguilar-spec) y `reliant-website` 3 (scarletriveraaguilar-spec).

| Repositorio | Releases del Sprint 4 | Etiquetas | Ramas |
|---|---|---|---|
| `reliant-platform` | 1.1.0 (eventos de integración, fachadas, localización, Docker) · 2.0.0 (Billing) · 2.1.0 (cierre del backlog) · 2.1.1 (hotfix de compilación) | `1.1.0`, `2.0.0`, `2.1.0`, `2.1.1` | `main`, `develop`, `release/1.1.0`, `release/2.0.0`, `release/2.1.0`, `hotfix/2.1.1`, 18 ramas `feature/*` |
| `reliant-webapp` | 3.0.0 (errores localizados, billing real, cierre del backlog) | `3.0.0` | `main`, `develop`, `release/3.0.0`, 12 ramas `feature/*` |
| `reliant-website` | 4.0.0 (videos About del Sprint 4) | `4.0.0` | `main`, `develop`, `release/4.0.0` |

**Web Services — `reliant-platform`** (merges de features y releases en `develop`/`main`)

| Repositorio | Rama | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| reliant-platform | develop | 199653a | merge: integrate localized validation messages | Domain guards throw message keys resolved by Accept-Language | 2026-11-24 |
| reliant-platform | develop | a4c786e | Merge branch 'feature/aggregate-reconstitution' into develop | Aggregates rebuilt from persistence through reconstitute factories | 2026-11-24 |
| reliant-platform | develop | 38950d0 | merge: integrate organization-registered-integration-event into develop | Default fault rules seeded when a supplier organization registers | 2026-11-25 |
| reliant-platform | develop | e323cf5 | Merge branch 'feature/spray-session-started-integration-event' into develop | Sessions linked to recuperations through the integration event | 2026-11-25 |
| reliant-platform | develop | ab21b46 | Merge branch 'feature/iam-context-facade' into develop | Customers linked to their asset owner organization by RUC | 2026-11-25 |
| reliant-platform | develop | a333151 | Merge branch 'feature/recipe-published-event-handler' into develop |  | 2026-11-26 |
| reliant-platform | develop | 275aa4a | Merge branch 'feature/local-docker-deployment' into develop | Dockerfile and compose files for local, production and Azure images | 2026-11-28 |
| reliant-platform | develop | 07d7f81 | Merge branch 'feature/unit-tests' into develop |  | 2026-11-28 |
| reliant-platform | develop | 9454ba5 | Merge branch 'feature/add-billing-bounded-context' into develop | Plans, subscriptions and the trial started on sign-up | 2026-11-28 |
| reliant-platform | main | cc755ca | Merge branch 'release/2.0.0' into main | Release 2.0.0 | 2026-11-28 |
| reliant-platform | develop | 8f1604b | Merge branch 'feature/user-preferences' into develop | GET/PUT /users/me/preferences | 2026-11-29 |
| reliant-platform | develop | 0527dd1 | Merge branch 'feature/controller-tag-catalog' into develop | Tag import, normalized types, proposed roles and mapping confirmation | 2026-11-29 |
| reliant-platform | develop | 227a8ed | Merge branch 'feature/derived-parameters-and-system-status' into develop |  | 2026-11-29 |
| reliant-platform | develop | 31a8040 | Merge branch 'feature/telemetry-ingress-and-recipe-verification' into develop | Telemetry per HVOF system, unassigned sessions, recipe verification, automatic passes | 2026-11-29 |
| reliant-platform | develop | a409ff5 | Merge branch 'feature/field-returns-and-pcr-compliance' into develop | Field returns, PCR outcome, compliance report and asset owner views | 2026-11-29 |
| reliant-platform | develop | 4989bca | Merge branch 'feature/recurring-patterns-and-fault-frequency' into develop |  | 2026-11-29 |
| reliant-platform | develop | 22de70c | Merge branch 'feature/notifications-bounded-context' into develop | Alerts raised from integration events, escalation, Mailchimp e-mail and newsletter | 2026-11-29 |
| reliant-platform | develop | 97bf9c6 | Merge branch 'feature/report-sharing-and-customer-certificates' into develop |  | 2026-11-29 |
| reliant-platform | develop | a39adaa | Merge branch 'feature/unit-tests-for-backlog-closure' into develop |  | 2026-11-29 |
| reliant-platform | main | 96b5703 | Merge branch 'release/2.1.0' into main | Release 2.1.0 | 2026-11-29 |
| reliant-platform | main | f7402eb | Merge branch 'hotfix/2.1.1' | Compilation fix of the 2.1.0 release | 2026-11-29 |

**Web Application — `reliant-webapp`**

| Repositorio | Rama | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| reliant-webapp | develop | 8712b55 | Merge branch 'feature/accept-language-interceptor' into develop | UI language sent on every request; localized problem details | 2026-11-25 |
| reliant-webapp | develop | 0bb9ac5 | Merge branch 'feature/restore-default-fault-rules' into develop |  | 2026-11-25 |
| reliant-webapp | develop | 5a06cf4 | Merge branch 'feature/link-asset-owner-by-ruc' into develop |  | 2026-11-29 |
| reliant-webapp | develop | 692626b | Merge branch 'feature/remove-fake-api' into develop | Billing served by the platform; json-server removed | 2026-11-29 |
| reliant-webapp | develop | abf9a03 | Merge branch 'feature/show-subscription-in-account-menu' into develop |  | 2026-11-29 |
| reliant-webapp | develop | 0f20d95 | Merge branch 'feature/alerts-and-user-preferences' into develop | Alerts view, toolbar bell and preferences form | 2026-11-29 |
| reliant-webapp | develop | cb5fcea | Merge branch 'feature/controller-tag-mapping-and-system-status' into develop |  | 2026-11-29 |
| reliant-webapp | develop | 60774ff | Merge branch 'feature/recipe-derived-parameters' into develop |  | 2026-11-29 |
| reliant-webapp | develop | 500f8aa | Merge branch 'feature/telemetry-sessions-and-assignment' into develop | Unassigned sessions, assignment, recipe verification, sessions per system | 2026-11-29 |
| reliant-webapp | develop | 0f6df46 | Merge branch 'feature/field-returns-and-pcr-compliance' into develop | Component history, field returns, PCR compliance, asset owner list | 2026-11-29 |
| reliant-webapp | develop | 934c1e7 | Merge branch 'feature/fault-frequency-and-recurring-patterns' into develop |  | 2026-11-29 |
| reliant-webapp | develop | e846374 | Merge branch 'feature/template-sharing-and-customer-certificates' into develop |  | 2026-11-29 |

**Landing Page — `reliant-website`**

| Repositorio | Rama | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| reliant-website | develop | 89e3e65 | feat(about): update product and team videos for Sprint 4 |  | 2026-11-29 |
| reliant-website | develop | f924afa | chore(merge): integrate release/4.0.0 into develop |  | 2026-11-29 |

#### 5.2.4.5. Execution Evidence for Sprint Review.

El recorrido del Sprint Review se ejecutó sobre la Web Application 3.0.0 y los Web Services 2.1.1 desplegados en Azure, con los usuarios de prueba del Anexo C; está grabado en el video About the Product del Sprint 4 (sección 5.4), del que se toman las escenas listadas a continuación.

| # | Historias | Evidencia en el video |
|---|---|---|
| 1 | US10 · US11 | Importación del catálogo de tags del controlador (CSV exportado del PLC) y confirmación del mapeo de `FDR.Oxygen_Flow` → `oxygen_flow` (lpm), `HVOF.Recipe_Number` → número de receta y `HVOF.Spray_On` → rociado activo desde el detalle del sistema HVOF. |
| 2 | US55 · US12 | Parámetro derivado `oxygen_fuel_ratio = oxygen_flow / fuel_flow` en la receta y cambio de estado del sistema HVOF desde el chip de estado; la telemetría se rechaza mientras el sistema no está activo. |
| 3 | US52 · US57 | El simulador de telemetría envía lotes sin sesión activa: la plataforma abre una sesión *Sin asignar* y la Web Application la muestra con el banner y el botón *Asignar*. |
| 4 | US57 · US56 | Asignación de la sesión a una orden y receta; chips de verificación de receta (*Verificada* / *No coincide*) y pasadas abiertas y cerradas automáticamente con el flag de rociado. |
| 5 | US31 · US32 · US34 | Campana con alertas pendientes, vista de Alertas con filtros por estado y severidad, enlace al caso de falla y *Marcar como atendida*. |
| 6 | US29 · US38 | Reporte de frecuencia de fallas (patrones recurrentes con periodo y umbral, gráfico y tabla por sistema · parámetro · banda) y badge *recurrente* en la lista de casos. |
| 7 | US40 · US42 · US43 · US17 | Detalle del componente con su historial (recuperaciones y sesiones) y registro del retorno de campo con el resultado PCR calculado por la plataforma. |
| 8 | US42 | Cumplimiento PCR agrupado por proveedor, modelo de máquina y tipo de componente. |
| 9 | US39 · US41 | Con el usuario de la minera: lista consolidada de componentes con proveedor y última entrega, y certificados del componente. |
| 10 | US61 | Compartición de una plantilla de reporte con usuarios específicos. |
| 11 | US33 · US58 · US06 | Preferencias de unidades y canal de correo, y suscripción vigente en el menú de cuenta. |

#### 5.2.4.6. Services Documentation Evidence for Sprint Review.

La documentación OpenAPI de los Web Services 2.1.x está publicada en [https://reliant-platform-fubjgrh4hvakahgk.westus3-01.azurewebsites.net/swagger-ui/index.html](https://reliant-platform-fubjgrh4hvakahgk.westus3-01.azurewebsites.net/swagger-ui/index.html). Endpoints añadidos en el Sprint 4:

| Bounded Context | Endpoint | Historias |
|---|---|---|
| Billing | `GET /api/v1/plans`, `GET /api/v1/plans/{id}`, `GET/POST /api/v1/subscriptions`, `GET /api/v1/subscriptions/{id}` | US05, US06 |
| IAM | `GET/PUT /api/v1/users/me/preferences` | US33, US58 |
| Equipment | `POST /api/v1/hvof-systems/{id}/controllers/{controllerId}/tags/import`, `GET .../tags`, `PATCH .../tags/{tagId}/mapping`, `PATCH /api/v1/hvof-systems/{id}/status`, `PUT /api/v1/recipes/{id}/derived-parameters` | US10, US11, US12, US55 |
| Process Monitoring | `POST /api/v1/hvof-systems/{id}/readings?timeZone=`, `PATCH /api/v1/spray-sessions/{id}/assignment`, `GET /api/v1/hvof-systems/{id}/spray-sessions?from=&to=` | US52, US57, US56, US24 |
| Traceability | `POST/GET /api/v1/components/{id}/field-returns`, `GET /api/v1/field-returns/{id}`, `GET /api/v1/components/{id}/history`, `GET /api/v1/pcr-compliance?groupBy=`, `GET /api/v1/components` consolidado para asset owners | US40, US42, US43, US17, US39 |
| Fault Diagnosis | `POST /api/v1/fault-rules/defaults`, `GET /api/v1/fault-cases/frequency`, `GET /api/v1/fault-cases/recurring-patterns` | US28, US29, US38 |
| Notifications | `GET /api/v1/alerts`, `GET /api/v1/alerts/{id}`, `PATCH /api/v1/alerts/{id}/attention`, `POST /api/v1/newsletter/subscriptions` | US31–US34, US51, US49 |
| Reporting | `PATCH /api/v1/report-templates/{id}/sharing`, `GET /api/v1/generated-reports?componentId=` | US61, US41 |

<p align="center"><img src="assets/img/5.chapter-v/5.2.4/5.2.4.6-swagger-alerts.png" alt="Documentación OpenAPI del bounded context Notifications" width="720"></p>

Cada endpoint documenta sus respuestas RFC 9457 (`400 VALIDATION_ERROR`, `403 ACCESS_FORBIDDEN`, `404 *_NOT_FOUND`, `409 *_CONFLICT`, `422 BUSINESS_RULE_VIOLATION`, `503 SERVICE_UNAVAILABLE`) con el mensaje localizado según `Accept-Language`.

#### 5.2.4.7. Software Deployment Evidence for Sprint Review.

| Producto | Versión | URL | Despliegue |
|---|---|---|---|
| Web Services | 2.1.1 | [https://reliant-platform-fubjgrh4hvakahgk.westus3-01.azurewebsites.net/swagger-ui/index.html](https://reliant-platform-fubjgrh4hvakahgk.westus3-01.azurewebsites.net/swagger-ui/index.html) | GitHub Actions desde `main` → Azure App Service (Linux, Java 21) con Azure Database for MySQL; variables `DATABASE_*`, `JWT_SECRET`, `CORS_ALLOWED_ORIGINS`, `MAILCHIMP_*`, `ALERT_ESCALATION_MINUTES`, `FAULT_RECURRENCE_*` en App settings. La imagen también se construye con el `Dockerfile` multi-stage y se verifica en local con `docker-compose.container-db.yml` y `docker-compose.prod.yml` |
| Web Application | 3.0.0 | [https://reliant-web-application-hsa3asb7axaph6hf.chilecentral-01.azurewebsites.net](https://reliant-web-application-hsa3asb7axaph6hf.chilecentral-01.azurewebsites.net) | GitHub Actions desde `main` → Azure App Service (Node.js, PM2) sirviendo el build de producción de Angular |
| Landing Page | 4.0.0 | [https://upc-pre-202620-1asi0729-7753-innovacorp.github.io/reliant-website/](https://upc-pre-202620-1asi0729-7753-innovacorp.github.io/reliant-website/) | GitHub Pages desde `main` |

El orden de publicación fue Web Services primero (la Web Application 3.0.0 consume los endpoints de la 2.1.x) y luego Web Application y Landing Page.

<p align="center"><img src="assets/img/5.chapter-v/5.2.4/5.2.4.7-github-actions-platform.png" alt="GitHub Actions del despliegue de los Web Services 2.1.1" width="720"></p>

<p align="center"><img src="assets/img/5.chapter-v/5.2.4/5.2.4.7-azure-app-settings.png" alt="App settings del App Service reliant-platform" width="720"></p>

<p align="center"><img src="assets/img/5.chapter-v/5.2.4/5.2.4.7-swagger-2.1.png" alt="Swagger UI de los Web Services 2.1.1 desplegados" width="720"></p>

<p align="center"><img src="assets/img/5.chapter-v/5.2.4/5.2.4.7-github-actions-webapp.png" alt="GitHub Actions del despliegue de la Web Application 3.0.0" width="720"></p>

#### 5.2.4.8. Team Collaboration Insights during Sprint.

| Repositorio | Commits del sprint (sin merges) | genixmvp | scarletriveraaguilar-spec |
|---|---|---|---|
| `reliant-platform` | 120 | 61 | 59 |
| `reliant-webapp` | 29 | 17 | 12 |
| `reliant-website` | 3 | 0 | 3 |
| `reliant-report` | — | Sprint 4, sprint goals, sprint backlogs, diagramas y anexos | Videos, evidencias de validación y Product Backlog en Trello |

El trabajo de los Web Services se repartió por bounded context en ramas `feature/*`: Rivera Aguilar llevó los eventos de integración, la reconstitución de agregados y la localización de errores (release 1.1.0), y Navarro Aldoradin Billing, Docker, las fachadas y el cierre del backlog (releases 2.0.0 y 2.1.x). En la Web Application cada feature del backend tuvo su contraparte en una rama propia, y la release 3.0.0 se publicó recién con los Web Services 2.1.x desplegados. Los gráficos de contribuidores de GitHub (Insights → Contributors) de cada repositorio reflejan esta distribución para el rango 2026-11-14 → 2026-11-29.

**Web Services — `reliant-platform`** (Insights → Contributors, últimos 3 meses; las semanas del 16 al 29 de noviembre corresponden al Sprint 4)

<p align="center"><img src="assets/img/5.chapter-v/5.2.4/5.2.4.8-contributors-platform.png" alt="Contribuidores de reliant-platform" width="720"></p>

**Web Application — `reliant-webapp`**

<p align="center"><img src="assets/img/5.chapter-v/5.2.4/5.2.4.8-contributors-webapp.png" alt="Contribuidores de reliant-webapp" width="720"></p>

**Landing Page — `reliant-website`**

<p align="center"><img src="assets/img/5.chapter-v/5.2.4/5.2.4.8-contributors-website.png" alt="Contribuidores de reliant-website" width="720"></p>

**Informe — `reliant-report`**

<p align="center"><img src="assets/img/5.chapter-v/5.2.4/5.2.4.8-contributors-report.png" alt="Contribuidores de reliant-report" width="720"></p>

## 5.3. Validation Interviews.

Las entrevistas de validación verifican, con usuarios de los dos segmentos objetivo, que las funcionalidades implementadas en la Web Application resuelven las tareas que motivaron las User Stories del sprint, y recogen observaciones de usabilidad para el siguiente sprint.

### 5.3.1. Diseño de Entrevistas.

**Objetivo.** Validar que un Recuperation Supplier puede registrar su equipamiento, recetas y órdenes de recuperación y ejecutar y revisar una sesión de rociado de extremo a extremo en la Web Application desplegada, y recoger la percepción de un Asset Owner sobre la información que necesita revisar de esas sesiones.

**Participantes.** Tres entrevistados por segmento, con el mismo perfil de las entrevistas de needfinding (sección 2.2.1): ingenieros de calidad, supervisores de operación o de mantenimiento y operadores de recubrimiento HVOF para el segmento Recuperation Supplier, e ingenieros de confiabilidad o analistas de compras de una empresa minera para el segmento Asset Owner.

**Modalidad.** Sesiones remotas por Microsoft Teams de 20 a 25 minutos, grabadas con consentimiento del entrevistado. El entrevistado comparte pantalla y usa la Web Application desplegada (https://reliant-web-application-hsa3asb7axaph6hf.chilecentral-01.azurewebsites.net) con una cuenta de prueba de su segmento, mientras un integrante modera y otro registra observaciones.

**Estructura.**

| Bloque | Duración | Contenido |
|---|---|---|
| Introducción | 3 min | Presentación del equipo, propósito de la sesión y consentimiento de grabación |
| Perfil | 2 min | Rol, empresa, experiencia y herramientas que usa hoy |
| Tareas guiadas | 12 a 15 min | El entrevistado resuelve los escenarios de su segmento pensando en voz alta |
| Valoración | 3 min | Calificación de cada escenario en una escala de 1 a 5 (facilidad y utilidad) |
| Cierre | 2 min | Lo que más y lo que menos valoró, y qué agregaría |

**Escenarios por segmento.**

| Segmento | Escenario | User Stories validadas | Pregunta de seguimiento |
|---|---|---|---|
| Recuperation Supplier | Iniciar sesión, cambiar el idioma y recorrer el menú de la aplicación | US02, US65, US66, US67 | ¿Encontró cada sección donde esperaba? |
| Recuperation Supplier | Registrar un cliente, un componente y su orden de recuperación con OF y WO | US13, US14, US15 | ¿Faltó algún dato que hoy registra en su proceso? |
| Recuperation Supplier | Revisar el sistema HVOF, sus subsistemas y partes, y editar una receta con sus bandas de umbral | US07, US08, US53, US54 | ¿Las bandas reflejan cómo define hoy las tolerancias de una receta? |
| Recuperation Supplier | Iniciar una sesión de rociado, seguir sus lecturas por banda y completarla o abortarla | US19, US21, US22, US23 | ¿La vista le permitiría reaccionar a tiempo ante una desviación? |
| Recuperation Supplier | Buscar una sesión anterior en el historial por sistema, orden y fechas | US24 | ¿Esta información le ayudaría a responder un reclamo del cliente? |
| Recuperation Supplier | Revisar los usuarios y roles, el plan y la suscripción de la organización | US03, US04, US05, US06 | ¿Los roles corresponden a cómo se organiza su equipo? |
| Asset Owner | Registrar la organización e iniciar sesión | US01, US02 | ¿El registro fue claro para su tipo de organización? |
| Asset Owner | Revisar con el moderador el historial de sesiones y las lecturas de un componente recuperado | US22, US24 | ¿Qué información adicional necesitaría para evaluar a su proveedor? |

**Métricas.** Tasa de escenarios completados sin ayuda, tiempo por escenario, calificación promedio de facilidad y utilidad (1 a 5) y observaciones de usabilidad clasificadas según las heurísticas de Nielsen.

### 5.3.2. Registro de Entrevistas.

Las sesiones de validación se realizaron sobre la Web Application 2.0.2 conectada a los Web Services, con participantes de los segmentos Recuperation Supplier y Asset Owner. Se registra cada entrevista con los datos del participante, la duración, el enlace al video, la captura y el resumen de los aspectos más y menos valorados; las sesiones están consolidadas en el video `upc-pre-202620-1asi0729-7753-innovacorp-validation-sprint-3`.


### Segmento 1: Recuperation Supplier

#### Entrevista 1: Cristian Rimac

| Campo | Detalle |
|---|---|
| Nombres y apellidos | Cristian Rimac |
| Edad | 29 años |
| Distrito | San Miguel |
| Ocupación | Ingeniero de Proyectos, Desarrollo e Investigación |
| Timing de inicio | 00:00 |
| Duración | 8 minutos 28 segundos |
| URL | [Ver entrevista](https://acortar.link/Qft8Xq) |
| Screenshot | <img src="assets/img/5.chapter-v/5.3.validation-interviews/5.3.2.interviews-records/segment-1-recuperation-supplier/cristian-rimac-interview-photo.png" width="640" alt="Entrevista de validación con Cristian Rimac"> |
| **Resumen** | **Lo más valorado:** La posibilidad de centralizar la información de clientes, componentes, órdenes de recuperación y sesiones de rociado en una sola plataforma. **Lo menos valorado:** Algunas opciones técnicas podrían necesitar explicaciones adicionales para facilitar su comprensión. **Comentarios sobre la experiencia:** La plataforma permitiría organizar mejor los procesos de recuperación, consultar los registros de los componentes y realizar el seguimiento de las sesiones de rociado. Como oportunidades de mejora, se consideran útiles los filtros adicionales, los espacios para registrar observaciones y las explicaciones de los parámetros técnicos. |

#### Entrevista 2: Sergio Collacunto

| Campo | Detalle |
|---|---|
| Nombres y apellidos | Sergio Collacunto |
| Edad | 27 años |
| Distrito | Surquillo |
| Ocupación | Supervisor de procesos de recuperación de componentes industriales |
| Timing de inicio | 08:28 |
| Duración | 12 minutos 20 segundos |
| URL | [Ver entrevista](https://acortar.link/Qft8Xq) |
| Screenshot | <img src="assets/img/5.chapter-v/5.3.validation-interviews/5.3.2.interviews-records/segment-1-recuperation-supplier/sergio-collacunto-interview-photo.png" width="640" alt="Entrevista de validación con Sergio Collacunto"> |
| **Resumen** | **Lo más valorado:** Poder consultar los componentes, las recetas y las sesiones de rociado desde una misma plataforma. **Lo menos valorado:** Algunas opciones técnicas necesitan explicaciones adicionales, especialmente las relacionadas con los parámetros y las bandas de umbral. **Comentarios sobre la experiencia:** Consideró que las secciones están organizadas y que el registro de clientes, componentes y órdenes facilita identificar cada trabajo. Valoró la posibilidad de configurar recetas HVOF y supervisar las lecturas durante las sesiones de rociado. Propuso incorporar descripciones de parámetros, más filtros de búsqueda y un espacio para registrar observaciones de los componentes. También consideró conveniente contar con planes flexibles según las necesidades de cada organización. |

#### Entrevista 3: Marco Lazo

| Campo | Detalle |
|---|---|
| Nombres y apellidos | Marco Lazo |
| Edad | 24 años |
| Distrito | Lima |
| Ocupación | Supervisor de equipos y componentes |
| Timing de inicio | 20:48 |
| Duración | 6 minutos |
| URL | [Ver entrevista](https://acortar.link/Qft8Xq) |
| Screenshot | <img src="assets/img/5.chapter-v/5.3.validation-interviews/5.3.2.interviews-records/segment-1-recuperation-supplier/marco-lazo-interview-photo.png" width="640" alt="Entrevista de validación con Marco Lazo"> |
| **Resumen** | **Lo más valorado:** La centralización de información, el registro de órdenes y el seguimiento de las sesiones de rociado. **Lo menos valorado:** Algunas opciones técnicas podrían tener explicaciones adicionales para facilitar su comprensión. **Comentarios sobre la experiencia:** Consideró que la plataforma facilita la supervisión de los procesos y la consulta de trabajos anteriores. Valoró la posibilidad de relacionar clientes, componentes y órdenes de recuperación, así como revisar los parámetros de las recetas HVOF. Propuso incorporar más filtros de búsqueda, observaciones sobre las condiciones de los componentes y explicaciones adicionales en algunas opciones técnicas. |

### Segmento 2: Asset Owner

#### Entrevista 1: Noelia Paquiyauri

| Campo | Detalle |
|---|---|
| Nombres y apellidos | Noelia Paquiyauri |
| Edad | 26 años |
| Distrito | Centro de Lima |
| Ocupación | Área de gestión de activos y mantenimiento |
| Timing de inicio | 26:48 |
| Duración | 7 minutos 31 segundos |
| URL | [Ver entrevista](https://acortar.link/Qft8Xq) |
| Screenshot | <img src="assets/img/5.chapter-v/5.3.validation-interviews/5.3.2.interviews-records/segment-2-asset-owner/noelia-paquiyauri-interview-photo.png" width="640" alt="Entrevista de validación con Noelia Paquiyauri"> |
| **Resumen** | **Lo más valorado:** Poder encontrar en una sola plataforma la información de los componentes y consultar sus antecedentes. **Lo menos valorado:** Algunos datos técnicos pueden resultar complicados de entender si no se tiene mucha experiencia con ellos. **Comentarios sobre la experiencia:** Consideró que el registro y el inicio de sesión eran sencillos e intuitivos. Valoró la posibilidad de consultar el historial y las lecturas de los componentes, lo que facilitaría su seguimiento y control. Señaló que confiaría en la evidencia digital siempre que estuviera completa, fuera verificable y se encontrara actualizada. Propuso incluir indicaciones en los campos de registro, explicaciones para los datos técnicos, filtros de búsqueda y opciones para descargar reportes. |

#### Entrevista 2: Christopher

| Campo | Detalle |
|---|---|
| Nombres y apellidos | Christopher Azabache |
| Edad | 27 años |
| Distrito | Surquillo |
| Ocupación | Analista de gestión de activos y mantenimiento |
| Timing de inicio | 34:19 |
| Duración | 6 minutos 49 segundos |
| URL | [Ver entrevista](https://acortar.link/Qft8Xq) |
| Screenshot | <img src="assets/img/5.chapter-v/5.3.validation-interviews/5.3.2.interviews-records/segment-2-asset-owner/christopher-azabache-interview-photo.png" width="640" alt="Entrevista de validación con Christopher Azabache"> |
| **Resumen** | **Lo más valorado:** La posibilidad de consultar el historial de los componentes y tener la información organizada en un solo lugar. **Lo menos valorado:** Algunos datos técnicos podrían ser difíciles de interpretar si no se cuenta con una explicación adicional. **Comentarios sobre la experiencia:** Consideró directo el registro y el inicio de sesión. Valoró la posibilidad de revisar los antecedentes de los componentes y consultar los resultados de su recuperación antes de tomar decisiones. Señaló que confiaría en la evidencia digital si permite verificar su origen y consultar información completa del proceso. Sugirió incorporar ejemplos en algunos campos, filtros más específicos y opciones para descargar reportes con el historial y las lecturas de cada componente. |

#### Entrevista 3: Rivaldo Muñoz

| Campo | Detalle |
|---|---|
| Nombres y apellidos | Rivaldo Muñoz |
| Edad | 25 años |
| Distrito | Lima |
| Ocupación | Supervisor de equipos y componentes |
| Timing de inicio | 41:08 |
| Duración | 7 minutos 3 segundos |
| URL | [Ver entrevista](https://acortar.link/Qft8Xq) |
| Screenshot | <img src="assets/img/5.chapter-v/5.3.validation-interviews/5.3.2.interviews-records/segment-2-asset-owner/rivaldo-munoz-interview-photo.png" width="640" alt="Entrevista de validación con Rivaldo Muñoz"> |
| **Resumen** | **Lo más valorado:** Consultar el historial y las lecturas de los componentes desde una misma plataforma. **Lo menos valorado:** Algunos datos técnicos podrían presentarse de manera más sencilla para facilitar su interpretación. **Comentarios sobre la experiencia:** Consideró que el registro de la organización y el inicio de sesión fueron sencillos. Valoró que los registros permitan revisar los antecedentes del componente y conocer cómo se desarrolló el proceso de recuperación. Señaló que confiaría en la evidencia digital si los registros son completos y verificables. Sugirió incorporar reportes más detallados y filtros por fechas, órdenes y estados de recuperación. |

### Análisis de entrevistas de validación

El análisis se realizó agrupando los resultados de las cinco entrevistas de validación de los dos segmentos objetivo de InnovaCorp, considerando las actividades realizadas por los participantes durante su interacción con la plataforma Reliant. Para el segmento Recuperation Supplier se analizaron la navegación por la plataforma, el registro de clientes y componentes, la gestión de órdenes de recuperación, la configuración de recetas HVOF, el seguimiento de sesiones de rociado, la consulta de historiales y la administración de usuarios. Para el segmento Asset Owner se consideraron el registro de organizaciones, el inicio de sesión y la consulta del historial de sesiones y lecturas de los componentes recuperados.

Los hallazgos se organizaron por segmento para identificar las funcionalidades mejor valoradas, las dificultades encontradas durante la interacción y las oportunidades de mejora propuestas por los participantes. Asimismo, se analizaron las valoraciones de facilidad y utilidad de las tareas, relacionando los resultados con los assumptions establecidos en el Lean UX Process (sección 1.2.2.2), con el propósito de distinguir aquellos aspectos respaldados por las entrevistas de los que requieren una validación adicional.

**Segmento 1: Recuperation Supplier**

| **Aspecto evaluado** | **Hallazgos** | **Entrevistas que lo mencionan** |
|---|---|---|
| Navegación y organización | El menú permite identificar las principales funcionalidades de la plataforma y realizar la navegación sin mayores dificultades. Sin embargo, se considera conveniente incorporar descripciones adicionales en algunas opciones para facilitar la comprensión de los nombres y términos técnicos. | Marco Lazo, Sergio Collacunto y Cristian Rimac|
| Registro de clientes, componentes y órdenes | El registro permite relacionar la información del cliente con los componentes y sus respectivas órdenes de recuperación mediante OF y WO. Los participantes consideraron adecuado el orden de los pasos, pero identificaron la necesidad de incorporar campos para registrar las condiciones iniciales, el estado y las observaciones de los componentes. | Marco Lazo, Sergio Collacunto y Cristian Rimac |
| Configuración de recetas HVOF | La consulta de los sistemas, subsistemas, partes y recetas permite reconocer los parámetros y visualizar las bandas de umbral. Se valoró la posibilidad de modificar las recetas, aunque se propuso incorporar observaciones sobre los cambios realizados y descripciones que expliquen la función de los parámetros. | Marco Lazo, Sergio Collacunto y Cristian Rimac |
| Seguimiento de sesiones de rociado | La visualización de las lecturas por banda permite supervisar los parámetros durante el proceso e identificar posibles desviaciones respecto de los límites establecidos. Los participantes consideraron que esta funcionalidad facilita la toma de decisiones oportunas durante el rociado. | Marco Lazo, Sergio Collacunto y Cristian Rimac |
| Consulta del historial de sesiones | La búsqueda de sesiones anteriores facilita la consulta de trabajos realizados y evita depender de diferentes documentos para revisar los antecedentes. Se identificó la necesidad de incorporar filtros adicionales por código y tipo de componente para localizar información más específica. | Marco Lazo, Sergio Collacunto y Cristian Rimac |
| Administración de usuarios y suscripciones | La gestión de usuarios y la asignación de roles permiten distribuir los permisos según las responsabilidades de cada integrante de la organización. Asimismo, se identificó la conveniencia de ofrecer planes flexibles que se adapten a la cantidad de usuarios y equipos de cada empresa. | Marco Lazo, Sergio Collacunto y Cristian Rimac |

**Segmento 2: Asset Owner**

| **Aspecto evaluado** | **Hallazgos** | **Entrevistas que lo mencionan** |
|---|---|---|
| Registro de la organización | El registro y el inicio de sesión fueron considerados sencillos y fáciles de completar. Sin embargo, se identificó la necesidad de incorporar ejemplos e indicaciones en determinados campos para orientar a los usuarios durante el ingreso de información, especialmente cuando utilizan la plataforma por primera vez. | Rivaldo Muñoz, Christopher Azabache, Noelia Paquiyauri |
| Consulta del historial de componentes | La consulta del historial de sesiones y las lecturas permite conocer los antecedentes de los componentes y revisar cómo se desarrollaron los procesos de recuperación. Los participantes destacaron que esta información facilita el seguimiento y evita depender de diferentes archivos o documentos. | Rivaldo Muñoz, Christopher Azabache, Noelia Paquiyauri |
| Información técnica y evidencia digital | Para evaluar a los proveedores se considera importante disponer de información completa sobre las condiciones del proceso, los parámetros registrados, las fechas de las sesiones y los resultados de las mediciones. La evidencia digital genera confianza cuando su información es verificable, completa y actualizada. | Rivaldo Muñoz, Christopher Azabache, Noelia Paquiyauri |
| Evaluación y seguimiento de proveedores | El historial de los componentes y los resultados de las sesiones permiten revisar los antecedentes de los trabajos realizados y contar con información para evaluar a los proveedores antes de tomar decisiones. | Rivaldo Muñoz, Christopher Azabache, Noelia Paquiyauri |
| Interpretación de datos técnicos | Se identificó que algunos indicadores y datos técnicos pueden resultar difíciles de comprender si no se cuenta con explicaciones adicionales. Por ello, se propuso incorporar descripciones que faciliten su interpretación. | Rivaldo Muñoz, Christopher Azabache, Noelia Paquiyauri |
| Búsqueda y generación de reportes | Los participantes propusieron incorporar filtros por fechas, órdenes de trabajo y estados de recuperación, así como opciones para descargar reportes con el historial y las lecturas de los componentes. | Rivaldo Muñoz, Christopher Azabache, Noelia Paquiyauri |

**Resultados de las valoraciones de las tareas**

Además de los comentarios obtenidos durante las entrevistas, se analizaron las puntuaciones asignadas por los participantes respecto a la facilidad de ejecución y la utilidad de las funcionalidades evaluadas.

| **Segmento** | **Participantes** | **Facilidad promedio** | **Utilidad promedio** |
|---|---:|---:|---:|
| Recuperation Supplier | 3 | 4.33/5 | 4.75/5 |
| Asset Owner | 3 | 4.50/5 | 4.50/5 |

En el segmento Recuperation Supplier, la facilidad promedio fue de 4.33/5 y la utilidad de 4.75/5. Esto refleja una valoración favorable de las funcionalidades relacionadas con el registro de componentes, la configuración de recetas HVOF y el seguimiento de las sesiones de rociado. Las principales oportunidades de mejora se relacionan con la incorporación de observaciones, las explicaciones de parámetros técnicos y los filtros adicionales para consultar componentes y sesiones anteriores.

En el segmento Asset Owner, ambas dimensiones obtuvieron un promedio de 4.50/5. Los resultados reflejan una percepción favorable del registro de organizaciones y de la consulta del historial de los componentes recuperados. No obstante, los participantes identificaron oportunidades de mejora relacionadas con las indicaciones de los campos, la interpretación de información técnica y la búsqueda y descarga de reportes.

**Contraste con los assumptions**

| **Assumption (sección 1.2.2.2)** | **Resultado del análisis de validación** |
|---|---|
| Los parámetros de proceso se pierden o no son consultables (Feature Assumption 1). | Respaldado parcialmente: durante las entrevistas se valoró la posibilidad de consultar las lecturas por banda, las recetas y el historial de sesiones. Asimismo, los participantes destacaron la importancia de centralizar la información y consultar los antecedentes de los procesos. Sin embargo, las entrevistas no demuestran que los parámetros se pierdan actualmente ni permiten determinar la frecuencia de este problema. |
| Vincular cada sesión con su OF, WO y componente permite reconstruir la historia de la pieza (Feature Assumption 2). | Respaldado parcialmente: los participantes de Recuperation Supplier valoraron el registro relacionado de clientes, componentes y órdenes de recuperación, así como la consulta de sesiones anteriores. Además, identificaron la necesidad de contar con filtros adicionales para localizar componentes. Los resultados respaldan la utilidad de relacionar esta información, aunque no comprueban completamente la reconstrucción de toda la historia de la pieza. |
| La presión por trazabilidad proviene del cliente minero (Business Assumption 2). | Respaldado parcialmente: los participantes de ambos segmentos destacaron la importancia de consultar antecedentes, registros y evidencia digital para supervisar los procesos y evaluar proveedores. Sin embargo, las entrevistas no profundizaron específicamente en las exigencias de trazabilidad de los clientes mineros. |
| Las fallas recurrentes no se detectan ni se atribuyen a una parte (Feature Assumption 6). | Respaldado parcialmente: durante las entrevistas se valoró la identificación de desviaciones en las lecturas de las sesiones de rociado y la consulta de antecedentes. No obstante, las actividades realizadas no evaluaron específicamente el registro de fallas recurrentes, su frecuencia ni la identificación de las partes responsables. |
| El registro de vida útil contra el PCR permite evaluar el desempeño real (Feature Assumption 8). | Respaldado parcialmente: los participantes del segmento Asset Owner destacaron la utilidad del historial de sesiones, las fechas de recuperación y los resultados de las mediciones para realizar el seguimiento de los componentes. Sin embargo, no se evaluó directamente la relación entre la vida útil y el PCR, por lo que el supuesto requiere una validación específica. |
| La minera necesita una vista consolidada de sus componentes, sin importar el proveedor (Feature Assumption 10). | Respaldado parcialmente: los participantes de Asset Owner valoraron la consulta del historial y las lecturas de los componentes desde una misma plataforma, destacando la importancia de contar con información organizada para evaluar proveedores y gestionar activos. Sin embargo, no se probó directamente una vista consolidada que integre componentes de diferentes proveedores. |

**Conclusiones del análisis**

1. Las entrevistas de validación evidenciaron que la centralización de la información constituye uno de los aspectos más valorados de Reliant. Los participantes de ambos segmentos destacaron la utilidad de consultar registros, antecedentes y datos técnicos desde una misma plataforma, lo que respalda la importancia de las funcionalidades relacionadas con la gestión de componentes, órdenes y sesiones de recuperación (Epics E03, E04 y E05).

2. En el segmento Recuperation Supplier, las funcionalidades de registro de clientes, componentes y órdenes, configuración de recetas HVOF y seguimiento de sesiones de rociado fueron consideradas útiles para organizar y supervisar los procesos de recuperación. Sin embargo, se identificó la necesidad de incorporar campos de observaciones, explicaciones de los parámetros técnicos y filtros adicionales para facilitar la consulta de información.

3. En el segmento Asset Owner, la consulta del historial de sesiones y las lecturas de los componentes fue especialmente valorada porque permite revisar los antecedentes de recuperación y disponer de información para evaluar a los proveedores. Esto respalda la importancia de las funcionalidades relacionadas con los reportes y la consulta de información histórica (Epic E08).

4. Ambos segmentos identificaron oportunidades de mejora relacionadas con la búsqueda y organización de información. En particular, se propuso incorporar filtros por fechas, órdenes y componentes, así como opciones para descargar reportes y facilitar la interpretación de los datos técnicos. Estas necesidades deben considerarse en las siguientes iteraciones de la plataforma.

5. Finalmente, el seguimiento de los componentes y la consulta de sus antecedentes fueron aspectos relevantes para el segmento Asset Owner. No obstante, la relación entre las sesiones de recuperación, el PCR, la vida útil y las fallas prematuras requiere una validación más específica antes de considerar completamente respaldadas las funcionalidades relacionadas con el seguimiento del desempeño de los componentes (Epic E09).




### 5.3.3. Evaluaciones según heurísticas.

La evaluación se realizó sobre el Landing Page 3.0.0 y la Web Application 2.0.0 (conectada a los Web Services 1.0.0) siguiendo el formato de evaluación de User Experience según heurísticas del curso (Anexo D del enunciado): heurísticas de usabilidad de Nielsen, principios de Inclusive Design (Microsoft) y los criterios de arquitectura de información del *honeycomb* de Morville (findable, usable, credible, accessible, navigable). Cada integrante evaluó de forma independiente las tareas que no implementó y los hallazgos se consolidaron en una sesión conjunta el 2026-11-12; los problemas corregidos antes del cierre del Sprint 3 se indican en la recomendación.

**UX Heuristics & Principles Evaluation — Usability · Inclusive Design · Information Architecture**

| Campo | Valor |
|---|---|
| CARRERA | Ingeniería de Software |
| CURSO | Desarrollo de Aplicaciones Open Source |
| SECCIÓN | 7753 |
| PROFESORES | Bautista Ubillús, Efrain Ricardo |
| AUDITOR | InnovaCorp (Navarro Aldoradin, Carolina Celeste · Rivera Aguilar, Scarlet Josefina) |
| CLIENTE(S) | Usuarios de los segmentos Recuperation Supplier y Asset Owner que participan en las sesiones de validación (sección 5.3.1); la evaluación consolidada la ejecutó el equipo auditor sobre los user flows definidos para dichas sesiones |

**SITE o APP A EVALUAR:**

Reliant — Landing Page (https://upc-pre-202620-1asi0729-7753-innovacorp.github.io/reliant-website/) y Reliant Web Application 2.0.0 (https://reliant-web-application-hsa3asb7axaph6hf.chilecentral-01.azurewebsites.net).

**TAREAS A EVALUAR:**

El alcance de esta evaluación incluye la revisión de la usabilidad de las siguientes tareas:

1. Conocer la propuesta de valor, los planes y registrarse desde el Landing Page según el segmento.
2. Registro de una organización e inicio de sesión en la Web Application.
3. Puesta en marcha con Quick Start y lectura del tablero de operaciones.
4. Registro de clientes, componentes y órdenes de recuperación.
5. Registro de sistemas HVOF, subsistemas y recetas con bandas de umbral.
6. Inicio, monitoreo (Live / Trends) y cierre de una sesión de rociado.
7. Revisión, reconocimiento y resolución de casos de falla; administración de reglas.
8. Análisis de sesión y exportación a CSV.
9. Creación de plantillas de reporte y generación de certificados en PDF.
10. Administración de usuarios y roles, consulta de la suscripción y cambio de idioma.

No están incluidas en esta versión de la evaluación las siguientes tareas:

1. Vista consolidada de componentes y seguimiento de PCR del segmento Asset Owner (Sprint 4).
2. Cambio de plan y pago de la suscripción (Billing en los Web Services, Sprint 4).
3. Notificaciones por correo o mensajería (Notifications, Sprint 4).
4. Ingesta de lecturas desde el gateway del PLC (se evaluó con lecturas simuladas).

**ESCALA DE SEVERIDAD:**

Los errores serán puntuados tomando en cuenta la siguiente escala de severidad:

| Nivel | Descripción |
|---|---|
| 1 | Problema superficial: puede ser fácilmente superado por el usuario o ocurre con muy poca frecuencia. No necesita ser arreglado a no ser que exista disponibilidad de tiempo. |
| 2 | Problema menor: puede ocurrir un poco más frecuentemente o es un poco más difícil de superar para el usuario. Se le debería asignar una prioridad baja resolverlo de cara al siguiente release. |
| 3 | Problema mayor: ocurre frecuentemente o los usuarios no son capaces de resolverlo. Es importante que sea corregido y se le debe asignar una prioridad alta. |
| 4 | Problema muy grave: un error de gran impacto que impide al usuario continuar con el uso de la herramienta. Es imperativo que sea corregido antes del lanzamiento. |

**TABLA RESUMEN:**

| # | Problema | Escala de severidad | Heurística/Principio violada(o) |
|---|---|:-:|---|
| 1 | Completar o abortar una sesión de rociado y resolver un caso de falla se ejecutan con un solo clic, sin confirmación, aunque son acciones irreversibles. | 3 | Usability: Prevención de errores |
| 2 | El pie de página se superponía al contenido en las vistas largas y ocultaba la última fila de las tablas. | 3 | Usability: Estética y diseño minimalista |
| 3 | Las recetas no tienen entrada propia en el menú lateral; solo se crean desde el detalle del sistema HVOF y la ruta directa devuelve "Page not found". | 2 | Information Architecture: Is it findable? |
| 4 | En la pestaña Trends el estado de cada punto (nominal, advertencia, parada) se comunica únicamente con el color del marcador. | 2 | Inclusive Design: Proporciona experiencias comparables (no depender solo del color) |
| 5 | En móvil, el encabezado de la sesión (chips de sistema, orden, receta y botones de acción) ocupa toda la primera pantalla antes de mostrar la primera lectura. | 2 | Inclusive Design: Ofrece experiencias comparables en todos los dispositivos |
| 6 | El editor de plantillas de reporte no muestra migas de pan ni enlace de retorno a la lista; solo ofrece *Cancel* y *Save*. | 2 | Information Architecture: Is it navigable? |
| 7 | El Landing Page publica un número de teléfono de contacto genérico (+51 999 999 999). | 2 | Information Architecture: Is it credible? |
| 8 | El formulario de regla de diagnóstico no explica qué significa *Band* ni ofrece ejemplos de causa probable y acción recomendada; el usuario debe recordar las bandas de la receta. | 1 | Usability: Reconocimiento antes que recuerdo |
| 9 | La vista de suscripción muestra el plan vigente pero no indica cómo cambiarlo ni que esa acción llegará en una versión posterior. | 1 | Information Architecture: Is it usable? |
| 10 | El gráfico "Fault cases by parameter" del tablero aparece vacío, sin mensaje de estado, cuando aún no hay casos. | 1 | Usability: Visibilidad del estado del sistema |
| 11 | Los mensajes de éxito ("Session completed", "Report generated") desaparecen a los tres segundos y no se anuncian a los lectores de pantalla. | 1 | Inclusive Design: Da control al usuario (accesibilidad) |

**DESCRIPCIÓN DE PROBLEMAS:**

**PROBLEMA #1:** Completar o abortar una sesión y resolver un caso de falla no piden confirmación


**Severidad:** 3

**Heurística violada:** Usability – Prevención de errores

**Problema:** En el detalle de la sesión los botones *Complete* y *Abort* cambian el estado de la sesión de inmediato; una vez completada ya no se aceptan lecturas ni se puede reabrir. Lo mismo ocurre con *Mark as resolved* en el caso de falla: el caso pasa a resuelto aunque el campo de notas esté vacío. Durante la evaluación un integrante completó la sesión de demostración por error al intentar abrir el menú de acciones.

<p align="center"><img src="assets/img/5.chapter-v/heuristics/p07-complete-dialog.png" width="720" alt="Sesión completada con un clic, sin confirmación"></p>

<p align="center"><img src="assets/img/5.chapter-v/heuristics/p01-resolve-without-confirmation.png" width="720" alt="Resolución de caso de falla sin confirmación"></p>

**Recomendación:** Mostrar un diálogo de confirmación con el efecto de la acción ("La sesión dejará de recibir lecturas") y, en la resolución del caso, exigir la nota de resolución. Programado para el Sprint 4 (Sprint Backlog 4).

**PROBLEMA #2:** El pie de página se superponía al contenido


**Severidad:** 3

**Heurística violada:** Usability – Estética y diseño minimalista

**Problema:** El pie de página estaba posicionado de forma absoluta en la parte inferior de la ventana, de modo que en las vistas largas (lista de sesiones, análisis de sesión) tapaba la última fila de las tablas y el botón de exportación.

**Recomendación:** Integrar el pie de página en el flujo del layout. **Corregido** en la versión 2.0.0 (rama `fix/footer-overlap`).

**PROBLEMA #3:** Las recetas no son encontrables desde el menú


**Severidad:** 2

**Heurística violada:** Information Architecture – Is it findable?

**Problema:** El menú lateral agrupa en *Equipment* únicamente "HVOF Systems"; las recetas solo aparecen dentro del detalle de cada sistema. Un ingeniero de calidad que busca "la receta #12" debe saber primero a qué sistema pertenece, y la ruta `equipment/recipes/new` no existe.

<p align="center"><img src="assets/img/5.chapter-v/heuristics/p04-recipe-form-units.png" width="720" alt="Ruta de recetas no encontrada"></p>

**Recomendación:** Agregar la entrada *Recipes* al grupo *Equipment* con la lista de recetas de todos los sistemas y filtros por sistema y estado; mantener el acceso desde el sistema HVOF.

**PROBLEMA #4:** El estado de los puntos en Trends depende solo del color


**Severidad:** 2

**Heurística violada:** Inclusive Design – Proporciona experiencias comparables

**Problema:** En el gráfico de tendencia las bandas de la receta se dibujan como franjas de color y los puntos fuera de banda se distinguen del resto solo por el color del marcador (naranja y rojo), sin cambio de forma ni etiqueta. Un usuario con deficiencia en la percepción del color no puede identificar qué lecturas fueron de advertencia o parada.

<p align="center"><img src="assets/img/5.chapter-v/heuristics/p03-trends-color-only.png" width="720" alt="Puntos de tendencia diferenciados solo por color"></p>

**Recomendación:** Usar marcadores distintos por banda (círculo, triángulo, rombo), añadir el texto de la banda en el tooltip y una leyenda con forma y color. Programado para el Sprint 4.

**PROBLEMA #5:** En móvil el encabezado de la sesión desplaza las lecturas fuera de la pantalla


**Severidad:** 2

**Heurística violada:** Inclusive Design – Ofrece experiencias comparables en todos los dispositivos

**Problema:** En un ancho de 390 px los chips de sistema, orden, receta, fechas y estado, el resumen de lecturas y los botones de acción se apilan y ocupan toda la primera pantalla; el operador debe desplazarse para ver la primera tarjeta de lectura, que es la información crítica durante la sesión.

<p align="center"><img src="assets/img/5.chapter-v/heuristics/p09-mobile-session.png" width="320" alt="Sesión en vivo en móvil"></p>

**Recomendación:** Colapsar los metadatos de la sesión en un acordeón en móvil, fijar la barra de acciones en la parte inferior y mostrar primero el resumen de bandas y las tarjetas de lectura.

**PROBLEMA #6:** El editor de plantillas no indica dónde está el usuario


**Severidad:** 2

**Heurística violada:** Information Architecture – Is it navigable?

**Problema:** La vista *Edit template* no muestra migas de pan ni un enlace "Volver a plantillas"; las únicas salidas son *Cancel* (que descarta cambios sin avisar) o el menú lateral. Tras editar una plantilla el usuario no sabe si sus cambios se conservarán al salir por el menú.

<p align="center"><img src="assets/img/5.chapter-v/heuristics/p05-template-editor-no-breadcrumb.png" width="720" alt="Editor de plantillas sin migas de pan"></p>

**Recomendación:** Agregar migas de pan (*Report templates › Certificado de calidad HVOF › Edit*) y un aviso de cambios sin guardar al abandonar la vista. Programado para el Sprint 4.

**PROBLEMA #7:** Teléfono de contacto genérico en el Landing Page


**Severidad:** 2

**Heurística violada:** Information Architecture – Is it credible?

**Problema:** El pie de página del Landing Page muestra el número "+51 999 999 999", que un visitante reconoce como un dato de relleno y resta credibilidad al resto de la información de contacto.

<p align="center"><img src="assets/img/5.chapter-v/heuristics/p10-landing-footer.png" width="720" alt="Pie de página del Landing Page"></p>

**Recomendación:** Publicar el número real de contacto de InnovaCorp o retirar la línea y dejar únicamente el correo y el enlace a la Web Application.

**PROBLEMA #8:** El formulario de regla de diagnóstico no ayuda a completarlo


**Severidad:** 1

**Heurística violada:** Usability – Reconocimiento antes que recuerdo

**Problema:** El formulario *New diagnosis rule* pide *Parameter*, *Band*, *Probable cause* y *Recommended action* sin explicar que la banda se refiere a las bandas de umbral de la receta ni mostrar ejemplos de las reglas FESA ya cargadas; solo el campo *Cooldown* tiene texto de ayuda.

<p align="center"><img src="assets/img/5.chapter-v/heuristics/p04b-rule-form.png" width="720" alt="Formulario de regla de diagnóstico"></p>

**Recomendación:** Añadir texto de ayuda bajo *Band* y *placeholders* con un ejemplo real de causa y acción; ofrecer "Duplicar regla" desde el catálogo.

**PROBLEMA #9:** La suscripción no indica cómo cambiar de plan


**Severidad:** 1

**Heurística violada:** Information Architecture – Is it usable?

**Problema:** La vista *Subscription* muestra el plan, la vigencia y el estado, pero no ofrece ninguna acción ni explica que el cambio de plan estará disponible cuando se implemente Billing en los Web Services.

<p align="center"><img src="assets/img/5.chapter-v/heuristics/p06-subscription.png" width="720" alt="Vista de suscripción"></p>

**Recomendación:** Mostrar la acción "Cambiar de plan" deshabilitada con un texto explicativo y el enlace a los planes del Landing Page.

**PROBLEMA #10:** Gráfico vacío sin estado en el tablero


**Severidad:** 1

**Heurística violada:** Usability – Visibilidad del estado del sistema

**Problema:** Cuando la organización aún no tiene casos de falla, la tarjeta "Fault cases by parameter" del tablero muestra únicamente los ejes del gráfico; el usuario no sabe si está cargando, si falló o si no hay datos.

<p align="center"><img src="assets/img/5.chapter-v/heuristics/p08-dashboard-empty-chart.png" width="720" alt="Gráfico vacío en el tablero"></p>

**Recomendación:** Mostrar un estado vacío con texto ("Sin casos de falla en el período") y un estado de carga explícito.

**PROBLEMA #11:** Notificaciones efímeras no accesibles


**Severidad:** 1

**Heurística violada:** Inclusive Design – Da control al usuario

**Problema:** Las notificaciones de éxito se muestran con `MatSnackBar` durante tres segundos; si el foco está en otro elemento, un lector de pantalla no las anuncia y el usuario con baja visión puede no verlas.

**Recomendación:** Anunciar las notificaciones en una región `aria-live="polite"` persistente y permitir configurar su duración.

**Conclusiones de la evaluación.** No se encontraron problemas de severidad 4. De los dos problemas de severidad 3, uno fue corregido en la versión 2.0.0 (pie de página) y el otro (confirmaciones en acciones irreversibles) se incorporó al Sprint Backlog 4 con prioridad alta. Los problemas de severidad 2 se concentran en arquitectura de información (recetas, migas de pan, credibilidad del Landing Page) y en diseño inclusivo (color y móvil); se priorizan en el Sprint 4 junto con las historias del segmento Asset Owner, antes de las entrevistas de validación del TB2.

## 5.4. Video About-the-Product.

El video About-the-Product presenta Reliant desde la perspectiva de sus usuarios: el problema de trazabilidad del proceso de recubrimiento HVOF, la propuesta de valor para los segmentos Recuperation Supplier y Asset Owner, y un recorrido por el Landing Page 3.0.0 y la Web Application 2.0.0 conectada a los Web Services: registro e inicio de sesión, Quick Start, tablero de operaciones, sesión en vivo con simulación de desviaciones, casos de falla, análisis de sesión y generación del certificado de calidad en PDF.

| Video | URL |
|---|---|
| About the Product — primera versión (AV2) — YouTube | https://youtu.be/T1w7KEkz4g0 |
| About the Product — primera versión (AV2) — Microsoft Stream | https://x.gd/5q1QX |


# Conclusiones
## Conclusiones y recomendaciones.

**Conclusiones del Sprint 2 (TB1)**

1. La primera versión de la Frontend Web Application cubre el flujo principal del segmento Recuperation Supplier: registrar la organización y su equipamiento, definir recetas con bandas de umbral, registrar órdenes de recuperación y ejecutar una sesión de rociado de extremo a extremo, con sus lecturas clasificadas por banda. Con ello se pone a prueba, con datos de un caso real, la hipótesis de que vincular cada sesión con su orden y su receta permite reconstruir la historia de un componente (Hypothesis Statements 02 y 03).
2. Organizar el código por bounded context y por capas (dominio, infraestructura, aplicación y presentación), con un puerto y adapters intercambiables para IAM, permite reemplazar el fake API por los Web Services del Sprint 3 cambiando solo la configuración de entorno y los adapters, sin modificar las vistas.
3. Publicar un fake API desplegado desde el inicio permitió validar la integración y el despliegue continuo antes de contar con el backend, y adelantó problemas de infraestructura propios del entorno de nube de la suscripción de estudiante, como las restricciones de regiones y de tipos de recurso.
4. El trabajo de la Web Application se concentró en una sola integrante, y en el Landing Page solo el aspecto de internacionalización registró commits; la distribución desigual del trabajo constituye el principal riesgo para los siguientes entregables.

**Conclusiones del Sprint 3 (AV2)**

1. La primera versión de los Web Services cubre los seis bounded contexts que sostienen el flujo de extremo a extremo de un Recuperation Supplier (IAM, Equipment, Traceability, Process Monitoring, Fault Diagnosis y Reporting), con 26 endpoints documentados en OpenAPI, autenticación JWT por organización y mensajes de error localizados conforme a RFC 9457. Al conectar la Web Application a este API, los datos del caso real dejan de vivir en un fake API y pasan a persistirse en MySQL.
2. Diseñar el backend con Domain-Driven Design permitió que la apertura automática de casos de falla se resolviera con un evento de dominio (`OutOfBandReadingDetectedEvent`) consumido por otro bounded context, sin acoplar Process Monitoring con Fault Diagnosis; el mismo mecanismo servirá para las notificaciones del Sprint 4.
3. Separar los perfiles `dev` y `prod` y leer toda la configuración sensible de variables de entorno permitió desplegar los Web Services en Azure App Service con Azure Database for MySQL sin cambios de código, y documentar el procedimiento en una guía que cualquier integrante puede repetir.
4. La Web Application 2.0.0 añadió las funciones que las entrevistas de validación señalaron como más valiosas: ver la desviación mientras la sesión está en curso (Live/Trends), saber qué subsistema está implicado (casos de falla con causa probable) y entregar evidencia al cliente (certificado en PDF desde una plantilla). El Quick Start redujo el tiempo de la demostración de más de diez minutos a menos de uno.
5. La distribución del trabajo mejoró respecto del Sprint 2: los tres integrantes registraron commits en los productos y la Web Application recibió aportes de los tres; sin embargo, el backend sigue concentrado en dos personas y el Landing Page en una.

**Recomendaciones**

1. Repartir los bounded contexts de los Web Services entre los tres integrantes desde el Sprint Planning 3, con una rama `feature/*` por historia, para equilibrar la carga y dejar evidencia de la contribución de cada uno.
2. Completar en el Sprint 3 las historias que el Sprint 2 dejó fuera, como el cambio de estado de un sistema HVOF (US12), y las historias del segmento Asset Owner, de modo que el Sprint Goal pueda verificarse también desde la cuenta de un Asset Owner.
3. Reemplazar los adapters fake de IAM por la autenticación de los Web Services antes de exponer datos reales, ya que el fake API publica sus colecciones, incluidos los usuarios de prueba, sin control de acceso.
4. Implementar en el Sprint 4 los bounded contexts Billing y Notifications de los Web Services y las historias del segmento Asset Owner, asignándolos a los integrantes con menor participación en el backend.
5. Mantener la evaluación heurística como control de cada release: los hallazgos de severidad 3 (confirmación al resolver casos de falla) y los de severidad 2 relacionados con accesibilidad (leyendas por texto y regiones `aria-live`) se atendieron en las versiones 2.0.x y 3.0.0 de la Web Application, y la práctica debe repetirse antes de cada despliegue.
6. Publicar los videos About the Product y About the Team junto con cada release y enlazarlos desde el Landing Page, de modo que la comunicación del producto acompañe a cada versión desplegada.

## Video About-the-Team.

El video About-the-Team presenta al equipo de InnovaCorp, su forma de trabajo y el avance de cada sprint, con la participación de los tres integrantes. En él cada integrante relata, como testimonio, cómo el trabajo del curso contribuyó a desarrollar la capacidad de comunicarse efectivamente con distintas audiencias (Student Outcome 3): las entrevistas con usuarios del taller HVOF y del cliente minero, las exposiciones por entrega y la documentación escrita de los productos.

| Video | URL |
|---|---|
| About the Team — primera versión (AV2) — YouTube | https://youtu.be/oeCfkoXPoIM |
| About the Team — primera versión (AV2) — Microsoft Stream | https://x.gd/SYmY7 |


# Bibliografía

- Angular. (s.f.). *Angular documentation*. https://angular.dev

- Automation World. (2025). *How to solve the hidden risks of paper manufacturing on the factory floor*. https://www.automationworld.com/control/article/55378030/how-to-solve-the-hidden-risks-of-paper-manufacturing-on-the-factory-floor

- Broadcom / VMware. (s.f.). *Spring Boot reference documentation*. https://docs.spring.io/spring-boot/

- Broadcom / VMware. (s.f.). *Spring Security reference*. https://docs.spring.io/spring-security/reference/

- Chart.js. (s.f.). *Chart.js documentation*. https://www.chartjs.org/docs/

- Driessen, V. (2010). *A successful Git branching model*. https://nvie.com/posts/a-successful-git-branching-model/

- Evans, E. (2003). *Domain-Driven Design: Tackling complexity in the heart of software*. Addison-Wesley.

- Innovapptive. (2024, 26 de febrero). *Overcoming equipment maintenance challenges in mining industry*. https://www.innovapptive.com/blog/overcoming-equipment-maintenance-challenges-in-mining-industry

- Internet Engineering Task Force. (2023). *RFC 9457: Problem Details for HTTP APIs*. https://www.rfc-editor.org/rfc/rfc9457

- Khan, M. N., Shah, S., & Shamim, T. (2019). *Investigation of operating parameters on high-velocity oxyfuel thermal spray coating quality for aerospace applications. The International Journal of Advanced Manufacturing Technology*, 103, 2677–2690. https://doi.org/10.1007/s00170-019-03696-0

- Malamousi, K., Delibasis, K., & Kamnis, S. (2024). Real-time thermal spray process monitoring using convolution neural network deep learning architectures. *Journal of Thermal Spray Technology*, 33(1), 17–32. https://doi.org/10.1007/s11666-024-01713-7

- Mauer, G. (2022). Process diagnostics and control in thermal spray. *Journal of Thermal Spray Technology*, 31(4), 818–828.

- Microsoft. (s.f.). *Azure App Service documentation*. https://learn.microsoft.com/azure/app-service/

- Microsoft. (s.f.). *Azure Database for MySQL - Flexible Server documentation*. https://learn.microsoft.com/azure/mysql/flexible-server/

- Microsoft. (s.f.). *Deploy to App Service using GitHub Actions*. https://learn.microsoft.com/azure/app-service/deploy-github-actions

- Ministerio de Energía y Minas. (2026). *Boletín Estadístico Minero: Balance anual 2025*. [Citado en Revista Tecnología Minera]. https://tecnologiaminera.com/noticia/minem-peru-alcanza-us-62848-millones-en-exportaciones-en-2025-1774388279

- ngx-translate. (s.f.). *ngx-translate: The internationalization (i18n) library for Angular*. https://github.com/ngx-translate/core

- Nielsen, J. (1994). *10 usability heuristics for user interface design*. Nielsen Norman Group. https://www.nngroup.com/articles/ten-usability-heuristics/

- Oerlikon Metco. (2025). *Thermal spray process parameters*. https://www.oerlikon.com/metco/en/solutions-technologies/what-is-thermal-spray/thermal-spray-process-parameters/

- Oracle. (s.f.). *MySQL 8.0 reference manual*. https://dev.mysql.com/doc/refman/8.0/en/

- parall.ax. (s.f.). *jsPDF documentation*. https://github.com/parallax/jsPDF

- Preston-Werner, T. (s.f.). *Semantic Versioning 2.0.0*. https://semver.org

- Siemens. (2022). *The true cost of downtime 2022*. https://assets.new.siemens.com/siemens/assets/api/uuid:3d606495-dbe0-43e4-80b1-d04e27ada920/dics-b10153-00-7600truecostofdowntime2022-144.pdf

- springdoc. (s.f.). *springdoc-openapi*. https://springdoc.org

- Springer Nature. (2025). Outlook of Industry 4.0 integrated technologies in thermal spray processes and applications. *Journal of Thermal Spray Technology*. https://doi.org/10.1007/s11666-025-02096-z

- typicode. (s.f.). *json-server*. https://github.com/typicode/json-server

# Anexos

## Anexo A: Links importantes

| Recurso | URL |
|---|---|
| Organización de GitHub | https://github.com/upc-pre-202620-1asi0729-7753-innovacorp |
| Repositorio del informe (`reliant-report`) | https://github.com/upc-pre-202620-1asi0729-7753-innovacorp/reliant-report |
| Repositorio del Landing Page (`reliant-website`) | https://github.com/upc-pre-202620-1asi0729-7753-innovacorp/reliant-website |
| Repositorio de la Frontend Web Application (`reliant-webapp`) | https://github.com/upc-pre-202620-1asi0729-7753-innovacorp/reliant-webapp |
| Repositorio de los Web Services (`reliant-platform`) | https://github.com/upc-pre-202620-1asi0729-7753-innovacorp/reliant-platform |
| Repositorio del fake API (`reliant-platform-mock`) | https://github.com/upc-pre-202620-1asi0729-7753-innovacorp/reliant-platform-mock |
| Landing Page desplegado (3.0.0) | https://upc-pre-202620-1asi0729-7753-innovacorp.github.io/reliant-website/ |
| Frontend Web Application desplegada (2.0.2) | https://reliant-web-application-hsa3asb7axaph6hf.chilecentral-01.azurewebsites.net |
| Web Services desplegados (1.0.0) — Swagger UI | https://reliant-platform-fubjgrh4hvakahgk.westus3-01.azurewebsites.net/swagger-ui/index.html |
| Fake API desplegado (Sprint 2) | https://reliant-mockapi-ajh4eqgkf7hxg2fx.eastus-01.azurewebsites.net/api/v1 |
| Guía de despliegue en Azure de los Web Services | https://github.com/upc-pre-202620-1asi0729-7753-innovacorp/reliant-platform/blob/main/docs/azure-deployment.md |
| Diseño UX/UI en Figma (wireframes, mock-ups y prototipos) | https://www.figma.com/design/eJgrioPA9K4FTQD0pXAUI1/Mockup-Innovacor |
| Prototipo interactivo en Figma | https://www.figma.com/proto/eJgrioPA9K4FTQD0pXAUI1/Mockup-Innovacor?node-id=205-460 |
| Video de demostración del prototipo interactivo (Figma) | https://drive.google.com/file/d/1zf1c5jWL4qMQMxFodapUbAed3S3XQiYO/view?usp=sharing |
| Video About the Product (AV2) | YouTube: https://youtu.be/T1w7KEkz4g0 · Microsoft Stream: https://x.gd/5q1QX |
| Video About the Team (AV2) | YouTube: https://youtu.be/oeCfkoXPoIM · Microsoft Stream: https://x.gd/SYmY7 |
| Keynote AV2 (Canva) | https://canva.link/o4bywods5t785eu |
| Organización de GitHub del Trabajo de Responsabilidad Social (UPC Innovacorp Java) | https://github.com/upc-innovacorp-java |
| Repositorio del Trabajo de Responsabilidad Social — Fundamentos de Java para Principiantes | https://github.com/upc-innovacorp-java/java-fundamentals-course-innovacorp |
| Product Backlog en Trello | https://trello.com/b/aDFKmtGp/reliant-product-backlog |
| Sprint Backlog 2 en Trello | https://trello.com/b/ccOu9yk5/reliant-sprint-2 |

## Anexo B: Videos de Exposiciones

| Entrega | Video | URL |
|---|---|---|
| TB1 | Exposición de TB1 – Stage Review (Sprint 2) | Enlace privado de Microsoft Stream entregado en el aula virtual con la entrega TB1 |
| TB1 | Navegación del producto, Sprint 2 (`upc-pre-202620-1asi0729-7753-innovacorp-productnavigation-sprint-2`) | https://drive.google.com/file/d/1zf1c5jWL4qMQMxFodapUbAed3S3XQiYO/view?usp=sharing |
| AV2 | Exposición de AV2 – Sprint Review (Sprint 3) (`upc-pre-202620-1asi0729-7753-innovacorp-expo-av2`) | Enlace privado de Microsoft Stream entregado en el aula virtual junto con el archivo de video |
| AV2 | Video de demostración del prototipo interactivo en Figma (Landing Page y Web Application) | https://drive.google.com/file/d/1zf1c5jWL4qMQMxFodapUbAed3S3XQiYO/view?usp=sharing |

## Anexo C: Usuarios de prueba por segmento

Los usuarios de prueba permiten recorrer la plataforma desplegada con cada segmento. Cada organización se crea con el registro (`POST /api/v1/users` o la vista Sign Up de la Web Application), que la da de alta con su usuario administrador y le inicia una suscripción de prueba de 30 días en el plan de su segmento. Los perfiles adicionales (supervisor de mantenimiento, ingeniero de calidad, operador HVOF, ingeniero de confiabilidad, analista de abastecimiento) se demuestran asignando esos roles al usuario desde *Usuarios → Roles* (`PUT /api/v1/users/{id}/roles`): los roles son acumulativos y las vistas se habilitan según los roles del token. La minera queda vinculada automáticamente a los componentes que su proveedor registró para ella cuando el RUC de su organización coincide con el RUC del cliente registrado en Trazabilidad.

| Segmento | Organización | Correo (username) | Contraseña | Roles asignados para la demostración | Qué puede recorrer |
|---|---|---|---|---|---|
| Recuperation Supplier | Organización de demostración del segmento Recuperation Supplier (plan Operator en prueba) | `recuperation.supplier@recuperation.com.pe` | `Reliant2026` | `ROLE_ORG_ADMIN` + `ROLE_MAINTENANCE_SUPERVISOR` + `ROLE_QUALITY_ENGINEER` + `ROLE_HVOF_OPERATOR` | Todo el flujo del proveedor: usuarios y roles, suscripción, sistemas HVOF y tags del controlador, recetas y parámetros derivados, clientes, componentes y órdenes, sesiones de rociado (manuales y de telemetría) con su asignación, casos de falla y frecuencia, alertas, plantillas compartidas y reportes, retornos de campo y cumplimiento PCR, preferencias |
| Asset Owner | Organización de demostración del segmento Asset Owner (plan Asset Owner en prueba), registrada con el RUC del cliente que el proveedor dio de alta en Trazabilidad | `asset.owner@asset.com.pe` | `Reliant2026` | `ROLE_ORG_ADMIN` + `ROLE_RELIABILITY_ENGINEER` + `ROLE_PROCUREMENT_ANALYST` | Suscripción del plan Asset Owner, usuarios y roles de la minera, vista consolidada de componentes por proveedor (proveedor y última entrega), historial y certificados de cada componente, retornos de campo, cumplimiento PCR por proveedor y alertas de fallas prematuras |
| Visitante | — | — | — | — | Landing Page en inglés y español, call-to-action por segmento hacia el registro y suscripción al newsletter (`POST /api/v1/newsletter/subscriptions`, sin autenticación) |

Cómo preparar el recorrido de demostración con estos usuarios:

1. Registrar la organización proveedora desde el Landing Page (call-to-action *Recuperation Supplier*) con `recuperation.supplier@recuperation.com.pe`; la suscripción de prueba al plan Operator queda creada y, desde *Usuarios*, se le asignan los roles indicados.
2. Con ese usuario: registrar el sistema HVOF, importar y confirmar los tags del controlador, publicar la receta, registrar al cliente minero con su RUC y un componente con su orden de recuperación.
3. Registrar la organización minera desde el call-to-action *Asset Owner* con `asset.owner@asset.com.pe` y el mismo RUC del cliente: la plataforma vincula a la minera con los componentes que el proveedor registró a su nombre.
4. Ejecutar el simulador de telemetría (`tools/telemetry-simulator/simulate.py` del repositorio `reliant-platform`) contra el sistema registrado para generar la sesión sin asignar, las desviaciones, los casos de falla y las alertas que se muestran en el Sprint Review.
