---
title: "Section 4 - AI-901 - Identify AI workloads"
certification: AI-901
section: 4
category: AI concepts and capabilities
status: documented
language: es
tags: [azure, ai, ai-901, ai-workloads]
---

# Section 4 — AI-901 — Identify AI workloads

## 1. Objetivos de aprendizaje

Esta sección estudia cómo identificar la carga de trabajo de IA adecuada para un problema empresarial. Complementa [[03_AI-901_AI_Model_Components_and_Configurations]] y aplica los principios de [[02_AI-901_Responsible_AI]].

La guía oficial del AI-901 incluye cinco objetivos dentro de este bloque:

- Identificar escenarios de IA generativa, agentes, análisis de texto, voz, visión y extracción de información.
- Distinguir extracción de palabras clave, entidades, sentimiento y resumen.
- Reconocer capacidades de reconocimiento y síntesis de voz.
- Distinguir análisis visual y generación de imágenes.
- Identificar técnicas de extracción de información de texto, imágenes, audio y vídeo.

> [!NOTE] Fuentes y alcance
> La base de los apartados 2 a 6 es la transcripción facilitada del curso de Scott Duffy en Udemy. El apartado 7 amplía el último objetivo con Microsoft Learn, porque la transcripción no contiene una lección específica completa sobre él. Se ha eliminado la repetición de la lección de visión. Las precisiones técnicas y los ejemplos empresariales son elaboración adicional, no citas del instructor.

## 2. Identify scenarios for common AI workloads

Una **AI workload** es una carga de trabajo o tarea que se resuelve mediante capacidades de IA. No equivale necesariamente a un modelo ni a un servicio: una misma carga de trabajo puede combinar varios modelos, APIs y código convencional.

### 2.1. Tipos de cargas de trabajo

| Workload | Entrada habitual | Resultado | Ejemplo |
|---|---|---|---|
| Generative AI | Prompt, contexto, imagen | Contenido nuevo | Redactar descripciones de productos |
| Agentic AI | Objetivo, contexto y herramientas | Acciones y resultados de varios pasos | Coordinar una reunión |
| Text Analysis | Texto existente | Entidades, sentimiento, frases clave, resumen | Analizar incidencias |
| Speech | Audio o texto | Transcripción o audio sintetizado | Subtitular una reunión |
| Computer Vision | Imagen o vídeo | Etiquetas, objetos, coordenadas, texto | Detectar defectos en productos |
| Information Extraction | Documentos, texto, audio, vídeo | Campos estructurados | Extraer importe y fecha de una factura |

### 2.2. Generative AI

La IA generativa produce contenido nuevo a partir de instrucciones o información de entrada. Puede generar texto, código, imágenes, audio y vídeo según las modalidades soportadas por el modelo.

**Ejemplo del curso:** generar una descripción de 200 palabras para cada producto de un catálogo. Se proporcionan nombre, características y restricciones de estilo; el modelo redacta una descripción.

En producción conviene validar longitud, idioma y datos del producto mediante código. Un LLM puede inventar características no incluidas en la entrada.

### 2.3. Agentic AI

La IA agéntica permite que un sistema utilice modelos y herramientas para avanzar hacia un objetivo, tomando decisiones sobre los pasos siguientes dentro de límites definidos. Puede consultar APIs, mantener estado, evaluar resultados y adaptar la ejecución.

Ejemplo del curso: un asistente organiza una reunión entre cuatro personas. Consulta calendarios, busca disponibilidad, propone una hora, prepara invitaciones, comprueba respuestas y puede gestionar una reprogramación.

```mermaid
flowchart TD
    A[Objetivo del usuario] --> B[Agente]
    B --> C[Consultar calendarios]
    C --> D[Buscar disponibilidad común]
    D --> E[Preparar propuesta]
    E --> F{Aprobación si procede}
    F -->|Sí| G[Enviar invitaciones]
    F -->|No| H[Revisar propuesta]
    H --> D
    G --> I[Consultar respuestas]
    I --> J{Reprogramar?}
    J -->|Sí| D
    J -->|No| K[Confirmar resultado]
```

