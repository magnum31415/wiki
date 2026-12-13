# OpenAI Agents SDK – Laboratorio 3: modelos, Structured Outputs, Guardrails, Sandbox y MCP

Semana 2, día 3. Código del notebook de Ed Donner y explicaciones en castellano basadas en las tres transcripciones. Los bloques Python del laboratorio se mantienen en inglés y en el orden original.

[Volver a la ruta de OpenAI Agents SDK](README.md)

## Índice

- [[#1. Objetivos y repaso|1. Objetivos y repaso]]
- [[#2. Preparación del entorno|2. Preparación del entorno]]
  - [[#2.1. Imports y variables de entorno|2.1. Imports y variables de entorno]]
  - [[#2.2. Comprobación de API Keys|2.2. Comprobación de API Keys]]
- [[#3. Utilizar modelos de otros proveedores|3. Utilizar modelos de otros proveedores]]
  - [[#3.1. Paso 1: Base URL compatible con OpenAI|3.1. Paso 1: Base URL compatible con OpenAI]]
  - [[#3.2. Paso 2: Crear clientes asíncronos|3.2. Paso 2: Crear clientes asíncronos]]
  - [[#3.3. Paso 3: Crear objetos de modelo|3.3. Paso 3: Crear objetos de modelo]]
  - [[#3.4. Creación de agentes multimodelo|3.4. Creación de agentes multimodelo]]
- [[#4. Proyecto SDR multimodelo|4. Proyecto SDR multimodelo]]
  - [[#4.1. Agents as Tools|4.1. Agents as Tools]]
  - [[#4.2. Comunicaciones mediante messenger.py|4.2. Comunicaciones mediante messenger.py]]
  - [[#4.3. Herramienta de envío|4.3. Herramienta de envío]]
  - [[#4.4. Sales Manager|4.4. Sales Manager]]
  - [[#4.5. Ejecución y trazas|4.5. Ejecución y trazas]]
- [[#5. Structured Outputs|5. Structured Outputs]]
  - [[#5.1. Pydantic y BaseModel|5.1. Pydantic y BaseModel]]
  - [[#5.2. Ejemplo de correo y agente Checker|5.2. Ejemplo de correo y agente Checker]]
  - [[#5.3. Constrained Decoding|5.3. Constrained Decoding]]
- [[#6. Guardrails|6. Guardrails]]
  - [[#6.1. Tipos y ámbito de ejecución|6.1. Tipos y ámbito de ejecución]]
  - [[#6.2. Tripwire y GuardrailFunctionOutput|6.2. Tripwire y GuardrailFunctionOutput]]
  - [[#6.3. Agente Cowboy con output guardrail|6.3. Agente Cowboy con output guardrail]]
  - [[#6.4. Alternativa: controles explícitos mediante código|6.4. Alternativa: controles explícitos mediante código]]
  - [[#6.5. Comparativa y buenas prácticas|6.5. Comparativa y buenas prácticas]]
- [[#7. Sandbox Agents (opcional)|7. Sandbox Agents (opcional)]]
  - [[#7.1. Imports y directorios|7.1. Imports y directorios]]
  - [[#7.2. Instrucciones del agente ingeniero|7.2. Instrucciones del agente ingeniero]]
  - [[#7.3. Manifest y Capabilities|7.3. Manifest y Capabilities]]
  - [[#7.4. SandboxRunConfig y SandboxAgent|7.4. SandboxRunConfig y SandboxAgent]]
  - [[#7.5. Ejecución y análisis del bug|7.5. Ejecución y análisis del bug]]
- [[#8. MCP: Model Context Protocol (opcional)|8. MCP: Model Context Protocol (opcional)]]
  - [[#8.1. Caso base sin MCP|8.1. Caso base sin MCP]]
  - [[#8.2. Conexión al servidor Context7|8.2. Conexión al servidor Context7]]
  - [[#8.3. Flujo de consulta y tracing|8.3. Flujo de consulta y tracing]]
- [[#9. Ejercicios propuestos|9. Ejercicios propuestos]]
- [[#10. Resumen de conceptos|10. Resumen de conceptos]]
- [[#11. Fuentes y alcance|11. Fuentes y alcance]]

## 1. Objetivos y repaso

El laboratorio profundiza en cinco temas: proveedores de modelos alternativos, salidas estructuradas, guardrails, Sandbox Agents y MCP. Los dos últimos son ejercicios opcionales.

| Orquestación | Control del flujo | Característica |
|---|---|---|
| Mediante código | Python, varias llamadas a `Runner.run()` | Flujo explícito y previsible |
| Agents as Tools | LLM, agentes expuestos mediante `as_tool()` | El control retorna al agente que llama |
| Handoffs | LLM, transferencia a otro agente | El agente receptor asume el control |

El instructor prefiere código para procesos que requieren previsibilidad y herramientas para tareas autónomas. Su opinión crítica sobre handoffs y guardrails nativos es una preferencia arquitectónica, no una prohibición técnica.

**Resumen del apartado**

| Componente | Responsabilidad |
|---|---|
| `Runner.run()` | Ejecuta un agente; el código puede controlar la secuencia de ejecuciones. |
| `as_tool()` | Expone un agente como herramienta y devuelve el resultado al agente que lo invoca. |
| `handoffs` | Permite transferir el control a otro agente. |

## 2. Preparación del entorno

### Diagrama resumen del apartado

```mermaid
flowchart TD
    A[.env] --> B[load_dotenv override=True]
    B --> C[Variables de entorno]
    C --> D[Comprobación de API Keys]
    D --> E[SDK listo para ejecutarse]
```

### 2.1. Imports y variables de entorno

Código original:

```python
from dotenv import load_dotenv
from openai import AsyncOpenAI
from agents import Agent, Runner, trace, function_tool, OpenAIChatCompletionsModel, output_guardrail, GuardrailFunctionOutput
import os
from pydantic import BaseModel, Field
```

```python
load_dotenv(override=True)
```

`override=True` permite que los valores de `.env` sustituyan variables existentes. El notebook presupone las dependencias del repositorio y un entorno Jupyter con soporte para `await` a nivel superior.

### 2.2. Comprobación de API Keys

```python
openai_api_key = os.getenv('OPENAI_API_KEY')
google_api_key = os.getenv('GOOGLE_API_KEY')
openrouter_api_key = os.getenv('OPENROUTER_API_KEY')
groq_api_key = os.getenv('GROQ_API_KEY')

if openai_api_key:
    print(f"OpenAI API Key exists and begins {openai_api_key[:8]}")
else:
    print("OpenAI API Key not set")

if google_api_key:
    print(f"Google API Key exists and begins {google_api_key[:2]}")
else:
    print("Google API Key not set (and this is optional)")

if  openrouter_api_key:
    print(f"OpenRouter API Key exists and begins {openrouter_api_key[:6]}")
else:
    print("OpenRouter API Key not set (and this is optional)")

if groq_api_key:
    print(f"Groq API Key exists and begins {groq_api_key[:4]}")
else:
    print("Groq API Key not set (and this is optional)")
```

Las claves de los proveedores alternativos son opcionales para seguir la explicación, pero necesarias si se ejecutan las celdas que usan esos proveedores. El código original imprime prefijos; como buena práctica adicional, evitar registrar incluso fragmentos de credenciales en producción.

**Resumen del apartado**

| Componente | Responsabilidad |
|---|---|
| `load_dotenv(override=True)` | Carga las variables de `.env`, sustituyendo las existentes. |
| `os.getenv()` | Recupera una variable de entorno, como una clave API. |
| `AsyncOpenAI` | Cliente asíncrono para comunicarse con una API compatible. |
| `BaseModel` y `Field` | Definen y describen modelos de datos Pydantic. |
| `Agent`, `Runner` y `trace` | Definen agentes, gestionan su ejecución y registran trazas. |

## 3. Utilizar modelos de otros proveedores

### Diagrama resumen del apartado

```mermaid
flowchart TD
    A[Base URL compatible] --> B[AsyncOpenAI]
    B --> C[OpenAIChatCompletionsModel]
    C --> D[Agent]
    D --> E[Runner.run]
    E --> F[Proveedor remoto]
```

En el laboratorio anterior se usaban tres agentes con diferentes estilos y el mismo modelo. Ahora los tres comparten las instrucciones y utilizan modelos distintos.

```python
instructions = """
You are a sales agent working for ComplAI, 
a company that provides a SaaS tool for ensuring SOC2 compliance and preparing for audits, powered by AI.
You write compelling sales emails that are likely to get a response.
"""
```

### 3.1. Paso 1: Base URL compatible con OpenAI

```python
GEMINI_BASE_URL = "https://generativelanguage.googleapis.com/v1beta/openai/"
OPENROUTER_BASE_URL = "https://openrouter.ai/api/v1"
GROQ_BASE_URL = "https://api.groq.com/openai/v1"
```

La compatibilidad con la API de OpenAI permite reutilizar su cliente para proveedores distintos. Groq (con q) es el proveedor de inferencia del ejemplo, no Grok de xAI. OpenRouter funciona como intermediario para acceder a modelos de distintos proveedores. La guía 9 del curso recoge configuraciones adicionales.

### 3.2. Paso 2: Crear clientes asíncronos

```python
gemini_client = AsyncOpenAI(base_url=GEMINI_BASE_URL, api_key=google_api_key)
openrouter_client = AsyncOpenAI(base_url=OPENROUTER_BASE_URL, api_key=openrouter_api_key)
groq_client = AsyncOpenAI(base_url=GROQ_BASE_URL, api_key=groq_api_key)
```

`AsyncOpenAI` es el cliente asíncrono de la biblioteca OpenAI. Cada instancia tiene su endpoint y su clave. No es el agente ni el modelo: es el componente encargado de comunicarse con el servicio remoto.

### 3.3. Paso 3: Crear objetos de modelo

```python
gemini_model = OpenAIChatCompletionsModel(model="gemini-3.1-flash-lite", openai_client=gemini_client)
kimi_model = OpenAIChatCompletionsModel(model="moonshotai/kimi-k2.6", openai_client=openrouter_client)
oss_model = OpenAIChatCompletionsModel(model="openai/gpt-oss-120b", openai_client=groq_client)
```

| Objeto | Modelo del notebook | Proveedor de acceso |
|---|---|---|
| `gemini_model` | `gemini-3.1-flash-lite` | Google |
| `kimi_model` | `moonshotai/kimi-k2.6` | OpenRouter |
| `oss_model` | `openai/gpt-oss-120b` | Groq |

`OpenAIChatCompletionsModel` adapta el cliente compatible al SDK de agentes. Los identificadores son los de la versión consultada del notebook; no se ha verificado su disponibilidad o precio actual.

### 3.4. Creación de agentes multimodelo

```python
sales_agent1 = Agent(name="Gemini Sales Agent", instructions=instructions, model=gemini_model)
sales_agent2 = Agent(name="Kimi Sales Agent", instructions=instructions, model=kimi_model)
sales_agent3 = Agent(name="GPT-OSS Sales Agent",instructions=instructions, model=oss_model)
```

Si se pasa una cadena como `model="gpt-5.4-mini"`, se utiliza la configuración de proveedor predeterminada del SDK (OpenAI en este laboratorio). Si se pasa un objeto de modelo, se utiliza la configuración de ese objeto. La transcripción también menciona LiteLLM y AnyLLM como integraciones alternativas, sin desarrollarlas.

```mermaid
flowchart TD
    A[Agent] --> B[OpenAIChatCompletionsModel]
    B --> C[AsyncOpenAI]
    C --> D[Base URL y API Key]
    D --> E[Proveedor remoto]
```

**Resumen del apartado**

| Componente | Responsabilidad |
|---|---|
| `base_url` | Identifica el endpoint del proveedor. |
| `api_key` | Proporciona las credenciales de acceso al proveedor. |
| `AsyncOpenAI` | Configura el cliente asíncrono de comunicación. |
| `OpenAIChatCompletionsModel` | Adapta un modelo y su cliente al SDK de agentes. |
| `Agent(model=...)` | Asocia el modelo seleccionado al agente. |

## 4. Proyecto SDR multimodelo

### Diagrama resumen del apartado

```mermaid
flowchart TD
    A[Sales Manager] --> B[Gemini Sales Agent]
    A --> C[Kimi Sales Agent]
    A --> D[GPT-OSS Sales Agent]
    B --> E[Evaluación]
    C --> E
    D --> E
    E --> F[send_email_tool]
    F --> G[SMTP o Pushover]
```

### 4.1. Agents as Tools

```python
description = "Use this tool to write a sales email. In the input, just instruct it to write a sales email."

tool1 = sales_agent1.as_tool(tool_name="sales_agent1", tool_description=description)
tool2 = sales_agent2.as_tool(tool_name="sales_agent2", tool_description=description)
tool3 = sales_agent3.as_tool(tool_name="sales_agent3", tool_description=description)
```

`as_tool()` genera el adaptador necesario para que otro agente invoque un SDR como herramienta y reciba su respuesta. Los nombres de las herramientas no contienen espacios.

### 4.2. Comunicaciones mediante messenger.py

Para revisar el flujo original de comunicaciones del proyecto SDR, consulta [el Laboratorio 2](Agentic_AI_Week2_SDK_Lab2_SDR_Orquestacion.md), sección «Envío de correo y alternativa Pushover».

```python
from messenger import send_email, push

USE_EMAIL = True

def send_message(subject, text_body, html_body):
    if USE_EMAIL:
        send_email(subject, text_body, html_body)
    else:
        push(f"Subject: {subject}\n\n{text_body}")
```

El notebook reutiliza la lógica de comunicaciones del laboratorio 2, extraída al módulo `messenger.py`. `USE_EMAIL = True` selecciona correo; `False` selecciona Pushover. La finalidad es enviar mensajes de prueba, no ejecutar una campaña comercial. La implementación del módulo se encuentra fuera de este notebook y no se reproduce aquí.

Prueba original (produce un envío real si está configurado):

```python
send_message("Yet another test", "Hooray!", "<html><body><h1>Hooray!</h1></body></html>")
```

### 4.3. Herramienta de envío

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
    send_message(subject, text_body, html_body)
    return "Email sent successfully"
```

El decorador convierte la función en herramienta y utiliza las anotaciones y docstring para describir sus parámetros. El instructor señala que corrigió una versión anterior que llamaba directamente a `send_email()` y omitía el fallback. Aquí se llama a `send_message()`. La cadena de éxito no demuestra por sí misma la entrega del correo; depende de cómo se gestionen los errores en el módulo.

```python
tools = [tool1, tool2, tool3, send_email_tool]
```

### 4.4. Sales Manager

```python
instructions = """
You are a Sales Manager at ComplAI. Your goal is to find the single best cold sales email using the sales_agent tools.
"""

task = """
Follow these steps:

1. Generate Drafts: Use each of the three sales_agent tools to generate different email drafts.
Just instruct each to write a sales email; no further details are needed.
Do not proceed until all three drafts are ready, one from each tool.
 
2. Evaluate and Select: Review the drafts and choose the single best email using your judgment of which one is most effective.
 
3. Use your tool to send the best email (and only the best email) to the user. Only send 1 email.
"""

sales_manager = Agent(name="Sales Manager", instructions=instructions, tools=tools, model="gpt-5.4-mini")
```

El manager utiliza OpenAI directamente; los redactores utilizan objetos de modelo. La variable `instructions` se reasigna en este punto, detalle relevante para el ejemplo Cowboy posterior. La selección y el envío se solicitan mediante lenguaje natural; no existe una garantía programática de exactamente un envío.

### 4.5. Ejecución y trazas

```python
with trace("Sales Manager across different models"):
    result = await Runner.run(sales_manager, task)
print(result.final_output)
```

```mermaid
flowchart TD
    M[Sales Manager GPT-5.4-mini] --> A[Gemini tool]
    M --> B[Kimi tool]
    M --> C[GPT-OSS tool]
    A --> E[Evaluación por Sales Manager]
    B --> E
    C --> E
    E --> F[send_email_tool]
    F --> G[SMTP o Pushover]
```

En [OpenAI Traces](https://platform.openai.com/traces) se comprueban las llamadas, la concurrencia, los argumentos y el resultado del envío.

| Medición de la demostración | Resultado observado |
|---|---|
| Flujo total | Aproximadamente 77 segundos |
| Gemini | 1,99 segundos |
| GPT-OSS en Groq | Menos de 1,5 segundos |
| Kimi | Consumió la mayor parte del tiempo; su borrador fue seleccionado |

No es un benchmark ni prueba de superioridad general de Kimi. El criterio fue la selección del manager, no conversiones comerciales reales. La concurrencia depende de las decisiones del modelo y del runtime.

**Resumen del apartado**

| Componente | Responsabilidad |
|---|---|
| `sales_agent1`, `sales_agent2`, `sales_agent3` | Generan borradores con diferentes modelos. |
| `as_tool()` | Expone los agentes redactores como herramientas. |
| `send_message()` | Selecciona el canal de comunicación según `USE_EMAIL`. |
| `@function_tool` | Expone la función de envío al agente. |
| `sales_manager` | Coordina los redactores, selecciona el correo y solicita su envío. |
| `Runner.run()` | Ejecuta el flujo del manager. |
| `trace()` | Agrupa las operaciones para su inspección. |

## 5. Structured Outputs

### Diagrama resumen del apartado

```mermaid
flowchart TD
    A[Clase Pydantic] --> B[JSON Schema]
    B --> C[output_type del Agent]
    C --> D[Runner.run]
    D --> E[LLM]
    E --> F[Salida estructurada]
    F --> G[result.final_output]
```

Una salida estructurada permite que la aplicación obtenga un objeto con campos definidos en vez de interpretar texto libre. El modelo produce una representación estructurada y el SDK la transforma en un objeto Python validado. El esquema se comunica al modelo mediante los mecanismos de la API; la explicación del curso lo simplifica como JSON e instrucciones en el prompt.

### 5.1. Pydantic y BaseModel

Pydantic permite definir tipos, generar JSON Schema y validar datos. `Field(description=...)` añade significado semántico al campo para orientar al modelo.

```python
class EmailReview(BaseModel):
    is_professional: bool = Field(description="Whether the email is professional and appropriate")
    number_of_sentences: int = Field(description="The number of sentences in the body of the email, not including the greeting and signature")
    contains_placeholders: bool = Field(description="Whether the email contains placeholders for personalization")
```

| Campo | Tipo | Significado |
|---|---|---|
| `is_professional` | `bool` | Correo profesional y apropiado |
| `number_of_sentences` | `int` | Frases del cuerpo, sin saludo ni firma |
| `contains_placeholders` | `bool` | Presencia de marcadores de personalización |

```python
EmailReview.model_json_schema()
```

Este método muestra el esquema de la clase: propiedades, tipos, descripciones y campos requeridos. No es necesario escribir a mano el esquema.

### 5.2. Ejemplo de correo y agente Checker

```python
email = """
Hi [first_name],

I'm hitting you up to see if you'd like to buy our product. It's really great. You'll miss out if you don't buy it.

Laters.

Ed
"""
```

```python
checker = Agent(name="Checker", instructions="You review potential sales emails", model="gpt-5.4-mini", output_type=EmailReview)
result = await Runner.run(checker, email)
```

El parámetro `output_type=EmailReview` indica el tipo de salida esperado. La clase, no una instancia, se pasa al agente.

```python
review = result.final_output
review
```

```python
review.is_professional
```

Resultado observado por el instructor: `is_professional=False`, `number_of_sentences=3`, `contains_placeholders=True`. La aplicación puede decidir a partir de esos atributos sin tener que interpretar una explicación en lenguaje natural. El resultado concreto puede variar.

```mermaid
flowchart TD
    A[Clase Pydantic EmailReview] --> B[JSON Schema]
    B --> C[Modelo LLM]
    C --> D[Salida JSON]
    D --> E[Validación y objeto Python]
    E --> F[Decisión mediante código]
```

### 5.3. Constrained Decoding

En proveedores que implementan decodificación restringida, durante la generación se excluyen tokens incompatibles con la estructura requerida. Así se reduce el riesgo de producir JSON que no cumpla el esquema. No todos los proveedores o modelos soportan la misma modalidad de Structured Outputs.

| Validación estructural | Validación semántica |
|---|---|
| Comprueba tipos y forma de la respuesta | Comprueba si lo afirmado es correcto |
| Puede garantizarse bajo determinadas condiciones del proveedor | No se garantiza por usar JSON Schema |

Un booleano válido puede contener una clasificación incorrecta. También pueden existir rechazos, errores o respuestas incompletas. El instructor aconseja esquemas sencillos y poco anidados, y transformar posteriormente los objetos mediante código. Para recuentos exactos suele ser preferible lógica determinista cuando resulte posible.

**Resumen del apartado**

| Componente | Responsabilidad |
|---|---|
| `BaseModel` | Define la estructura del modelo de datos. |
| `Field(description=...)` | Añade una descripción semántica al campo; no garantiza la veracidad. |
| `model_json_schema()` | Genera el JSON Schema del modelo Pydantic. |
| `output_type=EmailReview` | Especifica el tipo de salida esperado del agente Checker. |
| `result.final_output` | Contiene el objeto Pydantic resultante de una ejecución correcta. |
| Constrained Decoding | Restringe la generación a continuaciones compatibles con el esquema cuando el proveedor lo soporta. |
| Validación semántica | Comprueba el contenido; no queda garantizada por la validez estructural. |

## 6. Guardrails

### Diagrama resumen del apartado

```mermaid
flowchart TD
    A[Entrada] --> B[Input Guardrail]
    B --> C[Agent / Tools]
    C --> D[Salida final]
    D --> E[Output Guardrail]
    E --> F{Tripwire?}
    F -->|No| G[Resultado aceptado]
    F -->|Sí| H[Excepción / bloqueo]
```

Son controles para evitar entradas, salidas o acciones de herramientas no deseadas. Pueden implementarse con lógica Python, llamadas a LLM o una combinación. El instructor considera esenciales estos controles, pero prefiere implementarlos explícitamente cuando la abstracción del SDK no aporta valor suficiente.

### 6.1. Tipos y ámbito de ejecución

| Tipo | Cuándo se aplica |
|---|---|
| Input guardrail | Primera entrada del primer agente de una ejecución del Runner |
| Output guardrail | Salida final del último agente de esa ejecución |
| Tool guardrail | Invocaciones de herramientas compatibles; antes o después de ejecutar según configuración |

El ámbito es una ejecución concreta de `Runner.run()`, no toda la aplicación. En una cadena de handoffs, un agente intermedio no activa necesariamente sus guardrails de entrada y salida. Las llamadas independientes o anidadas al Runner deben analizarse como ejecuciones propias. La documentación enlazada por el curso es [Guardrails](https://openai.github.io/openai-agents-python/guardrails/).

El instructor advierte que los input guardrails pueden ejecutarse concurrentemente con el agente. Si se requiere bloquear el inicio del procesamiento hasta validar la entrada, debe configurarse su ejecución bloqueante o hacerse una validación previa explícita. No debe suponerse que todos los guardrails funcionan en paralelo ni que una excepción deshace acciones externas ya realizadas.

### 6.2. Tripwire y GuardrailFunctionOutput

```python
@output_guardrail
async def email_guardrail(ctx, agent, message):
    result = await Runner.run(checker, message, context=ctx.context)
    review = result.final_output
    is_problem = review.contains_placeholders or not review.is_professional
    return GuardrailFunctionOutput(output_info={"review": review},tripwire_triggered=is_problem)
```

| Elemento | Función |
|---|---|
| `@output_guardrail` | Registra la función como control de salida |
| `ctx` | Contexto de ejecución del guardrail |
| `ctx.context` | Contexto de aplicación que se transmite al Checker |
| `agent` | Agente al que se aplica el control |
| `message` | Salida que se evalúa |
| `output_info` | Información del resultado para inspección |
| `tripwire_triggered` | Si es verdadero, indica incumplimiento y provoca la interrupción mediante excepción |

La condición rechaza correos con placeholders o que no sean profesionales. El número de frases se recoge, pero no se usa en la condición.

### 6.3. Agente Cowboy con output guardrail

```python
cowboy_instructions = instructions + "\nSpeak like a cowboy"

sales_agent_cowboy = Agent(name="Cowboy", instructions=cowboy_instructions, model=gemini_model, output_guardrails=[email_guardrail])
```

Nota de lectura: el notebook reutiliza `instructions` después de haberla reasignado a las instrucciones del Sales Manager. Se conserva tal cual; no se sustituye silenciosamente por el prompt inicial del SDR.

```python
result = await Runner.run(sales_agent_cowboy, "Write a cold sales email")
result.final_output
```

En la demostración, el Checker clasificó el correo como no profesional y con placeholders. El tripwire provocó una excepción de guardrail de salida (`OutputGuardrailTripwireTriggered`). Se puede examinar la traza para comprobar el correo generado, la revisión y el resultado del control.

```mermaid
flowchart TD
    A[Agente Cowboy] --> B[Correo generado]
    B --> C[output_guardrail]
    C --> D[Checker: EmailReview]
    D --> E{Placeholders o no profesional?}
    E -->|Sí| F[Tripwire y excepción]
    E -->|No| G[Salida final]
```

### 6.4. Alternativa: controles explícitos mediante código

```python
simple_cowboy = Agent(name="Simple Cowboy", instructions=cowboy_instructions, model=gemini_model)
result = await Runner.run(simple_cowboy, "Write a cold sales email")
email = result.final_output
print(email)
```

```python
result = await Runner.run(checker, email)
review = result.final_output
if not review.is_professional or review.contains_placeholders:
    print("The email is not professional or has placeholders and will not be sent")
else:
    print("Email is good")
```

Esta alternativa realiza dos llamadas explícitas: generar y revisar. El ejemplo únicamente imprime la decisión; no envía el correo en ninguna rama. Un control de entrada puede realizarse antes de llamar al agente, y un control de herramientas puede incorporarse al inicio y final de la función o en un wrapper.

```mermaid
flowchart TD
    A[Runner.run: Simple Cowboy] --> B[Correo sin validar]
    B --> C[Runner.run: Checker]
    C --> D{Condición Python}
    D -->|No válido| E[No enviar]
    D -->|Válido| F[Email is good]
```

### 6.5. Comparativa y buenas prácticas

| Aspecto | Guardrail nativo | Control explícito |
|---|---|---|
| Integración | Decoradores y configuración del agente | Flujo Python y llamadas al Runner |
| Interrupción | Tripwire y excepción | Condiciones y excepciones propias |
| Visibilidad | Requiere conocer el ciclo del SDK | Orden directamente visible |
| Portabilidad | Dependencia de la API del SDK | Lógica más fácilmente reutilizable |
| Reutilización | Guardrail configurable | Funciones y wrappers propios |

Para acciones externas, validar antes de ejecutar, limitar permisos y comprobar resultados reales. Un guardrail de salida no impide retroactivamente un envío ya realizado. Las revisiones con LLM son probabilísticas; complementar con controles deterministas cuando exista una regla objetiva.

**Resumen del apartado**

| Componente | Responsabilidad |
|---|---|
| Input Guardrail | Controla la entrada del primer agente de una ejecución. |
| Output Guardrail | Controla la salida final del último agente de una ejecución. |
| Tool Guardrail | Controla las invocaciones de herramientas compatibles. |
| `@output_guardrail` | Registra una función de control de salida. |
| `checker` | Evalúa el correo y devuelve una revisión estructurada. |
| `GuardrailFunctionOutput` | Devuelve información sobre la validación y el estado del tripwire. |
| `tripwire_triggered` | Interrumpe la ejecución mediante una excepción si se activa. |
| Control explícito con Python | Permite ordenar la generación, validación y acciones mediante código; la validación debe preceder a efectos externos. |

## 7. Sandbox Agents (opcional)

### Diagrama resumen del apartado

```mermaid
flowchart TD
    A[Host: code/] --> B[Manifest / LocalDir]
    C[Host: output/] --> D[SandboxPathGrant]
    B --> E[Sandbox Workspace]
    D --> E
    E --> F[SandboxAgent Engineer]
    F --> G[Lee, corrige y escribe archivos]
```

Sandbox Agents proporciona un entorno de ejecución con workspace donde un agente puede leer y editar archivos, ejecutar comandos y generar artefactos. En la lección se presenta como funcionalidad beta para macOS, Linux o Windows con WSL2; la API puede cambiar. Se utiliza un sandbox local, aunque el concepto admite entornos remotos.

Documentación: [Sandbox Agents](https://openai.github.io/openai-agents-python/sandbox_agents/).

### 7.1. Imports y directorios

```python
from pathlib import Path
from agents.run import RunConfig
from agents.sandbox import Manifest, SandboxAgent, SandboxRunConfig, SandboxPathGrant
from agents.sandbox.capabilities import Capabilities
from agents.sandbox.entries import LocalDir
from agents.sandbox.sandboxes.unix_local import UnixLocalSandboxClient
```

```python
CODE_DIR = Path("code").resolve()
OUTPUT_DIR = Path("output").resolve()
if not OUTPUT_DIR.exists():
    OUTPUT_DIR.mkdir()
```

```python
CODE_DIR
```

El directorio `code` contiene el módulo de ejemplo `orders.py`, según la transcripción. `output` recibe la versión corregida. Las rutas se convierten en absolutas con `resolve()`.

### 7.2. Instrucciones del agente ingeniero

```python
instructions = f"""
You are a software engineer that fixes bugs.
Review files in the sandbox code directory.

Write the fixed version of the file to this host output directory:
{OUTPUT_DIR}

Use full file paths when writing output.
Respond with a summary of what you did.
"""
```

### 7.3. Manifest y Capabilities

```python
manifest = Manifest(entries={"code": LocalDir(src=CODE_DIR)}, extra_path_grants=[SandboxPathGrant(path=str(OUTPUT_DIR))])
capabilities = Capabilities.default()
capabilities
```

| Concepto | Función en el laboratorio |
|---|---|
| `Manifest` | Describe el workspace |
| `LocalDir` | Incorpora el directorio de código al entorno |
| `SandboxPathGrant` | Concede acceso adicional a una ruta del host, aquí `OUTPUT_DIR` |
| `Capabilities.default()` | Configura capacidades predeterminadas; el instructor menciona archivos, shell y compactación |

El objetivo de la configuración es separar el código original de las modificaciones y permitir escribir el resultado en el directorio de salida. No debe entenderse como garantía absoluta de aislamiento: los permisos y el backend determinan los límites reales. El acceso concedido al host tiene efectos reales.

### 7.4. SandboxRunConfig y SandboxAgent

```python
run_config = RunConfig(sandbox=SandboxRunConfig(client=UnixLocalSandboxClient()), workflow_name="Sandbox coding example")
```

```python
agent = SandboxAgent(name="Engineer", instructions=instructions, model="gpt-5.4-mini", default_manifest=manifest, capabilities=capabilities)
```

`SandboxRunConfig` determina dónde se ejecuta el sandbox; `UnixLocalSandboxClient()` selecciona el backend local. `RunConfig` contiene la configuración de la ejecución. `SandboxAgent` recibe además el manifest y las capacidades.

### 7.5. Ejecución y análisis del bug

```python
result = await Runner.run(agent, "Fix the bug in the code", run_config=run_config)
print(result.final_output)
```

```mermaid
flowchart TD
    A[Host: code] --> B[Manifest: workspace sandbox]
    C[Capabilities] --> D[SandboxAgent Engineer]
    E[RunConfig: UnixLocalSandboxClient] --> D
    B --> D
    D --> F[Inspeccionar y corregir código]
    F --> G[Path grant: output del host]
```

Según la transcripción, `orders.py` agrupa pedidos por cliente, pero asigna la misma lista mutable a las distintas claves. Al añadir pedidos, todas las claves comparten los elementos de la misma lista. El agente detectó el problema y utilizó `setdefault` para evitar compartir esa lista entre clientes. El código fuente de `orders.py` y el resultado generado no están incluidos en las celdas del notebook consultado; por tanto, no se inventa una reproducción del fichero.

El instructor observó dificultades de rutas durante la ejecución, resueltas por el agente. Conviene verificar los archivos resultantes y ejecutar pruebas unitarias antes de aceptar cambios. No se ha reproducido esa ejecución en este documento.

**Resumen del apartado**

| Componente | Responsabilidad |
|---|---|
| `Manifest` | Describe el workspace del sandbox. |
| `LocalDir` | Incorpora un directorio local al workspace. |
| `SandboxPathGrant` | Concede acceso adicional a una ruta del host. |
| `Capabilities.default()` | Configura las capacidades predeterminadas. |
| `UnixLocalSandboxClient()` | Selecciona el backend local del sandbox. |
| `SandboxRunConfig` | Configura el entorno de ejecución del sandbox. |
| `RunConfig` | Contiene la configuración de la ejecución. |
| `SandboxAgent` | Define el agente que trabaja en el sandbox. |

## 8. MCP: Model Context Protocol (opcional)

### Diagrama resumen del apartado

```mermaid
sequenceDiagram
    participant U as Usuario
    participant A as Agent
    participant M as MCP Server
    U->>A: Pregunta
    A->>M: Descubre / usa tools
    M-->>A: Documentación o datos
    A-->>U: Respuesta enriquecida
```

MCP permite conectar herramientas expuestas por otros sistemas a un agente sin implementar manualmente cada integración. El ejemplo usa Context7 de Upstash para consultar documentación técnica que puede ser posterior al conocimiento del modelo.

### 8.1. Caso base sin MCP

```python
from agents.mcp import MCPServerStreamableHttp
```

```python
task = """
In the new SandboxAgents feature in the OpenAI Agents SDK as of May 2026, what is the role of the Manifest object?
Always be accurate. If you don't know the answer, say so.
"""
```

```python
agent = Agent(name="Expert", instructions="Answer the question", model="gpt-4o-mini")
result = await Runner.run(agent, task)
print(result.final_output)
```

En la demostración el modelo reconoció que no disponía de información sobre esa funcionalidad. El modelo del código es `gpt-4o-mini`, aunque en parte de la explicación oral se mencione GPT-4o de forma genérica.

### 8.2. Conexión al servidor Context7

```python
params = {"url": "https://mcp.context7.com/mcp", "timeout": 60}


async with MCPServerStreamableHttp(name="Context7", params=params) as server:
    agent = Agent(name="Expert", instructions="Use Context7 to answer the question", mcp_servers=[server], model="gpt-4o-mini")
    result = await Runner.run(agent, task)

print(result.final_output)
```

| Elemento | Función |
|---|---|
| `MCPServerStreamableHttp` | Cliente/conexión MCP mediante Streamable HTTP |
| `params` | URL del servidor y timeout |
| `async with` | Gestiona el ciclo de vida de la conexión |
| `mcp_servers=[server]` | Asocia el servidor MCP al agente |

El SDK descubre y presenta las herramientas disponibles al modelo. No se sustituye el LLM; se amplía su capacidad mediante herramientas externas. La disponibilidad del endpoint y sus requisitos de autenticación pueden variar.

### 8.3. Flujo de consulta y tracing

```mermaid
sequenceDiagram
    participant U as Usuario
    participant A as Agent Expert
    participant M as Context7 MCP
    U->>A: Rol de Manifest
    A->>M: Resolver identificador de biblioteca
    M-->>A: Library ID
    A->>M: Consultar documentación
    M-->>A: Información técnica
    A-->>U: Respuesta basada en documentación
```

En la traza de la demostración aparecen dos operaciones: resolver el identificador de la biblioteca y consultar su documentación (`query docs`). El modelo obtiene información nueva en tiempo de ejecución; no se modifica su entrenamiento ni sus pesos. El curso reserva el estudio detallado de MCP para la semana 6.

Como consideración adicional, consultar documentación no garantiza que la respuesta sea correcta; verificar versiones y contenido y tratar resultados externos como datos no confiables.

**Resumen del apartado**

| Componente | Responsabilidad |
|---|---|
| `MCPServerStreamableHttp` | Gestiona la conexión con el servidor MCP mediante Streamable HTTP. |
| `params` | Configura la URL y el timeout. |
| `async with` | Gestiona el ciclo de vida de la conexión. |
| `mcp_servers=[server]` | Pone las herramientas del servidor MCP a disposición del agente. |
| Context7 | Proporciona acceso a documentación técnica. |
| `Runner.run()` | Ejecuta el agente, que puede utilizar las herramientas MCP durante la consulta. |

## 9. Ejercicios propuestos

- Probar diferentes proveedores y modelos.
- Añadir guardrails de entrada y salida, tanto nativos como explícitos.
- Generar el correo mediante Structured Outputs, por ejemplo con asunto, cuerpo y firma.
- Experimentar opcionalmente con Sandbox Agents y Context7.

**Resumen del apartado**

| Componente | Responsabilidad |
|---|---|
| Modelos alternativos | Practicar la integración de diferentes proveedores. |
| Guardrails | Comparar controles nativos y explícitos. |
| Structured Outputs | Practicar la generación de correos con campos definidos. |
| Sandbox y Context7 | Experimentar con entornos de ejecución y herramientas externas. |

## 10. Resumen de conceptos

| Concepto | Función |
|---|---|
| `AsyncOpenAI` | Cliente asíncrono compatible con API OpenAI |
| `OpenAIChatCompletionsModel` | Adaptador de modelo para el Agents SDK |
| `as_tool()` | Expone un agente como herramienta |
| `BaseModel` | Define un objeto Pydantic |
| `Field()` | Describe y configura campos |
| `model_json_schema()` | Genera el esquema JSON |
| `output_type` | Define la salida estructurada esperada |
| Constrained decoding | Restringe los tokens válidos durante la generación |
| `output_guardrail` | Control de salida |
| `GuardrailFunctionOutput` | Resultado de un guardrail |
| Tripwire | Señal que interrumpe una ejecución por incumplimiento |
| `Manifest` | Describe el workspace del sandbox |
| `Capabilities` | Configura capacidades del agente sandbox |
| `SandboxRunConfig` | Configura el backend de ejecución |
| `SandboxPathGrant` | Concede acceso adicional a una ruta |
| `SandboxAgent` | Agente que utiliza el entorno sandbox |
| MCP | Protocolo para conectar herramientas externas |
| `MCPServerStreamableHttp` | Conexión MCP mediante Streamable HTTP |
| `mcp_servers` | Servidores MCP asociados al agente |

## 11. Fuentes y alcance

- Notebook original: [ed-donner/agents — 2_openai/3_lab3.ipynb](https://github.com/ed-donner/agents/blob/main/2_openai/3_lab3.ipynb), rama `main`, blob SHA `cc77c823b33e78013845b369401454a528e61c91`, consultado el 12 de diciembre de 2026 mediante el conector GitHub.
- Transcripciones aportadas: `Texto pegado(5).txt` (modelos y SDR); `Texto pegado (2)(1).txt` (Structured Outputs y Guardrails); `Markdown pegado (3).md` (guardrails, Sandbox y MCP).
- Documentación de referencia enlazada por el curso: [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/).

El código conserva los nombres, prompts, comentarios y orden del notebook consultado. Los diagramas Mermaid, tablas y matices técnicos son complementos explicativos. No se han ejecutado celdas, llamadas a modelos, envíos, sandboxes ni servidores MCP. No se han verificado precios, disponibilidad de modelos ni compatibilidad de las APIs beta con versiones actuales. No se ha consultado el contenido de `messenger.py` ni `orders.py` por separado. El índice utiliza wikilinks de Obsidian; se valida la coincidencia textual con los encabezados, no la navegación dentro de la aplicación.
