# 1. caso de negocio 
# Caso de Negocio – Sprint 2 – PriceVision

> **Proyecto Integrador 2 · Universidad EAFIT**
> Cliente: SICO Software 360
> Equipo: Athina (SM) · Anyela (UX) · Jerónimo (QA) · Paulina (Frontend) · Gabriel (Dev)

El presente documento corresponde a la **segunda versión del Caso de Negocio** de PriceVision, módulo predictivo web para proyectos inmobiliarios y de construcción, desarrollado como complemento del CRM SICO Software 360. De acuerdo con el documento maestro del Sprint 2, solo se desarrollan las secciones **4. Finanzas** y **5. Riesgos**.

---

## 4. Finanzas

### Presupuesto Pre-Operación

Se elabora un presupuesto global para la ejecución del proyecto hasta llevar el producto al mercado, considerando los rubros de personal, equipos, licencias y activos digitales, transporte, registro de propiedad intelectual y publicidad. Los valores están expresados en pesos colombianos (COP) y cubren el horizonte de los cuatro meses del Proyecto Integrador 2 (Sprints 0 a 3).

> **Nota importante:** este presupuesto refleja el costo *estimado de mercado* para llevar el producto al mercado. Durante el proyecto académico, el personal se asume como aporte del equipo estudiantil (no genera desembolso real) y la mayoría de licencias se obtienen a través de **GitHub Student Developer Pack**, **Azure for Students** y **Microsoft Imagine Academy** de forma gratuita. El cálculo se deja documentado para estimar el costo real de comercialización.

| RUBROS | UNIDAD | COSTO UNITARIO (COP) | CANTIDAD | SUBTOTAL (COP) | OBSERVACIÓN |
|---|---|---|---|---|---|
| **PERSONAL** | | | | | |
| Scrum Master (Athina) | Hora | 25.000 | 120 | **3.000.000** | Aporte estudiantil |
| Desarrollador Backend (Gabriel) | Hora | 30.000 | 180 | **5.400.000** | Aporte estudiantil |
| Desarrolladora Frontend (Paulina) | Hora | 30.000 | 180 | **5.400.000** | Aporte estudiantil |
| Diseñadora UX (Anyela) | Hora | 28.000 | 60 | **1.680.000** | Aporte estudiantil |
| QA / Tester (Jerónimo) | Hora | 25.000 | 80 | **2.000.000** | Aporte estudiantil |
| **EQUIPOS** | | | | | |
| Computadores personales del equipo | Unidad | 0 | 5 | **0** | Equipos propios de los integrantes |
| **LICENCIAS / ACTIVOS DIGITALES** | | | | | |
| Azure for Students (créditos USD 100) | Cuatrimestre | 0 | 1 | **0** | Plan académico gratuito |
| GitHub Student Developer Pack | Cuatrimestre | 0 | 1 | **0** | Repositorio + Copilot + Projects |
| Visual Studio Community / Cursor | Licencia | 0 | 5 | **0** | Gratuito para uso académico |
| SQL Server Developer Edition | Licencia | 0 | 1 | **0** | Gratuita para desarrollo |
| Figma (plan Education) | Cuatrimestre | 0 | 1 | **0** | Plan académico gratuito |
| Dominio web (.co) | Año | 60.000 | 1 | **60.000** | Para despliegue de demo |
| **TRANSPORTE** | | | | | |
| Visitas a cliente SICO 360 | Viaje | 15.000 | 6 | **90.000** | Transporte público / app |
| Pruebas de usabilidad con usuarios | Viaje | 12.000 | 5 | **60.000** | Sprint 3 |
| **REGISTRO DE PROPIEDAD INTELECTUAL** | | | | | |
| Registro de software (DNDA Colombia) | Trámite | 60.000 | 1 | **60.000** | Soporte lógico (opcional) |
| **PUBLICIDAD** | | | | | |
| Diseño de material de marca | Paquete | 0 | 1 | **0** | Hecho por el equipo (Anyela) |
| Pauta digital piloto (LinkedIn / Meta) | Mes | 100.000 | 1 | **100.000** | Solo si se valida el piloto |
| Refrigerios para sustentaciones | Sustentación | 30.000 | 4 | **120.000** | Para sesiones con el cliente |
| | | | | | |
| **TOTAL DESEMBOLSO REAL** | | | | **COP $ 490.000** | Costos efectivos del proyecto |
| **TOTAL ESTIMADO DE MERCADO** | | | | **COP $ 17.970.000** | Incluye personal a tarifa de mercado |

