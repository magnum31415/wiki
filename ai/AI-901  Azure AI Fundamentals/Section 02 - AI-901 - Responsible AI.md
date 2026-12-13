---
title: "Describe principles of responsible AI"
certification: AI-901
section: 2
status: pending
revision: 2
language: es
source: "Udemy - Scott Duffy - Section 2"
tags:
  - azure
  - ai-901
  - responsible-ai
  - security
  - governance
---

# 02 - AI-901 - Describe principles of responsible AI

## 1. Objetivos de aprendizaje

- Identificar y explicar los seis principios de Responsible AI de Microsoft.
- Reconocer riesgos y seleccionar medidas de mitigación apropiadas en escenarios reales.
- Diferenciar principios que se solapan: Fairness e Inclusiveness, Transparency y Accountability, Reliability and Safety y Privacy and Security.
- Aplicar los principios a sistemas de Machine Learning, IA generativa y agentes empresariales.

Esta sección pertenece al dominio **Identify AI concepts and capabilities** del examen AI-901. La [guía oficial](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-901) incluye consideraciones sobre los seis principios. Las listas de controles de estos apuntes desarrollan el material del curso; no constituyen una lista oficial exhaustiva de preguntas del examen.

Nota anterior: [[Section 01 - AI-901 - Azure AI Fundamentals]].

## 2. ¿Qué es Responsible AI?

Responsible AI (IA responsable) es un enfoque de diseño, desarrollo, despliegue y operación de sistemas de IA que busca maximizar sus beneficios y reducir daños a personas, organizaciones y sociedad.

Un modelo aprende relaciones estadísticas a partir de datos y objetivos de entrenamiento. No garantiza decisiones correctas, justas ni legales. Incluso un modelo con una precisión global elevada puede perjudicar a determinados grupos o fallar ante entradas inesperadas.

### Riesgos habituales

| Riesgo | Ejemplo | Principio principalmente relacionado |
|---|---|---|
| Bias (sesgo) | Selección de candidatos que reproduce discriminación histórica | Fairness |
| Alucinaciones | Un asistente inventa una instrucción médica | Reliability and Safety |
| Exposición de datos | Un chatbot revela información confidencial | Privacy and Security |
| Exclusión | Una aplicación no permite utilizar un lector de pantalla | Inclusiveness |
| Opacidad | No se explica una denegación de crédito | Transparency |
| Falta de responsabilidad | Nadie se encarga de corregir errores en producción | Accountability |

> [!IMPORTANT] Idea fundamental
> La IA responsable no es una propiedad exclusiva del modelo. Depende también de los datos, la aplicación, la infraestructura, las personas y los procesos de gobierno.

### Ejemplo: cámaras de tráfico y ampliación de finalidad

Una administración instala cámaras para contar vehículos. Posteriormente propone reconocer matrículas y almacenar historiales de desplazamiento. Si esos datos se filtran o se reutilizan sin controles apropiados, una solución inicialmente limitada puede convertirse en un riesgo de privacidad. Este fenómeno se conoce como *function creep* (ampliación progresiva de la finalidad).

Controles: contar vehículos sin almacenar identificadores cuando no sean necesarios, limitar finalidad y retención, controlar accesos y evaluar el impacto de cambios de uso.

## 3. Los seis principios de Microsoft

| Principio (inglés) | Traducción | Pregunta clave |
|---|---|---|
| Fairness | Equidad | ¿Se trata injustamente a algún grupo? |
| Reliability and Safety | Fiabilidad y seguridad frente a daños | ¿Funciona correctamente y falla de forma segura? |
| Privacy and Security | Privacidad y seguridad de la información | ¿Se protegen los datos y sistemas? |
| Inclusiveness | Inclusión | ¿Pueden acceder y beneficiarse personas diversas? |
| Transparency | Transparencia | ¿Se entiende qué hace, por qué y con qué limitaciones? |
| Accountability | Responsabilidad y rendición de cuentas | ¿Quién responde por las decisiones y resultados? |