> [!IMPORTANT] Agentic AI vs. workflow
> Una automatización de múltiples pasos no es necesariamente un agente. Si las reglas son conocidas y fijas, un workflow determinista puede ser suficiente. El agente aporta valor cuando debe elegir herramientas o adaptar el plan ante resultados variables.

**Ampliación arquitectónica:** calcular los huecos comunes es una operación determinista; no necesita un LLM. El modelo puede interpretar peticiones ambiguas o redactar mensajes. Las autorizaciones, permisos de calendario, límites de ejecución y aprobación de acciones externas deben aplicarse fuera del modelo.

### 2.4. Text analysis y Generative AI

El análisis de texto extrae significado de contenido existente. Un modelo generativo también puede realizar esta tarea. Por ello, NLP y Generative AI no son categorías mutuamente excluyentes: NLP es una disciplina, mientras que la generación es un tipo de capacidad.

| Necesidad | Primera opción a evaluar |
|---|---|
| Clasificar miles de reseñas por sentimiento | Text Analysis especializado |
| Redactar respuestas personalizadas a reseñas | Generative AI |
| Extraer personas y organizaciones | Named Entity Recognition |
| Resumir un documento | NLP o Generative AI, según requisitos |
| Ejecutar acciones adaptativas en varias APIs | Agentic AI |

La elección depende de precisión, formato de salida, coste, latencia, volumen y seguridad. Un servicio especializado puede resultar más simple y económico, pero no es una regla universal: debe medirse con datos representativos.

### 2.5. Selección de una carga de trabajo

```mermaid
flowchart TD
    A[Definir tarea] --> B{Resultado esperado}
    B -->|Crear contenido| C[Generative AI]
    B -->|Analizar texto| D[Text Analysis]
    B -->|Procesar voz| E[Speech]
    B -->|Analizar imágenes| F[Computer Vision]
    B -->|Extraer campos| G[Information Extraction]
    B -->|Decidir y actuar con herramientas| H[Agentic AI]
    C --> I[Evaluar calidad coste latencia y riesgo]
    D --> I
    E --> I
    F --> I
    G --> I
    H --> I
```

Una solución puede integrar varias ramas. Ejemplo: Speech transcribe una reunión, un modelo resume los acuerdos y una aplicación convencional envía el correo. No es obligatorio utilizar un agente para esta secuencia.

## 3. Describe common text analysis techniques

### 3.1. Natural Language Processing (NLP)

NLP es el conjunto de técnicas que permite procesar lenguaje humano. El texto no estructurado, como correos, reseñas, informes y transcripciones, no suele disponer de campos explícitos que faciliten su análisis.

JSON y XML proporcionan estructura sintáctica, aunque sus campos también pueden contener texto libre. No todo documento digital es información estructurada desde la perspectiva del negocio.

### 3.2. Keyword / Key Phrase Extraction

Identifica términos y expresiones relevantes de un texto, sin tener que definir previamente todas las palabras que se buscan.

Entrada: «El portátil Contoso tiene una excelente autonomía de batería y un rendimiento rápido».

Salida ilustrativa: `portátil Contoso`, `autonomía de batería`, `rendimiento rápido`.

No se limita a eliminar conectores ni descarta necesariamente adjetivos. El objetivo es recuperar expresiones informativas.

Casos: indexar documentos, identificar temas frecuentes en tickets, generar etiquetas para búsquedas.

### 3.3. Named Entity Recognition (NER)

Identifica menciones a entidades y les asigna categorías semánticas. Por ejemplo, a partir de «Ana visitó Madrid el 12 de marzo para reunirse con Contoso»:

| Entidad | Categoría ilustrativa |
|---|---|
| Ana | Person |
| Madrid | Location |
| 12 de marzo | DateTime |
| Contoso | Organization |

Las categorías concretas dependen del servicio y la versión. NER identifica menciones; no necesariamente resuelve de forma inequívoca la identidad real de cada entidad. Entity linking y reconocimiento de entidades son capacidades relacionadas pero distintas.

### 3.4. Sentiment Analysis

Determina el tono valorativo de un texto: positivo, negativo o neutral. Algunos servicios también devuelven un resultado mixto a nivel de documento y puntuaciones de confianza.