> Una vez completada la anterior tabla, se tiene el presupuesto de lo que costaría desarrollar el producto para llevarlo al mercado; es allí cuando comienza la operación.

---

### Presupuesto de la Operación

Una vez establecido el presupuesto para desarrollar el producto, se presupuesta el costo de su distribución, venta y uso. Se estiman los costos fijos y variables para mantener la operación **una vez el producto se comercialice**.

#### Costos Fijos

Costos que se mantienen independientes del número de productos o clientes. Se estima su valor aproximado mensual.

| Rubro | Valor mensual (COP) |
|---|---:|
| Hosting y base de datos en la nube (Azure tier básico) | 250.000 |
| Dominio, certificado SSL y correo corporativo | 40.000 |
| Mantenimiento y re-entrenamiento de modelos predictivos | 300.000 |
| Servicios de IA para predicción (cómputo / API) | 150.000 |
| Marketing digital base (SEO y contenido) | 200.000 |
| Contabilidad y servicios administrativos | 250.000 |
| Soporte técnico (parcial) | 600.000 |
| **TOTAL costos fijos mensuales** | **COP $ 1.790.000** |

#### Costos Variables

Son costos asociados a la cantidad de productos o clientes.

| Rubro | Valor por unidad o cliente (COP) |
|---|---|
| Consumo de cómputo para predicciones | 800 por predicción |
| Almacenamiento por proyecto activo | 2.500 por proyecto-mes |
| Soporte especializado por cliente | 25.000 por cliente-mes |
| Onboarding y capacitación de nuevo cliente | 150.000 por cliente |
| Comisión comercial (venta externa) | 10 % del plan mensual |
| Exportaciones de reportes (PDF / Excel) | 100 por reporte |

> **Análisis preliminar de punto de equilibrio:** asumiendo un plan base de **COP $ 250.000** por cliente al mes y un costo variable promedio de **COP $ 40.000** por cliente, el margen de contribución por cliente es de **COP $ 210.000**. Con costos fijos mensuales de **COP $ 1.790.000**, se requieren aproximadamente **9 clientes activos** para cubrir la operación mensual.

---

## 5. Riesgos

### Inventario de Riesgos

Se identifican los posibles riesgos asociados al desarrollo y a la operación del proyecto, agrupados en categorías técnica, de mercado, de recursos humanos, de alcance, externa, de seguridad y legal/regulatoria.