```mermaid
flowchart TD
    R[Responsible AI] --> F[Fairness]
    R --> S[Reliability and Safety]
    R --> P[Privacy and Security]
    R --> I[Inclusiveness]
    R --> T[Transparency]
    R --> A[Accountability]
```

> [!TIP] Exam Tip
> Memoriza los nombres en inglés y aprende a reconocer cada principio mediante un caso práctico. Una misma situación puede involucrar varios principios: identifica cuál aborda más directamente el problema descrito.

## 4. Fairness — Equidad

Busca evitar diferencias injustificadas de trato o resultados entre personas o grupos comparables. No implica necesariamente que todas las personas reciban idénticos resultados, sino que las diferencias se basen en criterios pertinentes y justificables.

### 4.1. Training data bias — Sesgo en los datos

Si un sistema de selección aprende de decisiones históricas sesgadas, puede reproducirlas. También puede surgir sesgo por datos poco representativos, etiquetas incorrectas o decisiones de diseño.

**Mitigación:** revisar la procedencia y representatividad de los datos, las etiquetas y variables; evaluar resultados por grupos; corregir sesgos detectados.

### 4.2. Performance parity — Paridad de rendimiento

No basta con calcular accuracy para toda la población. Hay que evaluar los errores por subgrupos relevantes, respetando los requisitos de privacidad y evitando conclusiones basadas en muestras insuficientes.

Ejemplo hipotético:

| Grupo | Casos | Predicciones correctas | Accuracy |
|---|---:|---:|---:|
| A | 900 | 882 | 98 % |
| B | 100 | 60 | 60 % |
| Total | 1000 | 942 | 94,2 % |

El resultado global parece bueno, pero oculta una diferencia importante de rendimiento.

Además de accuracy, pueden ser relevantes las tasas de falsos positivos y negativos, dependiendo del daño y del contexto. No existe una única métrica de equidad válida para todos los casos; distintas métricas pueden entrar en conflicto.

### 4.3. Sensitive feature leakage — Variables proxy

Eliminar atributos sensibles como género u origen no garantiza eliminar el sesgo. Otras variables (código postal, centro educativo, historial laboral) pueden estar correlacionadas con ellos y actuar como *proxies*.

**Mitigación:** analizar variables, correlaciones y resultados; evaluar si su uso es pertinente y justificado.

### 4.4. Allocation harms vs. Quality-of-service harms

- **Allocation harms:** distribución injusta de oportunidades o recursos, como préstamos, puestos de trabajo o salarios.
- **Quality-of-service harms:** calidad desigual de un servicio, como un reconocimiento de voz menos preciso para determinados acentos.

La primera categoría se centra en quién recibe un beneficio; la segunda, en cómo funciona el servicio para diferentes grupos.

### 4.5. Feedback loops — Bucles de retroalimentación

Las decisiones de un modelo pueden influir en los datos futuros. Si esos datos se reutilizan sin revisión, los sesgos iniciales pueden reforzarse.

```mermaid
flowchart LR
    A[Datos históricos sesgados] --> B[Entrenamiento]
    B --> C[Decisiones sesgadas]
    C --> D[Nuevos datos condicionados]
    D --> B
    E[Auditoría y corrección] -.-> D
```

Ejemplo: un sistema recomienda principalmente candidatos de un grupo; las contrataciones resultantes se incorporan al siguiente entrenamiento y refuerzan la preferencia inicial.

> [!TIP] Exam Tip
> Si el enunciado habla de discriminación, sesgo histórico, errores diferentes entre grupos o distribución injusta de oportunidades, piensa en **Fairness**.

## 5. Reliability and Safety — Fiabilidad y seguridad frente a daños

Un sistema debe funcionar de manera suficientemente fiable dentro de sus condiciones previstas de uso, gestionar excepciones y reducir el riesgo de daños. No significa garantizar que nunca se produzca un error.

### 5.1. Edge cases y condiciones inesperadas

Prueba datos ausentes, formatos incorrectos, entradas extremas, idiomas no previstos y situaciones poco representadas en el entrenamiento. En un vehículo automatizado, lluvia intensa o sensores degradados son ejemplos de condiciones que requieren evaluación y límites operativos.