| Texto | Sentimiento esperado, a modo de ejemplo |
|---|---|
| La batería dura mucho y funciona muy bien | Positive |
| La aplicación falla constantemente | Negative |
| El equipo llegó el martes | Neutral |
| La pantalla es excelente, pero la batería dura poco | Mixed |

Las puntuaciones de confianza no equivalen a porcentajes exactos de emociones humanas. Ironía, negaciones, contexto cultural y lenguaje técnico pueden producir errores.

**Opinion mining** (ampliación): identifica opiniones asociadas a aspectos concretos de un producto o servicio, como pantalla positiva y batería negativa.

### 3.5. Summarization

Reduce un texto extenso conservando sus ideas principales.

- **Extractive summarization:** selecciona fragmentos del texto original.
- **Abstractive summarization:** genera una síntesis reformulada.

Esta distinción es una ampliación conceptual útil. Un resumen abstractivo puede omitir información o introducir errores; debe comprobarse cuando tenga impacto empresarial.

### 3.6. Comparación para el examen

| Pregunta | Técnica |
|---|---|
| ¿De qué temas habla? | Key phrase extraction |
| ¿Qué personas, lugares o fechas menciona? | NER |
| ¿La opinión es positiva o negativa? | Sentiment analysis |
| ¿Cuáles son las ideas principales en menos palabras? | Summarization |

> [!TIP] Exam Tip
> Si el enunciado pide nombres de organizaciones, elige entity recognition, no keyword extraction. Si pide valorar una opinión, elige sentiment analysis. El servicio especializado de referencia es Azure Language en Foundry Tools.

La transcripción indica que el examen también requiere conocer operaciones programáticas. En esta nota no se inventan firmas de SDK: las llamadas concretas se estudiarán en la parte de implementación, verificando el paquete y su versión.

## 4. Speech recognition and speech synthesis

### 4.1. Speech-to-Text (STT)

Convierte audio hablado en texto escrito. También se conoce como reconocimiento automático del habla (ASR) o transcripción.

Capacidades habituales, sujetas al modelo y servicio:

- Transcripción en tiempo real o procesamiento de grabaciones.
- Reconocimiento de distintos idiomas y variantes lingüísticas.
- Timestamps y otras opciones de formato según API.
- Separación de intervenciones de distintos hablantes (speaker diarization).

Ejemplos: subtítulos, transcripción de llamadas, asistentes de voz y dictado de informes.

### 4.2. Speaker diarization vs. speaker recognition

| Concepto | Pregunta que responde |
|---|---|
| Speech recognition | ¿Qué se ha dicho? |
| Speaker diarization | ¿Qué intervenciones corresponden a cada hablante? |
| Speaker recognition | ¿Quién habla o coincide con una identidad registrada? |

La diarización asigna etiquetas como Speaker 1 y Speaker 2, sin identificar necesariamente a las personas por su nombre. La identificación biométrica es distinta y está sujeta a restricciones técnicas, de acceso y privacidad.

### 4.3. Text-to-Speech (TTS)

Convierte texto en audio hablado mediante síntesis de voz. Las voces neuronales utilizan deep learning para producir una pronunciación y prosodia naturales.

Según la voz y la API se pueden configurar idioma, velocidad, tono, pausas, estilos o énfasis. SSML (Speech Synthesis Markup Language) es una forma de expresar algunas de estas instrucciones.

Ejemplos: lectura accesible, navegación GPS, asistentes conversacionales y avisos automatizados.

La generación de una voz personalizada requiere gestionar consentimiento, derechos de uso y requisitos del proveedor. No debe asumirse que cualquier voz admite todos los estilos ni que cualquier usuario puede crear una voz personalizada.

### 4.4. Speech translation

Traduce el contenido hablado a otro idioma, pudiendo entregar texto traducido o audio sintetizado según la solución.

> [!WARNING] Common mistake
> Transcribir japonés a texto japonés es STT. Convertir japonés hablado a texto español implica además traducción. Leer el texto español en voz alta es TTS.

```mermaid
flowchart LR
    A[Audio original] --> B[Speech-to-Text]
    B --> C[Texto]
    C --> D[Traducción opcional]
    D --> E[Texto traducido]
    E --> F[Text-to-Speech]
    F --> G[Audio sintetizado]
```

