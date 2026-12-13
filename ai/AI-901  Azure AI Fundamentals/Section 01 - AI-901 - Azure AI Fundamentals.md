---
title: "AI-901 - Azure AI Fundamentals: Introducción"
certification: AI-901
section: 1
status: pending
source: Udemy - Scott Duffy
verified: 2026-12-13
tags:
  - azure
  - ai
  - ai-901
  - machine-learning
---

# 01. AI-901 — Azure AI Fundamentals

## 1. Objetivos de aprendizaje

- Comprender qué es la inteligencia artificial y su relación con Machine Learning.
- Distinguir las principales cargas de trabajo de IA.
- Comprender qué es un modelo y su ciclo de vida.
- Identificar los servicios de IA de Microsoft y el papel de Microsoft Foundry.
- Diferenciar el antiguo examen AI-900 del actual AI-901.

## 2. Certificación y examen

**Microsoft Certified: Azure AI Fundamentals** es la certificación; **AI-901** es el examen vigente para obtenerla. El examen AI-900 fue retirado el 30 de junio de 2026.

| Característica | AI-900 (retirado) | AI-901 (vigente) |
|---|---|---|
| Orientación | Fundamentos conceptuales | Fundamentos y desarrollo de soluciones |
| Perfil | Técnico y no técnico | Iniciación al desarrollo de IA |
| Programación | No era un requisito central | Familiaridad con Python, REST APIs y SDK |
| Plataforma | Servicios de Azure AI | Microsoft Foundry |
| IA generativa | Un dominio del examen | Parte transversal del temario |

### 2.1 Temario oficial AI-901

| Dominio | Peso |
|---|---:|
| Conceptos y capacidades de IA | 40–45 % |
| Implementación de soluciones con Microsoft Foundry | 55–60 % |

El primer dominio abarca IA responsable, capacidades y configuración de modelos, y reconocimiento de cargas de trabajo. El segundo se centra en el uso práctico de servicios y modelos, incluyendo interacción programática con ellos. La puntuación mínima oficial es 700 sobre 1000 (puntuación escalada, no necesariamente un 70 % de respuestas correctas).

> [!IMPORTANT] Examen
> El curso combina contenido histórico AI-900 con material AI-901. Utiliza la guía oficial vigente como referencia para determinar qué estudiar. No asumas que una exclusión del antiguo examen sigue siendo válida.

## 3. Artificial Intelligence (AI)

La inteligencia artificial (IA) es el campo de la informática dedicado a crear sistemas capaces de realizar tareas asociadas con capacidades cognitivas humanas, como reconocer imágenes, interpretar lenguaje, generar contenido o apoyar decisiones.

No implica necesariamente conciencia, comprensión humana ni autonomía completa.

### 3.1 Narrow AI vs. General AI

| Concepto | Descripción | Ejemplo |
|---|---|---|
| Narrow AI (ANI) | Sistemas especializados en tareas o familias de tareas | Clasificación de imágenes, traducción |
| Artificial General Intelligence (AGI) | Capacidad general para aprender y resolver problemas en una amplia variedad de dominios | Concepto de investigación sin criterio universalmente aceptado de consecución |

> [!WARNING] Error conceptual
> La autoconciencia no es un requisito definitorio de AGI. Tampoco un LLM, por ser capaz de realizar muchas tareas, demuestra por sí solo inteligencia general.

### 3.2 Relación entre IA, ML y Deep Learning

```mermaid
flowchart TD
    AI[Artificial Intelligence] --> ML[Machine Learning]
    AI --> OTHER[Otros enfoques de IA]
    ML --> DL[Deep Learning]
    DL --> GEN[Modelos generativos modernos]
    GEN --> LLM[Large Language Models]
```

- **AI:** disciplina general.
- **Machine Learning (ML):** métodos que aprenden patrones a partir de datos.
- **Deep Learning (DL):** técnicas de ML basadas en redes neuronales de múltiples capas.
- **Generative AI:** sistemas que generan contenido; muchos modelos actuales utilizan Deep Learning.
- **LLM:** modelos de lenguaje de gran escala, generalmente basados en redes neuronales profundas.

El diagrama es una simplificación: no toda IA generativa requiere Deep Learning, ni todo Deep Learning es generativo.

## 4. Machine Learning (ML)

ML permite obtener un modelo a partir de datos y un procedimiento de aprendizaje, en lugar de definir manualmente todas las reglas de decisión.

### 4.1 Programación tradicional frente a ML

