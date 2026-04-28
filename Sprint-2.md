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

# Protocolo de Pruebas de Usabilidad

 ## Tarea 1: Ingresar datos del proyecto

###  Heurística 1: Visibilidad del estado del sistema

 Hipótesis

Si el sistema muestra indicadores de estado (loader, mensaje de éxito/error) inmediatamente después de una acción, entonces los usuarios reconocerán correctamente el estado del sistema sin repetir acciones.

 Preguntas
- ¿El usuario identifica cuando el sistema procesa información?
- ¿El usuario reconoce cuándo la acción ha finalizado correctamente?

**Criterios medibles**

- **Tiempo de reconocimiento del estado:** Tiempo que tarda el usuario en reconocer el estado, cronometrado desde que hace clic en “guardar” hasta que lo identifica, durante el registro de datos, con un valor aceptable de ≤ 3 segundos.

- **Reconocimiento correcto del estado:** Identificación correcta del estado del sistema, observando si el usuario distingue si está cargando o finalizó, después de ejecutar la acción, con un valor aceptable de ≥ 90% de usuarios.

### Heurística 2: Correspondencia con el mundo real

 Hipótesis

Si los términos del formulario coinciden con el lenguaje del usuario (ej. área, costo, ubicación), entonces los usuarios completarán el formulario sin asistencia.

 Preguntas
- ¿El usuario entiende los campos sin ayuda?
- ¿Los términos coinciden con su experiencia?

**Criterios medibles**

- **Comprensión de campos:** Número de campos completados correctamente sin ayuda, durante el llenado del formulario, con un valor aceptable de ≥ 85% de usuarios.

- **Número de dudas:** Conteo de preguntas realizadas por el usuario durante la tarea, con un valor aceptable de ≤ 2 dudas.

## Caso de Prueba: TC-01

**Heurísticas evaluadas:**

- Visibilidad del sistema
- Correspondencia con el mundo real

** Objetivo**

Evaluar si el usuario comprende el formulario y recibe feedback adecuado al ingresar datos.

 **Pasos:**
- El usuario accede al formulario
- Ingresa datos del proyecto
- Guarda la información

** Resultado esperado**

- Comprende los campos sin ayuda
- Reconoce el estado del sistema sin confusion
- Norepite acciones 



**Historias relacionadas**
- Historia 1 – Registro de datos básicos del proyecto
- Historia 2 – Validación avanzada de datos

### Heurística 5: Prevención de errores

** Hipótesis**

Si el sistema valida los datos en tiempo real, entonces reducirá errores de entrada antes del envío.

** Preguntas**
- ¿Se previenen errores antes de ocurrir?
- ¿Se muestran mensajes claros?

**Criterios medibles**

- **Errores prevenidos:** Número de errores bloqueados antes del envío, durante el ingreso de datos incorrectos, con un valor aceptable de ≥ 80%.

- **Errores críticos:** Conteo de errores que permiten avanzar incorrectamente durante la tarea, con un valor aceptable de ≤ 1.

## Caso de Prueba: TC-02

**Heurística evaluada:**

- Prevención de errores

 **Objetivo**

Evaluar si el sistema evita errores en el ingreso de datos.

**Pasos**
- Usuario ingresa datos incorrectos
- Intenta guardar

**  Resultado esperado**
- El sistema bloquea errores
- Muestra mensajes claros

**Historias relacionadas**
- Historia 2 – Validación avanzada de datos

 ## Tarea 2: Generar proyección de costos

###  Heurística 3: Control y libertad del usuario

 **Hipótesis**
Si el sistema permite editar o cancelar fácilmente, entonces el usuario corregirá errores sin perder el flujo.

 **Preguntas:**
- ¿el usuario Puede editar fácilmente?
- ¿Puede cancelar o reiniciar?

**Criterios medibles**

- **Tiempo de corrección:** Tiempo que tarda el usuario en corregir un error, cronometrado desde que lo detecta hasta que lo corrige, durante la edición, con un valor aceptable de ≤ 30 segundos.

- **Corrección sin ayuda:** Usuarios que corrigen errores sin intervención externa durante la tarea, con un valor aceptable de ≥ 85%.

### Heurística 7: Flexibilidad y eficiencia
** Hipótesis:**

Si el flujo es simple, el usuario generará la proyección rápidamente.

** Preguntas**
- ¿El usuario genera la proyección rápidamente?
- ¿Hay pasos innecesarios?

**Criterios medibles**

- **Tiempo total:** Tiempo desde el inicio hasta la generación, cronometrado durante la ejecución, con un valor aceptable de ≤ 2 minutos.

- **Número de pasos:** Conteo de interacciones necesarias durante la tarea, con un valor aceptable de ≤ 4 pasos.

### Caso de Prueba: TC-03

**Heurísticas evaluadas:**

- Control del usuario
- Eficiencia

 **Objetivo**

Evaluar rapidez y control en la generación de proyecciones.

** Pasos**
- Usuario genera una proyección
- Modifica datos
- Vuelve a ejecutar

 **Resultado esperado**
- Puede editar sin problemas
- Flujo rápido y claro

**Historias relacionadas**
- Historia 3 – Predicción de recursos
- Historia 11 – Escenarios comparativos

