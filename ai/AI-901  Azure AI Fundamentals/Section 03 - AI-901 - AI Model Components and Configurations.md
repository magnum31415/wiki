---
title: "Identify AI model components and configurations"
certification: AI-901
section: 3
status: pending
language: es
source: "Udemy - Scott Duffy - Section 3"
tags:
  - azure
  - ai-901
  - generative-ai
  - microsoft-foundry
  - models
---

# 03 - AI-901 - Identify AI model components and configurations

## 1. Objetivos de aprendizaje

Esta sección pertenece al dominio **Identify AI concepts and capabilities (40–45 %)**. La [guía oficial AI-901](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-901) recoge tres objetivos:

1. Describe how generative AI models work.
2. Identify an appropriate AI model, based on capabilities.
3. Identify appropriate model deployment options and configuration parameters.

Estos apuntes integran las dos transcripciones facilitadas: funcionamiento de IA generativa, selección de modelos, despliegue y demostración del Playground. Las ampliaciones técnicas se identifican como tales; no todos sus detalles son requisitos explícitos del examen.

Nota anterior: [[Section 02 - AI-901 - Responsible AI]].

## 2. Funcionamiento de la IA generativa (Generative AI)

### 2.1. IA tradicional frente a IA generativa

La IA generativa aprende patrones de los datos y genera contenido nuevo condicionado por una entrada. No se limita a asignar etiquetas o extraer información.

| Tarea | IA analítica o especializada | IA generativa |
|---|---|---|
| Imagen de una manzana | Identificar la etiqueta «manzana» | Crear una imagen de una manzana |
| Comentario de un cliente | Clasificar el sentimiento | Redactar una respuesta |
| Histórico de ventas | Estimar ventas futuras | Redactar un informe sobre ventas |
| Código | Detectar una categoría de error | Generar una función Python |

Puede generar texto, imágenes, audio, vídeo y código. Los modelos generativos también pueden realizar clasificación y extracción; esto no significa que sean la opción óptima para todas las tareas.

> [!IMPORTANT] Exam Tip
> Si el requisito principal es crear contenido nuevo, piensa en Generative AI. Si consiste en identificar una clase conocida, piensa primero en Classification.

### 2.2. Deep Learning y redes neuronales

Una red neuronal combina capas de operaciones matemáticas con parámetros ajustables (weights). Durante el entrenamiento, se calcula una función de pérdida y se ajustan los parámetros para reducirla. Deep Learning emplea redes con múltiples capas que aprenden representaciones complejas.

Los parámetros no son documentos ni registros de una base de datos. Son valores numéricos aprendidos. El número de parámetros tampoco equivale al número de ejemplos de entrenamiento.

### 2.3. Pretraining, post-training y fine-tuning

| Concepto | Qué hace | Ejemplo |
|---|---|---|
| Pretraining | Aprende patrones generales a partir de grandes colecciones de datos | Predecir el siguiente token |
| Supervised Fine-Tuning (SFT) | Ajusta pesos mediante ejemplos de entradas y respuestas deseadas | Aprender a seguir instrucciones |
| Reinforcement Learning (RL) | Optimiza el comportamiento mediante señales de recompensa | Favorecer respuestas que satisfacen criterios definidos |
| RLHF | Variante de RL que utiliza señales derivadas de preferencias humanas | Preferir respuestas útiles frente a respuestas deficientes |
| Inference | Utiliza un modelo entrenado para producir resultados | Responder a una consulta |

```mermaid
flowchart LR
    A[Training data] --> B[Pretraining]
    B --> C[Base model]
    C --> D[Post-training opcional]
    D --> E[Modelo desplegado]
    F[Prompt] --> E
    E --> G[Respuesta]
```

> [!WARNING] Corrección de la transcripción
> Entrenar con preguntas y respuestas escritas por expertos no es automáticamente reinforcement learning: puede ser SFT. El RL requiere una señal de recompensa. La secuencia concreta de post-training depende del modelo.

### 2.4. Foundation Models

Un foundation model se entrena sobre datos amplios y puede adaptarse a múltiples tareas. Un LLM generalista es un ejemplo. Puede reutilizarse mediante prompting, herramientas, RAG o fine-tuning.

