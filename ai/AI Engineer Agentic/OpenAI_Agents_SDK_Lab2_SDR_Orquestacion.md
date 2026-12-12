# OpenAI Agents SDK – Orquestación de agentes: proyecto SDR

> Semana 2 · Día 2 · Laboratorio 2 completo: introducción e implementación

[Volver a la ruta de OpenAI Agents SDK](README.md)

## Índice

- [[#1. Objetivo del proyecto]]
- [[#2. Arquitectura del sistema multiagente]]
- [[#3. Orquestación mediante código]]
- [[#4. Orquestación mediante LLM]]
  - [[#4.1. Agents as Tools]]
  - [[#4.2. Handoffs]]
- [[#5. Comparativa de técnicas de orquestación]]
- [[#6. Qué ocurre internamente]]
- [[#7. Buenas prácticas y evaluación]]
- [[#8. Resumen de conceptos]]
- [[#9. Alcance de la introducción]]
- [[#10. Laboratorio 2: preparación del entorno]]
  - [[#10.1. Dependencias y configuración]]
  - [[#10.2. Envío de correo y alternativa Pushover]]
- [[#11. Orquestación mediante código: implementación]]
  - [[#11.1. Creación de tres agentes SDR]]
  - [[#11.2. Prueba individual con streaming]]
  - [[#11.3. Ejecución concurrente con asyncio.gather]]
  - [[#11.4. Sales Picker: selección del mejor correo]]
  - [[#11.5. Sales Sender: selección y envío mediante una Tool]]
  - [[#11.6. require_tool: uso obligatorio de herramientas]]
- [[#12. Orquestación mediante LLM: Agents as Tools]]
  - [[#12.1. Convertir agentes en herramientas con as_tool]]
  - [[#12.2. Sales Manager: agente orquestador]]
- [[#13. Orquestación mediante LLM: Handoffs]]
  - [[#13.1. Transferencia de control a Sales Sender]]
  - [[#13.2. Consideraciones y resultado observado]]
- [[#14. Comparativa práctica y flujos híbridos]]
  - [[#14.1. Structured Outputs]]
- [[#15. Validación, observabilidad y evaluación comercial]]
- [[#16. Ejercicios de ampliación]]
- [[#17. Fuentes y alcance del laboratorio completo]]

## 1. Objetivo del proyecto

Construir un sistema de agentes de IA que automatice el contacto comercial con clientes potenciales (*automated sales outreach*).

Un **SDR (Sales Development Representative)** es un representante de desarrollo comercial. En este proyecto se automatiza parte de su trabajo mediante agentes capaces de redactar correos comerciales, seleccionar la mejor propuesta y enviarla.

El objetivo técnico es aprender a orquestar varios agentes utilizando OpenAI Agents SDK y comparar distintos mecanismos de colaboración.

## 2. Arquitectura del sistema multiagente

El sistema dispone de varios agentes que generan propuestas de correo electrónico. Posteriormente se selecciona una propuesta y se procede a su envío.

```mermaid
flowchart TD
    A[Objetivo comercial] --> B[Orquestacion]
    B --> C[Agente SDR 1]
    B --> D[Agente SDR 2]
    B --> E[Agente SDR 3]
    C --> F[Seleccion del mejor correo]
    D --> F
    E --> F
    F --> G[Envio del correo]
```

Diagrama conceptual de la introducción. La implementación posterior confirma tres agentes redactores; véanse los apartados 10 a 13.

## 3. Orquestación mediante código

La aplicación Python controla explícitamente qué agentes se ejecutan, en qué orden y cómo se intercambian los resultados.

Es el enfoque más sencillo, predecible y controlable de los presentados en la lección.

```mermaid
flowchart LR
    A[Codigo Python] --> B[Agente SDR]
    B --> C[Resultado]
    C --> D[Codigo Python]
    D --> E[Siguiente agente o accion]
```

El código establece el flujo de trabajo. Los agentes generan resultados, pero no tienen necesariamente autonomía para decidir cómo se organiza el proceso completo.

La orquestación mediante código no implica que las respuestas de los LLM sean deterministas: lo que se controla explícitamente es el flujo.

## 4. Orquestación mediante LLM

El LLM participa en las decisiones sobre qué agente utilizar y cómo avanzar en la resolución de una tarea.

OpenAI Agents SDK ofrece dos mecanismos de colaboración: **Agents as Tools** y **Handoffs**.

Este enfoque proporciona mayor autonomía y flexibilidad, pero puede reducir la previsibilidad y la fiabilidad del flujo.

### 4.1. Agents as Tools

Un agente puede utilizar otro agente como si fuera una herramienta. El agente principal delega una subtarea y recibe el resultado del agente especializado, manteniendo el control de la ejecución.

```mermaid
sequenceDiagram
    participant U as Usuario
    participant A as Agente principal
    participant B as Agente especializado
    U->>A: Solicitud
    A->>B: Ejecutar subtarea
    B-->>A: Resultado
    A-->>U: Respuesta final
```

### 4.2. Handoffs

Un agente transfiere el control de la conversación a otro agente para que continúe gestionando la tarea.

```mermaid
flowchart LR
    U[Usuario] --> A[Agente inicial]
    A -->|Handoff| B[Agente especializado]
    B --> R[Respuesta final]
```

La diferencia fundamental es que con Agents as Tools el agente principal conserva el control, mientras que con Handoffs se transfiere a otro agente. Los diagramas son ilustraciones conceptuales, no código del laboratorio.

## 5. Comparativa de técnicas de orquestación

| Característica | Mediante código | Agents as Tools | Handoffs |
|---|---|---|---|
| Control del flujo | Código Python | Agente principal | Agente activo |
| Selección del siguiente agente | Programada | Decidida por el LLM | Decidida por el LLM |
| Delegación | Explícita en el código | Subtarea como herramienta | Transferencia de control |
| Autonomía del flujo | Menor | Mayor | Mayor |
| Previsibilidad del flujo | Mayor | Menor | Menor |
| Uso típico | Procesos definidos | Delegar tareas especializadas | Transferir la atención a otro agente |

La lección recomienda considerar primero la orquestación mediante código cuando sea suficiente para resolver el problema. No establece una clasificación cuantitativa entre Agents as Tools y Handoffs.

## 6. Qué ocurre internamente

La colaboración entre agentes se basa en llamadas a modelos LLM, mensajes, instrucciones y contexto conversacional. El framework facilita la gestión de esos elementos y la coordinación entre llamadas.

No se debe interpretar la colaboración como una capacidad independiente de los modelos para comunicarse por sí solos: la aplicación y el SDK gestionan las interacciones.

El tracing permite inspeccionar qué mensajes se envían, cómo se utilizan los agentes y qué resultados se producen. Esto ayuda a comprender y depurar la orquestación.

## 7. Buenas prácticas y evaluación

El instructor reconoce dos simplificaciones deliberadas del laboratorio:

1. **Empezar directamente con varios agentes.** En un proyecto real recomienda comenzar con un único agente y dividirlo en varios únicamente cuando exista una necesidad concreta. En este laboratorio se utilizan varios desde el inicio para experimentar con la orquestación.
2. **No evaluar cuantitativamente los resultados.** El laboratorio genera y selecciona correos, pero no mide su eficacia comercial. Un correo convincente no implica necesariamente un buen resultado de negocio.

La métrica comercial mencionada en la lección es la tasa de apertura de correos. La evaluación cuantitativa permitiría determinar si la automatización funciona realmente y comparar alternativas.

Como principio general, conviene elegir la arquitectura más sencilla que satisfaga el objetivo y validar los resultados mediante criterios medibles, no únicamente mediante la apariencia de calidad del texto generado.

## 8. Resumen de conceptos

| Concepto | Definición |
|---|---|
| SDR | Sales Development Representative: representante de desarrollo comercial. |
| Sales outreach | Contacto comercial con clientes potenciales. |
| Agent orchestration | Coordinación de la ejecución y colaboración de varios agentes. |
| Code orchestration | Flujo de trabajo controlado explícitamente por código. |
| LLM orchestration | Flujo en el que el modelo participa en las decisiones de coordinación. |
| Agents as Tools | Un agente delega una subtarea en otro agente utilizado como herramienta. |
| Handoffs | Transferencia del control a otro agente. |
| Tracing | Inspección de las interacciones y ejecuciones del sistema. |
| Evaluación cuantitativa | Medición de resultados mediante criterios objetivos de negocio. |

## 9. Alcance de la introducción

Resumen de la transcripción facilitada de la semana 2, día 2, previa al laboratorio del proyecto SDR. La introducción presenta los objetivos y las técnicas de orquestación. La implementación se desarrolla en los apartados siguientes; la evaluación comercial sigue fuera del alcance del laboratorio. Las explicaciones comparativas y los diagramas son material didáctico complementario. El índice utiliza Wikilinks de Obsidian con los nombres exactos de los encabezados.

## 10. Laboratorio 2: preparación del entorno

El laboratorio implementa el proyecto SDR para ComplAI, una empresa ficticia que ofrece un SaaS para facilitar el cumplimiento de SOC 2 y la preparación de auditorías. Se divide en tres fases: comunicaciones, orquestación mediante código y orquestación mediante LLM (Tools y Handoffs).

### 10.1. Dependencias y configuración

```bash
uv add openai-agents python-dotenv requests
# Alternativa: pip install openai-agents python-dotenv requests
```

```python
from dotenv import load_dotenv
import requests
from agents import Agent, Runner, trace, function_tool, ModelSettings
from agents.extensions.visualization import draw_graph
from openai.types.responses import ResponseTextDeltaEvent
import os
import asyncio
import smtplib
from email.message import EmailMessage
load_dotenv(override=True)
MODEL_NAME = "gpt-5.4-mini"
```

Ejemplo de `.env` (no subir al repositorio):

```dotenv
OPENAI_API_KEY=tu_clave
EMAIL_SMTP_SERVER=smtp.gmail.com
EMAIL_ADDRESS=tu_correo@example.com
EMAIL_APP_PASSWORD=tu_contraseña_de_aplicacion
PUSHOVER_USER=tu_identificador
PUSHOVER_TOKEN=tu_token
```

El laboratorio utiliza SMTP para evitar configurar servicios de envío masivo como SendGrid o Resend, que pueden requerir verificar el dominio mediante DNS. El objetivo es estudiar la orquestación, no construir una plataforma de correo comercial.

| Proveedor | Servidor SMTP indicado en la lección |
|---|---|
| Gmail | `smtp.gmail.com` |
| Outlook.com / Hotmail | `smtp-mail.outlook.com` |
| Microsoft 365 | `smtp.office365.com` |
| iCloud | `smtp.mail.me.com` |

La autenticación depende del proveedor y de la política de la cuenta. El ejemplo utiliza SMTP con STARTTLS en el puerto 587 y contraseña de aplicación; no presupone que todos los proveedores admitan este mecanismo. En Gmail, la lección indica eliminar los espacios de la contraseña de aplicación de 16 caracteres. No se han verificado las políticas actuales de los proveedores.

### 10.2. Envío de correo y alternativa Pushover

```python
EMAIL_ADDRESS = os.getenv("EMAIL_ADDRESS")
EMAIL_SMTP_SERVER = os.getenv("EMAIL_SMTP_SERVER")
EMAIL_APP_PASSWORD = os.getenv("EMAIL_APP_PASSWORD")

if EMAIL_ADDRESS:
    print("Email address is set")
else:
    print("Email address is not set")

if EMAIL_SMTP_SERVER:
    print("SMTP server is set")
else:
    print("SMTP server is not set")

if EMAIL_APP_PASSWORD:
    print("App password is set")
else:
    print("App password is not set")

USE_EMAIL = EMAIL_ADDRESS and EMAIL_SMTP_SERVER and EMAIL_APP_PASSWORD

if USE_EMAIL:
    print("Email is set up and we will try using it")
else:
    print("Email is not set up; we will send push notifications instead")
```

Definición de la función SMTP:

```python
# Here we go

def send_email(subject, text_body, html_body):
    msg = EmailMessage()
    msg["From"] = EMAIL_ADDRESS
    msg["To"] = EMAIL_ADDRESS
    msg["Subject"] = subject
    msg.set_content(text_body)
    msg.add_alternative(html_body, subtype="html")

    with smtplib.SMTP(EMAIL_SMTP_SERVER, 587) as server:
        server.starttls()
        server.login(EMAIL_ADDRESS, EMAIL_APP_PASSWORD)
        server.send_message(msg)
```

Prueba SMTP (solo si está configurado; realiza un envío real a la propia cuenta):

```python
send_email("Testing testing 123", "Fingers crossed..", "<html><body><strong>Fingers</strong> crossed..</body></html>")
```

Si falla o se prefiere Pushover, descomentar:

```python
# USE_EMAIL = False
```

Comprobación de las credenciales de Pushover:

```python
pushover_user = os.getenv("PUSHOVER_USER")
pushover_token = os.getenv("PUSHOVER_TOKEN")
pushover_url = "https://api.pushover.net/1/messages.json"

if pushover_user:
    if pushover_user.startswith("u"):
        print("Pushover user found and looks good")
    else:
        print("Pushover user found but doesn't start with u")
else:
    print("Pushover user not found")

if pushover_token:
    if pushover_token.startswith("a"):
        print("Pushover token found and looks good")
    else:
        print("Pushover token found but doesn't start with a")
else:
    print("Pushover token not found")
```

```python
def push(message):
    print(f"Push: {message}")
    payload = {"user": pushover_user, "token": pushover_token, "message": message}
    requests.post(pushover_url, data=payload)
```

```python
def send_message(subject, text_body, html_body):
    if USE_EMAIL:
        send_email(subject, text_body, html_body)
    else:
        push(f"Subject: {subject}\n\n{text_body}")
```

Prueba manual (realiza un envío si se ejecuta):

```python
send_message("Big news", "Communications are a go!", "<html><body>Communications are a <strong>go!</strong></body></html>")
```

Si no se desea realizar ningún envío, se puede sustituir el cuerpo de `send_message` por un `print` o una escritura local. La alternativa Pushover se selecciona por configuración, no mediante reintentos automáticos tras un fallo de SMTP.

```mermaid
flowchart TD
    A[send_message] --> B{USE_EMAIL}
    B -->|True| C[send_email]
    C --> D[SMTP: correo propio]
    B -->|False| E[push]
    E --> F[Pushover]
```

## 11. Orquestación mediante código: implementación

### 11.1. Creación de tres agentes SDR

Los tres agentes comparten el mismo contexto comercial y modelo, pero tienen distintos system prompts para generar propuestas variadas.

```python
intro = """
You are a sales agent working for ComplAI, 
a company that provides a SaaS tool for ensuring SOC2 compliance and preparing for audits, powered by AI.
You write emails.
"""

instructions1 = intro + "Your email style is professional, serious, with gravitas and credibility."
instructions2 = intro + "Your email style is witty, engaging, and humorous."
instructions3 = intro + "Your email style is concise, to the point, in the style of a busy senior executive."
```

```python
sales_agent1 = Agent(name="Professional Sales Agent", instructions=instructions1, model=MODEL_NAME)
sales_agent2 = Agent(name="Humorous Sales Agent", instructions=instructions2, model=MODEL_NAME)
sales_agent3 = Agent(name="Executive Sales Agent", instructions=instructions3, model=MODEL_NAME)
```

| Agente | Estilo |
|---|---|
| Professional Sales Agent | Profesional, serio, con credibilidad |
| Humorous Sales Agent | Ingenioso y humorístico |
| Executive Sales Agent | Breve y directo |

### 11.2. Prueba individual con streaming

```python
result = Runner.run_streamed(sales_agent1, input="Write a cold sales email")
async for event in result.stream_events():
    if event.type == "raw_response_event" and isinstance(event.data, ResponseTextDeltaEvent):
        print(event.data.delta, end="", flush=True)
```

### 11.3. Ejecución concurrente con asyncio.gather

```python
message = "Write a cold sales email"

with trace("Parallel cold emails"):
    results = await asyncio.gather(
        Runner.run(sales_agent1, message),
        Runner.run(sales_agent2, message),
        Runner.run(sales_agent3, message),
    )

outputs = [result.final_output for result in results]

for output in outputs:
    print(output + "\n\n")
```

`asyncio.gather()` ejecuta las tres coroutines concurrentemente y devuelve los resultados en el orden de los argumentos. La concurrencia procede de Python, no de una decisión del LLM. El contexto `trace()` agrupa las ejecuciones.

### 11.4. Sales Picker: selección del mejor correo

```python
decision = """
You pick the best cold sales email from the given options.
Imagine you are a customer and pick the one you are most likely to respond to.
Do not give an explanation; reply with the selected email only.
"""

sales_picker = Agent(name="Sales_picker", instructions=decision, model=MODEL_NAME)
```

```python
message = "Write a cold sales email"

with trace("Sales selection workflow"):
    results = await asyncio.gather(
        Runner.run(sales_agent1, message),
        Runner.run(sales_agent2, message),
        Runner.run(sales_agent3, message),
    )
    outputs = [result.final_output for result in results]

    emails = "Cold sales emails:\n\n" + "\n\nEmail:\n\n".join(outputs)

    best = await Runner.run(sales_picker, emails)

    print(f"Best sales email:\n{best.final_output}")
```

```mermaid
flowchart TD
    P[Python: asyncio.gather] --> A[Professional SDR]
    P --> B[Humorous SDR]
    P --> C[Executive SDR]
    A --> J[Python: reunir resultados]
    B --> J
    C --> J
    J --> S[Runner.run: Sales Picker]
    S --> O[Correo seleccionado]
```

En esta variante existen cuatro llamadas explícitas a `Runner.run()`. Python decide que la selección se realiza después de obtener las tres propuestas. En la demostración, el selector eligió el correo del agente ejecutivo; no es un resultado garantizado.

### 11.5. Sales Sender: selección y envío mediante una Tool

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

```python
send_email_tool.params_json_schema
```

El decorador convierte la función en `FunctionTool` y genera su esquema de argumentos a partir de los type hints y del docstring. El notebook utiliza una función síncrona. Su docstring menciona prospectos, pero la implementación SMTP envía exclusivamente a la propia cuenta configurada. La función devuelve un texto fijo de éxito; en la rama Pushover no comprueba el estado HTTP. Como mejora opcional ajena al código original, se podrían usar timeouts, validar la respuesta HTTP y evitar operaciones bloqueantes mediante `asyncio.to_thread()` o un cliente asíncrono.

```python
decision = """
You pick the best cold sales email from the given options.
Imagine you are a customer and pick the one you are most likely to respond to.
Then use your tool to send the email.
"""

require_tool = ModelSettings(tool_choice="required")

sales_sender = Agent(name="Sales Sender", instructions=decision, model=MODEL_NAME, tools=[send_email_tool], model_settings=require_tool)
```

```python
message = "Write a cold sales email"

with trace("Sales selection workflow with sending"):
    results = await asyncio.gather(
        Runner.run(sales_agent1, message),
        Runner.run(sales_agent2, message),
        Runner.run(sales_agent3, message),
    )
    outputs = [result.final_output for result in results]

    emails = "Cold sales emails:\n\n" + "\n\nEmail:\n\n".join(outputs)

    response = await Runner.run(sales_sender, emails)

    print(f"Final response:\n{response.final_output}")
```

`ModelSettings(tool_choice="required")` exige una llamada a herramienta en la decisión del modelo a la que se aplica. No garantiza por sí solo un único envío ni el éxito de la operación. El instructor lo introduce porque el modelo a veces omitía la herramienta. En su demostración se seleccionó el correo humorístico y se comprobó su recepción.

Esta sigue siendo una orquestación principalmente mediante código: Python controla la generación y el paso al selector; el LLM decide qué correo seleccionar y solicita la acción externa.

### 11.6. require_tool: uso obligatorio de herramientas

En la transcripción (parte 2 del laboratorio), el instructor utiliza una variable llamada `require_tool` para configurar el agente Sales Sender. No es una función ni un parámetro independiente del SDK: es una instancia de `ModelSettings` que se pasa mediante `model_settings`.

```python
require_tool = ModelSettings(tool_choice="required")
```

La configuración se aplica al agente mediante `model_settings=require_tool`, como muestra el apartado anterior. El instructor la añade porque, incluso con las instrucciones de enviar el correo, el modelo a veces respondía sin invocar `send_email_tool`.

| Configuración de `tool_choice` | Comportamiento |
| --- | --- |
| `"auto"` | El modelo puede decidir si solicita una herramienta o responde directamente. |
| `"required"` | El modelo debe solicitar al menos una herramienta en la decisión a la que se aplica esta configuración. |
| `"none"` | El modelo no puede solicitar herramientas en esa decisión. |

En este laboratorio, Sales Sender solo dispone de `send_email_tool`, por lo que la configuración obliga a solicitar esa herramienta. Si existen varias herramientas disponibles, `required` no obliga a utilizar todas ni necesariamente una concreta.

**Importante:** exigir una llamada no garantiza que el envío tenga éxito, que se realice exactamente una vez o que los argumentos sean correctos. Para ello se necesitan validaciones de código, control de duplicados y comprobación del resultado de la operación. No debe interpretarse como una obligación de llamar a una herramienta en todas las iteraciones del Agent Loop.

La misma instancia de Sales Sender se reutiliza en la arquitectura con Handoffs (véase [[#13.1. Transferencia de control a Sales Sender]]). En la demostración, el instructor indica que esta configuración también ayudó a evitar que el agente delegado omitiera el envío.

Fuente: transcripción del laboratorio 2, parte 2 (`Texto pegado(4).txt`), fragmento sobre `require_tool` y `tool_choice="required"`. La tabla y las advertencias son aclaraciones técnicas adicionales; no se han ejecutado los ejemplos contra el SDK.

## 12. Orquestación mediante LLM: Agents as Tools

### 12.1. Convertir agentes en herramientas con as_tool

`Agent.as_tool()` crea una herramienta que invoca al agente especializado. El texto de entrada se convierte en la tarea de ese agente y su resultado vuelve al agente principal.

```python
description = "Use this tool to write a sales email. In the input, just instruct it to write a sales email."

tool1 = sales_agent1.as_tool(tool_name="sales_email_writer_1", tool_description=description)
tool1
```

```python
tool1 = sales_agent1.as_tool(tool_name="sales_email_writer_1", tool_description=description)
tool2 = sales_agent2.as_tool(tool_name="sales_email_writer_2", tool_description=description)
tool3 = sales_agent3.as_tool(tool_name="sales_email_writer_3", tool_description=description)

tools = [tool1, tool2, tool3, send_email_tool]

tools
```

A diferencia de `@function_tool`, que adapta una función Python, `as_tool()` adapta un agente completo.

### 12.2. Sales Manager: agente orquestador

```python
instructions = """
You are a Sales Manager at ComplAI. Your goal is to find the single best cold sales email using the sales_writer tools.
"""

task = """
Follow these steps:

1. Generate Drafts: Use each of the three sales_email_writer tools to generate different email drafts.
Just instruct each to write a sales email; no further details are needed.
Do not proceed until all three drafts are ready, one from each tool.
 
2. Evaluate and Select: Review the drafts and choose the single best email using your judgment of which one is most effective.
 
3. Use your tool to send the best email (and only the best email) to the user. Only send 1 email.
"""

sales_manager = Agent(name="Sales Manager", instructions=instructions, tools=tools, model=MODEL_NAME)
```

Visualización opcional con Graphviz (Mac: `brew install graphviz`; Windows: `winget install graphviz`; Linux: `sudo apt install graphviz`). Si no se instala, se puede omitir esta celda.

```python
draw_graph(sales_manager)
```

```python
with trace("Sales manager"):
    result = await Runner.run(sales_manager, task)
```

Solo hay una llamada a `Runner.run()` escrita explícitamente por la aplicación para iniciar este workflow. El SDK puede realizar varias ejecuciones internas de agentes y llamadas al modelo. El Sales Manager decide el orden de las herramientas y si solicita varias concurrentemente; las instrucciones no garantizan ese comportamiento.

```mermaid
sequenceDiagram
    participant U as Usuario
    participant M as Sales Manager
    participant A as SDR profesional
    participant B as SDR humoristico
    participant C as SDR ejecutivo
    participant T as send_email_tool
    U->>M: Redactar y enviar mejor correo
    par Posibles llamadas concurrentes
        M->>A: Redactar
        A-->>M: Borrador 1
    and
        M->>B: Redactar
        B-->>M: Borrador 2
    and
        M->>C: Redactar
        C-->>M: Borrador 3
    end
    M->>M: Evaluar y seleccionar
    M->>T: Enviar seleccionado
    T-->>M: Resultado del envio
    M-->>U: Respuesta final
```

En las trazas de la demostración, los tres escritores se ejecutaron concurrentemente y después se utilizó la herramienta de envío. Es un resultado observado, no una garantía de esta arquitectura.

## 13. Orquestación mediante LLM: Handoffs

### 13.1. Transferencia de control a Sales Sender

Con un handoff, el agente inicial delega la continuación de la tarea a otro agente. A diferencia de Agents as Tools, no se espera que el control vuelva automáticamente al agente inicial.

Se reutiliza `sales_sender`, que tiene la herramienta de envío y la configuración `tool_choice="required"`.

```python
instructions = """
You are a Sales Manager at ComplAI. You get your sales team to draft emails, then send them all to a sales picker.
"""

task = """
Follow these steps:

1. Generate Drafts: Use each of the three sales_email_writer tools to generate different email drafts.
Just instruct each to write a sales email; no further details are needed.
Do not proceed until all three drafts are ready, one from each tool.
 
2. Handoff to the sales sender to choose and send the best email.
"""

tools = [tool1, tool2, tool3]
handoffs = [sales_sender]

sales_manager = Agent(name="Sales Manager", instructions=instructions, tools=tools, handoffs=handoffs, model=MODEL_NAME)
```

```python
draw_graph(sales_manager)
```

```python
with trace("Sales manager"):
    result = await Runner.run(sales_manager, task)
```

El destinatario del handoff se incorpora como objeto `Agent` en `handoffs`, sin invocar `as_tool()`. El SDK gestiona la transferencia de contexto dentro de la ejecución. El handoff es una opción disponible para el modelo, no una transición obligatoria impuesta por Python.

```mermaid
flowchart TD
    U[Usuario] --> M[Sales Manager]
    M <-->|Tool y resultado| A[SDR profesional]
    M <-->|Tool y resultado| B[SDR humoristico]
    M <-->|Tool y resultado| C[SDR ejecutivo]
    M ==>|Handoff: transferir control| S[Sales Sender]
    S <-->|Tool y resultado| T[send_email_tool]
    S --> R[Respuesta final]
```

### 13.2. Consideraciones y resultado observado

- El Sales Manager genera borradores; el Sales Sender selecciona y envía.
- El instructor observó dificultades de fiabilidad y añadió instrucciones y `tool_choice="required"` al agente de envío.
- El notebook conserva `name="Sales Sender"`; en la demostración apareció un aviso sobre caracteres en el nombre de la herramienta generada para la transferencia. La variable Python es `sales_sender`. Esto no significa que todos los nombres de agentes tengan prohibidos los espacios.
- Las trazas mostraron tres escritores concurrentes, un handoff y una llamada a la herramienta de envío. El instructor comprobó también la recepción del mensaje.

El instructor prefiere Agents as Tools por su experiencia con el laboratorio; esa preferencia no constituye una comparación cuantitativa de fiabilidad entre patrones.

## 14. Comparativa práctica y flujos híbridos

| Aspecto | Código | Agents as Tools | Handoffs |
|---|---|---|---|
| Llamadas explícitas al Runner en el ejemplo | 4 | 1 | 1 |
| Quién controla la secuencia | Python | Sales Manager | LLM y agente activo |
| Quién selecciona | Sales Picker o Sender | Sales Manager | Sales Sender |
| Quién solicita el envío | Sales Sender, en variante con envío | Sales Manager | Sales Sender |
| Retorno al agente principal | No aplica: Python recibe resultados | Sí | No automáticamente |
| Concurrencia de borradores | `asyncio.gather()` | Decisión del LLM y ejecución del SDK | Decisión del LLM y ejecución del SDK |

### 14.1. Structured Outputs

La lección presenta otra técnica de orquestación por código: pedir al modelo una salida estructurada que se ajuste a un esquema, en vez de texto libre. Python puede validar los campos y decidir el siguiente paso con reglas explícitas. Es un patrón híbrido, porque el LLM aporta la decisión o información, pero el código controla sus consecuencias. No se implementa en este laboratorio.

La orquestación por código facilita controlar procesos de negocio definidos. La orquestación por LLM resulta útil cuando la autonomía para planificar y elegir acciones es parte central del producto, como en los agentes de programación. Pueden combinarse ambos enfoques.

## 15. Validación, observabilidad y evaluación comercial

Consultar [OpenAI Traces](https://platform.openai.com/traces) para comprobar las instrucciones, llamadas, entradas, resultados, tiempos, concurrencia, handoffs y argumentos de las herramientas. En la interfaz de la demostración fue necesario pulsar «Load more» para ver todos los eventos.

Comprobar también el resultado externo: recepción del correo o notificación. Una confirmación textual del LLM no demuestra que la acción haya tenido éxito.

Como recomendaciones adicionales para producción: validar destinatarios y contenidos fuera del LLM, limitar acciones externas, aplicar aprobación humana cuando proceda y utilizar mecanismos de idempotencia para evitar envíos duplicados. No registrar credenciales ni datos sensibles en las trazas. Los ejemplos no implementan todas estas garantías.

La selección del mejor texto por otro LLM no demuestra eficacia comercial. Se necesitan métricas reales: tasa de apertura, respuestas, ventas conseguidas e ingresos. El instructor propone iterar sobre los prompts en función de resultados medibles.

## 16. Ejercicios de ampliación

- Incorporar un agente que revise y mejore los correos; implementar la extensión con los tres patrones de orquestación.
- Personalizar los mensajes mediante mail merge (considerar una implementación determinista por código).
- Sustituir SMTP por SendGrid o Resend y gestionar respuestas para continuar la conversación comercial.
- Explorar un canal alternativo mediante un bot de Telegram.

Estos ejercicios son propuestas del instructor, no funcionalidades implementadas en el laboratorio.

## 17. Fuentes y alcance del laboratorio completo

Documento anterior de introducción al proyecto SDR, texto facilitado en el mensaje actual sobre preparación de comunicaciones y Agents as Tools, y transcripciones `Texto pegado(3).txt` (orquestación por código) y `Texto pegado (2).txt` (Handoffs).

Fuente principal del código: [2_lab2.ipynb](https://github.com/ed-donner/agents/blob/main/2_openai/2_lab2.ipynb), rama `main`, blob SHA `468a865c075996958e06f500e7a3c0a2ecdd8dbd`. Los bloques Python reproducen las celdas del notebook consultado mediante GitHub, conservando nombres, prompts en inglés y lógica original (salvo espacios y saltos de línea periféricos). La explicación de `require_tool` repite una línea del notebook para facilitar el estudio. Las recomendaciones adicionales se mantienen fuera del código original. Los bloques están pensados para un notebook con `await` a nivel superior y se ejecutan en orden. Cada variante de envío debe probarse por separado para evitar múltiples mensajes. No se han realizado llamadas a modelos, SMTP o Pushover ni se ha verificado la compatibilidad con una versión concreta del SDK. El modelo y los servidores SMTP se conservan según la lección, sin verificación externa de disponibilidad actual.