### 5.2. Failure modes — Modos de fallo

- Fallo explícito: se devuelve un error y se activa un procedimiento de recuperación.
- Fallo silencioso: el sistema ofrece un resultado incorrecto sin advertirlo.
- Respuesta incorrecta con aparente confianza: especialmente relevante en LLM.

Diseña *fallbacks*, abstención, escalado y estados seguros. No interpretes la seguridad expresada verbalmente por un LLM como una probabilidad calibrada.

### 5.3. Adversarial robustness

Evalúa la resistencia a entradas maliciosas o manipuladas que intentan provocar comportamientos incorrectos. En IA generativa, incluye pruebas de prompt injection y evasión de restricciones. Realiza red teaming autorizado en entornos controlados.

### 5.4. Human override

Permite que una persona autorizada revise, detenga, corrija o escale decisiones cuando el riesgo lo requiera. La capacidad de intervención debe ser efectiva y no meramente formal.

### 5.5. Distribution shift y drift

| Concepto | Significado | Ejemplo |
|---|---|---|
| Data drift | Cambia la distribución de las entradas P(X) | Cambia el perfil de transacciones bancarias |
| Concept drift | Cambia la relación entre entradas y objetivo P(Y\|X) | Cambian los patrones que permiten identificar fraude |
| Performance degradation | Empeoran las métricas observadas | Aumentan los falsos negativos |

El drift puede provocar degradación, pero no son sinónimos. Monitoriza entradas, resultados y métricas cuando exista información de referencia. Reentrena o actualiza solo tras evaluación y validación.

### 5.6. Testing y guardrails

Incluye pruebas funcionales, regresión, carga, estrés, fallos de dependencias, entradas adversariales y evaluación de contenido dañino. Los guardrails reducen riesgos mediante validaciones, filtros, restricciones de herramientas y políticas externas. No son infalibles.

> [!TIP] Exam Tip
> Fallos en condiciones inesperadas, alucinaciones peligrosas, degradación del modelo y mecanismos de parada segura apuntan a **Reliability and Safety**.

## 6. Privacy and Security — Privacidad y seguridad

Protege los datos personales y confidenciales, la infraestructura, los modelos y sus interfaces frente a accesos, usos, modificaciones o divulgaciones no autorizadas.

### 6.1. Data minimization y purpose limitation

Recoge únicamente la información necesaria para la finalidad prevista. Limita la retención. Si solo necesitas saber cuántas tarjetas posee un cliente, no almacenes números, fechas de caducidad ni códigos de seguridad.

### 6.2. Transparencia del tratamiento y base jurídica

Informa de la finalidad, uso de datos y derechos aplicables. El consentimiento es una posible base jurídica del RGPD, pero no la única. No asumas que siempre es obligatorio ni que cualquier consentimiento legitima cualquier uso.

### 6.3. Training data privacy y memorización

Un modelo puede memorizar y, en ciertas condiciones, reproducir fragmentos de sus datos de entrenamiento. No significa que los almacene como una base de datos consultable ni que toda respuesta coincidente pruebe memorización.

### 6.4. Ataques contra modelos y datos

| Amenaza | Descripción |
|---|---|
| Training data extraction | Intento de recuperar información presente en el entrenamiento |
| Model extraction | Intento de copiar o aproximar el comportamiento de un modelo |
| Data poisoning | Manipulación de datos para alterar el comportamiento aprendido |
| Prompt injection | Instrucciones no confiables que intentan alterar el comportamiento de una aplicación LLM |
| Data leakage | Divulgación indebida de información sensible |

La extracción de modelos no implica necesariamente recuperar exactamente sus pesos.

### 6.5. Secure infrastructure

- Identidad y autorización: Microsoft Entra ID, RBAC y mínimo privilegio.
- Secretos: Azure Key Vault y Managed Identities cuando sean compatibles.
- Red: segmentación y Private Endpoints cuando el servicio y configuración lo permitan.
- Cifrado en tránsito y en reposo.
- Control de acceso a almacenamiento, endpoints, herramientas y pipelines.
- Auditoría con protección y minimización de datos registrados.