| Código | Riesgo | Descripción |
|---|---|---|
| **R1** | Falla del servidor o de la base de datos | Interrupción del servicio por caída del servidor de desarrollo o del SQL Server, afectando el acceso al MVP durante la sustentación o el uso por parte del cliente. |
| **R2** | Calidad insuficiente del modelo predictivo | Los modelos de predicción de costos y recursos entregan resultados con error alto (>20 %) por falta de datos históricos representativos del mercado inmobiliario colombiano. |
| **R3** | Cambio de alcance por parte de SICO 360 | El cliente solicita modificaciones mayores en las métricas EVM o en las funcionalidades después del Sprint 2, impactando el cronograma. |
| **R4** | Pérdida de un miembro del equipo | Ausencia o retiro de un integrante del equipo (Athina, Anyela, Jerónimo, Paulina o Gabriel), generando retrasos por carga académica, salud u otros motivos personales. |
| **R5** | Bugs críticos no resueltos (BUG-01/02/03) | Los errores detectados en el Sprint 1 (permite área = 0, falta de advertencias ante costos muy altos, tiempo de respuesta > 5 s en la predicción) persisten en el Sprint 2. |
| **R6** | Baja adopción por parte de los usuarios finales | Los Project Managers y CFOs objetivo no encuentran intuitiva la interfaz o no confían en las predicciones, afectando el piloto. |
| **R7** | Integración futura con SICO 360 inviable | La API o la arquitectura de SICO 360 CRM impone restricciones no previstas que dificultan la integración posterior. |
| **R8** | Fuga o exposición de datos del cliente | Vulnerabilidad de seguridad que exponga información sensible de proyectos inmobiliarios almacenada en la base de datos. |
| **R9** | Volatilidad extrema de precios del sector | Cambios bruscos en el mercado de materiales (cemento, acero, mano de obra) invalidan los datos con los que fue entrenado el modelo. |
| **R10** | Problemas de rendimiento bajo carga | La aplicación no responde adecuadamente cuando varios usuarios registran proyectos o solicitan predicciones de forma simultánea. |
| **R11** | Dependencia de herramientas de terceros | Cambios en precios o políticas de GitHub, Azure, Figma o librerías clave afectan la operación o los costos del proyecto. |
| **R12** | Incumplimiento de la Ley de protección de datos | El manejo de datos financieros y de proyectos no cumple con la Ley 1581 de 2012 (habeas data) en Colombia. |

---

### Matriz de Probabilidad e Impacto

Los riesgos identificados se ubican en la siguiente matriz, que cruza la probabilidad de ocurrencia con la severidad del impacto. Los códigos de cada riesgo aparecen en la celda correspondiente; el color del nivel de riesgo se indica con emojis (🟩 Mínimo/Bajo · 🟨 Moderado · 🟧 Alto · 🟥 Extremo).

|  | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
|---|---|---|---|---|---|
| **Seguro** | 🟩 Bajo | 🟨 Moderado | 🟧 Alto | 🟥 Extremo | 🟥 Extremo |
| **Muy Probable** | 🟩 Mínimo | 🟩 Bajo | 🟨 Moderado<br>**R5 · R9** | 🟨 Moderado | 🟥 Extremo |
| **Posible** | 🟩 Mínimo | 🟩 Bajo | 🟨 Moderado<br>**R3 · R10** | 🟨 Moderado<br>**R2 · R6** | 🟧 Alto |
| **Poco Probable** | 🟩 Mínimo | 🟩 Bajo<br>**R11** | 🟩 Bajo<br>**R1** | 🟨 Moderado<br>**R4 · R7** | 🟧 Alto |
| **Raro** | 🟩 Mínimo | 🟩 Mínimo | 🟩 Bajo | 🟨 Moderado<br>**R12** | 🟧 Alto<br>**R8** |

> Eje vertical: **PROBABILIDAD** · Eje horizontal: **IMPACTO**

**Riesgos priorizados:**

- **R8 (Alto):** fuga o exposición de datos del cliente. Baja probabilidad pero impacto catastrófico; requiere controles de seguridad desde el diseño.
- **R2 y R6 (Moderado con impacto crítico):** calidad del modelo predictivo y adopción por usuarios finales. Son los dos riesgos centrales del producto y se atacan en el Sprint 2 con pruebas automáticas y el protocolo de pruebas de usabilidad.
- **R5 y R9 (Muy Probable):** bugs arrastrados del Sprint 1 y volatilidad de precios. R5 se resuelve con deuda técnica priorizada; R9 se acepta y se documenta.

---

### Matriz RACI

Se usa la matriz RACI (**R**: Responsible, **A**: Accountable, **C**: Consulted, **I**: Informed) para establecer el nivel de involucramiento de las personas del proyecto en las actividades de gestión de riesgos, incluyendo al Product Owner y al Stakeholder (SICO Software 360).

