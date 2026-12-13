---
title: Section 6 - AI-901 - Implement AI solutions for text and speech by using Foundry
aliases:
  - AI-901 Section 6
  - Azure AI Language and Speech
tags:
  - AI-901
  - Azure
  - Foundry
  - NLP
  - Speech
  - Python
status: studying
---

# Section 6 - AI-901 - Implement AI solutions for text and speech by using Foundry

> [!abstract] Objetivo
> Implementar soluciones de análisis de texto y voz mediante Azure AI Language, modelos multimodales y Azure AI Speech. Comprender las clases, métodos y estructuras de respuesta de los SDK de Python utilizados en el curso.

## Índice

- [[#1. Text and speech workloads]]
- [[#2. Implement text analysis tasks]]
- [[#3. Respond to spoken prompts using a deployed multimodal model]]
- [[#4. Build an application using Azure Speech]]
- [[#5. Comparativa de tecnologías]]
- [[#6. Seguridad y troubleshooting]]
- [[#7. Cheat sheet]]
- [[#8. Preguntas de examen]]
- [[#9. Checklist de estudio]]
- [[#10. Referencias]]

## 1. Text and speech workloads

La sección anterior ([[Section 5 - AI-901 - Implement generative AI apps and agents by using Foundry]]) trataba el despliegue de modelos generativos y agentes. En esta sección se aplican capacidades de procesamiento de lenguaje natural (NLP) y voz.

| Workload | Entrada | Salida |
|---|---|---|
| Extractive summarization | Texto | Frases relevantes del original |
| Named Entity Recognition (NER) | Texto | Entidades y categorías |
| Key phrase extraction | Texto | Expresiones relevantes |
| Speech-to-text (STT) | Audio | Texto transcrito |
| Text-to-speech (TTS) | Texto | Audio sintetizado |
| Multimodal generative AI | Audio y otras modalidades compatibles | Respuesta generada en texto o audio |

```mermaid
flowchart TD
    A[AI workloads] --> B[Text analysis]
    A --> C[Speech]
    A --> D[Multimodal generative AI]
    B --> E[Azure AI Language]
    E --> F[Summarization]
    E --> G[Named entities]
    E --> H[Key phrases]
    C --> I[Azure AI Speech]
    I --> J[Speech-to-text]
    I --> K[Text-to-speech]
    D --> L[Audio-capable model]
```

### 1.1. Narrow AI vs foundation models

| Aspecto | Servicio especializado | Foundation model / LLM |
|---|---|---|
| Objetivo | Tarea específica | Tareas variadas mediante instrucciones |
| Ejemplo | Azure AI Language | Modelo generativo multimodal |
| Salida | Estructura definida por el servicio | Respuesta generada, potencialmente flexible |
| Uso | Extracción de entidades, frases clave | Preguntas sobre documentos, generación de resúmenes |

> [!note] Interpretación de las notas
> El profesor considera que los LLM tendrán un papel creciente en el análisis de texto. Es una opinión sobre la evolución tecnológica, no una confirmación de que Microsoft vaya a retirar Azure AI Language ni de que un LLM siempre sea la mejor alternativa.

## 2. Implement text analysis tasks

### 2.1. Azure AI Language

Servicio especializado en procesamiento de lenguaje natural. En la demostración se utiliza un recurso Language creado desde el portal de Azure, anteriormente asociado a Cognitive Services. El instructor no encontró todas las capacidades requeridas en el catálogo Foundry de su demostración; esto no debe interpretarse como una limitación permanente del portal.

| Capacidad | Descripción |
|---|---|
| Extractive summarization | Selecciona frases relevantes del texto original |
| Named Entity Recognition | Identifica y clasifica entidades |
| Key phrase extraction | Identifica expresiones relevantes |
| Language detection | Identifica el idioma |
| PII detection | Detecta información personal identificable |
| Text analytics for health | Analiza texto clínico especializado |

Las tres primeras capacidades son las que se implementan en el laboratorio.

### 2.2. Crear el recurso Language

1. Acceder a https://portal.azure.com.
2. Buscar Language service y crear un recurso genérico.
3. Seleccionar suscripción, Resource Group, nombre y región.
4. Seleccionar el nivel de precios (el curso utiliza el nivel gratuito cuando está disponible).
5. Aceptar el aviso de Responsible AI y seleccionar Review + create.
6. Una vez desplegado, acceder a **Keys and Endpoint** y copiar el endpoint y una clave.

### 2.3. Laboratorio: Text Analytics en Python

Código de referencia: [lesson5-1](https://github.com/gottagetgit/ai901coursedemos/tree/main/lesson5-1).

```text
lesson5-1/
├── textanalytics.py
├── requirements.txt
├── config.env.example
└── config.env
```

`requirements.txt`:

```text
azure-ai-textanalytics>=5.3.0
python-dotenv>=1.0.0
```

`config.env`:

```ini
AZURE_LANGUAGE_ENDPOINT=https://your-resource.cognitiveservices.azure.com/
AZURE_LANGUAGE_KEY=your-language-key-here
```

### 2.4. Crear TextAnalyticsClient

```python
import os
from dotenv import load_dotenv
from azure.core.credentials import AzureKeyCredential
from azure.ai.textanalytics import TextAnalyticsClient

load_dotenv("config.env")

client = TextAnalyticsClient(
    endpoint=os.environ["AZURE_LANGUAGE_ENDPOINT"],
    credential=AzureKeyCredential(os.environ["AZURE_LANGUAGE_KEY"])
)
```

| Elemento | Función |
|---|---|
| `TextAnalyticsClient` | Cliente de Azure AI Language |
| `AzureKeyCredential` | Encapsula la clave de acceso |
| `endpoint` | URL del recurso Language |
| `documents` | Lista de textos que se procesarán |

> [!important] EXAM TIP
> No confundir `TextAnalyticsClient` con `OpenAI`, `AIProjectClient` o `SpeechRecognizer`. Cada uno corresponde a una tarea o servicio diferente.

### 2.5. Extractive summarization

La extracción de resúmenes selecciona frases existentes en el texto. A diferencia de la abstractive summarization, no tiene como objetivo redactar nuevas frases para expresar las ideas originales.

```python
poller = client.begin_extract_summary(documents)
for result in poller.result():
    if result.is_error:
        print(result.error.message)
        continue
    for sentence in sorted(result.sentences, key=lambda s: s.offset):
        print(sentence.text)
```

El método `begin_extract_summary()` inicia una operación de larga duración y devuelve un **poller**. `poller.result()` espera el resultado. No requiere `async def` ni `await` al utilizar este cliente síncrono.

```mermaid
sequenceDiagram
    participant P as Python client
    participant L as Azure AI Language
    P->>L: begin_extract_summary(documents)
    L-->>P: Poller
    P->>L: poller.result()
    Note over L: Long-running operation
    L-->>P: Summary sentences
```

| Propiedad | Significado |
|---|---|
| `result.sentences` | Frases seleccionadas |
| `sentence.text` | Texto de la frase |
| `sentence.offset` | Posición en el texto original |
| `result.is_error` | Indica error en el documento |

El código del profesor ordena las frases por `offset` para presentarlas en el orden original.

### 2.6. Named Entity Recognition (NER)

Identifica fragmentos de texto que representan entidades, como personas, lugares, organizaciones o fechas.

```python
for result in client.recognize_entities(documents):
    if result.is_error:
        print(result.error.message)
        continue
    for entity in result.entities:
        print(entity.text, entity.category, entity.confidence_score)
```

Ejemplos ilustrativos basados en el artículo del laboratorio:

| Texto | Categoría posible |
|---|---|
| Maria Gonzalez | Person |
| Seattle | Location |
| Contoso Travel | Organization |
| last March | DateTime |

Las categorías concretas y las puntuaciones dependen del resultado del servicio.

> [!tip] EXAM TIP
> `recognize_entities()` devuelve entidades clasificadas; `extract_key_phrases()` devuelve expresiones relevantes sin proporcionar esa misma clasificación semántica. Una puntuación de confianza no garantiza que la clasificación sea correcta.

### 2.7. Key phrase extraction

Identifica palabras o expresiones relevantes para comprender el contenido.

```python
for result in client.extract_key_phrases(documents):
    if result.is_error:
        print(result.error.message)
        continue
    for phrase in result.key_phrases:
        print(phrase)
```

Ejemplos orientativos: `mobile app`, `rental cars`, `bookings`, `fast support`.

### 2.8. Código completo — textanalytics.py

Versión didáctica adaptada al repositorio del profesor:

```python
import os
from dotenv import load_dotenv
from azure.core.credentials import AzureKeyCredential
from azure.core.exceptions import AzureError
from azure.ai.textanalytics import TextAnalyticsClient

load_dotenv("config.env")
client = TextAnalyticsClient(
    endpoint=os.environ["AZURE_LANGUAGE_ENDPOINT"].rstrip("/"),
    credential=AzureKeyCredential(os.environ["AZURE_LANGUAGE_KEY"])
)

# Texto de ejemplo elaborado para el estudio
text = (
    "Contoso Travel introduced a mobile app in Seattle. "
    "Maria Gonzalez announced that bookings increased by forty percent. "
    "The company plans to expand into Europe and Asia."
)
documents = [text]

try:
    print("=== Extractive Summarization ===")
    poller = client.begin_extract_summary(documents)
    for result in poller.result():
        if result.is_error:
            print(result.error.message)
            continue
        for sentence in sorted(result.sentences, key=lambda s: s.offset):
            print(sentence.text)

    print("=== Named Entity Recognition ===")
    for result in client.recognize_entities(documents):
        if result.is_error:
            print(result.error.message)
            continue
        for entity in result.entities:
            print(entity.text, entity.category, entity.confidence_score)

    print("=== Key Phrase Extraction ===")
    for result in client.extract_key_phrases(documents):
        if result.is_error:
            print(result.error.message)
            continue
        for phrase in result.key_phrases:
            print(phrase)
except AzureError as error:
    print(f"Azure AI Language error: {error}")
```

### 2.9. Instalación y ejecución

```bash
git clone https://github.com/gottagetgit/ai901coursedemos.git
cd ai901coursedemos/lesson5-1
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp config.env.example config.env
# Editar config.env con los valores del recurso
python textanalytics.py
```

> [!important] Para memorizar
> `begin_extract_summary()` → `poller.result()` → `result.sentences`.
> `recognize_entities()` → `result.entities`.
> `extract_key_phrases()` → `result.key_phrases`.

## 3. Respond to spoken prompts using a deployed multimodal model

### 3.1. Multimodal models

Un modelo multimodal admite distintas modalidades de entrada o salida. En la demostración se menciona `gpt-realtime` como ejemplo de un modelo capaz de aceptar audio y generar respuestas de audio o texto. Consultar la Model Card de la versión desplegada para conocer sus modalidades exactas y protocolos compatibles.

### 3.2. Speech-to-text no equivale a una respuesta generativa

En el curso, el profesor no encuentra un Playground para el modelo realtime seleccionado y demuestra Speech-to-text desde Foundry como alternativa ilustrativa.

```mermaid
flowchart LR
    A[Audio input] --> B[Speech-to-text]
    B --> C[Transcription]
```

El servicio devuelve lo que ha dicho el usuario, con puntuación y capitalización cuando corresponde. No responde por sí mismo a la pregunta formulada.

Una aplicación que responde a preguntas habladas podría emplear una arquitectura encadenada:

```mermaid
flowchart LR
    A[Microphone] --> B[Speech-to-text]
    B --> C[LLM]
    C --> D[Text-to-speech]
    D --> E[Audio response]
```

O utilizar directamente un modelo con capacidades de audio:

```mermaid
flowchart LR
    A[Audio input] --> B[Multimodal realtime model]
    B --> C[Audio response]
    B --> D[Text response]
```

| Característica | Speech-to-text | Modelo multimodal generativo |
|---|---|---|
| Transcribir audio | Sí | Según capacidades |
| Responder a una pregunta | No por sí solo | Sí |
| Generar audio de respuesta | No | Según capacidades |
| Uso del contexto | Reconocimiento de voz | Conversación y generación |

> [!warning] Alcance de la demostración
> La transcripción no contiene una implementación del cliente realtime. No confundir la prueba del servicio Speech-to-text con una demostración completa del objetivo de responder mediante un modelo multimodal.

### 3.3. Prueba en Foundry Playground

Según la interfaz de la demostración:

1. Acceder a https://ai.azure.com.
2. Buscar **Speech-to-text** en Models / AI Services.
3. Abrir el Playground y seleccionar el idioma.
4. Permitir acceso al micrófono y comenzar a hablar.
5. Observar el texto transcrito.

Para un modelo multimodal desplegado, se necesita el endpoint, un mecanismo de autenticación y un cliente que utilice el protocolo admitido por el modelo. El curso no muestra ese código.

## 4. Build an application using Azure Speech

### 4.1. Azure AI Speech

Azure AI Speech proporciona capacidades de reconocimiento y síntesis de voz. El laboratorio implementa reconocimiento continuo mediante el micrófono.

| Componente | Dirección | Clase SDK |
|---|---|---|
| Speech recognition (STT) | Audio → texto | `SpeechRecognizer` |
| Speech synthesis (TTS) | Texto → audio | `SpeechSynthesizer` |

### 4.2. Laboratorio — Speech-to-text

Código de referencia: [lesson5-3](https://github.com/gottagetgit/ai901coursedemos/tree/main/lesson5-3).

Obtener el endpoint y la clave del recurso Speech desde Foundry o Azure Portal, según el recurso disponible.

`requirements.txt`:

```text
azure-cognitiveservices-speech
python-dotenv>=1.0.0
```

`config.env`:

```ini
AZURE_SPEECH_ENDPOINT=https://your-resource.cognitiveservices.azure.com/
AZURE_SPEECH_KEY=your-speech-key-here
```

### 4.3. Configurar Speech y Audio

```python
import os
import azure.cognitiveservices.speech as speechsdk
from dotenv import load_dotenv

load_dotenv("config.env")
speech_config = speechsdk.SpeechConfig(
    subscription=os.environ["AZURE_SPEECH_KEY"],
    endpoint=os.environ["AZURE_SPEECH_ENDPOINT"]
)
audio_config = speechsdk.audio.AudioConfig(
    use_default_microphone=True
)
recognizer = speechsdk.SpeechRecognizer(
    speech_config=speech_config,
    audio_config=audio_config
)
```

| Clase | Responsabilidad |
|---|---|
| `SpeechConfig` | Configura servicio y autenticación |
| `AudioConfig` | Configura la fuente de audio |
| `SpeechRecognizer` | Reconoce y transcribe el audio |

> [!tip] EXAM TIP
> `subscription` recibe la clave del recurso Speech en este constructor, no el identificador de la suscripción de Azure.

### 4.4. Reconocimiento continuo y eventos

| Método o evento | Funcionalidad |
|---|---|
| `recognizing` | Resultado provisional mientras se está hablando |
| `recognized` | Resultado final de un segmento reconocido |
| `start_continuous_recognition()` | Inicia reconocimiento continuo |
| `stop_continuous_recognition()` | Detiene reconocimiento continuo |
| `evt.result.text` | Texto correspondiente al evento |

```python
def on_recognizing(evt):
    print(f"\r... {evt.result.text}", end="", flush=True)

def on_recognized(evt):
    if evt.result.text:
        print(f"\r>>> {evt.result.text}")

recognizer.recognizing.connect(on_recognizing)
recognizer.recognized.connect(on_recognized)
```

Los callbacks permiten mostrar la transcripción parcial mientras el usuario habla y presentar el resultado final cuando el servicio reconoce un segmento.

```mermaid
sequenceDiagram
    participant U as User
    participant M as Microphone
    participant P as Python Speech SDK
    participant S as Azure AI Speech
    P->>S: start_continuous_recognition()
    U->>M: Spoken audio
    M->>P: Audio stream
    P->>S: Send audio
    S-->>P: recognizing event
    S-->>P: recognized event
    P-->>U: Display transcription
    U->>P: Press Enter
    P->>S: stop_continuous_recognition()
```

### 4.5. Código completo — chatclient.py

Versión didáctica basada en la implementación del profesor:

```python
import os
import azure.cognitiveservices.speech as speechsdk
from dotenv import load_dotenv

load_dotenv("config.env")
speech_config = speechsdk.SpeechConfig(
    subscription=os.environ["AZURE_SPEECH_KEY"],
    endpoint=os.environ["AZURE_SPEECH_ENDPOINT"]
)
audio_config = speechsdk.audio.AudioConfig(
    use_default_microphone=True
)
recognizer = speechsdk.SpeechRecognizer(
    speech_config=speech_config,
    audio_config=audio_config
)

def on_recognizing(evt):
    print(f"\r... {evt.result.text}", end="", flush=True)

def on_recognized(evt):
    if evt.result.text:
        print(f"\r>>> {evt.result.text}")

recognizer.recognizing.connect(on_recognizing)
recognizer.recognized.connect(on_recognized)
recognizer.start_continuous_recognition()
print("Listening... Press Enter to stop.")
try:
    input()
except (KeyboardInterrupt, EOFError):
    pass
finally:
    recognizer.stop_continuous_recognition()
    print("Stopped.")
```

### 4.6. Instalación y ejecución

```bash
cd ai901coursedemos/lesson5-3
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp config.env.example config.env
# Editar config.env
python chatclient.py
```

Hablar al micrófono y pulsar Enter para finalizar. En macOS puede ser necesario conceder permiso de micrófono a la aplicación de terminal.

### 4.7. Speech recognition vs speech synthesis

> [!note] Ampliación didáctica
> Los siguientes métodos complementan las notas. El profesor menciona la síntesis, pero no la implementa en la transcripción.

| Método | Uso |
|---|---|
| `recognize_once_async().get()` | Reconocer una intervención de voz |
| `start_continuous_recognition()` | Reconocer voz de forma continua |
| `speak_text_async(text).get()` | Sintetizar texto como audio |

Ejemplo conceptual de síntesis reutilizando `speech_config`:

```python
synthesizer = speechsdk.SpeechSynthesizer(
    speech_config=speech_config,
    audio_config=speechsdk.audio.AudioOutputConfig(
        use_default_speaker=True
    )
)
result = synthesizer.speak_text_async("Hello from Azure AI Speech").get()
```

## 5. Comparativa de tecnologías

| Escenario | Servicio o modelo | API / método |
|---|---|---|
| Extraer resumen de un artículo | Azure AI Language | `begin_extract_summary()` |
| Identificar personas y lugares | Azure AI Language | `recognize_entities()` |
| Identificar ideas clave | Azure AI Language | `extract_key_phrases()` |
| Transcribir una conversación | Azure AI Speech | `SpeechRecognizer` |
| Leer un texto en voz alta | Azure AI Speech | `SpeechSynthesizer` |
| Mantener conversación por voz | Modelo multimodal compatible | API del modelo |

## 6. Seguridad y troubleshooting

> [!note] Ampliación práctica
> Estas recomendaciones complementan los laboratorios del curso.

No incluir claves en el código ni subir `config.env` al repositorio. Utilizar permisos mínimos y autenticación por identidad cuando el servicio y el escenario lo permitan. El audio y el texto pueden contener datos personales; revisar las políticas aplicables antes de enviarlos al servicio.

```gitignore
config.env
.env
.venv/
__pycache__/
```

| Problema | Comprobación |
|---|---|
| 401 | Clave y endpoint del recurso correcto |
| 403 | Permisos y restricciones de acceso |
| 429 | Cuotas y límites de consumo |
| Error de documento | `result.is_error` y `result.error.message` |
| No hay transcripción | Permiso del micrófono, dispositivo e idioma |
| SDK no disponible | Entorno virtual, dependencias y plataforma |
| Operación de resumen no termina | Revisar el estado de la operación y la conectividad |

## 7. Cheat sheet

| Concepto | Qué memorizar |
|---|---|
| Text Analytics SDK | `azure-ai-textanalytics` |
| Language client | `TextAnalyticsClient` |
| Language credential | `AzureKeyCredential` |
| Extractive summary | `begin_extract_summary()` |
| Long-running operation | `poller.result()` |
| Summary output | `result.sentences` |
| Named entities | `recognize_entities()` |
| Entity output | `result.entities` |
| Entity properties | `text`, `category`, `confidence_score` |
| Key phrase extraction | `extract_key_phrases()` |
| Key phrase output | `result.key_phrases` |
| Speech SDK | `azure-cognitiveservices-speech` |
| Speech SDK import | `azure.cognitiveservices.speech` |
| Speech configuration | `SpeechConfig` |
| Audio source | `speechsdk.audio.AudioConfig` |
| Microphone | `use_default_microphone=True` |
| Recognition | `SpeechRecognizer` |
| Synthesis | `SpeechSynthesizer` |
| Interim event | `recognizing` |
| Final event | `recognized` |
| Start | `start_continuous_recognition()` |
| Stop | `stop_continuous_recognition()` |
| Multimodal | Más de una modalidad compatible |

## 8. Preguntas de examen

Preguntas propias, no preguntas oficiales. Respuestas plegables para practicar en Obsidian.

### Question 1
Which client is used to extract named entities from text?

A. AIProjectClient  
B. SpeechRecognizer  
C. TextAnalyticsClient  
D. SpeechSynthesizer

> [!success]- Answer: C
> `TextAnalyticsClient` es el cliente utilizado para tareas de Azure AI Language.

### Question 2
Which method starts extractive summarization?

A. `extract_summary()`  
B. `begin_extract_summary()`  
C. `recognize_entities()`  
D. `summarize_text()`

> [!success]- Answer: B
> Inicia una operación de larga duración y devuelve un poller.

### Question 3
How do you wait for the summarization operation in the synchronous SDK example?

A. `poller.result()`  
B. `poller.text()`  
C. `client.wait()`  
D. `response.output_text`

> [!success]- Answer: A
> `result()` espera a que se complete la operación.

### Question 4
Which operation identifies people, locations and organizations?

A. Key phrase extraction  
B. Speech synthesis  
C. Named entity recognition  
D. Language detection

> [!success]- Answer: C
> NER identifica y clasifica entidades.

### Question 5
Which method extracts important expressions from documents?

A. `recognize_key_phrases()`  
B. `extract_key_phrases()`  
C. `get_entities()`  
D. `recognize_once_async()`

> [!success]- Answer: B
> El método devuelve resultados que contienen `key_phrases`.

### Question 6
What is the difference between extractive and abstractive summarization?

A. Extractive selects existing sentences; abstractive can generate new wording.  
B. Both always generate new sentences.  
C. Extractive requires audio.  
D. Abstractive only detects entities.

> [!success]- Answer: A
> La extracción selecciona frases del original; el resumen abstractivo puede reformular.

### Question 7
Which property contains the recognized entities?

A. `result.key_phrases`  
B. `result.entities`  
C. `result.sentences`  
D. `response.output_text`

> [!success]- Answer: B
> Las entidades incluyen texto, categoría y puntuación de confianza.

### Question 8
Which Python package is used for Azure Speech in the course?

A. azure-ai-textanalytics  
B. azure-ai-projects  
C. azure-cognitiveservices-speech  
D. openai

> [!success]- Answer: C
> Es la dependencia del laboratorio de Speech.

### Question 9
Which class converts microphone audio into text?

A. SpeechSynthesizer  
B. SpeechRecognizer  
C. TextAnalyticsClient  
D. AzureKeyCredential

> [!success]- Answer: B
> SpeechRecognizer realiza reconocimiento de voz.

### Question 10
Which event provides interim recognition results?

A. `recognized`  
B. `recognizing`  
C. `synthesized`  
D. `begin_extract_summary`

> [!success]- Answer: B
> `recognizing` proporciona resultados provisionales; `recognized`, resultados finales de segmentos.

### Question 11
How do you configure the default microphone?

A. `SpeechConfig(microphone=True)`  
B. `AudioConfig(use_default_microphone=True)`  
C. `SpeechRecognizer(endpoint=True)`  
D. `AzureKeyCredential(microphone=True)`

> [!success]- Answer: B
> La configuración de audio determina el origen de la señal.

### Question 12
Which method starts continuous speech recognition?

A. `start_continuous_recognition()`  
B. `speak_text_async()`  
C. `recognize_entities()`  
D. `responses.create()`

> [!success]- Answer: A
> Inicia el reconocimiento continuo hasta que se detiene o finaliza la sesión.

### Question 13
Which class generates spoken audio from text?

A. SpeechRecognizer  
B. SpeechSynthesizer  
C. TextAnalyticsClient  
D. AudioConfig

> [!success]- Answer: B
> Speech synthesis corresponde a text-to-speech.

### Question 14
A user asks a spoken question and expects an intelligent spoken answer. Is speech-to-text alone sufficient?

A. Yes  
B. No, a generative response and audio output capability are also needed.

> [!success]- Answer: B
> Transcribir no equivale a responder. Se necesita un modelo multimodal o un flujo STT → LLM → TTS.

### Question 15
Which property provides the recognized text in a Speech SDK event?

A. `evt.result.text`  
B. `evt.entities`  
C. `evt.output_text`  
D. `evt.key_phrases`

> [!success]- Answer: A
> Los callbacks del laboratorio acceden al texto a través de `evt.result.text`.

## 9. Checklist de estudio

- [ ] Diferenciar servicios especializados y foundation models.
- [ ] Crear un recurso Azure AI Language.
- [ ] Obtener Keys and Endpoint.
- [ ] Configurar `TextAnalyticsClient` y `AzureKeyCredential`.
- [ ] Entender la operación `begin_extract_summary()` y el poller.
- [ ] Diferenciar extractive y abstractive summarization.
- [ ] Utilizar `recognize_entities()` e interpretar sus propiedades.
- [ ] Utilizar `extract_key_phrases()`.
- [ ] Diferenciar speech-to-text y text-to-speech.
- [ ] Entender la diferencia entre transcripción y respuesta generativa multimodal.
- [ ] Probar Speech-to-text en Foundry.
- [ ] Configurar `SpeechConfig` y `AudioConfig`.
- [ ] Crear `SpeechRecognizer`.
- [ ] Diferenciar `recognizing` y `recognized`.
- [ ] Iniciar y detener el reconocimiento continuo.
- [ ] Identificar `SpeechSynthesizer`.
- [ ] Completar los dos laboratorios Python.
- [ ] Resolver las 15 preguntas sin consultar las respuestas.

## 10. Referencias

- [Microsoft Foundry](https://ai.azure.com)
- [Azure Portal](https://portal.azure.com)
- [Microsoft Learn — AI-901 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-901)
- [Repositorio del profesor](https://github.com/gottagetgit/ai901coursedemos/)
- [Laboratorio Text Analytics — lesson5-1](https://github.com/gottagetgit/ai901coursedemos/tree/main/lesson5-1)
- [Laboratorio Speech — lesson5-3](https://github.com/gottagetgit/ai901coursedemos/tree/main/lesson5-3)
- [[Section 5 - AI-901 - Implement generative AI apps and agents by using Foundry]]

> [!note] Alcance y validación
> Documento basado en la transcripción facilitada y en los archivos Python, requirements y configuración consultados en el repositorio del profesor. Se han añadido comparativas, diagramas, preguntas propias y un ejemplo complementario de síntesis de voz, identificado como ampliación. Los ejemplos no se han ejecutado contra Azure. La disponibilidad regional, interfaz Foundry, modelos, niveles gratuitos y versiones de SDK pueden variar; no se ha verificado su estado actual en un entorno real. La numeración lesson5 del repositorio corresponde a la Section 6 de estos apuntes.
