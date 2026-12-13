---
title: Section 5 - AI-901 - Implement generative AI apps and agents by using Foundry
aliases:
  - AI-901 Section 5
  - Microsoft Foundry
tags:
  - AI-901
  - Azure
  - Foundry
  - Generative-AI
  - AI-Agents
  - Python
status: studying
---

# Section 5 - AI-901 - Implement generative AI apps and agents by using Foundry

> [!abstract] Objetivo
> Aprender a desplegar y probar modelos generativos en Microsoft Foundry, crear clientes ligeros en Python y configurar, publicar e invocar agentes de IA.

## Índice

- [[#1. Microsoft Foundry]]
- [[#2. Deploy a model and interact with it in the Foundry portal]]
- [[#3. Foundry Playground]]
- [[#4. Create a lightweight chat client using the Foundry SDK]]
- [[#5. Create and test a single-agent solution in the Foundry portal]]
- [[#6. Create a lightweight client for an agent]]
- [[#7. Chat Completions API vs Responses API]]
- [[#8. Seguridad y troubleshooting]]
- [[#9. Cheat sheet]]
- [[#10. Preguntas de examen]]
- [[#11. Checklist de estudio]]
- [[#12. Referencias]]

## 1. Microsoft Foundry

Microsoft Foundry es una plataforma para desarrollar, desplegar y gestionar aplicaciones y agentes de inteligencia artificial. El portal está disponible en https://ai.azure.com.

| Componente | Función |
|---|---|
| Subscription | Suscripción de Azure donde se aprovisionan los recursos. |
| Resource Group | Agrupación lógica de recursos Azure. |
| Foundry Resource | Recurso que proporciona capacidades de IA. |
| Foundry Project | Entorno de trabajo para desarrollar soluciones de IA. |
| Model Catalog | Descubrimiento y selección de modelos. |
| Model Deployment | Modelo habilitado para su consumo. |
| Playground | Pruebas interactivas sin desarrollar código. |
| Agent Service | Configuración y ejecución de agentes. |
| Foundry SDK | Acceso programático a Foundry. |

```mermaid
flowchart TD
    S[Azure Subscription] --> RG[Resource Group]
    RG --> F[Foundry Resource]
    F --> P[Foundry Project]
    F --> M[Model Deployments]
    P --> A[AI Agents]
    P --> G[Playground]
    M --> A
    M --> G
    C[Python Client] --> M
    C --> A
```

> [!important] EXAM TIP
> Un Foundry Project no equivale a un Resource Group. El diagrama es conceptual, no una representación exhaustiva de los recursos ARM.

## 2. Deploy a model and interact with it in the Foundry portal

### 2.1. Crear un proyecto

1. Acceder a https://ai.azure.com con una cuenta Azure.
2. Crear o seleccionar un proyecto.
3. Configurar nombre, suscripción, grupo de recursos y región.
4. Crear los recursos necesarios.

La región es importante: no todos los modelos ni tipos de despliegue están disponibles en todas las regiones. El curso menciona East US y North Europe como ejemplos, no como garantías de disponibilidad.

### 2.2. Model Catalog y Model Card

En el portal del curso: **Discover → Models**. Se pueden filtrar modelos por proveedor, como OpenAI, Anthropic, Microsoft (Phi, MAI) y DeepSeek. El catálogo evoluciona con el tiempo.

La **Model Card** permite consultar:

| Campo | Descripción |
|---|---|
| Provider | Proveedor del modelo. |
| Capabilities | Capacidades disponibles. |
| Modalities | Tipos de entrada y salida. |
| Context window | Capacidad de contexto. |
| Use cases | Escenarios adecuados. |
| Out-of-scope use cases | Escenarios fuera del alcance recomendado. |
| Pricing | Coste de utilización. |

En la demostración se selecciona **DeepSeek-V3.2**, con entrada y salida de texto.

### 2.3. Desplegar el modelo

Seleccionar Deploy, aceptar los términos y utilizar los ajustes predeterminados o personalizados.

| Parámetro | Función |
|---|---|
| Deployment name | Identificador que utiliza la aplicación. |
| Model version | Versión del modelo. |
| Deployment type | Modalidad de despliegue. |
| TPM | Capacidad de tokens por minuto. |
| Guardrails | Controles de seguridad aplicables. |

```mermaid
flowchart LR
    A[Model Catalog] --> B[Model Card]
    B --> C[Deploy]
    C --> D[Model Deployment]
    D --> E[Playground]
    D --> F[SDK / API]
```

> [!note] Aclaración técnica complementaria
> Global Standard es la modalidad mostrada en la demo, no la única existente. También existen modalidades regionales, Data Zone, Provisioned y Batch según el modelo. Global Standard no garantiza inferencia exclusiva en la región del recurso.

### 2.4. Cuotas y capacidad

- **TPM (Tokens Per Minute):** capacidad de tokens por minuto; ejemplo del curso: 2000 TPM.
- **RPM (Requests Per Minute):** peticiones por minuto.
- **Context window:** máximo contexto que admite el modelo, sujeto a sus límites de entrada y salida.
- **Quota:** capacidad disponible para asignar a despliegues.

> [!warning]
> Un límite TPM controla la velocidad de consumo, no establece un presupuesto monetario máximo. Si se supera un límite de inferencia puede producirse HTTP 429.

Si falla el despliegue, comprobar región, disponibilidad del modelo, modalidad, cuota y términos del proveedor.

## 3. Foundry Playground

Entorno de pruebas interactivas para experimentar con un modelo desplegado. Permite enviar prompts, modificar instrucciones, comparar respuestas y ajustar parámetros. Los archivos adjuntos dependen del modelo y de la interfaz; DeepSeek no admite esa opción en la demostración.

### 3.1. System Prompt vs User Prompt

| System Prompt | User Prompt |
|---|---|
| Define rol, comportamiento, tono y restricciones. | Define la petición concreta del usuario. |
| Normalmente lo establece el desarrollador. | Cambia durante la conversación. |

**System prompt:**

```text
You are a helpful Azure AI tutor for beginner students.
Explain concepts simply using short answers and bullet points.
```

**User prompt:**

```text
Explain cloud computing.
```

### 3.2. Prompt Engineering

Diseño y optimización de instrucciones para obtener resultados adecuados. Se puede comparar el mismo prompt entre varios modelos desplegados.

Técnicas complementarias: role prompting, zero-shot, few-shot, contexto, restricciones y formato de salida.

### 3.3. Temperature y otros parámetros

| Parámetro | Función |
|---|---|
| Temperature | Controla la variabilidad de la selección de tokens. |
| Top P | Limita candidatos según probabilidad acumulada. |
| Max output tokens | Limita la longitud de generación. |
| Frequency penalty | Penaliza repetición frecuente de tokens. |
| Presence penalty | Favorece diversidad de tokens. |

Los parámetros adicionales a temperature son ampliaciones de estudio; su disponibilidad depende del modelo y API.

> [!important] EXAM TIP
> Temperatura baja: menor variabilidad. Temperatura alta: mayor diversidad. Una temperatura de cero no garantiza exactitud factual ni elimina alucinaciones.

## 4. Create a lightweight chat client using the Foundry SDK

### 4.1. Objetivo y arquitectura

Crear un cliente Python que carga configuración, solicita entrada, llama al modelo, muestra la respuesta y repite hasta Ctrl+C.

```mermaid
flowchart TD
    U[Usuario / Terminal] --> C[chatclient.py]
    E[config.env] --> C
    C --> O[OpenAI Client]
    O -->|HTTPS| M[Foundry Model Deployment]
    M -->|Response| O
    O --> C
    C --> H[Conversation History]
```

### 4.2. Estructura y dependencias

```text
lesson4-2/
├── chatclient.py
├── config.env.example
├── config.env
└── requirements.txt
```

`requirements.txt`:

```text
openai
python-dotenv>=1.0.0
```

El paquete `openai` permite consumir APIs compatibles incluso si el modelo no pertenece a OpenAI. `python-dotenv` carga variables de entorno.

### 4.3. Configuración

```ini
AZURE_FOUNDRY_ENDPOINT=https://your-endpoint
AZURE_FOUNDRY_API_KEY=your-api-key
AZURE_FOUNDRY_MODEL=DeepSeek-V3-2
SYSTEM_PROMPT=You are a helpful assistant.
```

Obtener el endpoint, clave y nombre del despliegue desde Foundry. Usar la URL base exacta del ejemplo del despliegue, incluyendo la ruta API si corresponde.

### 4.4. Crear el cliente

```python
import os
from dotenv import load_dotenv
from openai import OpenAI

load_dotenv("config.env")
client = OpenAI(
    base_url=os.environ["AZURE_FOUNDRY_ENDPOINT"].rstrip("/"),
    api_key=os.environ["AZURE_FOUNDRY_API_KEY"]
)
model = os.environ["AZURE_FOUNDRY_MODEL"]
```

Construir el objeto cliente no demuestra que la autenticación sea válida: eso se comprueba al realizar la petición.

### 4.5. Chat Completions API

```python
response = client.chat.completions.create(
    model=model,
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "Explain cloud computing."}
    ]
)
print(response.choices[0].message.content)
```

| Elemento | Función |
|---|---|
| `model` | Nombre del despliegue. |
| `messages` | Lista de mensajes de la conversación. |
| `choices[0]` | Primer resultado generado. |
| `message.content` | Contenido textual. |

Roles: `system` (instrucciones), `user` (petición), `assistant` (respuesta), `tool` (resultado de herramienta, si compatible).

### 4.6. Código completo del cliente

Adaptación didáctica de [lesson4-2](https://github.com/gottagetgit/ai901coursedemos/tree/main/lesson4-2).

```python
import os
from dotenv import load_dotenv
from openai import OpenAI

load_dotenv("config.env")
client = OpenAI(
    base_url=os.environ["AZURE_FOUNDRY_ENDPOINT"].rstrip("/"),
    api_key=os.environ["AZURE_FOUNDRY_API_KEY"]
)
model = os.environ["AZURE_FOUNDRY_MODEL"]
conversation = [{"role": "system", "content": os.getenv(
    "SYSTEM_PROMPT", "You are a helpful assistant."
)}]

while True:
    try:
        user_input = input("You: ").strip()
    except (KeyboardInterrupt, EOFError):
        print("\nGoodbye!")
        break
    if not user_input:
        continue
    conversation.append({"role": "user", "content": user_input})
    try:
        response = client.chat.completions.create(
            model=model, messages=conversation
        )
        answer = response.choices[0].message.content
        conversation.append({"role": "assistant", "content": answer})
        print(f"Assistant: {answer}")
    except Exception as error:
        conversation.pop()
        print(f"API error: {error}")
```

### 4.7. Conversation history

```mermaid
sequenceDiagram
    participant U as User
    participant C as Python Client
    participant M as Model
    U->>C: My name is Ricard
    C->>M: System + User message
    M-->>C: Nice to meet you
    U->>C: What is my name?
    C->>M: System + User + Assistant + New user message
    M-->>C: Your name is Ricard
```

El cliente mantiene y reenvía la lista de mensajes. Un historial creciente aumenta los tokens de entrada, puede incrementar el coste y alcanzar el límite de contexto. No es memoria persistente por sí mismo.

### 4.8. Lab: ejecutar el cliente (macOS / Linux)

```bash
git clone https://github.com/gottagetgit/ai901coursedemos.git
cd ai901coursedemos/lesson4-2
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp config.env.example config.env
# Editar config.env con los valores reales
python chatclient.py
```

Prompt de prueba: `Tell me a fun fact about AI that will blow my mind.`

> [!tip] EXAM TIP
> Memorizar `client.chat.completions.create(model=..., messages=...)` y `response.choices[0].message.content`.

## 5. Create and test a single-agent solution in the Foundry portal

### 5.1. Qué es un agente

El curso presenta el agente como una capa de orquestación sobre un modelo: interpreta la tarea, dirige los pasos y puede utilizar herramientas y datos si están configurados.

```mermaid
flowchart TD
    U[User Request] --> A[Foundry Agent]
    I[Instructions] --> A
    A <--> M[Language Model]
    A <--> T[Tools / APIs]
    A <--> K[Knowledge Sources]
    A --> R[Response]
```

| Modelo | Agente |
|---|---|
| Genera respuestas a partir del contexto recibido. | Usa un modelo y una configuración de comportamiento. |
| Puede soportar tool calling. | Puede coordinar herramientas y varios pasos. |
| La aplicación puede gestionar la orquestación. | La plataforma puede gestionar parte de la orquestación. |

### 5.2. Crear y probar un agente

1. Abrir el proyecto en Foundry y acceder a **Build → Agents → Create agent** (ruta de la demo).
2. Asignar nombre: `ai901agent`.
3. Seleccionar el despliegue DeepSeek utilizado anteriormente.
4. Configurar instrucciones.
5. Probar en el Playground con `Explain Foundry agents to me.`
6. Modificar las instrucciones para experimentar con el tono.
7. Añadir herramientas o conocimiento si es necesario (no se añaden en la demo simple).
8. Guardar y publicar el agente; consultar nombre, versión y endpoints.

Instrucciones iniciales del curso:

```text
You are a helpful Azure AI tutor for beginner students.
Explain concepts simply using short answers and bullet points.
```

Después se modifica el tono para que sea más amistoso, humorístico y algo sarcástico.

El profesor menciona Google Drive como ejemplo de herramienta que podría buscar archivos a los que se haya concedido acceso. No demuestra esa integración.

> [!note] Versionado
> El agente publicado en el ejemplo aparece como V2. Hay que utilizar el identificador de versión real que requiera la API, no asumir que la etiqueta visual y el valor API son idénticos.

## 6. Create a lightweight client for an agent

### 6.1. Diferencia de arquitectura

```mermaid
flowchart TD
    P[Python Client] --> A[AIProjectClient]
    E[DefaultAzureCredential] --> A
    A --> O[get_openai_client]
    O --> R[responses.create]
    N[Agent name and version] --> R
    R --> S[Foundry Agent]
    S --> M[Model + Instructions + Optional Tools]
```

### 6.2. Dependencias y configuración

`requirements.txt` del repositorio:

```text
azure-ai-projects>=2.1.0
azure-identity
openai
python-dotenv>=1.0.0
```

```ini
AZURE_FOUNDRY_ENDPOINT=https://your-resource.services.ai.azure.com/api/projects/your-project
AZURE_FOUNDRY_AGENT_NAME=ai901agent
AZURE_FOUNDRY_AGENT_VERSION=2
```

El endpoint mostrado es ilustrativo: copiar el endpoint real del proyecto. El archivo de ejemplo del profesor contiene una API Key que su cliente no utiliza, pues emplea `DefaultAzureCredential`.

### 6.3. Autenticación y AIProjectClient

```python
from azure.ai.projects import AIProjectClient
from azure.identity import DefaultAzureCredential

project_client = AIProjectClient(
    endpoint=endpoint,
    credential=DefaultAzureCredential()
)
openai_client = project_client.get_openai_client()
```

`DefaultAzureCredential` utiliza una cadena de credenciales compatibles con el entorno, por ejemplo Azure CLI en desarrollo local o Managed Identity en Azure. La identidad debe disponer de permisos RBAC apropiados.

### 6.4. Agent reference y Responses API

```python
agent_reference = {
    "agent_reference": {
        "name": agent_name,
        "version": agent_version,
        "type": "agent_reference"
    }
}
response = openai_client.responses.create(
    input=[{"role": "user", "content": "Tell me a joke."}],
    extra_body=agent_reference
)
print(response.output_text)
```

`extra_body` incorpora la referencia al agente en la petición. El agente aplica las instrucciones almacenadas en su configuración.

### 6.5. Previous response ID

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Foundry Agent
    C->>A: Input + agent_reference
    A-->>C: output_text + response.id
    C->>A: New input + previous_response_id + agent_reference
    A-->>C: Contextual response + new response.id
```

`previous_response_id` permite continuar desde una respuesta previa sin reconstruir manualmente todo el historial. No implica memoria ilimitada ni que el contexto anterior sea gratuito.

### 6.6. Código completo del agente

Adaptación didáctica de [lesson4-4](https://github.com/gottagetgit/ai901coursedemos/tree/main/lesson4-4).

```python
import os
from dotenv import load_dotenv
from azure.ai.projects import AIProjectClient
from azure.identity import DefaultAzureCredential

load_dotenv("config.env")
project_client = AIProjectClient(
    endpoint=os.environ["AZURE_FOUNDRY_ENDPOINT"],
    credential=DefaultAzureCredential()
)
openai_client = project_client.get_openai_client()
agent_reference = {
    "agent_reference": {
        "name": os.environ["AZURE_FOUNDRY_AGENT_NAME"],
        "version": os.environ["AZURE_FOUNDRY_AGENT_VERSION"],
        "type": "agent_reference"
    }
}
previous_response_id = None

while True:
    try:
        user_input = input("You: ").strip()
    except (KeyboardInterrupt, EOFError):
        print("\nGoodbye!")
        break
    if not user_input:
        continue
    kwargs = {
        "input": [{"role": "user", "content": user_input}],
        "extra_body": agent_reference
    }
    if previous_response_id:
        kwargs["previous_response_id"] = previous_response_id
    try:
        response = openai_client.responses.create(**kwargs)
        previous_response_id = response.id
        print(f"Assistant: {response.output_text}")
    except Exception as error:
        print(f"API error: {error}")
```

### 6.7. Lab: ejecutar el agente

Desde el directorio raíz del repositorio:

```bash
cd lesson4-4
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp config.env.example config.env
# Editar config.env con los valores reales
az login
python chatclient.py
```

Prompts del curso:

```text
Explain how solar energy can be used with cloud computing. What about at night?
There is no sun at night.
```

Observar cómo el agente aplica el tono humorístico configurado y conserva el contexto.

## 7. Chat Completions API vs Responses API

| Característica | Chat Completions (demo modelo) | Responses (demo agente) |
|---|---|---|
| Cliente | `OpenAI` | `AIProjectClient` + `get_openai_client()` |
| Autenticación demo | API Key | Entra ID |
| Endpoint demo | Model endpoint | Project endpoint |
| Método | `chat.completions.create()` | `responses.create()` |
| Entrada | `messages` | `input` |
| Salida | `choices[0].message.content` | `output_text` |
| Historial demo | Lista de mensajes | `previous_response_id` |
| Identificador | `model` | `agent_reference` en `extra_body` |

> [!important]
> Estas diferencias describen los dos ejemplos del curso, no limitaciones universales de las APIs. Responses API también puede utilizarse con modelos compatibles sin agentes.

## 8. Seguridad y troubleshooting

> [!info] Ampliación técnica
> Esta sección reúne recomendaciones complementarias a las notas del curso.

| Control | Función |
|---|---|
| API Key | Autenticación basada en secreto. |
| Entra ID / RBAC | Identidad, autenticación y autorización. |
| Managed Identity | Evita almacenar credenciales en aplicaciones Azure compatibles. |
| Guardrails / content filters | Mitigan determinados riesgos de contenido. |
| Prompt shields | Mitigan determinados ataques de prompt injection. |
| Tool permissions | Limita las acciones de herramientas. |
| Monitoring | Permite detectar errores y abuso. |
| Human approval | Control adicional para acciones sensibles. |

Nunca almacenar claves en el código ni subirlas a GitHub. Un system prompt no es una frontera de seguridad.

`.gitignore`:

```gitignore
config.env
.env
.venv/
__pycache__/
*.pyc
```

| HTTP | Causa posible | Acción |
|---|---|---|
| 400 | Parámetros inválidos | Revisar petición y compatibilidad. |
| 401 | Credencial inválida | Revisar autenticación. |
| 403 | Permisos o red | Revisar RBAC y acceso de red. |
| 404 | Recurso o endpoint incorrecto | Revisar URL, deployment y agente. |
| 429 | Rate limit o capacidad | Revisar cuotas y reintentar con backoff. |
| 500 / 503 | Error del servicio | Revisar estado y aplicar reintentos controlados. |

## 9. Cheat sheet

| Concepto | Recordatorio |
|---|---|
| Model Catalog | Descubrir modelos. |
| Model Card | Capacidades, modalidades, contexto y casos de uso. |
| Deployment | Habilitar modelo para consumo. |
| Playground | Probar sin código. |
| System Prompt | Comportamiento. |
| User Prompt | Petición concreta. |
| Temperature | Variabilidad, no exactitud. |
| TPM / RPM | Capacidad por minuto. |
| `OpenAI()` | Cliente compatible con API OpenAI. |
| `chat.completions.create()` | Enviar mensajes. |
| `choices[0].message.content` | Texto de Chat Completions. |
| `AIProjectClient` | Cliente de proyecto. |
| `DefaultAzureCredential()` | Autenticación Azure. |
| `get_openai_client()` | Obtener cliente OpenAI del proyecto. |
| `responses.create()` | Generar respuesta. |
| `agent_reference` | Nombre y versión del agente. |
| `extra_body` | Campos adicionales de petición. |
| `output_text` | Texto de Responses API. |
| `response.id` | Identificador de respuesta. |
| `previous_response_id` | Encadenar contexto. |

## 10. Preguntas de examen

Preguntas propias, no preguntas oficiales. Las respuestas se pueden desplegar mediante callouts plegables de Obsidian.

### Question 1

**Which component allows testing a deployed model without writing code?**

- A. Model Catalog
- B. Playground
- C. Key Vault
- D. AIProjectClient

> [!success]- Respuesta
> **B. Playground** — Playground permite pruebas interactivas.

### Question 2

**Which parameter controls generation variability?**

- A. Endpoint
- B. TPM
- C. Temperature
- D. Deployment name

> [!success]- Respuesta
> **C. Temperature** — Temperature controla la variabilidad de selección de tokens.

### Question 3

**What defines the expected behavior of a model?**

- A. System prompt
- B. User prompt
- C. API key
- D. Response ID

> [!success]- Respuesta
> **A. System prompt** — System prompt define instrucciones y tono.

### Question 4

**Which method sends a Chat Completions request?**

- A. client.messages.send()
- B. client.chat.completions.create()
- C. client.agent.run()
- D. client.model.execute()

> [!success]- Respuesta
> **B. client.chat.completions.create()** — Es el método utilizado en el cliente del modelo.

### Question 5

**How do you retrieve the first Chat Completions textual response?**

- A. response.output_text
- B. response.id
- C. response.choices[0].message.content
- D. response.input

> [!success]- Respuesta
> **C. response.choices[0].message.content** — choices contiene los resultados.

### Question 6

**Which class provides Azure identity authentication?**

- A. OpenAIResponse
- B. DefaultAzureCredential
- C. AgentReference
- D. ChatCompletion

> [!success]- Respuesta
> **B. DefaultAzureCredential** — Selecciona credenciales compatibles con el entorno.

### Question 7

**Which parameter chains Responses API requests?**

- A. temperature
- B. model
- C. previous_response_id
- D. api_key

> [!success]- Respuesta
> **C. previous_response_id** — Referencia la respuesta anterior.

### Question 8

**Which property retrieves Responses API text?**

- A. response.messages
- B. response.output_text
- C. response.id
- D. response.model

> [!success]- Respuesta
> **B. response.output_text** — output_text contiene el texto agregado.

### Question 9

**What does TPM mean?**

- A. Transactions per model
- B. Tokens per minute
- C. Tools per message
- D. Total prompt memory

> [!success]- Respuesta
> **B. Tokens per minute** — Tokens por minuto.

### Question 10

**Does zero temperature guarantee factual accuracy?**

- A. Yes
- B. Only for agents
- C. No
- D. Only with Global Standard

> [!success]- Respuesta
> **C. No** — No elimina alucinaciones.

### Question 11

**How do you obtain an OpenAI client from AIProjectClient?**

- A. get_openai_client()
- B. create_model()
- C. get_api_key()
- D. create_response()

> [!success]- Respuesta
> **A. get_openai_client()** — Obtiene el cliente asociado al proyecto.

### Question 12

**What does agent_reference identify?**

- A. Subscription
- B. Agent to invoke
- C. User identity
- D. Token limit

> [!success]- Respuesta
> **B. Agent to invoke** — Identifica el agente y su versión cuando se especifica.

### Question 13

**What should you check if a model cannot be deployed?**

- A. System prompt only
- B. Python version only
- C. Regional availability and quota
- D. Conversation history

> [!success]- Respuesta
> **C. Regional availability and quota** — Comprobar región, tipo de despliegue y capacidad.

### Question 14

**Preferred authentication for compatible Azure production workloads?**

- A. Hardcoded keys
- B. Managed Identity
- C. Anonymous access
- D. Keys in GitHub

> [!success]- Respuesta
> **B. Managed Identity** — Evita gestionar secretos directamente.

### Question 15

**Does Global Standard guarantee inference in the resource region?**

- A. Yes
- B. No
- C. Only for Python
- D. Only at temperature zero

> [!success]- Respuesta
> **B. No** — Puede distribuir inferencia globalmente.

## 11. Checklist de estudio

- [ ] Crear proyecto Foundry.
- [ ] Interpretar Model Card y seleccionar modelo.
- [ ] Desplegar y probar modelo en Playground.
- [ ] Diferenciar system prompt y user prompt.
- [ ] Comprender temperature, TPM y context window.
- [ ] Crear cliente Python y utilizar Chat Completions API.
- [ ] Gestionar historial de mensajes.
- [ ] Crear, probar y publicar un agente.
- [ ] Comprender DefaultAzureCredential y AIProjectClient.
- [ ] Invocar agente mediante Responses API.
- [ ] Comprender agent_reference y previous_response_id.
- [ ] Diferenciar las dos arquitecturas de cliente.
- [ ] Resolver las 15 preguntas de examen.

## 12. Referencias

- Fuente principal: transcripción facilitada del curso AI-901 (secciones repetidas consolidadas).
- [Repositorio del curso](https://github.com/gottagetgit/ai901coursedemos/)
- [Cliente del modelo — lesson4-2](https://github.com/gottagetgit/ai901coursedemos/tree/main/lesson4-2)
- [Cliente del agente — lesson4-4](https://github.com/gottagetgit/ai901coursedemos/tree/main/lesson4-4)
- [Microsoft Foundry](https://ai.azure.com)
- [Microsoft Learn — guía AI-901](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-901)

> [!warning] Alcance y validación
> Se han eliminado duplicados y se han incluido aclaraciones técnicas, diagramas, ejemplos adaptados y preguntas propias. Los ejemplos se basan en el repositorio consultado, pero no se han ejecutado contra Azure. La interfaz del portal, disponibilidad de modelos, endpoints y versiones de SDK pueden variar. La documentación no presupone que los apartados complementarios sean objetivos oficiales adicionales del examen.