| Actividad de gestión de riesgos | Product Owner (PO) | Scrum Master (SM) | Tech Lead (TL) | Equipo Dev | Stakeholder (SICO) |
|---|:---:|:---:|:---:|:---:|:---:|
| 1. Identificar riesgos | **A** | **R** | C | C | I |
| 2. Analizar probabilidad e impacto | **A** | **R** | C | I | C |
| 3. Definir estrategias de mitigación | **A** | C | **R** | C | I |
| 4. Implementar controles técnicos | I | C | **A** | **R** | I |
| 5. Monitorear riesgos durante el sprint | C | **R** | **A** | I | I |
| 6. Comunicar materialización de riesgos | **A** | **R** | C | I | I |
| 7. Escalar riesgos al cliente | **R** | C | C | I | I |
| 8. Validar efectividad de la mitigación | **A** | **R** | C | C | C |
| 9. Actualizar el registro de riesgos | I | **R** | C | I | I |
| 10. Cerrar riesgos resueltos | **A** | **R** | C | I | I |

---

### Estrategias de Mitigación

Después de identificar y analizar los riesgos asociados al proyecto, se plantea al menos una estrategia para mitigar o contener cada uno de ellos. Las estrategias son coherentes con los responsables, pertinentes a la probabilidad y efectivas frente al impacto de sus respectivos riesgos. Los tipos de respuesta considerados son: **Evitar** (eliminar la causa), **Mitigar** (reducir probabilidad o impacto), **Transferir** (delegar el impacto a un tercero) y **Aceptar** (asumir el riesgo de forma consciente).

| Código | Riesgo | Nivel | Tipo | Estrategia de mitigación |
|---|---|---|---|---|
| **R1** | Falla del servidor o de la base de datos | Bajo | Mitigar | Configurar backups automáticos diarios del SQL Server, contar con un entorno de respaldo local y documentar el procedimiento de despliegue rápido. **Responsable:** Tech Lead. |
| **R2** | Calidad insuficiente del modelo predictivo | Moderado | Mitigar | Complementar el set de datos con fuentes públicas (DANE, Camacol), establecer un umbral mínimo de error (MAPE ≤ 15 %), mostrar intervalos de confianza al usuario y revisar los resultados con SICO 360 antes del Sprint 3. |
| **R3** | Cambio de alcance por parte de SICO 360 | Moderado | Mitigar | Formalizar el alcance del Sprint 2 en acta firmada, usar el backlog de GitHub Projects como fuente única de verdad y exigir la creación de nuevas historias de usuario para cualquier cambio no planeado. |
| **R4** | Pérdida de un miembro del equipo | Moderado | Mitigar | Documentar el código en el repositorio, mantener pair programming en funcionalidades críticas, evitar single points of knowledge y asegurar que al menos dos personas conozcan cada módulo. |
| **R5** | Bugs críticos no resueltos (BUG-01/02/03) | Moderado | Mitigar | Asignar los 3 bugs como tareas prioritarias en el Sprint 2, cubrirlos con pruebas automáticas (happy path y flujo alternativo) y bloquear el merge si las pruebas no pasan en la pull request. |
| **R6** | Baja adopción por usuarios finales | Moderado | Mitigar | Ejecutar las pruebas de usabilidad planeadas en el Sprint 2 con 5 usuarios reales (Project Managers y CFOs), iterar el diseño con base en los hallazgos y preparar un tutorial guiado dentro de la aplicación. |
| **R7** | Integración futura con SICO 360 inviable | Moderado | Mitigar | Mantener la arquitectura desacoplada por módulos (Predictive Analytics, Cost & EVM), documentar los contratos REST y validar con SICO los formatos de intercambio antes de terminar el Sprint 2. |
| **R8** | Fuga o exposición de datos del cliente | Alto | Mitigar | Cifrar las comunicaciones con HTTPS, usar autenticación con JWT, aplicar hashing a contraseñas, limitar privilegios por rol en la base de datos y realizar una revisión de seguridad antes del despliegue. |
| **R9** | Volatilidad extrema de precios del sector | Moderado | Aceptar | Declarar explícitamente la fecha de corte de los datos usados por el modelo, mostrar un disclaimer en el reporte y planear re-entrenamientos trimestrales. Riesgo externo no controlable. |
| **R10** | Problemas de rendimiento bajo carga | Moderado | Mitigar | Incluir pruebas automáticas de performance en el Sprint 2 (tiempo de respuesta ≤ 3 s), optimizar consultas SQL con índices y cachear resultados de predicciones recientes. |
| **R11** | Dependencia de herramientas de terceros | Bajo | Transferir | Usar planes gratuitos o académicos siempre que sea posible, mantener inventario de alternativas (GitLab, Contabo) y aislar la lógica de negocio de los SDK de terceros. |
| **R12** | Incumplimiento de la Ley de protección de datos | Moderado | Mitigar | Publicar una política de tratamiento de datos acorde con la Ley 1581 de 2012, registrar la base ante la SIC si corresponde y obtener consentimiento explícito del usuario al crear un proyecto. |