##  TAREA 3: Analizar dashboard de resultados
 Heurística: Reconocimiento antes que recuerdo
 Hipótesis

Si el dashboard presenta elementos visuales claros (gráficos, indicadores), entonces los usuarios interpretarán correctamente los resultados sin necesidad de recordar instrucciones previas.

**Preguntas**
- ¿El usuario identifica correctamente gráficos e indicadores?
- ¿Puede explicar la información relevante sin ayuda?

**Criterios medibles**

- **Tiempo de interpretación:** Tiempo desde que el usuario visualiza el dashboard hasta que explica los resultados, cronometrado al acceder al dashboard, con un valor aceptable de ≤ 15 segundos.

- **Interpretación correcta:** Porcentaje de usuarios que explican correctamente los resultados después de observar el dashboard, con un valor aceptable de ≥ 85%.

### Heurística: Diseño estético y minimalista

**Hipótesis**

Si el diseño del dashboard es limpio y organizado, entonces los usuarios encontrarán información clave rápidamente sin distracciones.

 Preguntas
- ¿El usuario encuentra información clave rápidamente?
- ¿Percibe el diseño como claro?
**Criterios medibles**

- **Tiempo de búsqueda de información:** Tiempo desde que se solicita un dato hasta que el usuario lo encuentra, cronometrado durante la exploración del dashboard, con un valor aceptable de ≤ 8 segundos.

- **Percepción de claridad:** Calificación de la claridad en escala Likert (1–5) al finalizar la tarea, con un valor aceptable de ≥ 4.

### Caso de prueba: TC-04

**Heurísticas: Reconocimiento + Diseño**

** Objetivo**

Evaluar interpretación y claridad visual

** Pasos**
- Ver dashboard
- Explicar resultados
- Buscar dato clave

 **Resultado esperado**
- Interpreta sin ayuda
- Encuentra información rápido

**Historias**
- Historia 5 – Dashboard
- Historia 8 – Desviaciones
- Historia 20 – Reporte ejecutivo

## TAREA 4: Corregir errores
 **Heurística:** Reconocer, diagnosticar y recuperar errores

 **Hipótesis**

Si los mensajes de error describen claramente el problema y la acción a seguir, entonces los usuarios identificarán y corregirán errores sin asistencia

**Preguntas**
- ¿El usuario entiende el mensaje de error sin ayuda?
- ¿Puede identificar qué debe corregir?

**Criterios medibles**

- **Tiempo de comprensión:** Tiempo hasta que el usuario explica el error al aparecer el mensaje, con un valor aceptable de ≤ 5 segundos.

- **Identificación correcta del error:** Porcentaje de usuarios que describen correctamente qué campo o dato está mal después de leer el mensaje, con un valor aceptable de ≥ 85%.

### Heurística: Consistencia y estándares
**Hipótesis**

Si los elementos de la interfaz mantienen comportamientos consistentes, entonces los usuarios corregirán errores sin generar confusión adicional.

 **Preguntas**
- ¿El usuario reconoce fácilmente dónde corregir el error?
- ¿Los elementos se comportan igual en diferentes pantallas?

**Criterios medibles**

- **Errores por confusión:** Conteo de errores adicionales causados por mala interpretación durante la corrección, con un valor aceptable de ≤ 2.

- **Tiempo de corrección:** Tiempo desde que el usuario identifica el error hasta que lo corrige, cronometrado durante la tarea, con un valor aceptable de ≤ 30 segundos.

## Caso de prueba: TC-05

**Heurísticas:** Error + Consistencia

 **Objetivo**

Evaluar comprensión y corrección de errores

 **Pasos**
- Ingresar dato incorrecto
- Observar mensaje
- Corregir el error

 **Resultado esperado**
- El usuario entiende el error
- Lo corrige sin dificultad ni confusión

 **Historias**
- Historia 2 – Validación de datos
- Historia 14 – Variables influyentes

## TAREA 5: Acceder a ayuda o soporte

**Heurística**: Ayuda y documentación

 **Hipótesis**

Si la ayuda está disponible en el contexto de la tarea y explica claramente cómo resolver el problema, entonces los usuarios podrán resolver sus dudas sin abandonar el flujo.

**Preguntas**
- ¿El usuario encuentra la ayuda desde la interfaz donde tiene la duda?
- ¿La información proporcionada le permite resolver el problema?

**Criterios medibles**

- **Tiempo de acceso a la ayuda:** Tiempo desde que el usuario verbaliza la duda hasta que abre la sección de ayuda, cronometrado durante la ejecución de una tarea con duda, con un valor aceptable de ≤ 10 segundos.

- **Resolución de la duda:** Porcentaje de usuarios que resuelven el problema utilizando únicamente la ayuda del sistema después de consultarla, con un valor aceptable de ≥ 80%.

## Caso de prueba: TC-06

**Heurística: Ayuda**

 **Objetivo**

Evaluar acceso y efectividad de la ayuda

 **Pasos**
- Usuario presenta una duda
- Busca la ayuda
- Aplica la solución

 **Resultado esperado**
- Encuentra la ayuda rápidamente
- Resuelve la duda sin apoyo externo

 **Historias**
- Historia 1 – Registro
- Historia 5 – Dashboard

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


