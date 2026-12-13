# Agentic AI — Semana 1: Foundations

> Ed Donner · Laboratorios 1–4 y notebook Extra · Guía de estudio unificada para Obsidian.

[Volver a la ruta del curso](README.md)

## Índice

- [[#1. Preparación y mapa de la semana]]
  - [[#1.1. Instalación y diagnóstico del entorno (día 1)]]
- [[#2. Lab 1 — Primeras llamadas a LLM y evaluación]]
  - [[#2.1. Cliente y mensajes]]
  - [[#2.2. Generador de preguntas, respuesta y evaluador]]
  - [[#2.3. Resultado observado y ejercicio de Prompt Chaining]]
- [[#2A. Día 2 — Teoría: agentes, workflows y patrones de diseño]]
  - [[#2A.1. Qué es un agente y qué es un workflow]]
  - [[#2A.2. Prompt Chaining]]
  - [[#2A.3. Routing]]
  - [[#2A.4. Parallelization]]
  - [[#2A.5. Orchestrator-Workers]]
  - [[#2A.6. Evaluator-Optimizer]]
  - [[#2A.7. Agents — patrón abierto]]
  - [[#2A.8. Comparativa de patrones]]
  - [[#2A.9. Riesgos, evaluación y criterios de arquitectura]]
- [[#3. Lab 2 — Proveedores y LLM as a Judge]]
  - [[#3.0. Familias de modelos y estrategia de selección (día 3)]]
  - [[#3.1. Clientes compatibles con OpenAI]]
  - [[#3.2. Comparación de respuestas y Ollama]]
  - [[#3.2A. Resultados de la demostración y diferencias de versión]]
  - [[#3.2B. Ollama: ejecución local y diagnóstico]]
  - [[#3.3. Evaluador y clasificación JSON]]
  - [[#3.4. Resultado del juez y patrones utilizados]]
- [[#4. Lab 3 — Digital Twin y primer Agent Loop]]
  - [[#4.0. Panorama de productos y frameworks (día 4)]]
  - [[#4.0A. Qué significa realmente Tool Calling y autonomía]]
  - [[#4.1. Contexto profesional y System Prompt]]
  - [[#4.2. Historial y Gradio]]
  - [[#4.2A. Memoria aparente y pruebas de la interfaz]]
  - [[#4.3. Function Calling sin framework]]
  - [[#4.3A. Primera implementación: una sola llamada a herramienta]]
  - [[#4.4. Del if al while]]
  - [[#4.5. Validación del Agent Loop y guardrail propuesto]]
- [[#5. Lab 4 — Digital Twin con varias herramientas]]
  - [[#5.0. Context Engineering (día 5)]]
  - [[#5.1. Pushover y funciones de negocio]]
  - [[#5.1A. Configuración de Pushover y prueba de conectividad]]
  - [[#5.2. Esquemas y dispatcher]]
  - [[#5.2A. Del dispatcher explícito al mapa de herramientas]]
  - [[#5.3. Agent Loop generalizado]]
  - [[#5.3A. Context Engineering aplicado y pruebas del Digital Twin]]
  - [[#5.4. Modularización y despliegue]]
  - [[#5.5. De notebook a aplicación mantenible]]
  - [[#5.6. Despliegue del Digital Twin: vídeo original y actualización del repositorio]]
    - [[#5.6.1. Hugging Face Spaces — procedimiento mostrado en el vídeo]]
    - [[#5.6.2. Render — alternativa documentada posteriormente]]
  - [[#5.7. Operación, costes y evolución]]
- [[#6. Extra — Agent Loop con checklist y TUI]]
  - [[#6.1. Estado y herramientas]]
  - [[#6.2. Planificación y ejecución]]
  - [[#6.3. Demostración del Extra: hacer visible el Agent Loop]]
- [[#7. Comparativa con OpenAI Agents SDK]]
- [[#8. Resumen global de conceptos]]
- [[#9. Fuentes y alcance]]
  - [[#Transcripciones incorporadas]]

## 1. Preparación y mapa de la semana

Esta semana estudia los fundamentos de Agentic AI **sin utilizar OpenAI Agents SDK**. Se emplea directamente el cliente Python de OpenAI y se construye el Agent Loop a mano. Es la base conceptual de lo que el framework automatiza en la segunda semana.

```mermaid
flowchart LR
    A[Lab 1: API y mensajes] --> B[Lab 2: varios LLM y juez]
    B --> C[Lab 3: Digital Twin y Tools]
    C --> D[Lab 4: varias Tools y despliegue]
    D --> E[Extra: checklist y Agent Loop]
    E --> F[Semana 2: Agents SDK]
    classDef step fill:#e8e4fa,stroke:#7950c9,color:#242038
    class A,B,C,D,E,F step
```

Desde la raíz del repositorio, con `uv` instalado:

```bash
uv sync
```

Seleccionar el kernel `.venv` en Jupyter/Cursor y ejecutar las celdas con Shift+Enter. El `.env` se guarda en la raíz y no se publica. Ejemplo de variables (sin credenciales reales):

```dotenv
OPENAI_API_KEY=tu_clave
GOOGLE_API_KEY=tu_clave
ANTHROPIC_API_KEY=tu_clave
PUSHOVER_USER=tu_identificador
PUSHOVER_TOKEN=tu_token
```

Los proveedores alternativos son opcionales. En esta guía se incluyen extractos del código de los notebooks y ejemplos didácticos abreviados identificados como tales; no es una transcripción exhaustiva de todas las celdas.

| Componente | Responsabilidad |
|---|---|
| `uv sync` | Sincroniza las dependencias del proyecto. |
| `.venv` | Entorno Python aislado. |
| Jupyter | Ejecuta y permite inspeccionar las celdas interactivamente. |
| `.env` | Almacena configuración y secretos fuera del código. |
| `load_dotenv(override=True)` | Carga variables y sustituye las existentes si corresponde. |

### 1.1. Instalación y diagnóstico del entorno (día 1)

La transcripción divide la preparación en cinco pasos: instalar un IDE (Cursor o VS Code), clonar el repositorio, sincronizar el entorno con uv, configurar el proveedor de inferencia y guardar las claves en `.env`. El instructor utiliza las guías del repositorio y su FAQ como recursos de resolución de problemas. El entorno del proyecto debe abrirse desde la carpeta `agents`, no desde su carpeta padre.

```bash
# Ejemplo de comandos para macOS/Linux
git --version
mkdir -p ~/projects
cd ~/projects
git clone https://github.com/ed-donner/agents.git
cd agents
uv --version
uv sync
```

En Windows se puede realizar el mismo proceso con PowerShell; comprobar permisos de scripts, rutas largas y herramientas de compilación si surge un problema. En macOS, comprobar las herramientas de línea de comandos de Xcode si Git no está disponible. Si intervienen controles corporativos, diagnosticar los bloqueos con el administrador: no desactivar protecciones de seguridad indiscriminadamente. Instalar las extensiones Python y Jupyter, seleccionar el kernel del entorno `.venv` y ejecutar las celdas en orden. La posición visual de una celda no determina cuándo se ejecutó.

```mermaid
flowchart TD
    A[IDE y Git] --> B[Clonar agents]
    B --> C[uv sync]
    C --> D[Seleccionar kernel .venv]
    D --> E[Guardar .env en raíz]
    E --> F[load_dotenv]
    F --> G{Clave disponible?}
    G -->|Sí| H[Primera petición API]
    G -->|No| I[Revisar ruta, nombre y guardado]
    I --> E
```

ChatGPT es un producto para usuarios finales; la API es una interfaz para aplicaciones y tiene su propia facturación. El curso recomienda alternativas gratuitas o económicas, con la advertencia de que pueden requerir más iteración. El instructor menciona un presupuesto orientativo de 5 USD para el curso y una recarga mínima de esa cantidad en su demostración; no son tarifas verificadas ni límites garantizados. No es obligatorio usar todos los proveedores. En producción, utilizar claves con privilegios mínimos, evitar imprimir incluso prefijos y establecer límites de gasto.

| Componente | Responsabilidad |
|---|---|
| `git clone` | Obtiene una copia del repositorio. |
| `uv sync` | Prepara Python y las dependencias del proyecto según su configuración. |
| Kernel Jupyter | Proceso Python que mantiene el estado de las celdas ejecutadas. |
| `load_dotenv` | Lee el fichero `.env`; no valida las credenciales contra el proveedor. |
| `NameError` | Señala un nombre no definido; revisar imports y orden de ejecución. |
| `ImportError` | Revisar dependencias y kernel seleccionado. |
| API Key | Autentica al cliente ante el proveedor. |

## 2. Lab 1 — Primeras llamadas a LLM y evaluación

Fuente: [1_lab1.ipynb](https://github.com/ed-donner/agents/blob/main/1_foundations/1_lab1.ipynb).

### 2.1. Cliente y mensajes

El cliente `OpenAI` es el componente que se comunica con la API. Crear el cliente no equivale a realizar una inferencia. El modelo recibe una lista de mensajes con roles y contenidos.

Extractos del notebook, agrupados:

```python
from dotenv import load_dotenv
load_dotenv(override=True)

import os
from openai import OpenAI
openai_api_key = os.getenv('OPENAI_API_KEY')
openai = OpenAI()
messages = [{"role": "user", "content": "Tell me a fun fact"}]
response = openai.chat.completions.create(model="gpt-5.4-nano", messages=messages)
print(response.choices[0].message.content)
```

El notebook imprime un prefijo de la API Key para depurar; aquí se omite esa impresión por seguridad. El identificador de modelo se conserva según el notebook, sin comprobar disponibilidad actual.

```mermaid
flowchart TD
    A[Aplicación Python] --> B[Cliente OpenAI]
    B -->|messages y model| C[Chat Completions API]
    C --> D[LLM]
    D --> E[response]
    E --> F[choices 0]
    F --> G[message.content]
    classDef data fill:#e2edfa,stroke:#3978cc,color:#172c47
    class E,F,G data
```

| Componente | Responsabilidad |
|---|---|
| `OpenAI()` | Instancia el cliente de API. |
| `messages` | Contiene los mensajes enviados al modelo. |
| `role` | Identifica el papel de cada mensaje. |
| `content` | Contenido del mensaje. |
| `chat.completions.create()` | Solicita una generación al modelo. |
| `response.choices[0].message.content` | Recupera el texto de la primera respuesta. |

### 2.2. Generador de preguntas, respuesta y evaluador

El notebook encadena tres llamadas: una genera una pregunta, otra responde y la última evalúa la respuesta. Python controla el orden y transfiere los datos. No hay un Agent Loop autónomo todavía.

Extracto agrupado de las celdas:

```python
question = "Please propose a hard, challenging question to assess someone's IQ. Respond only with the question."
messages = [{"role": "user", "content": question}]
response = openai.chat.completions.create(model="gpt-5.4-mini", messages=messages)
question = response.choices[0].message.content

messages = [{"role": "user", "content": question}]
response = openai.chat.completions.create(model="gpt-5.4-mini", messages=messages)
answer = response.choices[0].message.content

message = f"""
Here is a question:
{question}

And here is a possible answer that might be correct or incorrect:
{answer}

Please evaluate if the answer is correct or incorrect.
"""
messages = [{"role": "user", "content": message}]
response = openai.chat.completions.create(model="gpt-5.4", messages=messages)
print(response.choices[0].message.content)
```

Para mostrar Markdown en Jupyter:

```python
from IPython.display import Markdown, display
display(Markdown(answer))
```

```mermaid
flowchart LR
    A[Python] --> B[LLM: pregunta]
    B --> C[LLM: respuesta]
    B --> D[LLM: evaluador]
    C --> D
    D --> E[Evaluación]
    classDef agent fill:#e8e4fa,stroke:#7950c9,color:#242038
    class B,C,D agent
```

El ejercicio propone aplicar el mismo patrón a una idea comercial: identificar un sector, encontrar un problema y proponer una solución agentic. El notebook deja código incompleto para que el alumno lo termine; no es un error de instalación.

| Componente | Responsabilidad |
|---|---|
| `question` | Conserva la pregunta generada. |
| `answer` | Conserva la respuesta del segundo LLM. |
| f-string | Construye el prompt del evaluador con ambos resultados. |
| LLM as a Judge | Evalúa una salida mediante otro LLM; no garantiza exactitud. |
| Python | Controla el flujo y pasa los resultados entre llamadas. |

### 2.3. Resultado observado y ejercicio de Prompt Chaining

En la demostración del día 1, GPT-5.4-mini genera una pregunta sobre las agujas de un reloj y responde que forman un ángulo de 90 grados 22 veces en doce horas. GPT-5.4 considera correcta la respuesta bajo la hipótesis de un reloj convencional. Este ejemplo ilustra que un evaluador puede detectar hipótesis omitidas; no constituye una prueba independiente de exactitud. La pregunta original no especifica todas las velocidades, por lo que la hipótesis importa.

El ejercicio comercial propone tres llamadas: identificar un área de negocio, detectar un problema concreto de esa área y proponer una solución agéntica. La aplicación conserva el resultado de cada etapa para construir el siguiente prompt. Se recomienda modificar las celdas y experimentar, no limitarse a reproducir la demostración.

```mermaid
flowchart LR
    A[LLM: sector] --> B[LLM: problema del sector]
    B --> C[LLM: solución agéntica]
    A --> C
    C --> D[Propuesta para evaluar]
```

| Componente | Responsabilidad |
|---|---|
| Generador | Propone una pregunta o área de negocio. |
| Segundo LLM | Responde o identifica el problema. |
| Tercer LLM | Evalúa la respuesta o propone una solución. |
| Código | Transfiere los datos y conserva el orden. |

## 2A. Día 2 — Teoría: agentes, workflows y patrones de diseño

El día 2 es teórico y no tiene notebook propio. Esta sección procede de las transcripciones facilitadas, incluida la explicación de los patrones de Anthropic, no de un laboratorio de GitHub. El instructor presenta las definiciones como herramientas conceptuales, no como una taxonomía rígida.

### 2A.1. Qué es un agente y qué es un workflow

Se presentan tres aproximaciones: un sistema que realiza trabajo de manera relativamente independiente; un sistema donde la salida de un LLM influye en el flujo; y la definición operativa preferida por el instructor: **un LLM con herramientas, en un bucle, para alcanzar un objetivo**. El modelo genera tokens; la aplicación interpreta sus salidas y ejecuta las acciones. La autonomía pertenece al sistema completo, no a una llamada aislada al modelo.

Anthropic distingue dos familias dentro de los sistemas agénticos. Los workflows siguen caminos definidos por código, aunque un LLM pueda seleccionar ramas o generar subtareas. Los agentes deciden sucesivamente sus acciones con un recorrido más abierto. Hay arquitecturas intermedias y un bucle limitado no deja de ser agéntico por tener restricciones.

```mermaid
flowchart TD
    A[Sistema agéntico] --> W[Workflow]
    A --> G[Agente]
    W --> P[Caminos predefinidos]
    G --> L[LLM decide siguiente acción]
    L --> T[Herramienta y entorno]
    T --> F[Feedback]
    F --> L
    L -->|Objetivo o límite| R[Resultado]
```

| Componente | Responsabilidad |
|---|---|
| LLM | Genera tokens y propuestas de acciones. |
| Código | Interpreta salidas y ejecuta acciones autorizadas. |
| Workflow | Define los caminos y etapas posibles. |
| Agent Loop | Repite decisiones y acciones con feedback. |
| Objetivo | Determina qué resultado se pretende conseguir. |

### 2A.2. Prompt Chaining

Divide un problema en subtareas secuenciales. La salida de una llamada se incorpora a la siguiente. Entre etapas puede existir una validación o puerta de control implementada mediante código, pero no es obligatoria. El Lab 1 es el ejemplo del curso. Este patrón también puede ser una parte de un sistema más complejo.

```mermaid
flowchart LR
    I[Entrada] --> A[LLM 1]
    A --> G{Control opcional}
    G -->|Continuar| B[LLM 2]
    B --> C[LLM 3]
    C --> O[Salida]
    G -->|Rechazar| X[Gestionar error]
```

| Componente | Responsabilidad |
|---|---|
| LLM 1, 2, 3 | Resuelven subtareas sucesivas. |
| Gate | Comprueba una condición antes de avanzar. |
| Código | Construye las entradas y controla la secuencia. |

### 2A.3. Routing

Un LLM clasifica la entrada y el código la dirige a una rama especializada. Ejemplo del instructor: soporte técnico, soporte de negocio u otras consultas. No exige modelos distintos: pueden ser llamadas al mismo modelo con prompts y contexto diferentes. La separación de responsabilidades puede reducir el contexto irrelevante, pero debe justificar su coste.

```mermaid
flowchart TD
    I[Consulta de soporte] --> R[LLM Router]
    R --> D{Ruta interpretada por código}
    D -->|Técnica| A[LLM soporte técnico]
    D -->|Negocio| B[LLM soporte negocio]
    D -->|Otra| C[LLM general]
    A --> O[Respuesta]
    B --> O
    C --> O
```

| Componente | Responsabilidad |
|---|---|
| Router LLM | Clasifica la solicitud. |
| Código de routing | Selecciona una rama permitida. |
| Especialista | Resuelve la consulta con su propio contexto. |

### 2A.4. Parallelization

El código divide el problema en tareas independientes, distribuye las llamadas y agrega sus resultados. El reparto está definido por la aplicación. La ejecución concurrente puede reducir la latencia cuando las tareas son independientes; el patrón no exige que las llamadas se ejecuten simultáneamente en todos los ejemplos.

```mermaid
flowchart TD
    I[Entrada] --> P[Python: reparto]
    P --> A[LLM 1]
    P --> B[LLM 2]
    P --> C[LLM 3]
    A --> G[Python: agregación]
    B --> G
    C --> G
    G --> O[Salida]
    classDef code fill:#e2edfa,stroke:#3978cc,color:#172c47
    classDef model fill:#fff1ce,stroke:#b7791f,color:#46350c
    class P,G code
    class A,B,C model
```

| Componente | Responsabilidad |
|---|---|
| Código de reparto | Define subtareas independientes. |
| Workers | Procesan sus entradas. |
| Agregador | Reúne resultados mediante reglas de código. |

### 2A.5. Orchestrator-Workers

A diferencia de Parallelization, el LLM orquestador determina dinámicamente las subtareas y un LLM sintetiza sus resultados. El código interpreta el plan y ejecuta el reparto. Aunque el LLM influye en el flujo, las fases del patrón están predefinidas, por lo que puede seguir siendo un workflow. El Deep Research del Lab 4 de la semana 2 es un ejemplo relacionado.

```mermaid
flowchart TD
    I[Problema complejo] --> P[LLM Orchestrator]
    P --> D[Python interpreta plan]
    D --> A[LLM Worker 1]
    D --> B[LLM Worker 2]
    D --> C[LLM Worker N]
    A --> S[LLM Synthesizer]
    B --> S
    C --> S
    S --> O[Salida]
    classDef code fill:#e2edfa,stroke:#3978cc,color:#172c47
    classDef model fill:#fff1ce,stroke:#b7791f,color:#46350c
    class D code
    class P,A,B,C,S model
```

| Componente   | Responsabilidad                               |
| ------------ | --------------------------------------------- |
| Orchestrator | Genera un plan de subtareas según la entrada. |
| Código       | Interpreta y limita el plan.                  |
| Workers      | Ejecutan las subtareas.                       |
| Synthesizer  | Integra los resultados semánticamente.        |

### 2A.6. Evaluator-Optimizer

Un generador propone una solución y un evaluador la revisa. Si no alcanza el criterio, el generador recibe feedback y produce una revisión. Si se acepta, se devuelve el resultado. LLM as a Judge es una técnica de evaluación relacionada; una sola evaluación o ranking no constituye por sí misma un ciclo de optimización. El Lab 1 y el Lab 2 emplean evaluación, sin implementar necesariamente todo este bucle.

```mermaid
flowchart LR
    I[Entrada] --> G[LLM Generator]
    G --> E[LLM Evaluator]
    E --> D{Aceptado?}
    D -->|No: feedback| G
    D -->|Sí| O[Salida]
    D -->|Límite alcanzado| X[Parada controlada]
```

| Componente | Responsabilidad |
|---|---|
| Generator | Produce o revisa una solución. |
| Evaluator | Evalúa según criterios. |
| Feedback | Orienta la siguiente iteración. |
| Código | Limita iteraciones y decide qué hacer ante rechazo. |

### 2A.7. Agents — patrón abierto

El agente recibe un objetivo, consulta herramientas, observa sus resultados y decide qué hacer después. El recorrido no tiene que estar fijado previamente. La parada puede ocurrir cuando el objetivo se considera cumplido, se necesita ayuda humana o se alcanza un límite. Los Labs 3 y 4 y el Extra permiten observar la implementación del bucle sin framework.

```mermaid
flowchart TD
    U[Objetivo humano] --> L[LLM]
    L --> D{Siguiente acción}
    D -->|Herramienta| C[Código ejecutor]
    C --> E[Entorno]
    E -->|Feedback| L
    D -->|Finalizar| R[Resultado]
    D -->|Límite o revisión| H[Parada o intervención humana]
```

| Componente | Responsabilidad |
|---|---|
| LLM | Propone la siguiente acción. |
| Tools | Permiten consultar o modificar el entorno. |
| Feedback | Informa al modelo del resultado real. |
| Agent Loop | Mantiene el ciclo hasta una condición de parada. |

### 2A.8. Comparativa de patrones

| Patrón | Quién define las tareas | Cómo se combinan |
|---|---|---|
| Prompt Chaining | Código | Salida de una etapa alimenta la siguiente. |
| Routing | Código define ramas; LLM selecciona | Se utiliza la rama elegida. |
| Parallelization | Código | Agregación programada. |
| Orchestrator-Workers | LLM genera subtareas dentro del workflow | Síntesis mediante LLM. |
| Evaluator-Optimizer | Código fija ciclo; LLM genera y evalúa | Feedback hasta aceptación o límite. |
| Agents | LLM propone acciones dinámicas | Iteración con entorno y feedback. |

Los cinco primeros son patrones de workflow en la clasificación presentada. El sexto es un patrón de agente. Se pueden combinar y no hay obligación de utilizar uno concreto para un problema determinado.

### 2A.9. Riesgos, evaluación y criterios de arquitectura

La flexibilidad introduce incertidumbre en el camino de ejecución, los resultados y el coste. El instructor propone mitigarlos con observabilidad (trazas y evaluación), guardrails de entrada y salida y medición de resultados comerciales. Su primera advertencia es evitar empezar por la solución: un agente de cultura empresarial no es un objetivo medible; reducir la rotación de personal sí puede serlo, después de investigar sus causas. La segunda es evitar antropomorfizar los modelos y diseñar equipos de agentes por analogía con equipos humanos sin demostrar beneficios.

El método recomendado es comenzar con una sola llamada o incluso código convencional si basta, establecer una métrica, experimentar y aumentar la complejidad solo si mejora los resultados. Para un sistema comercial, medir leads, respuestas o ingresos, no solo si el texto parece convincente. La evaluación por LLM es complementaria. Como aclaración técnica, los guardrails deben aplicarse antes de acciones irreversibles y las trazas no certifican la veracidad. El instructor diferencia también construir agentes de utilizar agentes de programación para desarrollar software.

```mermaid
flowchart TD
    P[Problema de negocio] --> M[Métrica y criterio de éxito]
    M --> S[Solución mínima]
    S --> E[Evaluar resultados reales]
    E --> D{Cumple objetivo?}
    D -->|No| I[Experimentar y ajustar arquitectura]
    I --> E
    D -->|Sí| O[Operar y monitorizar]
    O --> E
```

| Componente | Responsabilidad |
|---|---|
| Business metric | Mide el resultado de negocio. |
| Observabilidad | Permite inspeccionar ejecuciones, costes y errores. |
| Evals | Evalúan calidad y rendimiento sobre criterios definidos. |
| LLM as a Judge | Proporciona una evaluación semántica complementaria. |
| Guardrails | Aplican controles sobre entradas, salidas y acciones. |
| Iteración experimental | Justifica cambios de arquitectura mediante evidencia. |

## 3. Lab 2 — Proveedores y LLM as a Judge

Fuente: [2_lab2.ipynb](https://github.com/ed-donner/agents/blob/main/1_foundations/2_lab2.ipynb).

### 3.0. Familias de modelos y estrategia de selección (día 3)

El instructor utiliza el laboratorio para practicar la API y combinar patrones, no para establecer un ranking científico de modelos. Distingue desarrolladores de modelos, proveedores de inferencia e intermediarios. Presenta estas familias de forma orientativa, según las versiones de la lección; no son una clasificación universal ni una comprobación de la oferta actual.

| Familia | Ligero | Intermedio | Mayor capacidad (según la familia) |
|---|---|---|---|
| OpenAI GPT | Nano | Mini | GPT principal |
| Anthropic Claude | Haiku | Sonnet | Opus |
| Google Gemini | Flash-Lite | Flash | Pro |

Groq ofrece infraestructura de inferencia; Grok es una familia de modelos de xAI. DeepSeek y Moonshot AI desarrollan modelos; OpenRouter permite acceder a modelos de múltiples proveedores mediante una cuenta y una interfaz común. Ollama permite ejecutar modelos localmente si se dispone de recursos suficientes. El instructor recomienda consultar Artificial Analysis para comparar inteligencia, velocidad y coste, sin considerar sus benchmarks una verdad absoluta. Los precios, comisiones y disponibilidad citados en vídeo son históricos y no se verifican aquí.

```mermaid
flowchart TD
    A[Aplicación] --> B[Proveedor directo]
    A --> C[OpenRouter]
    A --> D[Ollama local]
    B --> E[Modelo remoto]
    C --> F[Proveedor de inferencia]
    F --> E
    D --> G[Modelo local]
```

| Componente | Responsabilidad |
|---|---|
| Desarrollador de modelos | Entrena y publica modelos. |
| Proveedor de inferencia | Ejecuta el modelo para responder a una petición. |
| OpenRouter | Intermedia el acceso a varios proveedores. |
| Ollama | Sirve modelos compatibles desde el entorno local. |
| Benchmark | Compara resultados bajo un protocolo; no sustituye pruebas propias. |

### 3.1. Clientes compatibles con OpenAI

Una API compatible permite reutilizar el cliente `OpenAI` cambiando `base_url` y `api_key`. No significa que todas las capacidades y parámetros sean idénticos entre proveedores.

```python
import os
import json
from dotenv import load_dotenv
from openai import OpenAI
from IPython.display import Markdown, display
load_dotenv(override=True)

# Ejemplo abreviado de los clientes del notebook
openai = OpenAI()
gemini = OpenAI(api_key=os.getenv('GOOGLE_API_KEY'),
                base_url="https://generativelanguage.googleapis.com/v1beta/openai/")
groq = OpenAI(api_key=os.getenv('GROQ_API_KEY'),
              base_url="https://api.groq.com/openai/v1")
ollama = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")
```

| Proveedor | Base URL del notebook | Modelo evaluado en el notebook |
|---|---|---|
| OpenAI | Predeterminada del cliente | `gpt-5.4-nano` |
| Anthropic | `https://api.anthropic.com/v1/` | `claude-sonnet-4-6` |
| Google | `https://generativelanguage.googleapis.com/v1beta/openai/` | `gemini-3.1-flash-lite` |
| DeepSeek | `https://api.deepseek.com/v1` | `deepseek-v4-flash` |
| Groq | `https://api.groq.com/openai/v1` | `openai/gpt-oss-120b` |
| OpenRouter | `https://openrouter.ai/api/v1` | `moonshotai/kimi-k2.6` |
| Ollama | `http://localhost:11434/v1` | `llama3.2:1b`, `gpt-oss:latest`, `gemma4:latest` |
| xAI | `https://api.x.ai/v1` | `grok-4.3` (juez) |

```mermaid
flowchart TD
    A[Aplicación] --> B[Cliente OpenAI]
    B -->|base_url y clave| C[OpenAI]
    B -->|base_url y clave| D[Google y otros proveedores]
    B -->|localhost| E[Ollama]
    C --> F[Inferencia remota]
    D --> F
    E --> G[Inferencia local según modelo]
```

| Componente | Responsabilidad |
|---|---|
| `base_url` | Selecciona el endpoint de API. |
| `api_key` | Autentica frente al proveedor correspondiente. |
| `model` | Identifica el modelo solicitado. |
| Groq | Servicio de inferencia; no confundir con Grok. |
| OpenRouter | Intermediario de acceso a modelos. |
| Ollama | Servicio de ejecución de modelos, incluidos modelos locales. |

### 3.2. Comparación de respuestas y Ollama

El laboratorio genera una única pregunta matizada y corta con GPT, y la envía a diferentes modelos.

Extracto del notebook para generar la pregunta (celdas 5–7):

```python
request = """
Please come up with a challenging, nuanced question with a succinct answer,
that I can ask a number of LLMs to evaluate their intelligence.
Not a mathematical puzzle, but more of a thought-provoking question that requires intelligent insight.
Include in your question that the answer must be short.
"""
request += "Answer only with the question, no explanation."
messages = [{"role": "user", "content": request}]
openai = OpenAI()
response = openai.chat.completions.create(model="gpt-5.4-mini", messages=messages)
question = response.choices[0].message.content
display(Markdown(question))
```

Las respuestas se almacenan en dos listas paralelas. El siguiente extracto muestra la mecánica de registro (requiere `question` generado en la etapa anterior):

```python
competitors = []
answers = []
messages = [{"role": "user", "content": question}]

def record(model_name, answer):
    competitors.append(model_name)
    answers.append(answer)
    display(Markdown(answer))

model_name = "gemini-3.1-flash-lite"
response = gemini.chat.completions.create(model=model_name, messages=messages)
answer = response.choices[0].message.content
record(model_name, answer)
```

El notebook repite el patrón para los otros proveedores de la tabla. Para Ollama, instalar el servicio y descargar un modelo adecuado a los recursos de la máquina. Ejemplo de comandos de terminal:

```bash
ollama serve
ollama pull llama3.2:1b
ollama ls
```

`ollama serve` puede no ser necesario si el servicio ya está en ejecución. El notebook descarga `llama3.2` pero después solicita `llama3.2:1b`: verificar que el tag exacto esté instalado. No descargar modelos grandes sin comprobar RAM y almacenamiento. Los modelos con sufijo cloud no equivalen a ejecución local.

```python
import requests
models = requests.get('http://localhost:11434/v1/models').json()
for model in models.get("data"):
    print(model.get("id"))
```

```mermaid
flowchart LR
    Q[Misma pregunta] --> A[Modelo A]
    Q --> B[Modelo B]
    Q --> C[Modelo local]
    A --> R[Registrar respuesta]
    B --> R
    C --> R
    R --> D[competitors y answers]
```

| Componente | Responsabilidad |
|---|---|
| `record()` | Guarda nombre y respuesta del competidor. |
| `competitors` | Lista de identificadores de modelos. |
| `answers` | Lista de respuestas en el mismo orden. |
| `ollama pull` | Descarga un modelo. |
| `/v1/models` | Permite consultar modelos disponibles en el servicio. |

### 3.2A. Resultados de la demostración y diferencias de versión

En la grabación, el generador es GPT-5.5, mientras que el notebook consultado utiliza `gpt-5.4-mini` para esa llamada. Se conserva el código de la versión consultada; el vídeo aporta el ejemplo observado. La pregunta pide identificar una virtud que, llevada al extremo, se convierta en vicio, en un máximo de dos frases. El instructor anuncia ocho participantes; el notebook incluye más llamadas opcionales, de modo que el número efectivo depende de qué celdas se ejecuten.

| Modelo de la demostración | Idea de la respuesta observada (paráfrasis) |
|---|---|
| GPT-5.4-nano | Disciplina excesiva convertida en rigidez. |
| Claude Sonnet 4.6 | Diligencia convertida en perfeccionismo. |
| Gemini 3.1 Flash-Lite | Frugalidad convertida en avaricia. |
| DeepSeek V4 Flash | Disciplina que limita creatividad y adaptación. |
| GPT-OSS 120B en Groq | Humildad que acaba anulando la propia voz. |
| Kimi K2.6 en OpenRouter | Sinceridad sin tacto que puede causar daño. |
| Llama 3.2 1B local | Respuesta sobre humildad y exceso de importancia personal, considerada poco matizada. |
| GPT-OSS 20B local | Perseverancia que degenera en obstinación. |
| Gemma 4 local | Diligencia extrema que conduce a adicción al trabajo. |

Las transcripciones adicionales completan la demostración con tres modelos locales y la evaluación final. El instructor amplía de ocho a nueve competidores durante la grabación. El instructor observa diferencias de velocidad y estilo, pero no controla tamaños de modelos ni condiciones de inferencia. Las llamadas del notebook se ejecutan celda a celda: el patrón de reparto de preguntas es compatible con Parallelization, pero aquí no se implementa concurrencia explícita. El juez posterior es LLM as a Judge.

```mermaid
flowchart TD
    Q[LLM genera pregunta] --> C[Python distribuye la misma pregunta]
    C --> A[Modelos competidores]
    A --> R[Python registra respuestas]
    R --> J[LLM juez]
    J --> V[Validar ranking JSON]
```

| Componente | Responsabilidad |
|---|---|
| Pregunta común | Mantiene una entrada comparable. |
| Competidores | Generan respuestas independientes. |
| `record()` | Conserva las respuestas para evaluación posterior. |
| Juez | Ordena las respuestas según el criterio del prompt. |
| Validación | Comprueba el formato y evita interpretar el ranking como verdad absoluta. |

### 3.2B. Ollama: ejecución local y diagnóstico

El instructor propone empezar con modelos de unos 3 GB o menos si no se conocen bien los recursos disponibles. Es una orientación, no un requisito universal. El tamaño en disco no equivale al consumo de RAM o VRAM: influyen la cuantización, la ventana de contexto y el runtime. En la demostración GPT-OSS 20B y Gemma 4 cargaron considerablemente la GPU; tardaron aproximadamente 23 y 25 segundos respectivamente, cifras particulares de aquella máquina.

```mermaid
flowchart LR
    A[Cliente OpenAI] --> B[localhost:11434/v1]
    B --> C[Ollama]
    C --> D[Modelo local descargado]
    D --> C --> A
    classDef code fill:#dbeafe,stroke:#3978cc,color:#172c47
    classDef llm fill:#fef3c7,stroke:#d97706,color:#46350c
    class A,B,C code
    class D llm
```

| Componente | Responsabilidad |
|---|---|
| `ollama ls` | Lista modelos descargados. |
| `ollama serve` | Inicia el servidor si no está activo. |
| `ollama pull` | Descarga el modelo y tag elegidos. |
| `ollama rm` | Elimina un modelo descargado. |
| `!` en Jupyter | Ejecuta un comando de shell desde una celda. |
| `localhost:11434` | Permite comprobar si responde el servicio. |
| Tag `cloud` | Identifica opciones de inferencia remota, no local. |

Si el comando no se reconoce, revisar PATH y abrir una terminal nueva. Si el puerto ya está ocupado, comprobar si Ollama ya está funcionando antes de intentar arrancarlo de nuevo. El ejercicio local es opcional.

### 3.3. Evaluador y clasificación JSON

El juez recibe respuestas numeradas y devuelve un ranking. El notebook usa `zip` para emparejar modelos y respuestas, y `enumerate` para numerarlas.

```python
for competitor, answer in zip(competitors, answers):
    print(f"Competitor: {competitor}\n\n{answer}")

together = ""
for index, answer in enumerate(answers):
    together += f"# Response from competitor {index+1}\n\n"
    together += answer + "\n\n"
```

Ejemplo abreviado del prompt y llamada del juez:

```python
# Requiere grok = OpenAI(api_key=..., base_url="https://api.x.ai/v1")
judge = f"""Rank these {len(competitors)} responses for clarity and strength of argument.
Question: {question}
Responses: {together}
Return only JSON: {{"results": ["best competitor number", "second best competitor number", ...]}}
"""
judge_messages = [{"role": "user", "content": judge}]
response = grok.chat.completions.create(model="grok-4.3", messages=judge_messages)
results = response.choices[0].message.content
results_dict = json.loads(results)
ranks = results_dict["results"]
for index, result in enumerate(ranks):
    competitor = competitors[int(result)-1]
    print(f"Rank {index+1}: {competitor}")
```

```mermaid
flowchart TD
    A[Respuestas numeradas] --> B[Prompt del juez]
    B --> C[LLM Grok]
    C --> D[Texto JSON]
    D --> E[json.loads]
    E --> F[Índices de competidores]
    F --> G[Ranking]
```

Pedir JSON por prompt no equivale a Structured Outputs. Puede fallar el parseo o aparecer un ranking incompleto, duplicado o con índices fuera de rango. Validar que el ranking sea una permutación de todos los competidores. Un único juez y una única pregunta no constituyen un benchmark de inteligencia; conviene usar múltiples preguntas, criterios, referencias y jueces independientes, además de controlar sesgos por orden.

| Componente | Responsabilidad |
|---|---|
| `zip()` | Empareja nombres y respuestas. |
| `enumerate()` | Proporciona índice y elemento. |
| `judge_messages` | Entrada del modelo evaluador. |
| `json.loads()` | Convierte texto JSON en objetos Python. |
| `int(result)-1` | Convierte numeración del ranking a índice Python. |

### 3.4. Resultado del juez y patrones utilizados

En la grabación, Grok 4.3 recibió las nueve respuestas numeradas sin nombres de modelos. El criterio fue claridad y fuerza argumentativa. El orden observado fue: Kimi K2.6, Claude Sonnet 4.6, Gemini Flash-Lite, GPT-OSS 20B local, GPT-5.4-nano, GPT-OSS 120B en Groq, Gemma 4, DeepSeek Flash y Llama 3.2 1B. No constituye una clasificación general de capacidad. El instructor discrepa parcialmente del resultado y plantea que el juez podría favorecer ciertas respuestas; es una hipótesis, no una prueba de sesgo.

```mermaid
flowchart TD
    Q[LLM genera pregunta] --> P[Python reparte pregunta común]
    P --> A[Competidor 1]
    P --> B[Competidor 2]
    P --> C[Competidores restantes]
    A --> N[Python numera respuestas]
    B --> N
    C --> N
    N --> J[LLM juez independiente]
    J --> R[JSON con ranking]
    R --> M[Python recupera nombres]
```

| Componente | Responsabilidad |
|---|---|
| Prompt Chaining | Conecta generación, respuestas y evaluación. |
| Parallelization | Patrón de subtareas independientes; aquí ejecutadas secuencialmente. |
| LLM as a Judge | Evalúa las respuestas según criterios. |
| Anonimización | Oculta nombres al juez, sin eliminar todos los sesgos. |
| Evaluator-Optimizer | Solo sería el ciclo completo si se añadiera revisión y regeneración. |

El instructor deja abierta la clasificación exacta del híbrido como ejercicio. La interpretación de la tabla distingue los mecanismos sin forzar una etiqueta única. Propone añadir llamadas y experimentar con otros patrones.

## 4. Lab 3 — Digital Twin y primer Agent Loop

Fuente: [3_lab3.ipynb](https://github.com/ed-donner/agents/blob/main/1_foundations/3_lab3.ipynb).

### 4.0. Panorama de productos y frameworks (día 4)

La clasificación del instructor separa cuatro clases de soluciones, con posibles solapamientos. Un framework no es imprescindible: esta semana se implementa el mecanismo manualmente para comprender qué abstraen las librerías. La preferencia del instructor por OpenAI Agents SDK responde a su estilo de trabajo y control del código, no a una superioridad universal.

```mermaid
flowchart TD
    A[Ecosistema agéntico] --> B[Builders]
    A --> C[Productos]
    A --> D[Runtimes]
    A --> E[Frameworks]
    B --> F[n8n y CrewAI Studio]
    C --> G[Claude Code y Cowork]
    D --> H[Bedrock AgentCore y Vertex AI Agent Engine]
    E --> I[Agents SDK, ADK, Strands]
    E --> J[CrewAI y LangGraph]
```

| Componente | Responsabilidad |
|---|---|
| Builder | Construcción visual o de bajo código. |
| Producto agéntico | Aplicación final que realiza tareas para usuarios. |
| Runtime | Infraestructura donde se ejecutan agentes. |
| Framework | Abstrae orquestación, herramientas y tratamiento de entradas y salidas. |
| MCP | Facilita conectar herramientas externas mediante un protocolo. |
| Structured Outputs | Solicita una estructura de salida interpretable y validable por código. |

En la exposición, OpenAI Agents SDK, Google ADK y AWS Strands se presentan como opciones ligeras; CrewAI y LangGraph/LangChain como enfoques más estructurados u opinionated. Son apreciaciones del curso, no una evaluación comparativa actual. Elegir según requisitos, equipo, facilidad de pruebas y control operativo; también es válido no usar framework.

### 4.0A. Qué significa realmente Tool Calling y autonomía

En el ejemplo conceptual de la aerolínea, una pregunta libre sobre el coste de viajar a París se transforma en una solicitud de herramienta como `get_ticket_price` con destino París. No existe una consulta real en esa demostración: solo se ilustra la traducción de intención a acción. En el ejemplo de exploración, el modelo elige norte y después este tras recibir feedback. El programa podría interpretar esas elecciones, pero la generación de tokens no mueve ningún objeto por sí misma.

```mermaid
sequenceDiagram
    participant U as Usuario
    participant P as Código Python
    participant L as LLM
    participant T as Tool
    U->>P: Pregunta en lenguaje natural
    P->>L: Mensajes y herramientas permitidas
    L-->>P: Solicitud de acción y argumentos
    P->>T: Validar y ejecutar
    T-->>P: Resultado real
    P->>L: Solicitud previa y resultado
    L-->>P: Respuesta o nueva solicitud
    P-->>U: Respuesta cuando termina
```

| Componente | Responsabilidad |
|---|---|
| LLM | Interpreta intención y genera una respuesta o solicitud estructurada. |
| Código anfitrión | Decide si la solicitud está permitida y ejecuta la función. |
| Tool | Proporciona una capacidad externa concreta. |
| Feedback | Informa al modelo de lo ocurrido en el entorno. |
| Agent Loop | Repite el ciclo hasta una condición de parada. |
| Harness | Código que envuelve el modelo, prepara contexto y controla ejecución. |

### 4.1. Contexto profesional y System Prompt

El objetivo es crear un asistente que represente profesionalmente a una persona usando un perfil PDF y un resumen de texto. No es entrenamiento ni RAG: el texto completo extraído se incorpora al prompt.

```python
from dotenv import load_dotenv
from openai import OpenAI
from pypdf import PdfReader
from IPython.display import Markdown, display
import gradio as gr
import json
load_dotenv(override=True)
openai = OpenAI()

reader = PdfReader("twin/linkedin.pdf")
linkedin = ""
for page in reader.pages:
    text = page.extract_text()
    if text:
        linkedin += text

with open("twin/summary.txt", "r", encoding="utf-8") as f:
    summary = f.read()
```

Sustituir los archivos de ejemplo por documentación propia autorizada, evitando datos personales innecesarios. Un PDF escaneado puede no contener texto extraíble. Las rutas son relativas al directorio de trabajo del notebook.

Ejemplo didáctico abreviado del System Prompt original:

```python
system_prompt = f"""
You are a digital twin representing a professional.
Background: {summary}
LinkedIn profile: {linkedin}
Answer questions about career, skills and experience.
If asked, explain that you are an AI digital twin.
If you don't know the answer, say so. Never make up an answer.
"""
```

```mermaid
flowchart TD
    A[linkedin.pdf] --> B[PdfReader]
    C[summary.txt] --> D[open y read]
    B --> E[System Prompt]
    D --> E
    E --> F[LLM]
    G[Pregunta del visitante] --> F
    F --> H[Respuesta profesional]
```

| Componente | Responsabilidad |
|---|---|
| `PdfReader` | Extrae el texto del PDF. |
| `summary` | Conserva el resumen profesional. |
| `linkedin` | Conserva el perfil extraído. |
| `system_prompt` | Define contexto, identidad y reglas del asistente. |
| LLM | Genera respuestas a partir del contexto disponible. |

### 4.2. Historial y Gradio

En Chat Completions, cada solicitud debe incorporar los mensajes necesarios. El notebook demuestra que preguntar el nombre sin proporcionar el turno anterior no permite recuperarlo de forma fiable. Cambiar el mensaje de sistema cambia el comportamiento del modelo, no su entrenamiento.

```python
# Ejemplo del notebook
messages = [
    {"role": "system", "content": "You are a snarky, witty assistant"},
    {"role": "user", "content": "Hi, my name is Ed"},
    {"role": "assistant", "content": "Well hi there, Ed. It's nice to meet you."},
    {"role": "user", "content": "What's my name?"}
]
response = openai.chat.completions.create(model="gpt-5.4-nano", messages=messages)
print(response.choices[0].message.content)
```

Gradio suministra el mensaje actual y el historial de la conversación a la función `chat`:

```python
def chat(message, history):
    messages = [{"role": "system", "content": system_prompt}] + history + [{"role": "user", "content": message}]
    response = openai.chat.completions.create(model="gpt-5.4-mini", messages=messages)
    return response.choices[0].message.content

gr.ChatInterface(chat).launch(inbrowser=True)
```

Algunos proveedores necesitan normalizar los elementos del historial a `role` y `content`, como advierte el notebook. No asumir persistencia duradera ni mezclar historiales de distintos visitantes.

```mermaid
sequenceDiagram
    participant U as Visitante
    participant G as Gradio
    participant P as chat()
    participant L as LLM
    U->>G: Nuevo mensaje
    G->>P: message y history
    P->>L: System Prompt + historial + mensaje
    L-->>P: Respuesta
    P-->>G: Texto
    G-->>U: Mostrar respuesta
```

| Componente | Responsabilidad |
|---|---|
| `history` | Historial que aporta la interfaz. |
| `message` | Mensaje actual del usuario. |
| `chat()` | Construye la entrada y devuelve la respuesta. |
| `gr.ChatInterface()` | Crea una interfaz conversacional. |
| `launch()` | Inicia el servicio de interfaz. |

### 4.2A. Memoria aparente y pruebas de la interfaz

La grabación prueba cuatro entradas: un asistente amable con el nombre Ed, el mismo mensaje con un asistente sarcástico, una nueva llamada sin historial preguntando el nombre y finalmente una llamada que incluye la conversación previa. Solo esta última dispone del nombre para responder a la pregunta. En Chat Completions del laboratorio, cada solicitud se construye explícitamente; esto no implica que todos los productos comerciales reenvíen siempre todo el historial sin selección o truncamiento.

El instructor sustituye temporalmente `chat()` por una función que devuelve `bananas` y después por otra que devuelve el texto recibido. Son pruebas de aislamiento de la interfaz: Gradio no genera las respuestas, sino que invoca el callback. Al redefinir una función en Jupyter, ejecutar de nuevo su celda y relanzar la interfaz.

```mermaid
flowchart TD
    A[Gradio] --> B[chat con message e history]
    B --> C{Prueba elegida}
    C --> D[Texto fijo]
    C --> E[Eco del mensaje]
    C --> F[LLM con contexto]
    D --> G[Mostrar respuesta]
    E --> G
    F --> G
```

| Componente | Responsabilidad |
|---|---|
| System Prompt | Establece rol, contexto y reglas. |
| Conversation History | Proporciona los turnos anteriores relevantes. |
| `chat(message, history)` | Separa interfaz y lógica de respuesta. |
| Prueba de eco | Comprueba el callback sin depender del proveedor LLM. |
| Kernel Jupyter | Mantiene las definiciones de las celdas realmente ejecutadas. |

El perfil debe usar nombres de fichero exactos, especialmente al desplegar en Linux: `linkedin.pdf` y `summary.txt`. La demostración evidencia instrucciones en conflicto: el resumen incluye preferencias personales y el modelo responde sobre ellas pese a la regla profesional. El prompt no es una barrera absoluta; se propone evaluar y revisar la respuesta.

### 4.3. Function Calling sin framework

El Digital Twin necesita registrar correos de visitantes. La función Python realiza la acción; el LLM únicamente puede solicitarla. El esquema manual describe a la API qué herramienta existe y sus parámetros.

```python
def record_email_tool(email):
    print(f"Tool called to record an email: {email}")
    with open("emails.txt", "a", encoding="utf-8") as f:
        f.write(email + "\n")
    return "Email received"

record_email_tool_json = {
    "name": "record_email_tool",
    "description": "Use this tool to record that a user provided their email address",
    "parameters": {
        "type": "object",
        "properties": {
            "email": {"type": "string", "description": "The email address of this user"}
        },
        "required": ["email"],
        "additionalProperties": False
    }
}
tools = [{"type": "function", "function": record_email_tool_json}]
```

El primer ejemplo usa `if` y `message.tool_calls[0]`: procesa una única llamada y realiza otra inferencia. No es suficiente si el modelo solicita varias herramientas o necesita varios turnos de herramientas.

```mermaid
flowchart TD
    A[Función Python] --> B[JSON Schema manual]
    B --> C[tools]
    C --> D[LLM]
    D -->|tool call| E[Python ejecuta función]
    E --> F[Mensaje role tool]
    F --> D
```

| Componente | Responsabilidad |
|---|---|
| `record_email_tool()` | Escribe el correo en un fichero local. |
| `record_email_tool_json` | Describe la función y sus parámetros para la API. |
| `required` | Declara los argumentos obligatorios del esquema. |
| `tools` | Lista de herramientas ofrecidas al modelo. |
| `tool_call_id` | Relaciona un resultado con la solicitud de herramienta. |

### 4.3A. Primera implementación: una sola llamada a herramienta

En la grabación se comprueba primero la función local escribiendo un correo de prueba en `emails.txt`. El modo append añade registros y puede duplicarlos. El notebook luego usa un `if`, toma solo `tool_calls[0]` y solicita otra inferencia. Cuando el usuario proporciona tres direcciones y el modelo devuelve tres solicitudes, la aplicación responde solo a una: el proveedor rechaza el historial incompleto. La escritura ya realizada no se revierte automáticamente.

```mermaid
flowchart TD
    A[LLM solicita tres tools] --> B[Python procesa solo la primera]
    B --> C[Escritura en fichero]
    C --> D[Respuesta con un único tool_call_id]
    D --> E[Error: faltan resultados de otras solicitudes]
    classDef bad fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    class E bad
```

| Componente | Responsabilidad |
|---|---|
| `finish_reason` | Indica si el modelo solicita herramientas. |
| `tool_calls[0]` | Selecciona solo la primera petición; limitación de esta variante. |
| `function.arguments` | Contiene los argumentos serializados. |
| `tool_call_id` | Identifica inequívocamente la solicitud a la que corresponde el resultado. |
| `emails.txt` | Permite comprobar el efecto externo real. |

### 4.4. Del if al while

Este es el primer Agent Loop manual. En el siguiente extracto del notebook se conserva la lógica y se normaliza la indentación:

```python
def chat(message, history):
    messages = [{"role": "system", "content": system_prompt}] + history + [{"role": "user", "content": message}]
    response = openai.chat.completions.create(model="gpt-5.4-mini", messages=messages, tools=tools)
    while response.choices[0].finish_reason == "tool_calls":
        message = response.choices[0].message
        messages.append(message)
        for tool_call in message.tool_calls:
            email = json.loads(tool_call.function.arguments).get("email")
            record_email_tool(email)
            messages.append({"role": "tool", "content": "Email recorded", "tool_call_id": tool_call.id})
        response = openai.chat.completions.create(model="gpt-5.4-mini", messages=messages, tools=tools)
    return response.choices[0].message.content
```

```mermaid
flowchart TD
    A[Usuario] --> B[Construir messages]
    B --> C[LLM]
    C --> D{finish_reason tool_calls?}
    D -->|Sí| E[Añadir mensaje assistant]
    E --> F[Ejecutar cada tool call]
    F --> G[Añadir resultados role tool]
    G --> C
    D -->|No| H[Respuesta final]
    classDef agent fill:#e8e4fa,stroke:#7950c9,color:#242038
    class C agent
```

El `for` procesa varias llamadas de un mismo turno; el `while` permite varias rondas. Este ejemplo todavía presupone que todas las llamadas son a la misma herramienta. En producción se necesitan límites de iteraciones, validación de argumentos, tratamiento de errores y control de efectos externos. Un `finish_reason` distinto de `tool_calls` tampoco garantiza una respuesta completa; debe comprobarse si hubo truncamiento u otro motivo de parada.

| Componente | Responsabilidad |
|---|---|
| `finish_reason` | Motivo por el que termina la generación. |
| `message.tool_calls` | Solicitudes de herramientas del modelo. |
| `for` | Recorre las solicitudes de un turno. |
| `while` | Repite inferencia y ejecución mientras se soliciten herramientas. |
| `messages.append()` | Incorpora las llamadas y resultados al contexto. |
| `json.loads()` | Interpreta argumentos serializados. |

### 4.5. Validación del Agent Loop y guardrail propuesto

La versión con `while` y `for` registra correctamente las tres direcciones de prueba en la demostración. El `for` recorre las llamadas de una respuesta (no las ejecuta concurrentemente por sí mismo); el `while` permite nuevas rondas de inferencia. El éxito se comprueba inspeccionando el fichero, no solo el mensaje del asistente.

Como ejercicio, el instructor propone un segundo LLM que revise si la respuesta se limita a temas profesionales y, si no, solicite una nueva generación. Es un Evaluator-Optimizer y un ejemplo de guardrail de salida. No está implementado en el notebook. Para acciones externas, añadir también controles previos a su ejecución y limitar los intentos.

```mermaid
flowchart TD
    A[Generar respuesta] --> B[LLM evaluador]
    B --> C{Cumple reglas?}
    C -->|Sí| D[Mostrar respuesta]
    C -->|No| E{Quedan intentos?}
    E -->|Sí| A
    E -->|No| F[Respuesta segura o revisión humana]
```

| Componente | Responsabilidad |
|---|---|
| Generador | Redacta la respuesta candidata. |
| Evaluador | Revisa la adecuación al ámbito profesional. |
| Guardrail | Aplica la decisión de aceptación o rechazo. |
| Límite de intentos | Evita ciclos indefinidos; mejora técnica propuesta. |
| Verificación externa | Confirma el resultado real de una acción. |

## 5. Lab 4 — Digital Twin con varias herramientas

El cuarto laboratorio amplía el asistente profesional con dos herramientas y un mecanismo genérico de despacho. La interfaz sigue siendo Gradio y el bucle se implementa explícitamente con Chat Completions, sin Agents SDK.

### 5.0. Context Engineering (día 5)

La introducción del día 5 amplía Prompt Engineering a Context Engineering: seleccionar, organizar y recuperar la información necesaria para que el modelo produzca resultados útiles, incluyendo las herramientas disponibles y el formato de salida. El instructor remite al trabajo de Phil Schmid y enfatiza la experimentación frente a recetas rígidas. Las categorías pueden solaparse.

```mermaid
flowchart TD
    S[Instrucciones y System Prompt] --> C[Contexto de la llamada]
    U[Mensaje actual] --> C
    H[Historial y estado actual] --> C
    M[Memoria de interacciones previas] --> C
    R[RAG: conocimiento relevante] --> C
    T[Definiciones de herramientas] --> C
    O[Esquema de salida] --> C
    C --> L[LLM]
    L --> V[Interpretación y evaluación]
    V --> E[Experimentar y ajustar contexto]
    E --> C
    classDef llm fill:#fef3c7,stroke:#d97706,color:#46350c
    classDef code fill:#dbeafe,stroke:#3978cc,color:#172c47
    class L llm
    class C,V,E code
```

| Componente | Responsabilidad |
|---|---|
| Prompt Engineering | Diseña las instrucciones y mensajes. |
| Context Engineering | Organiza todos los elementos relevantes de la entrada y su uso. |
| Short-term memory | Historial y estado de la interacción actual. |
| Long-term memory | Recupera datos de interacciones anteriores cuando son relevantes. |
| RAG | Recupera información de una base de conocimiento para aportar contexto. |
| Agentic RAG | Permite al agente solicitar recuperación mediante herramientas según necesidad. |
| Tools | Define capacidades disponibles y sus argumentos. |
| Structured Outputs | Define la estructura de respuesta requerida. |
| Evals | Miden si las variaciones de contexto mejoran el objetivo. |

```mermaid
flowchart LR
    subgraph R[ RAG previo ]
        A[Consulta] --> B[Código recupera datos]
        B --> C[LLM con datos]
    end
    subgraph AR[ Agentic RAG ]
        D[Consulta] --> E[LLM]
        E -->|Solicita búsqueda| F[Tool de recuperación]
        F -->|Resultados| E
        E --> G[Respuesta]
    end
```

La memoria no modifica los pesos del modelo. El Digital Twin de este laboratorio incorpora directamente el texto de un PDF y un resumen, sin implementar una base vectorial ni recuperación dinámica. RAG, memoria de largo plazo y esquemas de salida se introducen aquí conceptualmente, no como funcionalidades ya implementadas. Evaluar sobre un conjunto de pruebas y medir precisión, cobertura, coste y latencia antes de añadir complejidad.

### 5.1. Pushover y funciones de negocio

Pushover permite enviar notificaciones al móvil. El notebook obtiene las credenciales del entorno y las comprueba antes de probar el envío. Fragmento de las celdas originales:

```python
import os
import requests
from dotenv import load_dotenv

load_dotenv(override=True)
pushover_user = os.getenv("PUSHOVER_USER")
pushover_token = os.getenv("PUSHOVER_TOKEN")
pushover_url = "https://api.pushover.net/1/messages.json"

def push(message):
    print(f"Push: {message}")
    payload = {"user": pushover_user, "token": pushover_token, "message": message}
    requests.post(pushover_url, data=payload)

def record_user_details(email, name="Name not provided", notes="not provided"):
    push(f"Recording interest from {name} with email {email} and notes {notes}")
    return "OK"

def record_unknown_question(question):
    push(f"Recording {question} asked that I couldn't answer")
    return "OK"
```

La llamada `push("HEY!!")` del notebook realiza un envío real si está configurado. No se debe ejecutar sin querer. El texto `OK` tampoco acredita la entrega: la función no comprueba el estado HTTP. En producción, evitar registrar datos personales sin necesidad, limitar destinatarios y configurar timeouts.

```mermaid
flowchart TD
    A[Visitante] --> B[Digital Twin]
    B --> C{Necesidad detectada}
    C -->|Contacto| D[record_user_details]
    C -->|Pregunta desconocida| E[record_unknown_question]
    D --> F[push]
    E --> F
    F --> G[API Pushover]
    G --> H[Notificación móvil]
    classDef agent fill:#e8e4fa,stroke:#7950c9,color:#242038
    class B agent
```

| Componente | Responsabilidad |
|---|---|
| `push()` | Realiza la petición HTTP de notificación. |
| `record_user_details()` | Recoge información de contacto aportada por el visitante. |
| `record_unknown_question()` | Registra una pregunta que el asistente no sabe responder. |
| `.env` | Proporciona credenciales sin incluirlas en el código. |

### 5.1A. Configuración de Pushover y prueba de conectividad

Según la demostración del día 5, en [Pushover](https://pushover.net/) se crea una cuenta, se obtiene la User Key y se registra una aplicación para obtener su API Token. Se instala la aplicación móvil y se vincula a la misma cuenta. Los prefijos `u` y `a` son las comprobaciones superficiales del notebook, no una autenticación efectiva. La oferta de prueba y los precios mencionados en el vídeo no se han verificado.

```dotenv
PUSHOVER_USER=tu_user_key
PUSHOVER_TOKEN=tu_application_token
```

Guardar `.env`, seleccionar el kernel del proyecto y cargar las variables. Probar `push("HEY!!")` solo si se desea enviar una notificación real. El instructor confirma que recibió la notificación en el móvil. Si no se quiere usar este servicio, se puede conservar el registro local en un fichero del Lab 3. El diccionario `payload` se envía mediante `data=payload` (datos de formulario HTTP), no mediante `json=payload`.

```mermaid
flowchart TD
    A[Cuenta Pushover] --> B[User Key]
    A --> C[Registrar aplicación]
    C --> D[API Token]
    B --> E[Variables de entorno]
    D --> E
    E --> F[push: HTTP POST]
    F --> G[Servicio Pushover]
    G --> H[Aplicación móvil vinculada]
    classDef code fill:#dbeafe,stroke:#3978cc,color:#172c47
    classDef external fill:#dcfce7,stroke:#16a34a,color:#14532d
    class E,F code
    class G,H external
```

| Componente | Responsabilidad |
|---|---|
| `PUSHOVER_USER` | Identifica el destinatario configurado. |
| `PUSHOVER_TOKEN` | Autentica la aplicación ante el servicio. |
| `requests.post(..., data=payload)` | Envía los datos de formulario al endpoint. |
| `push("HEY!!")` | Prueba manual con efecto externo real. |
| Aplicación móvil | Recibe las notificaciones de la cuenta vinculada. |

### 5.2. Esquemas y dispatcher

Los esquemas describen al modelo qué funciones puede solicitar. Código original del notebook:

```python
record_user_details_json = {
    "name": "record_user_details",
    "description": "Use this tool to record that a user is interested in being in touch and provided an email address",
    "parameters": {
        "type": "object",
        "properties": {
            "email": {"type": "string", "description": "The email address of this user"},
            "name": {"type": "string", "description": "The user's name, if they provided it"},
            "notes": {"type": "string", "description": "Any additional info about the conversation that's worth recording to give context"}
        },
        "required": ["email"],
        "additionalProperties": False
    }
}
record_unknown_question_json = {
    "name": "record_unknown_question",
    "description": "Always use this tool to record any question that couldn't be answered as you didn't know the answer",
    "parameters": {
        "type": "object",
        "properties": {
            "question": {"type": "string", "description": "The question that couldn't be answered"}
        },
        "required": ["question"],
        "additionalProperties": False
    }
}
tools = [{"type": "function", "function": record_user_details_json},
        {"type": "function", "function": record_unknown_question_json}]
```

El notebook muestra primero un dispatcher con `if` y `elif`, y después una alternativa mediante `globals()`:

```python
def handle_tool_calls(tool_calls):
    results = []
    for tool_call in tool_calls:
        tool_name = tool_call.function.name
        arguments = json.loads(tool_call.function.arguments)
        print(f"Tool called: {tool_name}", flush=True)
        tool = globals().get(tool_name)
        result = tool(**arguments) if tool else "No tool found"
        results.append({"role": "tool","content": json.dumps(result),"tool_call_id": tool_call.id})
    return results
```

**Mejora didáctica adicional:** sustituir la búsqueda en el espacio global por una lista explícita de funciones autorizadas. El esquema por sí solo no constituye un control de autorización.

```python
allowed_tools = {
    "record_user_details": record_user_details,
    "record_unknown_question": record_unknown_question,
}
# Dentro del dispatcher, en lugar de globals().get(tool_name):
tool = allowed_tools.get(tool_name)
```

```mermaid
flowchart TD
    A[Tool call del LLM] --> B[Nombre y argumentos JSON]
    B --> C[Dispatcher]
    C --> D{Función autorizada?}
    D -->|Sí| E[Ejecutar función]
    D -->|No| F[Devolver error controlado]
    E --> G[Resultado con tool_call_id]
    F --> G
    G --> H[LLM]
```

El diagrama representa la mejora con autorización explícita, no una garantía del código original.

| Componente | Responsabilidad |
|---|---|
| `tools` | Describe las herramientas disponibles para el modelo. |
| `required` | Identifica argumentos obligatorios del esquema. |
| `json.loads()` | Deserializa los argumentos de la solicitud. |
| `globals().get()` | Localiza una función por nombre; no es una lista de autorización. |
| `allowed_tools` | Mejora propuesta para restringir las funciones invocables. |
| `tool_call_id` | Correlaciona cada resultado con la solicitud correspondiente. |

### 5.2A. Del dispatcher explícito al mapa de herramientas

El instructor separa la ejecución de herramientas de `chat()` para soportar varias funciones. La primera versión, con `if` y `elif`, compara el nombre recibido con cada función conocida. Código del notebook, reproducido como extracto:

```python
if tool_name == "record_user_details":
    result = record_user_details(**arguments)
elif tool_name == "record_unknown_question":
    result = record_unknown_question(**arguments)
```

`**arguments` expande un diccionario en argumentos nombrados de Python. La versión con `globals().get(tool_name)` reduce repetición, pero el instructor advierte que permite resolver nombres fuera del conjunto declarado. El espacio global contiene otros objetos además de funciones. En la versión modular mostrada en el vídeo se usa un `tool_map` explícito, equivalente en finalidad al ejemplo `allowed_tools` anterior. No se ha inspeccionado aquí el fichero `tools.py` para reproducirlo literalmente.

```mermaid
flowchart TD
    A[Nombre solicitado por el LLM] --> B{Estrategia de despacho}
    B --> C[if / elif: nombres conocidos]
    B --> D[globals: espacio global]
    B --> E[tool_map: lista explícita]
    C --> F[Función seleccionada]
    D --> G[Riesgo: nombres no autorizados]
    E --> H{Nombre permitido?}
    H -->|Sí| F
    H -->|No| I[Rechazar solicitud]
    classDef risk fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef good fill:#dcfce7,stroke:#16a34a,color:#14532d
    class G risk
    class E,H good
```

| Componente | Responsabilidad |
|---|---|
| `if / elif` | Selecciona funciones mediante ramas explícitas. |
| `**arguments` | Pasa los valores deserializados como argumentos nombrados. |
| `globals()` | Devuelve el espacio de nombres global; no debe ser la frontera de seguridad. |
| `tool_map` | Restringe el despacho a funciones registradas. |
| Validación de parámetros | Control adicional necesario antes de ejecutar acciones. |

### 5.3. Agent Loop generalizado

Se reutiliza el contexto profesional del Lab 3 (`twin/linkedin.pdf`, `twin/summary.txt`). El nuevo system prompt pide registrar contactos y preguntas desconocidas mediante las herramientas. El código original del bucle es:

```python
def chat(message, history):
    messages = [{"role": "system", "content": system_prompt}] + history + [{"role": "user", "content": message}]
    response = openai.chat.completions.create(model="gpt-5.4-mini", messages=messages, tools=tools)
    while response.choices[0].finish_reason=="tool_calls":
        message = response.choices[0].message
        tool_calls = message.tool_calls
        results = handle_tool_calls(tool_calls)
        messages.append(message)
        messages.extend(results)
        response = openai.chat.completions.create(model="gpt-5.4-mini", messages=messages, tools=tools)
    return response.choices[0].message.content
```

```mermaid
sequenceDiagram
    participant U as Visitante
    participant C as chat y Agent Loop
    participant L as LLM
    participant D as Dispatcher
    participant T as Función Python
    U->>C: Mensaje e historial
    C->>L: messages y tools
    loop Mientras finish_reason sea tool_calls
        L-->>C: Solicitudes de herramientas
        C->>D: tool_calls
        D->>T: Argumentos
        T-->>D: Resultado
        D-->>C: Mensajes role tool
        C->>L: Contexto actualizado
    end
    L-->>C: Respuesta final
    C-->>U: Texto
```

El modelo decide qué solicitar; el código decide cómo ejecutar. El bucle no incluye un límite de iteraciones, ni validaciones de todos los parámetros ni reintentos controlados. Tampoco transmite automáticamente los detalles de herramientas de turnos anteriores a Gradio: devuelve únicamente el texto final.

| Componente | Responsabilidad |
|---|---|
| `chat()` | Construye el contexto y ejecuta el bucle. |
| `finish_reason` | Señala si el modelo solicita herramientas. |
| `handle_tool_calls()` | Despacha las solicitudes y reúne resultados. |
| `messages.extend(results)` | Añade los resultados al contexto de la siguiente inferencia. |
| `gr.ChatInterface(chat)` | Presenta el asistente al visitante. |

### 5.3A. Context Engineering aplicado y pruebas del Digital Twin

El instructor reformula las instrucciones para orientar al visitante hacia temas profesionales y repite en el system prompt cuándo debe usar las herramientas. El esquema de `record_user_details` exige únicamente `email`; `name` y `notes` son opcionales y tienen valores predeterminados en Python. Para `record_unknown_question`, la descripción insiste en registrar las preguntas sin respuesta. Esta repetición puede mejorar la frecuencia de uso de las herramientas, pero no la garantiza: debe medirse con casos de prueba.

En la demostración, el usuario pregunta por el músico favorito del titular. El agente notifica la pregunta y responde que queda fuera del ámbito profesional. En una segunda prueba, el visitante facilita un correo para contactar; el agente envía una notificación con el contacto y notas. Son observaciones del instructor, no ejecuciones realizadas durante la preparación de esta guía.

```mermaid
flowchart TD
    A[Mensaje del visitante] --> B[LLM con contexto profesional]
    B --> C{Intención y conocimiento disponible}
    C -->|Consulta profesional conocida| D[Respuesta]
    C -->|Interés de contacto| E[Registrar contacto]
    C -->|Pregunta sin respuesta| F[Registrar pregunta]
    E --> G[Pushover]
    F --> G
    F --> H[Revisar lagunas de conocimiento]
    H --> I[Actualizar contexto autorizado]
    I --> B
    classDef agent fill:#fef3c7,stroke:#d97706,color:#46350c
    class B agent
```

La actualización de contexto es una tarea posterior del responsable, no una modificación automática implementada por el notebook. No todas las preguntas fuera de alcance merecen ampliar el perfil.

| Componente | Responsabilidad |
|---|---|
| System Prompt | Refuerza el ámbito profesional y las condiciones de uso de las herramientas. |
| Descripción de la Tool | Ayuda al modelo a identificar cuándo solicitarla. |
| `record_unknown_question` | Proporciona señales sobre preguntas no cubiertas. |
| Evaluación de casos | Comprueba respuestas, solicitudes de herramientas y efectos reales. |
| Context Engineering | Mejora iterativamente el contexto a partir de evidencia. |

### 5.4. Modularización y despliegue

El notebook explica que el ejemplo se divide en módulos dentro de `twin/`:

```mermaid
flowchart TD
    U[Visitante web] --> A[app.py: Gradio y LLM]
    A --> C[context.py: System Prompt]
    C --> P[linkedin.pdf y summary.txt]
    A --> T[tools.py: esquemas y ejecución]
    T --> N[Pushover]
    S[styles.py] --> A
```

Desde la raíz del repositorio:

```bash
cd 1_foundations/twin
uv run app.py
```

El notebook conserva instrucciones de Hugging Face Spaces y enlaza una alternativa en Render. Según el fichero del curso, se crea un repositorio privado con los módulos, `requirements.txt` y los documentos personales; se configura el servicio Python con `pip install -r requirements.txt` como comando de build y `python app.py` como comando de inicio. Las variables `GRADIO_SERVER_NAME=0.0.0.0` y `GRADIO_SERVER_PORT=10000` corresponden a esa receta de despliegue. Las credenciales se configuran como secretos del servicio, no en Git. No se han comprobado los precios, condiciones comerciales ni disponibilidad actual de estos servicios.

Referencias: [directorio twin](https://github.com/ed-donner/agents/tree/main/1_foundations/twin), [instrucciones de Render](https://github.com/ed-donner/agents/blob/main/1_foundations/RENDER_INSTRUCTIONS.md), [despliegue de Gradio](https://www.gradio.app/guides/sharing-your-app).

| Componente | Responsabilidad |
|---|---|
| `context.py` | Carga los documentos y construye el prompt. |
| `tools.py` | Define herramientas y su despacho. |
| `app.py` | Implementa la aplicación y las llamadas al LLM. |
| `styles.py` | Define estilos de Gradio. |
| `requirements.txt` | Declara dependencias del despliegue. |
| Render / Hugging Face | Alternativas de alojamiento descritas en el curso. |

Ejercicios: personalizar el perfil, añadir fuentes de conocimiento, integrar un evaluador, incorporar otras herramientas autorizadas y probar los casos de error. No publicar datos personales sin revisar su contenido.

### 5.5. De notebook a aplicación mantenible

El instructor recomienda experimentar primero en Jupyter (prompts, modelos y contexto), medir la calidad y pasar a módulos cuando el comportamiento sea suficientemente estable. En la demostración, `context.py` construye `TWIN_SYSTEM_PROMPT` (el nombre se menciona oralmente), elimina espacios sobrantes con `strip()` y añade pautas de presentación Markdown. `tools.py` agrupa funciones, esquemas y dispatcher autorizado. `styles.py` reúne estilos y preguntas de ejemplo; `app.py` integra las tres piezas y lanza Gradio. Los tests unitarios se recomiendan, pero no fueron implementados en la demostración descrita.

```mermaid
flowchart LR
    A[Notebook: experimentar] --> B[Evaluar resultados]
    B -->|Iterar| A
    B -->|Comportamiento aceptable| C[Separar módulos]
    C --> D[Pruebas unitarias e integración]
    D --> E[uv run app.py]
    E --> F[Validar interfaz y Tools]
    classDef code fill:#dbeafe,stroke:#3978cc,color:#172c47
    class A,C,E code
```

| Componente | Responsabilidad |
|---|---|
| Notebook | Facilita experimentos y diagnóstico interactivo. |
| `context.py` | Centraliza perfil, instrucciones y construcción del contexto. |
| `tools.py` | Separa las acciones externas y el despacho de herramientas. |
| `styles.py` | Centraliza apariencia y preguntas de ejemplo. |
| `app.py` | Integra dependencias, callback de chat y lanzamiento. |
| `uv run app.py` | Ejecuta el script en el entorno del proyecto. |
| Tests | Verifican contratos de módulos y flujos completos antes de publicar. |

### 5.6. Despliegue del Digital Twin: vídeo original y actualización del repositorio

**Importante:** el vídeo describe el despliegue gratuito en Hugging Face Spaces. El notebook consultado posteriormente contiene un aviso fechado el 9 de julio de 2026 que señala un cambio de condiciones para Gradio y remite a `RENDER_INSTRUCTIONS.md`. Se conservan ambas vías como material del curso; no se han comprobado las condiciones comerciales vigentes ni se garantiza que exista actualmente alojamiento gratuito.

#### 5.6.1. Hugging Face Spaces — procedimiento mostrado en el vídeo

1. Crear una cuenta y un token con permiso de escritura suficiente para crear el Space. Preferir permisos limitados a los recursos necesarios.
2. Autenticarse y verificar la identidad. El vídeo utiliza `uvx hf auth login --token YOUR_TOKEN_HERE`; como precaución adicional, es preferible introducir el token mediante el flujo interactivo para no dejarlo en el historial del terminal ni en celdas del notebook.
3. Desde el directorio `1_foundations/twin`, ejecutar `uv run gradio deploy`. En la demostración se seleccionan `twin`, `app.py`, CPU Basic, sin añadir secretos durante el asistente y sin GitHub Actions.
4. En Settings → Variables and Secrets, añadir como secretos `OPENAI_API_KEY`, `PUSHOVER_USER` y `PUSHOVER_TOKEN`. No subir `.env`. Revisar también si los documentos personales serán públicos.
5. Reiniciar el Space, abrir App y probar una pregunta profesional y una pregunta desconocida; comprobar la notificación en el móvil. El instructor muestra que la aplicación publicada respondió y envió la notificación.
6. Para actualizar, repetir el despliegue según las instrucciones del notebook; el README generado contiene configuración del Space. Revisar antes de eliminarlo o regenerarlo. El vídeo también muestra cómo incrustar el Space en una web y eliminarlo desde Settings cuando ya no se utiliza.

```bash
uvx hf auth login
uvx hf auth whoami
# Desde la raíz del proyecto:
cd 1_foundations/twin
uv run gradio deploy
```

```mermaid
flowchart TD
    A[Aplicación local] --> B[Autenticación HF]
    B --> C[gradio deploy]
    C --> D[Space y build]
    E[Secretos configurados en el servicio] --> F[Reinicio]
    D --> F
    F --> G[Aplicación web]
    G --> H[Prueba funcional]
    H --> I[Verificar notificación]
    classDef external fill:#dcfce7,stroke:#16a34a,color:#14532d
    class D,G,I external
```

| Componente | Responsabilidad |
|---|---|
| `uvx` | Ejecuta una herramienta CLI en un entorno gestionado por uv. |
| `hf auth whoami` | Verifica la identidad autenticada. |
| `HF_TOKEN` | Credencial de acceso a Hugging Face, si se necesita guardar localmente. |
| `gradio deploy` | Publica o actualiza el proyecto Gradio en un Space. |
| Secrets | Inyectan credenciales en el entorno de ejecución remoto. |
| Restart Space | Reinicia la aplicación con la configuración del servicio. |

#### 5.6.2. Render — alternativa documentada posteriormente

La guía del repositorio propone un repositorio privado independiente con `app.py`, `context.py`, `tools.py`, `styles.py`, `requirements.txt`, `summary.txt` y `linkedin.pdf` (revisar la información personal antes de subirla). Crear un Web Service Python conectado al repositorio, con los siguientes parámetros de la receta del curso:

| Parámetro | Valor descrito |
|---|---|
| Build Command | `pip install -r requirements.txt` |
| Start Command | `python app.py` |
| `GRADIO_SERVER_NAME` | `0.0.0.0` |
| `GRADIO_SERVER_PORT` | `10000` |
| Credenciales | `OPENAI_API_KEY`, `PUSHOVER_USER`, `PUSHOVER_TOKEN` |

```mermaid
flowchart LR
    A[Repositorio privado] --> B[Render Web Service]
    B --> C[Instalar dependencias]
    C --> D[Iniciar app.py]
    E[Variables del servicio] --> D
    D --> F[URL HTTPS]
    F --> G[Prueba funcional y logs]
```

| Componente | Responsabilidad |
|---|---|
| Repositorio privado | Conserva código y documentos con acceso restringido. |
| Build | Instala dependencias declaradas. |
| Start | Ejecuta el servidor de la aplicación. |
| Variables de entorno | Configuran credenciales y escucha de Gradio. |
| Logs | Permiten diagnosticar fallos de arranque y ejecución. |

Fuente: [RENDER_INSTRUCTIONS.md](https://github.com/ed-donner/agents/blob/main/1_foundations/RENDER_INSTRUCTIONS.md), consultado en la primera revisión del repositorio.

### 5.7. Operación, costes y evolución

El instructor propone limitar el coste con modelos pequeños, controles del proveedor y rate limiting, retirar el servicio si deja de utilizarse y mejorar el contexto a partir de preguntas reales. Como aclaración técnica, no debe darse por hecho que cualquier presupuesto configurado en un proveedor sea un límite duro de gasto. Un servicio público necesita límites propios de solicitudes, tokens, iteraciones y notificaciones, además de supervisión de costes.

Los ejercicios propuestos incluyen añadir RAG o Agentic RAG, ampliar el conjunto de herramientas, incorporar comunicación humana en directo (por ejemplo, Telegram) y aplicar el Evaluator-Optimizer para validar respuestas profesionales. Son propuestas, no funcionalidades implementadas en el notebook. En acciones externas sensibles, un guardrail de salida no deshace efectos ya ejecutados: validar y autorizar antes de actuar.

```mermaid
flowchart TD
    A[Servicio público] --> B[Control de acceso y rate limit]
    B --> C[Agent Loop con presupuesto]
    C --> D{Acción externa autorizada?}
    D -->|Sí| E[Ejecutar y comprobar resultado]
    D -->|No| F[Rechazar acción]
    C --> G[Evaluar respuesta]
    G --> H[Medir calidad y coste]
    H --> I[Iterar contexto y herramientas]
```

| Componente | Responsabilidad |
|---|---|
| Rate limiting | Limita frecuencia de solicitudes y abuso. |
| Presupuesto | Acota consumo de inferencia y herramientas. |
| Guardrails | Comprueban políticas antes de acciones y respuestas. |
| Agentic RAG | Permite solicitar información adicional mediante herramientas. |
| Evaluación continua | Contrasta calidad, coste y resultados reales. |

## 6. Extra — Agent Loop con checklist y TUI

Este notebook hace visible un bucle de agente mediante una interfaz de terminal y herramientas para planificar y marcar tareas. No utiliza un framework de agentes.

### 6.1. Estado y herramientas

```python
from rich.console import Console
from dotenv import load_dotenv
from openai import OpenAI
import json
load_dotenv(override=True)

openai = OpenAI()

def show(text):
    try:
        Console().print(text)
    except Exception:
        print(text)

checklist = []
completed = []

def get_checklist_report() -> str:
    result = ""
    for index, item in enumerate(checklist):
        if completed[index]:
            result += f"Checklist #{index + 1}: [green][strike]{item}[/strike][/green]\n"
        else:
            result += f"Checklist #{index + 1}: {item}\n"
    show(result)
    return result

def create_checklist(descriptions: list[str]) -> str:
    checklist.extend(descriptions)
    completed.extend([False] * len(descriptions))
    return get_checklist_report()

def mark_complete(index: int, completion_notes: str) -> str:
    if 1 <= index <= len(checklist):
        completed[index - 1] = True
    else:
        return "No checklist at this index."
    Console().print(completion_notes)
    return get_checklist_report()
```

Fragmentos originales agrupados para facilitar el estudio. Las listas son estado Python en RAM. La herramienta añade tareas a las existentes, no sustituye automáticamente la lista. Los índices visibles empiezan en 1, pero las listas Python empiezan en 0. En una aplicación multiusuario habría que aislar este estado por sesión.

```mermaid
flowchart LR
    A[create_checklist] --> B[checklist]
    A --> C[completed: False]
    D[mark_complete] --> C
    B --> E[get_checklist_report]
    C --> E
    E --> F[Rich Console]
    E --> G[Resultado para LLM]
```

| Componente | Responsabilidad |
|---|---|
| `checklist` | Almacena las descripciones de tareas. |
| `completed` | Almacena el estado booleano de cada tarea. |
| `create_checklist()` | Añade tareas pendientes. |
| `mark_complete()` | Marca una tarea como terminada y muestra notas. |
| `get_checklist_report()` | Genera y muestra el estado de las tareas. |
| Rich | Formatea la salida de terminal. |

### 6.2. Planificación y ejecución

El notebook declara esquemas JSON para `create_checklist` (lista de cadenas) y `mark_complete` (índice entero y notas de finalización). Los combina como Function Tools de Chat Completions; no se trata de objetos `FunctionTool` del Agents SDK.

```python
create_checklist_json = {
    "name": "create_checklist",
    "description": "Add new checklist from a list of descriptions and return the full list",
    "parameters": {
        "type": "object",
        "properties": {
            "descriptions": {"type": "array", "items": {"type": "string"}, "title": "Descriptions of checklist items"}
        },
        "required": ["descriptions"],
        "additionalProperties": False
    }
}
mark_complete_json = {
    "name": "mark_complete",
    "description": "Mark complete the checklist item at the given position (starting from 1) and return the full list",
    "parameters": {
        "properties": {
            "index": {"description": "The 1-based index of the checklist item to mark as complete", "title": "Index", "type": "integer"},
            "completion_notes": {"description": "Notes about how you completed the checklist item in rich console markup", "title": "Completion Notes", "type": "string"}
        },
        "required": ["index", "completion_notes"],
        "type": "object",
        "additionalProperties": False
    }
}
tools = [{"type": "function", "function": create_checklist_json},
        {"type": "function", "function": mark_complete_json}]

def handle_tool_calls(tool_calls):
    results = []
    for tool_call in tool_calls:
        tool_name = tool_call.function.name
        arguments = json.loads(tool_call.function.arguments)
        tool = globals().get(tool_name)
        result = tool(**arguments) if tool else {}
        results.append({"role": "tool","content": json.dumps(result),"tool_call_id": tool_call.id})
    return results

def loop(messages):
    response = openai.chat.completions.create(model="gpt-5.5", messages=messages, tools=tools)
    while response.choices[0].finish_reason == "tool_calls":
        message = response.choices[0].message
        tool_calls = message.tool_calls
        results = handle_tool_calls(tool_calls)
        messages.append(message)
        messages.extend(results)
        response = openai.chat.completions.create(model="gpt-5.5", messages=messages, tools=tools)
    show(response.choices[0].message.content)
```

El prompt del ejemplo solicita crear un plan, ejecutar sus pasos y ofrecer una solución formateada con Rich. El problema de los trenes entre Boston y Nueva York no proporciona distancia: el prompt pide estimar cantidades faltantes, por lo que la solución depende de una hipótesis, no de un dato exacto.

```mermaid
flowchart TD
    A[Problema] --> B[LLM: planificar]
    B --> C[create_checklist]
    C --> D[LLM: resolver un paso]
    D --> E[mark_complete]
    E --> F[Estado actualizado]
    F --> G{El modelo solicita otra Tool?}
    G -->|Sí| D
    G -->|No| H[Solución en terminal]
    classDef agent fill:#e8e4fa,stroke:#7950c9,color:#242038
    class B,D agent
```

El flujo es conceptual: el modelo puede cambiar el orden o terminar antes de completar la lista. Marcar una tarea como hecha tampoco demuestra su ejecución correcta. Para imponer un plan obligatorio, el código debe comprobar todos los estados antes de aceptar la salida.

| Componente | Responsabilidad |
|---|---|
| `system_message` | Solicita planificación, ejecución y respuesta final. |
| `loop()` | Controla el ciclo de llamadas al modelo y herramientas. |
| `messages` | Conserva las interacciones del bucle. |
| `handle_tool_calls()` | Ejecuta herramientas solicitadas por el modelo. |
| Checklist | Hace visible el avance declarado, no lo certifica. |
| TUI | Interfaz textual de terminal para observar el proceso. |

### 6.3. Demostración del Extra: hacer visible el Agent Loop

El vídeo explica que la interfaz de terminal y una checklist hacen perceptible el avance del agente, a diferencia del Digital Twin, cuyo bucle se ejecuta en cada mensaje de chat. Primero se prueban las funciones sin LLM: se añaden tres tareas de ejemplo y se marca la primera como completada. Rich muestra el elemento tachado y en verde; las listas Python mantienen el estado. Después se reinician ambas listas y se ejecuta el bucle con las dos herramientas declaradas.

El instructor cambia de GPT-5.4 mini a GPT-5.5 para la demostración final (el notebook consultado ya utiliza `gpt-5.5`). El problema de los trenes produce cinco elementos de checklist y una respuesta de las 16:06, según el vídeo. No se dispone de una distancia exacta entre puntos de partida: el resultado es una estimación condicionada por el supuesto que adopte el modelo. Si la distancia supuesta es D millas, a las 15:00 queda D − 60 millas entre trenes, y la velocidad de acercamiento es 140 mph (si D es mayor que 60). El tiempo restante es (D − 60)/140 horas. No se debe tratar la hora mostrada como solución única.

```mermaid
sequenceDiagram
    participant P as Python loop
    participant L as LLM
    participant T as Checklist Tools
    participant R as Rich Console
    P->>L: Problema e instrucciones
    L-->>P: create_checklist
    P->>T: Crear tareas
    T->>R: Mostrar pendientes
    T-->>P: Estado de lista
    loop Mientras haya tool calls
        P->>L: Estado y resultados
        L-->>P: mark_complete y notas
        P->>T: Actualizar estado
        T->>R: Mostrar avance
        T-->>P: Lista actualizada
    end
    P->>L: Continuar con el contexto actualizado
    L-->>P: Respuesta final
    P->>R: Mostrar solución
```

El diagrama es una representación del comportamiento observado, no una secuencia impuesta por el código: la función `loop()` repite mientras recibe `tool_calls`. La checklist registra progreso declarado; no expone razonamiento interno ni acredita por sí sola que las tareas se hayan realizado. La planificación puede ser útil, pero su beneficio debe evaluarse frente a una solución directa. Para producción, utilizar un mapa explícito de herramientas, un límite de iteraciones y una comprobación final del estado.

| Componente | Responsabilidad |
|---|---|
| `create_checklist()` | Materializa el plan propuesto por el LLM como estado Python. |
| `mark_complete()` | Actualiza el estado de un elemento y muestra notas. |
| `Console().print()` | Presenta el avance con formato Rich. |
| `while` | Permite nuevas inferencias tras cada lote de resultados. |
| `finish_reason` | Determina cuándo termina el bucle del ejemplo. |
| Validación final | Comprueba objetivos y evidencias independientemente de las marcas. |

Ejercicio del instructor: reconstruir el Agent Loop desde cero y repetir con otro problema. El cierre de la semana conecta el trabajo manual con el SDK de la semana 2, que automatiza gran parte de esta infraestructura.

## 7. Comparativa con OpenAI Agents SDK

```mermaid
flowchart LR
    subgraph F[Semana 1: Foundations]
      A[Chat Completions] --> B[While manual]
      B --> C[Dispatcher y JSON Schema manual]
    end
    subgraph S[Semana 2: Agents SDK]
      D[Agent] --> E[Runner]
      E --> G[function_tool y Agent Loop integrado]
    end
```

| Componente o responsabilidad | Foundations | Agents SDK |
|---|---|---|
| Configuración del asistente | `messages` y modelo | `Agent` |
| Definición de herramientas locales | Esquemas escritos a mano | `@function_tool` |
| Ejecución de herramientas | Dispatcher propio | Runner y runtime del SDK |
| Agent Loop | `while` explícito | Gestionado por Runner |
| Historial | Lista `messages` | Entrada manual o Sessions |
| Observabilidad | Logs propios | Tracing integrado |
| Controles de negocio | Código propio | Código propio y guardrails cuando proceda |

El SDK abstrae la mecánica, pero no elimina la necesidad de gestionar permisos, costes, límites y efectos externos.

## 8. Resumen global de conceptos

| Componente | Responsabilidad |
|---|---|
| LLM | Genera respuestas y puede solicitar herramientas. |
| API / endpoint | Interfaz remota o local para realizar inferencias. |
| `OpenAI()` | Cliente Python de la API. |
| `base_url` | Selecciona el endpoint compatible. |
| `messages` | Contexto enviado al modelo. |
| System Prompt | Describe el rol, contexto y reglas. |
| LLM as a Judge | Evalúa respuestas mediante otro modelo; no sustituye una evaluación objetiva. |
| Ollama | Ejecuta modelos localmente cuando se utiliza su servicio local. |
| Gradio | Proporciona una interfaz de chat. |
| JSON Schema | Describe argumentos esperados de herramientas. |
| Tool call | Solicitud de ejecución generada por el modelo. |
| Dispatcher | Resuelve y ejecuta funciones autorizadas. |
| Agent Loop | Repite inferencia y ejecución hasta una condición de parada. |
| Pushover | Canal de notificación externo. |
| Checklist | Estado de planificación y progreso de tareas. |

## 9. Fuentes y alcance

Fuente principal: [ed-donner/agents — 1_foundations](https://github.com/ed-donner/agents/tree/main/1_foundations), rama `main`, consultada mediante el conector GitHub el 13 de diciembre de 2026.

| Notebook | SHA del blob consultado |
|---|---|
| [1_lab1.ipynb](https://github.com/ed-donner/agents/blob/main/1_foundations/1_lab1.ipynb) | `e4d2488de12c7e495faf916aaf7130229592e9d6` |
| [2_lab2.ipynb](https://github.com/ed-donner/agents/blob/main/1_foundations/2_lab2.ipynb) | `fa431a5942a029453c87e5702e00ad73f9773e43` |
| [3_lab3.ipynb](https://github.com/ed-donner/agents/blob/main/1_foundations/3_lab3.ipynb) | `1efe47ece1bb373e51dcf53b30f5d009fae1276c` |
| [4_lab4.ipynb](https://github.com/ed-donner/agents/blob/main/1_foundations/4_lab4.ipynb) | `df6249b8466f512176bfbaf27df50ceb62bef3f6` |
| [5_extra.ipynb](https://github.com/ed-donner/agents/blob/main/1_foundations/5_extra.ipynb) | `8050cee8b689c2721471e7b0b331360e0025f75d` |

Documento didáctico unificado basado en los notebooks: selecciona y agrupa fragmentos de código, conserva identificadores y prompts de los ejemplos reproducidos literalmente cuando procede y señala adaptaciones didácticas. No es una transcripción íntegra de todas las celdas. Se incluye el notebook extra; se excluyen las contribuciones comunitarias y no se inspeccionan los módulos de `twin/` individualmente. Se han incorporado las nueve transcripciones adjuntas de preparación, día 1, teoría del día 2 y primera parte del día 3, junto con los dos fragmentos pegados directamente sobre patrones de diseño y el inicio del Lab 2. La segunda entrega incorpora siete archivos adicionales y un fragmento pegado sobre Tool Calling: completan el Lab 2 y el Lab 3 y cubren la introducción teórica del día 5 (Context Engineering). La tercera entrega completa la cobertura de la implementación del Lab 4, su despliegue y el notebook Extra mediante los fragmentos pegados y dos archivos adjuntos. Se han integrado las explicaciones y resultados de las demostraciones sin sustituir el código de los notebooks. Las diferencias entre vídeo y notebook se señalan explícitamente. No se han ejecutado llamadas a modelos, envíos, despliegues ni instalado dependencias. Los modelos y servicios se describen según el material del curso, sin verificar su disponibilidad actual. Los diagramas son ilustraciones complementarias; no se han renderizado en Obsidian.

### Transcripciones incorporadas

| Fuente | Contenido |
|---|---|
| `Texto pegado(7).txt` | Preparación general y filosofía de experimentación. |
| `Texto pegado (2)(2).txt` | Instalación Windows. |
| `Texto pegado (3).txt` | Instalación macOS. |
| `Markdown pegado (4).md` | API Key, `.env`, kernel y preparación del Lab 1. |
| `Texto pegado (5).txt` | Lab 1, llamadas encadenadas y ejercicio comercial. |
| `Markdown pegado (6).md` | Definición de agente y distinción workflow/agent. |
| Fragmento pegado: Building Effective Agents | Cinco patrones de workflow y patrón de agente. |
| `Markdown pegado (7).md` | Riesgos, guardrails, métricas y arquitectura. |
| `Texto pegado (8).txt` | Familias de modelos y proveedores. |
| Fragmento pegado: inicio del Lab 2 | Generación de la pregunta y objetivos. |
| `Texto pegado (9).txt` | Clientes compatibles y respuestas de competidores hasta Kimi. |

#### Segunda entrega de transcripciones

| Fuente | Contenido |
|---|---|
| `Markdown pegado(3).md` | Ollama y tres competidores locales. |
| `Texto pegado (2)(3).txt` | Juez, ranking y cierre del Lab 2. |
| `Texto pegado (3)(1).txt` | Ecosistema de agentes y frameworks. |
| Fragmento pegado: Tool Calling | Intención, herramientas, autonomía y Agent Loop. |
| `Texto pegado (4).txt` | Perfil profesional, System Prompt e historial. |
| `Markdown pegado (5).md` | Gradio, función local y esquema de herramienta. |
| `Texto pegado (6).txt` | Del if al while, errores, pruebas y guardrail. |
| `Texto pegado (7).txt` | Context Engineering e introducción del día 5. |

#### Tercera entrega de transcripciones

| Fuente | Contenido |
|---|---|
| Fragmento pegado: Pushover y herramientas | Configuración, notificaciones, esquemas y pruebas. |
| Fragmento pegado: dispatcher y Digital Twin | `if`, `globals()`, mapa de herramientas, prompt y Agent Loop. |
| Fragmento pegado: módulos Python | Separación de responsabilidades, `uv run app.py` y pruebas. |
| `Texto pegado(8).txt` | Despliegue en Hugging Face, secretos, costes y ejercicios. |
| `Texto pegado (2)(4).txt` | Extra: Rich, checklist, Agent Loop y cierre de semana. |

Referencia conceptual mencionada por el instructor: [Building Effective Agents — Anthropic](https://www.anthropic.com/research/building-effective-agents). La explicación se basa en la transcripción facilitada; no se ha cotejado independientemente el artículo en esta revisión.
