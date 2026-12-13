# OpenAI Agents SDK – Laboratorio 1: agentes, ejecución, herramientas y memoria

[Volver a la ruta de OpenAI Agents SDK](README.md)

## Índice

- [[#1. Objetivos|1. Objetivos]]
- [[#2. Instalación|2. Instalación]]
- [[#3. Creación de un agente|3. Creación de un agente]]
- [[#4. Ejecución del agente (Runner)|4. Ejecución del agente (Runner)]]
  - [[#Agent Loop|Agent Loop]]
- [[#5. Obtención de resultados|5. Obtención de resultados]]
- [[#6. Observabilidad y Tracing|6. Observabilidad y Tracing]]
- [[#7. Streaming|7. Streaming]]
- [[#8. Preparación de Pushover|8. Preparación de Pushover]]
- [[#9. Creación de una función Python|9. Creación de una función Python]]
- [[#10. Convertir una función en una Tool|10. Convertir una función en una Tool]]
  - [[#¿Qué es un decorador?|¿Qué es un decorador?]]
- [[#11. ¿Qué genera automáticamente el SDK?|11. ¿Qué genera automáticamente el SDK?]]
- [[#12. Crear un agente con herramientas|12. Crear un agente con herramientas]]
- [[#13. Ejecutar el agente Notifier y revisar sus trazas|13. Ejecutar el agente Notifier y revisar sus trazas]]
  - [[#Interpretación de la traza|Interpretación de la traza]]
- [[#14. Funcionamiento del Agent Loop con Tools|14. Funcionamiento del Agent Loop con Tools]]
- [[#15. Sin SDK vs. con SDK|15. Sin SDK vs. con SDK]]
- [[#16. Buenas prácticas|16. Buenas prácticas]]
  - [[#Matices técnicos adicionales|Matices técnicos adicionales]]
- [[#17. Memory y Sessions|17. Memory y Sessions]]
  - [[#17.1. Comportamiento sin memoria|17.1. Comportamiento sin memoria]]
  - [[#17.2. Gestión manual del historial|17.2. Gestión manual del historial]]
  - [[#17.3. Gestión automática con SQLiteSession|17.3. Gestión automática con SQLiteSession]]
  - [[#17.4. Memoria en RAM vs. persistencia en disco|17.4. Memoria en RAM vs. persistencia en disco]]
  - [[#17.5. Memoria manual vs. Sessions|17.5. Memoria manual vs. Sessions]]
  - [[#17.6. Context Window y crecimiento del historial|17.6. Context Window y crecimiento del historial]]
- [[#18. Resumen de conceptos|18. Resumen de conceptos]]
- [[#19. Fuentes y alcance|19. Fuentes y alcance]]

## 1. Objetivos

**Diagrama del apartado**

```mermaid
flowchart LR
    A[Crear agente] --> B[Ejecutar agente]
    B --> C[Incorporar Tools]
    C --> D[Gestionar memoria]
    classDef primary fill:#e8e4fa,stroke:#7950c9,color:#242038;
    classDef data fill:#e2edfa,stroke:#3978cc,color:#172c47;
    classDef outcome fill:#e2f2e7,stroke:#31945a,color:#163d28;
    class A primary;
    class B,C data;
    class D outcome;
```

El laboratorio se divide en tres partes: creación y ejecución de un agente, incorporación de herramientas (Tools) y memoria (Memory). Este documento reúne las tres partes del laboratorio, incluida la gestión del historial mediante Memory y Sessions.

Añadir herramientas a un agente para que pueda realizar acciones externas, no únicamente generar texto. En este laboratorio se utiliza Pushover para enviar notificaciones al teléfono móvil.

La principal ventaja del SDK es que genera automáticamente la definición JSON de las herramientas a partir de funciones Python, evitando escribir manualmente el esquema de parámetros.

**Resumen de componentes y responsabilidades**

| Componente | Responsabilidad |
|---|---|
| Agent | Define el comportamiento del agente. |
| Runner | Gestiona su ejecución. |
| Tools | Permiten realizar acciones externas. |
| Sessions | Mantienen el historial entre ejecuciones. |

## 2. Instalación

**Diagrama del apartado**

```mermaid
flowchart TD
    A[Instalar openai-agents] --> B[Importar dependencias]
    C[Archivo .env] --> D[load_dotenv]
    B --> E[Entorno preparado]
    D --> E
    classDef primary fill:#e8e4fa,stroke:#7950c9,color:#242038;
    classDef data fill:#e2edfa,stroke:#3978cc,color:#172c47;
    classDef outcome fill:#e2f2e7,stroke:#31945a,color:#163d28;
    class A primary;
    class B,C,D data;
    class E outcome;
```

```bash
uv add openai-agents
# Alternativa:
pip install openai-agents
```

<!-- Notebook original: celda 3 (índice desde 0) -->
```python
# The imports

import os
import requests
from dotenv import load_dotenv
from openai.types.responses import ResponseTextDeltaEvent
from agents import Agent, Runner, trace, function_tool, SQLiteSession
load_dotenv(override=True)
```

El notebook carga las variables del fichero `.env` con `override=True`. Configura `OPENAI_API_KEY` para utilizar los modelos de OpenAI y no publiques el fichero de credenciales.

**Importante:** `pip install agents` instala otro paquete, no OpenAI Agents SDK.

**Resumen de componentes y responsabilidades**

| Componente | Responsabilidad |
|---|---|
| `uv add` / `pip install` | Instala las dependencias. |
| `openai-agents` | Paquete del SDK. |
| `.env` | Almacena la configuración y las credenciales. |
| `load_dotenv(override=True)` | Carga las variables y sustituye las existentes. |

## 3. Creación de un agente

**Diagrama del apartado**

```mermaid
flowchart TD
    A[Nombre] --> D[Objeto Agent]
    B[Instrucciones] --> D
    C[Modelo] --> D
    E[Tools opcionales] --> D
    D --> F[Configuración lista, sin inferencia]
    classDef primary fill:#e8e4fa,stroke:#7950c9,color:#242038;
    classDef data fill:#e2edfa,stroke:#3978cc,color:#172c47;
    classDef outcome fill:#e2f2e7,stroke:#31945a,color:#163d28;
    class A primary;
    class D,B,C,E data;
    class F outcome;
```

<!-- Notebook original: celda 5 (índice desde 0) -->
```python

# Make an agent with name, instructions, model

agent = Agent(name="Jokester", instructions="You are a joke teller", model="gpt-5.4-mini")
```

| Parámetro | Descripción |
|---|---|
| `name` | Nombre identificativo del agente. |
| `instructions` | System Prompt que define su comportamiento. |
| `model` | Modelo LLM utilizado. |
| `tools` | Herramientas disponibles (opcional). |

Crear un agente no ejecuta una petición al LLM. Para modelos de otros proveedores puede ser necesaria configuración adicional.

**Resumen de componentes y responsabilidades**

| Componente | Responsabilidad |
|---|---|
| `Agent()` | Crea la configuración del agente. |
| `name` | Identifica al agente. |
| `instructions` | Define su comportamiento. |
| `model` | Selecciona el LLM. |
| `tools` | Declara las herramientas disponibles. |

## 4. Ejecución del agente (Runner)

<!-- Notebook original: celda 6 (índice desde 0) -->
```python
# Run the joke with Runner.run(agent, prompt)

result = await Runner.run(agent, "Tell a joke about Autonomous AI Agents")
```

`Runner.run()` es asíncrona. Sin `await`, devuelve un objeto coroutine.

### Agent Loop

```mermaid
flowchart TD
    A[User Prompt] --> B[Runner]
    B --> C[Agent]
    C --> D[LLM]
    D --> E{Necesita herramientas?}
    E -->|Sí| F[Ejecutar Tool]
    F --> D
    E -->|No| G[Final Output]
```

El Runner gestiona las llamadas al modelo y las herramientas hasta obtener un resultado final o alcanzar una condición de parada. En el ejemplo sin herramientas solo se necesita una llamada al modelo.

**Resumen de componentes y responsabilidades**

| Componente | Responsabilidad |
|---|---|
| `Runner.run()` | Inicia y coordina una ejecución. |
| `await` | Espera el resultado de la coroutine. |
| LLM | Genera respuestas o solicita herramientas. |
| Agent Loop | Repite las interacciones necesarias hasta finalizar o alcanzar una condición de parada. |

## 5. Obtención de resultados

**Diagrama del apartado**

```mermaid
flowchart TD
    A[Runner.run] --> B[Resultado de ejecución]
    B --> C[final_output]
    B --> D[to_input_list]
    C --> E[Respuesta final]
    D --> F[Historial reutilizable]
    classDef primary fill:#e8e4fa,stroke:#7950c9,color:#242038;
    classDef data fill:#e2edfa,stroke:#3978cc,color:#172c47;
    classDef outcome fill:#e2f2e7,stroke:#31945a,color:#163d28;
    class A primary;
    class B,C,D,E data;
    class F outcome;
```

| Atributo o método | Descripción |
|---|---|
| `result.final_output` | Respuesta final del agente. |
| `result.to_input_list()` | Elementos de entrada y salida en formato reutilizable. |

<!-- Notebook original: celda 7 (índice desde 0) -->
```python
# Here is the final output

print(result.final_output)
```

<!-- Notebook original: celda 8 (índice desde 0) -->
```python
# Here is the detail of the LLM calls

result.to_input_list()
```

`to_input_list()` permite reutilizar el historial en posteriores ejecuciones.

**Resumen de componentes y responsabilidades**

| Componente | Responsabilidad |
|---|---|
| `result` | Contiene el resultado de la ejecución. |
| `result.final_output` | Accede a la respuesta final. |
| `result.to_input_list()` | Recupera los elementos reutilizables de conversación. |

## 6. Observabilidad y Tracing

**Diagrama del apartado**

```mermaid
flowchart TD
    A[trace: nombre del workflow] --> B[Runner.run]
    B --> C[Llamadas al modelo]
    B --> D[Llamadas a herramientas]
    C --> E[Traza]
    D --> E
    E --> F[Portal OpenAI Traces]
    classDef primary fill:#e8e4fa,stroke:#7950c9,color:#242038;
    classDef data fill:#e2edfa,stroke:#3978cc,color:#172c47;
    classDef outcome fill:#e2f2e7,stroke:#31945a,color:#163d28;
    class A primary;
    class B,C,D,E data;
    class F outcome;
```

Permite inspeccionar las llamadas al modelo, instrucciones, respuestas, herramientas y tiempos de ejecución.

<!-- Notebook original: celda 10 (índice desde 0) -->
```python
with trace("Telling a joke"):
    result = await Runner.run(agent, "Tell a joke about Autonomous AI Agents")
print(result.final_output)
```

El SDK genera trazas por defecto cuando el tracing está habilitado. `with trace()` permite agruparlas e identificarlas con un nombre.

Portal: [OpenAI Traces](https://platform.openai.com/traces).

El tracing de OpenAI necesita una API Key de OpenAI para asociar las trazas a la cuenta, aunque se utilicen modelos de otros proveedores. Según la lección, el servicio de tracing es gratuito, independientemente del coste de las llamadas al modelo.

| Plataforma | Descripción |
|---|---|
| OpenAI Traces | Observabilidad nativa. |
| Langfuse | Observabilidad de aplicaciones LLM. |
| MLflow | Seguimiento y evaluación de modelos y agentes. |
| Custom Tracer | Implementación personalizada. |

El tracing puede deshabilitarse por configuración o código. En entornos corporativos conviene revisar qué datos se exportan.

En el apartado de ejecución del agente Notifier se muestra cómo inspeccionar también las llamadas a herramientas.

**Resumen de componentes y responsabilidades**

| Componente | Responsabilidad |
|---|---|
| `trace()` | Agrupa e identifica las ejecuciones. |
| OpenAI Traces | Permite inspeccionar las interacciones registradas. |
| API Key de OpenAI | Asocia las trazas exportadas a la cuenta. |
| Configuración de tracing | Controla la recogida de trazas. |

## 7. Streaming

**Diagrama del apartado**

```mermaid
sequenceDiagram
    participant P as Python
    participant R as Runner
    participant L as LLM
    P->>R: run_streamed
    R->>L: Solicitud
    loop Eventos de texto
        L-->>R: Fragmento
        R-->>P: Evento
        P->>P: Mostrar delta
    end
```

Permite recibir la respuesta progresivamente mediante eventos, en lugar de esperar al resultado completo. La lección explica que se utiliza SSE (Server-Sent Events).

<!-- Notebook original: celda 12 (índice desde 0) -->
```python
# Streaming

result = Runner.run_streamed(agent, input="Please tell me 5 jokes about AI Agents.")
async for event in result.stream_events():
    if event.type == "raw_response_event" and isinstance(event.data, ResponseTextDeltaEvent):
        print(event.data.delta, end="", flush=True)
```

| Característica | `run()` | `run_streamed()` |
|---|---|---|
| Respuesta | Completa | Progresiva |
| `await` en la llamada | Sí | No |
| `async for` para eventos | No | Sí |
| Uso típico | Automatizaciones | Interfaces interactivas |

**Resumen de componentes y responsabilidades**

| Componente | Responsabilidad |
|---|---|
| `Runner.run_streamed()` | Inicia una ejecución con streaming. |
| `stream_events()` | Expone los eventos de ejecución. |
| `async for` | Consume los eventos asíncronamente. |
| `ResponseTextDeltaEvent` | Identifica fragmentos de texto. |
| `event.data.delta` | Contiene el fragmento recibido. |
| `flush=True` | Fuerza la escritura inmediata en la salida. |

## 8. Preparación de Pushover

**Diagrama del apartado**

```mermaid
flowchart TD
    A[Archivo .env] --> B[os.getenv]
    B --> C[PUSHOVER_USER]
    B --> D[PUSHOVER_TOKEN]
    C --> E[Configuración de Pushover]
    D --> E
    F[URL API] --> E
    classDef primary fill:#e8e4fa,stroke:#7950c9,color:#242038;
    classDef data fill:#e2edfa,stroke:#3978cc,color:#172c47;
    classDef outcome fill:#e2f2e7,stroke:#31945a,color:#163d28;
    class A primary;
    class B,C,D,E data;
    class F outcome;
```

Instalar las dependencias adicionales si no están disponibles:

```bash
uv add requests python-dotenv
# Alternativa:
pip install requests python-dotenv
```

Pushover requiere un identificador de usuario y un token de aplicación. Se almacenan en variables de entorno, nunca directamente en el código.

Ejemplo didáctico de configuración del fichero `.env`:

```dotenv
PUSHOVER_USER=tu_identificador
PUSHOVER_TOKEN=tu_token
```

Si no se desea utilizar Pushover, se puede sustituir el envío de notificaciones por una escritura en un fichero local.

El notebook comprueba la presencia de las variables y sus prefijos, sin mostrar los secretos. Los prefijos no acreditan que las credenciales sean válidas.

<!-- Notebook original: celda 14 (índice desde 0) -->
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

**Resumen de componentes y responsabilidades**

| Componente | Responsabilidad |
|---|---|
| `PUSHOVER_USER` | Identifica al destinatario. |
| `PUSHOVER_TOKEN` | Identifica y autentica la aplicación. |
| `os.getenv()` | Recupera variables de entorno. |
| `pushover_url` | Define el endpoint HTTP. |
| Comprobación de prefijos | Realiza una comprobación superficial, no autentica las credenciales. |

## 9. Creación de una función Python

**Diagrama del apartado**

```mermaid
sequenceDiagram
    participant P as Python
    participant F as push
    participant S as Pushover
    P->>F: push con mensaje
    F->>F: Construir payload
    F->>S: requests.post
    S-->>F: Respuesta HTTP
    Note over F: El ejemplo no comprueba el estado HTTP
```

Antes de convertirla en una herramienta, podemos definir una función convencional:

<!-- Notebook original: celda 15 (índice desde 0) -->
```python
# Remember this?

def push(message):
    print(f"Push: {message}")
    payload = {"user": pushover_user, "token": pushover_token, "message": message}
    requests.post(pushover_url, data=payload)
```

<!-- Notebook original: celda 16 (índice desde 0) -->
```python
push("HEY!!")
```

<!-- Notebook original: celda 17 (índice desde 0) -->
```python
push
```

Esta función puede invocarse directamente desde Python. El original imprime el mensaje y realiza la petición HTTP, pero no devuelve ni comprueba el estado HTTP. La celda `push` permite inspeccionar la función en Jupyter. La prueba `push("HEY!!")` envía una notificación real si las credenciales son válidas.

**Resumen de componentes y responsabilidades**

| Componente | Responsabilidad |
|---|---|
| `push(message)` | Implementa la acción de notificación. |
| `payload` | Agrupa usuario, token y mensaje. |
| `requests.post()` | Realiza la petición HTTP. |
| `push("HEY!!")` | Prueba directamente la lógica de negocio. |

## 10. Convertir una función en una Tool

**Diagrama del apartado**

```mermaid
flowchart LR
    A[Función Python] --> B[Decorador function_tool]
    B --> C[FunctionTool]
    C --> D[Disponible para el agente]
    classDef primary fill:#e8e4fa,stroke:#7950c9,color:#242038;
    classDef data fill:#e2edfa,stroke:#3978cc,color:#172c47;
    classDef outcome fill:#e2f2e7,stroke:#31945a,color:#163d28;
    class A primary;
    class B,C data;
    class D outcome;
```

OpenAI Agents SDK proporciona el decorador `@function_tool`.

<!-- Notebook original: celda 18 (índice desde 0) -->
```python
# Now this:

@function_tool
def push_tool(message: str) -> str:
    """ Send the given message to the user as a push notification """
    payload = {"user": pushover_user, "token": pushover_token, "message": message}
    result = requests.post(pushover_url, data=payload).status_code
    return f"Push sent with API status code {result}"
```

Los tres elementos importantes son:

| Elemento | Función |
|---|---|
| `@function_tool` | Convierte la función en un objeto `FunctionTool`. |
| Type hints | Permiten generar el esquema de los argumentos, por ejemplo `message: str`. |
| Docstring | Describe la finalidad de la herramienta y sus argumentos para el modelo. |

### ¿Qué es un decorador?

Un decorador recibe una función y devuelve un objeto que puede envolverla, modificar su comportamiento o sustituirla.

**Ejemplo didáctico adicional (no incluido en el notebook):** conceptualmente, estas dos expresiones son equivalentes:

```python
@function_tool
def mi_tool(message: str) -> str:
    """Devuelve el mensaje recibido."""
    return message
```

```python
def mi_tool(message: str) -> str:
    """Devuelve el mensaje recibido."""
    return message

mi_tool = function_tool(mi_tool)
```

En este caso, el resultado no es una función Python convencional, sino un objeto `FunctionTool` que el SDK sabe gestionar.

**Resumen de componentes y responsabilidades**

| Componente | Responsabilidad |
|---|---|
| `@function_tool` | Adapta la función al SDK. |
| Type hints | Definen los tipos de parámetros. |
| Docstring | Describe la finalidad de la herramienta. |
| `FunctionTool` | Encapsula la herramienta y su mecanismo de invocación. |

## 11. ¿Qué genera automáticamente el SDK?

```mermaid
flowchart TD
    A[Funcion Python] --> B[Decorador function_tool]
    C[Type hints] --> B
    D[Docstring] --> B
    B --> E[Objeto FunctionTool]
    E --> F[Nombre y descripcion]
    E --> G[JSON Schema de argumentos]
    E --> H[Mecanismo de ejecucion]
    E --> I[Agent]
```

El notebook inspecciona el objeto y su descripción en dos celdas. Además, el atributo `push_tool.params_json_schema` permite consultar el esquema, aunque no hay una celda dedicada a él en la versión consultada:

<!-- Notebook original: celda 19 (índice desde 0) -->
```python
push_tool
```

<!-- Notebook original: celda 20 (índice desde 0) -->
```python
push_tool.description
```

Ejemplo conceptual simplificado del esquema JSON (no es una salida literal del notebook):

```json
{
  "type": "object",
  "properties": {
    "message": {
      "type": "string",
      "title": "Message"
    }
  },
  "required": ["message"],
  "additionalProperties": false
}
```

El esquema describe los parámetros de entrada, no garantiza el formato de la salida ni el éxito de la operación externa.

**Importante:** `push_tool("Hola")` no funciona como una llamada directa a la función original. Para probar la lógica de negocio directamente, podemos utilizar `push("Hola")`. El Runner se encarga de invocar la herramienta cuando el modelo la solicita.

**Resumen de componentes y responsabilidades**

| Componente | Responsabilidad |
|---|---|
| `push_tool` | Objeto FunctionTool generado. |
| `push_tool.description` | Permite inspeccionar la descripción. |
| `push_tool.params_json_schema` | Expone el esquema de argumentos. |
| JSON Schema | Describe la estructura de entrada; no garantiza el éxito del envío. |
| Runner | Invoca la herramienta cuando el modelo la solicita. |

## 12. Crear un agente con herramientas

**Diagrama del apartado**

```mermaid
flowchart TD
    A[Agent Notifier] --> B[Instrucciones]
    A --> C[Modelo LLM]
    A --> D[tools]
    D --> E[push_tool]
    E --> F[API Pushover]
    classDef primary fill:#e8e4fa,stroke:#7950c9,color:#242038;
    classDef data fill:#e2edfa,stroke:#3978cc,color:#172c47;
    classDef outcome fill:#e2f2e7,stroke:#31945a,color:#163d28;
    class A primary;
    class B,C,D,E data;
    class F outcome;
```

<!-- Notebook original: celda 21 (índice desde 0) -->
```python

notifier = Agent(name="Notifier", model="gpt-5.4-mini", instructions="You notify the user upon request", tools=[push_tool])
```

El parámetro `tools` contiene la lista de herramientas que el modelo puede solicitar. Los demás parámetros se describen en el apartado 3.

**Resumen de componentes y responsabilidades**

| Componente | Responsabilidad |
|---|---|
| `notifier` | Instancia del agente de notificaciones. |
| `instructions` | Define cuándo debe notificar. |
| `tools=[push_tool]` | Pone la herramienta a disposición del modelo. |
| `model` | Identifica el modelo utilizado. |

## 13. Ejecutar el agente Notifier y revisar sus trazas

**Diagrama del apartado**

```mermaid
flowchart TD
    A[Runner.run notifier] --> B[Interacciones con LLM y Tool]
    B --> C[Respuesta final]
    B --> D[Traza Pizza has arrived]
    D --> E[Inspeccionar argumentos y resultado HTTP]
    classDef primary fill:#e8e4fa,stroke:#7950c9,color:#242038;
    classDef data fill:#e2edfa,stroke:#3978cc,color:#172c47;
    classDef outcome fill:#e2f2e7,stroke:#31945a,color:#163d28;
    class A primary;
    class B,C,D data;
    class E outcome;
```

En Jupyter Notebook, donde se admite `await` directamente:

<!-- Notebook original: celda 22 (índice desde 0) -->
```python
with trace("Pizza has arrived"):
    result = await Runner.run(notifier, "Notify the user that the pizza is here")

print(result.final_output)
```

**Nota adicional:** para un script Python convencional, las llamadas con `await` deben situarse dentro de una función `async def`, ejecutada mediante `asyncio.run(main())`. El notebook original no incluye ese script.

### Interpretación de la traza

En el portal OpenAI Traces (apartado 6) se puede inspeccionar la primera llamada al modelo, la solicitud de la herramienta, sus argumentos, el resultado HTTP y la respuesta final. En la demostración, el proceso completo tarda aproximadamente 2,5 segundos y la herramienta devuelve un estado HTTP 200.

Revisar las trazas permite comprobar que la herramienta se ha utilizado realmente y detectar errores o comportamientos inesperados.

**Resumen de componentes y responsabilidades**

| Componente | Responsabilidad |
|---|---|
| `with trace()` | Identifica el workflow de notificación. |
| `Runner.run()` | Ejecuta el Notifier. |
| `result.final_output` | Contiene la respuesta final. |
| Estado HTTP | Aporta evidencia de la respuesta de la API externa. |
| OpenAI Traces | Permite revisar las llamadas y los tiempos. |

## 14. Funcionamiento del Agent Loop con Tools

```mermaid
sequenceDiagram
    participant U as Usuario
    participant R as Runner
    participant L as LLM
    participant T as push_tool
    participant P as Pushover
    U->>R: Notifica que la pizza ha llegado
    R->>L: Instrucciones, mensaje y herramientas
    L-->>R: Tool call con message
    R->>T: Ejecutar herramienta
    T->>P: Enviar notificacion HTTP
    P-->>T: HTTP 200
    T-->>R: Resultado de la herramienta
    R->>L: Resultado de la herramienta
    L-->>R: Respuesta final
    R-->>U: Confirmacion
```

El LLM decide qué herramienta solicitar y con qué argumentos. El SDK interpreta la petición, ejecuta la función Python y devuelve su resultado al modelo. El modelo no ejecuta directamente el código Python.

**Resumen de componentes y responsabilidades**

| Componente | Responsabilidad |
|---|---|
| LLM | Decide si solicita una herramienta y con qué argumentos. |
| Runner | Interpreta la solicitud y ejecuta la herramienta. |
| `push_tool` | Realiza la acción externa. |
| Pushover | Procesa la petición de notificación. |
| Resultado de la Tool | Se devuelve al modelo para continuar el ciclo. |

## 15. Sin SDK vs. con SDK

**Diagrama del apartado**

```mermaid
flowchart TD
    subgraph A[Sin SDK]
        A1[Definir esquema manual] --> A2[Gestionar llamadas y herramientas] --> A3[Implementar loop]
    end
    subgraph B[Con SDK]
        B1[Función con decorador] --> B2[Agent y tools] --> B3[Runner]
    end
    classDef primary fill:#e8e4fa,stroke:#7950c9,color:#242038;
    classDef data fill:#e2edfa,stroke:#3978cc,color:#172c47;
    classDef outcome fill:#e2f2e7,stroke:#31945a,color:#163d28;
    class A primary;
    class A1,A2,A3,B,B1,B2 data;
    class B3 outcome;
```

| Operación | Sin framework | OpenAI Agents SDK |
|---|---|---|
| Definir herramientas | Esquema JSON manual | `@function_tool` |
| Definir parámetros | JSON manual | Type hints |
| Describir herramienta | JSON manual | Docstring |
| Ejecutar herramientas | Código de orquestación propio | `Runner` |
| Gestionar Agent Loop | Implementación propia | Integrado |
| Observabilidad | Implementación o integración propia | Tracing integrado |

**Resumen de componentes y responsabilidades**

| Componente | Responsabilidad |
|---|---|
| `@function_tool` | Automatiza la adaptación de funciones. |
| Type hints y docstring | Proporcionan información para el esquema y la descripción. |
| Runner | Gestiona el ciclo de ejecución. |
| Tracing | Aporta observabilidad integrada. |

## 16. Buenas prácticas

**Diagrama del apartado**

```mermaid
flowchart TD
    A[Definir herramienta e instrucciones] --> B[Probar lógica de negocio]
    B --> C[Ejecutar agente]
    C --> D[Revisar trazas y resultado externo]
    D --> E{Resultado esperado?}
    E -->|No| A
    E -->|Sí| F[Validación completada]
    classDef primary fill:#e8e4fa,stroke:#7950c9,color:#242038;
    classDef data fill:#e2edfa,stroke:#3978cc,color:#172c47;
    classDef outcome fill:#e2f2e7,stroke:#31945a,color:#163d28;
    class A primary;
    class B,C,D,E data;
    class F outcome;
```

- Describir claramente las herramientas y sus argumentos.
- Revisar las instrucciones y las trazas en lugar de asumir que el nombre del agente determina su comportamiento.
- Probar la lógica de negocio de forma independiente.
- Refinar los prompts de forma iterativa cuando el resultado no sea el esperado.
- No mostrar ni registrar credenciales.

### Matices técnicos adicionales

La función del ejemplo utiliza `requests.post()`, que es una operación síncrona. El original no configura timeout ni comprueba explícitamente el éxito del envío; `push_tool` devuelve el código HTTP. Son aspectos a mejorar en producción, no modificaciones del código del instructor. Declarar una función con `async def` no convierte automáticamente una operación bloqueante en asíncrona. Para aplicaciones concurrentes conviene utilizar un cliente HTTP asíncrono o delegar la operación bloqueante a un hilo.

En producción también conviene distinguir explícitamente los errores de envío y controlar las acciones externas que puedan tener efectos no deseados.

**Resumen de componentes y responsabilidades**

| Componente | Responsabilidad |
|---|---|
| Pruebas independientes | Comprueban la lógica sin depender del LLM. |
| Tracing | Facilita detectar fallos de orquestación. |
| Timeout y estado HTTP | Ayudan a controlar fallos de comunicación. |
| Cliente asíncrono o hilo | Evita bloquear el bucle de eventos con operaciones síncronas. |
| Protección de credenciales | Evita exponer secretos. |

## 17. Memory y Sessions

**Diagrama del apartado**

```mermaid
flowchart TD
    A[Nueva ejecución de Runner] --> B{Gestión de historial}
    B -->|Sin memoria| C[Solo nueva entrada]
    B -->|Manual| D[Historial más nueva entrada]
    B -->|Session| E[SDK recupera historial]
    C --> F[LLM]
    D --> F
    E --> F
    F --> G[Resultado]
    G --> H[Guardar historial si procede]
    classDef primary fill:#e8e4fa,stroke:#7950c9,color:#242038;
    classDef data fill:#e2edfa,stroke:#3978cc,color:#172c47;
    classDef outcome fill:#e2f2e7,stroke:#31945a,color:#163d28;
    class A primary;
    class B,C,D,E,F,G data;
    class H outcome;
```

La memoria conversacional permite mantener el contexto entre distintas llamadas a `Runner.run()`. En OpenAI Agents SDK, las sesiones (Sessions) ofrecen un mecanismo para gestionar este historial automáticamente.

### 17.1. Comportamiento sin memoria

```mermaid
flowchart LR
    A[Run 1: Me llamo Ed] --> B[Respuesta 1]
    C[Run 2: Como me llamo] --> D[Sin historial anterior]
    B -. Sin transferencia automática .-> C
    classDef primary fill:#e8e4fa,stroke:#7950c9,color:#242038;
    classDef data fill:#e2edfa,stroke:#3978cc,color:#172c47;
    classDef outcome fill:#e2f2e7,stroke:#31945a,color:#163d28;
    class A primary;
    class B,C data;
    class D outcome;
```

Por defecto, dos llamadas independientes a `Runner.run()` no comparten el historial, aunque utilicen la misma instancia de `Agent`.

<!-- Notebook original: celda 25 (índice desde 0) -->
```python
agent = Agent(name="Assistant", model="gpt-5.4-mini")
```

<!-- Notebook original: celda 26 (índice desde 0) -->
```python
response = await Runner.run(agent, "Hi there. My name is Ed.")
print(response.final_output)
```

<!-- Notebook original: celda 27 (índice desde 0) -->
```python
response = await Runner.run(agent, "What's my name?")
print(response.final_output)
```

Resultado esperado según la demostración: en la primera llamada el agente saluda a Ed; en la segunda no dispone de ese dato.

| Elemento | ¿Se conserva entre llamadas independientes? |
|---|---|
| Nombre del agente | Sí |
| Modelo | Sí |
| Instrucciones | Sí |
| Herramientas | Sí |
| Historial de conversación | No, salvo que se gestione explícitamente |

Dentro de una misma ejecución de `Runner.run()`, el Runner mantiene el contexto necesario para las sucesivas llamadas al modelo y a las herramientas. Una ejecución independiente comienza con una nueva entrada, salvo que se le proporcione el historial o un mecanismo de continuidad.

### 17.2. Gestión manual del historial

`Runner.run()` admite tanto un texto como una lista de elementos de conversación. Podemos utilizar `to_input_list()` para recuperar el historial de una ejecución anterior y añadir el nuevo mensaje.

<!-- Notebook original: celda 29 (índice desde 0) -->
```python
response = await Runner.run(agent, "Hi there. My name is Ed.")
print(response.final_output)
```

<!-- Notebook original: celda 30 (índice desde 0) -->
```python
response.to_input_list()
```

<!-- Notebook original: celda 31 (índice desde 0) -->
```python
next_input = response.to_input_list() + [{"role": "user", "content": "What's my name?"}]
next_input
```

<!-- Notebook original: celda 32 (índice desde 0) -->
```python
response = await Runner.run(agent, next_input)
print(response.final_output)
```

Resultado esperado: que el agente recuerde que el usuario se llama Ed (la redacción concreta puede variar).

Representación conceptual simplificada de `next_input` (la estructura real de los elementos de respuesta puede ser más detallada):

```text
[
    {"role": "user", "content": "Hola, me llamo Ed"},
    {"role": "assistant", "content": "Hola Ed, encantado de conocerte"},
    {"role": "user", "content": "¿Cómo me llamo?"},
]
```

Las instrucciones del sistema siguen asociadas al agente y no es necesario añadirlas manualmente a esta lista. La aplicación puede guardar el historial en memoria, un fichero, un bucket S3 o una base de datos como MongoDB, y recuperarlo para la siguiente ejecución.

```mermaid
flowchart TD
    A[Mensaje del usuario] --> B[Runner.run]
    B --> C[LLM]
    C --> D[Resultado]
    D --> E[to_input_list]
    E --> F[Historial almacenado]
    F --> G[Agregar nuevo mensaje]
    G --> B
```

### 17.3. Gestión automática con SQLiteSession

El SDK permite automatizar la recuperación y el almacenamiento del historial utilizando `SQLiteSession`.

<!-- Notebook original: celda 34 (índice desde 0) -->
```python
# This is created in-memory
# For an on-disk memory, use SQLiteSession("12345", "memory.db")

session = SQLiteSession("12346")
```

<!-- Notebook original: celda 35 (índice desde 0) -->
```python
response = await Runner.run(agent, "Hi there. My name is Ed.", session=session)
print(response.final_output)
```

<!-- Notebook original: celda 36 (índice desde 0) -->
```python
response = await Runner.run(agent, "What's my name?", session=session)
print(response.final_output)
```

Resultado esperado: que el agente recuerde que el usuario se llama Ed (la redacción concreta puede variar).

El parámetro `session` se proporciona al Runner, no al crear el agente. En esta parte el notebook reutiliza la variable `agent` para el Assistant, sustituyendo al Jokester. El SDK recupera el historial de la sesión, incorpora la nueva entrada y almacena los elementos resultantes para futuras ejecuciones.

```mermaid
sequenceDiagram
    participant U as Usuario
    participant R as Runner
    participant S as SQLiteSession
    participant L as LLM
    U->>R: Hola, me llamo Ed
    R->>S: Recuperar historial
    S-->>R: Historial vacío
    R->>L: Mensaje del usuario
    L-->>R: Hola Ed
    R->>S: Guardar conversación
    R-->>U: Hola Ed
    U->>R: Cómo me llamo?
    R->>S: Recuperar historial
    S-->>R: Conversación anterior
    R->>L: Historial y nuevo mensaje
    L-->>R: Te llamas Ed
    R->>S: Guardar nuevos elementos
    R-->>U: Te llamas Ed
```

### 17.4. Memoria en RAM vs. persistencia en disco

```mermaid
flowchart TD
    A[SQLiteSession] --> B[Sin fichero: RAM]
    A --> C[Con fichero: SQLite en disco]
    B --> D[Fin del proceso: historial perdido]
    C --> E[Reabrir misma base e ID: recuperar historial]
    classDef primary fill:#e8e4fa,stroke:#7950c9,color:#242038;
    classDef data fill:#e2edfa,stroke:#3978cc,color:#172c47;
    classDef outcome fill:#e2f2e7,stroke:#31945a,color:#163d28;
    class A primary;
    class B,C,D data;
    class E outcome;
```

El comentario original de la celda 34 propone `SQLiteSession("12345", "memory.db")` para guardar el historial en disco; el ejemplo ejecutado utiliza `SQLiteSession("12346")` en memoria.

| Característica | En memoria | En disco |
|---|---|---|
| Almacenamiento | RAM | Fichero SQLite |
| Persiste tras finalizar el proceso | No | Sí, si se conserva el fichero |
| Uso típico | Pruebas y notebooks | Conversaciones que deben recuperarse posteriormente |

El identificador de sesión es una cadena que permite distinguir conversaciones. En una aplicación web puede asociarse a una conversación identificada mediante una cookie o un identificador de usuario. Para recuperar una conversación persistente deben utilizarse el mismo identificador y la misma base de datos.

### 17.5. Memoria manual vs. Sessions

```mermaid
flowchart TD
    A[Nuevo mensaje] --> B[Gestión manual]
    A --> C[Gestión con Session]
    B --> D[Python recupera y añade historial]
    C --> E[SDK recupera y añade historial]
    D --> F[LLM]
    E --> F
    classDef primary fill:#e8e4fa,stroke:#7950c9,color:#242038;
    classDef data fill:#e2edfa,stroke:#3978cc,color:#172c47;
    classDef outcome fill:#e2f2e7,stroke:#31945a,color:#163d28;
    class A primary;
    class B,C,D,E data;
    class F outcome;
```

| Característica | Gestión manual | SQLiteSession |
|---|---|---|
| Recuperar historial | Código propio | SDK |
| Añadir nuevos mensajes | Código propio | SDK |
| Almacenamiento | Elegido por la aplicación | SQLite |
| Control del historial | Directo | Gestionado por el SDK |
| Integración con Runner | Lista de elementos | `session=session` |

La memoria descrita en esta lección es memoria conversacional o de corto plazo: el modelo recibe el contexto previo como entrada. No implica que el LLM aprenda nuevos conocimientos ni que modifique sus pesos. La persistencia en disco no convierte por sí sola el historial en memoria semántica de largo plazo.

### 17.6. Context Window y crecimiento del historial

```mermaid
flowchart TD
    A[Historial creciente] --> B{Presupuesto de contexto}
    B -->|Suficiente| C[Conservar historial]
    B -->|Insuficiente| D[Truncar elementos]
    B -->|Insuficiente| E[Compactar mediante resumen]
    D --> F[Contexto reducido]
    E --> F
    classDef primary fill:#e8e4fa,stroke:#7950c9,color:#242038;
    classDef data fill:#e2edfa,stroke:#3978cc,color:#172c47;
    classDef outcome fill:#e2f2e7,stroke:#31945a,color:#163d28;
    class A primary;
    class B,C,D,E data;
    class F outcome;
```

Los modelos tienen una ventana de contexto finita. Al acumular mensajes, código, resultados de herramientas o documentos, aumenta el volumen de información que debe procesar el modelo.

La lección plantea dos estrategias para gestionar historiales extensos:

- **Truncamiento (truncation):** conservar únicamente los elementos recientes relevantes.
- **Compactación (compaction):** resumir el historial anterior para reducir su tamaño y mantener la información esencial.

El instructor indica que una conversación ordinaria puede no alcanzar el límite, pero que las aplicaciones de generación de código y los agentes que leen muchos ficheros pueden hacerlo con mayor facilidad. No se proporciona una implementación concreta de compactación en esta lección.

Como consideración técnica adicional, conviene controlar el consumo de tokens, aislar las sesiones por usuario y conversación, proteger los datos almacenados y evitar truncar arbitrariamente pares de llamadas a herramientas y sus resultados.

**Resumen de componentes y responsabilidades**

| Componente | Responsabilidad |
|---|---|
| `to_input_list()` | Recupera el historial para gestión manual. |
| `next_input` | Combina historial y nueva entrada. |
| `SQLiteSession` | Automatiza el almacenamiento y recuperación del historial. |
| `session=session` | Asocia una ejecución del Runner a una sesión. |
| Identificador de sesión | Distingue conversaciones. |
| `memory.db` | Ejemplo de almacenamiento persistente en disco. |
| Context Window | Limita el contexto procesable por el modelo. |
| Truncation | Selecciona una parte del historial. |
| Compaction | Resume el historial para reducir su tamaño. |

## 18. Resumen de conceptos

Una Tool permite que un agente interactúe con sistemas externos. Con OpenAI Agents SDK basta con definir una función Python, describir sus argumentos mediante type hints y docstrings, aplicar `@function_tool` e incorporarla a `tools` del agente. El Runner gestiona la interacción entre el LLM y la herramienta.

| Concepto | Función |
|---|---|
| `Agent` | Define el agente. |
| `Runner` | Ejecuta y orquesta el agente. |
| Agent Loop | Ciclo de interacción entre modelo y herramientas. |
| `trace()` | Agrupa e identifica trazas. |
| `final_output` | Obtiene la respuesta final. |
| `to_input_list()` | Recupera elementos de la conversación. |
| `run_streamed()` | Ejecuta el agente con streaming. |
| `stream_events()` | Permite consumir eventos de ejecución. |
| SSE | Mecanismo de transmisión progresiva de eventos. |
| `Tool` | Permite realizar acciones externas. |
| `@function_tool` | Convierte una función Python en una herramienta del SDK. |
| `FunctionTool` | Objeto que encapsula la herramienta y su mecanismo de ejecución. |
| Type hints | Describen los tipos de los argumentos. |
| Docstring | Describe la finalidad y los argumentos de la herramienta. |
| `params_json_schema` | Esquema JSON de los parámetros de entrada. |
| Memory | Conservación del contexto conversacional entre ejecuciones. |
| Session | Mecanismo de gestión del historial de conversación. |
| `SQLiteSession` | Sesión con almacenamiento SQLite en memoria o disco. |
| `session` | Parámetro del Runner para asociar una ejecución a una sesión. |
| Context Window | Límite de contexto que puede procesar el modelo. |
| Truncation | Reducción del historial conservando una selección de elementos. |
| Compaction | Resumen del historial para reducir el contexto. |

## 19. Fuentes y alcance

- Código: [Ed Donner — 1_lab1.ipynb](https://github.com/ed-donner/agents/blob/main/2_openai/1_lab1.ipynb), rama `main`.
- SHA del blob consultado: `ffc00661f5438b9691ec25082cff471c19d6f645`.
- [Documentación oficial de OpenAI Agents SDK](https://openai.github.io/openai-agents-python/).
- Explicaciones: documento Markdown adjunto y transcripciones de las tres partes del laboratorio.

Las celdas de Python originales se reproducen con sus nombres, comentarios y prompts en inglés, identificadas por su índice (desde cero). Los diagramas, tablas, configuración de instalación y ejemplos conceptuales son material didáctico adicional. El ejercicio final del notebook propone implementar un proyecto de la semana 1 (por ejemplo, el digital twin o el checklist loop) con el SDK.

Validación estática: se ha comprobado la sintaxis Python admitiendo `await` a nivel superior y la correspondencia de los enlaces del índice con los encabezados. No se han ejecutado celdas, llamadas a modelos ni notificaciones Pushover.