### 6.6. Anonimización, pseudonimización y datos sintéticos

| Técnica | Diferencia |
|---|---|
| Anonymization | Busca impedir razonablemente identificar a una persona |
| Pseudonymization | Sustituye identificadores, pero puede permitir reidentificación con información adicional |
| Synthetic data | Genera registros artificiales con propiedades útiles para un objetivo |

Los datos pseudonimizados siguen pudiendo ser personales. Los sintéticos no son automáticamente anónimos: deben evaluarse los riesgos de memorización, reidentificación y sesgo.

### 6.7. Cumplimiento

Considera las obligaciones aplicables según jurisdicción, finalidad, sector y riesgo: RGPD y Reglamento europeo de IA, HIPAA en determinados contextos sanitarios estadounidenses y PCI DSS para entornos de datos de tarjetas. PCI DSS es un estándar sectorial, no una ley general. La aplicación concreta requiere revisión jurídica y de cumplimiento.

> [!TIP] Exam Tip
> Cifrado, acceso no autorizado, datos personales, retención y protección de secretos apuntan a **Privacy and Security**.

## 7. Inclusiveness — Inclusión

Diseña soluciones que puedan utilizar personas con necesidades, capacidades, idiomas y circunstancias diversas.

| Consideración | Ejemplo de diseño |
|---|---|
| Accessibility | Lectores de pantalla, navegación por teclado, subtítulos, texto alternativo |
| Language and culture | Interfaz multilingüe y evaluación de diferencias culturales |
| Low-resource environments | Modo de bajo ancho de banda, interfaces ligeras y alternativas textuales |
| Representative data | Cobertura de usuarios y situaciones relevantes en los datos |
| Participatory design | Incorporar usuarios afectados en diseño y pruebas |
| Inclusive defaults | Evitar opciones predeterminadas que excluyan injustificadamente a ciertos usuarios |

WCAG es una referencia técnica de accesibilidad web. No garantiza por sí sola que toda una solución de IA sea inclusiva.

Ejemplo: un asistente corporativo exclusivamente de voz excluye a algunos usuarios. Ofrecer un canal escrito y compatibilidad con tecnologías de asistencia mejora la inclusión.

> [!TIP] Exam Tip
> Accesibilidad, discapacidad, barreras de idioma, dispositivos limitados y alternativas de interacción apuntan a **Inclusiveness**.

## 8. Transparency — Transparencia

Permite a usuarios y responsables comprender la finalidad, comportamiento, capacidades y limitaciones del sistema, con explicaciones apropiadas al contexto.

### 8.1. Explainability — Explicabilidad

- Global explanation: describe el comportamiento general del modelo y las variables relevantes.
- Local explanation: intenta explicar una predicción concreta.

Una explicación aproximada no demuestra necesariamente causalidad. En un LLM, una justificación generada por el propio modelo puede ser incorrecta y no constituye una traza fiel de su funcionamiento interno.

### 8.2. Model cards

Una ficha de modelo puede documentar versión, proveedor, finalidad, usos recomendados y no recomendados, evaluación, limitaciones, licencia y características técnicas. La información disponible depende del proveedor.

### 8.3. Confidence and uncertainty

Comunica incertidumbre cuando proceda. Usa métricas calibradas, validación externa y mecanismos de abstención según el caso. No inventes porcentajes de confianza de un LLM.

### 8.4. AI disclosure

Informa al usuario cuando interactúa con IA y explica qué puede hacer el sistema. Evita presentar resultados generados como si fueran necesariamente verificados por humanos.

### 8.5. Logging y trazabilidad

Registra cuando sea pertinente la versión del modelo, identificador de ejecución, fuentes consultadas, herramientas utilizadas, decisiones y limitaciones. Evita guardar prompts, datos sensibles o secretos indiscriminadamente.

### 8.6. Limitaciones conocidas