Un modelo especializado está orientado a una tarea o dominio concreto, como la clasificación de productos de una empresa. Un modelo especializado puede derivar de un foundation model; ambas categorías no son necesariamente excluyentes.

| Alternativa | Modifica pesos | Finalidad |
|---|---|---|
| Prompt Engineering | No | Mejorar instrucciones y formato |
| RAG | No | Incorporar información recuperada en el contexto |
| Fine-tuning | Sí, de todo o parte del modelo | Adaptar comportamiento a ejemplos específicos |
| Training from scratch | Sí | Aprender un modelo desde su inicialización |

> [!INFO] Ampliación técnica
> Para incorporar documentación empresarial actualizada, suele ser más razonable evaluar RAG antes de entrenar un modelo desde cero. Fine-tuning y RAG resuelven problemas distintos y pueden combinarse.

## 3. Transformer, attention y tokens

### 3.1. Transformer Architecture

La arquitectura Transformer fue presentada en 2017 en el artículo *Attention Is All You Need*. Permite procesar posiciones de una secuencia en paralelo durante buena parte del entrenamiento, frente a la dependencia secuencial de arquitecturas recurrentes tradicionales. Esto facilita el uso de aceleradores como GPUs.

Attention permite ponderar las relaciones entre tokens según su relevancia contextual. No se limita a palabras próximas: una referencia distante puede ser muy importante.

Ejemplo: «El servidor que instalamos la semana pasada dejó de responder. Lo reiniciamos». El contexto ayuda a relacionar «Lo» con «servidor».

> [!NOTE] Ampliación técnica
> En self-attention, las representaciones de tokens interactúan entre sí. En modelos autoregresivos se utiliza normalmente una máscara causal para impedir que una posición acceda a tokens futuros durante la predicción. El entrenamiento puede paralelizarse, pero la generación autoregresiva conserva una dependencia secuencial.

### 3.2. Tokenization y embeddings

Un token es una unidad de representación del texto: puede ser una palabra, parte de una palabra, un signo o una secuencia de caracteres. El tokenizer convierte el texto en identificadores numéricos. Los embeddings representan esos identificadores mediante vectores que el modelo puede procesar.

El número de tokens depende del tokenizer, el idioma y el contenido. No hay una equivalencia universal entre palabras y tokens.

### 3.3. Context window

Es el límite de contexto que el modelo puede manejar en una petición, según su implementación. Puede incluir instrucciones, conversación, documentos recuperados y espacio para la respuesta. No equivale a memoria permanente ni a cuota TPM.

## 4. Inferencia generativa y prompts

### 4.1. Predicción del siguiente token

En un LLM autoregresivo, el modelo calcula una distribución de probabilidad para el siguiente token condicionado por el contexto. Una estrategia de decodificación selecciona un token y lo añade al contexto; el proceso se repite hasta alcanzar una condición de parada.

```mermaid
flowchart TD
    A[System y user prompts] --> B[Tokenization]
    B --> C[Transformer y pesos aprendidos]
    C --> D[Probabilidades del siguiente token]
    D --> E[Decoding: temperature y top-p]
    E --> F[Token seleccionado]
    F --> G{Fin de generación?}
    G -->|No| C
    G -->|Sí| H[Respuesta final]
```

Ejemplo conceptual: después de «El cielo es», el modelo podría asignar probabilidades de 0,65 a «azul», 0,20 a «gris», 0,10 a «oscuro» y 0,05 a otras opciones. Son valores inventados para ilustrar el mecanismo, no resultados medidos.

Los pesos son parámetros aprendidos; las probabilidades de salida se calculan a partir de esos pesos y del contexto. No son lo mismo.

### 4.2. System prompt y user prompt

| Elemento | Función |
|---|---|
| System prompt | Instrucciones generales sobre comportamiento, rol o restricciones |
| User prompt | Petición concreta del usuario |
| Contexto adicional | Datos, historial o resultados de herramientas disponibles para responder |

Un prompt específico suele mejorar la adecuación de la salida. Ejemplo: «Resume este incidente en cinco puntos, diferencia hechos de hipótesis y no inventes métricas» es más preciso que «Analiza esto».

Las instrucciones no constituyen una frontera de seguridad. Las autorizaciones y validaciones críticas deben implementarse fuera del modelo.

### 4.3. Hallucinations y variabilidad