Este diagrama es conceptual; una API integrada puede combinar etapas. El servicio de referencia es Azure Speech en Foundry Tools.

## 5. Computer Vision

Computer Vision permite analizar imágenes y vídeo existentes para obtener información sobre su contenido. No tiene como objetivo principal crear una imagen nueva.

### 5.1. Image classification, tagging y object detection

| Técnica | Salida | Ejemplo |
|---|---|---|
| Image classification | Categoría de una imagen | Producto defectuoso o correcto |
| Image tagging | Varias etiquetas descriptivas | árbol, exterior, cielo |
| Object detection | Clases y ubicaciones de objetos | Tres cajas con sus bounding boxes |
| Image captioning | Descripción textual | Una persona junto a una bicicleta |
| OCR | Texto reconocido | Texto de una fotografía de un cartel |

La clasificación puede admitir varias etiquetas según el modelo. Object detection añade localización espacial, habitualmente mediante rectángulos delimitadores (bounding boxes).

**Ampliación:** segmentation asigna categorías a píxeles o regiones; no es equivalente a detectar objetos con rectángulos.

### 5.2. Optical Character Recognition (OCR)

Extrae caracteres y palabras de imágenes o documentos escaneados. Puede devolver posiciones y confianza según la API.

Ejemplo: una foto de una factura contiene el texto «Total: 125,00 EUR». OCR permite recuperar ese texto, pero por sí solo no garantiza que el sistema reconozca correctamente el campo total ni su relación con otros importes.

### 5.3. Facial analysis

- Face detection: localiza rostros en una imagen.
- Face verification: compara si dos rostros corresponden a la misma persona (1:1).
- Face identification: busca una identidad entre referencias registradas (1:N).
- Liveness detection: ayuda a comprobar que existe una persona presente y no una representación fraudulenta.

> [!CAUTION] Responsible AI
> La disponibilidad de reconocimiento facial, atributos y análisis biométrico depende de la API, el acceso autorizado y las restricciones del proveedor. No se debe inferir el estado emocional de una persona a partir de una expresión facial como si fuera un hecho. Consultar [[02_AI-901_Responsible_AI]].

### 5.4. Video y spatial analysis

El vídeo incorpora una dimensión temporal. Además de analizar fotogramas, se pueden detectar eventos, movimientos o cruces de zonas con herramientas apropiadas. Por ejemplo, contar objetos que atraviesan una línea virtual.

No todas las capacidades históricas de Azure Vision siguen necesariamente disponibles en todas las regiones o versiones. La transcripción las presenta como ejemplos conceptuales; esta nota no certifica el estado comercial de Spatial Analysis ni de las APIs faciales concretas.

Servicios relacionados: Azure Vision, Azure Face y herramientas especializadas de análisis de contenido audiovisual.

## 6. Image-generation models

Los modelos de generación de imágenes crean o modifican contenido visual mediante instrucciones, a diferencia de las técnicas centradas en analizar imágenes existentes.

| Capacidad | Entrada | Salida |
|---|---|---|
| Text-to-image | Prompt textual | Imagen nueva |
| Image-to-image | Imagen y, normalmente, instrucciones | Imagen transformada |
| Image editing | Imagen, instrucciones y máscara opcional | Imagen modificada |
| Inpainting | Imagen y región a modificar | Región reconstruida |
| Outpainting | Imagen y contexto de extensión | Imagen ampliada |

Inpainting y outpainting son ampliaciones técnicas; su soporte depende del modelo.

El curso menciona las familias GPT Image y MAI-Image como ejemplos de modelos de generación. No se presupone que todas sus versiones admitan los mismos tamaños, relaciones de aspecto, edición o parámetros. Debe consultarse la model card del despliegue. Ver [[03_AI-901_AI_Model_Components_and_Configurations]].

> [!IMPORTANT] Exam Tip
> Detectar una bicicleta en una fotografía es Computer Vision. Crear una fotografía de una bicicleta mediante un prompt es Generative AI. Cambiar el fondo de una imagen existente es edición generativa.

## 7. Information Extraction — ampliación basada en Microsoft Learn