```mermaid
flowchart LR
    A[Datos] --> C[Programa con reglas explícitas]
    B[Reglas] --> C
    C --> D[Resultado]
    E[Datos de entrenamiento] --> G[Algoritmo de aprendizaje]
    G --> H[Modelo entrenado]
    I[Nuevos datos] --> H
    H --> J[Predicción]
```

Ejemplo: un semáforo convencional utiliza intervalos y reglas programadas. Un modelo de ML podría estimar la demanda de tráfico según el histórico, la dirección, la hora y el día. Un controlador utilizaría esas estimaciones para ajustar los intervalos respetando restricciones de seguridad.

> [!NOTE]
> ML no elimina la programación. Los ingenieros diseñan el pipeline, eligen algoritmos y objetivos, preparan datos y validan resultados. Predecir tráfico y optimizar un semáforo son problemas relacionados, pero diferentes.

### 4.2 Tipos de aprendizaje

| Tipo | Datos y objetivo | Ejemplo |
|---|---|---|
| Supervised Learning | Ejemplos con resultados objetivo conocidos (labels) | Predecir precio, detectar spam |
| Unsupervised Learning | Datos sin etiquetas objetivo; descubrir estructura | Agrupar clientes por comportamiento |
| Reinforcement Learning | Aprender una política mediante interacciones y recompensas | Control adaptativo en un simulador |

> [!WARNING] Corrección de la transcripción
> El instructor menciona por error Unsupervised Learning al explicar el aprendizaje con datos etiquetados. Esa definición corresponde a Supervised Learning. Que los campos tengan nombres no implica que existan etiquetas objetivo.

### 4.3 Tipos de problemas

| Problema | Resultado | Ejemplo |
|---|---|---|
| Regression | Valor numérico continuo | Precio de una vivienda |
| Classification | Categoría | Correo spam/no spam |
| Clustering | Agrupaciones descubiertas en los datos | Segmentación de clientes |

Una clasificación puede ser binaria o multiclase. Una predicción no tiene por qué referirse al futuro: identificar una imagen actual también es inferencia.

## 5. Modelo de Machine Learning

Un modelo es una representación matemática o computacional que utiliza patrones aprendidos para producir resultados a partir de entradas. El algoritmo de entrenamiento es el procedimiento que ajusta el modelo; no es lo mismo que el modelo resultante.

| Concepto | Significado |
|---|---|
| Feature | Variable de entrada utilizada por el modelo |
| Label | Resultado objetivo conocido en aprendizaje supervisado |
| Training | Proceso de ajuste del modelo usando datos |
| Parameters | Valores internos aprendidos durante el entrenamiento |
| Hyperparameters | Configuraciones del proceso o estructura del modelo |
| Inference | Uso de un modelo entrenado con nuevas entradas |
| Generalization | Capacidad de funcionar con datos no vistos |

Ejemplo: para predecir tráfico, las features pueden ser hora, día y dirección; la label puede ser la cantidad de vehículos observada. Tras entrenar, el modelo estima el tráfico para nuevas entradas.

### 5.1 Ciclo de vida

```mermaid
flowchart TD
    A[Definir problema] --> B[Recopilar y preparar datos]
    B --> C[Separar entrenamiento, validación y prueba]
    C --> D[Entrenar modelo]
    D --> E[Validar y ajustar]
    E --> F[Evaluación final con datos de prueba]
    F --> G{Cumple requisitos?}
    G -->|No| B
    G -->|Sí| H[Deploy]
    H --> I[Inference y monitorización]
    I --> J{Degradación?}
    J -->|Sí| B
    J -->|No| I
```

- Training set: ajusta parámetros.
- Validation set: permite seleccionar y ajustar modelos.
- Test set: evaluación final con datos no utilizados para ajustar el modelo.
- Deployment: pone el modelo a disposición de aplicaciones o procesos.
- Monitoring: comprueba calidad, latencia, errores y cambios en los datos.

### 5.2 Evaluación

| Métrica | Uso |
|---|---|
| Accuracy | Proporción de clasificaciones correctas |
| Precision | Proporción de positivos predichos que son verdaderos positivos |
| Recall | Proporción de positivos reales detectados |
| F1-score | Media armónica de precision y recall |
| MAE | Error absoluto medio en regresión |
| RMSE | Raíz del error cuadrático medio en regresión |

> [!WARNING]
> Confundir una motocicleta con una bicicleta sigue siendo una clasificación incorrecta bajo accuracy convencional. La confianza del modelo no equivale a exactitud; para distinguir gravedad de errores hacen falta métricas o costes específicos.