Una alucinación es contenido generado incorrecto o no respaldado presentado como válido. La generación probabilística no garantiza veracidad. Sin herramientas externas, un LLM no consulta automáticamente una base de datos fiable para verificar cada afirmación.

Medidas de mitigación: proporcionar fuentes relevantes, utilizar RAG, delegar cálculos exactos a código, validar salidas estructuradas, contrastar resultados y aplicar revisión humana cuando corresponda.

> [!WARNING] Exam Tip
> Un LLM es probabilístico; puede producir salidas no deterministas. Reducir la temperatura no elimina alucinaciones ni garantiza resultados idénticos. Un chatbot puede consultar fuentes si incorpora herramientas, pero no todos los LLM lo hacen por defecto.

> [!NOTE] Alcance
> La predicción autoregresiva de tokens explica especialmente los LLM de texto. Otros modelos generativos pueden emplear mecanismos diferentes, como difusión para imágenes.

## 5. Selección de un modelo según sus capacidades

### 5.1. Definir primero el problema

Antes de buscar un modelo en Microsoft Foundry, identificar tarea, datos disponibles, modalidad de entrada/salida, precisión exigida, coste, latencia, seguridad y restricciones operativas. No elegir un LLM únicamente por su popularidad.

| Tipo de tarea | Entrada típica | Resultado | Ejemplo |
|---|---|---|---|
| Generative AI | Prompt y contexto | Contenido nuevo | Redactar un correo |
| Classification | Datos o imagen | Etiqueta predefinida | Spam / no spam |
| Regression | Variables numéricas u otras características | Valor numérico | Predecir consumo de CPU |
| Clustering | Datos sin etiquetas objetivo | Grupos por similitud | Segmentar clientes |
| Computer Vision | Imagen o vídeo | Etiquetas, objetos, texto u otras características | Localizar productos |
| NLP | Texto | Sentimiento, entidades, traducción, etc. | Analizar comentarios |
| Speech | Audio o texto | Texto o audio | Transcribir reuniones |

Classification y regression suelen ser supervised learning; clustering es unsupervised learning. Los identificadores de clusters no son necesariamente etiquetas semánticas: puede ser necesario interpretar los grupos posteriormente.

Una predicción de ventas futuras es un problema de forecasting que puede resolverse mediante regresión u otros modelos de series temporales. Regression no implica necesariamente predecir el futuro: su resultado es un valor numérico.

### 5.2. Diferencias dentro de Computer Vision y NLP

| Requisito | Capacidad |
|---|---|
| ¿Hay un árbol en esta foto? | Image classification (si se busca una etiqueta global) |
| ¿Dónde están los árboles? | Object detection |
| ¿Qué texto aparece en el cartel? | OCR |
| ¿Qué tono tiene esta opinión? | Sentiment analysis |
| ¿Qué empresas se mencionan? | Entity recognition |
| ¿Cómo se dice en otro idioma? | Translation |
| ¿Qué dice el interlocutor? | Speech-to-text |
| Leer un texto en voz alta | Text-to-speech |

La identificación facial y otras capacidades sensibles pueden estar restringidas; deben verificarse requisitos de acceso y uso responsable. Una puntuación de confianza de 96 % no implica por sí sola una probabilidad calibrada ni exactitud garantizada.

### 5.3. Pre-built vs. Custom Models

| Criterio | Pre-built | Custom |
|---|---|---|
| Puesta en marcha | Rápida | Requiere preparación y evaluación |
| Datos etiquetados propios | Normalmente no necesarios para empezar | Frecuentemente necesarios |
| Adaptación al dominio | General | Específica |
| Coste de desarrollo | Habitualmente menor | Mayor y variable |
| Mantenimiento | Menor carga operativa inicial | Evaluación y actualización propias |

Ejemplo del curso: una empresa de productos de consumo (CPG) necesita reconocer envases de su catálogo. Puede probar primero un modelo de visión existente, y entrenar o adaptar uno propio si no cumple la precisión requerida. El volumen de datos por sí solo no justifica entrenamiento personalizado.

### 5.4. Modalidades y multimodalidad

