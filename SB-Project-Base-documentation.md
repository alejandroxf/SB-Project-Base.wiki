# **Configuración de Proyectos en Jira Server**
Se creo el Jira server el proyecto **SB Proyecto Base**, ese proyecto será la base de todos los proyecto que se crearán en SmartBusiness

**Nombre del Proyecto:** SB Proyecto Base

**Tipo de Proyecto:** Scrum software development

**Issues:**

* Task
* Bug
* Technical Issue
* Story

**Workflows deben ser los siguientes:**

* SmartBusiness Scrum US Workflow  --> Workflow para US (User Stories) 
* SmartBusiness Scrum Bug Workflow --> Workflow para Bugs (Incidencias)
* SmartBusiness Scrum Task WorkFlow  --> Workflow para Task (Task y Sub Task) 
* SmartBusiness Scrum Technical Issue WorkFlow --> Workflow para US (Story) 

**Screens:**

En los Screens de cada "Issue Type" de Creación -o todos los por Defecto- se debe incrementar los siguientes campos:
- El campo "Original Estimate"

**Verificaciones Generales:**
* Toda la configuración, campos, issues, y todo lo referido al proyecto debe estar en ingles
* Cuando se crea un issue type o un Screens o un workflow debe tener descripción, por que hay varias configuraciones sin descripción

**Boards:**
Los boards que se debe de crear son los siguientes, teniendo en cuenta los estatus en paréntesis, estos status deben ser las columnas de los boards:
* Analysis `<Key Proyect>` BOARD (New, Analysing, Reviewing, Ready for estimated)
* Development `<Key Proyect>` BOARD (New, Open,In progress, In code Review, Functional test, more work required, ready for release)
* Support and QA `<Key Proyect>` BOARD (New, Reviewing, Need Clarification, Fixing, Ready for QA, In QA, Failed, QA Prod, Ready for Release y Released)

**Notas:**
Este proyecto no se puede usar para la ejecución de ningúno.

***

# **Creación de Proyectos en Jira Server**
Todo proyecto nuevo en SmartBusiness debe ser creado en base a **SB Proyecto Base**, para eso al momento de crear el proyecto en la pantalla _**Create project**_ se debe seleccionar la opción **Create with shared configuration Create with shared configuration**


