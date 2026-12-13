---
title: "Section 7 - AI-901 - Implement AI solutions with vision and image-generation capabilities"
certification: AI-901
section: 7
status: studying
aliases:
  - AI-901 Section 7
  - Vision and image generation
tags:
  - azure
  - ai-901
  - foundry
  - computer-vision
  - image-generation
---

# Section 7 - AI-901 - Implement AI solutions with vision and image-generation capabilities

> [!abstract] Objetivo
> Interpretar imágenes con modelos multimodales, generar nuevas imágenes mediante modelos generativos y construir una aplicación Python con Azure Vision.

**Certificación:** Microsoft Certified: Azure AI Fundamentals  
**Portal:** [Microsoft Foundry](https://ai.azure.com)  
**Sección anterior:** [[Section 6 - AI-901 - Implement AI solutions for text and speech by using Foundry]]

## Índice

- [[#1. Vision workloads]]
- [[#2. Interpret visual input in prompts by using a deployed multimodal model]]
- [[#3. Create new visual outputs using generative models]]
- [[#4. Build a lightweight application that includes vision capabilities]]
- [[#5. Comparativa de tecnologías]]
- [[#6. Seguridad y troubleshooting]]
- [[#7. Cheat sheet]]
- [[#8. Preguntas tipo examen]]
- [[#9. Checklist de estudio]]
- [[#10. Referencias]]

---

## 1. Vision workloads

La visión artificial permite extraer información de imágenes existentes. La generación de imágenes realiza una tarea diferente: produce contenido visual nuevo a partir de instrucciones.

| Workload | Entrada | Salida | Ejemplo |
|---|---|---|---|
| Image understanding | Imagen y prompt | Texto | Explicar una miniatura de YouTube |
| Image captioning | Imagen | Descripción textual | Una manzana sobre una mesa |
| Image tagging | Imagen | Etiquetas y confianza | Fruit, food, apple |
| Object detection | Imagen | Objetos, coordenadas y etiquetas | Localizar un portátil |
| OCR | Imagen | Texto reconocido | Leer un cartel |
| Image generation | Prompt | Imagen nueva | Crear una escena de playa |
| Image editing | Imagen e instrucciones | Imagen modificada | Cambiar el color de un traje |

```mermaid
flowchart LR
    A[Imagen existente] --> B[Modelo multimodal]
    P[Prompt textual] --> B
    B --> C[Descripción o respuesta]
    A --> D[Azure Vision]
    D --> E[Tags, objetos, OCR]
    P --> F[Modelo generativo de imágenes]
    F --> G[Imagen nueva]
```

> [!important] EXAM TIP
> Un modelo que acepta imágenes no necesariamente puede generarlas. Comprueba por separado las modalidades de entrada y salida en su Model Card.

## 2. Interpret visual input in prompts by using a deployed multimodal model

### 2.1. Multimodal models

Un modelo multimodal admite más de una modalidad, como texto e imágenes. En el curso se utiliza GPT-5.2 como ejemplo de modelo desplegado con entrada visual y salida textual; también se menciona GPT-5.4. No debemos deducir que todos los modelos GPT admiten las mismas modalidades.

### 2.2. Laboratorio: analizar una imagen en Foundry

1. Acceder a [Microsoft Foundry](https://ai.azure.com).
2. Abrir el proyecto y navegar al catálogo de modelos.
3. Seleccionar un modelo cuya ficha indique soporte de **image input** y **text output**.
4. Desplegarlo si todavía no existe un deployment.
5. Abrir el Chat Playground del modelo.
6. Adjuntar la imagen mediante el icono de clip (Attach Files).
7. Introducir un prompt y examinar la respuesta.
8. Repetir con instrucciones diferentes, manteniendo la imagen como contexto cuando la interfaz lo permita.

En la demostración se adjunta una miniatura PNG de YouTube con el texto AZ-900 y una referencia a actualizaciones del examen de octubre de 2025.

| Prompt del laboratorio | Objetivo |
|---|---|
| `Describe this image.` | Obtener una descripción general |
| `Extract any visible text.` | Extraer el texto visible |
| `What follow-up question should I be asking?` | Proponer preguntas relacionadas con la imagen |

El primer prompt puede describir la composición, el botón de reproducción y el contenido promocional. El segundo restringe la respuesta al texto. El tercero aprovecha el contexto semántico para sugerir nuevas preguntas.

### 2.3. OCR frente a comprensión visual

| OCR | Multimodal understanding |
|---|---|
| Reconoce texto presente en píxeles | Interpreta el contenido de una imagen y responde preguntas |
| Puede devolver posiciones del texto | Puede explicar relaciones y contexto |
| Adecuado para extracción estructurada | Adecuado para preguntas abiertas |
| No requiere generar una explicación | Puede generar explicaciones e inferencias |

> [!warning]
> Una pregunta inspirada en una imagen no garantiza que la respuesta esté respaldada por ella. Por ejemplo, ver una fecha de actualización de un examen no permite conocer todas las novedades publicadas en esa fecha.

### 2.4. Comparación con Azure Vision

El profesor también muestra Azure AI Vision como servicio especializado que ofrece análisis de imágenes, OCR y otras capacidades. La disponibilidad del Playground y de las funciones depende del servicio, región y versión del portal.

## 3. Create new visual outputs using generative models

### 3.1. Text-to-image

Un modelo generativo de imágenes transforma una descripción en lenguaje natural en contenido visual nuevo. En el curso se utiliza la familia **MAI-Image** de Microsoft, concretamente una variante denominada Image 2E en la demostración.

```mermaid
flowchart TD
    A[User prompt] --> B[Modelo de generación de imágenes]
    B --> C[Imagen generada]
    C --> D{Cumple los requisitos?}
    D -->|Sí| E[Resultado]
    D -->|No| F[Refinar prompt o parámetros]
    F --> B
```

### 3.2. Laboratorio: generar imágenes

1. Abrir Discover > Models.
2. Buscar MAI-Image o un modelo con salida de imágenes.
3. Revisar la Model Card y sus capacidades.
4. Desplegar el modelo en el proyecto.
5. Abrir su Playground de generación de imágenes.
6. Introducir una descripción, generar y evaluar el resultado.

**Prompt básico:**

```text
A man on a beach.
```

Este prompt no especifica composición, ropa, iluminación, estilo ni contexto. Es compatible con múltiples resultados válidos.

**Prompt detallado, adaptado de la demostración:**

```text
A hot summer day on a crowded beach. Some visitors are swimming,
others are lying on the sand under colorful umbrellas.
A man wearing a pinstriped business suit stands out among them.
Use an elevated camera angle looking down, cinematic photography,
and strong visual contrast between the man and the beachgoers.
Use a 16:9 aspect ratio.
```

| Elemento | Propósito |
|---|---|
| Subject | Hombre con traje de rayas |
| Setting | Playa concurrida en verano |
| Composition | Contraste con los visitantes |
| Camera angle | Vista elevada y oblicua |
| Style | Fotografía cinematográfica |
| Aspect ratio | Proporción deseada 16:9 |

El resultado del profesor respetó gran parte de la descripción, pero no la proporción solicitada. Esto demuestra que el prompt es una instrucción semántica, no una garantía de dimensiones exactas.

> [!tip] EXAM TIP
> Para controlar dimensiones, utiliza los parámetros que admita el modelo, por ejemplo `width` y `height` cuando estén disponibles. 1920 × 1080 es una proporción 16:9, pero no necesariamente un tamaño admitido por cualquier API.

### 3.3. Image editing

Si el modelo admite edición, una imagen existente puede servir de referencia junto con una instrucción como `Change the man's suit to blue while preserving the scene.` La capacidad de editar no se deduce automáticamente de la capacidad de generar imágenes.

> [!warning] Aclaración complementaria
> La afirmación del curso de que todas las imágenes de IA son libres de derechos es demasiado general. Las condiciones del proveedor, los derechos de terceros y la legislación aplicable deben revisarse. No se garantiza exclusividad ni ausencia de reclamaciones.

## 4. Build a lightweight application that includes vision capabilities

### 4.1. Azure Vision (Computer Vision)

La aplicación del profesor utiliza el SDK especializado de análisis de imágenes para tres tareas: descripción y etiquetas, detección de objetos y OCR. En la demostración, el recurso se crea en el portal de Azure, no mediante un deployment de modelo generativo en Foundry.

> [!warning] Estado del servicio — verificación complementaria, 13 de diciembre de 2026
> Microsoft documenta que Image Analysis 4.0 está en desuso y se retirará el **25 de septiembre de 2028**. Las llamadas dejarán de funcionar tras la retirada. Se conserva aquí por su valor para el examen y para entender el código del curso, no como recomendación automática para un diseño nuevo. Consulta las [opciones oficiales de migración](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/migration-options). La retirada no debe confundirse con la desaparición inmediata de todas las capacidades de visión de Azure.

### 4.2. Crear el recurso

1. Acceder a [Azure Portal](https://portal.azure.com).
2. Buscar Computer Vision (Azure Vision), no Custom Vision.
3. Seleccionar Create.
4. Elegir suscripción, grupo de recursos, región y nombre.
5. Seleccionar un pricing tier disponible; F0 si procede y existe cuota.
6. Aceptar el aviso de Responsible AI.
7. Seleccionar Review + create y después Create.
8. Abrir Keys and Endpoint y copiar los valores necesarios.

La disponibilidad de nuevos recursos, niveles gratuitos y funcionalidades debe comprobarse en la suscripción real.

### 4.3. Arquitectura del laboratorio

```mermaid
flowchart TD
    A[vision.py] --> B[Load config.env]
    B --> C[ImageAnalysisClient]
    K[AzureKeyCredential] --> C
    C --> D[analyze]
    I[PNG image bytes] --> D
    D --> E[CAPTION and TAGS]
    D --> F[OBJECTS]
    D --> G[READ]
    E --> H[Descripción y etiquetas]
    F --> J[Objetos y bounding boxes]
    G --> L[Texto OCR]
```

### 4.4. Estructura y dependencias

```text
lesson6-3/
├── vision.py
├── requirements.txt
├── config.env.example
├── config.env
├── example1.png
├── example2.png
└── example3.png
```

`requirements.txt` del profesor:

```text
azure-ai-vision-imageanalysis>=1.0.0
python-dotenv>=1.0.0
```

`config.env`:

```ini
AZURE_VISION_ENDPOINT=https://your-resource.cognitiveservices.azure.com/
AZURE_VISION_KEY=your-vision-key-here
```

| Componente | Función |
|---|---|
| `ImageAnalysisClient` | Cliente de Azure Vision |
| `AzureKeyCredential` | Encapsula la clave |
| `VisualFeatures` | Define las características solicitadas |
| `load_dotenv()` | Carga configuración desde fichero |
| `open(path, "rb")` | Lee el fichero como bytes |
| `client.analyze()` | Envía la imagen y solicita análisis |

### 4.5. Crear el cliente

```python
import os
from dotenv import load_dotenv
from azure.core.credentials import AzureKeyCredential
from azure.ai.vision.imageanalysis import ImageAnalysisClient
from azure.ai.vision.imageanalysis.models import VisualFeatures

load_dotenv("config.env")
client = ImageAnalysisClient(
    endpoint=os.environ["AZURE_VISION_ENDPOINT"].rstrip("/"),
    credential=AzureKeyCredential(os.environ["AZURE_VISION_KEY"]),
)
```

> [!important] EXAM TIP
> El cliente recibe `endpoint` y `credential`. No se pasa el nombre de un deployment GPT ni se utiliza `chat.completions.create()` para este SDK.

### 4.6. VisualFeatures

| Enum | Resultado |
|---|---|
| `VisualFeatures.CAPTION` | Descripción textual y confianza |
| `VisualFeatures.TAGS` | Etiquetas y confianza |
| `VisualFeatures.OBJECTS` | Objetos detectados y su ubicación |
| `VisualFeatures.READ` | OCR: bloques y líneas de texto |

Se pueden solicitar varias características en la misma llamada, como demuestra CAPTION + TAGS.

### 4.7. Identificar el objeto principal: Caption y Tags

```python
with open("example1.png", "rb") as f:
    image = f.read()

result = client.analyze(
    image_data=image,
    visual_features=[VisualFeatures.CAPTION, VisualFeatures.TAGS],
)

if result.caption is not None:
    print(result.caption.text, result.caption.confidence)

if result.tags is not None:
    for tag in result.tags.list[:5]:
        print(tag.name, tag.confidence)
```

La imagen del curso muestra una manzana sobre madera. En la ejecución del profesor aparecieron etiquetas como fruit (98%), food (94%) y McIntosh apple (93%). Son resultados de esa ejecución, no valores garantizados ni confirmación de la variedad real de la fruta generada.

**Caption** resume la escena en lenguaje natural. **Tags** enumeran conceptos detectados, sin proporcionar por sí mismos su ubicación.

### 4.8. Object detection y bounding boxes

```python
with open("example2.png", "rb") as f:
    image = f.read()

result = client.analyze(
    image_data=image,
    visual_features=[VisualFeatures.OBJECTS],
)

if result.objects is not None:
    for obj in result.objects.list:
        box = obj.bounding_box
        if obj.tags:
            print(obj.tags[0].name, obj.tags[0].confidence)
        print(box.x, box.y, box.width, box.height)
```

La segunda imagen contiene una persona, un portátil, una planta, muebles y otros objetos. El profesor obtiene varios de ellos, no necesariamente todos.

Una bounding box es un rectángulo que delimita aproximadamente el objeto:

```text
(0,0) ────────────────────────────► x
  │
  │       (x,y) ┌──────────────┐
  │             │              │ ↑
  │             │    Objeto    │ height
  │             │              │ ↓
  │             └──────────────┘
  │              ◄── width ──►
  ▼ y
```

| Propiedad | Significado |
|---|---|
| `x` | Posición horizontal de la esquina superior izquierda |
| `y` | Posición vertical de la esquina superior izquierda |
| `width` | Anchura del rectángulo |
| `height` | Altura del rectángulo |

Ejemplo ilustrativo: x=100, y=50, width=200, height=150. La esquina inferior derecha está en (300, 200). Las coordenadas están expresadas en píxeles en este SDK.

> [!important] EXAM TIP
> La clasificación indica qué contiene una imagen. Object detection indica qué objetos aparecen y dónde están. Una bounding box no es una máscara de segmentación.

### 4.9. OCR — Optical Character Recognition

```python
with open("example3.png", "rb") as f:
    image = f.read()

result = client.analyze(
    image_data=image,
    visual_features=[VisualFeatures.READ],
)

if result.read is not None:
    for block in result.read.blocks:
        for line in block.lines:
            print(line.text)
```

La tercera imagen muestra el texto manuscrito o decorativo `Believe in yourself`. El profesor reconoce las palabras, pero no necesariamente en el orden esperado.

> [!note]
> OCR extrae texto visible. No traduce, resume ni interpreta por sí mismo el significado. El orden de lectura puede requerir posprocesamiento en diseños complejos.

### 4.10. Código completo — versión didáctica

Adaptado del archivo `lesson6-3/vision.py` del repositorio del curso. Se mantienen los métodos y estructuras de resultados esenciales; se simplifican las funciones auxiliares y se añaden comprobaciones de resultados vacíos.

```python
import os
from pathlib import Path
from dotenv import load_dotenv
from azure.core.credentials import AzureKeyCredential
from azure.core.exceptions import AzureError
from azure.ai.vision.imageanalysis import ImageAnalysisClient
from azure.ai.vision.imageanalysis.models import VisualFeatures

load_dotenv("config.env")

client = ImageAnalysisClient(
    endpoint=os.environ["AZURE_VISION_ENDPOINT"].rstrip("/"),
    credential=AzureKeyCredential(os.environ["AZURE_VISION_KEY"]),
)


def read_image(path: str) -> bytes:
    return Path(path).read_bytes()


def identify_single_object():
    result = client.analyze(
        image_data=read_image("example1.png"),
        visual_features=[VisualFeatures.CAPTION, VisualFeatures.TAGS],
    )
    if result.caption is not None:
        print(f"Caption: {result.caption.text}")
        print(f"Confidence: {result.caption.confidence:.2f}")
    if result.tags is not None:
        for tag in result.tags.list[:5]:
            print(f"{tag.name}: {tag.confidence:.2f}")


def detect_objects():
    result = client.analyze(
        image_data=read_image("example2.png"),
        visual_features=[VisualFeatures.OBJECTS],
    )
    if result.objects is None or not result.objects.list:
        print("No objects detected.")
        return
    for obj in result.objects.list:
        box = obj.bounding_box
        name = obj.tags[0].name if obj.tags else "object"
        confidence = obj.tags[0].confidence if obj.tags else 0.0
        print(f"{name} ({confidence:.2f}): "
              f"x={box.x}, y={box.y}, "
              f"width={box.width}, height={box.height}")


def extract_text():
    result = client.analyze(
        image_data=read_image("example3.png"),
        visual_features=[VisualFeatures.READ],
    )
    if result.read is None or not result.read.blocks:
        print("No text found.")
        return
    for block in result.read.blocks:
        for line in block.lines:
            print(line.text)


if __name__ == "__main__":
    try:
        identify_single_object()
        detect_objects()
        extract_text()
    except (AzureError, OSError) as exc:
        print(f"Error: {exc}")
        raise SystemExit(1)
```

### 4.11. Instalación y ejecución en macOS/Linux

```bash
git clone https://github.com/gottagetgit/ai901coursedemos.git
cd ai901coursedemos/lesson6-3
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp config.env.example config.env
```

Editar `config.env` con los datos del recurso Azure y ejecutar:

```bash
python vision.py
```

El repositorio contiene las tres imágenes de ejemplo. No es necesario generarlas nuevamente para realizar el laboratorio.

```mermaid
sequenceDiagram
    participant U as User
    participant P as Python app
    participant V as Azure Vision
    U->>P: python vision.py
    P->>P: Load config and image bytes
    P->>V: analyze CAPTION and TAGS
    V-->>P: Caption and tags
    P->>V: analyze OBJECTS
    V-->>P: Objects and bounding boxes
    P->>V: analyze READ
    V-->>P: OCR blocks and lines
    P-->>U: Print results
```

## 5. Comparativa de tecnologías

| Criterio | Modelo multimodal | Modelo generativo de imágenes | Azure Vision Image Analysis |
|---|---|---|---|
| Objetivo | Comprensión visual | Crear contenido visual | Extraer características visuales |
| Entrada | Imagen + texto | Texto; imagen si admite edición | Bytes de imagen |
| Salida | Texto en el ejemplo | Imagen | Datos estructurados |
| Interfaz del curso | Chat Playground | Image Playground | SDK Python |
| Modelo/servicio | GPT-5.2 | MAI-Image | Computer Vision |
| Preguntas abiertas | Sí | No es su objetivo | No es su objetivo |
| Coordenadas de objetos | No garantizadas | No es su objetivo | `bounding_box` |
| OCR | Puede extraer texto | No es su objetivo | `VisualFeatures.READ` |

## 6. Seguridad y troubleshooting

> [!tip] Ampliación técnica
> Estas recomendaciones complementan las notas del profesor.

No incluir claves en el código ni subir `config.env` al repositorio. Usar identidades de Microsoft Entra ID cuando estén soportadas y revisar permisos, requisitos de residencia de datos y tratamiento de imágenes sensibles.

```gitignore
config.env
.env
.venv/
__pycache__/
```

| Problema | Comprobación |
|---|---|
| 401 | Clave, credencial y endpoint |
| 403 | Permisos, acceso de red y restricciones del recurso |
| 404 | Endpoint o ruta incorrecta |
| 429 | Cuotas, capacidad y reintentos con backoff |
| 400 | Formato de imagen, tamaño o característica no admitida |
| FileNotFoundError | Directorio de ejecución y nombre PNG |
| ModuleNotFoundError | Entorno virtual y dependencias |
| Caption no disponible | Disponibilidad regional y características del servicio |
| OCR desordenado | Diseño, orientación y posprocesamiento |
| Aspect ratio incorrecto | Parámetros de dimensiones admitidos por el modelo |

Los scores de confianza no garantizan exactitud. Para casos críticos, validar con ejemplos representativos y revisión humana. No introducir datos personales o imágenes confidenciales sin autorización.

## 7. Cheat sheet

| Concepto | Recordar para AI-901 |
|---|---|
| Multimodal | Más de una modalidad de entrada/salida admitida |
| Model Card | Comprobar capacidades reales |
| Attach Files | Adjuntar imagen al Playground |
| Text-to-image | Generar imágenes a partir de prompts |
| MAI-Image | Familia de modelos de generación visual de Microsoft |
| Aspect ratio | Relación entre anchura y altura |
| Caption | Descripción de la imagen |
| Tags | Etiquetas con confianza |
| Object detection | Objetos y coordenadas |
| OCR | Reconocimiento de texto |
| `ImageAnalysisClient` | Cliente del SDK |
| `AzureKeyCredential` | Autenticación por clave |
| `analyze()` | Método de análisis |
| `image_data` | Bytes de la imagen |
| `visual_features` | Lista de características solicitadas |
| `VisualFeatures.CAPTION` | `result.caption.text` |
| `VisualFeatures.TAGS` | `result.tags.list` |
| `VisualFeatures.OBJECTS` | `result.objects.list` |
| `VisualFeatures.READ` | `result.read.blocks` |
| `bounding_box` | `x`, `y`, `width`, `height` |

## 8. Preguntas tipo examen

Preguntas propias, no preguntas oficiales de Microsoft. Las respuestas se pueden desplegar en Obsidian.

### Question 1

**Which capability must a model support to interpret a photograph in a prompt?**

- A. Image input
- B. Image output only
- C. Speech synthesis
- D. Text embeddings only

> [!success]- Respuesta
> **A. Image input**
>
> Debe aceptar imágenes como entrada; no necesita generarlas.

### Question 2

**Where can you test image prompts without writing code?**

- A. Azure Key Vault
- B. Foundry Chat Playground
- C. Azure Firewall
- D. Python package manager

> [!success]- Respuesta
> **B. Foundry Chat Playground**
>
> El Playground permite adjuntar imágenes a modelos compatibles.

### Question 3

**Which model family is demonstrated for text-to-image generation?**

- A. MAI-Image
- B. Text Analytics
- C. Speech SDK
- D. Azure Key Vault

> [!success]- Respuesta
> **A. MAI-Image**
>
> MAI-Image es la familia generativa visual mostrada.

### Question 4

**Which feature returns a natural language description of an image?**

- A. READ
- B. OBJECTS
- C. CAPTION
- D. TAGS

> [!success]- Respuesta
> **C. CAPTION**
>
> CAPTION devuelve una descripción textual.

### Question 5

**Which feature returns descriptive labels without object coordinates?**

- A. TAGS
- B. READ
- C. OBJECTS
- D. CAPTION

> [!success]- Respuesta
> **A. TAGS**
>
> TAGS devuelve etiquetas y confianza.

### Question 6

**Which feature returns bounding boxes for detected objects?**

- A. CAPTION
- B. READ
- C. TAGS
- D. OBJECTS

> [!success]- Respuesta
> **D. OBJECTS**
>
> OBJECTS localiza los objetos.

### Question 7

**Which VisualFeatures value is used for OCR?**

- A. TEXT
- B. READ
- C. OCR
- D. EXTRACT

> [!success]- Respuesta
> **B. READ**
>
> El enum del SDK utiliza READ.

### Question 8

**Which class is used to access the Image Analysis SDK?**

- A. AIProjectClient
- B. SpeechRecognizer
- C. ImageAnalysisClient
- D. TextAnalyticsClient

> [!success]- Respuesta
> **C. ImageAnalysisClient**
>
> ImageAnalysisClient es el cliente utilizado en el laboratorio.

### Question 9

**Which method analyzes image bytes?**

- A. client.analyze()
- B. client.recognize_entities()
- C. client.responses.create()
- D. client.extract_key_phrases()

> [!success]- Respuesta
> **A. client.analyze()**
>
> analyze recibe image_data y visual_features.

### Question 10

**Which parameter specifies the requested analysis features?**

- A. messages
- B. visual_features
- C. temperature
- D. previous_response_id

> [!success]- Respuesta
> **B. visual_features**
>
> visual_features contiene los valores del enum.

### Question 11

**Which properties describe a bounding box in this SDK?**

- A. name and confidence
- B. latitude and longitude
- C. x, y, width, height
- D. text and language

> [!success]- Respuesta
> **C. x, y, width, height**
>
> Estas cuatro propiedades describen el rectángulo en píxeles.

### Question 12

**How do you access recognized OCR lines?**

- A. result.tags.list
- B. result.caption.text
- C. result.objects.list
- D. result.read.blocks, then block.lines

> [!success]- Respuesta
> **D. result.read.blocks, then block.lines**
>
> OCR organiza el resultado en bloques y líneas.

### Question 13

**Does requesting a 16:9 image in a prompt guarantee exact output dimensions?**

- A. Yes
- B. No
- C. Only for PNG files
- D. Only with OCR

> [!success]- Respuesta
> **B. No**
>
> El modelo puede no respetar la proporción. Deben consultarse los parámetros admitidos.

### Question 14

**Which credential class wraps an Azure API key?**

- A. DefaultImageCredential
- B. AzureKeyCredential
- C. ImageAnalysisClient
- D. VisualFeatures

> [!success]- Respuesta
> **B. AzureKeyCredential**
>
> AzureKeyCredential encapsula la clave.

### Question 15

**Which technology is most directly suited to locating multiple objects with coordinates in the course example?**

- A. Image generation
- B. Speech synthesis
- C. Azure Vision object detection
- D. Key phrase extraction

> [!success]- Respuesta
> **C. Azure Vision object detection**
>
> Object detection devuelve etiquetas y bounding boxes.

## 9. Checklist de estudio

- [ ] Identificar modalidades de entrada y salida de un modelo.
- [ ] Desplegar un modelo multimodal y adjuntar una imagen.
- [ ] Describir una imagen y extraer su texto mediante prompts.
- [ ] Diferenciar OCR de comprensión multimodal.
- [ ] Desplegar un modelo de generación de imágenes.
- [ ] Comparar un prompt simple con otro detallado.
- [ ] Comprender las limitaciones de aspect ratio y edición.
- [ ] Identificar el recurso Computer Vision del curso.
- [ ] Configurar endpoint, clave y dependencias Python.
- [ ] Crear un ImageAnalysisClient.
- [ ] Utilizar analyze() con CAPTION y TAGS.
- [ ] Utilizar OBJECTS y entender bounding boxes.
- [ ] Utilizar READ y recorrer blocks y lines.
- [ ] Diferenciar clasificación, detección y OCR.
- [ ] Revisar el estado de retirada de Image Analysis.
- [ ] Completar las preguntas tipo examen.

## 10. Referencias

### Curso

- [Repositorio AI901CourseDemos](https://github.com/gottagetgit/ai901coursedemos/)
- [Laboratorio lesson6-3](https://github.com/gottagetgit/ai901coursedemos/tree/main/lesson6-3)
- [vision.py](https://github.com/gottagetgit/ai901coursedemos/blob/main/lesson6-3/vision.py)

### Microsoft Learn — ampliación y verificación

- [Guía de estudio AI-901](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-901)
- [Image Analysis SDK overview](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/sdk/overview-sdk)
- [Image Analysis 4.0 Python quickstart](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/quickstarts-sdk/image-analysis-client-library-40?pivots=programming-language-python)
- [Image Analysis migration options](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/migration-options)
- [Deploy and use MAI image models](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/use-foundry-models-mai-image)

> [!note] Alcance
> Documento basado en la transcripción facilitada y contrastado con el código del profesor. Las aclaraciones sobre retirada, dimensiones, derechos y seguridad son ampliaciones identificadas. Los ejemplos se han adaptado para estudiar y no se han ejecutado contra Azure. No se han reproducido las imágenes del curso; están disponibles en su repositorio. Los nombres y opciones del portal pueden cambiar.