| Entrada | Salida | Capacidad |
|---|---|---|
| Texto | Texto | Chat, resumen, generación de código |
| Texto | Imagen | Text-to-image |
| Imagen | Texto | Descripción visual, OCR |
| Imagen + texto | Texto | Consulta sobre una imagen |
| Imagen + instrucciones | Imagen | Edición de imágenes |
| Audio | Texto | Speech-to-text |
| Texto | Audio | Text-to-speech |

> [!WARNING] Matiz del curso
> Existen modelos image-to-image. Encadenar imagen → texto → imagen es una alternativa cuando la capacidad directa no está disponible, pero puede perder detalles visuales y aumentar coste y latencia. Verificar las modalidades concretas en la model card.

### 5.5. Criterios de rendimiento y Responsible AI

Evaluar modelos con un conjunto de pruebas representativo, incluyendo casos difíciles. Considerar calidad, tasa de errores, latencia, throughput, coste, context window, idiomas, formato de salida, compatibilidad con herramientas y disponibilidad regional. El número de parámetros es solo un indicador parcial: hardware, arquitectura, cuantización, carga y longitud de salida influyen en la latencia.

Revisar fairness, reliability, safety, privacidad, explicabilidad y trazabilidad (véase [[Section 02 - AI-901 - Responsible AI]]). Una cita generada no es garantía de que la fuente exista o apoye la afirmación.

```mermaid
flowchart TD
    A[Definir tarea y requisitos] --> B[Determinar modalidades]
    B --> C[Filtrar modelos compatibles]
    C --> D[Revisar model cards y riesgos]
    D --> E[Evaluar calidad, coste y latencia]
    E --> F{Cumple requisitos?}
    F -->|Sí| G[Desplegar y monitorizar]
    F -->|No| H[Probar alternativa o adaptación]
    H --> C
```

## 6. Model Deployment

### 6.1. ¿Qué significa desplegar un modelo?

Hacer disponible un modelo entrenado para que una aplicación pueda utilizarlo mediante inferencia. En el flujo de Foundry mostrado por el instructor, se selecciona un modelo en el catálogo, se crea un deployment y se consume mediante un endpoint y un mecanismo de autenticación compatible.

| Concepto | Significado |
|---|---|
| Model | Modelo y sus pesos/versiones |
| Model catalog | Catálogo de modelos disponibles y sus capacidades |
| Model card | Documentación de capacidades, usos, limitaciones y otras características |
| Deployment | Configuración que habilita el consumo del modelo |
| Endpoint | Dirección de acceso a la API de inferencia |
| API key / token de identidad | Credencial para autenticar peticiones, según el servicio |

> [!INFO] Ampliación empresarial
> Cuando el endpoint lo permita, utilizar Microsoft Entra ID y managed identities evita distribuir claves estáticas. Aplicar RBAC, mínimo privilegio y gestión de secretos. No incluir credenciales en el código ni en Obsidian.

### 6.2. Opciones de despliegue

| Opción | Ventajas | Inconvenientes |
|---|---|---|
| Managed cloud service | Infraestructura y parte de la operación gestionadas por el proveedor | Menos control, cuotas y dependencia del proveedor |
| Self-managed en VM o contenedor | Control sobre runtime, red y configuración | Operación, escalado y seguridad propios |
| Local / edge | Posibilidad de baja latencia local o procesamiento sin conexión | Limitaciones de hardware y gestión distribuida |

Cloud y managed no son categorías excluyentes: una VM en Azure también es cloud, pero la aplicación puede estar autogestionada. No todos los modelos propietarios pueden desplegarse localmente. Revisar licencia y disponibilidad de pesos.

### 6.3. Real-time vs. Batch Inference

| Aspecto | Real-time | Batch |
|---|---|---|
| Respuesta | Interactiva o de baja latencia | Diferida |
| Carga | Solicitudes individuales o concurrentes | Conjuntos grandes de datos |
| Ejemplo | Asistente de soporte | Clasificar miles de tickets históricos |
| Prioridad | Latencia y disponibilidad | Throughput, coste y ventana de procesamiento |

### 6.4. Latency, scalability y quota

- Latency: tiempo que tarda una solicitud en obtener respuesta; distinguir tiempo hasta primer token y tiempo total.
- Throughput: volumen procesado por unidad de tiempo.
- Concurrency: número de solicitudes simultáneas.
- TPM (Tokens Per Minute): capacidad o límite de tokens por minuto según modelo y modalidad de despliegue.
- RPM (Requests Per Minute): límite de solicitudes por minuto.

