# OpenAI Agents SDK — Conceptos fundamentales

## 1. Introducción

OpenAI Agents SDK es un framework de código abierto, ligero y flexible para desarrollar aplicaciones de agentes de IA. Permite trabajar con modelos de diferentes proveedores y simplifica tareas como el *tool calling*, evitando gestionar manualmente buena parte del JSON y de la comunicación con los LLM.

Su filosofía es mantener pocas abstracciones y permitir que el desarrollador conserve el control de la aplicación. Algunas funcionalidades, como los handoffs y los guardrails, son más prescriptivas, pero también pueden implementarse directamente en Python.

## 2. Conceptos principales

| Concepto | Definición |
|---|---|
| `Agent` | Configuración de un LLM, sus instrucciones y las herramientas disponibles. |
| `Runner` | Componente que ejecuta el bucle del agente. |
| `Tools` | Herramientas que el agente puede invocar para realizar acciones u obtener información. |
| `Agents as tools` | Un agente invoca a otro como herramienta y recibe su resultado. |
| `Handoffs` | Transferencia del control a otro agente especializado. |
| `Guardrails` | Controles sobre las entradas y salidas para mejorar la fiabilidad. |
| `Tracing` | Registro de la actividad del agente para facilitar la observabilidad. |
| `Application-level turn` | Ejecución completa de una petición, que puede incluir múltiples llamadas al LLM y a herramientas. |
| `Streaming` | Entrega progresiva de resultados. |
| `Memory` | Gestión del contexto o historial de interacción. |

## 3. Agent

Un agente combina tres elementos: modelo, instrucciones y herramientas.

```mermaid
flowchart TD
    M[LLM] --> A[Agent]
    I[Instructions / System prompt] --> A
    T[Tools] --> A
    A --> R[Runner]
```

Ejemplo didáctico en Python:

```python
from agents import Agent

agent = Agent(
    name="Asistente técnico",
    instructions="Responde preguntas técnicas de forma concisa."
)
```

El ejemplo utiliza el modelo predeterminado del SDK. También puede seleccionarse explícitamente mediante el parámetro `model`.

Una aplicación puede contener un único agente o varios agentes especializados que colaboran para resolver un objetivo común.

**Recomendación del curso:** empezar con un solo agente y dividirlo únicamente cuando la especialización aporte una mejora real al problema de negocio.

## 4. Colaboración entre agentes

### 4.1. Agents as tools

Un agente principal utiliza agentes especializados como herramientas. El agente principal conserva el control y puede combinar sus resultados.

```mermaid
flowchart TD
    U[Usuario] --> A[Agente principal]
    A --> B[Agente especialista A]
    A --> C[Agente especialista B]
    B --> A
    C --> A
    A --> R[Respuesta final]
```

### 4.2. Handoffs

Un agente transfiere el control a otro agente especializado para continuar atendiendo la petición.

```mermaid
flowchart LR
    U[Usuario] --> A[Agente inicial]
    A -->|Handoff| B[Agente especializado]
    B --> R[Respuesta final]
```

| Característica | Agents as tools | Handoffs |
|---|---|---|
| Control | Agente principal | Agente receptor tras la transferencia |
| Resultado | Regresa al agente principal | El receptor continúa la ejecución |
| Uso habitual | Consultar especialistas | Delegar la atención de una petición |

El instructor prefiere *Agents as tools* por su simplicidad y control explícito. Es una preferencia de diseño, no una regla universal.

Esta colaboración se basa en llamadas a modelos y el intercambio de sus resultados; no debe confundirse con un protocolo de comunicación entre agentes independientes como A2A.

## 5. Guardrails

Los guardrails introducen controles para validar las entradas y salidas de una aplicación de agentes.

```mermaid
flowchart TD
    U[Entrada] --> G1[Validación de entrada]
    G1 -->|Aceptada| A[Agente]
    G1 -->|Rechazada| E[Detener o gestionar error]
    A --> G2[Validación de salida]
    G2 -->|Aceptada| R[Respuesta]
    G2 -->|Rechazada| E
```

El SDK ofrece mecanismos propios, aunque también pueden implementarse validaciones mediante código Python. Estos controles ayudan a mejorar la fiabilidad, pero no garantizan por sí solos que todos los resultados sean correctos.

## 6. Ejecución de un agente

### Paso 1. Crear una instancia de Agent

Se definen las instrucciones, el modelo y, si procede, las herramientas.

### Paso 2. Configurar el tracing (opcional)

`with trace(...)` permite agrupar y registrar la actividad de la ejecución bajo un nombre identificable, facilitando el análisis posterior.

### Paso 3. Ejecutar Runner.run()

`Runner.run()` inicia el bucle del agente y recibe el agente y la petición del usuario. Es una operación asíncrona que puede requerir varias llamadas al LLM antes de obtener un resultado final.

### Ejemplo completo

```python
import asyncio
from agents import Agent, Runner, trace

async def main():
    agent = Agent(
        name="Asistente técnico",
        instructions="Explica conceptos técnicos de forma sencilla."
    )

    with trace("Consulta técnica"):
        result = await Runner.run(agent, "¿Qué es MCP?")

    print(result.final_output)

if __name__ == "__main__":
    asyncio.run(main())
```

En Jupyter Notebook, donde normalmente ya existe un event loop, puede utilizarse `await main()` en lugar de `asyncio.run(main())`.

## 7. Agent Loop

```mermaid
flowchart TD
    U[Petición del usuario] --> R[Runner.run]
    R --> L[Invocar LLM]
    L --> D{Solicita una herramienta?}
    D -->|Sí| T[Ejecutar herramienta]
    T --> L
    D -->|No| F[Resultado final]
```

El diagrama representa el flujo básico de una ejecución con herramientas. Los handoffs, guardrails y límites de ejecución pueden introducir otras rutas o condiciones de parada.

Una llamada a `Runner.run()` representa un *application-level turn*, no necesariamente una única llamada al modelo.

## 8. Observabilidad y otras funcionalidades

- **Tracing:** permite examinar la actividad registrada durante la ejecución.
- **Streaming:** permite recibir resultados progresivamente.
- **Memory:** permite gestionar el contexto de la interacción.
- **MCP:** integración con herramientas y servicios externos; el curso distingue el uso general de MCP de las modalidades alojadas.
- **Sandboxes:** funcionalidad adicional mencionada en el curso.

La lección anuncia ejemplos prácticos de streaming, herramientas y memoria en el laboratorio posterior, pero no desarrolla su implementación.

## 9. Buenas prácticas con agentes de programación

- Proporcionar instrucciones precisas y solicitar APIs vigentes.
- Pedir código y documentación concisos.
- Dividir el trabajo en tareas pequeñas y avanzar de forma incremental.
- Revisar, probar y validar cada cambio contra criterios de éxito.
- Exigir explicaciones, resultados de pruebas y evidencias.
- Refinar las instrucciones cuando el agente se equivoca o repite errores.
- Comprender el código generado antes de incorporarlo o publicar un pull request.
- Mantener la responsabilidad y el control del desarrollo: el agente es un asistente, no el responsable del producto.

## 10. Resumen

OpenAI Agents SDK facilita la construcción de agentes mediante abstracciones sencillas para configurar modelos, invocar herramientas, colaborar entre agentes y observar su ejecución. La recomendación principal es comenzar con una arquitectura simple y añadir complejidad solo cuando resulte necesaria.

> Fuente: transcripción de la lección adjunta. Los diagramas y ejemplos de Python son elaboraciones didácticas añadidas para facilitar el estudio; no aparecen literalmente en la transcripción y no se han ejecutado ni contrastado con una versión concreta del SDK.
