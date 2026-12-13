# OpenAI Agents SDK – Laboratorio 4: Deep Research

> Week 2, Day 4. Proyecto de investigación automatizada mediante cuatro agentes, herramientas alojadas, salidas estructuradas y orquestación mediante código.

[Volver a la ruta de OpenAI Agents SDK](README.md)

## Índice

- [[#1. Objetivos|1. Objetivos]]
- [[#2. Arquitectura y estrategia de orquestación|2. Arquitectura y estrategia de orquestación]]
- [[#3. Preparación del entorno|3. Preparación del entorno]]
  - [[#3.1. Imports|3.1. Imports]]
  - [[#3.2. Variables de entorno|3.2. Variables de entorno]]
  - [[#3.3. Constantes|3.3. Constantes]]
- [[#4. Hosted Tools de OpenAI|4. Hosted Tools de OpenAI]]
  - [[#4.1. Hosted Tools frente a Function Tools|4.1. Hosted Tools frente a Function Tools]]
  - [[#4.2. Coste de las búsquedas|4.2. Coste de las búsquedas]]
- [[#5. Agent 1: Search Agent|5. Agent 1: Search Agent]]
  - [[#5.1. Instrucciones y configuración de la herramienta|5.1. Instrucciones y configuración de la herramienta]]
  - [[#5.2. Creación y ejecución|5.2. Creación y ejecución]]
  - [[#5.3. Observabilidad de la búsqueda|5.3. Observabilidad de la búsqueda]]
- [[#6. Agent 2: Planner Agent|6. Agent 2: Planner Agent]]
  - [[#6.1. Structured Outputs con Pydantic|6.1. Structured Outputs con Pydantic]]
  - [[#6.2. Importancia del orden de los campos|6.2. Importancia del orden de los campos]]
  - [[#6.3. Inspección del JSON Schema|6.3. Inspección del JSON Schema]]
  - [[#6.4. Creación y prueba del Planner Agent|6.4. Creación y prueba del Planner Agent]]
- [[#7. Agent 3: Writer Agent|7. Agent 3: Writer Agent]]
  - [[#7.1. Instrucciones y modelo de datos|7.1. Instrucciones y modelo de datos]]
- [[#8. Agent 4: Email Agent|8. Agent 4: Email Agent]]
  - [[#8.1. Creación de la Function Tool|8.1. Creación de la Function Tool]]
  - [[#8.2. Inspección del esquema de la herramienta|8.2. Inspección del esquema de la herramienta]]
  - [[#8.3. Creación del Email Agent|8.3. Creación del Email Agent]]
- [[#9. Orquestación mediante código|9. Orquestación mediante código]]
  - [[#9.1. Planificar y ejecutar búsquedas|9.1. Planificar y ejecutar búsquedas]]
  - [[#9.2. Redactar y enviar el informe|9.2. Redactar y enviar el informe]]
  - [[#9.3. Ejecución completa|9.3. Ejecución completa]]
  - [[#9.4. Número real de llamadas a Runner|9.4. Número real de llamadas a Runner]]
- [[#10. Observabilidad y validación|10. Observabilidad y validación]]
- [[#11. Buenas prácticas y mejoras técnicas|11. Buenas prácticas y mejoras técnicas]]
- [[#12. Resumen de conceptos|12. Resumen de conceptos]]
- [[#13. Fuentes y alcance|13. Fuentes y alcance]]

## 1. Objetivos

Construir un agente de investigación profunda que transforme una pregunta en un plan de búsquedas web, ejecute las búsquedas, sintetice los resultados en un informe y lo envíe por correo electrónico o mediante Pushover.

El proyecto es aplicable a investigación de mercados, análisis tecnológico, vigilancia competitiva y procesos de investigación internos. Es una implementación didáctica de Deep Research, no una reproducción exacta del producto comercial de OpenAI.

Se recuperan conceptos de los laboratorios anteriores: `Agent`, `Runner.run()`, `@function_tool`, `ModelSettings`, Pydantic, `asyncio.gather()` y tracing. La novedad son las Hosted Tools.


**Diagrama de síntesis**

```mermaid
flowchart LR
    A[Pregunta] --> B[Investigar]
    B --> C[Sintetizar]
    C --> D[Comunicar informe]
    classDef control fill:#e8e4fa,stroke:#7950c9,color:#242038;
    classDef data fill:#e2edfa,stroke:#3978cc,color:#172c47;
    classDef outcome fill:#e2f2e7,stroke:#31945a,color:#163d28;
    class A control;
    class B,C data;
    class D outcome;
```

**Resumen de componentes y responsabilidades**

| Componente | Responsabilidad |
|---|---|
| Deep Research | Transforma una consulta en un informe de investigación. |
| Orquestación mediante código | Coordina las etapas del proceso. |
| Hosted Tools | Permiten incorporar búsquedas web gestionadas por el proveedor. |

## 2. Arquitectura y estrategia de orquestación

Se utiliza orquestación mediante código: Python establece el orden de las etapas y los LLM realizan las tareas semánticas. El instructor prefiere este patrón por su previsibilidad y facilidad de depuración.

| Agente | Responsabilidad | Salida |
|---|---|---|
| Search Agent | Buscar información en Internet y resumirla | Texto |
| Planner Agent | Descomponer la consulta en búsquedas | `WebSearchPlan` |
| Writer Agent | Redactar un informe a partir de los resultados | `ReportData` |
| Email Agent | Preparar y enviar el informe | Resultado del agente y acción externa |

Aunque se define primero el Search Agent, durante el flujo completo se ejecuta primero el Planner Agent.

```mermaid
flowchart TD
    U[Consulta del usuario] --> P[Planner Agent]
    P --> W[WebSearchPlan]
    W --> S1[Search Agent: consulta 1]
    W --> S2[Search Agent: consulta 2]
    W --> SN[Search Agent: consultas restantes]
    S1 --> G[Reunir resultados]
    S2 --> G
    SN --> G
    G --> R[Writer Agent]
    R --> D[ReportData]
    D --> E[Email Agent]
    E --> T[send_email_tool]
    T --> C[SMTP o Pushover]
```

No hay un agente manager que decida todo el flujo. El código decide cuándo planificar, buscar, redactar y enviar. El modelo sí decide el contenido de las búsquedas y del informe. Por tanto, el flujo es más previsible, pero los resultados de los LLM siguen siendo variables.


**Resumen de componentes y responsabilidades**

| Componente | Responsabilidad |
|---|---|
| Planner Agent | Diseña el plan de búsquedas. |
| Search Agent | Ejecuta cada búsqueda y resume los resultados. |
| Writer Agent | Sintetiza los resultados en un informe estructurado. |
| Email Agent | Prepara el correo y solicita su envío. |
| Python | Controla la secuencia y el intercambio de datos. |

## 3. Preparación del entorno

### 3.1. Imports

Código original del notebook (celda 2, numeración desde cero):

```python
from agents import Agent, WebSearchTool, trace, Runner, function_tool
from agents.model_settings import ModelSettings
from pydantic import BaseModel, Field
from dotenv import load_dotenv
import asyncio
from IPython.display import display, Markdown
from messenger import send_email, push
```

`messenger` es un módulo local del repositorio que encapsula las comunicaciones, como en el Lab 3. Debe estar disponible en el entorno de ejecución. `display` y `Markdown` permiten visualizar el resultado en Jupyter.

### 3.2. Variables de entorno

```python
load_dotenv(override=True)
```

El fichero `.env` debe contener las credenciales de OpenAI y las del canal de notificación elegido. No deben incluirse secretos en Git ni en el Markdown. `override=True` permite que los valores de `.env` sustituyan variables existentes.

### 3.3. Constantes

```python
# Constants 

MODEL_NAME = "gpt-5.4-mini"
USE_EMAIL = True
HOW_MANY_SEARCHES = 5
```

| Constante | Función |
|---|---|
| `MODEL_NAME` | Modelo utilizado por los cuatro agentes. |
| `USE_EMAIL` | `True`: correo electrónico; `False`: Pushover. |
| `HOW_MANY_SEARCHES` | Número de búsquedas que se solicita al planificador. |

El instructor propone reducir el modelo o el número de búsquedas para controlar costes. Cambiar de proveedor no es transparente cuando se utilizan Hosted Tools de OpenAI.


**Diagrama de síntesis**

```mermaid
flowchart TD
    A[.env] --> B[load_dotenv]
    B --> C[Credenciales y configuración]
    D[MODEL_NAME] --> E[Cuatro agentes]
    F[HOW_MANY_SEARCHES] --> G[Prompt del Planner]
    H[USE_EMAIL] --> I[Selección SMTP o Pushover]
    C --> E
    C --> I
    classDef control fill:#e8e4fa,stroke:#7950c9,color:#242038;
    classDef data fill:#e2edfa,stroke:#3978cc,color:#172c47;
    classDef outcome fill:#e2f2e7,stroke:#31945a,color:#163d28;
    class A control;
    class B,C,D,E,F,G,H data;
    class I outcome;
```

**Resumen de componentes y responsabilidades**

| Componente | Responsabilidad |
|---|---|
| `load_dotenv(override=True)` | Carga las variables de entorno y sustituye las existentes. |
| `MODEL_NAME` | Identifica el modelo utilizado por los agentes. |
| `HOW_MANY_SEARCHES` | Indica al Planner cuántas búsquedas debe proponer; no impone un límite estricto. |
| `USE_EMAIL` | Selecciona el canal de comunicación. |
| `messenger` | Encapsula las funciones de correo y notificación. |
| `display(Markdown(...))` | Visualiza texto Markdown en Jupyter. |

## 4. Hosted Tools de OpenAI

Son herramientas cuya ejecución está gestionada por OpenAI, en lugar de implementar nosotros toda la lógica como función Python local. Se integran con la API de OpenAI y simplifican la creación de prototipos.

| Hosted Tool | Finalidad |
|---|---|
| `WebSearchTool` | Buscar información en la web. |
| `FileSearchTool` | Recuperar información de vector stores de OpenAI. |
| `CodeInterpreterTool` | Ejecutar código en un entorno aislado gestionado. |
| `HostedMCPTool` | Exponer herramientas de un servidor MCP remoto al modelo. |
| `ImageGenerationTool` | Generar imágenes. |
| `ToolSearchTool` | Cargar herramientas diferidas o espacios de nombres bajo demanda. |

**Matiz:** `HostedMCPTool` no significa necesariamente que el servidor MCP de terceros se ejecute en infraestructura de OpenAI; OpenAI gestiona la interacción con el servidor remoto.

### 4.1. Hosted Tools frente a Function Tools

| Aspecto | Hosted Tool | Function Tool |
|---|---|---|
| Implementación | Gestionada por el proveedor | Código propio o integración externa |
| Ejemplo | `WebSearchTool()` | `send_email_tool` |
| Costes | Según tarifas del proveedor | Según infraestructura y servicios utilizados |
| Portabilidad | Dependiente de API y capacidades compatibles | Mayor control sobre la implementación |
| Operación | Menos infraestructura propia | Mayor responsabilidad operativa |

El instructor favorece las herramientas propias para producción por control de costes y portabilidad. Es una preferencia arquitectónica, no una regla universal: los servicios gestionados pueden ser convenientes también en producción si cumplen los requisitos de seguridad, fiabilidad y coste.

### 4.2. Coste de las búsquedas

El notebook y la transcripción citan un coste orientativo de 0,01 USD por búsqueda web en el momento de la lección. Con cinco búsquedas, suponiendo una operación facturada por cada búsqueda prevista, serían 0,05 USD por investigación y 1 USD por veinte investigaciones, sin contar tokens ni otros cargos. Una llamada al agente puede generar varias búsquedas facturables; el número real puede superar la previsión.

Estas cifras son las del curso, no una verificación de tarifas actuales. Consultar [precios oficiales](https://developers.openai.com/api/docs/pricing) antes de ejecutar el laboratorio. Las alternativas de búsqueda externas también pueden tener costes y límites.


**Diagrama de síntesis**

```mermaid
flowchart TD
    A[Agent / Runner] --> B{Tipo de herramienta}
    B --> C[Hosted Tool]
    B --> D[Function Tool]
    C --> E[API del proveedor]
    D --> F[Función Python propia]
    E --> G[Resultado para el modelo]
    F --> G
    classDef control fill:#e8e4fa,stroke:#7950c9,color:#242038;
    classDef data fill:#e2edfa,stroke:#3978cc,color:#172c47;
    classDef outcome fill:#e2f2e7,stroke:#31945a,color:#163d28;
    class A control;
    class B,C,D,E,F data;
    class G outcome;
```

**Resumen de componentes y responsabilidades**

| Componente | Responsabilidad |
|---|---|
| `WebSearchTool()` | Solicita búsquedas web mediante la API de OpenAI. |
| Hosted Tool | Delega la gestión de la herramienta al proveedor. |
| Function Tool | Expone lógica propia como herramienta del agente. |
| Coste de búsqueda | Depende de las operaciones facturadas, no solo del número de agentes. |

## 5. Agent 1: Search Agent

### 5.1. Instrucciones y configuración de la herramienta

```python
INSTRUCTIONS = """
You are a research assistant. Given a search term, you search the web for that term and 
produce a concise summary of the results. The summary must 2-3 paragraphs and less than 300 words.
Capture the main points and be succinct. Reply only with the summary.
"""
task = "Most popular AI Agent frameworks in 2026"

settings = ModelSettings(tool_choice="required")
tools = [WebSearchTool()]
```

El agente recibe un término de búsqueda y devuelve un resumen de dos o tres párrafos, inferior a 300 palabras. `settings` obliga al modelo a solicitar una herramienta; no garantiza que la búsqueda tenga éxito ni limita el número de llamadas.

A diferencia de `@function_tool`, aquí basta con instanciar `WebSearchTool()` y añadirlo a la lista `tools`.

### 5.2. Creación y ejecución

```python
search_agent = Agent(name="Search Agent", instructions=INSTRUCTIONS, tools=tools, model=MODEL_NAME, model_settings=settings)
```

```python
result = await Runner.run(search_agent, task)
display(Markdown(result.final_output))
```

`result.final_output` contiene texto, no un objeto Pydantic. La primera prueba sirve para comprobar que la búsqueda funciona antes de integrarla en el workflow.

### 5.3. Observabilidad de la búsqueda

En [OpenAI Traces](https://platform.openai.com/traces) se puede inspeccionar la generación y las operaciones de búsqueda. El instructor destaca que la búsqueda alojada aparece integrada en la llamada a Responses API, en lugar de mostrarse exactamente como una función Python local.

En la demostración aparecen varios frameworks; el instructor cuestiona algunas clasificaciones de los resultados. Es un ejemplo de por qué recuperar información no garantiza exactitud ni actualidad. Los nombres citados en el vídeo no constituyen una clasificación verificada en este documento.

```mermaid
sequenceDiagram
    participant R as Runner
    participant L as OpenAI Responses API
    participant W as Hosted Web Search
    R->>L: Consulta y configuración de tools
    L->>W: Búsqueda web
    W-->>L: Resultados
    L-->>R: Resumen
```


**Diagrama de síntesis**

```mermaid
flowchart TD
    A[Consulta de búsqueda] --> B[Search Agent]
    C[ModelSettings: required] --> B
    B --> D[WebSearchTool]
    D --> E[Resultados web]
    E --> B
    B --> F[final_output: texto resumido]
    classDef control fill:#e8e4fa,stroke:#7950c9,color:#242038;
    classDef data fill:#e2edfa,stroke:#3978cc,color:#172c47;
    classDef outcome fill:#e2f2e7,stroke:#31945a,color:#163d28;
    class A control;
    class B,C,D,E data;
    class F outcome;
```

**Resumen de componentes y responsabilidades**

| Componente | Responsabilidad |
|---|---|
| `INSTRUCTIONS` | Define la tarea de búsqueda y el formato deseado del resumen. |
| `ModelSettings(tool_choice="required")` | Obliga a solicitar una herramienta en la decisión correspondiente. |
| `tools=[WebSearchTool()]` | Habilita la búsqueda web alojada. |
| `Runner.run()` | Ejecuta el agente. |
| `result.final_output` | Contiene el resumen textual de la búsqueda. |

## 6. Agent 2: Planner Agent

El esquema del plan aplica las salidas estructuradas con Pydantic introducidas en [el Laboratorio 3](Agentic_AI_Week2_SDK_Lab3_models_outputs_guardrails_sndx_mcp.md), sección «Structured Outputs».

El Planner Agent convierte la pregunta original en una lista de búsquedas complementarias. No realiza por sí mismo las búsquedas web.

### 6.1. Structured Outputs con Pydantic

```python
class WebSearchItem(BaseModel):
    reason: str = Field(description="Your reasoning for why this search is important to the query.")
    query: str = Field(description="The search term to use for the web search.")


class WebSearchPlan(BaseModel):
    searches: list[WebSearchItem] = Field(description="A list of web searches to perform to best answer the query.")
```

| Clase o campo | Significado |
|---|---|
| `WebSearchItem` | Una búsqueda individual. |
| `reason` | Justificación breve de por qué es útil buscar ese tema. |
| `query` | Término concreto para buscar. |
| `WebSearchPlan` | Plan completo de investigación. |
| `searches` | Lista de objetos `WebSearchItem`. |

```mermaid
classDiagram
    class WebSearchPlan {
        +list~WebSearchItem~ searches
    }
    class WebSearchItem {
        +str reason
        +str query
    }
    WebSearchPlan "1" *-- "0..*" WebSearchItem
```

### 6.2. Importancia del orden de los campos

El instructor sitúa `reason` antes de `query` para favorecer que el modelo formule una justificación útil antes de generar la consulta. Si la justificación aparece después, podría limitarse a racionalizar una decisión ya producida.

Es una heurística de diseño de salidas estructuradas, no una garantía de mejor rendimiento. El campo `reason` es una explicación generada para la aplicación, no una inspección fiable del razonamiento interno del modelo. Su utilidad debe evaluarse empíricamente.

### 6.3. Inspección del JSON Schema

```python
WebSearchPlan.model_json_schema()
```

Pydantic genera el esquema de la lista y de los objetos anidados. En el notebook se puede inspeccionar cómo se describen los tipos, propiedades y referencias. El SDK utiliza el esquema para solicitar y validar una respuesta estructurada, según las capacidades del modelo y API.

### 6.4. Creación y prueba del Planner Agent

```python
# See note above about cost of WebSearchTool

INSTRUCTIONS = f"""
You are a research assistant. Given a user query, come up with a set of web searches
to perform to best answer the query. Output {HOW_MANY_SEARCHES} terms to query for.
"""

planner_agent = Agent(name="Planner Agent", instructions=INSTRUCTIONS, model=MODEL_NAME, output_type=WebSearchPlan)
```

```python

result = await Runner.run(planner_agent, task)
result.final_output
```

La salida es un objeto `WebSearchPlan`, no simplemente un texto JSON. Sus elementos se recuperan mediante `result.final_output.searches`. El vídeo muestra como ejemplo una consulta orientada a rankings de frameworks de agentes en 2026.

**Matiz técnico:** `HOW_MANY_SEARCHES` aparece en el prompt, pero el esquema no impone exactamente cinco elementos. El código ejecuta tantas búsquedas como devuelva la lista. Para imponer un límite real de presupuesto habría que validarla explícitamente (no implementado en el notebook).


**Diagrama de síntesis**

```mermaid
flowchart TD
    A[Consulta original] --> B[Planner Agent]
    C[HOW_MANY_SEARCHES] --> B
    D[output_type: WebSearchPlan] --> B
    B --> E[final_output: WebSearchPlan]
    E --> F[searches: lista de WebSearchItem]
    F --> G[reason: justificación]
    F --> H[query: término de búsqueda]
    classDef control fill:#e8e4fa,stroke:#7950c9,color:#242038;
    classDef data fill:#e2edfa,stroke:#3978cc,color:#172c47;
    classDef outcome fill:#e2f2e7,stroke:#31945a,color:#163d28;
    class A control;
    class B,C,D,E,F,G data;
    class H outcome;
```

**Resumen de componentes y responsabilidades**

| Componente | Responsabilidad |
|---|---|
| `BaseModel` | Define los modelos de datos estructurados. |
| `Field(description=...)` | Describe el significado de cada campo. |
| `WebSearchItem` | Agrupa el término de búsqueda y su justificación. |
| `WebSearchPlan` | Contiene la lista de búsquedas. |
| `model_json_schema()` | Permite inspeccionar el esquema generado por Pydantic. |
| `output_type=WebSearchPlan` | Configura la salida estructurada del Planner. |
| `result.final_output.searches` | Accede a las búsquedas que ejecutará Python. |

## 7. Agent 3: Writer Agent

### 7.1. Instrucciones y modelo de datos

```python
INSTRUCTIONS = """
You are a senior researcher tasked with writing a cohesive report for a research query.
You will be provided with the original query, and some research.
Generate a comprehensive report based on the research and the query.
The final output should be in markdown format, and it should be lengthy and detailed. Aim 
for 5-10 pages of content, at least 1000 words.
"""


class ReportData(BaseModel):
    short_summary: str = Field(description="A short 2-3 sentence summary of the findings.")
    markdown_report: str = Field(description="The final report")
    follow_up_questions: list[str] = Field(description="Suggested topics to research further")


writer_agent = Agent(name="Writer Agent", instructions=INSTRUCTIONS, model=MODEL_NAME, output_type=ReportData)
```

| Campo | Función |
|---|---|
| `short_summary` | Resumen ejecutivo de dos o tres frases. |
| `markdown_report` | Informe completo en Markdown. |
| `follow_up_questions` | Preguntas o temas para ampliar la investigación. |

El prompt pide un informe de 5–10 páginas y al menos 1.000 palabras. No es una restricción validada por el esquema. La salida tipada facilita consumir por separado el informe, el resumen y las preguntas de seguimiento.

El notebook no ejecuta una prueba independiente del Writer Agent antes del flujo completo.


**Diagrama de síntesis**

```mermaid
flowchart TD
    A[Consulta original] --> C[Writer Agent]
    B[Resúmenes de búsqueda] --> C
    C --> D[ReportData]
    D --> E[short_summary]
    D --> F[markdown_report]
    D --> G[follow_up_questions]
    classDef control fill:#e8e4fa,stroke:#7950c9,color:#242038;
    classDef data fill:#e2edfa,stroke:#3978cc,color:#172c47;
    classDef outcome fill:#e2f2e7,stroke:#31945a,color:#163d28;
    class A control;
    class C,B,D,E,F data;
    class G outcome;
```

**Resumen de componentes y responsabilidades**

| Componente | Responsabilidad |
|---|---|
| `Writer Agent` | Redacta el informe utilizando la consulta y las búsquedas. |
| `ReportData` | Define la estructura de salida. |
| `short_summary` | Contiene el resumen ejecutivo. |
| `markdown_report` | Contiene el informe completo. |
| `follow_up_questions` | Sugiere investigaciones posteriores. |
| `output_type=ReportData` | Solicita una salida estructurada del escritor. |

## 8. Agent 4: Email Agent

### 8.1. Creación de la Function Tool

```python
@function_tool
def send_email_tool(subject: str, text_body: str, html_body: str) -> str:
    """
    Send out an email with the given subject and body to all sales prospects
    
    Args:
        subject: The subject of the email
        text_body: The body of the email as plain text
        html_body: The HTML body of the email
    """
    if USE_EMAIL:
        send_email(subject, text_body, html_body)
    else:
        push(f"Subject: {subject}\n\n{text_body}")
    return "Email sent successfully"
```

El código original conserva una descripción heredada del proyecto SDR. La función delega el destino y el envío al módulo `messenger`; no recibe una lista de destinatarios como argumento. Con Pushover envía el asunto y el cuerpo de texto, no HTML.

### 8.2. Inspección del esquema de la herramienta

```python
send_email_tool.params_json_schema
```

El decorador crea un objeto `FunctionTool` y un esquema JSON a partir de los type hints y del docstring. El modelo recibe tres parámetros de tipo cadena: asunto, texto plano y HTML.

### 8.3. Creación del Email Agent

```python
INSTRUCTIONS = """
You are provided with a detailed report. Use your tool to send an email, converting the report into
a clean, well presented HTML email with an appropriate subject line.
"""

email_agent = Agent(name="Email Agent", instructions=INSTRUCTIONS, tools=[send_email_tool], model=MODEL_NAME)
```

El agente transforma el informe en un correo legible y dispone de una herramienta local para enviarlo. A diferencia del Search Agent, el código original no utiliza `tool_choice="required"` en este agente. Por tanto, las instrucciones solicitan el envío, pero no lo fuerzan a nivel de configuración.


**Diagrama de síntesis**

```mermaid
flowchart TD
    A[markdown_report] --> B[Email Agent]
    B --> C[Solicitud de send_email_tool]
    C --> D{USE_EMAIL}
    D -->|True| E[send_email: texto y HTML]
    D -->|False| F[push: asunto y texto]
    E --> G[Resultado de la herramienta]
    F --> G
    classDef control fill:#e8e4fa,stroke:#7950c9,color:#242038;
    classDef data fill:#e2edfa,stroke:#3978cc,color:#172c47;
    classDef outcome fill:#e2f2e7,stroke:#31945a,color:#163d28;
    class A control;
    class B,C,D,E,F data;
    class G outcome;
```

El envío depende de que el modelo solicite la herramienta; el diagrama representa ese camino, no una garantía de envío.

**Resumen de componentes y responsabilidades**

| Componente | Responsabilidad |
|---|---|
| `Email Agent` | Prepara el asunto y el contenido del correo. |
| `@function_tool` | Convierte la función Python en herramienta del SDK. |
| `send_email_tool` | Delega la comunicación en el canal configurado. |
| `params_json_schema` | Expone el esquema de argumentos de la herramienta. |
| `USE_EMAIL` | Selecciona correo o Pushover. |
| `send_email()` / `push()` | Realizan la operación externa a través de messenger. |

## 9. Orquestación mediante código

El notebook define cuatro funciones asíncronas. Cada una encapsula la llamada a uno de los cuatro tipos de agentes. La función de planificación también organiza las llamadas concurrentes al Search Agent.

### 9.1. Planificar y ejecutar búsquedas

La ejecución concurrente de las búsquedas aplica el patrón descrito en la [nota de AsyncIO](OpenAI_Agents_SDK_AsyncIO.md).

```python
async def run_searches(query: str):
    print("Planning searches...")
    result = await Runner.run(planner_agent, f"Query: {query}")
    searches = result.final_output.searches
    print(f"Will perform {len(searches)} searches")
    tasks = [search(item) for item in searches]
    results = await asyncio.gather(*tasks)
    print("Finished searching")
    return results


async def search(item: WebSearchItem):
    input_message = f"Search term: {item.query}\nReason for searching: {item.reason}"
    result = await Runner.run(search_agent, input_message)
    return result.final_output
```

`run_searches()` recibe la consulta, invoca el planificador, extrae las búsquedas y crea una coroutine por elemento. `asyncio.gather(*tasks)` las ejecuta concurrentemente y devuelve los resultados en el orden de entrada. `search()` pasa tanto la consulta como su justificación al agente de búsqueda.

La concurrencia permite solapar esperas de red; no implica necesariamente ejecución paralela de CPU. No hay semáforo, reintentos ni gestión individual de fallos en este código.

### 9.2. Redactar y enviar el informe

```python
async def write_report(query: str, search_results: list[str]):
    print("Thinking about report...")
    input_message = f"Original query: {query}\nSummarized search results: {search_results}"
    result = await Runner.run(writer_agent, input_message)
    print("Finished writing report")
    return result.final_output

async def send_report_email(report: ReportData):
    print("Writing email...")
    result = await Runner.run(email_agent, report.markdown_report)
    print("Email sent")
    return result.final_output
```

El Writer Agent recibe la pregunta original junto con los resúmenes de búsqueda. El Email Agent recibe únicamente `report.markdown_report`; los otros campos no se envían explícitamente en esta llamada.

`print("Email sent")` indica que la llamada al agente terminó, pero no es una comprobación independiente de entrega. Es necesario verificar la invocación de la herramienta y el resultado del servicio.

### 9.3. Ejecución completa

```python
query ="Most popular AI Agent frameworks in 2026"

with trace("Research trace"):
    print("Starting research...")
    search_results = await run_searches(query)
    report = await write_report(query, search_results)
    await send_report_email(report)  
    print("Hooray!")
```

Este es el punto de entrada del notebook. El `with trace()` engloba todo el proceso. Las etapas se ejecutan secuencialmente, salvo las búsquedas concurrentes.

### 9.4. Número real de llamadas a Runner

| Etapa | Llamadas a `Runner.run()` |
|---|---:|
| Planificación | 1 |
| Búsqueda | N |
| Redacción | 1 |
| Envío | 1 |
| Total | N + 3 |

Con cinco búsquedas se producen ocho invocaciones a `Runner.run()` en el flujo completo. Las pruebas independientes del Search Agent y Planner Agent son adicionales. Cada ejecución puede contener varias llamadas al modelo o herramientas; no hay una equivalencia obligatoria entre llamadas al Runner, llamadas al LLM y operaciones facturadas.

La expresión «cuatro llamadas» del instructor describe las cuatro funciones o tipos de agente, no el número total efectivo de invocaciones con cinco búsquedas.

```mermaid
sequenceDiagram
    participant P as Python
    participant PL as Planner Agent
    participant S as Search Agent
    participant W as Writer Agent
    participant E as Email Agent
    participant T as send_email_tool
    P->>PL: Consulta original
    PL-->>P: WebSearchPlan
    par Búsqueda 1
        P->>S: WebSearchItem 1
        S-->>P: Resumen 1
    and Búsqueda 2
        P->>S: WebSearchItem 2
        S-->>P: Resumen 2
    and Búsquedas restantes
        P->>S: WebSearchItem N
        S-->>P: Resúmenes restantes
    end
    P->>W: Consulta y resúmenes
    W-->>P: ReportData
    P->>E: markdown_report
    E->>T: Asunto, texto y HTML
    T-->>E: Resultado de herramienta
    E-->>P: Respuesta final
```


**Diagrama de síntesis**

```mermaid
flowchart TD
    A[run_searches] --> B[Runner: Planner, 1 llamada]
    B --> C[Crear N coroutines search]
    C --> D[asyncio.gather]
    D --> E[Runner: Search, N llamadas]
    E --> F[Lista de resúmenes]
    F --> G[write_report: 1 llamada]
    G --> H[ReportData]
    H --> I[send_report_email: 1 llamada]
    I --> J[Total: N + 3 llamadas al Runner]
    classDef control fill:#e8e4fa,stroke:#7950c9,color:#242038;
    classDef data fill:#e2edfa,stroke:#3978cc,color:#172c47;
    classDef outcome fill:#e2f2e7,stroke:#31945a,color:#163d28;
    class A control;
    class B,C,D,E,F,G,H,I data;
    class J outcome;
```

**Resumen de componentes y responsabilidades**

| Componente | Responsabilidad |
|---|---|
| `run_searches(query)` | Planifica y coordina las búsquedas. |
| `search(item)` | Ejecuta una búsqueda y devuelve su resumen. |
| `asyncio.gather(*tasks)` | Ejecuta las coroutines concurrentemente y reúne los resultados en orden de entrada. |
| `write_report()` | Invoca al Writer con la consulta y los resúmenes. |
| `send_report_email()` | Entrega markdown_report al Email Agent. |
| `with trace(...)` | Agrupa el workflow completo para su inspección. |
| `N + 3` | Número de invocaciones al Runner en el flujo, si se completan todas las etapas. |

## 10. Observabilidad y validación

Portal: [OpenAI Traces](https://platform.openai.com/traces).

Comprobar el flujo `Research trace`: planificación, número de búsquedas, solapamiento temporal de las llamadas concurrentes, resultados de búsqueda, salida estructurada del escritor, llamada a `send_email_tool` y resultado de la comunicación.

La traza ayuda a depurar el proceso, pero no certifica la calidad de las fuentes, la exactitud del informe ni la entrega del correo. La transcripción facilitada termina antes de mostrar la ejecución integral; esta parte se documenta a partir del notebook, sin inventar resultados de ejecución.


**Diagrama de síntesis**

```mermaid
flowchart TD
    A[Research trace] --> B[Plan y número de búsquedas]
    A --> C[Tiempos y concurrencia]
    A --> D[Salida del Writer]
    A --> E[Invocación de herramienta]
    D --> F[Revisión independiente de calidad]
    E --> G[Verificación externa de entrega]
    classDef control fill:#e8e4fa,stroke:#7950c9,color:#242038;
    classDef data fill:#e2edfa,stroke:#3978cc,color:#172c47;
    classDef outcome fill:#e2f2e7,stroke:#31945a,color:#163d28;
    class A control;
    class B,C,D,E,F data;
    class G outcome;
```

**Resumen de componentes y responsabilidades**

| Componente | Responsabilidad |
|---|---|
| `trace("Research trace")` | Agrupa las operaciones del workflow. |
| OpenAI Traces | Permite revisar llamadas, argumentos, resultados y tiempos. |
| Validación del informe | Comprueba calidad y exactitud de manera independiente. |
| Validación de entrega | Comprueba el resultado real del canal externo. |

## 11. Buenas prácticas y mejoras técnicas

Estas recomendaciones son explicaciones adicionales, no modificaciones del código original:

- Establecer límites de búsquedas, concurrencia, tokens y coste; validar el tamaño real del plan.
- Añadir tratamiento de errores, reintentos limitados y timeouts en las integraciones externas.
- Conservar URLs, fechas y evidencias de las fuentes en las salidas estructuradas para que el informe sea auditable. El ejemplo original solo transmite resúmenes textuales.
- Tratar el contenido web como datos no confiables y prevenir prompt injection; no permitir que una página determine destinos de correo o permisos.
- Revisar y aprobar informes sensibles antes de enviarlos; comprobar destinatarios e impedir duplicados.
- Verificar el estado real de SMTP o Pushover. La cadena de éxito de la herramienta no sustituye una confirmación de entrega.
- Evaluar precisión, cobertura de fuentes, latencia y coste frente a un conjunto de preguntas de prueba.

El instructor propone como ejercicio reimplementar la orquestación mediante Agents as Tools. Una arquitectura con un manager que decide qué investigar puede ser más flexible, pero requiere controles adicionales para mantener cobertura, límites y previsibilidad. No se incluye código alternativo porque no forma parte del notebook de este laboratorio.


**Diagrama de síntesis: propuesta para producción (no implementada en el notebook)**

```mermaid
flowchart TD
    A[Consulta] --> B[Validar presupuesto y plan]
    B --> C[Búsquedas con límites]
    C --> D[Revisar fuentes y evidencias]
    D --> E[Generar informe]
    E --> F{Aprobación cuando proceda}
    F -->|Aprobado| G[Enviar sin duplicados]
    F -->|Rechazado| H[Revisar informe]
    G --> I[Verificar entrega]
    classDef control fill:#e8e4fa,stroke:#7950c9,color:#242038;
    classDef data fill:#e2edfa,stroke:#3978cc,color:#172c47;
    classDef outcome fill:#e2f2e7,stroke:#31945a,color:#163d28;
    class A control;
    class B,C,D,E,F,G,H data;
    class I outcome;
```

**Resumen de componentes y responsabilidades**

| Componente | Responsabilidad |
|---|---|
| Límites de presupuesto | Controlan búsquedas, tokens y concurrencia. |
| Reintentos y timeouts | Acotan fallos y esperas en integraciones. |
| Evidencias y URLs | Facilitan auditar las fuentes. |
| Validación previa al envío | Reduce acciones externas no deseadas. |
| Idempotencia | Ayuda a impedir envíos duplicados. |
| Evaluación | Mide precisión, cobertura, latencia y coste. |

## 12. Resumen de conceptos

| Concepto | Definición |
|---|---|
| Deep Research | Workflow que planifica, recupera y sintetiza información. |
| Hosted Tool | Herramienta ejecutada o gestionada mediante la infraestructura del proveedor. |
| `WebSearchTool` | Herramienta de búsqueda web de OpenAI. |
| `ModelSettings(tool_choice="required")` | Obliga a solicitar una herramienta en la generación correspondiente. |
| `WebSearchItem` | Consulta web con justificación. |
| `WebSearchPlan` | Lista de búsquedas planificadas. |
| `ReportData` | Objeto con resumen, informe y preguntas de seguimiento. |
| `output_type` | Tipo de salida estructurada que se solicita al agente. |
| `asyncio.gather()` | Ejecuta coroutines concurrentemente y reúne resultados. |
| `@function_tool` | Convierte una función Python en herramienta del SDK. |
| `trace()` | Agrupa operaciones para observabilidad. |
| Orquestación mediante código | La aplicación establece el flujo de ejecución. |

## 13. Fuentes y alcance

- [Notebook original: 4_lab4.ipynb](https://github.com/ed-donner/agents/blob/main/2_openai/4_lab4.ipynb), rama `main`, SHA del blob consultado: `b3e814b1e2698edc312402791a26784d4ce4ea86`.
- Transcripciones facilitadas por el usuario: introducción y arquitectura, Hosted Tools, Search Agent, Planner Agent, Writer Agent y Email Agent.
- [Documentación de Hosted Tools](https://openai.github.io/openai-agents-python/tools/#hosted-tools).
- [Precios oficiales de API](https://developers.openai.com/api/docs/pricing).

Los bloques Python reproducen las 17 celdas de código del notebook consultado, manteniendo nombres, comentarios y prompts en inglés. Las explicaciones en castellano y los diagramas Mermaid son material didáctico añadido. El módulo externo `messenger.py` no se reproduce ni se ha inspeccionado en esta revisión.

No se ha ejecutado el notebook, realizado búsquedas de pago, enviado correos ni comprobado la compatibilidad con una versión instalada del SDK. La comprobación de sintaxis es estática y admite `await` a nivel superior, propio de Jupyter. Las tarifas citadas proceden de la lección y no se han verificado como actuales.