La cuota no es el límite de salida de una respuesta. Los límites de Foundry dependen de suscripción, modelo y tipo de despliegue; algunos pools son regionales y otros compartidos. Consultar documentación actual antes de dimensionar.

Ejemplo simplificado: si se consumen 2.000 tokens por petición y se dispone de 60.000 TPM, el cálculo teórico es 30 peticiones/minuto; RPM, estimaciones del proveedor, concurrencia y otros límites pueden reducirlo. No es una garantía de capacidad real.

> [!NOTE] Ampliación técnica
> En producción, considerar control de concurrencia, rate limiting, reintentos limitados con backoff ante HTTP 429, colas, timeouts, presupuestos y monitorización. Un deployment administrado no elimina estos requisitos.

## 7. Configuration parameters

Los parámetros de inferencia afectan a la generación sin modificar los pesos entrenados. No confundirlos con hiperparámetros de entrenamiento ni configuración de capacidad del deployment.

### 7.1. Temperature

Controla la dispersión de la distribución utilizada para seleccionar tokens. Una temperatura baja concentra la probabilidad en opciones más probables; una alta puede producir mayor diversidad y, en ocasiones, incoherencia. El rango admitido depende del modelo y API.

| Temperature | Comportamiento habitual |
|---|---|
| Baja | Menor variación, útil para formatos y respuestas consistentes |
| Media | Equilibrio de diversidad y previsibilidad |
| Alta | Mayor diversidad, potencial pérdida de coherencia |

Los valores 0,15, 0,9, 1,3 y 1,8 se utilizan en la demostración del curso, no son recomendaciones universales. Algunos modelos no admiten temperature.

### 7.2. Top-p (Nucleus Sampling)

Limita el conjunto de candidatos a los tokens más probables cuya probabilidad acumulada alcanza el umbral p. Después se selecciona un token dentro de ese conjunto, renormalizando sus probabilidades.

Ejemplo didáctico:

| Token | Probabilidad | Acumulada |
|---|---:|---:|
| A | 0,50 | 0,50 |
| B | 0,25 | 0,75 |
| C | 0,15 | 0,90 |
| D | 0,10 | 1,00 |

Con top-p = 0,75, los candidatos serían A y B. Con top-p = 0,90, A, B y C. Con top-p = 1 se permite la distribución completa en este ejemplo idealizado. La distribución real depende del modelo y otros ajustes.

### 7.3. Max output tokens

Limita el presupuesto de generación. No obliga al modelo a utilizar todos los tokens ni garantiza que termine una frase o produzca un JSON completo. Según la API, el nombre puede ser `max_tokens`, `max_completion_tokens` o `max_output_tokens`; pueden existir diferencias respecto a tokens de razonamiento. Consultar la referencia concreta.

| Concepto | Qué limita |
|---|---|
| Max output tokens | Generación de una petición |
| Context window | Contexto manejable por el modelo |
| TPM | Capacidad de procesamiento o cuota por minuto |

### 7.4. Content filters y safety settings

Los guardrails y filtros de contenido ayudan a detectar o limitar entradas y salidas dañinas. No garantizan exactitud, ausencia de sesgo ni protección completa frente a ataques. Complementarlos con validación, permisos externos y evaluación de riesgos.

### 7.5. Monitoring and logging

Registrar latencia, consumo de tokens, coste, errores, throttling, versión de modelo, fallos de validación y métricas de calidad. Evitar almacenar prompts y respuestas sensibles sin una finalidad y controles adecuados.

> [!IMPORTANT] Exam Tip
> Temperature y top-p controlan aspectos de la diversidad de la generación; max output tokens limita la extensión/presupuesto. Content filters reducen riesgos de contenido. TPM/RPM regulan capacidad. No confundir estas cinco funciones.

## 8. Laboratorio: Microsoft Foundry Playground

### 8.1. Flujo mostrado en el curso

1. Acceder a un proyecto Foundry (el instructor utiliza East US).
2. Abrir la sección de descubrimiento de modelos y buscar GPT-4o.
3. Revisar su model card, capacidades, restricciones y versiones.
4. Seleccionar Deploy y revisar las opciones disponibles, incluida la cuota si procede.
5. Abrir el deployment existente en Playground.
6. Revisar parámetros de respuesta, opciones de conocimiento y guardrails disponibles.
7. Introducir el mismo prompt con distintas temperaturas y observar resultados.