#  2. Usability Testing Protocol.

##  Task 1: Enter project data.
###  1. Visibility of system status.

Hypothesis:
When the user enters project data, the system will provide immediate feedback (messages, loaders, confirmations), allowing them to understand at all times whether the action was processed correctly, reducing uncertainty during interaction.

Research questions:

- Does the user perceive when the system is processing information?
- Does the user know when the data entry action is completed?

Measurable criteria:

- Time to recognize system status: ≤ 3 seconds
- % of users who correctly identify the status: ≥ 90%
- Number of times the user repeats the action due to uncertainty: ≤ 1

### 2. Match between system and the real world

Hypothesis:
The use of terms such as “area”, “costs”, and “location” will allow users to easily understand the form without prior training.

Research questions:

- Does the user understand each field in the form without help?
- Do the terms match their work experience?

Measurable criteria:

- % of users who complete the form without help: ≥ 85%
- Number of questions per user: ≤ 2
- Clarity level (1–5): ≥ 4

###  5. Error prevention

Hypothesis:
The system will prevent errors through automatic validations in the fields (e.g., formats, required data), reducing incorrect data entry.

Research questions:

- Does the system prevent users from entering invalid data?
- Do preventive messages appear before the error occurs?

Measurable criteria:

- % of errors prevented: ≥ 80%
- Number of critical errors: ≤ 1 per user
- Task success rate: ≥ 90%

## Task 2: Generate cost projection
### 3. User control and freedom

Hypothesis:
Users will be able to modify data or cancel the projection generation without losing control of the process, facilitating error correction.

Research questions:

- Can the user easily edit the data?
- Can they cancel or restart the process?

Measurable criteria:

- Time to correct data: ≤ 30 seconds
- % of users who correct without help: ≥ 85%
- Number of attempts: ≤ 2

### 7. Flexibility and efficiency of use

Hypothesis:
The system will allow users to generate projections quickly through a simple and direct interaction.

Research questions:

- Can the user generate the projection quickly?
- Does the flow include unnecessary steps?

Measurable criteria:

- Time to generate projection: ≤ 2 minutes
- Number of steps: ≤ 4
- Efficiency level (1–5): ≥ 4

## Task 3: Analyze results dashboard
### 6. Recognition rather than recall

Hypothesis:
The visual elements of the dashboard will allow users to interpret results without needing to remember prior instructions.

Research questions:

- Does the user easily identify charts and indicators?
- Do they understand which information is relevant?

Measurable criteria:

- Time to interpret results: ≤ 15 seconds
- % of users who correctly interpret: ≥ 85%
- Number of questions: ≤ 2

### 8. Aesthetic and minimalist design

Hypothesis:
The clean design of the dashboard will facilitate information reading and reduce cognitive overload.

Research questions:

- Does the user perceive the design as clear?
- Can they easily find key information?

Measurable criteria:

- Time to locate key information: ≤ 8 seconds
- Visual satisfaction level: ≥ 4/5
- % of users reporting distraction: ≤ 10%

## Task 4: Correct errors in data

### 9. Help users recognize, diagnose, and recover from errors
Hypothesis:
Error messages will be clear and allow users to quickly identify the problem and solve it without assistance. 

