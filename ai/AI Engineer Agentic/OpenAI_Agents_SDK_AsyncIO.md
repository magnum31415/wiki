# OpenAI Agents SDK y AsyncIO en Python

## 1. OpenAI Agents SDK

Framework de código abierto para desarrollar aplicaciones basadas en agentes de IA. Sucesor de OpenAI Swarm, disponible en Python y TypeScript, compatible con distintos proveedores de modelos y orientado a minimizar las abstracciones mediante un enfoque code-first.

## 2. AsyncIO

Permite ejecutar operaciones concurrentemente aprovechando los tiempos de espera de entrada y salida (I/O). Es especialmente útil para agentes que consultan LLM y servicios externos.

| Concepto | Definición |
|---|---|
| `async def` | Define una función asíncrona. |
| `await` | Espera una operación asíncrona, pudiendo ceder el control. |
| Coroutine | Operación que puede suspenderse y reanudarse. |
| Event Loop | Gestiona la ejecución de tareas asíncronas. |
| `asyncio.gather()` | Ejecuta operaciones concurrentemente. |
| I/O-bound | Tarea limitada por entrada y salida. |
| CPU-bound | Tarea limitada por procesamiento. |

## 3. Ejecución secuencial y concurrente

### Definición de las funciones asíncronas

```python
import asyncio

async def call_llm_1():
    await asyncio.sleep(3)  # Simula una petición al LLM
    return "Respuesta del LLM 1"

async def call_llm_2():
    await asyncio.sleep(3)
    return "Respuesta del LLM 2"

async def call_llm_3():
    await asyncio.sleep(3)
    return "Respuesta del LLM 3"
```

- `async def` define una función asíncrona.
- `call_llm_1()` crea un objeto coroutine sin ejecutar todavía su cuerpo.
- `await call_llm_1()` ejecuta la coroutine y espera su resultado.
- `await asyncio.sleep(3)` simula una espera de red sin bloquear el Event Loop. No realiza una llamada real a un LLM.

Los ejemplos siguientes pueden ejecutarse en Jupyter. En un script Python convencional, deben estar dentro de una función `async def main()` ejecutada mediante `asyncio.run(main())`.

### Secuencial

```python
result1 = await call_llm_1()
result2 = await call_llm_2()
result3 = await call_llm_3()
```

### Concurrente

```python
import asyncio

results = await asyncio.gather(
    call_llm_1(),
    call_llm_2(),
    call_llm_3()
)
```

Ejemplo ilustrativo: tres peticiones independientes de tres segundos pueden tardar nueve segundos secuencialmente y aproximadamente tres segundos concurrentemente.

## 4. Event Loop

Utiliza multitarea cooperativa: cuando una tarea se suspende esperando una operación, otra puede progresar.

```mermaid
flowchart TD
    A[Event Loop] --> B[Ejecutar coroutine]
    B --> C{Necesita esperar?}
    C -->|Sí| D[Suspender coroutine]
    D --> A
    C -->|No| E[Continuar ejecución]
    E --> F[Devolver resultado]
    F --> A
```

## 5. Comparativa

| Característica | AsyncIO | Multithreading | Multiprocessing |
|---|---|---|---|
| Unidad | Coroutine | Hilo | Proceso |
| Multitarea | Cooperativa | Apropiativa | Apropiativa |
| Recursos | Bajos | Medios | Altos |
| Paralelismo CPU | No por sí solo | Depende del entorno | Sí |
| I/O-bound | Muy adecuado | Adecuado | Posible |
| CPU-bound | Poco adecuado | Depende del caso | Adecuado |

## 6. Aplicación a agentes de IA

- Ejecutar peticiones independientes a LLM concurrentemente.
- Consultar distintas APIs y herramientas.
- Aprovechar los tiempos de espera y reducir la latencia total.
- Gestionar muchas conexiones con bajo consumo de recursos.

## 7. Conclusión

AsyncIO es especialmente adecuado para agentes de IA porque muchas de sus operaciones son I/O-bound.

**Matices técnicos respecto a la explicación del vídeo:** AsyncIO sí proporciona concurrencia, aunque no necesariamente paralelismo. Un `await` no siempre suspende la ejecución ni programa una tarea independiente. También pueden existir condiciones de carrera entre coroutines.

Fuente: transcripción aportada por el usuario, semana 2, día 1.