Los nombres de menús, disponibilidad de GPT-4o y parámetros corresponden a la demostración, no a una comprobación de tu suscripción. Usar un modelo compatible disponible si el del curso no aparece. Desplegar y consumir modelos puede generar costes.

### 8.2. Experimento reproducible propuesto

Prompt del curso: `Write a short story about a robot who discovers something unexpected.`

| Temperature | Observación narrada por el instructor |
|---|---|
| 0,15 | Historia convencional, con un robot que encuentra una caja musical |
| 1,8 | Texto incoherente y mezcla de caracteres/idiomas |
| 1,3 | Texto más elaborado, pero con fragmentos incoherentes |
| 0,9 | Prueba iniciada; no se describe un resultado completo en la transcripción |

El experimento del instructor es anecdótico. No demuestra que temperature superior a 1 siempre falle ni que los valores bajos produzcan respuestas factuales.

Para repetirlo, mantener fijos modelo, versión, prompt, top-p y límite de salida. Abrir una conversación nueva en cada ejecución y repetir varias veces por valor. Registrar coherencia, diversidad, cumplimiento del prompt y tokens. Cambiar temperature y top-p por separado para atribuir efectos. No se ha ejecutado este laboratorio al preparar estos apuntes.

## 9. Aplicación empresarial (ampliación)

Ejemplo: agente AIOps que analiza alertas de CPU. Utilizar código para consultar métricas, calcular umbrales y validar parámetros; un LLM puede resumir evidencias o proponer hipótesis de diagnóstico. Seleccionar primero un modelo económico que supere las evaluaciones. No permitir que el LLM reinicie servidores sin autorización externa.

```mermaid
flowchart LR
    A[Alerta] --> B[Consulta determinista de métricas]
    B --> C[LLM: hipótesis y resumen]
    C --> D[Validación de salida]
    D --> E[Revisión humana]
```

## 10. Resumen para el examen

| Si la pregunta menciona... | Piensa en... |
|---|---|
| Crear contenido nuevo | Generative AI |
| Aprendizaje general a gran escala | Pretraining / foundation model |
| Relaciones contextuales entre tokens | Attention |
| Etiquetas conocidas | Classification |
| Valor numérico | Regression |
| Grupos sin etiquetas objetivo | Clustering |
| Leer texto de una imagen | OCR |
| Convertir audio en texto | Speech-to-text |
| Gestionar infraestructura propia | Self-managed deployment |
| Procesar un volumen grande sin respuesta inmediata | Batch inference |
| Ajustar diversidad de tokens | Temperature / top-p |
| Limitar longitud de respuesta | Max output tokens |
| Capacidad por minuto | TPM / RPM |
| Reducir contenido dañino | Content filters / guardrails |

## 11. Preguntas de repaso

Preguntas originales de práctica, no preguntas reales ni oficiales de Microsoft. Intenta responder antes de desplegar la solución.

### Pregunta 01

¿Qué diferencia principalmente a la IA generativa?

- A. Asigna exclusivamente etiquetas
- B. Genera contenido nuevo
- C. Solo realiza regresión
- D. No requiere entrenamiento

> [!success]- Solución
> **B. Genera contenido nuevo**. Genera contenido condicionado por la entrada.

### Pregunta 02

¿Qué técnica ajusta un modelo mediante ejemplos de instrucciones y respuestas correctas?

- A. Clustering
- B. SFT
- C. OCR
- D. Batch inference

> [!success]- Solución
> **B. SFT**. Supervised Fine-Tuning utiliza ejemplos supervisados.

### Pregunta 03

¿Qué mecanismo pondera relaciones contextuales entre tokens?

- A. TPM
- B. Attention
- C. Rate limiting
- D. RBAC

> [!success]- Solución
> **B. Attention**. Attention permite establecer relaciones dependientes del contexto.

### Pregunta 04

¿Qué representa un token?

- A. Siempre una palabra completa
- B. Un parámetro del modelo
- C. Una unidad procesada por el tokenizer
- D. Una petición HTTP