Documenta condiciones de uso, errores habituales, cobertura de idiomas y disponibilidad de información actualizada. Un LLM sin acceso a datos recientes no puede verificar el tiempo meteorológico de hoy; una herramienta externa adecuada podría proporcionarle esa información.

> [!TIP] Exam Tip
> Explicar por qué, comunicar limitaciones, informar de que se utiliza IA y publicar model cards apuntan a **Transparency**.

## 9. Accountability — Responsabilidad y rendición de cuentas

Las personas y organizaciones que desarrollan y despliegan soluciones de IA deben asumir las responsabilidades correspondientes a su función. No pueden atribuir toda la responsabilidad al algoritmo o a un proveedor externo.

| Consideración | Aplicación |
|---|---|
| Ownership | Responsable o equipo identificado para cada sistema |
| Human oversight | Revisión, escalado y corrección de decisiones de alto impacto |
| Governance | Evaluaciones de impacto, políticas y aprobación antes del despliegue |
| Audit trails | Historial de versiones, datos, aprobaciones y cambios |
| Incident response | Investigación, mitigación, recuperación y acciones correctivas |
| Regulatory compliance | Identificación y cumplimiento de obligaciones aplicables |
| Vendor accountability | Evaluar proveedores, contratos, riesgos y responsabilidades compartidas |

La supervisión humana debe adaptarse al riesgo. No toda decisión automatizada requiere aprobación manual individual, pero deben existir controles apropiados y cumplirse las obligaciones aplicables.

> [!TIP] Exam Tip
> Propietario responsable, aprobación, auditoría de responsabilidades, supervisión humana y respuesta a incidentes apuntan a **Accountability**.

## 10. Diferencias importantes para el examen

| Comparación | Primer principio | Segundo principio |
|---|---|---|
| Fairness vs. Inclusiveness | Resultados o trato injusto | Barreras para acceder o participar |
| Transparency vs. Accountability | Comprender cómo y por qué | Identificar quién responde y actúa |
| Reliability and Safety vs. Privacy and Security | Funcionamiento fiable y prevención de daños | Protección de datos y sistemas |
| Transparency vs. Privacy and Security | Información comprensible sobre el sistema | Evitar divulgación indebida de datos |
| Reliability and Safety vs. Accountability | Detectar y gestionar fallos | Asignar responsables para corregirlos |

> [!EXAMPLE] Escenarios ambiguos
> Si un sistema de voz tiene una tasa de error mayor para ciertos acentos, el problema de rendimiento desigual apunta a Fairness. Si no ofrece ningún canal accesible a quienes no pueden hablar, apunta a Inclusiveness. Ambos principios pueden ser relevantes en el mismo producto.

## 11. Aplicación empresarial: agente de diagnóstico de infraestructura

Ejemplo de ampliación profesional: un agente recibe alertas de monitorización, consulta métricas de servidores y propone acciones correctivas.

```mermaid
flowchart TD
    A[Alerta de monitorización] --> B[Validar entrada]
    B --> C[Agente de diagnóstico]
    C --> D[Herramientas de lectura autorizadas]
    D --> C
    C --> E[Validar recomendación]
    E --> F{Acción crítica?}
    F -->|Sí| G[Aprobación humana]
    F -->|No| H[Informar diagnóstico]
    G --> I[Ejecutor con permisos y políticas]
    B -.-> J[Auditoría y métricas]
    C -.-> J
    I -.-> J
```

| Principio | Control de arquitectura |
|---|---|
| Fairness | Evaluar si el diagnóstico funciona adecuadamente para distintos entornos y evitar sesgos injustificados que afecten a equipos o usuarios |
| Reliability and Safety | Timeouts, límites de llamadas, validación de salidas, pruebas y fallback |
| Privacy and Security | Herramientas de mínimo privilegio, red privada donde proceda, secretos protegidos y datos minimizados |
| Inclusiveness | Informes accesibles y alternativas de interacción apropiadas |
| Transparency | Evidencias, métricas utilizadas y limitaciones del diagnóstico |
| Accountability | Service owner, aprobación de operaciones destructivas y registro de responsables |