> [!EXAMPLE] Analogía de infraestructura
> Si un detector de incidentes acierta en el 99 % de los casos porque casi nunca hay incidentes, puede ser inútil si no detecta ninguno de los incidentes reales. No basta con accuracy: hay que considerar recall, precision y el coste de los falsos negativos.

## 6. AI Workloads (cargas de trabajo)

| Workload | Finalidad | Ejemplo |
|---|---|---|
| Machine Learning predictivo | Estimar valores o clasificar | Predecir demanda de CPU |
| Computer Vision | Interpretar imágenes y vídeo | Detectar objetos, OCR |
| NLP (Natural Language Processing) | Procesar lenguaje humano | Sentimiento, entidades, palabras clave |
| Speech | Procesar o generar voz | Speech-to-text, text-to-speech |
| Translation | Traducir entre idiomas | Traducir documentación |
| Information Extraction | Extraer información estructurada | Campos de facturas |
| Generative AI | Generar contenido | Resumir incidencias, generar texto |

### 6.1 Diferencias que conviene memorizar

- Image classification: identifica categorías presentes en una imagen.
- Object detection: identifica y localiza objetos.
- OCR: reconoce texto contenido en imágenes o documentos.
- Sentiment analysis: estima el sentimiento expresado en texto.
- Named Entity Recognition (NER): identifica entidades como personas, lugares u organizaciones.
- Key phrase extraction: identifica expresiones relevantes.
- Speech-to-text: convierte audio hablado en texto.
- Text-to-speech: convierte texto en audio hablado.

## 7. Servicios de IA en Azure

Mapa conceptual de servicios mencionados en el curso; no es una lista exhaustiva ni garantiza que cada servicio o característica histórica siga disponible.

| Servicio o familia | Uso principal |
|---|---|
| Microsoft Foundry | Desarrollo, despliegue y evaluación de soluciones de IA |
| Azure OpenAI | Acceso a modelos OpenAI alojados en Azure |
| Azure Machine Learning | Entrenamiento, evaluación y operación de modelos ML |
| Vision | Análisis de imágenes y OCR |
| Language | Procesamiento y análisis de texto |
| Speech | Reconocimiento y síntesis de voz |
| Translator | Traducción automática |
| Document Intelligence | Extracción estructurada de documentos |
| Azure Bot Service | Integración de aplicaciones conversacionales (referencia histórica del curso) |
| Immersive Reader | Apoyo a lectura y accesibilidad |
| Video Indexer | Análisis e indexación audiovisual |

> [!CAUTION] Nomenclatura y alcance
> El curso utiliza nombres de distintas épocas: Cognitive Services, Azure AI services y Foundry Services. No son necesariamente equivalentes exactos en todos los recursos, APIs o funcionalidades. Verificaremos la nomenclatura, disponibilidad y restricciones al estudiar cada servicio. No memorices como vigentes las funciones históricas de reconocimiento de celebridades, caras o monumentos citadas por el instructor sin comprobarlas.

### 7.1 Integración empresarial mediante APIs

```mermaid
flowchart LR
    A[Aplicación corporativa] --> B[Backend Python o API]
    B --> C[Autenticación y autorización]
    C --> D[Endpoint de modelo o servicio IA]
    D --> E[Resultado]
    E --> B
```

Consumir un modelo preentrenado permite incorporar IA sin entrenar un modelo desde cero. El equipo de desarrollo sigue siendo responsable de autenticación, permisos, validación, tratamiento de errores, protección de datos, observabilidad y costes.

### 7.2 Chatbot, LLM y agente

- Chatbot basado en reglas: sigue flujos y decisiones predefinidas.
- Chatbot con LLM: utiliza un modelo generativo para construir respuestas.
- Agente: sistema que utiliza un modelo y puede seleccionar acciones o herramientas para avanzar hacia un objetivo, sujeto a controles externos.

Un chatbot no tiene por qué ser un agente y un agente no tiene por qué tener una interfaz conversacional.

## 8. Responsible AI

Microsoft organiza su enfoque de IA responsable en seis principios:

| Principio | Ejemplo |
|---|---|
| Fairness (equidad) | Evaluar diferencias de rendimiento entre grupos |
| Reliability and Safety (fiabilidad y seguridad operacional) | Probar escenarios de fallo antes de desplegar |
| Privacy and Security (privacidad y seguridad) | Proteger datos y limitar acceso |
| Inclusiveness (inclusión) | Facilitar accesibilidad mediante subtítulos |
| Transparency (transparencia) | Informar sobre uso y limitaciones de IA |
| Accountability (responsabilidad) | Definir responsables y mecanismos de supervisión |