> [!success]- Solución
> **C. Una unidad procesada por el tokenizer**. Puede representar palabras, fragmentos o símbolos.

### Pregunta 05

¿Qué técnica predice el porcentaje futuro de CPU?

- A. Regression
- B. Classification
- C. OCR
- D. Clustering

> [!success]- Solución
> **A. Regression**. El resultado requerido es numérico.

### Pregunta 06

¿Qué técnica agrupa clientes sin etiquetas predefinidas?

- A. Regression
- B. Translation
- C. Clustering
- D. Text-to-speech

> [!success]- Solución
> **C. Clustering**. Busca grupos por similitud sin etiquetas objetivo.

### Pregunta 07

¿Qué capacidad localiza objetos dentro de una imagen?

- A. Sentiment analysis
- B. Object detection
- C. Text generation
- D. Regression

> [!success]- Solución
> **B. Object detection**. Identifica y localiza objetos.

### Pregunta 08

¿Qué capacidad transforma una reunión grabada en texto?

- A. Text-to-speech
- B. Image-to-image
- C. Speech-to-text
- D. Clustering

> [!success]- Solución
> **C. Speech-to-text**. Convierte audio en texto.

### Pregunta 09

Una empresa necesita reconocer envases propios y un modelo existente no alcanza la calidad exigida. ¿Qué evaluar?

- A. Custom model
- B. Aumentar siempre top-p
- C. Cambiar TPM por RPM
- D. Eliminar pruebas

> [!success]- Solución
> **A. Custom model**. Un modelo adaptado puede mejorar el rendimiento específico.

### Pregunta 10

¿Qué opción reduce la carga de mantenimiento de infraestructura?

- A. Managed service
- B. VM totalmente autogestionada
- C. Entrenar desde cero
- D. Despliegue local manual

> [!success]- Solución
> **A. Managed service**. El proveedor gestiona parte de la infraestructura y operación.

### Pregunta 11

¿Qué elegir para analizar un millón de documentos sin necesidad de respuesta inmediata?

- A. Real-time exclusivamente
- B. Batch inference
- C. Temperature cero
- D. OCR en todos los documentos sin evaluar formato

> [!success]- Solución
> **B. Batch inference**. Permite procesamiento diferido de grandes conjuntos.

### Pregunta 12

¿Qué significa TPM?

- A. Tokens por modelo
- B. Tokens por minuto
- C. Tamaño máximo del prompt
- D. Tiempo por modelo

> [!success]- Solución
> **B. Tokens por minuto**. Es una medida de capacidad o cuota temporal.

### Pregunta 13

¿Qué parámetro reduce habitualmente la diversidad de respuestas al disminuirlo?

- A. RPM
- B. Temperature
- C. RBAC
- D. Model version

> [!success]- Solución
> **B. Temperature**. Una temperatura menor favorece opciones más probables.

### Pregunta 14

¿Qué controla top-p?

- A. Probabilidad acumulada de candidatos al siguiente token
- B. Número de usuarios
- C. Número de capas
- D. Tamaño del dataset

> [!success]- Solución
> **A. Probabilidad acumulada de candidatos al siguiente token**. Define un conjunto de candidatos según masa de probabilidad.

### Pregunta 15

¿Qué parámetro limita el presupuesto de generación por petición?

- A. TPM
- B. Max output tokens
- C. Top-p
- D. Region

> [!success]- Solución
> **B. Max output tokens**. Limita la generación, no el volumen por minuto.

### Pregunta 16

¿Temperature = 0 garantiza que una respuesta sea verdadera?

- A. Sí, siempre
- B. Sí, con suficiente TPM
- C. No
- D. Solo en batch

> [!success]- Solución
> **C. No**. Menor diversidad no implica corrección factual.

### Pregunta 17

¿Qué control reduce el riesgo de contenido inapropiado?

- A. Content filters
- B. Aumentar el contexto sin límite
- C. Eliminar logging
- D. Aumentar RPM

> [!success]- Solución
> **A. Content filters**. Los filtros ayudan a reducir riesgos, sin garantizar seguridad absoluta.

### Pregunta 18

¿Dónde consultar capacidades, modalidades y limitaciones de un modelo?

- A. Model card
- B. Solo en el nombre comercial
- C. En la temperatura
- D. En el número de usuarios

> [!success]- Solución
> **A. Model card**. La model card documenta características y usos previstos.

