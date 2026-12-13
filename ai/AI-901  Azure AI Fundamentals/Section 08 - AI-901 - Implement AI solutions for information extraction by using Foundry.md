---
title: "Section 8 - AI-901 - Implement AI solutions for information extraction by using Foundry"
aliases:
  - AI-901 Section 8
  - Azure Content Understanding
tags:
  - azure
  - ai-901
  - foundry
  - content-understanding
  - certification
status: studying
---

# Section 8 - AI-901 - Implement AI solutions for information extraction by using Foundry

> [!abstract] Objetivo
> Aprender a extraer información de documentos, formularios, imágenes, audio y vídeo mediante Azure Content Understanding en Foundry Tools, y construir una aplicación Python que consuma el servicio.

Sección anterior: [[Section 7 - AI-901 - Implement AI solutions with vision and image-generation capabilities]]

## Índice

- [[#1. Azure Content Understanding]]
- [[#2. Extract information from documents and forms]]
- [[#3. Extract information from images]]
- [[#4. Extract information from audio and video]]
- [[#5. Build a lightweight application for information extraction]]
- [[#6. Comparativa de servicios]]
- [[#7. Seguridad y troubleshooting]]
- [[#8. Cheat Sheet]]
- [[#9. Practice Exam]]
- [[#10. Checklist de estudio]]
- [[#11. Repaso final AI-901]]
- [[#12. Referencias]]

## 1. Azure Content Understanding

Azure Content Understanding es un servicio de Foundry Tools que analiza contenido de diferentes modalidades y devuelve información utilizable por aplicaciones. No se limita a convertir una imagen en texto o un audio en una transcripción: puede interpretar el contenido y extraer campos de acuerdo con un esquema.

| Modalidad | Entrada de ejemplo | Resultado posible |
|---|---|---|
| Document | PDF de una factura | Texto, estructura, campos |
| Image | Fotografía de una factura | OCR, campos de factura |
| Audio | Grabación MP3 | Transcripción, resumen, temas |
| Video | Grabación audiovisual | Información temporal y campos según el analizador |

```mermaid
flowchart LR
    A[PDF / Forms] --> E[Content Understanding]
    B[Images] --> E
    C[Audio] --> E
    D[Video] --> E
    E --> F[Analyzer]
    F --> G[Markdown / Transcript]
    F --> H[Structured fields]
    F --> I[Source / Confidence when available]
    H --> J[Application / Database]
```

### 1.1. Analyzer

Un analizador define cómo se procesa el contenido y qué información se desea recuperar. Los analizadores preconstruidos (prebuilt analyzers) permiten comenzar sin crear un esquema personalizado ni entrenar un modelo desde cero. Un analizador personalizado permite adaptar la extracción al dominio del negocio.

| Concepto | Función |
|---|---|
| Analyzer ID | Identifica el analizador utilizado |
| Schema | Define los campos y tipos esperados |
| Field | Información estructurada extraída o inferida |
| Confidence | Estimación de confianza cuando está disponible |
| Source / Grounding | Localización o evidencia de origen cuando se devuelve |
| Model deployment | Modelo subyacente utilizado para determinadas operaciones |

> [!important] EXAM TIP
> El analizador y el modelo generativo subyacente no son lo mismo. La aplicación selecciona el analizador según el tipo de información que necesita.

### 1.2. Acceso al servicio

Ruta mostrada en el curso: **Foundry → Build → Models → AI Services → Content Understanding**. En el Playground se elige la modalidad, se carga un archivo y se ejecuta Run Analysis. La pestaña Code proporciona ejemplos de integración; el icono de clave permite obtener endpoint y credenciales.

Los nombres y opciones del portal pueden cambiar. Consultar el proyecto y la documentación de la versión utilizada.

### 1.3. Modelos generativos y embeddings

La transcripción llama a GPT-4.1 un modelo de embeddings. Esta afirmación es incorrecta: GPT-4.1 es un modelo generativo; `text-embedding-3-large` es un ejemplo de modelo de embeddings. Los embeddings representan contenido mediante vectores numéricos útiles, por ejemplo, para búsqueda semántica. Los modelos generativos interpretan contenido y producen resultados.

Según Microsoft Learn, los analizadores que requieren modelos subyacentes deben tener despliegues compatibles configurados. Estos pueden asignarse mediante valores predeterminados del recurso o, cuando la API lo admite, mediante la configuración de una petición. La combinación exacta depende del analizador y de la versión.

> [!warning] No confundir
> Desplegar GPT-4.1 no equivale a desplegar un modelo de embeddings. Comprueba los requisitos del analizador, las cuotas y las regiones antes del laboratorio.

## 2. Extract information from documents and forms

### 2.1. OCR, Layout y extracción de campos

| Capacidad | Pregunta que responde | Ejemplo |
|---|---|---|
| OCR | ¿Qué texto aparece? | Texto de una carta de restaurante |
| Layout | ¿Cómo está organizado? | Columnas, tablas, figuras y casillas |
| Field extraction | ¿Qué valor corresponde a cada dato? | Número de factura, fecha, IVA, total |

OCR (Optical Character Recognition) reconoce caracteres visibles. Layout recupera la estructura lógica y visual del documento, según las capacidades del analizador. La extracción estructurada identifica el significado de los datos y los asigna a campos.

### 2.2. Laboratorio: menú de restaurante

1. Abrir Content Understanding en Foundry.
2. Seleccionar Documents y cargar el PDF del menú.
3. Elegir OCR y pulsar Run Analysis.
4. Inspeccionar Markdown, párrafos y su localización en el documento.
5. Repetir con Layout y comprobar diferencias en la organización del resultado.

El curso muestra además un documento de dos columnas con figuras y casillas de selección. Layout permite representar esos elementos de manera más útil que una simple secuencia de caracteres.

### 2.3. Laboratorio: factura PDF

Seleccionar el analizador de facturas, configurar los modelos requeridos si el portal lo solicita, cargar el PDF y ejecutar el análisis. Revisar campos, confianza y evidencia de origen cuando estén disponibles.

Ejemplo ilustrativo de salida normalizada por una aplicación (no es el JSON literal de Azure):

```json
{
  "invoice_number": "INV-001",
  "issue_date": "2026-01-15",
  "due_date": "2026-02-15",
  "seller_address": "123 Tech Park, London",
  "subtotal": 100,
  "tax": 21,
  "total": 121
}
```

Los importes y fechas anteriores son ficticios. El curso muestra la extracción del domicilio con una confianza aproximada del 72 %; una confianza baja requiere comprobación, aunque el valor extraído pueda ser correcto.

### 2.4. Analizadores especializados

| Familia mostrada en el curso | Aplicación |
|---|---|
| Invoice / Procurement | Facturas, compras y datos de proveedores |
| US Tax | Formularios fiscales estadounidenses |
| Legal | Contratos, partes, fechas, jurisdicción |
| Identity | Documentos de identidad |
| Payment / Banking | Información financiera y bancaria |

La lista exacta de analizadores y campos depende del catálogo. No memorizar identificadores inventados: en el laboratorio se utilizan `prebuilt-invoice` y `prebuilt-callCenter`.

### 2.5. Arquitectura empresarial: procesamiento de facturas

Ampliación didáctica basada en el caso planteado en el curso:

```mermaid
flowchart TD
    A[Invoice PDF or JPEG] --> B[Content Understanding]
    B --> C[Extract structured fields]
    C --> D{Validation passed?}
    D -->|Yes| E[Database or ERP]
    D -->|No| F[Human review]
    F --> E
```

Validar tipos de datos, moneda, duplicados, coherencia entre subtotal, impuestos y total, y umbrales de confianza según el impacto de cada campo. No automatizar pagos únicamente por la salida del modelo.

## 3. Extract information from images

El profesor fotografía una factura con el móvil y utiliza Content Understanding para analizarla. La fotografía es de menor calidad que el PDF original, pero puede recuperar tanto texto como datos semánticos.

### 3.1. Dos enfoques

- OCR: obtener el texto visible de la fotografía.
- Analizador de factura: recuperar datos estructurados como número, fecha, vendedor, subtotal e IVA.

El mismo `prebuilt-invoice` del laboratorio Python se utiliza para PDF y JPEG.

> [!tip] EXAM TIP
> Si el objetivo es recuperar el importe total de una factura y almacenarlo en una base de datos, la extracción estructurada es más adecuada que obtener únicamente texto OCR.

### 3.2. Factores que afectan la calidad

Resolución, desenfoque, perspectiva, iluminación, reflejos, compresión y recortes pueden afectar los resultados. Una fotografía no debe considerarse equivalente a un documento digital en calidad de entrada.

### 3.3. Laboratorio

1. Fotografiar una factura ficticia.
2. Cargar la imagen en el Playground.
3. Ejecutar OCR y comprobar el texto.
4. Ejecutar la extracción de factura y comparar sus campos con los del PDF.
5. Revisar las discrepancias y las evidencias disponibles.

## 4. Extract information from audio and video

### 4.1. Audio Understanding

El curso utiliza una grabación de una lección anterior y selecciona un analizador de call center. La salida contiene una transcripción con marcas temporales, un resumen, temas, personas y empresas mencionadas, sentimiento y categoría.

| Resultado | Utilidad |
|---|---|
| Transcript | Contenido hablado |
| Timestamps | Localización temporal de segmentos |
| Summary | Síntesis del contenido |
| Topics | Temas principales |
| Entities | Personas u organizaciones mencionadas |
| Sentiment | Clasificación del tono según el analizador |
| Category | Clasificación temática |

Los campos dependen del analizador. En la demostración, el analizador interpreta al profesor como agente de un call center debido a su configuración, no porque la grabación sea realmente una llamada.

> [!warning] Selección del analizador
> Un esquema incorrecto puede producir campos poco apropiados o interpretaciones engañosas incluso si la transcripción es correcta.

### 4.2. Speech-to-text vs Content Understanding

Speech-to-text transcribe lo hablado. Content Understanding puede ir más allá de la transcripción y extraer información semántica de acuerdo con un esquema.

```mermaid
flowchart LR
    A[Recorded audio] --> B[Speech-to-text]
    B --> C[Transcript]
    A --> D[Content Understanding]
    D --> E[Transcript and timestamps]
    D --> F[Summary and topics]
    D --> G[Structured fields]
```

### 4.3. Video Understanding

El objetivo del curso también incluye vídeo, pero la demostración proporcionada analiza audio de una lección. Como ampliación conceptual, un analizador de vídeo compatible puede aprovechar señales visuales y sonoras para producir información asociada a segmentos temporales. Las capacidades y campos concretos dependen del analizador.

No se debe afirmar que el laboratorio ejecuta análisis de vídeo: el fichero de ejemplo es MP3.

## 5. Build a lightweight application for information extraction

### 5.1. Objetivo y estructura

La aplicación del profesor procesa una factura PDF, una imagen JPEG y una grabación MP3, usando el mismo cliente con distintos analizadores.

```text
lesson7-4/
├── content_understanding.py
├── config.env.example
├── config.env
├── requirements.txt
├── example1.pdf
├── example2.jpg
└── example3.mp3
```

Repositorio: [lesson7-4](https://github.com/gottagetgit/ai901coursedemos/tree/main/lesson7-4).

### 5.2. Dependencias

`requirements.txt` del curso:

```text
azure-ai-contentunderstanding>=1.1.0
python-dotenv>=1.0.0
```

`azure.core.credentials.AzureKeyCredential` proporciona la credencial basada en clave. `azure.core.exceptions.AzureError` permite capturar errores del SDK. `AudioVisualContent` representa el tipo de contenido audiovisual en el código original.

### 5.3. Configuración

```ini
AZURE_CONTENT_UNDERSTANDING_ENDPOINT=https://your-resource.cognitiveservices.azure.com/
AZURE_CONTENT_UNDERSTANDING_KEY=your-content-understanding-key-here
```

Obtener los valores reales desde el recurso habilitado para Content Understanding. No subir `config.env` a GitHub.

### 5.4. Crear ContentUnderstandingClient

```python
import os
from dotenv import load_dotenv
from azure.core.credentials import AzureKeyCredential
from azure.ai.contentunderstanding import ContentUnderstandingClient

load_dotenv("config.env")

client = ContentUnderstandingClient(
    endpoint=os.environ["AZURE_CONTENT_UNDERSTANDING_ENDPOINT"].rstrip("/"),
    credential=AzureKeyCredential(
        os.environ["AZURE_CONTENT_UNDERSTANDING_KEY"]
    ),
    api_version="2025-11-01",
)
```

| Parámetro | Significado |
|---|---|
| endpoint | URL del recurso |
| credential | Autenticación |
| api_version | Versión del contrato de API; la utilizada en el curso es 2025-11-01 |

### 5.5. Prebuilt analyzers

```python
INVOICE_ANALYZER = "prebuilt-invoice"
AUDIO_ANALYZER = "prebuilt-callCenter"
```

El primero recupera campos de facturas PDF o imagen. El segundo permite analizar conversaciones grabadas; en este laboratorio se utiliza el campo `Summary`.

### 5.6. Long-running operation (LRO)

```python
from pathlib import Path

def analyze_file(client, analyzer_id, path):
    file_bytes = Path(path).read_bytes()
    poller = client.begin_analyze_binary(
        analyzer_id,
        binary_input=file_bytes,
    )
    return poller.result()
```

`begin_analyze_binary()` inicia la operación remota y devuelve un poller. `.result()` espera a que finalice y devuelve el resultado. No es una coroutine de Python ni requiere `await` en este ejemplo: es una operación remota de larga duración con un cliente síncrono.

```mermaid
sequenceDiagram
    participant App as Python client
    participant CU as Content Understanding
    App->>CU: begin_analyze_binary(analyzer_id, bytes)
    CU-->>App: Poller / operation reference
    Note over CU: Analyze content
    App->>CU: Poll operation status
    CU-->>App: Completed analysis
    Note over App: poller.result() returns AnalysisResult
```

### 5.7. Recuperar los campos de una factura

```python
result = analyze_file(client, INVOICE_ANALYZER, "example1.pdf")
if result.contents:
    fields = result.contents[0].fields or {}
    for name, field in fields.items():
        if field.value not in (None, "", [], {}):
            print(f"{name}: {field.value}")
```

La propiedad `field.value` ofrece acceso al valor del campo independientemente de su tipo. Los campos complejos pueden requerir procesamiento adicional para convertirlos al formato de destino.

> [!note] Diferencia entre demo y código
> El vídeo menciona confidence scores. El fichero Python consultado imprime los valores de los campos, pero no imprime explícitamente la confianza. La interfaz del portal sí muestra confianza para ciertos campos. Consultar el esquema de respuesta si se desea incorporar ese dato.

### 5.8. Obtener el resumen del audio

```python
from azure.ai.contentunderstanding.models import AudioVisualContent

result = analyze_file(client, AUDIO_ANALYZER, "example3.mp3")
for content in result.contents or []:
    if isinstance(content, AudioVisualContent) or str(content.get("kind", "")) == "audioVisual":
        summary = (content.fields or {}).get("Summary")
        if summary and summary.value:
            print(summary.value)
        break
```

El código original comprueba el discriminador `kind` además del tipo Python. El campo `Summary` pertenece al esquema del analizador seleccionado y no tiene por qué aparecer en otros analizadores.

### 5.9. Código completo (adaptación didáctica)

```python
import os
from pathlib import Path
from dotenv import load_dotenv
from azure.core.credentials import AzureKeyCredential
from azure.core.exceptions import AzureError
from azure.ai.contentunderstanding import ContentUnderstandingClient
from azure.ai.contentunderstanding.models import AudioVisualContent

API_VERSION = "2025-11-01"
INVOICE_ANALYZER = "prebuilt-invoice"
AUDIO_ANALYZER = "prebuilt-callCenter"


def build_client():
    load_dotenv("config.env")
    return ContentUnderstandingClient(
        endpoint=os.environ["AZURE_CONTENT_UNDERSTANDING_ENDPOINT"].rstrip("/"),
        credential=AzureKeyCredential(
            os.environ["AZURE_CONTENT_UNDERSTANDING_KEY"]
        ),
        api_version=API_VERSION,
    )


def analyze_file(client, analyzer_id, path):
    file_bytes = Path(path).read_bytes()
    poller = client.begin_analyze_binary(
        analyzer_id, binary_input=file_bytes
    )
    return poller.result()


def print_invoice_fields(label, result):
    print(f"=== Invoice: {label} ===")
    if not result.contents:
        print("No content returned")
        return
    fields = result.contents[0].fields or {}
    for name, field in fields.items():
        if field.value not in (None, "", [], {}):
            print(f"{name}: {field.value}")


def print_audio_summary(result):
    for content in result.contents or []:
        if isinstance(content, AudioVisualContent) or str(content.get("kind", "")) == "audioVisual":
            summary = (content.fields or {}).get("Summary")
            if summary and summary.value:
                print(f"Summary: {summary.value}")
            else:
                print("No summary returned")
            return
    print("No audio content returned")


def main():
    try:
        client = build_client()
        for path in ("example1.pdf", "example2.jpg"):
            result = analyze_file(client, INVOICE_ANALYZER, path)
            print_invoice_fields(path, result)
        result = analyze_file(client, AUDIO_ANALYZER, "example3.mp3")
        print_audio_summary(result)
    except (AzureError, OSError, KeyError) as error:
        print(f"Error: {error}")
        raise SystemExit(1)


if __name__ == "__main__":
    main()
```

### 5.10. Instalación y ejecución (macOS / Linux)

```bash
git clone https://github.com/gottagetgit/ai901coursedemos.git
cd ai901coursedemos/lesson7-4
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp config.env.example config.env
```

Editar `config.env`, configurar los despliegues requeridos y ejecutar:

```bash
python content_understanding.py
```

El análisis puede tardar según el tamaño de los archivos, duración del audio, capacidad y condiciones del servicio. No asumir un tiempo fijo.

## 6. Comparativa de servicios

Ampliación de repaso de las secciones anteriores:

| Tecnología | Entrada habitual | Resultado principal |
|---|---|---|
| Azure AI Language | Texto | Entidades, frases clave, resúmenes |
| Azure Speech | Audio / texto | Transcripción / voz sintetizada |
| Azure AI Vision | Imagen | Tags, objetos, OCR |
| Azure AI Document Intelligence | Documentos / imágenes | Texto, layout, campos documentales |
| Content Understanding | Documentos, imágenes, audio, vídeo | Información estructurada multimodal |
| Modelo generativo multimodal | Texto y otras modalidades compatibles | Respuestas o contenido generado |

> [!important] Distinción
> Content Understanding y Document Intelligence no son simplemente dos nombres del mismo servicio. Tienen capacidades documentales relacionadas, pero Content Understanding abarca modalidades adicionales y extracción basada en analizadores. La comparación debe considerar las capacidades y el ciclo de vida de cada API.

## 7. Seguridad y troubleshooting

Ampliación de buenas prácticas para producción:

- Usar documentos ficticios en laboratorios; proteger facturas, pasaportes y grabaciones reales.
- Aplicar mínimo privilegio y autenticación Entra ID cuando sea compatible.
- No guardar claves en código ni repositorios; utilizar Key Vault cuando proceda.
- Validar resultados, mantener trazabilidad y revisar manualmente campos críticos.
- Considerar retención, residencia de datos, permisos y coste de procesamiento.

```gitignore
config.env
.env
.venv/
__pycache__/
```

| Problema | Comprobación |
|---|---|
| 400 | Formato, tamaño, analizador y parámetros de API |
| 401 | Clave o identidad incorrecta |
| 403 | Permisos, red o políticas de acceso |
| 404 | Endpoint, analizador o recurso incorrecto |
| 429 | Cuotas, capacidad y reintentos con backoff |
| Falta de despliegues | Configuración de modelos requerida por el analizador |
| Campos vacíos | Calidad de entrada, esquema y analizador |
| FileNotFoundError | Directorio de ejecución y archivos de ejemplo |

## 8. Cheat Sheet

| Concepto / método | Qué recordar |
|---|---|
| Content Understanding | Extraer información multimodal |
| OCR | Reconocer texto visible |
| Layout | Recuperar organización documental |
| Field extraction | Obtener valores estructurados |
| Analyzer | Define procesamiento y esquema |
| Prebuilt analyzer | Analizador preconfigurado |
| `prebuilt-invoice` | Facturas PDF y JPEG en el laboratorio |
| `prebuilt-callCenter` | Análisis de audio del laboratorio |
| `azure-ai-contentunderstanding` | Paquete Python |
| `ContentUnderstandingClient` | Cliente del servicio |
| `AzureKeyCredential` | Credencial basada en clave |
| `begin_analyze_binary()` | Iniciar análisis de bytes |
| `poller.result()` | Esperar y recuperar resultado |
| `result.contents` | Contenidos analizados |
| `content.fields` | Campos estructurados |
| `field.value` | Valor del campo |
| `AudioVisualContent` | Tipo de contenido audiovisual |
| `Summary` | Campo de resumen del analizador de audio usado |
| Confidence | Estimación, no garantía de exactitud |
| Grounding | Evidencia o procedencia de la información |
| Embedding | Representación vectorial |

## 9. Practice Exam

Preguntas propias en inglés, con explicaciones en castellano. No son preguntas reales del examen.

### Question 1

**Which capability extracts visible text from a scanned menu?**

- A. OCR
- B. Layout only
- C. Speech synthesis
- D. Image generation

> [!success]- Answer: A
> OCR reconoce los caracteres visibles.

### Question 2

**Which capability preserves document structure such as columns and figures?**

- A. Sentiment analysis
- B. Layout
- C. Speech recognition
- D. Embedding only

> [!success]- Answer: B
> Layout representa la organización del documento.

### Question 3

**You need invoice totals as structured values. Which approach should you use?**

- A. Text-to-speech
- B. Image generation
- C. Invoice field extraction
- D. Plain audio transcription

> [!success]- Answer: C
> El analizador de facturas devuelve campos utilizables por una aplicación.

### Question 4

**Which analyzer is used for both invoice PDF and JPEG in the course?**

- A. prebuilt-callCenter
- B. prebuilt-invoice
- C. SpeechRecognizer
- D. VisualFeatures.TAGS

> [!success]- Answer: B
> El mismo analizador procesa ambos formatos.

### Question 5

**Which Python class creates the Content Understanding client?**

- A. TextAnalyticsClient
- B. AIProjectClient
- C. ContentUnderstandingClient
- D. ImageAnalysisClient

> [!success]- Answer: C
> Es el cliente específico del servicio.

### Question 6

**Which SDK method starts analysis of local file bytes?**

- A. recognize_entities()
- B. begin_analyze_binary()
- C. responses.create()
- D. extract_key_phrases()

> [!success]- Answer: B
> El método inicia el análisis remoto con datos binarios.

### Question 7

**What does begin_analyze_binary() return in the synchronous SDK example?**

- A. A poller
- B. A JPEG
- C. A system prompt
- D. An API key

> [!success]- Answer: A
> El poller representa una operación de larga duración.

### Question 8

**Which call waits for the analysis result?**

- A. poller.start()
- B. poller.result()
- C. client.connect()
- D. field.value()

> [!success]- Answer: B
> result() espera a la finalización y devuelve el análisis.

### Question 9

**Where are the extracted fields found in the course example?**

- A. result.choices
- B. result.contents[0].fields
- C. result.api_key
- D. result.messages

> [!success]- Answer: B
> Los campos se encuentran dentro de los contenidos analizados.

### Question 10

**How do you access a generic field value?**

- A. field.value
- B. field.input
- C. field.run()
- D. field.prompt

> [!success]- Answer: A
> value proporciona el valor extraído.

### Question 11

**Which analyzer is used to summarize recorded speech in the course?**

- A. prebuilt-invoice
- B. prebuilt-callCenter
- C. VisualFeatures.READ
- D. GPT image generation

> [!success]- Answer: B
> El laboratorio usa el analizador de call center y recupera Summary.

### Question 12

**What additional information can audio understanding provide beyond transcription?**

- A. Only image dimensions
- B. API keys
- C. Topics and summaries
- D. Nothing

> [!success]- Answer: C
> Según el analizador puede producir campos semánticos.

### Question 13

**Is GPT-4.1 an embedding model?**

- A. Yes
- B. Only for invoices
- C. No
- D. Only for audio

> [!success]- Answer: C
> GPT-4.1 es generativo; text-embedding-3-large es un modelo de embeddings.

### Question 14

**What should an application do with a critical low-confidence invoice field?**

- A. Always approve payment
- B. Ignore the field
- C. Increase temperature
- D. Validate or request human review

> [!success]- Answer: D
> La confianza no garantiza la corrección del valor.

### Question 15

**Which service is suitable for extracting structured information from multiple modalities?**

- A. Azure Content Understanding
- B. Azure DNS
- C. Azure Firewall
- D. Azure Monitor only

> [!success]- Answer: A
> Content Understanding analiza contenido multimodal mediante analizadores.

## 10. Checklist de estudio

- [ ] Identificar las cuatro modalidades de Content Understanding.
- [ ] Diferenciar OCR, Layout y extracción de campos.
- [ ] Probar un menú PDF en Playground.
- [ ] Extraer campos de una factura PDF.
- [ ] Repetir el análisis con una factura JPEG.
- [ ] Interpretar confianza y evidencia de origen.
- [ ] Diferenciar analizador prebuilt y personalizado.
- [ ] Diferenciar modelo generativo y embedding.
- [ ] Interpretar un resumen de audio con marcas temporales.
- [ ] Diferenciar Speech-to-text y Content Understanding.
- [ ] Crear `ContentUnderstandingClient`.
- [ ] Usar `AzureKeyCredential` y variables de entorno.
- [ ] Invocar `begin_analyze_binary()`.
- [ ] Comprender el patrón poller y `result()`.
- [ ] Recuperar `contents`, `fields` y `value`.
- [ ] Identificar `prebuilt-invoice` y `prebuilt-callCenter`.
- [ ] Ejecutar el laboratorio de tres archivos.
- [ ] Completar las 15 preguntas de práctica.

## 11. Repaso final AI-901

El cierre del profesor recomienda conocer los conceptos de Responsible AI, modelos fundacionales, IA generativa, servicios especializados y los métodos principales de los SDK Python. No basta con memorizar qué hace un servicio: conviene reconocer cómo se crea el cliente, cómo se envía la entrada y cómo se recupera el resultado.

| Sección | Métodos principales de repaso |
|---|---|
| [[Section 5 - AI-901 - Implement generative AI apps and agents by using Foundry]] | `chat.completions.create()`, `responses.create()`, `AIProjectClient` |
| [[Section 6 - AI-901 - Implement AI solutions for text and speech by using Foundry]] | `TextAnalyticsClient`, `recognize_entities()`, `SpeechRecognizer` |
| [[Section 7 - AI-901 - Implement AI solutions with vision and image-generation capabilities]] | `ImageAnalysisClient`, `analyze()`, `VisualFeatures` |
| Section 8 | `ContentUnderstandingClient`, `begin_analyze_binary()`, `poller.result()` |

> [!tip] Estrategia de estudio
> Repetir los laboratorios, explicar cada parámetro sin consultar las notas y practicar identificando errores en fragmentos de código. Revisar la guía oficial antes de reservar el examen.

## 12. Referencias

- Transcripción de Section 8 proporcionada por el usuario (fuente principal).
- [Repositorio del profesor](https://github.com/gottagetgit/ai901coursedemos/)
- [Código original content_understanding.py](https://github.com/gottagetgit/ai901coursedemos/blob/main/lesson7-4/content_understanding.py)
- [Microsoft Learn — Content Understanding client library for Python](https://learn.microsoft.com/en-us/python/api/overview/azure/ai-contentunderstanding-readme)
- [Microsoft Learn — ContentUnderstandingClient](https://learn.microsoft.com/python/api/azure-ai-contentunderstanding/azure.ai.contentunderstanding.contentunderstandingclient)
- [Microsoft Learn — Analyzer reference](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/concepts/analyzer-reference)
- [Microsoft Learn — Model deployment options](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/concepts/models-deployments)
- [Microsoft Learn — AI-901 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-901)

> [!note] Alcance y validación
> Se han eliminado duplicados y contenido promocional de la transcripción. El código se ha contrastado con el repositorio y adaptado para estudiar, pero no se ha ejecutado contra Azure. Las aclaraciones sobre embeddings, despliegues, seguridad, vídeo y arquitectura de producción son ampliaciones identificadas; la demostración original de audio no incluye un fichero de vídeo. Los enlaces internos presuponen los nombres de las secciones anteriores y pueden requerir adaptación al Vault.