Research questions:
- Does the user understand the error shown?
- Can they fix it easily?

Measurable criteria:
- Time to understand the error: ≤ 5 seconds
- Time to fix it: ≤ 30 seconds
- % of success without help: ≥ 85%

### 4. Consistency and standards
Hypothesis:
Interface elements maintain consistent patterns that allow users to correct errors without confusion.
Research questions:
- Does the user easily recognize where to fix the error?
- Do elements behave consistently across the platform?

Measurable criteria:
- Number of errors due to confusion: ≤ 2
- Correction time: ≤ 30 seconds
- Ease level (1–5): ≥ 4

## Task 5: Access help or support

###  10. Help and documentation
Hypothesis:
The system will provide quick access to contextual help that allows users to resolve doubts without leaving the task.
Research questions:
- Can the user easily find help?
- Does the help resolve their issue?

Measurable criteria:
- Time to find help: ≤ 10 seconds
- % of issues resolved: ≥ 80%
- Usefulness level: ≥ 4/5


The tests will be planned in this phase and executed during Sprint 3, using representative users (project managers, analysts, and financial profiles), with the objective of validating system usability and optimizing the user experience.


# 3. pruebas automaticas
 

El sistema implementa una estrategia de pruebas automáticas orientada a garantizar la calidad, estabilidad y correcto funcionamiento de los endpoints de la API. Estas pruebas validan tanto el flujo principal (*happy path*) como escenarios alternativos y casos de error.

## Tabla de Pruebas

| Funcionalidad | Tipo de Prueba | Justificación |
|--------------|---------------|--------------|
| Creación de proyectos (`POST /api/projects`) | Escenarios (E2E) | Permite validar el flujo completo de creación de un proyecto, incluyendo validaciones de entrada y respuesta final del sistema. |
| Creación de proyectos con datos inválidos | Escenarios (E2E) | Verifica que el sistema maneje correctamente errores y devuelva `BadRequest` con mensajes adecuados. |
| Listado de proyectos (`GET /api/projects`) | Integración | Evalúa la correcta interacción entre el endpoint y la capa de persistencia (repositorio). |
| Creación de predicciones (`POST /api/predictions`) | Integración | Valida la comunicación entre el servicio predictivo y el repositorio, asegurando que los datos se procesen y almacenen correctamente. |
| Creación de predicciones con datos inválidos | Escenarios | Garantiza que el sistema controle entradas incorrectas y no genere errores internos (`500`). |
| Obtención de predicción por ID (`GET /api/predictions/{id}`) | Integración | Permite validar la recuperación de datos desde la base de datos. |
| Consulta de predicción inexistente | Escenarios | Verifica que el sistema responda correctamente con `404 NotFound` cuando el recurso no existe. |
| Listado de predicciones (`GET /api/predictions`) | Integración | Asegura que el endpoint devuelva una colección válida, incluso si está vacía. |
| Entrenamiento del modelo (`POST /api/predictions/train`) | Integración | Comprueba la ejecución del servicio de entrenamiento y su respuesta. |
| Endpoint de salud (`GET /api/health`) | Unitaria | Verifica el correcto funcionamiento básico de la API (disponibilidad del servicio). |

## Cobertura de Pruebas

Cada funcionalidad crítica está cubierta por al menos:

- Una prueba de flujo principal (happy path)
- Una prueba de flujo alternativo o de error

Esto asegura el cumplimiento del requisito de cobertura definido en la especificación.

## Consideraciones Técnicas

- Las pruebas validan:
  - Códigos de estado HTTP (`200`, `400`, `404`)
  - Estructura de las respuestas
  - Mensajes exactos de error
- Se evita la generación de errores internos (`500`) mediante validaciones previas
- Se utiliza un enfoque basado en contratos, donde la API debe responder exactamente como lo esperan las pruebas

## Proceso de Validación

El proceso seguido fue iterativo:

1. Ejecutar pruebas con:
   ```bash
   dotnet test
# 4. evidencia