La guía oficial incluye la extracción de información desde texto, imágenes, audio y vídeo. El curso proporcionado menciona facturas y formularios, pero no desarrolla por separado todo este objetivo. Esta sección completa esa laguna conceptual.

### 7.1. De contenido no estructurado a datos estructurados

Information Extraction transforma contenido en campos utilizables por sistemas de negocio. Por ejemplo, de una factura escaneada se extraen proveedor, número de factura, fecha, moneda, impuestos, total y líneas de detalle.

Ejemplo de salida ilustrativa, no respuesta literal de una API:

```json
{
  "invoice_number": "INV-2026-001",
  "supplier": "Contoso",
  "currency": "EUR",
  "subtotal": 100.00,
  "tax": 21.00,
  "total": 121.00
}
```

### 7.2. Técnicas según modalidad

| Modalidad | Técnicas posibles | Ejemplo de resultado |
|---|---|---|
| Texto | NER, extracción según esquema, clasificación | Cliente, fecha y motivo de una solicitud |
| Imagen/documento | OCR, análisis de layout, campos y tablas | Datos de factura |
| Audio | Transcripción, diarización y extracción semántica | Acuerdos y responsables de una reunión |
| Vídeo | Análisis visual, OCR de fotogramas, transcripción y eventos | Segmentos, temas y tiempos |

### 7.3. Azure Document Intelligence vs. Azure Content Understanding

| Servicio | Enfoque |
|---|---|
| Azure Document Intelligence | Extraer texto, estructura y campos de documentos, incluidos formularios y facturas |
| Azure Content Understanding | Convertir contenido multimodal en información estructurada según un esquema de análisis |
| Azure Vision OCR | Reconocer texto visible en imágenes |
| Azure Speech | Transcribir audio o sintetizar voz |

La elección depende del formato, del esquema de salida y de la necesidad de analizar distintas modalidades. Microsoft Foundry integra herramientas especializadas; no es preciso utilizar un LLM generalista para cada operación.

### 7.4. Pipeline empresarial de facturas

```mermaid
flowchart TD
    A[Factura PDF o imagen] --> B[Extracción de texto y campos]
    B --> C[Normalizar JSON]
    C --> D[Validar esquema importes y duplicados]
    D --> E{Datos válidos?}
    E -->|No| F[Revisión humana]
    F --> D
    E -->|Sí| G[Integración autorizada con ERP]
    G --> H[Auditoría]
```

OCR y extracción pueden realizarse dentro de un mismo servicio. La validación contable y el control de duplicados deben implementarse con código y reglas de negocio. Un resultado sintácticamente válido no garantiza que sea correcto.

## 8. Arquitectura empresarial y criterios de selección

### 8.1. Servicios y composición

Microsoft Foundry ofrece modelos y herramientas de IA especializados. La documentación oficial consultada identifica Foundry Tools como la familia anteriormente conocida como Azure AI services y Cognitive Services.

| Necesidad | Capacidad o servicio a evaluar |
|---|---|
| Generar texto o código | Modelo generativo del catálogo de Foundry |
| Agentes con herramientas | Foundry Agent Service o una implementación propia |
| Entidades y sentimiento | Azure Language |
| Transcripción y síntesis | Azure Speech |
| Análisis visual | Azure Vision |
| Reconocimiento facial autorizado | Azure Face |
| Facturas y formularios | Azure Document Intelligence |
| Extracción multimodal | Azure Content Understanding |

### 8.2. Ejemplo AIOps: análisis de incidencias

Una plataforma recibe tickets de monitorización, transcripciones de reuniones de incidentes y capturas de errores.

- OCR recupera el mensaje de error de una captura.
- Speech transcribe una grabación.
- NLP extrae nombres de sistemas y temas del ticket.
- Un LLM propone un resumen y posibles líneas de diagnóstico.
- Código convencional consulta métricas, valida permisos y comprueba umbrales.
- Un operador aprueba cualquier acción crítica de remediación.

No es obligatorio crear un sistema multiagente. Primero debe evaluarse si basta un workflow con una llamada al modelo y herramientas deterministas.

### 8.3. Requisitos no funcionales