### Pregunta 19

¿Qué técnica permite incorporar documentos actuales sin cambiar los pesos del modelo?

- A. Training from scratch
- B. RAG
- C. SFT
- D. Regression

> [!success]- Solución
> **B. RAG**. RAG recupera información y la incorpora al contexto.

### Pregunta 20

¿Qué debe hacerse después de desplegar un modelo?

- A. No revisarlo si funciona una vez
- B. Monitorizar rendimiento, calidad y errores
- C. Desactivar todos los controles
- D. Aumentar siempre temperature

> [!success]- Solución
> **B. Monitorizar rendimiento, calidad y errores**. La operación requiere evaluación y seguimiento continuos.

## 12. Correcciones y matices de las transcripciones

| Afirmación o simplificación del instructor | Interpretación técnica correcta |
|---|---|
| Transformer apareció a finales de los 2000 | El artículo original es de 2017. |
| Attention favorece necesariamente palabras próximas | Puede relacionar tokens distantes cuando son relevantes. |
| Ejemplos humanos equivalen a reinforcement learning | Pueden constituir SFT; RL requiere recompensa. |
| Los LLM son no probabilísticos | Son modelos probabilísticos con posibles salidas no deterministas. |
| Predicen palabras | Predicen tokens, que no siempre son palabras. |
| Probabilidades y pesos son equivalentes | Los pesos se aprenden; las probabilidades se calculan durante inferencia. |
| Regression equivale a forecasting | Regression predice valores numéricos; forecasting es una tarea temporal. |
| Clustering define etiquetas semánticas | Encuentra grupos; su interpretación puede ser externa. |
| No existe image-to-image | Sí existe; depende de las capacidades del modelo. |
| Más parámetros siempre implican mayor latencia | También influyen arquitectura, hardware, carga y optimización. |
| Temperature baja garantiza exactitud | No garantiza verdad ni determinismo absoluto. |
| Temperature superior a 1 rompe el modelo | Observación de una demostración, no regla universal. |
| Despliegue requiere siempre API keys | Algunos endpoints admiten autenticación basada en identidad. |

## 13. Glosario y notas relacionadas

| Término | Definición breve |
|---|---|
| LLM | Large Language Model |
| Foundation model | Modelo base adaptable a múltiples tareas |
| Weights | Parámetros aprendidos del modelo |
| Inference | Ejecución de un modelo entrenado |
| Tokenizer | Conversión entre texto y tokens |
| Sampling | Selección de tokens de una distribución |
| Model card | Documento descriptivo del modelo |
| Endpoint | Interfaz de acceso al servicio |
| Guardrails | Controles que limitan riesgos del sistema |
| Throughput | Cantidad procesada por unidad de tiempo |

- [[Section 01 - AI-901 - Azure AI Fundamentals]]
- [[Section 02 - AI-901 - Responsible AI]]

## 14. Referencias y cobertura

Fuentes primarias: transcripción adjunta `Texto pegado.txt` (funcionamiento de modelos generativos) y transcripción incluida en el mensaje (selección, deployment, configuración y Playground).

Referencias oficiales contrastadas el 13/12/2026:

- [Guía de estudio AI-901](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-901) — confirma los tres objetivos de la sección.
- [Deploy Microsoft Foundry Models](https://learn.microsoft.com/azure/foundry/foundry-models/how-to/deploy-foundry-models) — proceso de despliegue y asignación de capacidad.
- [Microsoft Foundry Models quotas and limits](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/quotas-limits) — límites según modelo y tipo de deployment.
- [Manage Azure OpenAI quota](https://learn.microsoft.com/azure/foundry/openai/how-to/quota) — diferencias entre cuota TPM y límites de contexto.
- [Attention Is All You Need](https://arxiv.org/abs/1706.03762) — referencia académica original, incluida para profundizar.

| Objetivo | Apartados |
|---|---|
| Describe how generative AI models work | 2–4 |
| Identify an appropriate AI model, based on capabilities | 5 |
| Identify appropriate model deployment options and configuration parameters | 6–8 |

Las ampliaciones de arquitectura y los ejemplos numéricos son material didáctico adicional; no constituyen una lista oficial de preguntas. No se han ejecutado despliegues ni pruebas contra Azure.