> [!IMPORTANT] Arquitectura
> Un prompt que prohíbe reiniciar servidores no es un control de autorización. Impide esa operación mediante permisos y políticas del ejecutor, independientemente de lo que solicite el LLM.

### Checklist de ciclo de vida

- [ ] Diseño: finalidad, riesgos, usuarios afectados y responsable.
- [ ] Datos: calidad, representatividad, minimización y permisos.
- [ ] Evaluación: métricas por grupos cuando proceda, robustez y seguridad.
- [ ] Despliegue: controles externos al modelo, aprobación y rollback.
- [ ] Operación: monitorización, auditoría e incident response.
- [ ] Evolución: reevaluar cambios del modelo, datos, herramientas y finalidad.

## 12. Preguntas de repaso tipo AI-901

Preguntas originales de práctica, no preguntas oficiales ni filtraciones del examen. Responde antes de desplegar cada solución.

### Pregunta 1

Un modelo de selección de personal recomienda menos mujeres que hombres con cualificaciones comparables. ¿Qué principio aborda más directamente este riesgo?

A. Transparency  
B. Fairness  
C. Accountability  
D. Privacy and Security

> [!success]- Solución
> **B. Fairness.** El problema es una posible desigualdad injustificada en la selección.

### Pregunta 2

Una aplicación añade navegación por teclado y compatibilidad con lectores de pantalla. ¿Qué principio aplica principalmente?

A. Inclusiveness  
B. Fairness  
C. Reliability and Safety  
D. Accountability

> [!success]- Solución
> **A. Inclusiveness.** El objetivo es eliminar barreras de acceso.

### Pregunta 3

Un modelo funciona en pruebas normales, pero produce resultados peligrosos ante datos incompletos. ¿Qué principio debe reforzarse?

A. Transparency  
B. Privacy and Security  
C. Reliability and Safety  
D. Inclusiveness

> [!success]- Solución
> **C. Reliability and Safety.** Debe gestionar entradas inesperadas y fallar de forma segura.

### Pregunta 4

Una empresa publica una ficha que describe los usos previstos y limitaciones de su modelo. ¿Qué principio representa?

A. Accountability  
B. Transparency  
C. Fairness  
D. Inclusiveness

> [!success]- Solución
> **B. Transparency.** La ficha facilita entender el modelo y sus limitaciones.

### Pregunta 5

Una aplicación necesita conocer el número de tarjetas de un cliente, pero no sus números completos. ¿Qué medida debe adoptar?

A. Data minimization  
B. Model extraction  
C. Performance parity  
D. Concept drift

> [!success]- Solución
> **A. Data minimization.** Recoger exclusivamente lo necesario protege la privacidad.

### Pregunta 6

Una empresa asigna un propietario a cada sistema de IA y define procedimientos para investigar incidentes. ¿Qué principio destaca?

A. Transparency  
B. Reliability and Safety  
C. Accountability  
D. Fairness

> [!success]- Solución
> **C. Accountability.** Se asigna responsabilidad por resultados e incidentes.

### Pregunta 7

Aunque se elimina el atributo género, un modelo aprende a utilizar variables relacionadas indirectamente con él. ¿Qué riesgo describe?

A. Data drift  
B. Sensitive feature leakage  
C. Human override  
D. Data minimization

> [!success]- Solución
> **B. Sensitive feature leakage.** Variables proxy pueden mantener el sesgo.

### Pregunta 8

Un modelo presenta accuracy global del 95 %, pero solo del 60 % en un grupo. ¿Qué debería hacerse primero?

A. Ignorar el resultado porque la media es elevada.  
B. Publicar el modelo sin cambios.  
C. Evaluar el rendimiento por grupos e investigar la diferencia.  
D. Eliminar toda la documentación.

> [!success]- Solución
> **C.** La evaluación desagregada permite detectar problemas de Fairness que oculta la media.

### Pregunta 9

Un modelo de fraude deja de funcionar bien porque cambia la relación entre el comportamiento observado y el fraude real. ¿Qué fenómeno describe?

A. Concept drift  
B. Model card  
C. Allocation harm  
D. Anonymization