| Requisito | Consideración |
|---|---|
| Calidad | Evaluar con ejemplos reales por idioma, documento y escenario |
| Coste | Medir coste por documento, minuto de audio o tarea completa |
| Latencia | Real-time frente a batch; medir percentiles |
| Privacidad | Minimización, autorización, retención y clasificación de datos |
| Seguridad | Identidad, mínimo privilegio y validación de entradas/salidas |
| Resiliencia | Timeouts, reintentos limitados, colas, idempotencia |
| Observabilidad | Correlation ID, errores, latencia, modelo y versión |
| Portabilidad | Separar lógica de negocio de SDK y proveedor |

Las opciones de red privada, autenticación, contenedores y residencia de datos dependen del servicio y despliegue. No asumir que todos los modelos pueden ejecutarse en local.

## 9. Resumen para el examen

| Si el enunciado pide... | Piensa en... |
|---|---|
| Crear contenido nuevo | Generative AI |
| Elegir herramientas y adaptar pasos | Agentic AI |
| Obtener palabras o frases relevantes | Key phrase extraction |
| Obtener personas, empresas y fechas | NER |
| Detectar opiniones | Sentiment analysis |
| Reducir texto conservando ideas | Summarization |
| Convertir voz a texto | STT |
| Convertir texto a voz | TTS |
| Separar hablantes sin conocer sus identidades | Diarization |
| Clasificar imagen completa | Image classification |
| Localizar objetos | Object detection |
| Leer texto en imagen | OCR |
| Crear o modificar una imagen | Image generation |
| Obtener campos de una factura | Document Intelligence / Information Extraction |
| Extraer campos de audio y vídeo | Content Understanding |

> [!TIP] Estrategia
> Identifica primero el tipo de entrada, luego el resultado solicitado y por último las restricciones. No elijas un LLM únicamente porque pueda resolver muchas tareas. En preguntas ambiguas, usa los requisitos específicos del escenario.

## 10. Preguntas de repaso tipo AI-901

Preguntas originales de práctica, no preguntas reales ni filtradas del examen. Las respuestas están ocultas mediante callouts plegados de Obsidian.

### Pregunta 01

Una tienda necesita redactar descripciones nuevas para 500 productos. ¿Qué workload corresponde?

- A. Text-to-Speech
- B. Generative AI
- C. OCR
- D. Object detection

> [!success]- Solución
> **B. Generative AI**. Se solicita crear texto nuevo, no analizar ni reconocer contenido.

### Pregunta 02

Un sistema elige herramientas y modifica su plan según la disponibilidad de calendarios. ¿Qué capacidad describe mejor?

- A. Agentic AI
- B. OCR
- C. Sentiment analysis
- D. Image classification

> [!success]- Solución
> **A. Agentic AI**. El sistema adapta acciones orientadas a un objetivo.

### Pregunta 03

Una secuencia fija transcribe una reunión y envía el resultado. ¿Necesita obligatoriamente un agente?

- A. Sí, siempre
- B. Sí, porque hay audio
- C. No, puede ser un workflow determinista
- D. Sí, porque utiliza dos APIs

> [!success]- Solución
> **C. No, puede ser un workflow determinista**. La composición de servicios no exige decisiones autónomas.

### Pregunta 04

¿Qué técnica obtiene los temas relevantes de una reseña?

- A. NER
- B. TTS
- C. Object detection
- D. Key phrase extraction

> [!success]- Solución
> **D. Key phrase extraction**. Extrae expresiones relevantes del texto.

### Pregunta 05

¿Qué técnica identifica Madrid como Location y Contoso como Organization?

- A. Sentiment analysis
- B. NER
- C. OCR
- D. Speech synthesis

> [!success]- Solución
> **B. NER**. NER detecta menciones y categorías semánticas.

### Pregunta 06

¿Qué técnica determina si una reseña es negativa?

- A. Sentiment analysis
- B. Key phrase extraction
- C. Image generation
- D. Diarization

> [!success]- Solución
> **A. Sentiment analysis**. El objetivo es detectar la valoración del texto.

### Pregunta 07

¿Qué técnica produce una versión breve de un informe largo?

- A. Object detection
- B. Speaker recognition
- C. Summarization
- D. OCR