La transcripción introduce riesgos de vigilancia y perfilado. La posibilidad técnica de inferir atributos personales no implica que su uso esté autorizado ni sea apropiado.

## 9. Puntos clave para el examen

> [!IMPORTANT]
> - AI es más amplia que ML; ML es más amplio que Deep Learning.
> - Supervised Learning utiliza etiquetas objetivo; Unsupervised Learning no.
> - Regression predice valores numéricos; Classification predice categorías.
> - Training ajusta el modelo; inference lo utiliza.
> - El conjunto de prueba debe mantenerse independiente del ajuste.
> - Distingue Vision, Language, Speech e Information Extraction según la tarea.
> - AI-901 exige fundamentos técnicos de implementación, no únicamente teoría.

## 10. Preguntas de repaso

Preguntas originales de práctica; no son preguntas reales del examen Microsoft.

1. ¿Qué tipo de ML permite predecir el precio de una vivienda? A) Clustering B) Regression C) Classification D) OCR.
2. ¿Qué caracteriza el aprendizaje supervisado? A) Ausencia de etiquetas B) Recompensas exclusivamente C) Resultados objetivo conocidos D) No necesita datos.
3. ¿Qué técnica agrupa clientes sin categorías predefinidas? A) Clustering B) Regression C) OCR D) Speech-to-text.
4. ¿Qué diferencia existe entre training e inference? A) Son idénticos B) Training ajusta el modelo e inference lo utiliza C) Inference siempre reentrena D) Training solo ocurre en producción.
5. ¿Qué workload identifica y localiza objetos en una imagen? A) Sentiment analysis B) Translation C) Object detection D) Text-to-speech.
6. ¿Qué servicio es adecuado para extraer campos de una factura? A) Speech B) Document Intelligence C) Translator D) Immersive Reader.
7. ¿Qué principio se relaciona con evaluar diferencias de rendimiento entre grupos? A) Fairness B) Transparency C) Accountability D) Inclusiveness.
8. ¿Qué afirmación es correcta sobre AGI? A) Requiere necesariamente autoconciencia B) Es sinónimo de cualquier chatbot C) Se refiere a inteligencia de aplicación general D) Es equivalente a OCR.
9. ¿Para qué se utiliza un conjunto de prueba independiente? A) Ajustar repetidamente hiperparámetros B) Evaluar generalización C) Guardar secretos D) Desplegar el modelo.
10. ¿Qué dominio tiene mayor peso en AI-901? A) Implementación con Microsoft Foundry B) Administración de redes C) Clustering exclusivamente D) Gobernanza de suscripciones.

> [!question]- Soluciones y explicación
> 1. **B** — El precio es un valor numérico continuo.
> 2. **C** — El modelo aprende a partir de ejemplos con resultados objetivo.
> 3. **A** — Clustering descubre agrupaciones sin etiquetas objetivo.
> 4. **B** — Entrenar e inferir son etapas distintas.
> 5. **C** — Object detection identifica y localiza.
> 6. **B** — Document Intelligence extrae información de documentos.
> 7. **A** — Fairness busca evitar resultados injustamente diferenciados.
> 8. **C** — La capacidad general no implica necesariamente conciencia.
> 9. **B** — Permite evaluar sobre datos no empleados en el ajuste.
> 10. **A** — Implementación representa el 55–60 %.

## 11. Glosario y notas relacionadas

Enlaces previstos para futuras secciones del vault (todavía no se han creado estas notas):

- [[Responsible AI]]
- [[Machine Learning]]
- [[Generative AI]]
- [[Large Language Models]]
- [[Microsoft Foundry]]
- [[Computer Vision]]
- [[Natural Language Processing]]
- [[AI Agents]]

## 12. Referencias

- [Curso Udemy — Scott Duffy](https://synlab.udemy.com/course/ai900-azure) — transcripción de la sección 1 facilitada por el estudiante.
- [Microsoft Learn — Azure AI Fundamentals](https://learn.microsoft.com/en-us/credentials/certifications/azure-ai-fundamentals/)
- [Microsoft Learn — Examen AI-901](https://learn.microsoft.com/en-us/credentials/certifications/exams/ai-901/)
- [Microsoft Learn — Guía de estudio AI-901](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-901)
- [Microsoft Learn — Exámenes retirados](https://learn.microsoft.com/en-us/credentials/retired-certification-exams)

Verificación del temario: 13 de diciembre de 2026. La ampliación sobre métricas, ciclo de vida, aprendizaje por refuerzo y agentes aporta contexto técnico; no supone que todos esos detalles sean objetivos explícitos del examen vigente.