> [!success]- Solución
> **A. Concept drift.** Cambia la relación P(Y dado X). El rendimiento debe reevaluarse.

### Pregunta 10

Una empresa cifra los datos y limita el acceso a los endpoints de IA mediante RBAC. ¿Qué principio aborda principalmente?

A. Inclusiveness  
B. Privacy and Security  
C. Transparency  
D. Fairness

> [!success]- Solución
> **B. Privacy and Security.** Los controles protegen información y sistemas.

### Pregunta 11

Un chatbot informa de que es una IA y comunica que no puede verificar determinados hechos. ¿Qué principio aplica?

A. Accountability  
B. Fairness  
C. Transparency  
D. Inclusiveness

> [!success]- Solución
> **C. Transparency.** Identifica la naturaleza y limitaciones del servicio.

### Pregunta 12

Las decisiones sesgadas de un modelo se incorporan como etiquetas al siguiente entrenamiento sin revisión. ¿Qué problema puede aparecer?

A. Feedback loop  
B. Private Endpoint  
C. Global explanation  
D. Encryption at rest

> [!success]- Solución
> **A. Feedback loop.** Las decisiones previas pueden reforzar sesgos futuros.

### Pregunta 13 (selecciona dos)

¿Qué controles mejoran directamente Reliability and Safety?

A. Pruebas de entradas inesperadas.  
B. Publicar únicamente la licencia del modelo.  
C. Definir fallback ante fallos.  
D. Recoger todos los datos personales disponibles.

> [!success]- Solución
> **A y C.** Las pruebas y los mecanismos de recuperación reducen riesgos operativos.

### Pregunta 14

Un responsable puede revisar una recomendación de crédito, modificarla justificadamente y asumir la responsabilidad final. ¿Qué principio destaca el enunciado?

A. Accountability  
B. Inclusiveness  
C. Data minimization  
D. Transparency

> [!success]- Solución
> **A. Accountability.** El énfasis está en la responsabilidad y supervisión humana, aunque también contribuya a la seguridad.

### Pregunta 15

Un proveedor sustituye los nombres de clientes por identificadores y conserva una tabla que permite recuperar sus identidades. ¿Cómo se denomina esta técnica?

A. Anonimización irreversible  
B. Pseudonimización  
C. Fine-tuning  
D. Model extraction

> [!success]- Solución
> **B. Pseudonimización.** La identidad puede recuperarse mediante información adicional.

## 13. Resumen y glosario

> [!IMPORTANT] Cheat sheet
> - **Fairness:** trato y resultados equitativos.
> - **Reliability and Safety:** funcionamiento fiable y prevención de daños.
> - **Privacy and Security:** protección de información e infraestructura.
> - **Inclusiveness:** acceso y participación de personas diversas.
> - **Transparency:** comprensión de capacidades, decisiones y limitaciones.
> - **Accountability:** responsabilidad humana y organizativa.

| Término | Definición breve |
|---|---|
| Bias | Sesgo sistemático en datos, diseño o resultados |
| Proxy feature | Variable indirectamente asociada con otra característica |
| Guardrail | Control para limitar comportamientos o acciones no deseadas |
| Red teaming | Evaluación adversarial controlada |
| Human-in-the-loop | Participación humana en puntos del proceso |
| Model card | Ficha descriptiva de un modelo |
| Audit trail | Registro trazable de acciones y cambios |
| Data lineage | Procedencia y transformaciones de los datos |
| Drift | Cambio en distribuciones o relaciones relevantes para el modelo |
| PII | Personally Identifiable Information |

## 14. Correcciones y matices respecto al curso

### 14.1. Correspondencia con la transcripción facilitada

La revisión utiliza como fuente principal la transcripción completa de la sección 2 (archivo `Markdown pegado.md`). El curso presenta primero los riesgos y los seis principios, y después desarrolla las consideraciones de cada uno. La siguiente tabla permite comprobar la cobertura de todos los bloques del instructor:

| Principio | Consideraciones de la transcripción |
|---|---|
| Fairness | Training data bias; performance parity; sensitive feature leakage; allocation vs. quality of service; feedback loops |
| Reliability and Safety | Edge cases; failure modes; adversarial robustness; human override; distribution shift; testing; guardrails |
| Privacy and Security | Data minimization; consent and transparency; training data privacy; extraction attacks; secure infrastructure; synthetic data; regulatory compliance |
| Inclusiveness | Accessibility; language and culture; low-resource settings; representation in training data; participatory design; inclusive defaults |
| Transparency | Explainability (global/local); model cards; confidence and uncertainty; AI disclosure; logging; limitations |
| Accountability | Ownership; human oversight; governance; audit trails; incident response; regulatory compliance; vendor accountability |

> [!NOTE] Sobre el recuento del curso
> El instructor menciona seis consideraciones de Reliability and Safety al cerrar la lección, aunque desarrolla siete temas diferenciables. En estos apuntes se agrupan testing y guardrails en el apartado 5.6. No se trata de una clasificación oficial obligatoria de Microsoft.

### 14.2. Ejemplos adicionales de la transcripción

| Escenario descrito por el instructor | Aprendizaje |
|---|---|
| Selección de currículos basada en decisiones históricas | Fairness: revisar sesgos heredados y resultados por grupos. |
| Vehículo autónomo en condiciones meteorológicas difíciles | Reliability and Safety: probar condiciones fuera del escenario ideal y prever una respuesta segura. |
| Inferir un embarazo mediante hábitos de compra (anécdota no verificada en el curso) | Privacy and Security: las inferencias también pueden revelar información sensible. |
| Asistente de voz que no entiende ciertos acentos o dificultades del habla | Inclusiveness: ampliar las opciones de interacción; Fairness si el foco es la desigualdad de rendimiento. |
| Denegación de un préstamo sin explicación comprensible | Transparency: explicar los factores pertinentes de una decisión. |
| Organización que utiliza un modelo de un tercero | Accountability: mantener responsabilidades de gobierno, supervisión y respuesta a incidentes. |

### 14.3. Matices técnicos (ampliaciones respecto a la transcripción)


- Equidad no significa resultados idénticos para todos ni se garantiza eliminando atributos sensibles.
- Allocation harms y quality-of-service harms son categorías distintas de daño; no equivalen simplemente a salarios o beneficios.
- El consentimiento no es siempre la única base jurídica para tratar datos personales.
- Anonimizar o pseudonimizar registros existentes no equivale a generar datos sintéticos.
- Extraer información del entrenamiento y copiar un modelo son riesgos distintos; copiar su comportamiento no exige recuperar sus pesos exactos.
- La confianza verbal y las explicaciones generadas por un LLM no garantizan exactitud ni explicabilidad fiel.
- La supervisión humana se diseña según riesgo y obligaciones; no existe una regla universal que exija aprobación manual de cada decisión.
- Los ejemplos anecdóticos sobre empresas y predicciones extremas de desempleo de la transcripción no se presentan aquí como hechos verificados. Se han sustituido por escenarios conceptuales útiles para el examen.

## 15. Referencias y conceptos relacionados

Referencias oficiales recogidas en la versión anterior (no se han vuelto a consultar en esta revisión):

- [Microsoft Learn — AI-901 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-901)
- [Microsoft — Responsible AI Principles and Approach](https://www.microsoft.com/en-us/ai/principles-and-approach)
- [Microsoft — Responsible AI](https://www.microsoft.com/en-us/ai/responsible-ai)
- [Microsoft Learn — Responsible AI for agent design](https://learn.microsoft.com/en-us/agents/design-guidelines/responsible-ai)
- [Udemy — Curso corporativo (transcripción facilitada por el estudiante)](https://synlab.udemy.com/course/ai900-azure)

Notas relacionadas (enlaces previstos, algunas pueden no existir todavía): [[Machine Learning]], [[Generative AI]], [[Microsoft Foundry]], [[AI Agents]], [[AI Security]], [[Model Evaluation]].

[Ficha de repaso de IA responsable](azure-concepts.md)