> [!success]- Solución
> **C. Summarization**. El resumen conserva las ideas principales.

### Pregunta 08

¿Qué técnica selecciona fragmentos existentes para elaborar un resumen?

- A. Abstractive summarization
- B. Text-to-Speech
- C. NER
- D. Extractive summarization

> [!success]- Solución
> **D. Extractive summarization**. La síntesis extractiva selecciona contenido original.

### Pregunta 09

¿Qué capacidad convierte una grabación de voz en texto?

- A. STT
- B. TTS
- C. Image tagging
- D. NER

> [!success]- Solución
> **A. STT**. Speech-to-Text transcribe audio.

### Pregunta 10

¿Qué capacidad genera un mensaje hablado a partir de texto?

- A. OCR
- B. TTS
- C. STT
- D. Object detection

> [!success]- Solución
> **B. TTS**. Text-to-Speech sintetiza voz.

### Pregunta 11

¿Qué técnica separa intervenciones como Speaker 1 y Speaker 2?

- A. Face identification
- B. Speech synthesis
- C. Speaker diarization
- D. Image captioning

> [!success]- Solución
> **C. Speaker diarization**. La diarización distingue intervenciones sin requerir identidades conocidas.

### Pregunta 12

Una aplicación convierte voz japonesa a texto español. ¿Qué necesita?

- A. Solo OCR
- B. Solo TTS
- C. Solo reconocimiento facial
- D. Reconocimiento y traducción de voz

> [!success]- Solución
> **D. Reconocimiento y traducción de voz**. Cambiar de idioma requiere traducción además del reconocimiento.

### Pregunta 13

¿Qué técnica permite ubicar tres vehículos mediante bounding boxes?

- A. Object detection
- B. Image classification
- C. Sentiment analysis
- D. Text summarization

> [!success]- Solución
> **A. Object detection**. La detección añade localización de cada objeto.

### Pregunta 14

¿Qué técnica asigna la categoría defectuoso a una imagen completa?

- A. OCR
- B. Image classification
- C. Speaker diarization
- D. TTS

> [!success]- Solución
> **B. Image classification**. La clasificación asigna una clase a la entrada.

### Pregunta 15

¿Qué técnica recupera texto visible en una fotografía?

- A. Image generation
- B. Sentiment analysis
- C. OCR
- D. Face verification

> [!success]- Solución
> **C. OCR**. OCR reconoce caracteres en imágenes.

### Pregunta 16

¿Qué técnica compara dos rostros para verificar una identidad?

- A. Face detection
- B. Image tagging
- C. Speech recognition
- D. Face verification

> [!success]- Solución
> **D. Face verification**. La verificación compara referencias 1:1.

### Pregunta 17

¿Qué capacidad modifica el fondo de una fotografía mediante un prompt?

- A. Image editing generativo
- B. NER
- C. STT
- D. OCR

> [!success]- Solución
> **A. Image editing generativo**. El objetivo es modificar contenido visual.

### Pregunta 18

¿Qué servicio conviene evaluar primero para extraer campos de facturas?

- A. Azure Speech
- B. Azure Document Intelligence
- C. Azure Face
- D. TTS

> [!success]- Solución
> **B. Azure Document Intelligence**. Document Intelligence está orientado al análisis documental.

### Pregunta 19

¿Qué herramienta está orientada a extraer campos definidos por un esquema desde contenido multimodal?

- A. Azure Face
- B. Solo OCR
- C. Azure Content Understanding
- D. Solo TTS

> [!success]- Solución
> **C. Azure Content Understanding**. Content Understanding aborda extracción de información de diversas modalidades.

### Pregunta 20

Tras extraer el total de una factura, ¿qué debe hacerse antes de contabilizarla?

- A. Confiar siempre en la confianza del modelo
- B. Aumentar temperature
- C. Eliminar los logs
- D. Validar esquema, importes y reglas de negocio

> [!success]- Solución
> **D. Validar esquema, importes y reglas de negocio**. La extracción no garantiza corrección contable; deben existir controles externos.

## 11. Correcciones y matices de la transcripción

| Afirmación o simplificación del curso | Precisión técnica |
|---|---|
| Agentic AI equivale a automatización de varios pasos | Un workflow fijo no requiere necesariamente un agente. |
| Redactar texto no es NLP | La generación de lenguaje natural pertenece también al ámbito de NLP. |
| Generative AI es más cara | Depende de modelos, servicios, volumen y configuración. |
| Keyword extraction elimina adjetivos | Puede conservar expresiones relevantes que los incluyan. |
| Sentiment scores son porcentajes de sentimiento | Son puntuaciones del modelo, no una medición directa de emociones. |
| Identificar Speaker A y B equivale a reconocer identidades | Diarization distingue hablantes; no identifica necesariamente personas. |
| Traducción de voz es solo STT y TTS | Incluye una capacidad de traducción. |
| Se admiten cientos de idiomas y acentos | La cobertura varía por característica, API y modelo; no se confirma una cifra general. |
| OCR extrae automáticamente datos de facturas | OCR reconoce texto; interpretar campos y tablas requiere capacidades adicionales. |
| Todas las capacidades faciales o espaciales descritas están disponibles | No se ha verificado su ciclo de vida individual; existen restricciones según servicio y versión. |
| Un modelo de imagen admite cualquier tamaño o edición | Consultar la model card y parámetros soportados. |

Se han omitido anécdotas generacionales y afirmaciones no necesarias sobre datasets privados de modelos. No se ha ejecutado ningún laboratorio ni se han comprobado firmas de SDK en esta sección.

## 12. Glosario y enlaces internos

| Término | Significado |
|---|---|
| Workload | Carga de trabajo orientada a una necesidad |
| Agentic AI | Sistema que utiliza modelos y herramientas para decidir acciones hacia un objetivo |
| NLP | Natural Language Processing |
| NER | Named Entity Recognition |
| STT / ASR | Speech-to-Text / Automatic Speech Recognition |
| TTS | Text-to-Speech |
| SSML | Speech Synthesis Markup Language |
| Diarization | Separación de intervenciones de hablantes |
| OCR | Optical Character Recognition |
| Bounding box | Rectángulo delimitador de un objeto |
| Information Extraction | Extracción de información relevante, normalmente estructurada |
| Layout | Estructura espacial de un documento |
| Schema | Definición de los campos y tipos esperados |

Notas relacionadas:

- [[01 - AI-901 Azure AI Fundamentals]]
- [[02_AI-901_Responsible_AI]]
- [[03_AI-901_AI_Model_Components_and_Configurations]]

Los enlaces presuponen la nomenclatura utilizada en las entregas anteriores; ajustar si los archivos se han renombrado en el vault.

## 13. Cobertura de la transcripción y referencias

| Bloque | Procedencia | Apartado |
|---|---|---|
| Common AI workloads | Udemy | 2 |
| Text analysis | Udemy | 3 |
| Speech recognition and synthesis | Udemy | 4 |
| Computer vision and image generation | Udemy, bloque duplicado consolidado | 5–6 |
| Information extraction | Mención en Udemy y ampliación Microsoft Learn | 7 |
| Arquitectura, resumen y preguntas | Elaboración didáctica adicional | 8–12 |

### Referencias oficiales consultadas (13/12/2026)

- [Study guide for Exam AI-901](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-901) — objetivos oficiales; guía en español actualizada el 23/11/2026.
- [What are Foundry Tools?](https://learn.microsoft.com/en-us/azure/ai-services/cognitive-services-and-machine-learning) — familia de servicios y opciones de integración.
- [Choose an Azure AI Technology](https://learn.microsoft.com/en-us/azure/architecture/data-guide/technology-choices/ai-services) — selección de tecnologías especializadas.
- [Choose an Azure AI Targeted Language Processing Technology](https://learn.microsoft.com/en-us/azure/architecture/data-guide/ai-services/targeted-language-processing) — extracción documental y Content Understanding.
- [Microsoft Foundry documentation](https://learn.microsoft.com/en-us/azure/foundry/) — punto de entrada a documentación de servicios, modelos y SDK.

### Fuente del curso

- Scott Duffy, [Udemy Synlab — Azure AI Fundamentals](https://synlab.udemy.com/course/ai900-azure), Section 4, transcripción proporcionada por el estudiante. No se ha accedido al contenido privado del curso.
